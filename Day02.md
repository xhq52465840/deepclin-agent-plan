# Day 2 — 工具契约、消息协议与结构化输出

## 今日核心（先讲透）

- **工具不是“函数”，是模型可见的协议**：`@tool` 从函数签名/Pydantic 模型/docstring 生成 JSON Schema；模型只看到名字、描述、参数 schema。工具描述写得含糊 → 模型乱调；schema 太宽 → 注入/误用；返回格式不稳 → 解析爆炸。
- **工具应返回“模型能修复的错误文本”，而不是抛异常**：抛异常会中断循环/触发框架重试；返回错误说明（可用列/合法值/修正建议）让模型多一轮自修，同时把原始异常留审计。
- **`ToolRuntime`/`context_schema`**：run-scoped context（用户、权限、预算、事件 writer）注入工具；它**不应进 checkpointer state**（否则序列化/并发/回放都会被污染）。
- **结构化输出 = 约束生成**：`with_structured_output(PydanticModel)`（底层通常走 tool calling 或 JSON mode）；但**schema 合法 ≠ 业务合法**——程序必须再校验（枚举/业务引用/安全），失败把结构化错误回传，有限次修复（通常 1 次）。
- **消息协议细节**：`AIMessage.tool_calls[i].id` 必须与 `ToolMessage.tool_call_id` 一致；一个模型消息可有多个 tool_calls（并行）；流式时参数分片到达（`tool_call_chunks`），最后才完整。`tool_call_id` 也是前端把工具结果挂到“进行中步骤”的关联键。
- 上下文里的**静态前缀 vs 动态尾部**：工具 schema/系统提示放前面（利于 prompt caching），会话状态/用户偏好放后面动态注入。

## 官网为主（先读 + 必做官方 lab）

- LangChain 1.x：Tools（`@tool`、`ToolRuntime`、`context_schema`、`response_format`）、Models（`init_chat_model`、provider 差异、`use_responses_api`）、Messages（Human/AI/Tool/AIMessageChunk）、Structured output
  <https://docs.langchain.com/oss/python/langchain/tools> · <https://docs.langchain.com/oss/python/langchain/structured-output>
- deepagents：Customization → Tools/MCP 一节（工具面裁剪思路）
- Pydantic 2.x：discriminated union、validators、Field description：<https://docs.pydantic.dev/latest/>
- **今日 lab**：`labs/02_tools.py`（一个带 Pydantic 参数与 ToolRuntime context 的工具 + 用 ScriptedModel 测试）；`labs/04_structured.py`（`with_structured_output` + 非法输出修复一次）。
- 读完必须能答：`@tool` 生成的 schema 长什么样？`bind_tools` 做了什么？`with_structured_output` 失败时模型看到什么？

## 对照 DeepClin（看生产取舍）

- `agent/tools.py`：`DeepClinContext(TypedDict)`、`Runtime = ToolRuntime[...]`、`_emit(runtime, ...)`（`stream_writer` + `actor` + `tool_call_id`）、`actor_of(runtime)` 为什么从 `config.metadata.lc_agent_name` 取。
- 读 4 个代表性工具：`list_tables`（权限过滤+隐藏表只报域）、`run_query`（QueryPlan 入参、拒绝返回修复提示）、`run_report`（副作用+审计+事件）、`draft_report`（仅主 Agent、只接受本轮已执行 [Qn]）。
- `agent/prompts.py` + `packs/demo/pack.yaml`：哪些是通用规则（代码模板），哪些按数据切换（hints）。
- 思考：DeepClin 的 `run_query` 为什么返回大量“规则说明+错误提示”的文本？（工具描述与返回值都是模型的行为约束面）

## AI 编程怎么用

- 让 AI 基于官方 Tools/Structured output 文档总结：`@tool` schema 生成规则、常见坑（类型/Optional/嵌套）；然后让它**先列你 4 个工具的入参 schema 草案（含 description）**，你审业务边界后再实现。
- 让 AI 生成“非法参数 / 非法结构化输出 / 工具返回业务错误”的测试矩阵；要求每条断言具体错误路径与修复行为，而不是只测 happy path。
- 让 AI review 你的工具集：①模型能否看到不该看到的工具/字段？②是否有危险默认值？③错误是否泄露内部细节？④描述是否让模型能选对工具？你逐条裁决。
- 禁止：让 AI 把业务规则塞进提示词而不是 schema/校验器；禁止超长 docstring 把工具描述膨胀。

## Capstone 今日增量

1. `src/agentlab/tools.py`：`list_tables`、`describe_table`、`run_query`（先 stub 但 `plan: QueryPlan` schema 先定）、`search_docs`（stub）；全部 `@tool` + Pydantic `Field(description=...)`；至少一个通过 `runtime.context` 取权限、一个通过 `stream_writer` 发事件。
2. `src/agentlab/agent/builder.py`：`build_agent(...)` 用 `create_deep_agent`（同时对比 `create_agent` 差异），接 `TodoListMiddleware`/`ModelCallLimitMiddleware`、`context_schema=RunContext`。
3. 结构化输出：`classify_intent(text) -> Literal[report|explore|knowledge]`，实现校验+一次修复/降级分支。
4. 测试：`test_tool_loop`（事件顺序+ToolMessage）、`test_model_seen`（用 `seen` 断言系统提示与工具描述注入）、`test_structured_repair`（非法输出→修复成功；再失败→降级）。
5. `labs/02_tools.py`、`labs/04_structured.py` 跑通并写 5 行差异笔记（官方写法 vs 你的工程写法）。

## 验收 & 自查

- `uv run pytest -q` 全绿；`labs/02`、`labs/04` 可运行。
- 能回答：① 为什么工具错误返回字符串而不是 raise？② `ToolRuntime.context` 与图状态本质区别？③ 结构化输出为什么还需要二次校验？④ 多 tool_call 并行在协议上怎么表示、如何关联结果？⑤ 如何用一个测试证明“模型看到了正确的工具 schema”？
