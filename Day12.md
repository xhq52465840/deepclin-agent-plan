# Day 12 — 服务化、并发、SSE 部署与 CI 回归

## 今日核心（先讲透）

### 1. 从“脚本”到“服务”的六件事
- **生命周期**：lifespan 里初始化依赖（DB/种子/配置校验/报告加载）；`/health`（进程活着）+ `/ready`（依赖就绪）；优雅关闭（取消进行中 turn、释放锁、flush 审计）。
- **请求上下文**：认证/workspace 等放 request context（`Depends` + `ContextVar`），不用模块全局；依赖注入让测试可替换。
- **并发与取消**：同 session 串行锁、全局并发信号量、取消接口与断连感知（取消任务→释放锁→写 `turn_cancelled`）；SSE 连接断开不能造成半写/泄漏。
- **SSE 代理**：反向代理必须 `proxy_buffering off`、增大 read/send timeout；响应带 `X-Accel-Buffering: no`/`Cache-Control: no-cache`；否则流被攒着不下发。
- **持久化与配置**：数据目录挂卷（不挂=每次发布清零）；SQLite 适合单实例，多 worker 需 Postgres（checkpoint/审计/Store）；配置全部 env，不把密钥写镜像。
- **可观测与 CI**：JSON 结构化日志带 request/turn/session/user/actor/耗时并脱敏；trace_id 贯通；镜像多阶段且可复现（锁文件）；CI 跑离线测试 + 前端单测 + 离线 eval + 配置快照检查。

### 2. 常见失败模式
- 线程/任务串台（全局变量存当前用户/runner）；取消只 abort 前端不取消后端；模型/DB 慢请求占满 worker；日志打印 prompt/key；容器里 SQLite 写在只读层；健康探针太早导致 K8s 重启循环；eval 在 CI 调真模型烧钱且不稳定。

## 官网为主（先读 + 官方 lab）

- FastAPI：Lifespan、Dependencies、Middleware、Testing（<https://fastapi.tiangolo.com/>）
- sse-starlette：断连/取消、事件格式（<https://github.com/sysid/sse-starlette>）
- Docker：多阶段构建/非 root/缓存/健康检查；nginx `proxy_buffering`/超时配置
- 12-factor app（配置/日志/进程）；LangSmith tracing 生产注意（超时/降级/隐藏输入输出）
- **今日 lab**：把 `labs/07_streaming.py` 的事件流包一个最小 FastAPI SSE 端 + nginx 配置片段验证不缓冲（本地 uvicorn 即可先跑）。

## 对照 DeepClin

- `api/app.py`：`create_app`、`app.state.bundles`、HTTP middleware（workspace/身份/ContextVar）、`Depends(get_runner/principal/...)`；`@app.post("/api/chat")` `EventSourceResponse` + `app.state.chat_tasks` 取消语义注释；`/health` 别名。
- `Dockerfile`、`.gitlab-ci.yml`、`deepclin/README.md` 部署/探针/PVC/Ingress（`rewrite-target`、`proxy-buffering: "off"`、超时 3600）章节。
- `platform/`：多空间/迁移/布局/用量恢复运维边界（了解即可）；`observability.py` 非阻塞 tracing。

## AI 编程怎么用

- 让 AI 对照 FastAPI/Docker/nginx 官方文档查你的配置坑（CORS、lifespan、SSE 头、卷权限、探针启动延迟、多阶段构建）。
- 让 AI 写并发/取消/重启/日志脱敏测试（`httpx.AsyncClient` 并发多个 SSE、cancel 后立即重发、重启后继续会话）。你审“测试是否真的走 HTTP 入口，而非直接调函数”。
- 让 AI review：是否存在全局可变状态/阻塞事件循环的同步 I/O/未关闭的生成器/日志泄露密钥？修复后补测试。

## Capstone 今日增量

1. `api.py` 加固：lifespan 初始化（建库/加载 reports/校验配置）；`/health` `/ready`；统一错误模型；request id 入响应头与日志；per-session 锁 + 全局并发信号量；取消接口与 shutdown 优雅取消。
2. 部署：`Dockerfile`（uv 多阶段、非 root）、`compose.yml`（app+volume，可选 postgres）、`deploy/nginx.conf`（SSE 不缓冲示例、超时、`X-Accel-Buffering` 配合）。
3. 可观测：JSON 日志（含 session/turn/user/actor/tool/elapsed_ms，脱敏）；轻量 counters/`/metrics`；LangSmith 开关与降级。
4. CI 脚本 `scripts/ci.*`：`uv run pytest` + 前端测试 + 离线 eval + policy 快照 check。
5. 测试：`test_concurrency_turns_no_crosstalk`、`test_cancel_releases_lock`、`test_restart_resumes_session_and_replay`、`test_logs_redact_secrets`。

## 验收 & 自查

- `uv run pytest -q`；本地 uvicorn/curl SSE；有 Docker 则构建镜像跑 healthcheck。
- 能回答：① lifespan 里做什么、为什么探针要有初始延迟？② ContextVar/Depends 解决什么、全局变量会怎么串？③ 取消/断连的 4 个收尾动作？④ SSE 经过 nginx 被缓冲/掐断怎么排查与配置？⑤ SQLite 什么时候必须换 Postgres？⑥ CI 如何既稳定又覆盖真模型风险？
