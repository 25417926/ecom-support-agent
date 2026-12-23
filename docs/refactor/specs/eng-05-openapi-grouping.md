# ENG-05 OpenAPI 分组与示例

## 背景与问题
- `app/main.py` 第 75 行 `FastAPI(title="电商售后智能客服", version="0.1.0")`：无 `openapi_tags` / `description`。
- 14 个 router（`app/api/*.py`）大多 `APIRouter()` 或仅带 `prefix`（`admin.py` 第 18 行、`kb.py` 第 28 行、`observability.py` 第 33 行等），**无一设置 `tags`**；近 40 个接口在 `/docs` 里混成一列，分不清「对话」「知识库」「运营后台」「观测」。
- 请求/响应模型注释稀少：仅 `app/schemas/chat.py`（第 9-13 行）有 `description`，其余 schema 裸字段；无 `responses` 示例，ENG-03 的统一错误结构也未登记。
- 后台页路由（`/admin`、`/kb`、`/review`、`/observability`、`/acceptance` 等）在 `main.py` 里已 `include_in_schema=False`，本就不该进 `/docs`（保持）。

## 目标（可验收）
1. 每个 router 挂 `tags`，`/docs` 按域分组，`/redoc` 可用。
2. `app/main.py` 用 `FastAPI(..., openapi_tags=[...], description=...)` 定义各域的展示名与说明。
3. 关键接口补 `summary` 与 `responses` 示例（至少 `/api/chat`、`/api/agent`、`/api/kb/search`、`/api/actions/create-ticket`），`responses` 覆盖 4xx/5xx 统一错误结构（引用 ENG-03 的 schema）。
4. 从 `/docs` 页面可直接调通（请求体有可用示例）。

## 分组方案（落地到 APIRouter）
| tag | 收录 router |
| - | - |
| 对话与 Agent | `chat.py`（`/api/chat`）、`agent.py`（`/api/agent`）、`actions.py`（`/api/actions/*`）、`conversations.py`（`/api/conversations`）、`extract.py`（`/api/extract`） |
| 知识库与 RAG | `kb.py`（`/api/kb/*`）、`rageval.py`（`/api/rag-eval/*`） |
| 运营后台 | `review.py`（`/api/review/*`）、`topics.py`（`/api/topics/*`）、`acceptance.py`（`/api/acceptance/*`）、`feedback.py`（`/api/feedback`） |
| 观测与成本 | `observability.py`（`/api/observability/*`） |
| 系统 | `admin.py`（`/api/admin/*`）、`jobs.py`（`/api/jobs/*`） |

## 验收标准
- `GET /openapi.json`：顶层 `tags` 数组按上表列出（含 `name` / `description`）；各 path 的 `tags` 非空且落在表内。
- `GET /docs` 按五个分组渲染；`GET /redoc` 返回 200。
- 新增 `tests/test_openapi.py`：`app.openapi()` 断言（a）五组 tag 齐全、（b）**现有 path 集合与改造前完全一致**（防分组时误改路径）、（c）关键 path 带 `responses` 示例。
- `make test` 全绿（现有 API 测试直接打具体 path，不受 tags 影响）。

## 影响范围
- `app/api/*.py`：各自改为 `APIRouter(tags=["<域>"])`；已带 `prefix` 的（admin / kb / rageval / observability / acceptance / jobs）保留 prefix，仅补 tags。**path 与 prefix 一律不动**。
- `app/main.py`：新增 `TAGS` 常量与 `FastAPI(description=…)`；静态页路由维持 `include_in_schema=False`。
- `app/schemas/*.py`：给关键请求/响应模型补 `Field(description=...)` 与 `json_schema_extra` 示例，**不增删字段**。
- 若 ENG-03 未产出 `AppError` schema，新增 `app/schemas/errors.py` 供 `responses` 引用（或内联描述）。
- HTTP 契约（路径、状态码、字段）不变。

## 依赖与前置
- 无硬前置。`responses` 里的统一错误结构建议在 ENG-03 之后补，以免示例与真实 body 脱节。
- 受 ENG-01 的 lint 约束（import/格式需合规）。

## 不做什么
- 不改任何 path / prefix / 方法。
- 不生成客户端 SDK，不导出 Postman / Insomnia 集合。
- 不改静态页路由与前端（`include_in_schema=False` 的页保持隐藏）。
- 不引入第三方文档 UI（保持 FastAPI 自带 `/docs` 与 `/redoc`）。

## 风险与对策
- tag 命名不统一（中英文混写）→ 在 `app/main.py` 定义 `TAGS` 常量，各 router 从常量引用，避免拼写漂移。
- 给 schema 加示例时误改字段 → 只加 `description` / `json_schema_extra`，不改字段名与类型；`tests/test_schemas.py` 作回归。
- `responses` 示例与真实错误体脱节 → 示例 schema 直接复用 ENG-03 的 `AppError` 模型，单一来源。
