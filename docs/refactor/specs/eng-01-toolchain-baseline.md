# ENG-01 工具链与质量基线

## 背景与问题
- `tests/` 约 70 个文件（pytest + `asyncio_mode = "auto"`，见 `pyproject.toml` 的 `[tool.pytest.ini_options]`），测试全但**无覆盖率门槛**：`make test` 只是 `uv run pytest -v`（`Makefile` 第 122-123 行），红绿全靠人看。
- **无 lint / format**：仓库无 `ruff` / `black` 配置、无 `.pre-commit-config.yaml`；`app/**` 里导入顺序、行宽、未使用变量各写各的。
- Makefile 缺规范入口：有 `test` 与一堆 `eval-*`，但没有 `lint` / `format` / `check`，`make help`（`Makefile` 第 8-10 行）也列不出这些。
- 后果：改造期（ENG-07 拆分、SEC/AGT 新增）没有机器兜底，风格漂移与死代码会随重构进主分支。

## 目标（可验收）
1. 引入 `ruff`（lint + format 二合一），配置集中在 `pyproject.toml`，规则集从保守起步（先 `E/F/I/W`，后续再增 `B`/`UP`）。
2. 引入 `pytest-cov`，`make test` 输出覆盖率并设**门槛失败**；门槛=首次实测值向下取整后写死，后续只升不降。
3. Makefile 增加 `lint` / `format` / `test-cov` / `check`，统一 `uv run` 前缀，`make help` 可列出。

## 验收标准
- `make lint` 退出码 0（对全仓执行 `uv run ruff check .`）。
- `make format` 幂等：`uv run ruff format --check .` 返回 0，连跑两次无文件变更。
- `make test` 全绿且在末尾打印覆盖率汇总；人为删掉某分支测试使覆盖率跌破门槛时，`make test` 返回非 0。
- 可复现门槛判定：`uv run pytest --cov=app --cov-report=term-missing --cov-fail-under=<门槛>`。
- `make help` 输出里能看到 `lint`、`format`、`check`。

## 影响范围
- `pyproject.toml`：新增 `[tool.ruff]`（`line-length`、`target-version = "py312"`）、`[tool.ruff.lint]`（`select` / `ignore`）、`[tool.ruff.format]`；新增 `[tool.coverage.run]`（`source = ["app"]`）与 `[tool.coverage.report]`（`fail_under`）；`dev` 组（第 27-32 行）新增 `ruff`、`pytest-cov`。
- `Makefile`：新增 `lint` / `format` / `check` 目标，`test` 追加 `--cov` 参数，`.PHONY`（第 5 行）同步。
- `ruff --fix` 会改动现有 `app/**` 与 `tests/**` 的格式/导入顺序：属**行为不变**的机械改动，但会带来较大 diff。
- 不改任何业务逻辑、不改测试断言、不改路由；**无 HTTP 契约变化**。

## 依赖与前置
- 无前置。`uv add --group dev ruff pytest-cov` 需联网。
- 与 ENG-06 的关系：CI 直接调用本 spec 产出的 `make lint` / `make test`。

## 不做什么
- 不引入 mypy / pyright 类型检查（本仓大量函数无注解，一次性上会淹没真问题，另立 spec）。
- 不配置 pre-commit / git hook。
- 不重写现有测试内容，不为提覆盖率补测试（仅暴露基线）。
- 不扫 `scripts/`、`mcp_servers/`、`data/`（先只约束 `app/` 与 `tests/`，避免一次改爆）。

## 风险与对策
- 历史代码 lint 报错成百上千 → 先用 `uv run ruff check . --statistics` 量化；首版只开 `E/F/I/W` 并 `--fix` 分批提交；`B`/`UP` 留到基线全绿后增量开。
- 覆盖率门槛拍脑袋定高会长期飘红 → 门槛固定为「现存测试跑出的实测值向下取整」，在 `pyproject.toml` 注释写明取值来源与「只升不降」。
- `ruff format` 大 diff 干扰 review → 独立分支、单独一个 `style(ENG-01): ...` 提交，与功能改动分开。
