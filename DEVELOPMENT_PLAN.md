# Cairn Agent 开发计划

> 版本：v1（2026-12-10）
> 目标：先交付可嵌入、可测试的最小 Agent 内核，再逐步接模型、工具、会话和 CLI。

## 1. 当前状态

仓库里已经有 README 和空目录骨架：

```
cairn-agent/
├── README.md
├── agent_core/        # events.py / loop.py / messages.py / types.py（空文件）
├── agent_llm/         # mock.py（空文件）
├── agent_harness/     # 空目录
├── agent_cli/         # 空目录
└── tests/             # test_loop.py（空文件）
```

本机已有 `uv 0.9.11` 和 `pytest 7.4.4`，Python 版本锁定为 3.12。

**已锁定决策**：

- 导入包名沿用现有目录 `agent_core / agent_llm / agent_harness / agent_cli`，工具包新增 `agent_tools`
- 发行包名 `cairn-agent`，CLI 命令 `cairn`
- 最低 Python 版本 3.12
- 首个 provider 使用 OpenAI 兼容协议，通过 `base_url` 覆盖 DeepSeek 等兼容网关
- 会话文件默认目录 `.cairn/sessions`
- CLI 使用标准库 `argparse`；解析层与命令层分离，后续可平滑切换 typer

README 已同步为这套命名与版本，后续只维护一套。

## 2. 范围

### MVP 必须包含

- 消息、事件、类型契约
- mock stream，离线可测
- 纯循环：模型调用、工具执行、多轮
- `Agent` 状态壳：订阅、steering、follow-up、取消
- 一个真实 provider（OpenAI 兼容协议）
- 核心工具：`read` / `write` / `edit` / `bash`
- 最小 CLI：单次执行 + 交互模式

### v0.1 追加

- 会话 JSONL 树、恢复、分叉
- 上下文压缩
- 只读工具：`grep` / `find` / `ls`

### 后续版本

- Anthropic / Gemini 适配
- 结构化输出、MCP、技能、沙箱、扩展加载
- 成本统计、指标、HTTP 服务模式

## 3. 开发原则

1. **纵向切片**：每个里程碑结束时都能运行或被测试，不留下“写完但跑不起来”的中间层。
2. **Mock 先行**：内核稳定前不接真实模型；所有循环测试不依赖网络。
3. **接口冻结**：M1 的消息、事件、工具协议一旦定稿，后续里程碑只扩展不重写。
4. **错误是值**：模型流和工具执行把错误转成事件/结果，不让异常穿透循环。
5. **不提前抽象**：不做 provider 注册表、插件系统、通用编排；先让一条路径跑通。
6. **边界才校验**：模型输出、工具参数、配置文件用 Pydantic；内部状态用 dataclass。

## 4. 里程碑

### M0 项目骨架与工具链

**目标**：`uv sync` 后可导入、可跑测试。

任务：

- [ ] 创建 `pyproject.toml`：`requires-python = ">=3.12"`，依赖 `pydantic>=2`，开发依赖 `pytest`、`pytest-asyncio`、`ruff`、`pyright`
- [ ] 用 `uv python install 3.12` 固定解释器版本
- [ ] 创建 `.gitignore`
- [ ] 给 `agent_core / agent_llm / agent_harness / agent_cli / tests` 补 `__init__.py`
- [ ] 配置 pytest（`asyncio_mode = "auto"`）与 ruff
- [ ] 加一个冒烟测试：`import agent_core`
- [ ] 按第 1 节命名约定创建包结构（发行名 `cairn-agent`，导入名 `agent_*`）

验收：

```bash
uv sync
uv run pytest
uv run python -c "import agent_core"
```

### M1 数据契约

**目标**：把消息、事件、工具协议定下来，后续所有模块只依赖这些类型。

文件：

- `agent_core/messages.py`
  - 内容块：`TextContent` / `ThinkingContent` / `ImageContent` / `ToolCallContent` / `ToolResultContent`
  - 消息：`UserMessage` / `AssistantMessage` / `ToolResultMessage`
  - 联合类型：`AgentMessage`
  - 辅助函数：消息 ID、时间戳、内容拼接
