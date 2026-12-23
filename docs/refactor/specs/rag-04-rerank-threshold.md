# RAG-04 重排与拒答阈值（可配置 + 校准回填）

## 背景与问题
拒答/证据闸依赖两个阈值，都靠**人工拍脑袋**：
- `settings.rerank_min_score = 0.3`：`app/tools/builtin/faq.py` 的机械闸（`hits[0]["rerank_score"]`
  低于它即拒答）与品类过滤回退判据都用它；注释写明「经验位」，无校准报告。
- `settings.evidence_confidence_threshold = 0.26`：`app/graph/nodes.py` 的 `retrieve_knowledge`
  用它做强/弱分流。可观测有 `scripts/calibrate_confidence.py`（`make calibrate-confidence`）
  在 RAG 检索评估集上校准并落 `data/observability/reports/confidence_calibration.txt`（推荐 0.26，YoudenJ=0.850），
  `/api/observability`（`app/api/observability.py`）已比对「在用的值 vs 推荐值」是否 in_sync——
  但 `rerank_min_score` 没有对应的校准闭环。
另：`app/core/confidence.py` 的 `VALID_SCORE_FLOOR = 0.3` 硬编码沿用了 `rerank_min_score` 的经验位，
两者需联动；`app/core/rerank.py` 的超时（60s）与重试（`_RETRIES=3`、`_BACKOFF=1.5`）也是常量。

## 目标（可验收）
1. 校准脚本在 RAG 检索评估集上**同时**扫 `rerank_min_score` 与 `evidence_confidence_threshold`，
   用 Youden J（可答通率 − 应拒放行率）选最优，产出报告并给出回填建议。
2. `rerank_min_score` / `evidence_confidence_threshold` 保持配置外置；校准推荐值与在用值不一致时，
   `/api/observability` 明确标出（沿用现有 in_sync 机制，扩展到两个阈值）。
3. `confidence.py` 的 `VALID_SCORE_FLOOR` 与 `rerank_min_score` 联动（读同一配置或派生），
   避免两处阈值漂移。
4. `rerank.py` 的超时 / 重试次数 / 退避系数走配置（默认等于现值），不改请求形状。

## 验收标准
- `make calibrate-confidence` 产出报告，含 `rerank_min_score` 与 `evidence_confidence_threshold`
  两行推荐值 + YoudenJ；回填 `app/config.py` 后重跑，报告「推荐值与在用值一致」。
- `make eval-rag` 对照基线 `data/rag_eval/reports/rag_eval.json`：D 桶拒答率不低于 1.0
  （基线 `generation.refusal.rate = 1.0`，60/60），且四策略检索指标不回退
  （hybrid_rerank mrr 0.894、recall 0.983）。
- `/api/observability` 两个阈值块都能回 `in_use` 与 `in_sync`；不一致时页面可读地标出。
- `make smoke-rag` 通过（rerank 链路契约不变）。

## 影响范围
- `scripts/calibrate_confidence.py`：新增 `rerank_min_score` 扫描段与报告输出。
- `app/config.py`：`rerank_min_score`、`evidence_confidence_threshold`、`rerank_timeout`、
  `rerank_max_retries`（新增，默认等于现值）。
- `app/core/confidence.py`：`VALID_SCORE_FLOOR` 与配置联动。
- `app/core/rerank.py`：超时 / 重试走 `settings`。
- `app/api/observability.py`：阈值块扩展到两个；`app/tools/builtin/faq.py`、
  `app/graph/nodes.py` 继续读配置（不写死）。

## 依赖与前置
- 依赖 RAG-03（融合参数稳定后再校准阈值才有意义）；需 Milvus 已建库、重排上游可调通。
- 评估集：`tests/data/rag_eval_set.jsonl`；基线：`data/rag_eval/reports/rag_eval.json`。
- 配置键：`rerank_model`、`rerank_top_k`、`rerank_min_score`、`evidence_confidence_threshold`。

## 不做什么
- 不换重排模型 `BAAI/bge-reranker-v2-m3`；不新增第二层可调（阈值校准而非权重，权重仍留模块常量）。
- 不改 `compute_evidence_confidence` 的信号定义与权重公式（YAGNI）。
- 不改 HTTP 契约与 `query_faq` 出参形状；不动 Query 理解（归 RAG-05）。

## 风险与对策
- **过拟合评估集**：校准只在 RAG 检索评估集（四桶 300 题）上做，属已知取舍；阈值改动都要过
  `make eval-rag` 与基线对照，退化则回退。
- **两阈值口径混淆**：`rerank_min_score` 作用于重排分、`evidence_confidence_threshold` 作用于
  组合置信度，报告分别列出、页面分别展示，不混算。
- **校准依赖上游**：rerank/置信度计算都要上游；脚本在单题失败时跳过并记账，不产生虚高推荐值。
