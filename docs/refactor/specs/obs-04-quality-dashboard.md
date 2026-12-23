# OBS-04 质量看板（置信度校准 + 评估趋势一处看）

## 背景与问题
- `/observability`（`app/static/observability.html`，路由在 `app/main.py`）已把 可观测三张报表搬进一页：意图成本账、评估趋势、置信度阈值校准；`GET /api/observability/overview`（`app/api/observability.py`）分别读 `cost_by_intent.json`、`eval_runs` 表、`confidence_calibration.json`，并带"每题一句读图小注"。
- **质量维度尚未收口**：`review_queue`（待审/通过/驳回）、`low_confidence_questions`（三入口来源）、`topic_classifications`（分类器类目分布）散落在 `/review`、`/topics` 各自页，"一处看"还差一块。
- 需遵守 可观测既有约束：**不许出现第二个真相**（数由脚本算好落产物/落表，页面不重算）；**三块互不连坐**（Langfuse/mysql 单点故障只影响对应块）。

## 目标（可验收）
- 在**现路径 `/observability`** 增加「质量区块」：待审/通过/驳回计数、问题池来源分布（`retrieval_low_conf`/`self_check`/`user_feedback`）、类目分布摘要（`topic_classifications` 命中类目 Top N）。
- 所有数**只读、单点真相**：计数来自 DB 表（与 `/api/review/queue`、`/api/topics/distribution` 同源），校准/趋势沿用既有产物。
- 降级：Langfuse / Milvus / 上游任一缺失只影响对应块；质量区块仅依赖 MySQL，应最稳。

## 验收标准
1. `GET /api/observability/overview` 返回**向后兼容**：保留 `cost/trend/calibration` 键，新增 `quality` 键；现有 `observability.html`（`costPanel/trendPanel/calibrationPanel`）不报错。
2. 质量区块「待审」数 == `GET /api/review/queue?status=待审` 的 `items.length`；「类目 Top N」与 `GET /api/topics/distribution`（`repository.topic_distribution`）同源一致（同一批 `topic_classifications`）。
3. 校准块继续展示 `recommended` 与 `settings.evidence_confidence_threshold` 的 `in_sync`，与 `data/observability/reports/confidence_calibration.json`（推荐阈值 0.26）完全一致，不重算。
4. MySQL 断开时质量区块 `status=error` 并给可读提示；`cost`/`trend`/`calibration` 三块仍照常端出。
5. **与基线关系**：`confidence_calibration.json`、`eval_trend.txt`（#5 全 →）口径不变；`eval_runs` 仍是趋势权威源。

## 影响范围
- `app/api/observability.py`：新增 `_quality_block`，`overview` 组装新增键。
- `app/db/repository.py`：新增只读查询（`count_review_by_status`、池来源分布、类目摘要），复用 `topic_distribution` 口径。
- `app/static/observability.html`：新增 `qualityPanel`，复用现有卡片与 `jobFoot` 风格。
- 可选：`app/static/admin.html` 聚合首页加一张卡（不改各页地址）。

## 依赖与前置
- OBS-01 / OBS-05（同一页与同一 `overview` 契约的演进保持一致）。
- 可观测与分类器表已建：`review_queue`、`low_confidence_questions`、`topic_classifications`、`eval_runs`。

## 不做什么
- 不新建独立看板页/新路径（保持 `/observability`；`/review`、`/topics` 契约不动）。
- 不引入前端框架/图表库（沿用现有原生 HTML/JS 与 CSS 变量）。
- 不重算任何指标（占比/单均/Youden J/涨跌一律沿用产物与表）。

## 风险与对策
- **`repository.py` 已偏大** → 新查询就近追加，不顺手重构无关方法。
- **页面体量增长** → 复用既有 `jobFoot`/卡片函数，控制新增行数。
- **与 `/review`、`/topics` 数据打架** → 一律同源读表，页面不各算一份。
