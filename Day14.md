# Day 14 — 可靠性演练、交付正确性与评测科学

## 今日核心（先讲透）

### 1. 失败分类学（Agent 系统逃不掉）
- **模型侧**：超时、流卡住（有 token 后停）、上下文超限、结构化输出非法、工具选择错误、幻觉引用、循环停不下来。
- **工具/数据侧**：DB 锁/超时、结果截断、权限拒绝、编码/类型脏数据、外部 MCP 失败。
- **系统侧**：取消、并发同会话冲突、进程重启、队列积压、锁泄漏、SSE 反压。
- **对策层级**：预算（次数/时间/token/行数）→ 有限修复（结构化错误回传，最多 1 次）→ 降级（用已有证据，明确标记 degraded）→ 终止（保留成果、如实说明）→ 全部留审计/评测可回放。

### 2. “不因一项失败拒绝全部”，但“绝不谎称完整”
- 需求拆成条目 → 服务端维护清单（`request_coverage`）→ 每项交付状态 `delivered|gap`；**任一 gap ⇒ `report_complete=false`、`delivery_status=partial`**；回答逐项说明缺口原因；生成依据（`/flow`）记录执行事实/规则/缺口（不记录模型内心推理）。
- 截断/部分失败属于数据安全：不能把截断数据伪装成完整趋势/构成；必须显式提示或拒绝该图。
- 部分应用：ops 可部分落地（前端按 op 勾选），未处理影响写入 changelog。

### 3. 评测是“科学”不是“跑一次”
- 确定性测试（ScriptedModel）+ 抽样真模型 eval 分层；断言行为契约；每 case 事件流可回放；`repeat` 看波动；失败分类（模型/规则/代码/环境）；不要用单次通过率吹牛。
- 故障注入要覆盖上面分类；红队要覆盖提示注入/越权/资源耗尽/敏感输出；所有安全断言必须是可执行测试（不是 checklist）。
- 统计口径：pass@k、通过率、p50/p95 延迟、平均/最大 token 与成本、预算耗尽率、被拒计划数；写进 `eval-report.md`。

## 官网为主（先读 + 官方 lab）

- LangSmith Evaluation：datasets/experiments/evaluators/feedback/repeat（<https://docs.langchain.com/langsmith/>）
- Anthropic《Building effective agents》《Context engineering》；RAGAS（RAG 评测指标）；OWASP LLM Top10 红队
- k6 压测文档（<https://grafana.com/docs/k6/>）；pytest 参数化/fixture 组织
- 官方示例测试：看 `github.com/langchain-ai/langchain` 与 `langgraph` 中如何写“脚本化模型”与图测试
- **今日 lab**：把 `labs/` 复现脚本的断言整理成 ≥5 条你自己的离线 case（不是跑通即止）。

## 对照 DeepClin

- `evals.py` + `evals/cases.json`：断言字段与通用检查；`run_evals(concurrency, repeat)`；事件流落盘 `var/evals/`。
- `reports/rules/request_coverage.py` + `delivery.py` + `docs/branch-port/wulei-delivery-status-checklist.md`：清单 vs 缺口一致性（`delivery_status` 必须与 `report_complete` 一致）。
- `docs/branch-port/real-run-questions.md`：8 组对抗场景（九条要求、禁用图型、未登记组合、追问只改范围、同源歧义、未给时间、有哪些数据、模块依赖）——直接作为你的对抗 eval 蓝本。
- `generation_record.py` / `explanation.py` / `/flow`：生成依据应记录“事实与规则”，不做黑箱推理；无图回合也要有痕迹。
- `tests/test_execution_recovery.py`、`test_request_delivery_e2e.py`、`test_one_shortfall_list.py`：失败恢复/单缺口/一致性测试写法。

## AI 编程怎么用

- 让 AI 生成 7 类故障注入清单与具体测试（模型 timeout/卡流、连续非法工具、DB 错误、越权拒绝、取消、重启恢复、并发冲突），并逐条实现/审查；要求每条断言“资源释放/事件/审计/不挂起”。
- 让 AI 把你系统的一轮真实交互整理成 `eval-report.md` 初表：通过率/耗时/token/失败分类；**你亲自核数并写结论**。
- 让 AI 扮演“苛刻 reviewer”审你的 eval：断言是否过宽/过脆？是否在测文案而不是行为？是否存在不可复现因素？修完再跑。
- 禁止：让 AI 删除失败断言/放宽安全规则/把 warning 当 pass；禁止只在 mock 层测而不走 HTTP/工具入口。

## Capstone 今日增量

1. `tests/test_failures.py`：7+ 类故障注入（模型超时/卡流、工具错、连续非法计划、越权、取消、重启恢复、同会话并发、截断声明），走真实入口（HTTP/工具层），断言不 hang/不串/审计完整/锁释放。
2. `src/agentlab/delivery.py`：`extract_obligations(question)`（编号条目/显式要求）→ `reconcile(obligations, dashboard)` → `DeliveryReport`；`final` 带 `report_complete` + `gaps[]`；任一 gap 时 `partial` 且有测试保证一致；接进 `finalize` 节点/runner。
3. （加分）`GET /api/sessions/{id}/turns/{tid}/flow` 生成依据最小版：执行事实/校验/布局/性能/对账，不泄露内部码给业务用户。
4. `evals/cases.json` 扩到 ≥10 条：report/explore/RAG/Send 混合/九条编号含不可能字段/禁止模式/越权/追问/截断/超时降级；离线脚本 case ≥4 条稳定通过；真模型用 `AGENTLAB_EVAL_REAL=1` 跑全量并生成 `docs/eval-report.md`。
5. 录 1–2 条真实模型演示结果与失败归因。

## 验收 & 自查

- `uv run pytest -q`（含 `tests/test_failures.py tests/test_delivery.py`）；`AGENTLAB_EVAL_REAL=1 uv run agentlab eval`。
- 能回答：① “不因一项失败拒绝全部”与“绝不谎称完整”如何同时满足？② 生成依据该记录什么/不该记录什么？③ 为什么截断数据画趋势是安全问题，应在哪层阻断？④ 如何区分模型随机失败与代码回归？⑤ 故障注入为什么必须走真实入口？⑥ 你的评测统计口径是什么（pass@k/重复/延迟/token/成本）？
