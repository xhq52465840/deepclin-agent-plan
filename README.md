# DeepClin 15 天 · 资深前端向 Agent 工程速成（feature/wulei）

> 🌐 在线版（手机/电脑直接打开）：https://xhq52465840.github.io/deepclin-agent-plan/
> 源码仓库：https://github.com/xhq52465840/deepclin-agent-plan

> 定位：你已是资深前端，目标不是“看懂一个 demo”，而是 **15 天后能独立从零设计并交付一个完整的 LangChain / LangGraph 项目**（后端 Agent + 工具与安全边界 + 流式协议 + 持久化/回放 + 评测 + 部署，前端你本来就会）。
>
> 方法：**三条线并行** —— **① 官方文档/官方课程/官方示例（先建立正确 API 心智模型） → ② 逆向拆解 DeepClin（看生产级工程取舍） → ③ 每天并行造自己的 Capstone（`capstone/`，AgentLab，自己重写）**。只借鉴 DeepClin 设计模式，不复制代码。官方资料逐日映射见 [官方文档与案例学习路径.md](./官方文档与案例学习路径.md)。
>
> 节奏：15 天 × 4h = 60h。建议分配：**官方文档/示例 lab 0.6h + 拆 DeepClin 0.8h + 写自己的项目 2.3h + 记录 0.3h**。只读不写 = 白学。

## 👉 直接看网页版：[index.html](./index.html)（单页完整计划，一条主线 + 五闭环 + 15 天连续施工）

## 先读这 3 个（把“整体”立住）

1. [一体化总纲.md](./一体化总纲.md) —— 一个内核 + 五个闭环 + 15 天连续施工线 + AI 编程六步法 + “顶尖”标准
2. [终局蓝图.md](./终局蓝图.md) —— 15 天后 AgentLab 的完整架构、目录契约、事件协议、数据模型、验收矩阵
3. [AI编程协作手册.md](./AI编程协作手册.md) —— AGENTS.md 宪法、六步提示流、评审/红队/调试模板、防翻车清单

---

## 你学的版本是什么（来自 `deepclin/uv.lock`）

| 组件 | 版本 | 备注 |
|---|---|---|
| LangChain | **1.4.3**（core 1.6.6） | 1.x 是当前主流大版本（`v1` 是版本号不是等级） |
| LangGraph | **1.2.12**（checkpoint 4.2.0） | StateGraph/checkpointer/interrupt/streaming |
| deepagents | **0.7.21** | `create_deep_agent`/subagents/skills/memory/backends |
| langchain-openai / anthropic | 1.6.7 / 1.7.5 | 兼容端点 / Claude |
| FastAPI / sse-starlette | 0.142.2 / 3.5.0 | API + SSE |
| Pydantic / settings | 2.13.5 / 2.15.0 | 结构化 schema / 配置 |
| DuckDB / mcp | 1.5.6 / 1.30.0 | 演示数仓 / MCP |
| Python / 前端 | ≥3.11（建议 3.12）/ React 19+Vite 6+TS 5.7 | — |

> 看文档以 **docs.langchain.com 当前 1.x 文档** + GitHub 官方仓库/示例为准，不要抄 0.x 老教程。详细版本表与逐日官方阅读/示例清单见 [官方文档与案例学习路径.md](./官方文档与案例学习路径.md)。

---

## 15 天后硬性验收（你能独立做到的）

1. **框架层**：独立用 **LangChain 1.x + LangGraph 1.x（当前最新主版本；`v1` 是版本号不是等级）+ deepagents 0.7+** 搭出：工具调用循环、`AgentMiddleware` 自定义（预算/超时/上下文注入/工具拦截）、`StateGraph` 显式工作流、`checkpointer` 多轮会话、`interrupt` 人工审批、`stream_mode` 自定义事件流、子 Agent 并行/隔离上下文。
2. **工程层**：设计并实现一个完整后端：FastAPI + SSE、流式中断/取消、会话持久化与回放、审计与可追溯、结构化输出 + 校验修复循环、声明式配置/Rules 引擎、RAG（检索+引用）、Eval 集 + 脚本模型单测、Docker 部署。
3. **判断层**：能讲清什么时候用 `create_agent` / `create_deep_agent` / 手写 `StateGraph`；token 预算与上下文压缩策略；Prompt 注入与工具安全边界；LLM 可控性（模型只出结构化数据不出 SQL）；如何让流式前端与离线回放共用同一个 reducer。
4. **交付物**：`capstone/` 完整仓库：代码 + 测试 + `evals/` + README/ADR + 事件协议文档 + 部署文件 + 演示。

