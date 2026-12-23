# SEC-08 前端登录页与鉴权接入

## 背景与问题

- SEC-02~SEC-04 已具备登录、鉴权、RBAC，但前端仍**无登录入口**：`app/static/index.html` 用
  `getUserId()` 在 localStorage 生成随机 UUID 当 `user_id` 自报（见 `index.html:574-581`），
  各取数脚本直接 `fetch("/api/..."）`，不带令牌；后台页也无人管。
- 鉴权上线后，不接前端会全线 401。本次把原生 HTML/JS 前端接入令牌体系（仍是原生、无构建链）。

## 目标（可验收）

- 新增 `app/static/login.html` 与 `/login` 路由（`app/main.py`，`include_in_schema=False`）；
  表单提交调 `POST /api/auth/login`，成功后把 access/refresh 存 localStorage 并跳转 `next` 或 `/`。
- 新增 `app/static/auth.js`：统一 `authedFetch()`——自动带 `Authorization: Bearer`，遇 401 用
  refresh 换新 access 重试一次，仍失败则清令牌跳 `/login`；提供 `logout()`。
- `app/static/index.html`、`admin.html` 及各后台页取数脚本改用 `authedFetch()`；移除随机 UUID 逻辑，
  请求体**不再携带 `user_id`**（改由令牌派生）。
- 页面顶部加「退出登录」；未登录打开后台页由 SEC-04 守卫 302 → `/login`。

## 验收标准

- 未登录打开 `/` 可读静态页，但发消息触发 401 → 自动跳 `/login`；登录后可正常聊天，且会话归属
  令牌身份（`GET /api/conversations` 返回该用户会话，不再需要 `?user_id=`）。
- 刷新页面令牌仍在（localStorage 持久）；access 过期时 `authedFetch` 自动刷新并重试成功；
  点「退出」后清 localStorage 与 cookie 并跳 `/login`，再访问后台页被拦。
- 手工走完一遍：login → 聊天 → 后台 `/admin`（admin 身份）→ 退出。

## 影响范围

- 新增 `app/static/login.html`、`app/static/auth.js`；`app/main.py` 增 `/login` 路由。
- 改造 `app/static/index.html`（`send()`、`loadConversations()`、`loadMessages()`、`fetch("/api/feedback")`、
  `/api/actions/*` 等调用点）、`app/static/admin.html`、`admin.js`、`acceptance.js` 及各 `<page>.html`
  内联取数脚本：统一经 `authedFetch()`；删除 `getUserId()` 及其 localStorage 用法。
- cookie：登录响应已由 SEC-02 种下 httpOnly `ecom_support_at`（供服务端页守卫与直连）。

## 依赖与前置

- SEC-02（登录/刷新/登出接口）、SEC-04（页守卫与 401/302 语义）。
- FE-01（统一外壳与导航）——登录页与「退出」按钮应复用统一外壳，避免又造一个孤立页；若 FE-01 未先落，
  本次按现有页面风格最小实现，待 FE-01 再收编。

## 不做什么

- 不做注册、找回密码、第三方/SSO 登录。
- 不做前端路由框架、不引入构建链（仍原生 HTML/JS）。
- 不做多标签页同步登出（可后续）、不做「记住我」以外的会话策略。

## 风险与对策

- 令牌存 localStorage 有 XSS 面 → access 短 TTL、refresh 仅用于换代；不在本期扩大 DOM 注入面
  （沿用现有 `renderMarkdown` 行为）。
- 禁用 JS 时无法登录 → 服务端页守卫安全默认拒绝（跳登录），不存在「无 JS 绕过」。
- SSE 直连需带令牌 → 现有 `fetch("/api/chat")`、`fetch("/api/actions/resume")` 经 `authedFetch`
  自动带头，事件流不受影响。
