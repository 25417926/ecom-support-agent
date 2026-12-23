# FE-02 聊天页重构（SSE 健壮、加载态、错误重试、引用/操作反馈）

## 背景与问题

- `app/static/index.html` 单文件约 58KB，一次对话的流式渲染集中在 `readSSEStream()`（`index.html:1094-1123`）
  与 `streamInto()`（`1128-1176`），发送入口 `send()`（`1178-1198`）。
- SSE 错误被吞：`readSSEStream` 只对 `event: error` 抛 `new Error("stream error")`（`index.html:1106`），
  **丢弃了服务端 `data` 里的 message**（后端 `app/api/chat.py:24-27,48-61` 明确回「会话不存在 / 数据库暂时
  不可用 / 上游模型暂时不可用」）。`send()` 的 catch 又把气泡固定写「回复失败,请稍后重试」（`1191-1193`）。
- 无重试：首轮（`/api/chat`，`1187`）与中断续跑（`/api/actions/resume`，`1030`、`1073`）断流后只能刷新重来。
- 加载态与反馈零散：`showTyping()`、`setBusy()` 有，但引用角标（`decorateCitations`）、工具徽标、`actions`
  按钮、工单/退款模态、中断卡（`renderOrderCards`/`renderTicketConfirm`）缺少「失败可重试」的统一收敛。

## 目标（可验收）

- **SSE 解析健壮**：`readSSEStream` 解析 `event: error` 时把后端 `message` 带出（不再退化为 `stream error`）；
  明确处理 `[DONE]`、`done` 帧、流自然结束（早断=网络错误）；支持 `delta/tool/citations/interrupt/actions/done`
  全部现有事件（字段名不变）。
- **错误可重试**：失败气泡显示后端文案，并给「重试」按钮；重试用**同一 `conversation_id`** 重发失败那一轮；
  中断卡续跑失败可重试（resume 同 payload）。
- **加载态**：发送中禁用输入/发送键并显示打字动画（保留现有 `typing`）；引用、工具、中断卡渲染期间有加载态；
  发送失败恢复可输入。
- **引用/操作反馈**：`citations` 帧可点开浮层（保留 `cite`/`cite-pop`）；`tool`/`actions`/反馈条（👍/👎）保留，
  并加点击即时反馈（禁用/变色/提示）。

## 验收标准

- 断开后端/断网时，气泡显示**后端返回的具体文案**（如「数据库暂时不可用,请稍后重试」）+「重试」按钮；
  点重试后（后端恢复）能正常续聊，不产生重复用户气泡、不串会话。
- `interrupt`（`select_order`/`confirm_ticket`）卡点选/确认后 `resume` 断流可重试；刷新后历史回载
  （`switchConversation`，`1245-1274`）与直播轮表现一致。
- 引用角标在 `citations` 到达后立即可点开；工具徽标、`actions` 按钮、反馈条行为无回退。
- 手工走完：正常对话 → 断流重试 → 中断续跑 → 引用查看，全程有加载态。

## 影响范围

- 改 `app/static/index.html` 内联 JS：`readSSEStream`、`streamInto`、`send`、`switchConversation`、
  `renderActions`、`renderOrderCards`、`renderTicketConfirm`、工单/退款模态提交（`906-972`）。
- 提示可复用 FE-01 壳的统一提示（聊天页现未引 `acceptance.js`，也可用其 `toast()`，`acceptance.js:21-29`）。
- 后端 `app/api/chat.py` **不改**：继续发 `delta/tool/citations/interrupt/actions/done/error` 事件。

## 依赖与前置

- FE-01（统一外壳；聊天页迁移后提示/按钮样式随壳统一）。若 FE-01 未落，也可先独立做 SSE 健壮化。

## 不做什么

- 不改后端 SSE 事件契约与字段名；不改会话/图编排逻辑（那是 AGT 系列）。
- 不换 markdown 渲染方式（沿用现有 `renderMarkdown`）；不引前端框架。
- 不做消息编辑、重新生成、多轮并发发送（保持单轮串行）。

## 风险与对策

- 重试可能重复计费/重复落库 → 重试沿用同一 `conversation_id` 只补发失败轮；依赖后端幂等（SEC-05）。
- 早断与新事件共存的解析分支易漏 → 覆盖现有全部事件 + `[DONE]`/EOF 各写一断言。
- 错误文案含上游细节 → 只展示后端已收敛的 `message`，不在前端拼接原始异常。
