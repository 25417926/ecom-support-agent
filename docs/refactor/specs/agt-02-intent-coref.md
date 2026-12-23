# AGT-02 意图与指代增强（准确率与降级路径）

## 背景与问题
- **降级路径是占位**：`app/core/intent.py` 只走单条链路
  `llm.structured(_Intent, model=settings.intent_model or None)`，异常一律回落
  `{"intent": "其他", "confidence": 0.0}`——真「其他」与上游失败不可区分。
- **配置项未接运行时**：`app/config.py` 的 `intent_mode`（`accuracy`/`cost`）、`intent_small_model`、
  `intent_conf_threshold` 注释明确写「种子，未接运行时」。
- **指代无护栏**：`app/core/coref.py` 的 `resolve` 无超时、无空串保护，异常回落原句；
  指代消解与意图识别**串行各调一次模型**，慢且无观测。
- **现状基线**：`scripts/eval_intent.py`（九类 + 「人工」共 18 例，见 `SAMPLES`）；
  多轮漂移由 `make eval-ticket` 验收1 的 `intent/route/coref` 日志复核。

## 目标（可验收）
1. **降级路径落地且可配置**
   - `settings.intent_mode == "cost"`：小模型（`intent_small_model`）先判，
     `confidence < settings.intent_conf_threshold` 时升级 `intent_model` 大模型。
   - `accuracy` 模式（默认）行为与现状逐位一致。
2. **失败可观测**
   - `intent.classify` 返回值增加来源标记（如 `source`: `primary`/`escalated`/`degraded`）。
   - `nodes.classify_intent` 把 `intent_source` 写进 `ConversationState.trace`；`tag_intent` 调用不变。
3. **指代增强**
   - `coref.resolve` 增加单次超时与空串保护，异常仍回落原句（不阻断下游）。
   - 补确定性兜底：历史里最近一个订单号直接回填（`_extract_order_id` 同口径），减少对模型的强依赖。
4. 不改 `routing.INTENT_TO_ROUTE` 的路由结果，不改 `resolved_query` / `intent` / `intent_confidence` 字段语义。

## 验收标准
- 对照命令 `uv run python -m scripts.eval_intent`：18/18 零回归（含「人工」两例）。
- 对照命令 `make eval-ticket` 验收1（多轮 物流→退款→物流 漂移）日志仍见正确 `intent/route`，不劣于基线；
  验收3/4 不变。
- 新增单测：monkeypatch `llm.structured` 抛异常 → 断言 `intent=其他` 且 `source=degraded`。
- 新增单测：cost 模式下小模型低置信 → 断言升级到大模型（`source=escalated`），高置信不升级。
- 新增单测：`coref.resolve` 超时/异常 → 返回原句；订单号回填兜底命中，mode 记为 `rule`。
- 对照命令 `make eval-agent-e2e` 不回退（闲聊/投诉出口与兜底话术不变）。

## 影响范围
- `app/core/{intent,coref}.py`。
- `app/graph/nodes.py`（`classify_intent` / `resolve_reference` 的 trace 字段）。
- `app/config.py`（启用 `intent_mode` / `intent_conf_threshold`，默认值不变）。
- `tests/core/*`、`tests/graph/*`。

## 依赖与前置
- 依赖 AGT-01（`classify_intent`/`resolve_reference` 已迁入新 `nodes/`）。
- 前置：先跑 `eval_intent` 与 `make eval-ticket` 存档基线。

## 不做什么
- 不新增意图类别（仍是九类）；不改 `INTENT_CLASSIFY_PROMPT` 的扁平输出契约（`intent` + `confidence`）。
- 不合并意图与指代为单次模型调用。
- 不改「其他」的保守兜底归属（仍归 `fallback_script` 出口）。

## 风险与对策
- **cost 模式引入第二模型拖慢** → 仅低置信才升级，单测锁死升级条件；默认 `accuracy` 不受影响。
- **指代兜底过强误判** → 兜底仅限「最近订单号」这一确定性场景，判不准仍交模型；
  日志留 `coref` mode（`rewrite`/`passthrough`/`rule`）便于归因。
- **失败与「其他」混淆残留** → 来源标记进 trace，验收时可按 `intent_source=degraded` 统计失败率。