> **级别说明**：计划里的 `v1/v2/v3` 都是**版本号/功能代号**（LangChain 1.x 是 2025 年底的大版本重构，agent/middleware 成为一等公民；Pydantic 2.x；DeepClin 的字段安全 v3），不是“level 1”。想做**架构师/平台级**，额外完成 [进阶挑战.md](./进阶挑战.md) 里 ≥6 项（框架内核、分布式锁/队列、ABAC、红队、评测科学、Supervisor/async subagents、MCP/A2A、pgvector、成本平台等），并写成 ADR + 压测/测试数据。

---

## 为什么用 DeepClin 当“教材”

它是少见的把 Agent 工程难点都踩过一遍的真实项目（都在最新 `feature/wulei`）：
- LLM 编排：`create_deep_agent` + 6 个自定义 `AgentMiddleware`（`agent/middleware.py`）+ 3 个 verifier 子 Agent
- 流式协议：`runner.py` 的 `stream_mode=["custom","messages","updates"], subgraphs=True` + `api/app.py` 的 SSE + 前端 `reduce.ts` 纯 reducer（实时与回放共用）
- 安全边界：模型只出 `QueryPlan`（`query/plan.py`）→ 校验器（`validator.py`）→ 权限注入 → 参数化 SQL → 只读执行 → 审计哈希链
- 产品化：YAML 报告（`reports/catalog/*.yaml`）、报告编辑 Op（`reports/editor.py`）、修订线程（`revisions.py`）、规则包（`reports/rules/`）、生成依据 `/flow`（`explanation.py`）
- 可靠性：`ModelCallBudget`、`StaleResultDiet`、`model_deadline.py`、`performance.py`、`config.py` 超时/重试配置、`ScriptedModel` 离线测试（`tests/conftest.py`）

---

## 目录

| 阶段 | 天 | 主题 |
|---|---|---|
| 逆向拆解 | D1–D3 | 跑通 + 架构地图 + LangChain 工具/消息 + Middleware 与流式运行时 |
| 核心内核 | D4–D7 | 查询契约/安全执行 + 状态/持久化/审计回放 + 上下文/RAG + 多 Agent/评测/观测 |
| 产品化 | D8–D11 | 声明式配置与 Rules 引擎 + LLM 结构化编辑(Studio 模式) + 前端流式接入 + 安全与多租户 |
| 交付硬功 | D12–D13 | HTTP/SSE/部署/可观测 + 手写 StateGraph 工作流/HITL/高级模式 |
| Capstone | D14–D15 | 端到端加固 + 交付评审与独立开发路线 |

其他文件：[一体化总纲.md](./一体化总纲.md)、[终局蓝图.md](./终局蓝图.md)、[AI编程协作手册.md](./AI编程协作手册.md)、[官方文档与案例学习路径.md](./官方文档与案例学习路径.md)（版本表 + 官方 docs/课程/示例逐日映射 + `labs/` 复现清单）、[00-先懂这10个词.md](./00-先懂这10个词.md)（框架概念矩阵）、[01-第一天照着做.md](./01-第一天照着做.md)、[15天总表.md](./15天总表.md)、[进阶挑战.md](./进阶挑战.md)、[里程碑与检查点.md](./里程碑与检查点.md)、[参考资料与延伸阅读.md](./参考资料与延伸阅读.md)、[踩坑与FAQ.md](./踩坑与FAQ.md)、[进度记录.md](./进度记录.md)

---

## Capstone（每天并行造）约定

- 目录：`C:\Users\haiquan.xiang\Desktop\ideep\capstone`（你自己的独立仓库，不 import DeepClin 代码）
- 主题建议：**临床/业务数据问答 + 文档 RAG + 报告生成**（和 DeepClin 同域但自己实现，便于对照；也可换你自己的领域）
- 技术栈：Python 3.12 + uv + Pydantic 2.x + FastAPI + sse-starlette + LangChain 1.x + LangGraph 1.x + deepagents 0.7+ + DuckDB/SQLite + Pydantic Settings + pytest/pytest-asyncio
- 每天必须：**有可运行代码 + 至少 1 个不调真实模型的测试（ScriptedModel 风格）或确定性的纯函数测试**
- 不追求 UI 规模：D10 用你擅长的 React 做薄客户端（聊天 + SSE 步骤/证据 + 回放）

## 三条学习纪律

1. 读 DeepClin 时只带三个问题：**这个抽象解决了什么失败模式？如果我自己写会怎么设计？如何用 30 行最小实现验证？**
2. 每天 Capstone 验收必须是**可执行的命令/测试**，不是“看完了”。
3. 看到复杂的业务规则（如 9 条要求对账、23 种报告 Op）先抽模式，不要背业务细节。
