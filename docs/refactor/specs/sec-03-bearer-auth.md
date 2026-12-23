# SEC-03 请求鉴权（Bearer 中间件，user_id 从令牌派生）

## 背景与问题

- 全部 `/api/*` 现在**无守卫**，后台页也无守卫（`app/main.py` 的 `/admin`、`/kb`、`/review` 等）。
- `user_id` 由客户端自报：`app/schemas/chat.py` 的 `ChatRequest.user_id` 被 `app/api/chat.py`、
  `app/api/agent.py` 原样喂给 `app/graph/runtime.py`，身份可伪造。
- 令牌已能签发（SEC-02），还需在请求入口校验并把身份注入，让各 API 从令牌派生 `user_id`。

## 目标（可验收）

- 新增 `app/security/deps.py`：
  - `resolve_identity(request) -> User | None`：从 `Authorization: Bearer <token>` 或 `ecom_support_at`
    cookie 解出令牌 → 查库得到用户；
  - `get_current_user(request) -> User`：无身份 → 抛 401；
  - `get_optional_user(request) -> User | None`。
- 新增 `BearerAuthMiddleware`，覆盖 `/api/*`；白名单 `/api/auth/login`、`/api/auth/refresh`、
  `/openapi.json`、`/docs`、`/redoc`；通过则 `request.state.user` 落身份，否则 401 JSON。
- `/api/chat`、`/api/agent`、`GET /api/conversations` 的 `user_id` 一律从令牌派生（`str(user.id)`）；
  请求体/查询串里的 `user_id` 字段**保留但忽略**（避免老客户端 422）。

## 验收标准

- 无令牌 `curl -N -X POST http://localhost:8000/api/chat` 返回 401；带合法 Bearer 返回 200 SSE。
- 新增 `tests/security/test_bearer.py`：白名单端点免鉴权；伪造/过期令牌 401；合法令牌时
  `get_current_user` 得到对应用户并按 `str(user.id)` 归会话。
- `AUTH_ENABLED=false` 时鉴权整体旁路（仅本地/评估用），行为退回现状。

## 影响范围

- `app/main.py` 注册 middleware；`app/api/chat.py`、`app/api/agent.py` 改从 `Depends(get_current_user)`
  取身份，再调用 `runtime.stream_turn(user_id, message, conversation_id)` / `run_turn(...)`
  （`app/graph/runtime.py` 的 `_ensure_conversation(user_id, ...)` 据此建/归会话，**签名不变**）。
- `app/schemas/chat.py`、`app/schemas/agent.py`：`user_id` 字段标记 deprecated 且不再参与逻辑；
  `app/api/conversations.py` 的 `?user_id=` 改为从令牌派生。
- 既有 API 测试（`tests/test_chat_api.py`、`tests/test_agent_api.py`、`tests/test_conversations_api.py`
  等）改用 `app.dependency_overrides[get_current_user]` 注入测试身份；`tests/conftest.py` 增
  `as_user` fixture（可传角色，跨 spec 复用）。
- 脚本加鉴权头，读 `$MHELP_TOKEN`（空则回落 `AUTH_DEV_TOKEN`）：`scripts/demo_chat.sh`、
  `scripts/demo_agent.sh`、`scripts/eval_agent.py`、`scripts/eval_agent_e2e.py`、`scripts/eval_ticket.py`、
  `scripts/eval_tools.py`、`scripts/eval_extract.py`；`demo_chat.sh` 顺带修 基础对话遗留的 `session_id` 字段。

## 依赖与前置

- SEC-02（令牌可签发）。
- `app/config.py` 增 `auth_enabled=True`、`auth_dev_token=""`（非空时导出一个开发态静态身份，
  仅非 prod 环境生效，供脚本/评估免登录）；`.env.example` 同步。
- `Makefile` 增 `dev-token` 目标（打印 `auth_dev_token`），供脚本 `MHELP_TOKEN=$(make -s dev-token)`。

## 不做什么

- 不做页面路由守卫与角色判定（SEC-04）；不做限流（SEC-06）、幂等（SEC-05）。
- 不改上游模型调用协议、图编排与业务语义；不动 `conversations.user_id` 类型。

## 风险与对策

- 鉴权上线会打断既有页面/脚本 → 同时提供 `AUTH_ENABLED=false` 全局开关与 `AUTH_DEV_TOKEN`
  静态令牌，脚本统一改带令牌并回落开发令牌；`scripts/dev.sh`、README 的演示命令同步更新。
- 早期会话以随机 UUID 作 `user_id`，切换身份后读不到旧会话 → dev 数据可接受，不做回填；
  SEC-08 起前端不再生成随机 UUID。
- SSE 与 401 时序冲突 → 中间件在进入 SSE 前就返回 401 JSON，不开启事件流。
