# SEC-06 接口限流（Redis + Lua，按用户/IP）

## 背景与问题

- 现状**无限流**：`/api/chat`（SSE，会调上游大模型）、`/api/extract`、`/api/jobs/*` 等可被无限制高频
  调用，既烧上游成本也易被恶意刷（`app/api/*` 均无防护）。
- SEC-03 已能在请求入口识别身份，正好作为限流维度；SEC-05 已引入 Redis，可直接复用连接池。

## 目标（可验收）

- 新增 `app/security/ratelimit.py`：基于 Redis + Lua 的原子计数（固定窗口 `INCR` + `EXPIRE`），
  窗口键 `ecom_support:rl:{scope}:{ident}:{window_id}`。
- 维度：已登录用户按 `str(user.id)`；未登录/白名单请求按客户端 IP（`request.client.host`）。
- 计数在**中间件**里于鉴权之后执行，覆盖 `/api/*`（白名单：`/api/auth/*`、`/openapi.json`、
  `/docs`、`/redoc`）。
- 超限返回 **429**，带 `Retry-After` 头与统一错误结构（ENG-03）。

## 验收标准

- 新增 `tests/security/test_rate_limit.py`（本地 Redis 或 `fakeredis`）：
  - 窗口内第 `N+1` 次请求返回 429 且带 `Retry-After`；
  - 窗口过期后计数归零、恢复放行；
  - Redis 不可用时 **fail-open**（放行）并告警。
- 手工：`for i in $(seq 1 61); do curl -s -o /dev/null -w "%{http_code}\n" -H
  "Authorization: Bearer $MHELP_TOKEN" -H 'Content-Type: application/json' -d '{...}' \
  http://localhost:8000/api/extract; done` 能观察到 429。
- `make test` 绿。

## 影响范围

- 新增 `app/security/ratelimit.py`；`app/main.py` 注册 `RateLimitMiddleware`（在 `BearerAuthMiddleware`
  之后，保证有身份可依）。
- 复用 `app/core/redis.py` 的 `get_redis()`（SEC-05 已建）。
- `app/config.py` + `.env.example`：`rate_limit_enabled=True`、`rate_limit_per_minute=60`、
  `rate_limit_window_seconds=60`。
- `.env.example` 已含 `REDIS_URL`（SEC-05 一并加）；`docker-compose.yml`、`Makefile` 的 redis 前置同 SEC-05。

## 依赖与前置

- SEC-03（身份识别与中间件挂载顺序）。
- SEC-05（Redis 设施与 `app/core/redis.py` 连接池）；若本 spec 先做，则同样需在
  `docker-compose.yml` 增 `redis`、`app/config.py` 增 `redis_url`、`Makefile` dev 拉起 redis。

## 不做什么

- 不做按路由差异化配额、不做漏桶/令牌桶复杂模型（固定窗口够用且易验收）。
- 不做 IP 黑名单、封禁、验证码挑战。
- 不做多实例分布式一致性（单实例 Redis 计数，符合当前单进程部署）。

## 风险与对策

- CDN/反代场景 IP 取值失真 → 只信任 `request.client.host`，不采信 `X-Forwarded-For`
  （当前无网关直连，符合总体架构）。
- 限流误伤正常用户（如聊天多轮）→ 阈值走配置、默认 60/分钟偏宽松，并按需调；健康检查与静态资源
  不在 `/api/*` 内，天然不计。
- Redis 故障 → fail-open 放行 + 告警，保证可用性优先（与 SEC-05 同策略）。
