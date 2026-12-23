# AGT-05 上下文管理增强（摘要质量、前缀缓存命中）

## 背景与问题
- **摘要后台跑、失败无声**：`app/core/summarizer.py` 的 `maybe_schedule_summary` 按
  `settings.summary_trigger_messages` 触发，`asyncio.create_task(run_summary)` 后台跑，
  失败只 log 不重试（「下一轮自然重触发」）；`summary`/`summary_upto_msg_id` 仅成功后原子更新。
- **防双起仅进程内**：`_running: dict[int, asyncio.Task]` 是进程内 dict，多 worker 下失效；
  `maybe_schedule_summary` 里的 TOCTOU 二次检查也只覆盖单进程。
- **前缀缓存不变量只在注释里**：`nodes._agent_messages` / `_turn_context` / `_with_turn_context` 要求
  整条消息列表**只能有一条 `SystemMessage`**（内容恒为 `AGENT_SYSTEM`），摘要由 `memory.summary_system()`
  产出后与证据一起走用户侧消息、材料块插在滑窗**最后一条 human 之后**——
  实测摘要进第二条 system 使 `cache_read` 从 2048 掉到 0。该不变量无测试守住。
- **观测现状**：`main_agent` 已从 `usage.input_token_details.cache_read` 取命中数打 `agent_step` 日志；
  `_log_model_context` 打摘要 + 滑窗。

## 目标（可验收）
1. **摘要质量守门**
   - 在「空摘要不写库」之上，补「陈旧摘要」检测：距上次成功摘要超过阈值（如 `summary_trigger_messages`
     的若干倍）时告警，并在无在跑任务时重试一次。
   - 保持「失败只 log 不阻塞回复」原则不变。
2. **前缀缓存不变量测试化**
   - 新增回归测试：断言 `_agent_messages` 只产生一条 `SystemMessage`，且 `_turn_context` 材料块插在用户消息之后。
   - 配合 astream 多步断言「第 2 步消息列表以第 1 步为前缀」（对应 `_with_turn_context` 的缓存论证）。
3. **缓存命中可观测**
   - `cache_read` 持续为 0（且上游会报时）进入 `log/app.log` 的 warning 线索。
   - 文案注明「上游不报时为 0，不代表未命中」，不下错误结论。
4. **多 worker 语义显式化**：`_running` 单进程语义写清；跨进程边界仍由 DB 的 `summary_upto_msg_id` 兜底。

## 验收标准
- 对照命令 `make eval-summary`：三条标注样例（事实保留 / 无编造 / 滚动合并）通过率与基线一致
  （长度、`must`、`ban`、`src_digits` 断言不改）。
- 对照命令 `make eval-agent-e2e` 不回退；`make eval-agent` 不回退（摘要注入不影响工具轨迹与答案）。
- 新增测试：`_agent_messages` 单 `SystemMessage` 断言（防「摘要另起 system」回归）。
- 新增测试：`memory.build_window` 锚点切窗 + `trim_messages` token 兜底行为不变。
- 新增测试：`run_summary` 在 `boundary <= old_upto` 跳过、空摘要不更新、陈旧重试路径。
- 观测：跑 `make eval-summary` 后 `grep "model_ctx\|agent_step" log/app.log` 可见 summary 与 `cache_read`。

## 影响范围
- `app/core/summarizer.py`、`app/core/memory.py`。
- `app/graph/nodes.py`（`_turn_context`/`_with_turn_context`/`_agent_messages`/`_log_model_context`/`main_agent`）。
- `app/config.py`（阈值键，默认不变）；`tests/graph/*`、`tests/core/*`。

## 依赖与前置
- 依赖 AGT-01（拼装辅助已迁入 `nodes/agent.py`）。
- 前置：基线 `make eval-summary` 报告。

## 不做什么
- 不换摘要模型、不改 `SUMMARY_PROMPT` 的严格 JSON 契约。
- 不引入 Redis/外部存储做摘要锁（多 worker 一致性归部署说明）。
- 不把摘要塞回第二条 `SystemMessage`；不改 `context_window_turns` / `context_window_max_tokens` 语义。

## 风险与对策
- **陈旧重试重复烧 token** → 只对「陈旧且无在跑任务」的会话触发一次，`_running` 防抖保留；失败仍不阻塞回复。
- **为缓存加测试而改动拼装** → 测试只做断言；`_turn_context` 三段文本「一个字都不改」的既有原则保持。
- **`cache_read` 告警误报** → 文案与判据绑定「上游未报时静默」，不把 0 当成未命中结论。
