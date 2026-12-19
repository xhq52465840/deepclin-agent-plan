# Day 7 — 多 Agent 隔离、可观测与评测体系

## 今日核心（先讲透）

### 1. 子 Agent 不是“多个模型聊天”，而是**隔离上下文 + 受限能力 + 单一报告交付**
- 触发原因：主上下文太重/子任务可并行/需要不同工具面或模型（便宜快模型）/需要独立视角（验证者）。
- **isolated**（默认）：子 Agent 从干净上下文开始，只收到委派 brief（+主 Agent 已得证据摘要），运行完返回**一份结果报告**；**fork** 继承父历史（适合需要全部前文的延续工作）。
- 工具面裁剪：子 Agent 只能拿允许的工具（如只读/探索），不能越权；但执行层、预算、权限、审计必须**共享**同一套，否则安全模型被旁路。
- 事件/状态：`task` 工具调用 → `delegate(started/done)`；subgraphs namespace 区分来源；子 Agent 不直接改用户共享状态/不直接问用户。
- 并行：模型一次发多个 `task` tool_call 是并行扇出；结果各自压缩后回主 Agent 汇总；注意预算分池与超时。

### 2. 评测：让 Agent 行为变成**可回归的工程指标**
- 两类测试必须分开：
  - **确定性单测（ScriptedModel）**：驱动主/子 Agent 走固定工具序列，断言事件顺序、审计、权限/预算、seen（模型实际看到的上下文）—— CI 每次跑、零成本。
  - **真实模型 eval**：断言**行为契约**（路径 report/exploration、必须/禁止使用的表/报告/文档、引用真实性、禁止输出模式如受试者明细、预算/耗时、creates_draft、scope 推断），而不是逐字比对文案。
- 评测工程规范：每个 case 落盘完整事件流可回放；通用检查（正常完成、引用真实、被拒次数上限）；失败要能归因（模型波动 vs 规则/代码回归）；`repeat`/`pass@k` 统计稳定性，别用单次成败下结论。
- 可观测：LangChain callbacks 记录 LLM/tool 耗时（`PerformanceRecorder`），trace_id 贯穿审计与响应；LangSmith trace 慢/不可达**不能拖慢回答**（后台+超时+退避）；按权限分层暴露 trace 链接。

## 官网为主（先读 + 官方 lab）

- deepagents：Subagents（isolated/fork、async subagents、自定义 subagent 字段：name/description/system_prompt/tools/model/middleware）、Skills 概览
  <https://docs.langchain.com/oss/python/deepagents/overview>
- LangGraph 1.x：Multi-agent、Subgraphs、Streaming（subgraphs namespace）
  <https://docs.langchain.com/oss/python/langgraph/overview>
- LangSmith：Observability quickstart、Evaluation（datasets/experiments/evaluators/feedback）；<https://docs.langchain.com/langsmith/>
- LangChain callbacks 基础（run_id/tags/metadata）
- **今日 lab**：`labs/10_deepagents_subagents.py`（`create_deep_agent` + 自定义只读 subagent + 用 ScriptedModel 断言 brief 注入与共享工具约束）。

## 对照 DeepClin

- `agent/builder.py: build_subagents`：`general-purpose` 限制为 `data_only()`；3 个 verifier 的 prompt/工具面差异（definition-auditor 额外拿查报告/知识库）；`subagent_model` 可用快模型。
- `agent/middleware.py: BriefingSnapshot`（after_model 抓主结果快照）+ `EvidenceBriefing`（before_agent 注入原问题+主结果，限行数）；`SessionContextMiddleware(actor=name)` 显式传 actor。
- `runner.py` `_update_events`：`task` → `delegate`；审计 `delegate_started/done`；`tests/test_agent.py` 关键测试：`test_exploration_turn_streams_evidence_and_checks_citations`、`test_verifier_subagent_shares_execution_layer_and_budget`、`test_verifiers_are_handed_the_question_and_the_main_results`、`test_model_pulse_*`。
- `evals.py` + `evals/cases.json`：`check(case, events, seconds)`、通用检查、事件流落盘、concurrency/repeat。
- `performance.py: PerformanceRecorder`（LangChain callback）；`observability.py: TraceLinks`（后台+超时+退避；`send_feedback` 单次超时）。

## AI 编程怎么用

- 让 AI 对照官方 subagents/eval 文档，输出：① 子 Agent 设计表（role/prompt/tools/model/brief 注入点/输出契约）② eval case 清单（含断言字段与反例）。你审核“为什么给它这个工具面、能否共享预算/审计”。
- 让 AI 写 ScriptedModel 测试：主→`task`→子→回主；断言子 `seen` 有 brief、子事件 actor 正确、共享预算/权限/审计；断言 `ModelPulse` 进度折叠。
- 让 AI 帮设计 eval 断言，但**禁止它为了让 case 通过而放宽断言/删除禁止项**；失败必须给事件流证据；你负责判断“这是模型波动还是代码回归”。
- 禁止：让子 Agent 拥有比主 Agent 更宽的权限；禁止在请求路径同步等 LangSmith 上传。

## Capstone 今日增量

1. `src/agentlab/agent/builder.py`：加入 `verifier` 子 Agent（只读查询/检索工具、隔离上下文、带你的 `BriefingMiddleware` 在 `before_agent` 注入主结果摘要）；主 prompt 描述何时委派；子 Agent 共享 executor/预算/审计。
2. `src/agentlab/observability.py`：`PerformanceRecorder` LangChain callback（LLM/tool 耗时→写审计/final）；LangSmith 可选开关 + trace link 异步超时降级。
3. `src/agentlab/evals/`：`cases.json` ≥5 条（report/explore/RAG/混合/禁止模式/越权），`check()` 返回 failures/warnings，运行器支持 concurrency/repeat，事件流落盘；≥2 条由 ScriptedModel 在 pytest 稳定跑；其余用 `AGENTLAB_EVAL_REAL=1` 跑真模型。
4. 测试：主→子委派（brief/actor/预算/权限共享）、并行两个 task、perf callback 有数据、`check()` 对缺引用/禁止模式报错。
5. `labs/10_deepagents_subagents.py` 跑通；写 `docs/eval-report.md` 初版（真模型一轮结果+耗时）。

## 验收 & 自查

- `uv run pytest -q`；有 key 时 `AGENTLAB_EVAL_REAL=1 uv run agentlab eval`。
- 能回答：① isolated vs fork 子 Agent 何时用？② 为什么子 Agent 必须共享执行层和预算？③ 确定性单测与真模型 eval 各断言什么、为什么不能混？④ 评测失败如何归因？⑤ 为什么 trace 上传不能阻塞回答、如何按权限暴露 trace？
