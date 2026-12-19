# Day 4 — 受约束生成与安全执行层（QueryPlan → 校验 → SQL → 执行 → 审计）

## 今日核心（先讲透）

### 为什么“让模型输出结构化 QueryPlan，而不是 SQL”
- **不可信生成**：LLM 输出本质是概率文本；SQL 字符串既包含结构（表/列/连接）又包含值/语义。直接执行等于把权限与数据边界交给概率模型。
- **控制面集中于执行层**：结构化计划让程序在“执行前”统一做：目录白名单、列存在/敏感级、外键限定 join、粒度与聚合强制、fanout 放大检测（`count`/`sum` 会被行重复放大）、小单元抑制、值/枚举校验、行级权限注入、参数化 SQL、只读/超时/行数上限、预算/去重/审计。
- **可修复错误设计**：校验失败返回的是**给模型的修正提示**（可用列、合法枚举、可经哪张表中转、改用 countDistinct…），不是堆栈；这样模型能在一轮内自我修复，同时原始拒绝也留审计。
- **计划是可审计/可回放的最小事实**：结构化 plan + 实际 SQL + applied_filters + rows + actor；`[Qn]` 引用编号让答案每个数字可回指；同轮同计划去重复用（不占额度）。
- **语义坑**：合格 schema ≠ 可执行：比如两张明细表都挂同一受试者时 join 会把行放大；受试者级表必须聚合；标识列只能 `countDistinct`；准标识不能分组。校验器是**政策引擎**不是 JSON schema 校验。

## 官网为主（先读 + 官方 lab）

- LangChain 1.x：Tools（结构化参数/工具返回错误）、Structured output（Pydantic schema 生成/校验）
  <https://docs.langchain.com/oss/python/langchain/tools> · <https://docs.langchain.com/oss/python/langchain/structured-output>
- Pydantic 2.x：模型校验、枚举、discriminated union（<https://docs.pydantic.dev/latest/>）
- DuckDB Python 文档：参数绑定（`?`）与只读连接（<https://duckdb.org/docs/>）；SQLite 参数化基础
- OWASP LLM Top 10：Insecure Output Handling / Excessive Agency（理解“模型输出不可信”）
- **今日 lab**：`labs/02_tools.py` 扩展：写一个 `query_db(plan: PydanticModel)` 工具 + ScriptedModel 测试“非法 plan→返回修复提示→模型改对再执行”。

## 对照 DeepClin（看取舍与可测试性）

- `query/plan.py`：`Filter/Aggregate/Window/Join/QueryPlan/ChartHint` 字段设计（含 windows 子集约束、子计划 `from`、`min_subjects`）。
- `query/validator.py`：按方法读 `_table/_joins/_derived_join/_check_fanout/_shape/_small_cells/_window/_aggregate`、递归子计划、值校验；看它如何生成带修复建议的错误。
- `query/sqlgen.py` + `dialect.py`：标识符只来自目录、值全部参数绑定；windows 外包 `OVER (PARTITION BY ...)`；`min_subjects → HAVING COUNT(DISTINCT ...) >= ?`；跨方言差异集中。
- `query/executor.py`：预算分池（主/子/单子/被拒）、同计划复用、权限注入、只读/超时/行数、审计写入、`[Qn]`。
- `tests/test_query_layer.py`：测试名就是规则清单；重点看每个非法用例的期望报错文本。

## AI 编程怎么用

- 让 AI 先输出《校验规则-反例-修复提示》矩阵（≥10 条），逐条你审“为什么需要这条、漏掉会怎样”，再决定实现顺序。
- 让 AI 写测试而不是先写实现：每条规则至少一个合法/一个非法；SQL 生成测试必须**断言 SQL 文本中不出现任何值字面量**（防参数绑定被绕过）。
- 让 AI 扮演攻击者：给你构造越权/放大/绕过（子计划/别名/windows/having/join 中转）的 plan，要求在你的校验器上被拒。**禁止**让 AI 用“SQL 关键词黑名单”替代结构化校验。

## Capstone 今日增量

1. `src/agentlab/query/catalog.py`：自造演示表（subjects/visits/labs）与列元数据（类型/枚举/敏感级/外键/权限/scope_column）。
2. `plan.py`：QueryPlan 子集（Filter/Aggregate/Join/OrderBy/having/limit + 可选 windows/子计划）。
3. `validator.py`：≥8 条规则（白名单+权限、列消歧、外键 join、fanout 两类、受试者级必须聚合/标识列限制/准标识不可分组、枚举/类型校验、`min_subjects`、输出列校验）；失败返回带修复提示的结构化错误。
4. `sqlgen.py`（只出参数化 SQL）+ `executor.py`（预算/去重/超时/行数/Scope 行过滤注入/审计写入/QueryOutcome）。
5. 测试：15+ 校验器单测、SQL 无字面量测试、权限注入测试、去重复用测试、ScriptedModel `run_query` 事件断言。

## 验收 & 自查

- `uv run pytest tests/test_query_layer.py -q` 全绿。
- 能回答：① 为什么不能“直接接受 SQL + 关键词校验”？② fanout 为什么只允许 `countDistinct/min/max`？③ 值参数绑定 vs 标识符来自目录分别防什么？④ 被拒计划为什么也占预算并留审计？⑤ 如果换 ClickHouse/Postgres，哪些抽象（`dialect`/`DataSource`）能复用而不复制 validator？
