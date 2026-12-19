# Day 10 — 前端流式协议、纯 reducer 与回放一致性

## 今日核心（先讲透）

### 1. 事件协议是系统契约（比组件更重要）
- 事件必须是**判别联合**（type + payload），带关联键（`tool_call_id`/`session_id`/`turn_id`）、序号/顺序语义、一次终态（`final` 或 `error`）、取消语义；载荷最小化（只带视图与证据需要，不放敏感原始行）。
- 前后端共用同一份契约类型（后端 Pydantic/手动 mirror 到 TS；进阶用 JSON Schema 生成）；**协议演进**需版本/向后兼容（新增可选字段）。
- 流式处理链路：`fetch` + `ReadableStream` + `TextDecoder(stream:true)` → 跨 chunk 多字节安全 → 按空行分帧 → `data:` 多行拼接 → JSON 解析 → 事件；`AbortSignal` 取消；错误码映射（401/403/409/500）。
- **取消必须两端协同**：前端 abort 只是断开连接；服务端要感知取消 → 取消任务 → 释放会话锁 → 写审计 `turn_cancelled`（否则资源泄漏/锁死）。

### 2. 纯 reducer：一套状态机吃实时与回放
- `applyEvent(state, ev) -> newState` 纯函数、无副作用、不可变更新；实时流就是循环 apply；历史回放就是同一组事件循环 apply。这样 **UI 可回放、可单测、协议回归可断言终态深相等**。
- 状态建模：`steps`（按 `tool_call_id` 归并 tool/query/report/knowledge）、`liveText`、`evidence`、`report`、`activity`（progress 临时态，不进最终快照）、`final`（答案/引用/未验证引用/性能/complete+gaps）。
- 视图派生与契约分离：`flow-summary` 这类汇总函数把原始事件转视图模型（组件不直接读原始事件），错误码/规则名→业务文案映射（`flow-messages`），不把内部 code 泄露给业务用户。
- 安全/健壮：模型/工具文本是不可信 HTML（Markdown sanitize、链接协议白名单、防 XSS）；大表格虚拟化/分页；窄屏响应式；`prefers-reduced-motion`；乐观 UI 与服务端终态冲突要以 server `final` 为准。

### 3. 前端工程验证方式（你本来就强，但要做到可回归）
- 不启动浏览器的纯测试：Node `node:test` 或 Vitest 直接 import TS（esbuild bundle，参考 `flow-requests.test.mjs`）测 reducer/parser/flow-summary；浏览器 `.browser.mjs`（Playwright）测关键交互路径。

## 官网为主（先读 + 官方 lab）

- WHATWG HTML Spec / MDN：Server-Sent Events（帧格式、`data:`、空行、`event:`/`id:`/retry、EventSource vs fetch stream）
- React 19 官方：reducer/`useSyncExternalStore`/并发 UI 基础；`AbortController`
- LangGraph Streaming 语义（理解事件来源：custom/messages/updates）
- FastAPI/sse-starlette（后端帧格式对齐）；esbuild/node:test 文档
- **今日 lab**：`labs/07_streaming.py` 产出的事件 JSON 导出喂给你的前端 reducer 测试（离线 fixture 驱动）。

## 对照 DeepClin

- `ideep-demo/src/lib/live/types.ts`：`LiveEvent` 联合 + `QueryEvent/ReportEvent/FinalEvent/ReportLayout`；`client.ts: streamChat`（SSE 解析/abort/401 事件）、`workspace.ts`、`settings.ts`、`chatStop.ts`。
- `reduce.ts`：`newLiveTurn/applyEvent/settle/toQueryResult/toChartHint/currentActivity`；**实时与历史回放共用**。
- `lib/live/generationFlow.ts` + `lib/flow-summary.ts` + `lib/flow-messages.ts`：拉取/轮询 `/flow`、事件→视图模型、内部码→业务文案；`docs/branch-port/flow-redesign-review.md`。
- `tests/live-stream-final.test.mjs`、`tests/flow-requests.test.mjs`（esbuild+node:test 风格）；`ReportLayoutView.tsx`、`panelInteractions.ts`（纯视图交互 vs 请求后端）。

## AI 编程怎么用

- 让 AI **先写协议兼容性/边界测试**：把 SSE 流按 1 字节/多字节边界切块、空行、注释、`data:` 多行、取消、401/409；测试 reducer 对乱序/重复 `tool_call_id` 的归并；测试 live 与 replay 终态深相等。
- 让 AI 只生成“纯逻辑”（parser/reducer/flow-summary）和测试，UI 组件/样式你主导（你是资深前端）；AI 不得绕开契约直接在组件读原始事件。
- 让 AI 做安全 review：Markdown XSS、链接协议、错误消息泄露、长列表性能；生成修复建议和测试。

## Capstone 今日增量

1. `capstone/web/`（Vite+React+TS 薄客户端）：
   - `src/protocol.ts`（事件 union 类型，与后端对齐）+ `src/sse.ts`（健壮解析器 + AbortController）
   - `src/reducer.ts`（纯状态机：steps/answer/evidence/report/activity/final；`replay(events)` 与实时共用）
   - `Chat.tsx`（发送/停止/步骤/答案/证据卡）、`History.tsx`（会话列表+回放）；消费 Day8 `policy.json` 快照
2. 测试：`reducer_live_vs_replay`、`reducer_tool_call_id_pairing`、`sse_parser_split_chunks_multibyte`、`cancel_aborts_and_server_releases`（配合后端取消测试）。
3. 若后端事件字段有变，同步更新协议类型/测试/`docs/event-protocol.md`（契约驱动）。

## 验收 & 自查

- 前端测试通过；`tsc --noEmit`/构建通过；浏览器 live 对话、停止、历史回放可用。
- 能回答：① 为什么 reducer 必须纯函数、状态不可变？② SSE 解析最容易错的 3 个边界？③ 取消为什么必须服务端也处理？④ `tool_call_id` 如何解决步骤并发/归属？⑤ 如何防“模型输出 XSS/内部码泄露/回放不一致”？
