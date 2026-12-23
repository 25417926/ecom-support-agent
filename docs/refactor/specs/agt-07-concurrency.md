# AGT-07 并发与多会话（连接池、并发上限、隔离）

## 背景与问题
- **连接池未配置**：`app/db/base.py` 是
  `create_async_engine(settings.database_url, pool_pre_ping=True)`——未设
  `pool_size` / `max_overflow` / `pool_recycle`，并发请求下易排队/挂死，长期连接无回收。
- **checkpointer 单文件 + 全局单例**：checkpointer 是 `AsyncSqliteSaver`
  （`settings.checkpointer_db_path`，`data/agent_checkpoints.sqlite`），同文件写有锁；
  `runtime` 持全局 `_graph` / `_cm` 单例——多 uvicorn worker 各持自己的 sqlite 连接，
  同一 `conversation_id` 的 thread 状态跨 worker 读不到。
- **无并发上限**：单进程内可无限并发起 turn，每次 turn 又含多次模型/工具调用
  （`max_agent_steps` 只是单会话内步数上限），无全局准入。
- **同会话可交错**：同一 `conversation_id` 两个并发请求会交错
  `_ensure_conversation`→`append_message`→`ainvoke`→checkpointer 写入，有串话风险。
- **防抖进程内**：`summarizer._running` 是进程内 dict，多 worker 防抖失效（AGT-05 已记）。

## 目标（可验收）
1. **连接池显式化**
   - `db/base.py` 从 `settings` 读 `db_pool_size` / `db_max_overflow` / `db_pool_recycle`
     （合理缺省，不改变现有行为基调），并加池用量日志。
2. **图执行并发上限**
   - `runtime` 侧用 `asyncio.Semaphore`（`settings.max_concurrent_turns`）限制同时在跑的 turn。
   - 超出排队而非直接失败（不返回 5xx）。
3. **会话级隔离**
   - 同一 `conversation_id` 的 turn 串行化（按 cid 的锁/队列），保证
     `append_message` + `ainvoke` + checkpointer 写不交错；不同会话完全并行。
4. **多 worker 说明与启动自检**
   - 文档写明 sqlite checkpointer 仅支持单 worker；启动检测到多 worker 打 warning
     （或留外部 checkpointer 预留点）。不引入 PG/Redis（不换栈）。

## 验收标准
- 对照命令 `make eval-agent` 不回退（非流式入口 `/api/agent`）。
- 对照命令 `make eval-agent-e2e`、`make eval-ticket` 不回退（同会话多轮仍正确续接）。
- 新增并发测试/脚本：N 个不同 `conversation_id` 同时打 `/api/chat`，断言各会话
  `answer` / `citations` / `interrupt` 各归其会话（无串话）。
- 新增测试：同一 `conversation_id` 并发两轮断言被串行、checkpointer 终态一致。
- 并发上限测试：超过 `max_concurrent_turns` 的请求进入排队（不 5xx），吞吐符合预期。
- `uv run pytest tests -v` 全绿（`tests/graph/test_runtime.py` 期望值不变）。

## 影响范围
- `app/db/base.py`、`app/graph/runtime.py`（拆分后 `checkpoint.py`/`session.py`/`stream.py`）、`app/config.py`。
- `app/main.py`（lifespan / 启动自检）。
- 新增并发压测脚本（`scripts/`）。

## 依赖与前置
- 依赖 AGT-01（`runtime` 已拆分）。
- 前置：基线 `make eval-agent`、`make eval-agent-e2e` / `make eval-ticket` 报告。

## 不做什么
- 不换 checkpointer 后端（Sqlite→Postgres），不引入 Redis/分布式锁。
- 不做接口限流（归 SEC-06）；不改 SSE/HTTP 契约。
- 不改单会话内 `max_agent_steps` 语义。

## 风险与对策
- **会话锁死锁/饥饿** → 锁只罩「落消息 + `ainvoke` + 检查点写回」临界区，异常/超时释放；单测覆盖异常释放路径。
- **并发上限过低压垮吞吐** → 默认值偏保守可配置，压测观测排队时延与响应。
- **sqlite 并发写仍是瓶颈** → 明确单 worker 部署约束 + 启动告警；外部 checkpointer 作为后续预留，不在本轮落地。
