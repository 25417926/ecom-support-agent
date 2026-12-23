# FE-05 无障碍与移动端打磨

## 背景与问题

- 原生页缺无障碍：聊天页反馈按钮（`.fb-btn` 👍/👎，`index.html:252-272`、`822-833`）只有 emoji/SVG 无
  `aria-label`；引用角标与浮层 `.cite`/`.cite-pop`（`index.html:219-250`）无 `role`；模态
  （工单/退款，`index.html:337-370`、`review.html` 的 `.modal`）无 `aria-modal`、无焦点管理、Esc 处理零散；
  部分可点元素是 `div` 而非 `button`。
- 对比度存疑：`--muted: #9b8f86`（`acceptance.css:15`）在 `--cream` 上的正文对比偏低；窄屏触摸目标偏小
  （`.btn.sm` `acceptance.css:60`、`.pill` `90-92`）。
- 移动端不统一：聊天页侧栏 `@media (max-width:779px){ #sidebar{display:none} }`（`index.html:71`）
  **直接隐藏**，窄屏无法查看/切换会话；后台表格/条形图/模态在窄屏表现参差。

## 目标（可验收）

- **键盘可达**：所有可交互元素为 `button`/`a` 且可 Tab 聚焦，`focus-visible` 有清晰轮廓；
  图标按钮补 `aria-label`（反馈、引用、关闭、发送、新建会话等）。
- **模态/popover 无障碍**：模态加 `role="dialog"` `aria-modal="true"` `aria-labelledby`，打开时焦点进入、
  Tab 不逃出、Esc 关闭、关闭后焦点归位；引用浮层加 `role="tooltip"`/`aria-describedby`。
- **对比度**：正文与 `--muted` 文本在各自背景上 ≥4.5:1（调整 `--muted` 或承载背景）。
- **移动端**：360px 下聊天页侧栏改为**抽屉/底部会话条**可查看切换（不再直接隐藏）；后台表格 `.scroll-x`
  可用、模态全宽、按钮触摸目标 ≥44px；导航不溢出。

## 验收标准

- 仅用键盘可完成：发消息 → 打开引用 → 提交工单 → 切到后台页并操作（全程可见焦点、不卡死）。
- 模态打开后 Tab 循环不跑到背景；Esc 关闭；关闭后焦点回到触发按钮。
- 用对比度工具核对 `--muted` 正文 ≥4.5:1、主要按钮文字对比达标。
- 360px 下：聊天页能打开侧栏切会话；`/kb`、`/review`、`/rag-eval`、`/observability`、`/acceptance*` 可操作，
  模态可关，无整页横向滚动。

## 影响范围

- 改各页 HTML 标签/属性：`app/static/index.html`（侧栏移动端、反馈/引用/模态）、`review.html`
  （`.modal`）、`acceptance*.html`、`topic-questions.html` 等。
- 改样式：`app/static/acceptance.css`/`shell.css`（`focus-visible`、对比度、触摸尺寸、移动端断点）。
- 改脚本：`app/static/admin.js`/`shell.js`（模态焦点管理）、`index.html` 内联（侧栏开关、Esc）。

## 依赖与前置

- FE-03（后台组件统一后在统一类上补 a11y 更省）。FE-01（外壳与令牌来源，对比度变量在此调）。

## 不做什么

- 不做完整 WCAG 2.1 AA 认证审计、不做逐页屏幕阅读器回归（本轮覆盖关键交互 + 对比度）。
- 不引无障碍库；不改后端；不重排业务信息架构。

## 风险与对策

- 调色影响既有像素风观感 → 仅调 `--muted` 等对比相关变量，视觉微调、色相不变。
- 焦点管理改动面大易引入卡死 → 先在「模态 + 引用浮层」两个关键点落地，其余页渐进。
- 移动端侧栏从 `display:none` 改为可开合可能影响桌面布局 → 抽屉仅在窄屏断点内启用，桌面保持现状。
