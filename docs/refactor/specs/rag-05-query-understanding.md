# RAG-05 Query 理解增强（改写 / 拆句 / 扩展可配置）

## 背景与问题
检索前的 Query 理解现在是三段确定性 + Prompt 混合，但都**不可配、不可控**：
- `app/core/query_understanding.understand`：口语→标准问法改写 + 同义词扩展，异常一律回落
  `{"standard": query, "expanded": []}`（一挂就退化成原话）。
- `app/core/query_understanding.expand_queries`：泛化成≤3 条检索友好查询，供
  `app/graph/nodes.retrieve_policy` 用；条数写死 `qs[:3]`。
- `app/core/retrieval.split_clauses`：纯标点正则 + `_MIN_CLAUSE=4` 拆子句，`settings.subquery_split`
  是唯一开关；子句数无上限，拆完各检一遍再 `_merge_round_robin`。
- 扩展词当前只拼进 BM25 检索文本（`app/tools/builtin/faq.py` 的 `bm25_text`），dense query 始终干净。
没有独立的开关与上限配置，也没有针对改写/拆句/扩展的标注样例验证；关不掉中间某一环。

## 目标（可验收）
1. 三阶段各自可配：`query_rewrite_enabled`（改写）、`subquery_split`（已有，保留）、
   `expand_enabled` + `expand_max`（扩展条数上限）、`subquery_max`（子句数上限）。
2. 拆句增强：保留正则标点拆句（默认），可选 LLM 拆句（`subquery_llm_enabled`），
   两种方式都受 `subquery_max` 约束；拆不出 ≥2 条仍回落原句（现状语义不变）。
3. 降级链清晰且可判定：任一阶段异常各自回落，不互相拖垮；关掉某阶段时检索行为等于改动前。
4. 扩展只作用于 BM25 一侧、不改 dense query、不改入库文本（沿用 RAG 检索 §2 · 知识库口径）。

## 验收标准
- `make eval-rag` 对照基线 `data/rag_eval/reports/rag_eval.json`：`C_colloquial` 与 `E_multi`
  指标**提升或持平**（基线 C：hybrid_rerank mrr 0.972、vector 0.896；E：hybrid_rerank 0.657）。
- 全部开关取默认 / 全关：`retrieval.search_knowledge` 单路结果与改动前逐条一致（可复现）。
- `make eval-retrieval`（`scripts/eval_retrieval.py`，换说法召回）全绿。
- 子句拆分设 `subquery_max=1` 或关 `subquery_split` 时，一问多意图不再拆（行为可预期）；
  `make smoke-rag` 不受影响。

## 影响范围
- `app/core/query_understanding.py`：`understand` / `expand_queries` 增加开关与上限参数。
- `app/core/retrieval.py`：`split_clauses` 支持 `subquery_max` 与可选 LLM 拆句；`search_knowledge`
  的 `split` 分支读配置。
- `app/tools/builtin/faq.py`：`understand` → `bm25_text` 拼装受 `expand_max` 约束。
- `app/graph/nodes.py`：`retrieve_policy` 调 `expand_queries` 时读 `expand_enabled` / `expand_max`。
- `app/config.py`：新增 `query_rewrite_enabled`、`expand_enabled`、`expand_max`、`subquery_max`、
  `subquery_llm_enabled`（默认等于现状）。

## 依赖与前置
- 依赖 RAG-03（融合参数稳定）；需 Milvus 已建库、聊天 / 嵌入 / 重排上游可调通。
- 配置键：`subquery_split`、`rerank_top_k`；评估集：`tests/data/rag_eval_set.jsonl`。

## 不做什么
- 不改入库文本与 `data/kb/*.md` 语义；扩展只进 BM25，不污染 dense query（RAG-05 硬约束）。
- 不改指代消解 / 多轮改写（属对话链路 AGT-*，不在本 spec）。
- 不引入新模型或第二套检索链路；不改 `strategy` 四路语义与 HTTP 契约。
- 不动重排 / 阈值（RAG-04）与入库管线（RAG-01/02）。

## 风险与对策
- **拆句反噬**：RAG 检索实证过「没有精排时拆句更吵」，本 spec 只在 `hybrid_rerank` 场景默认开，
  其余策略仍受 `subquery_split` 控制；每项改动都跑 `make eval-rag` 对照基线，退化即关。
- **LLM 拆句增加上游往返**：默认关，实验性开启；开启时受 `subquery_max` 封顶并发。
- **改写 / 扩展失败率**：各阶段独立 try/except 回落，保证「检索至少有原话可查」，不把请求带崩。
