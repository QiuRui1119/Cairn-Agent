# Cairn Agent

> 一个以 asyncio 为核心的 Python Agent 运行时。内核只负责「循环、工具、事件、状态」，模型调用、会话持久化与入口层各自独立，可按需组合。

Cairn Agent 面向需要把 Agent 嵌入自己系统的场景：可以只用模型适配层，也可以只用内核跑一个自定义循环，或者直接使用完整的 CLI 与多轮会话能力。

> 项目处于早期阶段，公开 API 可能随实现调整。

## 特性

- **纯函数内核**：`agent_loop()` 只接收消息、上下文、配置和流式函数，不持有全局状态，便于测试与嵌入。
- **有状态外壳**：`Agent` 负责消息、工具、队列、取消和事件订阅；内核与外壳职责分离。
- **多模型适配**：内置 OpenAI、Anthropic、DeepSeek、Gemini 及 OpenAI 兼容网关适配，统一为同一套流式接口。
- **流式事件**：文本、思考、工具调用均以增量事件输出，UI 无需参与循环。
- **工具系统**：支持并行/串行执行、参数校验、超时、执行前/后钩子、流式中间结果和提前终止。
- **运行中干预**：steering 队列在模型运行中插入指令，follow-up 队列在当前轮结束后追加任务。
- **会话树**：会话以 JSONL 追加写入，消息带 `id` / `parentId`，支持恢复、分叉和分支切换。
- **上下文压缩**：接近上下文上限时自动摘要并保留近期消息，压缩策略可替换。
- **扩展与 MCP**：自定义工具、技能包和 MCP 工具通过统一适配器接入。
- **沙箱执行**：命令与文件操作可放入独立子进程，取消时清理整个进程树。
- **结构化输出**：通过 Pydantic 模型或 JSON Schema 约束最终响应。
- **可观测性**：请求/响应钩子、token 用量、成本统计、每轮 `run_id` / `turn_id`。

## 架构

```
┌─────────────────────────────────────────────┐
│ CLI / HTTP / 自有入口                        │
├─────────────────────────────────────────────┤
│ Harness   会话 · 压缩 · 系统提示 · 技能       │
├─────────────────────────────────────────────┤
│ Core      Agent · AgentLoop · 事件 · 工具协议 │
├──────────────────────┬──────────────────────┤
│ LLM 适配层           │ 内置工具 / 沙箱        │
└──────────────────────┴──────────────────────┘
```

依赖方向固定为 `cli → harness → core → llm`。`tools` 只依赖 `core` 的工具协议，不依赖入口层；任何下层都不反向引用上层。

### 各层职责

| 层 | 职责 | 可独立使用 |
|---|---|---|
| `agent_llm` | 统一消息类型、provider 适配、流式调用、用量统计 | 是 |
| `agent_core` | Agent 状态壳、循环、事件、工具协议、消息转换 | 是 |
| `agent_tools` | 内置工具、MCP 适配、沙箱执行 | 依赖 core 协议 |
| `agent_harness` | 会话持久化、压缩、系统提示、技能加载 | 依赖 core |
| `agent_cli` | 命令解析、交互/打印模式、配置、权限与信任 | 依赖全部 |

## 目录结构

```
cairn-agent/
├── agent_core/
│   ├── agent.py              # Agent 状态壳
│   ├── loop.py               # agent_loop 纯函数
│   ├── events.py             # 事件类型与事件流
│   ├── messages.py           # AgentMessage / LLM Message 转换
│   ├── queues.py             # steering / follow-up 队列
│   ├── tools.py              # AgentTool 协议与执行器
│   ├── types.py              # 模型、上下文、配置
│   └── __init__.py
├── agent_llm/
│   ├── stream.py             # StreamFn 与事件流
│   ├── openai.py
│   ├── anthropic.py
│   ├── deepseek.py
│   ├── gemini.py
│   ├── mock.py
│   └── __init__.py
├── agent_tools/
│   ├── read.py
│   ├── write.py
│   ├── edit.py
│   ├── bash.py
│   ├── grep.py
│   ├── find.py
│   ├── ls.py
│   ├── mcp.py                # MCP 工具适配
│   ├── sandbox/
│   └── __init__.py
├── agent_harness/
│   ├── session.py            # 会话树与 JSONL 存储
│   ├── compaction.py         # 上下文压缩
│   ├── prompt.py             # 系统提示与上下文文件
│   ├── skills.py             # 技能加载
│   └── __init__.py
├── agent_cli/
│   ├── main.py
│   └── __init__.py
├── examples/
├── tests/
└── pyproject.toml
```