- `agent_core/events.py`
  - 模型事件：`text_*` / `thinking_*` / `toolcall_*` / `done` / `error`
  - Agent 事件：`agent_start` / `turn_start` / `message_*` / `tool_execution_*` / `turn_end` / `agent_end`
  - `EventStream[T]`：`push` / `end` / `result` / 异步迭代
- `agent_core/types.py`
  - `Model`、`StreamOptions`、`LlmContext`
  - `AgentContext`、`AgentLoopConfig`
  - `AgentTool` Protocol、`AgentToolResult`、`AgentToolUpdateCallback`
  - `AbortSignal` / 取消类型

必须锁定的字段：

- 消息是否有 `id`、`parentId`、`timestamp`
- `AssistantMessage` 的 `usage`、`stopReason`、`errorMessage`
- 工具结果是否有 `isError`、`details`
- 事件是否携带 `runId` / `turnId`

验收：

- 消息模型可 JSON 往返
- 工具参数模型可生成 JSON Schema
- `agent_core` 不导入 `agent_llm / agent_harness / agent_cli`
- 新增 `tests/test_messages.py`、`tests/test_events.py`

### M2 Mock Stream + 纯循环

**目标**：不联网跑通“文本回复、工具调用、工具报错、取消”四条路径。

文件：

- `agent_llm/mock.py`：脚本化流，可配置输出文本、工具调用、错误、延迟
- `agent_core/loop.py`
  - `transform_context()` 可选钩子
  - `convert_to_llm()` 必需转换
  - 单轮与多轮循环
  - 并行/串行工具执行
  - 事件发射顺序
  - 取消传播
- `tests/test_loop.py`

测试用例：

- [ ] 纯文本：事件顺序正确，最终消息完整
- [ ] 一次工具调用：产生 `tool_execution_*`，工具结果进入消息列表，触发下一轮
- [ ] 工具报错：错误结果喂回模型，循环继续
- [ ] 取消：`abort` 后循环退出，不挂起
- [ ] 并行工具：多个工具同时执行，结果顺序稳定

验收：

```bash
uv run pytest tests/test_loop.py
```

全绿且无网络访问。此时循环可脱离 `Agent` 独立使用。

### M3 Agent 状态壳

**目标**：把纯循环包装成可交互的 `Agent`。

文件：

- `agent_core/agent.py`
- `tests/test_agent.py`

能力：

- [ ] `Agent(...)` 初始化：模型、系统提示、工具、`stream_fn`
- [ ] `prompt()`：启动一次运行
- [ ] `subscribe()` / 取消订阅
- [ ] `steer()`：运行中插入指令
- [ ] `follow_up()`：当前轮结束后追加任务
- [ ] `abort()`：取消当前运行
- [ ] `wait_for_idle()`
- [ ] 运行状态：`is_streaming`、`streaming_message`、`error_message`

验收：

- 同一时间只允许一个运行
- steering 在正确的轮次边界注入
- `abort()` 后 `wait_for_idle()` 能返回
- 订阅者按顺序收到事件

### M4 第一个真实 Provider

**目标**：用 OpenAI 兼容协议跑通真实模型，且 core 不感知厂商。首个 provider 已锁定为兼容协议。

文件：

- `agent_llm/stream.py`：`StreamFn` 类型、重试、用量归一化
- `agent_llm/openai_compat.py`：OpenAI 兼容实现，支持 `base_url`
- `tests/test_openai_compat.py`：假 HTTP 服务，不消耗额度
- `tests/test_integration_openai.py`：环境变量控制，默认跳过

能力：

- [ ] 文本流式增量
- [ ] 工具调用增量与完整参数拼接
- [ ] usage / finish reason
- [ ] HTTP 错误与流中断转成 `error` 事件
- [ ] 首次 token 前重试

验收：

- 单元测试使用假服务全绿
- 设置 `OPENAI_API_KEY` 后，一个真实请求可用
- `agent_core` 不出现任何厂商类型

### M5 工具运行时与内置工具

**目标**：能安全地读写文件、执行命令。

新增包 `agent_tools/`：

- [ ] `read`：文本/图片、分页、截断提示
- [ ] `bash`：合并 stdout/stderr、超时、取消杀进程树、完整输出落盘
- [ ] `write`：自动建目录、同文件并发写入串行化
- [ ] `edit`：唯一匹配、换行符/BOM 保留、diff 返回
- [ ] `grep` / `find` / `ls`（放 v0.1）

