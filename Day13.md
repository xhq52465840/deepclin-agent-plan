# Day 13 — 手写 LangGraph StateGraph、HITL interrupt 与 MCP 最小暴露面

## 今日核心（先讲透）

### 1. 何时用 `create_deep_agent`，何时手写 `StateGraph`
- `create_agent`：单 Agent + 工具循环 + middleware，最省事。
- `create_deep_agent`：需要子 Agent/技能/记忆/harness 能力时。
- **手写 StateGraph**：流程固定或需强约束（分类→检索/查询→校验→回答→复核）、需要确定性并行（`Send` fan-out map-reduce）、显式失败/重试边、HITL 暂停点、成本/可测试性可控、图拓扑就是产品流程。
- 本质：**工作流确定性 vs Agent 自主性**的权衡；常见架构是混合（Supervisor/入口路由 → 确定性子图 + 自由 agent 子图）。

### 2. LangGraph 图的核心语义
- State 字段用 reducer 聚合（覆盖/追加/`add_messages`）；节点返回增量；**并行分支必须定义 reducer 否则互相覆盖**。
- `add_conditional_edges(router)` 按 State 路由；`Send("node", payload)` 动态扇出（结果经 reducer 聚合）；`Command(goto=..., update=...)` 节点内决定去向/更新。
- **`interrupt(payload)` 是可持久化的暂停**：依赖 checkpointer；调用方看到中断信息，之后用同一 `thread_id` + `Command(resume=value)` 恢复；中断前后副作用必须幂等/先落 intent；进程重启要持久化（否则无法恢复）。
- Subgraph：把图作为节点；`astream(..., subgraphs=True)` 会带 namespace。
- 测试：ScriptedModel 驱动各分支到 END；断言中断→恢复副作用只发生一次、拒绝分支不执行。

### 3. MCP 与互操作的最小暴露面
- MCP 是标准化“模型↔工具/资源”协议（支持 stdio/Streamable HTTP）；暴露给外部 AI 的工具要**最小能力**：只读、无原始行、Token 绑定 workspace/签发者权限、可过期撤销、schema 约束、审计；版本/权限变化要重新授权。
- DeepClin `handoff` 案例：只返回安全设计/表结构/图表能力/合成样例，不含真实结果/凭据/物理查询计划/自由文本。

## 官网为主（先读 + 官方 lab）

- LangGraph 1.x：StateGraph、conditional edges、`Send`、`Command`、`interrupt`、subgraphs、checkpointer、Store
  <https://docs.langchain.com/oss/python/langgraph/overview>（Multi-agent / HITL / Subgraphs 章节）
- LangChain Academy《Introduction to LangGraph - Python》：<https://academy.langchain.com/courses/intro-to-langgraph>
- deepagents：Human-in-the-loop、Subagents（async subagents）、MCP tools
- MCP 规范：<https://modelcontextprotocol.io/>（Tools/Transports/Security）
- **今日 lab**：`labs/05_state_graph.py`（条件边+reducer）、`labs/06_send_interrupt.py`（`Send` 并行 + `interrupt/Command(resume)` + `SqliteSaver` 重启恢复）、`labs/11_mcp.py`（最小 MCP server 或 client）。

## 对照 DeepClin

- `runner.py` 对 `agent.astream` 的消费与 `aget_state`（图执行/事件/结果边界）。
- `builder.py` 的 subagents 本质是隔离子图 + 工具循环；`governed()` middleware 同样可用于手写图节点。
- `handoff/bundle.py`、`api/app.py` `/api/mcp`、`docs/handoff-mcp.md`：开发者 Token 绑定/撤销/权限、工具 `get_dashboard_handoff` 安全输出；`template_debug/` 合成画布（了解）。
- `docs/report-rules/README.md` 中的“流程契约/无图也有痕迹”可对照你的 HITL/flow 设计。

## AI 编程怎么用

- 让 AI 对照官方 StateGraph/Send/interrupt 示例，先给**图拓扑+State schema+reducer** 草案与 4 条路径的测试计划；你审“并行合并/中断持久化/幂等副作用”三处高风险点。
- 让 AI 写 ScriptedModel 图测试：路由分支、Send 聚合、`interrupt` 暂停/恢复/拒绝、重启后恢复；让它解释每步 checkpoint 里存了什么。
- 让 AI review MCP 暴露面：是否泄露行数据/凭据/内部字段？token 是否绑定范围/可撤销/过期？失败是否安全关闭？你定最终接口。

## Capstone 今日增量

1. `src/agentlab/workflow/graph.py`：`investigate` 工作流（纯 StateGraph）：
   - State（消息/意图/检索文档/查询结果/草稿/检查/final）
   - 节点：`classify`（结构化输出意图）→ 条件路由：仅数据/仅文档/两者 **Send 并行** → `validate_or_repair`（失败重试 1 次）→ `draft`（带 `[Qn]/[D:]`）→ `check`（引用/禁止模式/预算）→ 失败 `repair` 一次或 `finalize`
   - 测试：各分支到 END、并行聚合、重试上限、get_state 可检查
2. HITL 审批：发布/写记忆/危险动作前 `interrupt({action, preview})`；API 第一次返回 interrupted，`POST .../resume` 用 `Command(resume={"approved": true})`；拒绝不执行；副作用幂等；审计记录。测试中断→恢复→副作用一次。
3. 编排选型 ADR：保留 deepagents 自由问答 + `investigate` 手写图，写清何时用哪个（成本/可控/延迟/可测试性）。
4. 可选：最小 MCP server（`get_agent_manifest` 返回能力/表结构/图表能力，无行数据，Token 校验）或接一个 MCP client 工具；`labs/11` 跑通。

## 验收 & 自查

- `uv run pytest tests/test_workflow.py tests/test_hitl.py -q` 全绿；labs/05/06/11 跑通。
- 能回答：① State reducer 写错会发生什么？② `interrupt` 跨重启恢复需要哪些持久化/幂等前提？③ 为什么危险动作要先落 intent 再审批而非审批后重新规划？④ `Send` 扇出 vs 模型多 tool_call 各自适用？⑤ MCP 暴露面最小化清单？⑥ 同一系统两种编排并存，路由和状态隔离怎么做？
