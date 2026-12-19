# Day 1 — Agent 循环、LangChain 1.x 架构与离线测试基座

## 今日核心（先讲透）

**Agent 的本质不是“调模型”，而是一个带状态和工具副作用的循环**：

```
messages(state) ──► model(bind tools) ──► AIMessage(tool_calls) ──► 执行工具 ──► ToolMessage ──► 回到 model
                                                                        └─ 直到模型输出无 tool_calls 的最终 AIMessage
```

- LangChain 1.x 把这条循环收编成 `create_agent`，把“横切关注点”（上下文注入、预算、重试、工具拦截、审计、裁剪）做成 **`AgentMiddleware`**；deepagents 的 `create_deep_agent` 在其上叠加子 Agent、skills/memory、文件系统等 harness 能力。
- LangGraph 提供底层运行时：**State（消息/字段+reducer）、图节点、checkpoint（按 `thread_id` 持久化）、`astream`（流式事件）**。`create_agent`/`create_deep_agent` 返回的其实是编译好的图。
- 工程判断：**没有确定性测试的 Agent 不能迭代**。真实模型有随机性、慢、花钱；所以第一天就写 `ScriptedModel`（`BaseChatModel` 子类，按脚本返回 `AIMessage`/`AIMessageChunk`），让循环/中间件/流式/故障全部可离线复现。
- 关键不变量：`tool_call.id` 必须与返回的 `ToolMessage.tool_call_id` 配对；工具描述与参数 schema 就是 prompt 的一部分；图状态必须可序列化。

## 官网为主（今天先读这些 + 跑官方示例）

- LangChain 1.x（当前 docs）：Overview → Quickstart → Agents（`create_agent`）→ Models（`init_chat_model`）
  <https://docs.langchain.com/oss/python/langchain/overview> · <https://docs.langchain.com/oss/python/langchain/quickstart> · Agents 章节
- LangGraph 1.x：Overview → Quickstart（State/节点/边/编译）
  <https://docs.langchain.com/oss/python/langgraph/overview>
- deepagents（0.7.x）：Overview → Quickstart：<https://docs.langchain.com/oss/python/deepagents/overview>
- LangChain Academy（免费课程）：Introduction to LangChain / Introduction to LangGraph / Introduction to Deep Agents（<https://academy.langchain.com/>，先看课程大纲）
- 官方仓库：<https://github.com/langchain-ai/langchain>、<https://github.com/langchain-ai/langgraph>、<https://github.com/langchain-ai/deepagents>
- **今日 lab**：在 `capstone/labs/01_hello.py` 照官方 Quickstart 写一个最小 `create_agent` 问答（允许照写但标注来源）；在 `labs/01_hello_deepagents.py` 试一次 `create_deep_agent`；对比两者默认差异。

## 对照 DeepClin（只带问题读）

- `deepclin/README.md`：五层架构与「一次提问的路径」——对应官方概念在生产项目落到哪些模块。
- `agent/builder.py`：`build_chat_model`（`init_chat_model` + `openai:` 强制 `use_responses_api=False`）、`create_deep_agent(...)` 参数、`checkpointer`、`context_schema`。
- `runner.py` 文件头：事件协议；`tests/conftest.py`：`ScriptedModel/scripted/ai/call`（重点看它为什么用 `list+index` 而不是迭代器）。
- 带着问题：为什么本项目要自己写 6 个 middleware？官方 quickstart 没覆盖哪些生产问题（预算/审计/权限/回放/安全）？

## AI 编程怎么用（你是负责人）

- 让 AI **先读**官方 Overview/Quickstart（贴链接/章节）再输出：Agent loop 时序图、`create_agent` vs `create_deep_agent` 差异表、当前版本 API 清单（标注来源）。**先不改代码。**
- 让 AI 对照官方示例生成 `labs/01_hello.py`，但要求它逐行解释每条消息/tool_call 结构；你运行验证后再进入下一步。
- 让 AI 帮你写 `ScriptedModel` 的草稿与测试，但 review 三点：是否真离线（不触发网络）、`_stream` 是否同时 yield `tool_call_chunks` 与 `on_llm_new_token`、`bind_tools` 是否返回 self。
- 禁止：让 AI 直接生成整个 capstone 骨架/多个模块；所有生成代码你要能口述执行流程。

## Capstone 今日增量（可运行 + 离线测试）

1. 建 `capstone/`（独立 git，`uv init --package --name agentlab`），安装依赖（langchain/langgraph/deepagents/langchain-openai/langchain-anthropic/fastapi/sse-starlette/duckdb/pydantic-settings/pytest/pytest-asyncio/httpx）。
2. `config.py`：`Settings(BaseSettings, env_prefix="AGENTLAB_")`（model/base_url/api_key/data_dir/max_rows_to_model/query_timeout_s）。
3. `llm.py`：`build_chat_model(spec, settings)`（对照 `builder.py` 的 provider 坑，timeout/max_retries/stream_chunk_timeout 可配）。
4. `tests/conftest.py`：自己实现 `ScriptedModel` + `scripted/ai/call` helper + `seen` 记录（模型实际看到的 messages）。
5. smoke test：ScriptedModel 先发一个 tool call 再最终文本，断言工具执行且最终答案正确；跑 `labs/01_hello.py`（真实模型）与 smoke test（离线）。

## 验收 & 自查

- `cd capstone && uv run pytest -q` 全绿；DeepClin 已按 `DEEPCLIN_DATA_DIR=var-local` 跑通 `pytest`/`ask`/前端 live。
- 能脱稿回答：① `create_agent` 与 `create_deep_agent` 分别多做了什么？② 消息/tool_call/ToolMessage 如何配对？③ 为什么 `ScriptedModel` 是后续 14 天的地基？④ `context=` 与 `state` 的区别是什么？
