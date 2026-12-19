# Day 3 — Middleware 执行模型、LangGraph 流式与 SSE 协议

## 今日核心（先讲透）

### 1. Middleware 是在 Agent 循环上的“切面”

LangChain 1.x 的 `AgentMiddleware` 钩子把治理逻辑从“业务节点里到处 if”抽成可组合的层：

- `before_agent / after_agent`：整轮前置/收尾
- `before_model / after_model`：每次调模型前/后（适合改 state、注入提示、快照）
- `wrap_model_call(request, handler)`：**包裹**模型调用（适合超时、重试、降级、改写请求、prompt 缓存控制）
- `wrap_tool_call(request, handler)`：包裹工具调用（适合权限校验、审计、异常转修复文本）

关键原则：
- **重试只应放在 `wrap_model_call`**：`before_model` 里可能做权限检查/副作用，重跑它会重复或越权；`wrap_model_call` 重试的只是模型调用本身。降级也要显式标记（degraded），不能被上层当完整结果。
- 中间件顺序决定“外到内”语义；子 Agent 若共享同一节点 Runtime 分不清是谁在调模型，需要构造时显式传 `actor/name`。
- 模型看到的是 `messages`（system+history），不是图 state 全貌；中间件在每次请求前**动态重算**会话块（用户/范围/上轮条件），避免把易变状态写死进 checkpoint。

### 2. LangGraph `astream` 的事件模型

`agent.astream(input, config, context=..., stream_mode=[...], subgraphs=True)`：
- `custom`：工具/节点通过 stream writer 发的业务事件（`query/report/knowledge/...`）
- `messages`：LLM token 流（`AIMessageChunk`，含 `tool_call_chunks`）；按 `metadata["langgraph_node"]` 过滤，只取主模型节点，避免子 Agent 文本串台
- `updates`：每个节点/步骤结束后的状态增量；由它可推导 `tool`/`tool_done`/`delegate`/`todos`
- `subgraphs=True`：返回 `namespace` 区分主图/子图；子 Agent 的事件带 namespace/actor
- `config` 里放 `configurable.thread_id`（checkpoint 会话）、`recursion_limit`、`callbacks`、`run_id/run_name/tags/metadata`（trace）

### 3. 从“事件”到“产品协议”

- 事件是**前后端契约**：必须有 `session/tool/tool_done/...` 判别字段、`tool_call_id` 关联、一次 `final`、取消有记录；实时流与回放必须同构（同一 reducer）。
- SSE 细节：`EventSourceResponse` 只负责按帧推 `data:`；反向代理要关缓冲；取消语义要明确（客户端断开 vs 主动取消 → 任务取消 → 释放会话锁 → 写审计）。
- 并发：同一 session 串行（`asyncio.Lock`/SessionBusy），不同 session 隔离；锁必须在 finally 释放。

## 官网为主（先读 + 官方 lab）

- LangChain 1.x Middleware：hooks、内置中间件（`TodoListMiddleware`、`ModelCallLimitMiddleware`）、自定义 `wrap_model_call/wrap_tool_call`
  <https://docs.langchain.com/oss/python/langchain/middleware>
- LangGraph 1.x Streaming：`stream_mode`、`subgraphs=True`、custom stream writer
  <https://docs.langchain.com/oss/python/langgraph/overview>（Streaming 章节）
- FastAPI + sse-starlette：`EventSourceResponse`、客户端断开处理；<https://github.com/sysid/sse-starlette>
- deepagents：Customization/Streaming（看 `FilesystemMiddleware` 如何被裁剪工具）
- **今日 lab**：`labs/03_middleware.py`（自定义一个 wrap_model_call 中间件 + 内置 TodoList）；`labs/07_streaming.py`（`astream(stream_mode=[...], subgraphs=True)` 打印三种事件 + 自定义事件）。

## 对照 DeepClin（看工程取舍）

- `agent/middleware.py` 6 个类：`SessionContextMiddleware`（动态会话块/权限重算）、`ModelCallBudget`（超时/卡流/重试/降级，仅包模型调用）、`StaleResultDiet`（旧 tool 结果裁剪）、`BriefingSnapshot`/`EvidenceBriefing`（子 Agent 证据简报）、`ToolFailureAudit`（工具异常→修复反馈+审计）。
- `builder.py: governed()` 顺序；`scratchpad()` 只保留 `FilesystemMiddleware(tools=["read_file"])`（砍掉 ~10k 字符工具 schema，还能回读被摘要淘汰的历史）。
- `runner.py`：`stream_mode=["custom","messages","updates"], subgraphs=True`；`ModelPulse` 把 reasoning/tool_call 增量折叠成 `progress`；`_update_events` 把 updates 映射为 `tool/tool_done/delegate/todos`；收尾 `aget_state` 取最终答案 + 引用核对。
- `api/app.py /api/chat`：`EventSourceResponse`、`app.state.chat_tasks` 应用级任务、断连取消语义（注释明确不交给响应对象的取消作用域）。
- `performance.py`：LangChain callback 记时；`observability.py`：trace link 后台线程+超时+退避（不拖慢回答）。

## AI 编程怎么用

- 让 AI **画时序图**：列出一次 tool call 在 `before_model`/`wrap_model_call`/工具/`wrap_tool_call`/`after_model` 的执行顺序，并找出“如果把重试放 before_model 会出什么事故”的反例。要求引用官方 middleware 文档段落。
- 让 AI review 你的 SSE 解析/事件协议：帧边界、多字节 UTF-8、空行、注释、取消、错误码；让它生成故障测试（卡流/超时/取消/并发同 session）。
- 让 AI 提供 3 种流式事件归一化方案（在工具里 `stream_writer` vs 在 runner 里从 updates 推导 vs 图节点 emit），对比优缺点；你按“回放同构/前端关联/最小 payload”拍板。
- 禁止：让 AI 把重试/降级散落在业务代码；禁止大改事件字段不更新测试与协议文档。

## Capstone 今日增量

1. `src/agentlab/middleware/`：`SessionPromptMiddleware`（动态注入 RunContext 摘要）、`ModelBudgetMiddleware`（超时/卡流重试→降级标记）、`ToolAuditMiddleware`（wrap_tool_call 异常→审计+修复文本）；写 `docs/event-protocol.md`（事件联合类型、顺序、关联键、取消语义、回放一致性）。
2. `src/agentlab/events.py`（Pydantic/Union 事件定义） + `src/agentlab/runner.py`（归一化 `astream`，extract 最终答案，收尾 `final`）。
3. `src/agentlab/api.py`：`POST /api/chat` SSE、`/api/health`、取消接口；per-session `asyncio.Lock` + `SessionBusy`。
4. 测试（ScriptedModel 离线）：事件顺序（`session,tool,tool_done,token,final`）、取消释放锁、同 session 并发 409、模型超时降级、callback 耗时写入。
5. `labs/03_middleware.py`、`labs/07_streaming.py` 跑通，记录官方 API 与本项目封装差异。

## 验收 & 自查

- `uv run pytest -q`；`uv run uvicorn agentlab.api:app --port 8010` + `curl -N .../api/chat` 能看到流式事件。
- 能脱稿回答：① 4 个 middleware hook 各适合什么、不适合什么？② 为什么重试放 `wrap_model_call`？③ `stream_mode` 三种模式各自产物是什么、如何避免子 Agent 文本串台？④ 取消一个流式回合要做哪 4 件事？⑤ 怎样保证回放与实时 UI 一致？
