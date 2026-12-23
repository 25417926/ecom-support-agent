# RAG-03 混合检索增强（多路召回、RRF 参数化）

## 背景与问题
当前混合检索的召回与融合参数是**写死的**：`app/kb/milvus_client.hybrid_search` 里
`rank=RRFRanker()`（用默认 k=60，不可调），两条 `AnnSearchRequest` 的 `limit` 都取
`recall_top_k=50`（dense/sparse 同值），无路间权重；`app/core/retrieval.search_knowledge`
调用时也固定传 `settings.recall_top_k, settings.recall_top_k`。想针对跨文档桶（`E_multi`）
调大某一路召回、或给 dense / BM25 不同权重时，只能改代码。四策略评估里
`E_multi` 是全场短板（hybrid_rerank mrr 0.657、hybrid recall 0.85），正需要可调的融合策略来试。

## 目标（可验收）
1. RRF 参数化：`hybrid_search` 的 `RRFRanker` 的 k 值走配置（如 `rrf_k`），默认保持现状口径
   （k=60）以不改变基线。
2. 多路召回可配：dense / sparse 各自 `limit` 独立配置（如保留 `recall_top_k` 为默认，
   新增 `dense_recall_top_k` / `bm25_recall_top_k`，缺省回落 `recall_top_k`）。
3. 融合可切换：支持 RRF（默认）与加权融合（`WeightedRanker`，权重走配置
   `dense_weight` / `bm25_weight`）二选一，由配置键 `hybrid_ranker` 决定；不改 `strategy`
   入参语义（`vector` / `bm25` / `hybrid` / `hybrid_rerank` 四路对外不变）。
4. 在线默认仍为 `hybrid_rerank`（`app/tools/builtin/faq.py`），评估仍复用同一个
   `retrieval.search_knowledge(strategy=...)`（「评估的就是线上的」）。

## 验收标准
- `make eval-rag` 四策略 overall 指标**不回退**（对照 `data/rag_eval/reports/rag_eval.json`）：
  vector 0.973 / 0.84、bm25 0.89 / 0.774、hybrid 0.942 / 0.815、hybrid_rerank 0.983 / 0.894
  （顺序为 recall / mrr）。
- `make smoke-rag`（`scripts/smoke_milvus_bm25.py` + `scripts/smoke_rerank.py`）通过：
  Milvus 原生 BM25 + `hybrid_search` RRF 仍通，rerank 链路仍通。
- 关掉新增配置（全部取默认）时，`strategy=hybrid` 的返回顺序与改动前逐条一致（可复现）。
- `rrf_k` / 路间 limit / `hybrid_ranker` 三组参数改动能只经 `.env` / `app/config.py` 生效，
  不改代码；`make eval-retrieval` 仍全绿。

## 影响范围
- `app/kb/milvus_client.py`：`hybrid_search(..., ranker/limit)` 参数化，`RRFRanker(k)`、
  可选 `WeightedRanker`。
- `app/core/retrieval.py`：`search_knowledge` 的 hybrid 分支按配置传两路 `limit` 与 ranker。
- `app/config.py`：新增 `rrf_k`、`dense_recall_top_k` / `bm25_recall_top_k`（缺省回落
  `recall_top_k`）、`hybrid_ranker`、可选 `dense_weight` / `bm25_weight`。
- `app/api/kb.py` 的 `/search`（检索自测）与 `scripts/eval_rag_strategies.py` 复用同一路径，无需改契约。

## 依赖与前置
- 依赖 RAG-01（建库幂等）与 Milvus Standalone（`milvus-up`）、嵌入 / 重排上游。
- 集合：Milvus `knowledge`（schema 不变：`dense` COSINE、`sparse` BM25）。
- 配置键：`recall_top_k`、`rerank_top_k`、`milvus_uri`、`embed_model`。

## 不做什么
- 不换嵌入（`BAAI/bge-m3`）与重排（`BAAI/bge-reranker-v2-m3`）模型，不换 Milvus。
- 不改 Milvus 集合 schema 与 BM25 Function 语义，不改 `_OUTPUT` 字段。
- 不改重排与拒答阈值（归 RAG-04）、不改 Query 理解（归 RAG-05）。
- 不改对外 HTTP 契约（`/api/kb/search`、`query_faq` 出参形状）。

## 风险与对策
- **参数改动拉低指标**：默认值等于现状，只有显式配置才变化；每次调参都跑 `make eval-rag`
  与基线对照，退化即回退配置。
- **RRF 与 Weighted 语义差异**：`WeightedRanker` 分值尺度与 RRF 不同，重排段（hybrid_rerank）
  下游吃的是 rerank 分而非融合分，切换不影响重排口径；先以 RRF 为默认，加权作为实验开关。
- **两路 limit 不一致引入召回缺口**：任一路过小会漏证据；评估按桶（尤其 `E_multi`）看召回率，
  确认两路都够。
