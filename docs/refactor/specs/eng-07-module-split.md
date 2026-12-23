# ENG-07 大文件拆分重构（repository / prompts / nodes / runtime）

## 背景与问题
- `app/db/repository.py`（29KB，51 个模块级 async 函数，第 27-704 行）：会话、工单、知识块、staging、审阅队列、eval_runs、主题分类、忠实度个案**全挤一个文件**。
- `app/core/prompts.py`（20KB，32 个常量，第 7-266 行）：对话 / 提取 / Agent / 挖矿 / 改写 / 回答 / 自评 / 忠实度 / 指代 / 意图 / 扩展 / 飞轮 / 摘要 Prompt 与若干文案常量混排。
- `app/graph/nodes.py`（23KB，20 个函数，第 34-423 行）：图节点 + 一批私有 helper（`_user_text` / `_history_text` / `_agent_messages` / `_log_model_context` 等）。
- `app/graph/runtime.py`（10KB，第 31-213 行）：入口、流式事件映射、interrupt/resume、checkpointer 生命周期、`_graph_input` 全在一处。
- 后果：难读、难定位、难并行修改；与 AGT / RAG 新功能叠加时冲突面大。

## 目标（可验收）
**纯搬运、零逻辑改动**，按域拆成包，对外导入路径与属性**完全保持**：
1. `app/db/repository/` 包：`__init__.py` re-export 全部原名；子模块 `conversations.py`、`tickets.py`、`knowledge.py`、`staging.py`、`review.py`、`eval_runs.py`、`topics.py`、`faith_cases.py`、`tool_audit.py`（第 499 行区段）。
2. `app/core/prompts/` 包：`__init__.py` re-export；`system.py`（各 `*_SYSTEM` / `*_PROMPT`）、`replies.py`（`CHITCHAT_REPLY_TEXT` / `COMPLAINT_REPLY_TEXT` / `FALLBACK_REPLY_TEXT` / `SCRIPT_REPLY_*` / `REFUND_JUDGE_HINT`）。
3. `app/graph/nodes/` 包：`__init__.py` re-export；`helpers.py`（私有函数）、`intake.py`（`resolve_reference` / `classify_intent`）、`retrieval_nodes.py`（`retrieve_knowledge` / `confidence_check` / `fetch_order` / `retrieve_policy`）、`agent.py`（`main_agent` / `agent_tools` / `resolve_answer`）、`replies.py`（`script_reply` / `complaint_reply` / `fallback_reply`）、`logging_nodes.py`（`log_node`）。
4. `app/graph/runtime.py` 瘦身为门面：新增 `streaming.py`（`_stream_events` 与 `ANSWER_NODES` / `DETERMINISTIC_ANSWER_NODES` / `CITATION_NODES`）、`lifecycle.py`（`init_graph` / `close_graph` / `get_graph` / `_graph` / `_cm`）；`runtime.py` re-export 含 `_graph_input`。

## 关键兼容约束（必须逐条核对，否则测试成片红）
- `tests/graph/*` 以 `nodes.<模块>` 形式 monkeypatch：`nodes.coref`、`nodes.intent_mod`、`nodes.business`、`nodes.retrieval`、`nodes.selfcheck`、`nodes.query_understanding`、`nodes.repository`、`nodes.registry`、`nodes.engine`，并 `monkeypatch.setattr(nodes, "get_chat_model", ...)`（`test_agent_nodes.py` 第 38-124 行、`test_intent_refund_nodes.py` 第 15-146 行、`test_confirm_ticket_flow.py` 第 47-73 行、`test_confidence_gate.py` 第 21-118 行）。→ `nodes/__init__.py` 必须把这些**被 import 的模块名**与 `get_chat_model` 一并绑定为包属性。
- `tests/test_admin_api.py`（第 69 行）、`tests/graph/test_confirm_ticket_flow.py`（第 67 行）用字符串路径 `"app.db.repository.topic_distribution"` / `"app.db.repository.create_ticket"`。→ `repository/__init__.py` 的 re-export 使包属性可被 setattr。
- `tests/test_context_assembly.py`（第 8、61 行）、`tests/test_prompt_cache_prefix.py`（第 17 行）`from app.graph.nodes import _agent_messages, _history_text, _log_model_context`。→ 私有 helper 仍可从 `app.graph.nodes` 导入。
- `tests/graph/test_confirm_ticket_flow.py`（第 15 行）`from app.graph.runtime import _graph_input`。→ `runtime` 保留 `_graph_input`。
- `tests/test_chat_api.py` 7 处 `monkeypatch.setattr(runtime, "stream_turn", ...)`（第 46-184 行）。→ `runtime.stream_turn` 仍为可替换属性。
- 调用点不改：`app/api/agent.py`（第 12 行 `from app.graph.nodes import resolve_answer`）、`app/graph/build.py`（`nodes.xxx`）、`app/core/coref.py` / `intent.py` / `summarizer.py` 的 `from app.core.prompts import …`。