## 核心概念

### Agent 与 AgentLoop

循环是一个纯函数：

```python
async def agent_loop(
    messages: list[AgentMessage],
    context: AgentContext,
    config: AgentLoopConfig,
    stream_fn: StreamFn,
    signal: AbortSignal | None = None,
) -> EventStream[AgentEvent, list[AgentMessage]]:
    ...
```

它只做四件事：整理上下文、调用模型、执行工具、决定是否继续。`Agent` 在外层持有消息、队列和订阅者：

```python
agent = Agent(
    model=Model(provider="openai", model_id="gpt-4.1-mini"),
    system_prompt="You are a careful coding assistant.",
    tools=create_coding_tools("."),
    stream_fn=openai_stream,
)

agent.subscribe(on_event)
await agent.prompt("看一下这个项目，先别改代码。")
await agent.wait_for_idle()
```

### 消息分层

Agent 内部使用可扩展的 `AgentMessage`，模型只认识 `user`、`assistant`、`tool_result` 三种消息。每次调用模型前经过两步：

```
AgentMessage[]
    │  transform_context()   可选：裁剪旧消息、注入外部上下文
    ▼
AgentMessage[]
    │  convert_to_llm()      必需：过滤 UI 消息、转换自定义消息
    ▼
LLM Message[]
```

这样业务可以往会话里放界面状态、日志或自定义事件，而不会污染模型上下文。

### 事件流

| 事件 | 时机 |
|---|---|
| `agent_start` | 一次 `prompt()` 开始 |
| `turn_start` | 新一轮开始 |
| `message_start` / `message_update` / `message_end` | 用户消息、助手消息、工具结果消息的生命周期 |
| `tool_execution_start` / `tool_execution_update` / `tool_execution_end` | 单次工具调用 |
| `turn_end` | 本轮结束，附带助手消息和工具结果 |
| `agent_end` | 整个运行结束，附带最终消息列表 |

事件同时支持订阅回调和异步迭代两种消费方式。UI 只消费事件，不直接驱动循环。

### 工具

工具实现 `AgentTool` 协议：

```python
from pydantic import BaseModel
from agent_core import AgentTool, AgentToolResult


class SearchArgs(BaseModel):
    query: str
    limit: int = 10


class SearchTool:
    name = "search_docs"
    description = "Search the project documentation."
    parameters = SearchArgs
    execution_mode = None  # None: 跟随全局并行/串行设置

    async def execute(self, tool_call_id, params, signal=None, on_update=None):
        results = await search(params.query, params.limit, signal)
        return AgentToolResult(
            content=[{"type": "text", "text": format_results(results)}],
        )
```

- `parameters` 使用 Pydantic 模型或 JSON Schema，模型侧自动生成 JSON Schema。
- `execute()` 是异步函数，接收取消信号和增量结果回调。
- 返回结果可带 `details`，供 UI 或后续工具使用。
- `execution_mode` 可单独覆盖并行/串行策略。
- 工具可以返回终止标记，提前结束当前轮的工具批次。

### 引导与追问

| 能力 | 用途 | 生效时机 |
|---|---|---|
| `agent.steer(message)` | 运行中修正方向 | 当前工具批次结束后、下一次模型调用前 |
| `agent.follow_up(message)` | 当前任务完成后的追加任务 | 本轮循环即将结束时 |
| `agent.abort()` | 取消当前运行 | 立即向模型流和工具传播 |

两个队列都支持 `one-at-a-time` 和 `all` 两种消费模式。

### 会话树

会话文件按行追加，每条记录至少包含：

```json
{"id": "01J...", "parentId": null, "type": "message", "role": "user", "content": "..."}
{"id": "01J...", "parentId": "01J...", "type": "message", "role": "assistant", "content": "..."}
```

因为消息是树而不是线性列表，所以可以：

- 从任意节点恢复；
- 从历史节点分叉出新会话；
- 在多个分支之间切换；
- 在压缩后保留原始记录。

### 上下文压缩

压缩发生在调用模型之前，由 `ContextBudget` 提供当前用量：

1. 估算当前上下文 token；
2. 超过阈值时，保留系统提示、近期消息和必要工具结果；
3. 将较早消息摘要为一条压缩消息；
4. 原始消息仍留在会话文件中，可随时回看。

压缩策略通过 `before_llm_call` 钩子替换，内核不绑定具体实现。

## 快速开始

要求 Python 3.12+。

```bash
git clone <repo-url> cairn-agent
cd cairn-agent
uv sync
```

