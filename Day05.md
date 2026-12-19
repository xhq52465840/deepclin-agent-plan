# Day 5 — 状态、持久化、审计链与回放（三者分工）

## 今日核心（先讲透）

### 1. LangGraph 的三层容易混
- **Graph State**：每个 thread 的当前工作状态（messages、草稿、分支结果）；用 reducer 定义更新语义（覆盖/追加/合并）。
- **Checkpointer**：按 `thread_id` 持久化每个 superstep 的快照；用于多轮续聊、`interrupt` 恢复、time-travel 调试。它是**运行态**，会随会话 evolve/compaction。
- **业务审计（Audit Log）**：只追加的事实事件流（turn_started/query_attempt/query_executed/delegate/report_run/answer…），带 `seq + prev_hash + hash` 哈希链；用于追责、回放、评测与对外证据链。**它不依赖框架实现**，也不允许被改。

### 2. 为什么要“业务审计”而不只存 checkpoint
- checkpoint 是我们控制之外的内部结构（升级/裁剪/序列化会变）；审计必须是**稳定契约**，能独立校验完整性、能挂 trace_id、能对外解释。
- time-travel 能回到某一步继续，但**不能替代审计**：审计要防篡改（触发器+哈希链）、要支持权限分层（本人/审计员/开发者看到不同信息）、要能投影出产品 UI 的事件流。
- 关键原则：**回放读取当时的审计事实，而不是今天重算数据库**——否则数字变化会让历史记录失真。
- 引用核对的“证据闭合”：答案里 `[Q1]`（本轮执行过的查询）/`[R:id]`（本会话跑过的报告）/`[D:doc]`（本会话检索过的文档）必须能在审计/会话事实中找到，否则列入 `unverified_citations`（防幻觉引用）。

### 3. 序列化与隔离
- 不可序列化对象（DB 连接、锁、open file、context 对象）**不能进 state/checkpoint**；run-scoped 依赖走 `context=` 注入。
- 会话归属校验：别人拿着 `session_id` 继续 = 403；checkpointer 以 `thread_id` 分区但不等于授权。
- 裁剪/压缩 checkpoint 与保留审计要分开处理。

## 官网为主（先读 + 官方 lab）

- LangGraph 1.x：Persistence & Checkpointers（`InMemorySaver`/`SqliteSaver`/`PostgresSaver`、`thread_id`、`get_state`）、Threads、Time travel、State reducers
  <https://docs.langchain.com/oss/python/langgraph/overview>（Persistence / Concepts 章节）
- LangChain Messages / 多轮对话状态；LangSmith tracing metadata（session_id→thread）
- SQLite 文档：触发器/只读查询/事务基础（<https://www.sqlite.org/doclist.html>）
- **今日 lab**：`labs/06_send_interrupt.py` 的前半（先用 `SqliteSaver` 跑多轮对话 + 重启进程仍记得上下文）。

## 对照 DeepClin

- `audit/store.py`：只追加（触发器拦 UPDATE/DELETE）、`seq/prev_hash/hash`、`verify()`、`session_owner()`、`session_events()`。
- `runner.py`：`audit.session_owner` 403；`turn_started` 写 trace_id/scope/model；收尾 `agent.aget_state(config).values["messages"]` 取最终 `AIMessage`；`citations()` + `unverified_citations`；审计 `answer` 记录 cited/reports/docs/queries。
- `trajectory.py`：`build_session` 投影轨迹；`replay_events` 把审计还原为当时 SSE 事件；权限分层（本人/`audit:read`/`trace:debug`）。
- `tests/test_audit_context.py`、`test_session_prefix.py` 等看审计上下文与重放边界。

## AI 编程怎么用

- 让 AI 对照官方 persistence 示例检查你的实现：`thread_id` 是否稳定、state 是否可 JSON 序列化、重启后 `get_state` 行为、并发写同名 thread 的风险。
- 让 AI 生成三类测试：① 篡改一条记录/删最后一条→ verify 失败/行为一致；② 重启后多轮上下文仍正确；③ live 事件与 replay 事件经同一 reducer 终态深相等。**要求测试可运行且不打真模型。**
- 让 AI 解释“如果我把权限对象/数据库连接放进 state 会发生什么”，并 review 你是否有把 run context 误写进 checkpoint。
- 禁止：让 AI 用 checkpoint 替代审计；禁止让 AI 为了“回放方便”把敏感原始行写进审计。

## Capstone 今日增量

1. `src/agentlab/audit.py`：SQLite 事件表（`seq,session_id,turn_id,user_id,ts,kind,actor,payload_json,prev_hash,hash`），只追加触发器 + SHA-256 哈希链 + `verify_chain()` + `session_events/session_owner`。
2. `src/agentlab/persistence.py`：`SqliteSaver` 接入 `build_agent(checkpointer=...)`；`thread_id=session_id`；重启后多轮可续。
3. `src/agentlab/citations.py`：解析并校验 `[Qn]/[R:id]/[D:id]`，产出 `unverified_citations`。
4. `src/agentlab/replay.py` + API：`GET /api/sessions`、`GET /api/sessions/{id}/replay`、`/trajectory`（把审计投影成与 `/api/chat` 相同的事件流）。
5. 测试：`test_audit_chain_detects_tamper`、`test_checkpointer_multi_turn_restart`、`test_replay_equals_live`、`test_unverified_citations`、`test_session_owner_forbidden`。
6. `labs/05_state_graph.py` / `labs/06` 前半跑通。

## 验收 & 自查

- `uv run pytest tests/test_audit.py tests/test_replay.py -q` 全绿。
- 能白板讲清：① state / checkpoint / audit / event replay 四者分别解决什么、数据怎么流？② 为什么回放不能重算？③ 哈希链能防什么、不能防什么（删最后一条/整库替换/权限）？④ `context=` 注入为何不能写进 state？⑤ `unverified_citations` 怎么算、它主要防哪类失败？
