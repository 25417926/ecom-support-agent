# FE-03 后台各页统一组件与响应式

## 背景与问题

- 后台各页（`app/static/admin.html`、`kb.html`、`rageval.html`、`review.html`、`observability.html`、
  `topics.html`、`topic-questions.html`、`acceptance*.html`）**共享 `acceptance.css`**（令牌与
  `.topbar/.nav/.btn/.pill/.panel/.tbl/#toast`，`acceptance.css:9-153`）与 `acceptance.js`（`$`/`el`/
  `toast`/`api`/`scoreCell`/`missingBox`/`jobButton`），但每页仍各自内联大量一次性组件样式
  （如 `admin.html:15-39` 的 `.mod`、`kb.html`、`rageval.html` 的 ledger、`review.html` 的卡片与 `.modal`）。
- 响应式不统一：表格靠 `.scroll-x`（`acceptance.css:111`）局部横滑，导航仅在 `640px` 折行
  （`admin.js:59`），模态、条形图、作业按钮组在窄屏表现各异；触摸目标偏小（`.btn.sm` `acceptance.css:60`、
  `.pill` `90-92`）。

## 目标（可验收）

- **组件收敛**：把跨页重复的组件样式（卡片 `.mod`/`.panel`、表格 `.tbl`、药丸 `.pill`、提示 `.tip`/
  `.miss`、日志 `.logbox`、作业 `.jobrow`、模态、加载态）统一到 `acceptance.css`（或 FE-01 的
  `shell.css`），各页删除重复内联，只保留本页独有样式。
- **统一加载/缺失/错误态**：取数统一走 `acceptance.js` 的 `api()` + `missingBox()`（`173-175`），加载态统一
  （骨架/「加载中…」），失败统一 `toast()`。
- **响应式**：断点统一（`<=640` 窄屏、`641-900` 平板、`>900` 桌面）；表格外层统一 `.scroll-x`；
  模态在窄屏全宽；导航在窄屏折行/横滑不溢出；触摸目标 ≥44px。
- 每页可**单独迁移**，迁移后既有取数与交互不回退。

## 验收标准

- 360px 宽下逐页可用：无整页横向滚动；表格可横向滑动看全；模态可打开/关闭且不溢出；按钮可点。
- `/admin`、`/kb`、`/review`、`/rag-eval`、`/observability`、`/topics`、`/topics/questions`、
  `/acceptance*` 的卡片/表格/药丸/提示视觉一致（同一套类）。
- 取数失败时显示统一 `missingBox`/`toast`（如 `/observability` 缺 Langfuse、`/rag-eval` 缺报告）。
- 迁移前后各页功能对照无回退（重跑按钮、日志窗口、筛选、分页照常）。

## 影响范围

- 改 `app/static/acceptance.css`（补统一组件与断点）；改各后台页内联 `<style>` 与取数脚本引入。
- 复用/微调 `app/static/acceptance.js`、`app/static/admin.js`（导航见 FE-01）。
- 不改后端与各 API（`app/api/admin.py`、`kb.py`、`rageval.py`、`review.py`、`observability.py`、
  `topics.py`、`acceptance.py`、`jobs.py`）。

## 依赖与前置

- FE-01（统一外壳与令牌来源）。FE-03 在壳之上收敛组件；若 FE-01 未落，可在现有 `acceptance.css` 内做。

## 不做什么

- 不重写各页取数/业务逻辑；不换像素风配色；不引外部 CSS 框架、组件库或图表库（条形图/混淆矩阵仍纯 HTML/CSS）。
- 不做后台页鉴权（那是 SEC-04）；不做页面合并为 SPA。

## 风险与对策

- 单文件内联样式多，一次性大改易回归 → **每页一个独立提交**，保留原类名以免选择器失配。
- 断点改动影响宽屏观感 → 断点只在窄屏新增规则，桌面保持现状。
- `acceptance.js` 被多页共用 → 只增不改既有函数签名（`api`/`toast`/`jobButton` 等）。
