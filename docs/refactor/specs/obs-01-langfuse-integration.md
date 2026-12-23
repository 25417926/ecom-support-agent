# OBS-01 Langfuse 接入规范化（trace/span 命名、采样、失败降级）

## 背景与问题
- `app/core/observability.py` 已在图编译时挂一次 `CallbackHandler`（`attach_observability`），意图经 `tag_intent` 打进 trace 的 metadata/tags；但 **trace 名与节点 span 名全托管给 LangGraph 默认**，随框架版本变动，在 Langfuse 界面上按 span 定位"哪一节点慢/贵"时不可读、不稳定。
- **无采样开关**：每条请求全量上报。Langfuse 是自部署（`docker-compose.langfuse.yml`），压测与批量评估时 trace 洪水。
- **降级只覆盖了 `tag_intent` 的静默**：`langfuse_enabled()` 缺 key 时不挂回调没问题，但"配了却连不上"缺显式自检，问题只埋在一次 warning 里，排查成本高。

## 目标（可验收）
- **命名规范**：每轮对话一条 trace，trace 名统一 `chat`；关键节点 span 名固定为 `intent`、`retrieve_knowledge`、`tool:<name>`、`main_agent`、`fallback_reply`，供页面/脚本按名过滤与聚合。
- **采样可控**：新增 `settings.langfuse_sample_rate`（0–1，默认 1.0），按率决定该请求是否挂回调；`0` 即完全降级为不挂。
- **失败降级不阻断**：未配 key 或 Langfuse 不可达时，`/api/chat`、`make flywheel`、`make eval-flywheel` 照常；启动自检只在日志记一次，不上抛、不返回 5xx。

## 验收标准
1. `make langfuse-up` + 起服务发一条消息，localhost:3000 能看到一条名为 `chat` 的 trace，span 树含 `intent`/`retrieve_knowledge`/`main_agent`（走检索轮次），与规范一致。
2. 设 `LANGFUSE_SAMPLE_RATE=0` 起服务：不产生新 trace，业务与 `make test` 全绿；`make cost-report` 输出「窗口内没有带 intent tag 的 trace」提示（与 `data/observability/reports/cost_by_intent.txt` 现口径一致）。
3. 停掉 Langfuse 容器（三变量仍配）后发消息并 `make flywheel`：请求正常返回，日志仅出现降级 warning，无 5xx。
4. **与基线关系**：不改 `data/observability/reports/cost_by_intent.{txt,json}` 的 `rows/meta/total_tokens/total_requests` 结构；采样 >0 时意图仍由 `tag_intent` 写成 `intent:xxx` tag（`scripts/cost_by_intent.py` 的聚合口径不变）。

## 影响范围
- `app/core/observability.py`：命名配置、采样判定、client 自检与降级日志。
- `app/config.py`：新增 `langfuse_sample_rate`（与 `langfuse_public_key` / `langfuse_secret_key` / `langfuse_base_url` 同处）。
- `app/graph/runtime.py` 的 `init_graph`：挂载点不变，仅接入采样开关。
- Makefile `langfuse-up` 的 echo 提示补一行采样变量；README 初始化步骤补采样与命名说明。

## 依赖与前置
- 可观测已有 `docker-compose.langfuse.yml` + `make langfuse-up`；`.env` 三变量已配。
- SDK 为 langfuse 4.x（`CallbackHandler`、`propagate_attributes`），采样/命名 API 具体形态以 Context7 查 v4 文档为准。

## 不做什么
- 不做逐节点 `@observe` 插桩（保持 可观测「编译时挂一次、业务零侵入」）。
- 不接 LangSmith、不配 Langfuse 模型单价、不改动"trace 数据不出自家服务器"的边界。
- 不改 `/observability`、`/review`、`/topics` 页面与接口契约。

## 风险与对策
- **SDK 采样/trace 命名 API 形态不明** → 实现前 Context7 核实；查实与既有设计文档 冲突先停下确认，不凭记忆写。
- **采样率压低成本账样本量** → `cost_by_intent` 的 `meta` 记窗口天数与样本量，页面提示"样本不足可临时调回 1.0 重跑"。
- **trace 名固定与历史数据不一致** → 只影响新 trace；历史 trace 仍按 `intent:xxx` tag 计账，成本口径不破。
