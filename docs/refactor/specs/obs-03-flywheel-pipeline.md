# OBS-03 数据飞轮批处理增强（可调度、可重入）

## 背景与问题
- `scripts/flywheel_pipeline.py` → `app/core/flywheel.py:process_pending(limit)`：游标 = `low_confidence_questions.matched_review_id IS NULL`，处理一条回写一条，串行保证同批同义问题能命中刚建的行，语义本身已可重入。
- **可调度性缺口**：`limit` 写死在脚本（200），**无重叠保护**——两轮 `make flywheel` 并发时可能都读到同一批未归并行，触发重复建缺口 / 重复 `increment_occurrence`。
- **可重入性缺口**：崩溃在"建行后、回写前"的窗口，下一轮会为该条再建一次缺口（现仅靠库层查重兜，语义上仍是重复处理）。
- **无运行记录**：本轮 `processed/merged/created/skipped` 只在 stdout，落了不下来，无法回看历史轮次。

## 目标（可验收）
- **可调度**：沿用 `make flywheel` + cron 示例；新增**单实例重入锁**，两轮重叠时后到者安全退出（不重复处理）。
- **可重入**：保持游标语义；为"处理中"提供行级 claim（或等价幂等），中断重跑不重复建缺口、不重复累加。
- **可观测**：每轮统计落一份 run 记录（时间、limit、各计数、锁是否命中），供排查。
- 不改 `review_queue` / `low_confidence_questions` 业务语义，不改审核页契约。

## 验收标准
1. `make flywheel` 连跑两次（期间无新池内条目）：第二轮 `processed=0`、`created=0`，`review_queue` 行数与 `occurrence_count` 相对第一轮后不变（对照基线库内数据）。
2. 并发两轮：第二个进程被锁挡下（退出码明确、日志说明），不产生重复 `review_queue` 行、不重复 `increment_occurrence`。
3. 中断重跑：模拟一条未回写（`matched_review_id` 仍 NULL）后重跑，该条被下一轮正常处理；已处理条目不复用、不重复。
4. 现有行为不回退：命中累加（`increment_occurrence`）、未命中新建（`insert_review_item`）、幻觉 id 跳过三类分支与基线一致。
5. **与基线关系**：不改 `data/observability/reports/` 既有 cost/eval/calib 产物口径；本 spec 的 run 记录为**新增文件**，不改旧报告字段。

## 影响范围
- `app/core/flywheel.py`：`process_pending` 增 lock 判定与 claim/统计。
- `scripts/flywheel_pipeline.py`：`--limit` / `--max-batches` 参数化；写 run 记录。
- `app/db/repository.py`：`fetch_unmatched_low_conf` 可加 claim/更新返回；`list_review_candidates(limit=201)` 截断逻辑保持。
- `scripts/validate_flywheel_samples.py`：通过率闸 ≥80% 不变。
- Makefile `flywheel`：`LIMIT=` 可选。

## 依赖与前置
- 可观测已应用 `sql/10_observability_ddl.sql`（`review_queue`、`matched_review_id`、`retrieved_chunks`）。
- MySQL 与聊天上游在线（`flywheel` 现有前置）。

## 不做什么
- 不引 APScheduler 等进程内调度框架（保持脚本 + cron）。
- 不改标准化/查重 prompt（`FLYWHEEL_NORMALIZE_PROMPT`）与模型输出形状（`NormalizeResult`）。
- 不改审核页 `/review` 与 `/api/review/*` 契约；不做并发处理（保持串行）。

## 风险与对策
- **锁文件跨平台语义差异** → 用原子创建锁文件 + 记录 pid/时间；残留锁允许 `--force` 覆盖并告警。
- **claim 若需动 DDL** → 优先"锁 + 现有游标"的零 DDL 方案；确有必要才小改，不扩表结构。
- **串行 + 锁限制吞吐** → 当前数据规模足够（现有 `limit=200`），不做并行。
