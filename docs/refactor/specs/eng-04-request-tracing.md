# ENG-04 请求追踪与结构化日志

## 背景与问题
- `app/main.py`（第 30-46 行）在导入时手工给 `"app"` logger 挂 `StreamHandler` + `FileHandler`（落 `log/app.log`），格式 `"%(levelname)s:%(name)s:%(message)s"`，`propagate=False`。
- **无 request_id**：一次请求跨 `app/api/*`、`app/graph/runtime.py`、`app/db/repository.py`、`app/core/*` 的日志无法串起来——`log_node`（`nodes.py` 第 423 行）与 `resolve_reference` 的 `history_ctx`（第 162 行）只按 `conv=` 关联，同会话多请求会串。
- 日志是**非结构化文本**，无法按字段过滤/统计；`logger.exception` 的堆栈与业务字段混在一行。
- 后台页作业（`app/api/jobs.py`）与 uvicorn access log 各自独立，排障要人肉对齐时间。

## 目标（可验收）
1. 中间件贯穿 `request_id`：接受入站 `X-Request-ID`，缺失则生成 `uuid4().hex`；写入 `contextvars.ContextVar`；响应头回写同名 header。
2. 日志统一带字段：新增 `RequestIdFilter` 把 `request_id` 注入 LogRecord，格式改为 logfmt 行（如 `ts=… level=INFO logger=app.graph.nodes request_id=… msg=…`），继续落 `log/app.log`。
3. `request_id` 进入错误响应体（ENG-03 的 `error.request_id`）与 SSE 错误帧（ENG-03 已定）。
4. 一次请求的全部 `app.*` 日志可用同一 id 检索。

## 验收标准
- `curl -H "X-Request-ID: trace-abc" -X POST localhost:8000/api/chat ...` → 响应头 `X-Request-ID: trace-abc`；不带该头时响应头出现服务端生成的 32 位 hex。
- 该请求期间 `log/app.log` 里的若干 `app.*` 行**均含 `request_id=trace-abc`**（`rg "request_id=trace-abc" log/app.log` 命中 ≥ 2 行）。
- 新增 `tests/test_request_id.py`：用 `httpx.ASGITransport(app=app)`（同 `tests/test_chat_api.py` 第 13-14 行写法）打一个路由，断言入站 id 被透传、缺省被生成、`contextvars` 在路由内可读。
- `make test` 全绿（现有与日志格式无关的断言不回归）。
- 未配置/空 id 时不产生 `request_id=None` 这类脏字段。

## 影响范围
- 新增 `app/core/logging.py`：`setup_logging()`（构造 formatter/filter、挂 handler、固定 `log/app.log` 路径与 `propagate=False`）、`RequestIdFilter`、`request_id_var`、`get_request_id()`。
- 新增 `app/core/middleware.py`：`RequestIdMiddleware`（纯 ASGI middleware，在 `http.response.start` 前插入 header）。
- `app/main.py`：删除第 30-46 行的手搓 handler，改调 `setup_logging()` + `app.add_middleware(RequestIdMiddleware)`。
- `app/core/errors.py`：错误体与 SSE 帧填 `request_id`（读 contextvar）。
- 保持 `log/app.log` 路径、`"app"` logger 名、`propagate=False` 不变（运维 tail 目标与 `app/api/jobs.py` 依赖）。
- HTTP 层为**新增响应头**，非破坏。

## 依赖与前置
- 与 ENG-03 相互依赖：本 spec 提供 `request_id`，ENG-03 提供承载它的错误结构。建议同批合入；若单独合，本 spec 先落 middleware + 日志，错误体里先由 ENG-03 决定何时读。

## 不做什么
- 不引入 structlog / loguru。
- 不改 uvicorn access log 格式，不接集中式日志（ELK / Loki）。
- 不做 trace/span 语义（那是 OBS-01 的 Langfuse 职责），不与 Langfuse trace 打通。
- 不改日志**内容**：存量 `logger.info(...)` 文案与 `logger.exception(...)` 调用不动，只由 filter 补字段。

## 风险与对策
- `BaseHTTPMiddleware` 与 SSE `StreamingResponse` 的响应头回写时机易错 → 用纯 ASGI middleware，在 `send` 包装里抢在首个 `http.response.start` 前插入 header。
- 流式生成器里读 contextvar 拿不到值 → 生成器与请求同 task 执行，`ContextVar` 可见；单测里显式用 `contextvars.copy_context` 覆盖。
- contextvar 泄漏到后台任务（`summarizer.maybe_schedule_summary` 后台跑）→ 后台任务自带新 context、不继承 request_id，符合预期（避免张冠李戴），在 spec 注明。
- 日志量增大 → `app` logger 保持 INFO 级，filter 只加字段，不新增日志行。
