# ENG-03 统一异常与错误响应规范

## 背景与问题
- 错误处理分散在各 router：`app/api/` 下 50+ 处直接 `raise HTTPException(status_code=NNN, detail="中文串")`（`actions.py` 第 39/51/60 行、`agent.py` 第 38-44 行、`kb.py` 第 159-340 行、`review.py` 第 48-102 行等），状态码与文案各写各的，`detail` 是唯一出口，**没有机器可读的错误码**。
- SSE 路径另起一套：`app/api/chat.py` 的 `_sse_error`（第 24-26 行）与 `app/api/actions.py`（第 80-87 行）推 `event: error` + `{"message": ...}`，前端只能按中文文案猜类型。
- 无全局异常 handler：`app/main.py` 未注册任何 `@app.exception_handler`，未捕获异常按 FastAPI 默认返回 500 纯文本，校验失败是默认 `{"detail": [...]}`。
- 后果：ENG-04 的 `request_id`、SEC 域的 401/429 都无处落；前端无法按错误码统一分派（重试 / 跳登录 / 提示）。

## 目标（可验收）
1. 在 `app/core/errors.py` 定义错误码与业务异常族：`ErrorCode`（str 枚举）+ `AppError`（基类，带 `code` / `status_code` / `message` / `details`）+ 子类 `NotFoundError` / `ConflictError` / `UpstreamError` / `UpstreamTimeoutError` / `DBUnavailableError` / `RateLimitedError` / `UnauthorizedError`。
2. 全局 handler：在 `app/main.py` 调用 `register_exception_handlers(app)`，覆盖 `AppError`、`HTTPException`、`RequestValidationError`、兜底 `Exception`。
3. 非 SSE 错误统一结构（**新增字段、保留 `detail`，向后兼容**）：
   ```json
   {"error": {"code": "CONVERSATION_NOT_FOUND", "message": "会话不存在", "details": null},
    "detail": "会话不存在", "request_id": "..."}
   ```
   `RequestValidationError` 时 `detail` 仍是原 FastAPI 数组，`error.details` 同步给出明细，状态码仍 422。
4. SSE 错误帧在 `message` 之外**追加** `code` 与 `request_id`（`message` 文案一字不改）：`event: error` + `data: {"message":"会话不存在","code":"CONVERSATION_NOT_FOUND","request_id":"…"}`。

## 错误码映射（与现有语义一一对应）
| 码 | HTTP | 现有出处 |
| - | - | - |
| `VALIDATION_ERROR` | 422 | 默认校验失败（`tests/test_chat_api.py` 第 200-203 行） |
| `CONVERSATION_NOT_FOUND` | 404 | `chat.py` / `agent.py` 会话不存在 |
| `RESOURCE_NOT_FOUND` | 404 | `review.py` / `kb.py` / `rageval.py`「不存在」 |
| `STATE_CONFLICT` | 409 | `review.py` / `kb.py` / `jobs.py`「状态不可再审 / 未注册作业」 |
| `DB_UNAVAILABLE` | 503 | SQLAlchemyError 分支（`agent.py` 第 39-41 行） |
| `UPSTREAM_UNAVAILABLE` | 502 | 上游模型/嵌入失败（`extract.py` 第 31 行） |
| `INTERNAL_ERROR` | 500 | 兜底 Exception |

## 验收标准
- 新增 `tests/core/test_errors.py`：每类 `AppError` 经 handler → 断言 `status_code`、`error.code`、`detail`；`RequestValidationError` → 422 且 `detail` 仍为数组。
- 现有 `tests/test_chat_api.py` 中 4 个错误帧断言（第 134-197 行，只校验 `payload["message"]` 与 `[DONE]` 行为）继续全绿，证明文案与终止帧未变。
- `POST /api/agent` 传未知 `conversation_id` → 响应含 `error.code == "CONVERSATION_NOT_FOUND"` 且 `detail == "会话不存在"`。
- 未捕获异常 → 500 且响应体为统一结构，`request_id` 有值（依赖 ENG-04）。

## 影响范围
- 新增 `app/core/errors.py`（错误码 + 异常 + `register_exception_handlers`）。
- `app/main.py`：调用 `register_exception_handlers(app)`。
- `app/api/*.py`：把 `HTTPException` 逐步替换为语义化 `AppError` 子类，**状态码与中文文案保持原样**；`chat.py` / `actions.py` 的 SSE 错误块改为复用统一帧构造函数并附 `code`。
- **契约变化（需标注）**：所有 4xx/5xx 响应体由「仅 `detail`」变为「`error` + `detail` + `request_id`」。属**加壳式非破坏变更**（`detail` 保留）；仅读 `detail` 的旧前端不受影响，想用 `error.code` 的需 FE 域小改。

## 依赖与前置
- 依赖 ENG-04 提供 `request_id`（可先返回 `null`，ENG-04 落地后自动填充）。
- 建议在 ENG-01 基线之后做，便于 lint 与覆盖率把关。

## 不做什么
- 不改状态码语义、不改任何中文文案（前端与 `scripts/eval_*.py` 按文案对齐）。
- 不引入完整 RFC7807（`application/problem+json`）媒体类型。
- 不改 schemas 字段、不改 SSE 其余帧。
- 不做前端改造（留给 FE 域 spec）。

## 风险与对策
- 50+ 处 `HTTPException` 替换易漏 → 用 `rg "raise HTTPException" app/api` 建清单，按 router 分批，每批跑对应 `tests/test_*_api.py`；保留对 `HTTPException` 的 handler 兜底，未替换的仍被统一包装。
- 422 结构变化可能影响未知前端消费点 → 在新结构**原样保留** `detail` 数组，并在「影响范围」明确标注给 FE。
- 兜底 handler 可能吞掉流式响应的生成器异常 → SSE 路由内的 try/except 保持现状（错误由帧承载），兜底只处理非流式返回。
