# AGT-01 runtime/graph 重构（状态收敛、节点解耦、入口瘦身）

## 背景与问题
现状（`app/graph/`）三处耦合已到临界：

- **状态靠手工清零**：`state.py` 的 `ConversationState` 是一堆无 reducer 的标量通道——
  `answer` / `evidence` / `citations` / `evidence_strong` / `evidence_confidence` /
  `fallback_source` / `retrieved_snapshot` / `resolved_query` / `intent_confidence` /
  `order_id` / `order_data` / `steps` / `tokens_used` / `suggested_actions`。
  跨轮残留全靠 `runtime._graph_input()` 逐字段手工清零；新增一个字段忘清零就会「上一轮答案串到本轮」
  （该函数注释已点名这个坑），且没有任何测试守住。
- **节点文件过大**：`nodes.py`（约 23KB）一个文件塞了 12 个节点 + 私有辅助
  （`_user_text` / `_history_text` / `_extract_order_id` / `_turn_context` / `_with_turn_context` /
  `_agent_messages` / `_log_model_context`），节点逻辑与消息拼装/裁剪混住。
- **runtime 职责过重**：`runtime.py`（约 10KB）同时承担
  checkpointer 生命周期（`init_graph` / `close_graph` / `get_graph` + 全局 `_graph` / `_cm` 单例）、
  入口会话管理（`_ensure_conversation` / `_graph_input` / `ConversationNotFound`）、
  流式事件翻译（`_stream_events` + `ANSWER_NODES` / `DETERMINISTIC_ANSWER_NODES` / `CITATION_NODES`）、
  以及 interrupt/resume 与 SSE façade。

## 目标（可验收）
1. **状态收敛**
   - 划分「跨轮持久」与「本轮态」：跨轮持久 = `messages` / `summary` / `summary_upto_msg_id` /
     `user_id` / `conversation_id`；本轮态 = 其余标量通道。
   - 本轮态清零改由单一常量表（如 `state.ROUND_RESET_FIELDS`）驱动，`_graph_input` 按表生成 reset dict。
   - `trace` 的 `merge_dict` None 重置哨兵语义（每轮 `trace=None` 清空）保持不变。
2. **节点解耦**（基于 ENG-07 的纯搬运拆分并保留 re-export）
   - `app/graph/nodes/` 子模块：`reference.py`→`resolve_reference`；`intent.py`→`classify_intent`；
     `knowledge.py`→`retrieve_knowledge`/`confidence_check`；`agent.py`→`main_agent`/`agent_tools` + 拼装辅助；
     `reply.py`→`complaint_reply`/`script_reply`/`fallback_reply`/`log_node`/`resolve_answer`；
     `subflow.py`→`fetch_order`/`retrieve_policy`。
   - 节点名 / 函数名 / `build.py` 里的字符串名一字不动；`app/graph/nodes.py` 保留为 re-export 兼容层。
3. **入口瘦身**
   - `checkpoint.py`（`init_graph`/`close_graph`/`get_graph` + `_graph`/`_cm`）；
     `session.py`（`_ensure_conversation`/`_graph_input`/`ConversationNotFound`）；
     `stream.py`（`_stream_events` + 三类节点集合常量）；`runtime.py` 只留 façade。
   - 对外符号 `run_turn`/`resume_turn`/`stream_turn`/`stream_resume`/`get_turn_snapshot`/`dedup_actions` 签名不变。
4. **图骨架零改**：`build.py` 的 12 个 `add_node`、五出口映射键、`route_by_intent`/`confidence_gate`/`should_continue`、
   `routing.INTENT_TO_ROUTE` 全部保持。

## 验收标准
- 对照命令 `make smoke-interrupt` 通过：interrupt/resume/astream 中断 surface 形状不变。
- 对照命令 `make eval-agent-e2e` 后端 5 项全绿；`make eval-ticket` 四项不劣于改造前；`make eval-agent` 与基线一致。
- `uv run pytest tests/graph -v` 全绿：`test_build.py`（节点/边）、`test_state.py`、`test_runtime.py`、
  `test_intent_refund_nodes.py`、`test_confirm_ticket_flow.py` 期望值不改。
- 新增测试：`ROUND_RESET_FIELDS` 覆盖 `ConversationState` 全部本轮态标量（漏一个即红）。
- 新增测试：`build_graph(...).get_graph()` 的节点名集合等于拆分前清单（防拆分漏挂节点）。
- `make test` 全绿。

## 影响范围
- `app/graph/{build,state,routing,runtime,nodes}.py`；新增 `app/graph/nodes/`、`checkpoint.py`、
  `session.py`、`stream.py`。
- `app/api/{chat,agent,actions}.py` 的 import 路径；`tests/graph/*`。

## 依赖与前置
- 依赖 ENG-07（大文件拆分，先纯搬运不改逻辑）。
- 前置：改造前固化 `make eval-agent-e2e` / `make eval-ticket` / `make eval-agent` 基线报告，落 `data/*/reports/`。

## 不做什么
- 不改路由表、意图分类、检索、工具语义。
- 不换 checkpointer（仍 `AsyncSqliteSaver`）；不引入 Redis。
- 不改 `/api/chat`、`/api/agent`、`/api/actions/resume` 的 HTTP 契约与 SSE 帧形状。

## 风险与对策
- **拆分引发循环导入 / 符号路径断裂** → 先纯搬运 + re-export 兼容层，逐模块跑 `tests/graph`，通过再删旧实现。
- **状态收敛漏字段** → 常量表 + 「覆盖全字段」断言（见验收标准）。
- **拆分中期测试大面积红** → 一步一提交，每步以 `tests/graph` 为回归门，`make eval-*` 作终检。
