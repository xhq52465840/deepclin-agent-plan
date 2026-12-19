# 踩坑与 FAQ（feature/wulei + Capstone 实战）

## A. DeepClin 本地运行

### 1. 报「多工作空间绑定要求先迁移到 v2」或缺 `DEEPCLIN_CLICKHOUSE_DSN`
`workspaces.yaml` 默认空间 `ops` 连 ClickHouse；默认 `var/` 组合要求 v2。本地学习在 `deepclin/.env` 加：
```dotenv
DEEPCLIN_DATA_DIR=var-local
```
走兼容单空间 + 内置演示包 + DuckDB。以后练多空间再配 DSN 并 `deepclin migrate workspaces --config workspaces.yaml --initialize`。

### 2. 前端一直 `Offline demo`
先访问 `http://127.0.0.1:8000/api/health`；检查端口/代理 `DEEPCLIN_API_TARGET`；页面探活只在加载时做，刷新页面。

### 3. `deepclin ask` 模型报错 / 很慢
`.env` 配 `DEEPCLIN_MODEL`（`provider:model`）及对应 key/base_url；`openai:` 兼容端点走 Chat Completions（代码已强制 `use_responses_api=False`）。单问 15–90s、带验证 3–4.5 分钟属正常；`pytest` 全离线不需要 key。

### 4. `deepclin reports` 退出码 1
报告 YAML 有校验失败（表/列/枚举、标识列分组、metrics 引用非标量、layout 引用不存在等）。看它打印原因，修完再跑；亦可 `uv run pytest tests/test_reports.py`。

### 5. 前端测试
- 纯 Node：`node tests\live-stream-final.test.mjs`、`node tests\flow-requests.test.mjs`
- 浏览器 `.browser.mjs`：需要本机 Chrome + dev server（`FLOW_BASE_URL` 默认 `http://127.0.0.1:5174`）+ `yarn install`
- `yarn design:check` 失败 = 前端快照落后于后端 `rules/design`；改后端后 `yarn design:sync`，不要手改 `.generated.json`

## B. Capstone（LangGraph/LangChain）高频坑

### 6. `ScriptedModel` 被 LangSmith/序列化弄坏
脚本别用迭代器，用 `list + index`（LangSmith 序列化时会遍历迭代器导致耗尽）；`bind_tools` 要返回 self；`_stream` 同时 yield `tool_call_chunks` + `on_llm_new_token`。

### 7. `astream` 收不到自定义事件
工具里必须用 `runtime.stream_writer({...})`（或对应写入方式）发事件；`stream_mode` 要包含 `"custom"`。子 Agent 的事件带 `namespace` 非空，`subgraphs=True` 才拿得到。

### 8. `interrupt` 恢复不了 / 重启丢状态
- 必须 `compile(checkpointer=...)`，且恢复时用**同一 `thread_id`**
- 第一轮 invoke/astream 返回中带中断信息；恢复用 `Command(resume=...)`
- 中断前已发生的副作用要幂等/写审计；进程重启要保证 DB 持久化（SqliteSaver 文件路径/Postgres）
- 节点里不要放不可序列化对象到 state；用 `context=`/依赖注入

### 9. 并行分支结果互相覆盖
State 字段需要 reducer（如 `Annotated[list, add_messages]` 或自定义 `operator.add`/合并函数）；`Send` 扇出时每个分支只返回要合并的增量。

### 10. 上下文越跑越长 / token 爆
- 限制 tool 输出体积（截断给模型的 rows）
- 中间件 `wrap_model_call` 裁剪旧 tool 结果（保留摘要），保证 `tool_call` ↔ `ToolMessage` 配对
- 别把大 JSON/SQL 结果反复塞进消息；给 `[Qn]` 引用+简短摘要
- 静态前缀（system/工具 schema）放前、动态内容放尾（caching）

### 11. `middleware` 重试/降级踩坑
- 重试应只包模型调用（`wrap_model_call`），别让 `before_model` 的权限检查重复执行/出副作用
- 子 Agent 里 `Runtime` 读不到正确 agent 名 → 构造时显式传 `actor`
- 降级返回要明确标记 degraded，并确保上层不会把它当完整结果

### 12. SQLite / 并发
- WAL 模式 + 单写者；长事务别包住 SSE 流
- 同 session 加 `asyncio.Lock`；不同 session 的 DB 写入用短事务/队列
- 多 worker 或生产环境：checkpoint/audit/store 上 Postgres

### 13. SSE
- 反向代理必须关缓冲（`proxy_buffering off` / `X-Accel-Buffering: no`），读超时调大
- `TextDecoder(stream:true)` 处理跨 chunk 多字节；按空行分帧
- 取消：客户端 abort + 服务端任务取消 + 锁释放 + 审计，三处齐

### 14. Pydantic 结构化输出与修复循环
- Op 用 discriminated union（`Field(discriminator="op")`），校验错误要包含 step index + 字段路径 + 可用值
- 修复最多一次，重试次数纳入预算；别让模型无限自修
- “能力清单/词表”从同一 schema 生成，避免 prompt/前端/代码三份漂移

### 15. 评测不可靠
- 断言结构化事件（路径/表/引用/预算/权限/complete），少断言文案
- 单测全离线（ScriptedModel），真实模型只用于 eval 且有 `repeat` 统计
- 评测失败先回放事件流判“模型波动 vs 代码回归”
