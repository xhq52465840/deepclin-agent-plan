# Day 11 — 安全模型、权限与多租户：不可信输入的边界设计

## 今日核心（先讲透）

### 1. 四种“不可信”与对应防线
| 不可信对象 | 典型攻击 | 正确防线（不是提示词） |
|---|---|---|
| 用户输入 | 越权查表/查他人项目/诱导导出敏感列 | 认证→Principal/Scope→执行层注入行过滤与字段披露规则；越权在进入模型前 403 |
| 模型输出 | 幻觉字段/写危险 SQL/调用越权工具/编造引用 | 只允许结构化 plan/ops；schema+政策校验器；工具白名单与授权；引用核对；拒绝留审计 |
| 检索文档/数据 | Prompt Injection（“忽略以上指令…”） | 文档只作为数据输入；规则在代码；工具权限/审批不因文本放宽；输出 guardrails |
| 外部工具/子进程 | 命令注入/路径遍历/数据外泄 | 最小能力（最好无任意执行）；白名单参数；沙箱/只读账号；审计与配额 |

- **安全在架构，不在提示词**：模型拿不到 SQL 工具/连接串（结构性防御）；子 Agent 工具面裁剪但共享同一执行层；工具调用经过授权 wrapper；敏感列默认最低披露。
- **字段级安全**：声明式 `allow/deny/require` 规则；默认聚合/脱敏（如 hmac 稳定匿名），`disclosure: raw` 需显式授权且范围覆盖整个请求；**回放/历史/缓存/模型上下文都要按当前许可复核**（撤权后不能再读旧敏感结果）；管理员不自动获得新许可。
- **认证与密钥**：演示 header 只能可信网络；生产用 OIDC/JWT 或 LDAP/local + 签名 HttpOnly Cookie；secret 不进日志/入库（Token 只存哈希）；验证/脱敏/CSRF/CORS 明确。
- **滥用防护**：轮次查询/工具/模型调用预算、超时、并发上限、单用户配额、审计追踪；拒绝信息不回显敏感结构（隐藏表只报“有哪些域”）。

## 官网为主（先读 + 官方 lab）

- FastAPI Security：Dependencies/OAuth2/JWT/Cookies/中间件（<https://fastapi.tiangolo.com/tutorial/security/>）
- OWASP LLM Top 10（Prompt Injection / Insecure Output Handling / Excessive Agency / Sensitive Info Disclosure）
- MCP 官方规范与安全章节（<https://modelcontextprotocol.io/>）：工具授权/传输/信任边界
- Pydantic 安全校验/枚举；JS 侧 XSS/输出编码基础
- **今日 lab**：给 `labs/02_tools.py` 加一个“按 Principal 过滤可见工具/行”的最小权限 wrapper + ScriptedModel 越权测试。

## 对照 DeepClin

- `auth.py`：demo/ldap/local/mixed 模式；PBKDF2 哈希；签名 Cookie；角色按请求解析。
- `security.py`：`Principal`（roles/grants/projects/permissions）、`Scope`、`allowed_projects`；演示用户差异（`cra.li` 限 2 项目）。
- `query/validator.py`（权限标签）+ `executor.py/sqlgen.py` 行级过滤注入；`field_policy.py`/`results_security.py` v3 声明式字段安全与 hmac 匿名；冻结/历史/回放/缓存复核。
- `platform/access.py` 每请求授权（主题/项目范围/有效期/组/管理员）、`platform/shares.py` 分享（撤销/过期/锁参数/作者或查看者运行）；`handoff/` 最小暴露面 MCP。
- `README.md` 安全/登录/字段安全章节；`tests/test_security_closure.py`、`test_results_security_v3.py`。

## AI 编程怎么用

- 让 AI 按 STRIDE + OWASP LLM Top10 做**威胁建模草稿**（资产/信任边界/威胁/缓解/残留风险）+ ≥20 条红队用例；你裁定真实风险与优先级，拒绝泛泛清单。
- 让 AI 生成越权/注入/脱敏/撤权回放/日志泄露测试；要求每条有可复现输入和断言；让 AI 扮演攻击者尝试绕过你的授权 wrapper。
- 让 AI 审查代码：权限是否只在 API 层检查而执行层未强制？是否把敏感值放进了日志/审计/prompt？是否可经缓存/回放绕过撤权？你最终签字。

## Capstone 今日增量

1. `src/agentlab/security.py`：`Principal(user_id,roles,grants,projects,permissions)`、`Scope`、认证依赖（demo header + API key 或 signed cookie）；未认证 401、无权 403 在进入 agent 前发生。
2. 行级过滤：`sqlgen/executor` 统一按 `Scope` 注入 `scope_column` 条件（所有工具/子 Agent 绕不开）。
3. 字段策略：`catalog` 列敏感级 + restricted；普通角色只能聚合/不可投影；`disclosure: raw` grant 才返回原值，否则 `hmac_mask(value)`；历史/回放读也复核当前权限。
4. 工具授权：`wrap_tool_call` 检查所属权限（`data:query`/`knowledge:search`/`memory:write`），未授权给可读拒绝而不是异常。
5. 配额与投毒：turn 预算/单用户并发；RAG 投毒文档测试（工具权限不升级、系统提示不回显）；结构化日志脱敏。
6. 测试：`test_auth_required`、`test_cross_tenant_row_filter`、`test_raw_requires_grant`、`test_tool_denied`、`test_revoked_grant_blocks_replay`、`test_injection_no_escalation`、`test_logs_redacted`；写 `docs/threat-model.md`。

## 验收 & 自查

- `uv run pytest tests/test_security.py -q` 全绿。
- 能回答：① 为什么“不给模型 SQL/连接串”是最高杠杆防御？如果必须开放自由 SQL 要加哪些层？② 为什么字段权限要在历史/回放/缓存复核？③ 作者运行分享 vs 查看者运行分享的风险差？④ 为什么管理员不应自动获得 raw 披露？⑤ 写操作的 HITL/幂等/审计怎么组合？