最小示例：

```python
import asyncio

from agent_core import Agent, Model
from agent_llm import openai_stream
from agent_tools import create_coding_tools


def on_event(event):
    if event.type == "message_update" and event.delta_type == "text":
        print(event.delta, end="", flush=True)


async def main():
    agent = Agent(
        model=Model(provider="openai", model_id="gpt-4.1-mini"),
        system_prompt="You are a careful coding assistant.",
        tools=create_coding_tools("."),
        stream_fn=openai_stream,
    )
    agent.subscribe(on_event)

    await agent.prompt("总结这个仓库的结构，不要修改任何文件。")
    await agent.wait_for_idle()


asyncio.run(main())
```

设置对应的环境变量，例如 `OPENAI_API_KEY`、`ANTHROPIC_API_KEY` 或 `DEEPSEEK_API_KEY`。

## 内置工具

| 工具 | 能力 | 说明 |
|---|---|---|
| `read` | 读取文本/图片 | 支持 `offset` / `limit` 分页，超长内容截断并提示继续方式 |
| `write` | 创建或覆盖文件 | 自动创建父目录；同一文件的并发写入串行化 |
| `edit` | 精确文本替换 | 要求唯一匹配；支持换行符与 BOM 保留，返回统一 diff |
| `bash` | 执行 shell 命令 | 合并 stdout/stderr；超时或取消时清理进程树；完整输出落盘 |
| `grep` | 搜索文件内容 | 优先使用 ripgrep，缺失时回退纯 Python 实现 |
| `find` | 按名称/路径查找 | 支持 basename 与 `src/**/*.py` 形式 |
| `ls` | 列出目录 | 目录以 `/` 结尾，默认包含隐藏文件 |

读写类工具可以按只读/可写分组注册，便于在不同权限模式下切换。

## 配置

默认读取项目根目录的 `cairn.toml`：

```toml
[agent]
model = "openai/gpt-4.1-mini"
system_prompt = "You are a careful coding assistant."
thinking_level = "medium"     # off | low | medium | high

[session]
dir = ".cairn/sessions"
compact_at = 0.8              # 上下文使用率阈值

[tools]
execution = "parallel"         # parallel | sequential
timeout = 120                  # 单工具超时，秒
```

环境变量可覆盖模型凭据和部分配置。

## CLI

```bash
# 交互模式
cairn

# 单次执行并输出结果
cairn --print "列出所有 TODO，不要修改文件"

# 指定模型与工作目录
cairn --model anthropic/claude-sonnet-4-5 --cwd ./service

# 恢复会话
cairn --resume 01J8Z3K4

# 查看会话树
cairn --sessions
```

CLI 支持交互、打印和 headless 三种模式；headless 模式输出 JSON，便于接入其他系统。

## 扩展

### 自定义工具

实现 `AgentTool` 协议后直接传给 `Agent`，或放入包的入口点中由 CLI 自动发现。

### MCP 工具

MCP server 通过适配器转换为 `AgentTool`，与内置工具走同一套执行、超时和事件流程：

```python
from agent_tools.mcp import load_mcp_tools

tools = await load_mcp_tools(["mcp://filesystem"])
agent = Agent(..., tools=tools)
```

### 技能

技能是一个带 `SKILL.md` 的目录，包含说明、触发条件和可执行工具。Harness 在启动时加载技能元数据，由模型按需读取正文，避免一次性占用上下文。

## 开发

```bash
uv sync --all-extras
uv run pytest
uv run ruff check .
uv run pyright
```

测试默认使用 mock stream，不依赖真实模型；集成测试通过环境变量开启。

## 设计原则

1. **内核小，边界硬**：循环不知道业务，工具不知道入口，入口不直接调模型。
2. **循环是纯函数**：输入决定输出，状态与副作用留在 `Agent` 和适配层。
3. **一切皆事件**：UI、日志、指标都通过订阅事件获得，不侵入执行路径。
4. **消息可扩展，上下文可裁剪**：内部消息与模型消息分离，业务字段不进入模型。
5. **会话可恢复、可分叉**：追加写、树结构、原始记录不丢。
6. **适配器可替换**：模型、存储、压缩、工具执行都可以单独替换。

## 非目标

- 不内置复杂的图形界面，终端输出保持简单可组合。
- 不内置固定的计划模式或子 Agent 编排；需要时通过工具、技能或外层流程组合。
- 不绑定单一模型厂商或编排框架，核心只依赖 `StreamFn` 与 `AgentTool` 协议。
