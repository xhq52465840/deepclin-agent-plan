# Day 15 — 交付评审、方法论沉淀与独立开发路线

## 今日核心（先讲透）

### 1. 交付不是“代码能跑”，是**可理解/可复现/可评测/可演进**
- 文档是接口：README（定位/架构图/快速开始/配置表/API/限制）、事件协议（契约/顺序/取消/回放）、威胁模型（资产/信任边界/威胁/缓解/残留）、ADR（决策+放弃方案+失效条件+证据）、评测报告（方法/结果/失败分类/波动）、retro（踩坑/20 条可迁移判断）。
- 代码评审（资深视角）：正确性/边界；并发/取消/超时/资源；安全（越权/注入/泄露）；契约漂移（事件/类型/快照）；测试质量（是否断言行为、是否离线、是否覆盖失败路径）；可观测/部署可复现。
- **可迁移方法论**：
  1. 先契约后实现（schema/事件/权限/失败语义）；
  2. 模型只出结构化意图，安全/权限/执行/审计在代码层强制；
  3. 一切横切逻辑用 middleware/管道组合（可测试、可排序）；
  4. 实时与回放共用纯 reducer + 同构事件；
  5. 状态/持久化/审计/证据四者分离；
  6. 规则与阈值确定性、单源、快照防漂移；
  7. 评测断言行为而非文案，离线脚本测试 + 真模型抽样；
  8. 失败降级可解释，部分交付不谎称完整；
  9. AI 负责加速与自查，你负责架构、契约、评审与取舍。
- **独立做下一个项目**：先定域与用户任务 → 列“能力边界 + 数据/权限/失败面” → 选编排（create_agent/deepagents/StateGraph/混合）→ 先搭 ScriptedModel + 契约测试 → 沿五闭环逐步加 -> 评测/部署 -> 再迭代；框架只是实现手段，不被 API 绑死。
- 源码/扩展能力：能读 LangChain/LangGraph/deepagents 源码找 hook/扩展点（自定义 Checkpointer/Store/Middleware/MCP），这是从“使用者”到“架构师”的分界。

## 官网为主（先读 + 官方资料）

- 官方仓库 release notes/迁移指南（LangChain 1.x、LangGraph 1.x、deepagents 0.7.x）：确认你用的是当前 API，记录你遇到的坑
- LangChain/LangGraph/deepagents 文档的 Best practices / Production 章节；LangSmith 生产部署与数据隐私（HIDE_INPUTS/OUTPUTS）
- 官方示例仓库 `open_deep_research`、`deepagents` examples：对比你的架构取舍
- 进阶挑战清单里的源码/内核主题（见 [进阶挑战.md](./进阶挑战.md)）

## 对照 DeepClin

- 把 15 天全部对照一遍：五闭环每个点在哪、测试在哪、文档/设计记录在哪；`docs/branch-port/real-run-questions.md`、`port-report.md` 里体现的工程协作/取舍方法。
- 记录“我选择不同做法”的地方与理由（例如你做了 Store 长期记忆、StateGraph 工作流、字段策略；DeepClin 有工作空间/授权/规则包/移交 MCP 等）。

## AI 编程怎么用

- 让 AI 做最终 review：按资深 checklist 审你的代码/文档/测试；让它模拟面试官/客户追问 10 个尖锐问题（越权、幻觉、成本、并发、回滚、升级），你逐一回答。
- 让 AI 生成“文档一致性检查”：事件协议 vs 代码类型 vs 前端类型；README 命令是否真能跑到；ADR 结论是否和实现一致；你修正。
- 让 AI 帮你整理《可迁移的 20 条判断》草稿，但每条必须换成你自己的话并用 Capstone 代码佐证。

## Capstone 今日交付

1. 文档齐套：`README.md`、`docs/event-protocol.md`、`docs/threat-model.md`、`docs/adr-*.md`（≥4）、`docs/eval-report.md`、`docs/retro.md`。
2. 代码/CI 收口：`uv run pytest` 全绿；前端测试/构建；`scripts/ci.*` 可一键跑；镜像可构建（无 Docker 则本地 uvicorn 验证 README 命令）。
3. 演示 30 分钟（按脚本）：混合问题流式 → 证据/引用 → 停止/取消/重试 → 回放一致 → 越权/字段披露 → 报告 YAML + 自然语言 ops 改配置 → 故障/eval 摘要 → 取舍与限制。
4. 自评 12 项（见下方）≥10 项能指到代码；从 [进阶挑战.md](./进阶挑战.md) 选 ≥6 项（若计入架构师级）有 ADR+测试/数据证据。

## 允许复制到下一个项目的最小骨架（去掉业务）

```
core/        # 通用：llm.py, events.py, runner.py, audit.py, middleware/*, security/*, api.py
query/       # 域适配：catalog.py, plan.py, validator.py, sqlgen.py, executor.py
knowledge/   # RAG + memory
rules/       # 你的确定性策略/配置
web/         # 薄客户端 + 契约类型
evals/ tests/ docs/ deploy/
```

## 自评（12 项，需在 Capstone 指出位置）

- [ ] `init_chat_model` 多 provider/超时/重试/流式配置
- [ ] `@tool` + ToolRuntime + 权限 + 事件输出
- [ ] `AgentMiddleware` 上下文注入/预算降级/工具拦截
- [ ] deepagents 多子 Agent 隔离 + 共享约束
- [ ] 手写 StateGraph 条件边/Send/Command/interrupt/Store
- [ ] `astream` 归一化事件 + FastAPI SSE + 取消 + 并发锁
- [ ] checkpointer 持久化 + 审计日志/哈希链 + 回放投影 + 引用核对
- [ ] 结构化输出/修复循环/能力单一来源/impact/修订线程
- [ ] 安全：认证/行过滤/字段披露/工具授权/注入测试/日志脱敏
- [ ] 上下文工程：截断/裁剪/摘要/prompt caching/RAG 引用
- [ ] 评测：ScriptedModel 单测 + golden cases + 故障注入 + 指标
- [ ] 部署：容器/卷/健康检查/SSE 代理/配置密钥/CI

## 验收 & 自查（最后 5 问）

1. 客户明天接真实数仓：步骤？（数据包/目录→审粒度敏感级→主题/reports→权限→评测）
2. 客户问“模型胡编数字怎么办”：从哪几层回答？（无 SQL 工具、结构化计划+校验、权限注入、引用核对、小单元抑制、审计回放、评测集）
3. 为什么叫 Data Agent 不是 chatbot+SQL？（口径/治理报告、证据链、可回放、可控编辑、评测闭环）
4. 去掉 DeepClin，你能多快重新搭一个最小可用版本？哪些模块可复用、哪些必须按域重写？
5. 你下一步最想攻哪个进阶方向（框架内核/分布式/安全/评测/多 Agent/数据检索/前端产品化），为什么？
