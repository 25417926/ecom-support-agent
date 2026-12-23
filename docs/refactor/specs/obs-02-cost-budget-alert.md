# OBS-02 成本账与预算告警（按意图 + 超阈值告警）

## 背景与问题
- `scripts/cost_by_intent.py`（`make cost-report`）已按 `intent:xxx` tag 聚合出意图 × token 账，落 `data/observability/reports/cost_by_intent.{txt,json}`；`app/api/observability.py` 的 `_cost_block` 只读这份 json 端给 `/observability`。
- **无预算、无告警**：花多少全靠人肉看，超支没人提醒；`_cost_block` 的 `status` 只有 `ok/missing`，表达不了"超了"。
- **降级静默**：Langfuse 未起时 `get_langfuse()` 返回 `None`，脚本 `return 1`（业务不阻断，方向正确），但没有告警让"没跑成"和"很便宜"看起来一样。

## 目标（可验收）
- 保留按意图账（口径不变），新增**预算阈值**（配置外置）：窗口总预算 `settings.cost_budget_total_tokens`、单意图预算 `settings.cost_budget_per_intent_tokens`（`0` = 关闭）。
- 超阈值产出**明确告警**：终端 ⚠ 行、`cost_by_intent.json` 新增 `alerts` 字段、`/observability` 成本块显示告警角标；**只增键不改旧键**。
- Langfuse 缺失时脚本仍以非 0 退出并打印可读提示，页面成本块照常 `missing` 降级，**不影响其他块与业务**。

## 验收标准
1. `make cost-report` 输出与 `data/observability/reports/cost_by_intent.txt` 现表头/行一致；JSON 保留 `rows/total_tokens/total_requests/meta/read_notes`，**新增** `alerts:[...]`（无告警为空数组）。
2. 把 `cost_budget_total_tokens` 设到低于本轮 `total_tokens`（参照基线 `18720`）后重跑：终端出现 ⚠ 告警行，`alerts` 非空，`GET /api/observability/overview` 的 `cost` 块带 `alerts`，页面成本区显示告警样式。
3. 逐意图阈值：某单意图 `tokens` 超 `cost_budget_per_intent_tokens` 时，`alerts` 精确到该意图名（如 `物流`）。
4. Langfuse 未起：`make cost-report` 打印「Langfuse 未配置 / 无账可查」，退出码非 0；`/observability` 其余块、聊天、`make flywheel` 不受影响（三块互不连坐）。
5. **与基线关系**：`data/observability/reports/cost_by_intent.json` 的既有四意图样例（商品咨询 8821 / 物流 7942 / 闲聊 1957 / 售后 0）仍能被新脚本正确读取与重算，`meta.source=Langfuse` 不变。

## 影响范围
- `scripts/cost_by_intent.py`：阈值比较 + `alerts` 输出 + txt 告警行。
- `app/api/observability.py` 的 `_cost_block`：透出 `alerts`，不改 `rows/top/read_note/total_*` 键。
- `app/config.py`：新增两个预算键。
- `app/static/observability.html` 的 `costPanel`：告警高亮。
- Makefile `cost-report`：`DAYS=` 保留，可选 `BUDGET=` 覆盖。

## 依赖与前置
- OBS-01（Langfuse 可用性与降级口径一致）。
- Langfuse 在跑，且窗口内有带 `intent:` tag 的 trace。

## 不做什么
- 不做单价换算/实时计费（单价在 Langfuse 界面配，脚本仅统计 token 数）。
- 不发外部通知（邮件/IM/webhook）；告警仅终端 + 产物 + 页面。
- 不新增页面/路径；不重算占比与单均（仍由脚本算好落盘，页面直接读）。

## 风险与对策
- **阈值拍脑袋** → 默认值由基线 `cost_by_intent.json`（`total_tokens=18720` / 6 请求）反推，并在本节记录来源。
- **采样率/窗口影响样本** → `meta` 记 `days` 与样本量，告警文案注明"基于 N 条 trace"。
- **与 `/observability` 契约冲突** → 只增键不改键；页面读不到 `alerts` 时按无告警渲染。