## 验收标准
- 拆分后 `make test` 全绿，**测试零改动**（本 spec 不得改任何 `tests/` 文件）。
- 冒烟 / 评估不回退（环境具备时）：`make eval-agent-e2e`、`make eval-ticket`、`make smoke-interrupt` 与改造前一致。
- 导入自检：`uv run python -c "from app.db import repository; from app.core.prompts import AGENT_PROMPT, SCRIPT_REPLY_CHITCHAT; from app.graph.nodes import resolve_answer, _agent_messages; from app.graph.runtime import _graph_input, stream_turn"` 成功。
- `git diff --stat`：新增若干子模块 + 原文件行数大幅下降；抽查 `git log -p` **无函数体改动**。
- `make lint`（ENG-01）通过，import 排序合规。

## 影响范围
- `app/db/repository.py` → `app/db/repository/`；`app/core/prompts.py` → `app/core/prompts/`；`app/graph/nodes.py` → `app/graph/nodes/`；`app/graph/runtime.py` 瘦身 + 新增 `app/graph/streaming.py`、`app/graph/lifecycle.py`。
- 依赖这些模块的 20+ 调用点（`app/api/*.py`、`app/core/coref.py`、`app/core/intent.py`、`app/kb/mining.py`、`app/graph/build.py`、`app/main.py`）**不需改动**（依赖 re-export）。
- 无 HTTP 契约变化。

## 依赖与前置
- **依赖 ENG-06**（CI 对拆分做自动回归）；建议 ENG-01 先落（lint 保证 import 规范）。
- 前置：动手前先确认 `make test` 本地全绿，作为「行为不变」的对照基线。

## 不做什么
- 不改任何函数体逻辑、不重命名对外 API、不合并 / 删除函数。
- 不顺手优化 SQL、Prompt 文案、节点算法（那是 AGT / RAG 域的 spec）。
- 不调整 `app/graph/build.py` 的图结构、`app/graph/state.py` 的字段。
- 不拆分本 spec 未点名的文件（如 `app/core/llm.py`、`app/core/retrieval.py`）。

## 风险与对策
- re-export 引发**循环导入** → 子模块只依赖叶子模块（`app.db.base` / `app.db.models` / `app.core.llm` 等），**不 import 本包 `__init__`**；`__init__.py` 单向聚合。
- monkeypatch 目标失效 → 动手前用 `rg "monkeypatch.setattr\((nodes|runtime|repository|prompts)" tests/` 拉全清单，逐个在包里绑定同名属性；`__init__.py` 里显式 `from .x import name`（保证属性真实存在、可 setattr），不用 `import *`。
- 巨大 diff 混入逻辑改动 → 纯搬运单独一个 `refactor(ENG-07): ...` PR，先合后改；评审只看「函数签名原样、函数体零改动」。
- `runtime` 的模块级全局 `_graph` / `_cm` 移到 `lifecycle.py` 后取值来源变化 → `lifecycle.py` 独占全局态，`runtime.py` 通过 `from .lifecycle import get_graph` 暴露，禁止两处各持一份。
