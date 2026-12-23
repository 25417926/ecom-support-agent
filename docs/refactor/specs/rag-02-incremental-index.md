# RAG-02 增量索引与重嵌（只动变更块，不动飞轮回写）

## 背景与问题
改完 `data/kb/*.md` 需要把改动同步进库。整库重建
（`make kb-reset && make kb-build && make kb-vectorize`）会把**飞轮审核通过写回的块一起清掉**
——那些块只存在于库里（`content_type='mined'`、`section_path='mined'`），文件里没有，清了找不回。
`make kb-repatch`（`scripts/kb_repatch.py`，Makefile 注释也点明了这点）正是为绕开整库重建而生，
但它现在有两个漏洞：
1. **按位置对齐会错位**：`kb_repatch` 用「`section_path` + 第几块」和 `used[...]` 计数逐块配对
   （`rows[i]`）。若在某个文档**中间插入新小节**，其后所有小节的位置整体后移，`repend_chunk_text`
   会把 B 小节的正文写进原本 A 小节的 chunk id，改错块。
2. **只报告不处理**：文件里多出来的小节只打印「本脚本不插」（须另走 kb-build），
   库里有、文件没有的只打印不删；没有一次可执行的变更清单，也不幂等保证。

## 目标（可验收）
1. `make kb-repatch` 改成**按内容身份对齐**而非按位置：以 `content_type + section_path + 正文`
   为主键比对，插入 / 删除小节不再造成错位改块。
2. 明确界定「增量索引」范围：只处理 `SOURCE_TYPES.values()`（faq/policy/manual/spec）的文档块；
   对 `content_type='mined'` 的飞轮写回块**一律不动、不删、不重嵌**。
3. 提供一次可执行的变更清单（新增 / 修改 / 删除），新增小节按 RAG-01 的幂等路径补插；删除小节
   只标记、默认不删（避免误删飞轮块），需显式开关才执行。
4. 只把变更块退回 `pending`；`make kb-vectorize` 按 Milvus 主键 `id` upsert 原地重嵌，引用角标与
   `prev_chunk_id` / `next_chunk_id` 不受影响。

## 验收标准
- 场景脚本：在一份 md 的中间插入一个新小节、改一段正文、再删一节，然后 `make kb-repatch`：
  - 库中 `content_type='mined'` 的 chunk id 集合前后完全一致（数量与 id 都不变）。
  - 被改正文的那块 id 不变、`vectorize_status` 变 `pending`；插入/删除不造成其它块被误改。
- 二次运行 `make kb-repatch`：变更数为 0（幂等），退出码 0。
- `make kb-vectorize` 后 `pending` 归零，Milvus `knowledge` 条数 == `knowledge_stats()["done"]`。
- 对照基线 `data/rag_eval/reports/rag_eval.json`：`make eval-rag` 四策略 overall 指标不回退
  （hybrid_rerank mrr 0.894、recall 0.983；hybrid 0.815 / 0.942）。

## 影响范围
- `scripts/kb_repatch.py`：对齐键改为内容身份；输出 `changed / added / removed / skipped_flywheel` 计数。
- `app/db/repository.py`：新增「按 content_type + section_path 取块」的精确查询与批量取值；
  `repend_chunk_text` 复用（退回 pending）。
- `app/api/kb.py`：`KB_JOBS` 中的 `kb-repatch` 作业保持；overview 的双写一致栏不受影响。
- `Makefile`：`kb-repatch` 目标参数化（如 `ALLOW_DELETE=1` 显式删），默认不删。

## 依赖与前置
- 依赖 RAG-01（幂等补插路径）；前置需 MySQL、`milvus-up`。
- 表：`knowledge_chunks`；集合：Milvus `knowledge`；配置键：`milvus_uri`、`embed_model`。

## 不做什么
- 不做检索 / 阈值 / Query 理解改动（RAG-03/04/05）。
- 不重构整库重建路径 `make kb-reset`；不改其语义（清库仍会清飞轮块，属已知行为）。
- 不改 `data/kb/*.md` 正文语义，不修改 `build_chunks` 与 Milvus schema。
- 不动飞轮链路（`app/kb/mining.py`、`app/api/kb.py` 的 staging 审核写回）。

## 风险与对策
- **内容身份键撞车**：同一 `section_path` 多块（长表格按行切）正文各不相同，用「路径 + 正文
  归一化」能区分；若正文也完全相同，则视为同一块幂等跳过。
- **删除误伤**：默认只标记不删；飞轮块经 `content_type` 过滤天然排除，`ALLOW_DELETE` 也挡不住
  范围外内容。
- **对齐后 id 漂移**：新增小节补插会拿到新 id，`prev/next` 指针按文档阅读序重连一次即可；
  不改动未变更块的 id，引用角标不失效。
