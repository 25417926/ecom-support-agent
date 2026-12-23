# SEC-04 RBAC（customer/agent/admin，后台路由守卫）

## 背景与问题

- SEC-01 已给 `users.role`（`customer|agent|admin`），SEC-03 已能识别请求身份，但**没有角色授权**。
- 现状所有 `/api/*` 与后台页（`app/main.py` 的 `/admin`、`/kb`、`/rag-eval`、`/review`、
  `/observability`、`/topics`、`/acceptance*`）公开可访问，普通用户也能进后台。
- 本次按「普通客户 / 客服 / 管理员」三档把接口与页面分开。

## 目标（可验收）

- 新增 `require_role(*roles)` 依赖（`app/security/deps.py`），在 `app/main.py` 用
  `include_router(router, dependencies=[Depends(require_role(...))])` 挂到对应 router。
- 新增页面守卫 `guard_page(request, roles)`：不具备角色时返回 `RedirectResponse` 到
  `/login?next=<原路径>`（302）。
- 角色到路由的映射（落地清单）：
  - `customer`：`/api/chat`、`/api/agent`、`/api/actions/*`、`/api/feedback`、
    `/api/conversations*`、`/api/extract`；
  - `agent`：`/api/review/*`（`app/api/review.py`）；
  - `admin`：`/api/kb/*`、`/api/jobs/*`、`/api/admin/*`、`/api/observability/*`、
    `/api/rag-eval/*`、`/api/acceptance/*`、`/api/topics/*`。
- 页面：`/admin`、`/kb`、`/rag-eval`、`/observability`、`/topics`、`/acceptance*` 需 `admin`；
  `/review` 需 `agent` 或 `admin`。

## 验收标准

- 新增 `tests/security/test_rbac.py`：
  - customer 令牌调 `/api/jobs/{name}` → 403；调 `/api/chat` → 200；
  - agent 令牌调 `/api/review/queue` → 200，调 `/api/admin/overview` → 403；
  - admin 令牌以上全通。
- `curl http://localhost:8000/admin`（customer 身份、无 admin cookie）→ 302 到 `/login`；
  admin 身份 → 200。
- `make test` 绿。

## 影响范围

- `app/security/deps.py` 增 `require_role`、`guard_page`。
- `app/main.py`：各 `include_router(...)` 补 `dependencies`；后台页路由（`@app.get("/admin")` 等）
  加 `guard_page` 调用。
- 角色来源：SEC-01 的 `users.role`；令牌 claim 携带 `role`（SEC-02），守卫读 `request.state.user.role`
  为准（不信任客户端传入）。

## 依赖与前置

- SEC-03（身份注入与 `get_current_user`）。
- 页面守卫依赖登录时种下的 `ecom_support_at` cookie（SEC-02）做服务端判定；无 cookie 一律安全默认拒绝。

## 不做什么

- 不做资源级授权（如「只能看自己的工单/会话」）——会话归属由 SEC-03 的 `user_id` 派生天然约束。
- 不做用户/角色管理后台 UI、不做角色继承、不做权限点（permission）细表。

## 风险与对策

- 守卫误伤静态资源/登录页 → 白名单 `/`、`/static/*`、`/login`、`/docs`、`/openapi.json`。
- 后台页是浏览器直连（无 Bearer 头）→ 靠 cookie 判定；cookie 缺失时跳登录，不放行。
- 角色越权通过刷新令牌篡改 → role 只从服务端签发时写入并在守卫处以令牌+库双重校验，不采信请求参数。
