# FE-01 统一外壳与导航/主题（抽公共布局与组件）

## 背景与问题

- 前端是十来个原生页各自为政：聊天页 `app/static/index.html`（单文件约 58KB）内联了自己的 `:root`
  色板与 `header`（`index.html:14-120`），后台页则各自引 `acceptance.css` 的同一套色板、再由
  `admin.js` 的 `mountAdminNav()` 把导航**运行时注入**（`admin.js:112-121`、各页 `mountAdminNav("/kb")` 等）。
- 结果：同一套设计令牌在 `index.html` 与 `acceptance.css` 里各存一份（`--ink/--fur/--coral/...`），
  导航在聊天页与后台页之间不互通（聊天页只能靠 `admin.js` 里那行「聊天页 →」单向跳转）。
- 无主题概念、无统一「退出登录」位置；SEC-08 要落登录页与鉴权接入，缺一个可复用的页壳。

## 目标（可验收）

- 新增 `app/static/shell.css`：把设计令牌（`:root` 变量）与公共组件样式（`.topbar`、`.nav`、`.btn`、
  `.pill`、`.panel`、`#toast` 等，现散在 `acceptance.css:9-153` 与 `index.html` 内联）**收敛为单一来源**。
- 新增 `app/static/shell.js`：暴露 `mountShell({brand, active, actions})`，在页面渲染统一顶栏 + 全站导航
  （导航集合 = `admin.js:14-30` 的 `NAV` **超集**，含聊天页「/」），并暴露 `theme.toggle()`（写
  `localStorage` 键 `ecom_support_theme`，刷新保持）与一个「退出登录」插槽（占位，由 SEC-08 接 `auth.js` 的 `logout()`）。
- 各页在 `<head>` 引 `shell.css`、在页尾引 `shell.js` 并调 `mountShell(...)`；`admin.js` 的
  `mountAdminNav()` **保留同名同签名**，内部改为转调 `mountShell`（旧的 `window.mountAdminNav` 不消失）。
- **逐页渐进迁移**：每页可单独切换引用与调用而不影响其它页；页面 URL、后端路由（`app/main.py:95-163`）一律不动。

## 验收标准

- 打开 `/`（聊天页）与 `/admin`、`/kb`、`/observability`、`/topics`、`/acceptance` 等，顶栏与导航
  视觉一致、能互相跳转；聊天页也出现在导航里。
- 令牌只有一份（`shell.css`）：删掉某页内联 `:root` 后配色不变（= 从 shell.css 继承）。
- 主题切换后刷新仍在（`ecom_support_theme` 生效）；`mountAdminNav()` 旧调用点行为不变（回归后台各页导航正常）。
- 至少迁移 3 页（聊天页 + 2 个后台页）作为落地证据，其余页保持现状不报错。

## 影响范围

- 新增 `app/static/shell.css`、`app/static/shell.js`。
- 改 `app/static/admin.js`（`renderAdminNav/mountAdminNav` 转为壳的薄封装）；`app/static/acceptance.css`
  **不改**（保留，供未迁移页继续用），由 `shell.css` 承载统一令牌。
- 改 `app/static/index.html` 头部（`header` 与内联 `:root` 换成壳）；各后台页 `<head>`/页尾引壳。
- `app/main.py` 无改动（URL 与路由不变）。

## 依赖与前置

- 无（可与 SEC 系列并行）。与 **SEC-08（前端登录页与鉴权接入）** 的衔接：SEC-08 的 `login.html` 复用
  `mountShell()` 渲染同一顶栏（不带全站导航，仅品牌 + 登录卡片）；「退出登录」按钮由 FE-01 提供插槽，
  SEC-08 填 `logout()` 实现。若 FE-01 未先落，SEC-08 按现有风格最小实现，待 FE-01 收编。

## 不做什么

- 不引入构建链、不引前端框架/组件库（仍原生 HTML/JS/CSS）。
- 不做客户端 SPA 路由、不合并页面为单页；不改页面 URL、不改后端路由。
- 本轮只统一「外壳/导航/主题/令牌」，不动各页业务样式（气泡、表格、图表等留 FE-03）。

## 风险与对策

- 迁移期新旧两份样式并存冲突 → 同名 CSS 变量以 `shell.css` 为准，页面**逐页**改，未迁移页零改动。
- `admin.js` 被所有后台页依赖，改坏会全站导航失效 → 保持 `window.mountAdminNav` 名称与签名，
  内部转调壳；先本地跑通全部后台页再合。
- 聊天页顶栏含业务元素（头像/在线态）→ `mountShell` 支持 `actions` slot 注入，业务元素以插槽保留。
