# SEC-05 接口幂等（幂等键去重，防重复提交）

## 背景与问题

- 写类接口重复提交会造成副作用重复：`POST /api/actions/create-ticket`、`/api/actions/create-refund`
  （`app/api/actions.py`）重复点会各建一张工单；`POST /api/kb/ingest`、`/api/kb/staging/approve`
  （`app/api/kb.py`）与 `POST /api/review/{id}/approve`（`app/api/review.py`）重复提交会重复入库；
  `POST /api/jobs/{name}`（`app/api/jobs.py`）重复发起会抢产物（现仅靠内存态挡重入）。
- `create_ticket` 的 `ticket_no` 唯一只保证「不撞号」，不保证「同一次提交只生效一次」。
- 本次引入基于 Redis 的幂等键去重，让客户端可安全重试。

## 目标（可验收）

- 客户端在写接口请求头带 `Idempotency-Key`（客户端生成，建议 UUID）。
- 服务端用 Redis `SET key value NX EX ttl` 去重：
  - 首次：放行执行，执行结果缓存到该键（TTL 默认 24h）；
  - 命中「已完成」：直接回放首次结果（同状态码、同响应体）；
  - 命中「处理中」：返回 409 与统一错误码（ENG-03 结构）。
- 无 `Idempotency-Key` 头时**旁路**（保持现状），不构成破坏性变更。

## 验收标准

- 新增 `tests/security/test_idempotency.py`（用本地 Redis 或 `fakeredis`）：
  - 同键两次 `POST /api/actions/create-ticket`，`tickets` 表只多一行、两次响应一致；
  - 不同键两次 → 各建一单；
  - 不带键两次 → 各建一单（旁路）；
  - 键在 TTL 内保持、TTL 过期后同键可再次生效。
- `make test` 绿。

## 影响范围

- 新增 `app/security/idempotency.py`：`idempotency_guard(...)` 依赖工厂（可在 router 级或单路由挂
  `Depends`），含「处理中/已完成」状态封装与结果回放。
- 新增 `app/core/redis.py`：`get_redis()`（异步客户端，连接 `settings.redis_url`），全项目共用一个
  连接池（SEC-06 复用）。
- 挂载点：`app/api/actions.py`、`app/api/kb.py`、`app/api/review.py`、`app/api/jobs.py` 的写路由。
- `app/config.py` + `.env.example`：`redis_url="redis://localhost:6379/0"`、
  `idempotency_enabled=True`、`idempotency_ttl_seconds=86400`。

## 依赖与前置

- SEC-03（身份/统一错误中间件位置）。
- **Redis 为新增设施**，本 spec 首次引入：
  - `docker-compose.yml` 增加 `redis` 服务（`image: redis:7-alpine`、`ports: 6379:6379`、
    命名卷、`healthcheck`）；
  - `app/config.py` 增加 `redis_url` 等键（见上）；
  - `Makefile` / `scripts/dev.sh` 的 `docker compose up -d ...` 命令**一并拉起 redis**
    （`mysql redis etcd minio milvus-standalone`）。
- `pyproject.toml` 增依赖 `redis`（`uv add redis`）。

## 不做什么

- 不做全站幂等：只覆盖上列写类接口，不改读接口与 SSE（`/api/chat`、`/api/actions/resume`）。
- 不自动由请求体指纹生成幂等键（键由客户端负责，语义更明确）。
- 不做分布式锁（flock/Lua 锁）；不做幂等记录持久化到 MySQL。

## 风险与对策

- 响应缓存与流式不兼容 → 幂等只挂 JSON 写接口，明确排除 SSE。
- Redis 故障导致写业务不可用 → 采用 **fail-open**：Redis 异常时放行并 `warning` 告警，幂等降级，
  业务不中断（幂等是增强、不是可用性前提）。
- 键空间污染/串键 → 统一前缀 `ecom_support:idem:` 并拼入用户身份与路由名，避免不同用户同键互相回放。