必须先定：

- 路径策略：所有路径 `resolve()` 后限制在工作目录内
- 截断策略：行数 + 字节数双限制
- Windows 进程树清理：`taskkill /T /F` 或 Job Object

验收：

- 在临时目录中完成读写、编辑、命令执行
- 取消 `bash` 后无残留子进程
- 路径越界被拒绝
- 每个工具有独立测试文件

### M6 Harness 与 CLI

**目标**：形成可日常使用的 v0.1。

`agent_harness/`：

- [ ] 会话条目 schema v1（`id` / `parentId` / `type` / 内容）
- [ ] 默认目录 `.cairn/sessions`，支持配置覆盖
- [ ] JSONL 追加写、加载、列表
- [ ] 恢复与分叉
- [ ] 上下文预算估算
- [ ] 压缩：保留系统提示、近期消息、工具结果摘要

`agent_cli/`：

- [ ] `argparse` 入口，避免额外依赖
- [ ] 交互模式
- [ ] `--print` 单次模式
- [ ] `--resume`、`--model`、`--cwd`
- [ ] `pyproject.toml` 注册 `cairn = agent_cli.main:main`
- [ ] Ctrl-C 干净取消

验收：

```bash
uv run cairn --print "总结这个仓库"
uv run cairn --resume <session-id>
```

恢复后的模型上下文与原始会话一致；分叉不修改原会话。

## 5. 依赖与关键路径

```
M0 → M1 → M2 → M3 → M4 → M5 → M6
                  ↘ M6（会话部分可与 M4/M5 并行）
```

关键路径：`M0 → M1 → M2 → M3 → M4 → M6`。

M4 和 M5 在 M3 完成后可以并行；M6 的会话部分只依赖 M3，CLI 部分依赖 M4。

## 6. 测试策略

| 类型 | 位置 | 是否联网 | 说明 |
|---|---|---|---|
| 单元 | `tests/test_*.py` | 否 | 消息、事件、循环、Agent、工具 |
| 契约 | `tests/test_openai_compat.py` | 否 | 假 HTTP 服务，验证流解析 |
| 集成 | `tests/test_integration_*.py` | 是 | 环境变量开启，每 provider 一条 |
| 回归 | `tests/fixtures/` | 否 | 会话文件、工具输出快照 |

测试约定：

- 事件顺序用辅助函数断言，不逐条手写
- 时间与 ID 可注入，保证快照稳定
- 所有取消测试必须带超时，避免 CI 挂死

## 7. 风险与应对

| 风险 | 影响 | 应对 |
|---|---|---|
| 消息模型过度设计 | 拖延内核 | 只保留循环必需字段，后续加可选字段 |
| Windows 进程树清理 | 残留子进程 | M5 优先实现并测试 `bash` 取消 |
| 流式协议差异 | provider 适配反复改 | 先做 OpenAI 兼容，契约测试固定行为 |
| 事件队列无界 | 慢消费者内存上涨 | 初期接受；M3 后评估有界队列或背压 |
| 工具路径越界 | 安全问题 | 所有路径 resolve 后做前缀校验 |
| 范围蔓延 | MVP 延期 | MCP/TUI/多 Agent 明确排到 MVP 之后 |

## 8. MVP 完成标准

- `uv run pytest` 离线全绿
- `uv run cairn --print "..."` 能调用一个真实 provider
- 能读文件、改文件、执行命令
- 取消运行不残留子进程
- 事件顺序有测试覆盖
- README 快速开始与实际 API 一致
- 没有未使用的抽象层和空模块

## 9. 第一天任务

1. 写 `pyproject.toml`、`.gitignore`、各包 `__init__.py`
2. 按命名约定补齐 `agent_core / agent_llm / agent_harness / agent_cli` 的包结构
3. 写 `agent_core/messages.py` 与对应测试
4. 写 `agent_core/events.py` 与对应测试
5. 提交第一个 commit：`chore: project skeleton and core contracts`

## 10. 未决事项

暂无。后续新增决策按“已锁定决策”的格式追加到第 1 节。
