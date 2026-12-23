# RAG-01 入库管线重构（切块 / 嵌入 / 双写 / 去重 可复跑可中断）

## 背景与问题
离线建库现在的「幂等」是**全有或全无**：`scripts/build_kb.py` 用
`repository.count_chunks_by_content_types(set(SOURCE_TYPES.values()))` 做守卫——库里只要存在
任意一块文档块，整个 `make kb-build` 直接打印「已存在 N 条文档块」并 return，什么都不做。
后果：**半途中断的建库无法续跑**，只能先 `make kb-reset` 清库重建；`dualwrite.write_pending`
（`app/kb/dualwrite.py`）是逐条 `repository.insert_knowledge_chunk`（自增 id、非幂等），
重复调用只会造重复块。`vectorize_pending` 本身按 Milvus 主键 `id` upsert，是幂等的，但它只捡
`vectorize_status='pending'`，依赖 MySQL 侧写入的幂等性。

## 目标（可验收）
1. `make kb-build` 变为**按块幂等、可间断续跑**：已存在的块跳过、缺失的块补插，不再要求整库
   清空；重复跑到收敛后新增数为 0。
2. 中断恢复：`make kb-build` 执行到一半被 kill，重跑只补剩余块，`knowledge_chunks` 不出现重复
   （同 `content_type` + `section_path` + 正文指纹的行唯一）。
3. 双写仍沿用「先 MySQL `pending`、再 Milvus `upsert`、回填 `vector_id` + `done`」的顺序，
   中断后 `make kb-vectorize` 只捡 pending 补齐（`dualwrite.vectorize_pending`）。
4. 与 `kb-repatch` 对齐口径不变：块仍按 `section_path` + 同路径内第几块（id 升序）对齐，不改变
   切块顺序与 `documents.build_chunks` 参数（`chunk_size=400`、`overlap=60`、`table_max_rows=10`）。

## 验收标准
- `make kb-build` 连跑两次：第一次打印各文件新增块数，第二次新增数为 0；
  `SELECT COUNT(*) FROM knowledge_chunks` 两次读数一致。
- 中断续跑：kill 掉 kb-build 后再跑一次，再 `make kb-vectorize` 后
  `vectorize_status='pending'` 归零，Milvus `knowledge` 条数 == `repository.knowledge_stats()["done"]`。
- 不破坏既有能力：`make kb-repatch` 仍能按 `section_path` 对齐（RAG-02 会收紧它）。
- 四策略评估对照基线 `data/rag_eval/reports/rag_eval.json`：四策略 overall 指标不回退
  （vector recall 0.973 / mrr 0.84，bm25 0.89 / 0.774，hybrid 0.942 / 0.815，
  hybrid_rerank 0.983 / 0.894），入口命令 `make eval-rag`。
- `make kb-preview` 与 `scripts/show_kb.py` 输出的块数与重建后一致。

## 影响范围
- `scripts/build_kb.py`：把整库守卫换成逐块指纹比对；输出新增 / 跳过计数。
- `app/kb/dualwrite.py`：`write_pending` 支持「已存在则跳过」；保持双写顺序与 Milvus upsert。
- `app/db/repository.py`：`insert_knowledge_chunk` 与新增的按指纹查询已存在块的方法；
  `count_chunks_by_content_types` 语义保留。
- `app/kb/sources.py`：材料清单（`SOURCE_TYPES`）不变。
- 不改切块逻辑（`app/kb/chunking.py`、`app/kb/documents.build_chunks`）与去重口径
  （`app/kb/dedup.normalize_question`）。

## 依赖与前置
- 前置：RAG-01 是阶段 3 第一个，其余 RAG spec 依赖它；需 MySQL 在跑、`make milvus-up` 起
  Milvus（`milvus_uri=http://localhost:19530`）、嵌入上游（`embed_model=BAAI/bge-m3`）可调通。
- 集合名：Milvus `knowledge`；表：`knowledge_chunks`、`qa_extraction_staging`。

## 不做什么
- 不引入新表 / 新集合，不改 `knowledge_chunks` / `qa_extraction_staging` 表结构。
- 不改 `data/kb/*.md` 的知识语义与条款；不换切块参数与分隔符策略。
- 不做增量索引 / 重嵌（归 RAG-02）、不做检索与阈值调整（归 RAG-03/04）。
- 不顺手重构 `repository.py`、`app/api/kb.py` 的无关部分。

## 风险与对策
- **指纹跳过误合并**：指纹取 `content_type + section_path + 同路径序号 + 正文归一化`，与
  `kb-repatch` 对齐口径一致，避免把同一节切出的多块合并。
- **误伤飞轮块**：`build_kb` 从「跳过」改为「补插」后，过滤条件沿用 `SOURCE_TYPES`
  （faq/policy/manual/spec），`content_type='mined'` 的飞轮写回块天然排除，不计数、不触碰。
- **中断点落在半批 pending**：沿用 pending + 主键 upsert 的幂等路径，`make kb-vectorize`
  重跑即收敛；不引入分布式事务。
