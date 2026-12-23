# AGT-06 结构化输出鲁棒性（上游适配策略集中、可配置降级）

## 背景与问题
- **适配策略硬编码**：`app/core/llm.py` 已集中处理上游不稳定（流式绕过 arguments 被拼坏、只认 `tool_calls`、
  拒绝 `json_mode`），但策略写死在代码里——`_NO_STREAM_TOOLCALL_FAMILIES = ("minimax",)` 按模型名子串硬判、
  `needs_non_streaming_tools()` 决定是否关流式；`structured()` 恒「原样重试一次」（`for attempt in (1, 2)`
  次数写死）；`_CumulativeUsageChatOpenAI` 修流式累计用量。
- **降级值无登记、失败无观测**：调用点已各自降级——`intent`→`其他/0.0`、`selfcheck`→证据不足、
  `coref`→原句、`query_understanding`→原问题、`summarizer`→抛给 done 回调 log——但降级值散在各调用点，
  统一失败标记缺失，解析成功率不可测。
- **现状基线**（注释实测）：function calling + 流式，MiniMax/DeepSeek 各 12 次全过；
  `eval_intent` / `make eval-summary` 间接压测结构化链路。

## 目标（可验收）
1. **适配策略外置且默认=现状**
   - `settings` 新增可配置项（如 `structured_non_streaming_models`、`structured_max_attempts`）。
   - `llm.py` 读配置：`needs_non_streaming_tools` 改为读配置；重试次数由配置控制。
   - 默认值使行为与现状逐位一致（含 MiniMax 走非流式）。
2. **降级策略集中登记**
   - 调用点仍保留各自安全默认（不改其语义）。
   - 把「失败→降级值」登记成可读清单（`llm`/`core` 层约定 + 统一失败日志字段），使解析成功率可统计。
3. **失败可观测**
   - 保留 `structured()` 的 `_log`（含 `settings.chat_base_url` 通道信息）。
   - 增加结构化失败标记/计数进 `trace`、`log`，供验收对照。

## 验收标准
- 对照命令 `uv run python -m scripts.eval_intent`：18/18 零回归（意图链路压结构化输出）。
- 对照命令 `make eval-summary`：三样例通过（摘要链路压结构化输出）。
- 对照命令 `make eval-agent-e2e`、`make eval-tools` 不回退（排除副作用；agent 主链路不依赖结构化）。
- 新增测试 `tests/core/test_llm.py`：配置项生效（非流式模型名单来自 settings、`structured_max_attempts`
  控制重试次数）；「连续无 `tool_calls` 抛 `OutputParserException`」断言不变。
- 成功率对照：提供可复跑记录的实测（如对目标模型 `structured()` N 次成功率 12/12），与基线对比
  「提升或持平」，产物落 `data/`；上游挂时可 SKIP。

## 影响范围
- `app/core/llm.py`、`app/config.py`。
- 调用点 `app/core/{intent,selfcheck,summarizer,query_understanding}.py`（仅观测字段，不改签名与降级值）。
- `tests/core/test_llm.py`。

## 依赖与前置
- 依赖 AGT-01。
- 前置：记录当前模型 `structured()` 成功率与 `eval_intent` / `make eval-summary` 结果。

## 不做什么
- 不启用 `json_mode` 降级（现存决策：必炸）。
- 不按 provider 写入差异化逻辑（维持「不按 provider 分叉」的既有结论）。
- 不改 `get_chat_model` 的 `thinking` / `reasoning_split` 语义；不把默认降级值改激进（失败仍是安全默认）。

## 风险与对策
- **配置默认值偏离现状致行为回退** → 默认值即现状值，单测锁；改动只影响显式配置者。
- **观测字段引入噪声** → 仅在失败路径打，成功路径不新增字段。
- **成功率脚本依赖上游** → 与 `make eval-*` 同待遇（可 SKIP），不进 CI 硬门槛，只作回归记录。
