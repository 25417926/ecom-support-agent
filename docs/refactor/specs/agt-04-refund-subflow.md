# AGT-04 退款/售后子流程增强（interrupt/resume 稳定性）

## 背景与问题
- **缺单无出口**：`nodes.fetch_order` 的
  `while not business.owns_order(uid, str(oid or ""))` 内 `interrupt({"type": "select_order", "orders": ...})`
  等前端点选回填 `order_id`，resume 后本节点从头重跑（`interrupt` 前只做只读）。
  用户名下无单/空列表时会反复弹同一选择器，且无出口。
- **resume 值靠猜**：`app/api/actions.py::/api/actions/resume` 以「`order_id` 与 `confirmed` 二选一」区分，
  `resume_value = req.order_id if ... else {"confirmed": ...}`——`select_order` 与 `confirm_ticket`
  **两种中断共用端点，靠非空字段猜类型**，错配值直接交给节点。
- **形状守卫薄弱**：`nodes.agent_tools` 只判 `isinstance(decision, dict) and decision.get("confirmed")`，
  否则按「取消」处理；一轮多个 `create_ticket` 只理第一个，其余回灌忽略消息。
- **surfaces 已钉死**：`runtime._stream_events` 中断帧只透传 `orders`/`preview`，消费方按 `kind` 分发；
  `make smoke-interrupt` 已钉死 interrupt surface 形状。

## 目标（可验收）
1. **resume 值契约显式化**
   - `app/schemas/actions.py` 的 `ResumeRequest` 增加可选 `kind`（`select_order`/`confirm_ticket`）。
   - `/api/actions/resume` 按 kind 组装 `Command(resume=...)`；「只传 `order_id`」「只传 `confirmed`」的旧用法仍可用
     （加性、非破坏）。
2. **缺单路径有出口**
   - `fetch_order` 在 `business.list_user_orders(uid)` 为空时不再无脑 `interrupt`，而是产出明确话术（写 `answer`）
     并结束该子流程，不进入无限 `while`。
3. **重跑安全与归属校验不变**
   - `interrupt` 前只做只读；`business.owns_order` 对「用户随口报号」与「resume 回填号」一视同仁。
4. **中断留痕**：`trace` 记录 `{"interrupt": {"kind", "count"}}`（`select_order`/`confirm_ticket`）。

## 验收标准
- 对照命令 `make smoke-interrupt`（红线：ainvoke 的 `__interrupt__` 结构、`Command(resume)` 回填、
  astream 中断块形状）通过。
- 对照命令 `make eval-ticket`：验收3（带单走 `fetch_order`→`retrieve_policy`→`main_agent`）、
  验收4（缺单弹 `select_order` interrupt）通过，不劣于基线。
- 对照命令 `make eval-tools`：4a（缺描述先追问、不弹卡不落单）、4b（`confirm_ticket` 的 `type/preview` 齐）、
  4c（确认落 `tickets`、答复带工单号）、4d（取消→审计「权限拒绝」）全绿。
- 新增单测（照 `tests/graph/test_intent_refund_nodes.py`、`test_confirm_ticket_flow.py` 的图级 interrupt→resume 断言）：
  无单用户→不 interrupt、出话术；错配 resume 值（给 `confirmed` 却 `kind=select_order`）→ 按拒绝处理、节点不抛。
- 对照命令 `make eval-agent` 不回退。

## 影响范围
- `app/graph/nodes.py`（`fetch_order` / `agent_tools`）。
- `app/graph/runtime.py`（`_stream_events` 中断帧）。
- `app/api/actions.py`、`app/schemas/actions.py`（`ResumeRequest`）。
- `scripts/smoke_interrupt.py`（仅 surface 变更时同步）；`tests/graph/test_intent_refund_nodes.py`、`test_confirm_ticket_flow.py`。

## 依赖与前置
- 依赖 AGT-01。
- 前置：`make smoke-interrupt`、`make eval-ticket`、`make eval-tools` 报告先存档。

## 不做什么
- 不新增中断类型；不改 `select_order`/`confirm_ticket` 帧既有字段名与前端 `kind` 分发逻辑（新增字段为加性）。
- 不改 Agent `complaint_reply` 按钮建单路径（`POST /api/actions/create-ticket`）。
- `submit_refund` 拦成前端退款表单的语义保持。

## 风险与对策
- **新增 `kind` 改变前端解析** → 保持加性，旧请求不带 `kind` 时回落「按非空字段猜」逻辑，前端零改动也可跑。
- **「无单出口」改变既有行为** → 仅在空列表这一未定义分支生效，验收3/4 场景不触发；单测锁死两分支。
- **resume 重复提交重复执行** → 本轮只做值校验；真幂等归 SEC-05，未完成前在 spec 内记为已知限制。
