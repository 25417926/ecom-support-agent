# RAG-06 评估体系增强（四策略 + 回归基线固化）

## 背景与问题
`scripts/eval_rag_strategies.py`（入口 `make eval-rag`）跑出四策略分桶报告，落
`data/rag_eval/reports/rag_eval.json` + `rag_eval.txt`；`app/api/rageval.py` 只读该 json 呈现，
「页面上的数与终端跑的是同一份」（不变量）。问题：**报告每次重跑即覆盖，没有固化基线，也没有
自动回归对比**——改完 RAG（RAG-01～05）只能靠人眼比对旧报告，指标退化了也不会有退出码拦截。
`--skip-gen` 只跑确定性两段，生成段可能为 null，回归口径需要能跨「半份结果」。

## 目标（可验收）
1. 固化一份**回归基线**文件（把当前 `data/rag_eval/reports/rag_eval.json` 复制为
   `data/rag_eval/reports/rag_eval_baseline.json` 并纳入版本库），作为后续 RAG 改动的对照基准。
2. 新增回归对比命令（`make eval-regress` 或 `make eval-rag REGRESS=1`）：跑完后逐指标对比基线
   （四策略 × 桶的 recall / mrr、证据覆盖度、答案覆盖度、忠实度、拒答率），输出每条 delta。
3. 退化即拦截：任一指标准确下降超过容差（如 `-0.01`）→ 退出码非 0 并点名退化的策略 / 桶 / 指标；
   持平或提升退出 0。
4. 保持「页面只读产物、不重算」：`app/api/rageval.py` 端出的数字仍来自当轮 `rag_eval.json`，
   基线对比结果只作比对产物（可另落 `rag_eval_regress.txt`），不在 web 层复算 MRR。

## 验收标准
- 存基线后 `make eval-regress`：无代码改动时各 delta ≈ 0，退出码 0。
- 反向验证：人为把 `recall_top_k` 调小导致 `hybrid` mrr 下降 → `make eval-regress` 退出码非 0，
  且输出指名 `hybrid` 的退化桶 / 幅度。
- 与任务约束一致：四策略指标与 `data/rag_eval/reports/rag_eval.json` 基线对照可见
  （vector 0.973 / 0.84、bm25 0.89 / 0.774、hybrid 0.942 / 0.815、hybrid_rerank 0.983 / 0.894，
  顺序 recall / mrr；拒答率 1.0）。
- `--skip-gen`（`make eval-rag SKIP_GEN=1`）时，回归只比确定性两段，生成段缺失不报假退化。
- 既有 `make eval-check`（评估集自检）与 `make eval-retrieval` 仍可跑且全绿。

## 影响范围
- `scripts/eval_rag_strategies.py`：新增「读基线 + 逐指标 diff + 退出码」；或在
  `scripts/eval_regress.py` 独立实现（复用同一比对函数）。
- `data/rag_eval/reports/rag_eval_baseline.json`：固化的基线副本（提交入库）。
- `Makefile`：新增 `eval-regress` 目标（`eval-rag` 保持原样，避免破坏既有调用）。
- `app/api/rageval.py`：可选展示「与基线对比」块（只读比对产物，不重算）。

## 依赖与前置
- 依赖 RAG-03（检索指标稳定后固化的基线才有意义）；需 Milvus 已建库、聊天 / 重排上游可调通
  （生成段；`--skip-gen` 除外）。
- 评估集：`tests/data/rag_eval_set.jsonl`；产物目录：`data/rag_eval/reports/`。
- 配置键：`recall_top_k`、`rerank_top_k`、`rerank_min_score`、`evidence_confidence_threshold`。

## 不做什么
- 不改评估集语义、桶划分与指标口径（recall@5、MRR、覆盖度定义不动）。
- 不换裁判模型（沿用现有 glm 口径）、不改 `make eval-rag` 现有产物格式与页面读数方式。
- 不在 web 层复算指标（只读不变量保持）。
- 不做 CI 接线（属 ENG-06）；本 spec 只交命令 + 基线文件。

## 风险与对策
- **基线随环境漂移**：基线在固定评估集 + 固定模型下产生；模型或评估集变动时基线需显式重固
  （重固动作单独提交、写明原因），不静默覆盖。
- **上游抖动造成假退化**：生成段单点失败会记 null；回归只比「两边都评上的」指标，缺评不判退化，
  并提示重跑。
- **容差过严 / 过松**：容差作为常量（默认 0.01）写在脚本里，跨桶汇总用 overall 兜底，
  避免单桶噪声误拦。
