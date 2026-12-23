# OBS-05 评估趋势与告警（eval_runs 连线 + 退化告警）

## 背景与问题
- `scripts/eval_flywheel.py`（`make eval-flywheel`）每轮写 `eval_runs`（`repository.insert_eval_run`），读最近 10 轮（`list_eval_runs`），`_trend` 打印各指标与上一轮涨跌，下滑标 `⚠↓`；落 `data/observability/reports/eval_trend.txt` 与带 `run_id` 的 `eval_trend_note.json`。
- **退化判定口径散落且写死**：脚本 `_trend`（差值 `< -0.005`）与页面（`observability.html` 的 `DELTA_EPS`、`trendPanel`）各自硬编码 `0.005`，两处易分叉。
- **告警只活在一次 stdout**，未落结构化产物，页面高亮与终端口径无强绑定；指标键有历史包袱（`recall_at_10` 老键，见 `app/api/observability.py:METRIC_NAMES`）需保持读取兼容。

## 目标（可验收）
- **趋势连线保持**：`eval_runs` 表仍是趋势唯一权威源（`insert_eval_run`/`list_eval_runs`），页面直接读表。
- **退化告警统一口径**：新增 `settings.eval_regression_delta`（默认 0.005），脚本与页面**共用同一阈值**判定下滑；下滑时输出明确告警并落结构化 `alerts`。
- 保持指标键读取兼容（含历史 `recall_at_10`）。

## 验收标准
1. `make eval-flywheel` 跑一轮：终端保留「=== 评估趋势 ===」表与「⚠ 下滑指标」行；`data/observability/reports/eval_trend.txt` 既有行格式不变（对照基线 #5 `0.986 → / 0.897 → / 1.000 → / 0.983 →`）。
2. 结构化告警：新增 `alerts`（每项含指标名、当前值、上一值、差值）；`GET /api/observability/overview` 的 `trend` 块透出同一份 `alerts`，页面高亮改用 `eval_regression_delta` 而非写死常量。
3. 把 `eval_regression_delta` 调大（如 `0.5`）→ 无告警；调小（如 `0.001`）→ 微跌也触发，验证阈值生效且脚本与页面两端一致。
4. `eval_trend_note.json` 仍带 `run_id`，页面只在其等于最新轮次时才用作读图小注（过期不显示，`_trend_note` 现有逻辑保持）。
5. **与基线关系**：`eval_runs.metrics` 现有键（`recall_at_5`/`mrr`/`faithfulness`/`refusal_rate`，及历史 `recall_at_10`）不变；只**新增** `alerts`，不改旧键与旧文本表格。

## 影响范围
- `scripts/eval_flywheel.py`：`_trend` 改读配置阈值；`alerts` 随 `eval_trend.txt` 旁 / `eval_trend_note.json` 或新 `eval_trend_alerts.json` 落盘。
- `app/api/observability.py` 的 `_trend_block`：透出 `alerts`，保留 `runs/metric_names/read_note` 键。
- `app/config.py`：新增 `eval_regression_delta`。
- `app/static/observability.html` 的 `trendPanel`/`DELTA_EPS`：改读 `alerts` 与配置阈值。
- 可选：`app/core/read_notes.generate("eval_trend", payload)` 的 payload 补告警上下文（不改其幻觉数字校验口径）。

## 依赖与前置
- OBS-04（同一页与同一 `overview` 契约）。
- 可观测已建 `eval_runs` 表并有历史轮次（`#1/#2/#4/#5`）。

## 不做什么
- 不接 Prometheus/Grafana 等监控告警框架。
- 不发外部通知（邮件/IM）。
- 不改 `scripts/eval_rag_strategies.py` 的评估集与指标实现、不改评估口径（`recall_at_5`/`mrr`/`faithfulness`/`refusal_rate`）。
- 不做多轮滑窗 / 连续 N 轮才告警的复杂策略（保持"相对上一轮"）。

## 风险与对策
- **指标噪声**（`faithfulness` 常 1.000 的微小抖动）→ 阈值配置化，默认 0.005 与原行为等价；告警定位"轻提示"不阻断流水线。
- **单轮波动误报** → 文案标注"相对上一轮"，并保留完整趋势表供人工看走向。
- **页面与脚本阈值分叉** → 页面改读 `alerts`/配置值，不再各自维护 `DELTA_EPS`。
