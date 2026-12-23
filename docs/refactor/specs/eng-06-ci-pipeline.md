# ENG-06 CI 流水线（lint + test，PR 触发）

## 背景与问题
- 仓库无任何 CI 配置：没有 `.github/workflows/`、没有 Gitee Go 流水线、没有 `.gitlab-ci.yml`。改造总纲第 3.2 节确认「无 CI」。
- 质量全靠本地自觉：`Makefile` 只有 `test`（第 122-123 行），`make lint` 尚不存在（ENG-01 才引入）；PR 上没有机器挡 lint 与测试红。
- 测试有环境依赖：`tests/conftest.py` 在函数级建库（`settings.test_database_url`，默认 `ecom_support_base_test`，第 34 行），`app.config.settings` 在 import 时求值必填项（第 15-23、77 行）。CI 若不给 MySQL 与占位环境变量，连 `pytest` 都起不来。
- 部分测试触及真实外部依赖（Milvus / 上游 / MCP），需与纯单测区分，否则 CI 长期飘红。

## 目标（可验收）
1. PR（与 push）触发一条流水线：`lint` → `test`，任一失败即 PR 红灯。
2. 用 `uv` 安装依赖并缓存，单次运行时间可控（**不装 `ml` 重依赖组**）。
3. MySQL 以 service 容器提供，注入占位必填环境变量，`make test` 能跑通。
4. 需要 Milvus / 真实上游 / MCP 的用例显式打 marker 并在 CI 跳过，本地可选择性运行。

## 验收标准
- 新开 PR → workflow 自动运行且通过；输出含 `make lint` 与 `make test`（带覆盖率）两步日志。
- 故意在 `app/` 引入一处 lint 错误 → `lint` job 失败。
- 故意改红一个单测 → `test` job 失败。
- ENG-01 的覆盖率门槛在 CI 生效：低于门槛即失败。
- workflow 落位 `.github/workflows/ci.yml`（平台为 GitHub）；若平台为 Gitee 则改等价流水线（见风险）。

## 落地步骤（具体）
1. `actions/checkout` → `astral-sh/setup-uv`（启用缓存）→ `uv sync --group dev`（不含 `ml`）。
2. `services.mysql`（image `mysql:8.0`，`root`/`root`，端口 `3306`），healthcheck 就绪后再跑测试。
3. workflow 级 `env` 注入占位必填项（与 `tests/test_config.py` 的 `_REQUIRED`，第 11-17 行一致）：`CHAT_MODEL`、`CHAT_BASE_URL`、`CHAT_API_KEY`、`EMBED_API_KEY`、`RERANK_API_KEY`；并设 `TEST_DATABASE_URL` 指向 service MySQL。
4. 步骤：`make lint` → `make test`。
5. `tests/` 中含 Milvus / 上游 / MCP 的用例（如 `tests/kb/test_milvus_hybrid.py`、`tests/tools/test_mcp_servers.py`）标记 `@pytest.mark.integration`，CI 追加 `-m "not integration"`。

## 影响范围
- 新增 `.github/workflows/ci.yml`。
- `pyproject.toml`：`[tool.pytest.ini_options]` 增 `markers = ["integration: 需真实 Milvus/上游/MCP"]`；`addopts` 默认 `-m "not integration"`（本地 `make test` 与 CI 行为一致）。
- `tests/` 若干文件：仅**新增 marker 标记**，不改断言逻辑；可用 `tests/conftest.py` 的 `pytest_collection_modifyitems` 按目录/文件名自动打标，避免逐文件改动。
- `Makefile`：无新增（复用 ENG-01 的 `lint` / `test`）；如需本地跑集成集，可另加 `test-integration` 目标（可选）。
- 不改业务代码、不改 HTTP 契约。

## 依赖与前置
- **依赖 ENG-01**（`make lint` / `make test` / 覆盖率门槛必须先存在）。
- 依赖平台可跑 CI（总纲第 8 节待确认项）；「CI 无 Milvus」是刻意的设计选择。

## 不做什么
- 不做构建 / 发布 / 镜像推送，不做 CD。
- 不跑 `ml` 组（分类器的 torch / transformers，太重）。
- 不上传评估报告、不跑 `make eval-*`（需真实上游与 Milvus，留给人工或夜间流水线，后续单独 spec）。
- 不引入 pre-commit、不强制 PR 模板。

## 风险与对策
- 无 Milvus 导致部分测试无法跑 → marker + CI 跳过；若需真跑，依赖里已有 `pymilvus[milvus-lite]`，可用 Milvus Lite，特性不全时仍按 marker 跳过。
- 上游 key 缺失使 `import app.config` 失败 → 用占位 env（不需真实调用；`tests/conftest.py` 的 `_no_langfuse` 已关观测）。
- 平台不是 GitHub → 先确认平台（总纲待评审项），Gitee 用 Gitee Go，步骤与上述等价；本 spec 先按 GitHub 写，换平台只换 YAML 外壳。
- Windows 本地与 ubuntu runner 差异 → runner 用 `ubuntu-latest`；`Makefile` 首行 `export PYTHONUTF8 = 1`（第 3 行）在 CI 下同样生效，中文 DDL / 知识库读取不炸。
