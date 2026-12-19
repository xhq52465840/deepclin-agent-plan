# Day 8 — 确定性规则引擎：声明式报告、选图策略与单一配置源

## 今日核心（先讲透）

### 1. 什么该交给 LLM，什么必须确定性代码
- LLM 擅长：语义理解、生成候选、解释、开放式推理。**不擅长**：精确阈值裁决（环图最多 5 类）、安全策略、一致性回归、可审计计数。把阈值/配方/交付判定写进提示词 = 不可测、会漂移、提示注入能改规则。
- **声明式配置（报告/规则）**：配置是数据不是代码（YAML/Pydantic）；加载时做**静态+语义校验**（每条查询过执行层校验、chart/metrics/layout 引用存在、参数合法），坏的配置启动即失败（适合 CI 门禁）。
- **Rules engine** 是有序纯函数管线：`validate_definition（读顺序/语义/绑定）→ prepare_execution（默认值/显式清空/依赖/参数绑定；不查询不保存）→ decide_dashboard（选图/覆盖/质量）→ normalize`。调用端负责授权与实际查询——**准入与执行解耦**。
- **单一真相源**：阈值放 `rules/design/policy.json`（唯一手写），前端不写第二份，用生成快照（`*.generated.json`）+ `design:check` 防漂移；同一份能力描述还喂给模型 `vocabulary_block()` 和前端菜单。

### 2. 选图/交付规则的设计教训
- 选图不是 if-else 拍脑袋：把图形按**形状（维度/度量/时间/基数）与角色**登记，用 fitness 打分 + 显式指定优先；策略违规分两档：数据安全（截断却画完整趋势/构成）必须阻断；可读性/风格只提示或替换并说明原因（不轻易拒绝用户任务）。
- 交付正确性：用户列了 N 条要求 → 服务端生成清单 → 逐条对账 delivered/gap；**任何 gap ⇒ `report_complete=false`**，不能因部分失败丢掉全部，也不能谎称完整。这是 DeepClin `request_coverage + delivery` 的核心思想（Day14 实现你的最小版）。

## 官网为主（先读 + 官方 lab）

- Pydantic 2.x：嵌套模型、discriminated union、validator（<https://docs.pydantic.dev/latest/>）
- LangChain 1.x Structured output：模型输出受 schema 约束的工具/JSON（<https://docs.langchain.com/oss/python/langchain/structured-output>）
- JSON Schema 基础：用 schema 生成前端类型/菜单的常见做法
- LangSmith Evaluation（指标/断言思路可复用于配置规则评测）
- **今日 lab**：`labs/04_structured.py` 加一个 `ReportDefinition`/`ChartSpec` 嵌套 Pydantic 模型 + 校验器单测（不用模型也能测）。

## 对照 DeepClin

- `reports/registry.py`：`Report`/`ReportQuery`/`ReportMetric`/`Layout*/ParameterSpec`；`broken` 列表；`search/run/complete_report`；KPI 只允许引用无 groupBy 标量查询。
- `reports/rules/README.md` + `engine.py`：编排顺序与 `assert_prepared_query/assert_prepared_report`（防绕过准入直接执行）；`rules/charts.py`、`adjudication.py`、`visual_quality.py`、`display_order.py`；`rules/design/policy.json` 单一配置源。
- `reports/catalog/03/05.yaml`（报告样例）；`ideep-demo/scripts/sync-report-design.mjs`、`src/lib/reportDesign/*.generated.json`、`yarn design:check`。
- 思考：为什么 `prepare_execution` 不执行查询？为什么规则包不负责权限/SQL/持久化？

## AI 编程怎么用

- 让 AI 先读你的 Pydantic schema，生成**反例清单**（坏 YAML/悬空引用/指标引用带 groupBy 的查询/越界阈值）和对应加载测试；你审每条规则是不是“确定性必要”。
- 让 AI 设计选图 fitness 表与测试矩阵（给定 shape 断言 kind）；要求它**只改后端 policy.json 唯一手改源**，前端快照由脚本生成。
- 让 AI review：是否出现第二份阈值/规则副本（提示词/前端/后端）？是否把“安全阻断”和“提示建议”混为一谈？你决定分级。

## Capstone 今日增量

1. `src/agentlab/reports/`：`ReportConfig` Pydantic 模型（queries/metrics/layout/parameters） + YAML 加载 + 逐条 plan 过 Day4 校验器 + 引用交叉校验；`agentlab reports` CLI（坏配置退出码 1）。
2. `src/agentlab/rules/`：`engine.py`（validate/prepare/decide/normalize）、`charts.py`（图型注册与 shape 推断）、`design/policy.json`（阈值）；选图与策略测试。
3. `scripts/sync_policy.py`：从后端 policy 生成 `web/src/generated/policy.json` + hash；`--check` 防漂移。
4. `run_report` 工具接入 + `report` 事件（metrics/layout/query_ids 可回溯 `[Qn]`）；`search_reports` 关键词检索。
5. 测试：坏 YAML 报错清单、KPI 非标量引用拒绝、每条报告真实跑通、policy 快照同步检查。

## 验收 & 自查

- `uv run agentlab reports`；`uv run pytest tests/test_reports.py tests/test_rules.py -q`。
- 能回答：① 为什么阈值/选图/安全裁决不能放提示词？② `prepare_execution` 与执行/保存解耦的意义？③ 前后端如何避免两份真相（共享包 vs 生成快照 vs API 下发）各自优劣？④ “数据安全阻断”和“可读性建议”边界在哪？⑤ 怎样从代码证明某 KPI 能回指某条查询？
