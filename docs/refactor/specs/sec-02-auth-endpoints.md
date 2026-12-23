# SEC-02 认证接口（登录/登出/刷新，JWT access+refresh）

## 背景与问题

- SEC-01 有了 `users` 表和密码校验，但还没有「把身份换成令牌」的入口。
- 现状无任何 `/api/auth/*`，前端也无处登录；所有接口靠客户端自报身份。
- 本次给出登录、刷新、登出三个接口，签发双令牌（access 短时 + refresh 长时），并让 refresh 可被吊销。

## 目标（可验收）

- `POST /api/auth/login`：`{username, password}` → `{access_token, refresh_token, token_type:"bearer",
  expires_in, role}`；校验失败返回 401。
- `POST /api/auth/refresh`：合法 refresh → 新 access，并按轮换策略换发新 refresh（旧 refresh 立即失效）。
- `POST /api/auth/logout`：吊销当前 refresh（写 `refresh_tokens.revoked_at`）。
- access 无状态 JWT（HS256，密钥来自配置），TTL 默认 30 分钟；refresh TTL 默认 14 天，**只存哈希**。
- 登录响应同时种一个 httpOnly 的 `ecom_support_at` cookie（承载 access token），供后台页服务端守卫
  （SEC-04）与页面直连场景使用。

## 验收标准

- 新增 `tests/test_auth_api.py`：登录拿到双令牌并可用 access 调受保护接口；错误口令 401；
  伪造/过期 access 401；refresh 后旧 refresh 失效、新 access 可用；logout 后该 refresh 401。
- `make test` 绿。

## 影响范围

- 新增 `sql/refactor/sec02-refresh-tokens.sql`（`refresh_tokens`：`id / user_id / jti / token_hash /
  expires_at / revoked_at / created_at`，`uk_jti`、`idx_user_id`）；conftest 追加 DDL 与 `_TABLES`。
- `app/db/models.py` 追加 `RefreshToken`；`app/db/repository.py` 追加 `insert_refresh_token` /
  `find_refresh_token` / `revoke_refresh_token` / `revoke_user_refresh_tokens`。
- 新增 `app/security/tokens.py`（`create_access_token` / `create_refresh_token` / `decode_token`）、
  `app/api/auth.py`、`app/schemas/auth.py`；`app/main.py` `include_router(auth_router)`。
- `app/config.py` + `.env.example`：`auth_enabled=True`、`auth_jwt_secret`、
  `access_token_ttl_minutes=30`、`refresh_token_ttl_days=14`。

## 依赖与前置

- SEC-01（`users` 表、`verify_password`）。
- ENG-02：`auth_jwt_secret` 缺项时启动即失败（禁止内置默认弱密钥兜底）。
- `pyproject.toml` 增依赖 `pyjwt`（`uv add pyjwt`）。JWT 用 Python 库实现，**不引入** sa-token/satoken
  这类 Java 系鉴权框架，不换技术栈。

## 不做什么

- 不做注册、找回密码、验证码、第三方/OAuth 登录。
- 不做权限判定（归 SEC-04）；login 只负责换令牌。
- 不做 refresh 过期行的定时清理任务（过期行先留库，清理后续 spec 再议）。

## 风险与对策

- refresh 泄露可长期续命 → 轮换（每次 refresh 吊销旧 jti 再发新）+ 只存 `token_hash`，不存明文。
- access 无状态不可主动吊销 → 短 TTL 兜底 + 前端 401 自动 refresh（SEC-08）；登出只吊销 refresh。
- 令牌经 header 传递与 SSE 共存 → SSE 由 `fetch` 发起可带 `Authorization` 头，无阻塞（SEC-08 落实）。
- 密钥治理：`auth_jwt_secret` 入 `.env`、不进 git；测试与 CI 用独立测试密钥，不与 dev 复用。
