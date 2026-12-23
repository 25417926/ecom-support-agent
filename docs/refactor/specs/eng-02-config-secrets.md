# ENG-02 配置与密钥治理

## 背景与问题
- `app/config.py` 是单一 `Settings`（pydantic-settings，`env_file=".env"`，第 8-9 行）：`chat_model` / `chat_base_url` / `chat_api_key` / `embed_api_key` / `rerank_api_key` 故意无默认=必填（第 15-23 行），其余是带默认的调优常量；`database_url` 默认值内嵌 `root:root` 明文（第 32-33 行）。
- `settings = Settings()` 在**模块导入时**求值（第 77 行）：缺项会立刻抛 `ValidationError`，但只报「字段 + Field required」，不告诉人**一次缺了几个、缺在哪、该往 `.env` 填什么**；非必填项写错（如 `DATABASE_URL` 少了 `mysql+asyncmy://`）要到第一次连库才炸。
- 无**分环境**：dev / test / prod 共用同一份 `.env`，测试库靠 `TEST_DATABASE_URL` 手工约定。
- `scripts/dev.sh` 只检查 `.env` 文件是否存在（第 14-17 行），内容合法性不查。
- 无「生产不许用弱口令」护栏：prod 下沿用默认 `root:root` 不会被拦。

## 目标（可验收）
1. 分环境：新增 `app_env`（`dev` / `test` / `prod`，默认 `dev`），按环境加载 `.env` + `.env.<app_env>`（后者覆盖前者）。
2. 启动自检：构造 `Settings` 失败时**聚合打印全部缺项/非法项**并给出「照 `.env.example` 填」的指引，以非 0 退出；新增 `Settings.validate_startup()` 做语义检查（URL scheme、prod 弱口令、Langfuse 三键是否成套）。
3. 缺关键项即启动失败：`make dev` / `uv run uvicorn app.main:app` 在缺 `CHAT_*` 时直接起不来，而不是首个请求才报 401。
4. 离线自检入口 `scripts/check_config.py`（`make check-config`），不启动服务即可校验当前 `.env`。

## 验收标准
- 同时删掉 `CHAT_MODEL` 与 `EMBED_API_KEY` 后 `uv run python -c "import app.config"` **一条报错里同时列出两个缺项**并退出非 0。
- `APP_ENV=prod` 且 `DATABASE_URL` 仍为默认 `root:root` → 启动被拒并提示「生产环境禁止默认弱口令」；`dev` 下放行。
- `APP_ENV=prod` 且只填了 Langfuse 三键中的两个 → 自检失败并点名缺哪个。
- `make check-config` 对当前 `.env` 返回 0，打印生效环境与关键项来源。
- `tests/test_config.py` 现有 4 个用例（必填项缺失、默认值、env 覆盖）继续全绿；新增用例覆盖聚合报错与 prod 护栏。

## 影响范围
- `app/config.py`：新增 `app_env` 与多 env 文件加载、`validate_startup()`；`settings = Settings()` 改为经 `load_settings()` 包装（捕获 `ValidationError` → 逐条格式化 → `SystemExit(1)`）。**对外仍是模块级 `settings`**，`from app.config import settings` 的 20+ 处引用不变。
- `app/main.py`：lifespan 首行调用 `settings.validate_startup()`（在 Milvus 预热、`init_graph` 之前）。
- `.env.example`：补 `APP_ENV=dev` 与分环境说明；`.gitignore` 已挡 `.env.*`（第 7 行），新增 `.env.prod` 等副本不会进库，无需改。
- 新增 `scripts/check_config.py` 与 `Makefile` 的 `check-config` 目标。
- 不改现有字段名/默认值语义，不改 DB 连接串格式；`.env` 迁移零成本。

## 依赖与前置
- 无前置。ENG-06 的 CI 需注入占位必填项（与本 spec 的报错清单一致），建议先合本 spec。

## 不做什么
- 不接 KMS / Vault / 密钥轮换。
- 不做配置热重载。
- 不把密钥移出 `.env`、不新增加密层（仍靠 `.gitignore` 兜底）。
- 不改调优常量（`recall_top_k`、`evidence_confidence_threshold` 等）的数值与位置。

## 风险与对策
- pydantic-settings 默认大小写不敏感，易与平台环境变量混淆 → 统一用大写环境变量名（`APP_ENV` 读作 `app_env`），`.env.example` 写清。
- 聚合报错依赖 `ValidationError.errors()` → 解析 errors 列表按字段逐条打印，不臆造文案。
- `app_env=test` 与现有 `TEST_DATABASE_URL` 可能重叠 → 明确：test 只切换「加载哪个 env 文件 + 是否放宽自检」，测试库地址仍由 `TEST_DATABASE_URL` 决定，避免回归。
