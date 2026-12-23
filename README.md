# 电商售后智能应答 Agent

面向电商售后场景的对话式应答系统：能查订单物流、答政策 FAQ、走售后处理流程、创建工单、
从对话里沉淀知识补库，还带一个自建语料训练的主题分类器。

- **多轮对话 + 意图路由**：9 类售后意图映射到 5 条出口（知识问答 / 业务 Agent / 售后处理 / 异常升级 / 兜底应答）
- **RAG 知识库**：向量 + BM25 混合召回，RRF 融合后接 rerank 精排，回答带出处
- **Function Calling + MCP**：5 个内置业务工具 + 2 台独立 MCP Server（物流 / 售后），动态发现、统一注册与执行
- **人机协同**：选单确认、创建工单前用 LangGraph `interrupt / resume` 暂停等用户确认，恢复后从检查点继续
- **数据回流**：低置信回答 / 用户负反馈 / 对话挖掘的问答对进待审队列，去重 + 人工审核后回流知识库
- **可观测**：Langfuse 自部署，按意图统计 token 成本，评估趋势与置信度阈值校准
- **主题分类器**：自建语料训练调优 RoBERTa，阈值扫描后导出 ONNX 提供在线推理

## 技术栈

| 层 | 选型 |
|---|---|
| 服务 | Python 3.12 · FastAPI · uvicorn |
| 编排 | LangGraph · LangChain |
| 存储 | MySQL（业务与知识元数据）· Milvus（向量）· SQLite（checkpoint） |
| 检索 | dense + BM25 混合召回 · RRF · rerank · Query 改写 |
| 协议 | MCP（stdio / SSE） |
| 可观测 | Langfuse（自部署） |
| 模型 | Chat / Embedding / Rerank 三组上游独立配置，OpenAI 兼容接口；分类器端 ONNX Runtime |

聊天、嵌入、重排三组上游直连，没有网关层；模型名与地址都在 `.env` 里配
（`CHAT_*` / `EMBED_*` / `RERANK_*`），换供应商不用改代码。

## 快速开始

```bash
cp .env.example .env      # 填 CHAT_* / EMBED_* / RERANK_* 三组
docker compose up -d      # MySQL + Milvus
make seed                 # 灌演示业务数据
make dev                  # 依赖服务 + MCP :8101/:8102 + 应用 :8000
```

浏览器打开 <http://localhost:8000> 就是聊天页。手动跑也可：

```bash
uv sync
uv run uvicorn app.main:app --reload --port 8000
```

## 目录结构

| 位置 | 内容 |
|---|---|
| `app/api/` | HTTP 入口：聊天、Agent、知识库录入、复核、验收页、观测、成本 |
| `app/graph/` | LangGraph 编排：`state`、`nodes`、`routing`、`build` |
| `app/core/` | 单点能力：上游客户端、检索、重排、意图、指代还原、摘要、置信度校准、数据回流、可观测 |
| `app/kb/` | 知识入库：切块、嵌入、MySQL/Milvus 同步写入、去重、对话挖知识 |
| `app/tools/` | 工具系统：内置 `@tool`、MCP 客户端、注册表、统一执行引擎、审计 |
| `app/db/` | ORM 模型与仓储 |
| `app/static/` | 原生 HTML/JS 前端：聊天、知识库录入、待审队列、观测与成本、主题分布、分类器验收 |
| `mcp_servers/` | 两台业务 MCP Server（物流 / 售后），独立进程 |
| `sql/` | 建表与迁移脚本，容器首启按文件名顺序执行 |
| `scripts/` | 建库、评估、训练、阈值校准等离线脚本 |
| `docs/refactor/` | 模块化重构的设计文档（总纲 + 各域 spec） |
| `tests/` | 78 个测试文件、404 个测试函数 |

## 主要接口

| 接口 | 说明 |
|---|---|
| `POST /api/chat` | SSE 流式对话（多轮上下文 + 工具调用） |
| `POST /api/agent` | 业务 Agent入口 |
| `POST /api/extract` | 售后信息结构化提取 |
| `POST /api/actions/create-ticket` | 生成工单 |
| `/api/kb/*` | 知识库录入、检索自测、增量入库 |
| `/api/review/*` | 待审队列：通过 / 驳回 |
| `/api/observability/*` | 成本、评估趋势、置信度校准 |
| `/api/topics/*` | 主题分类分布 |
| `/api/acceptance/*` | 分类器验收与作业触发 |

页面：`/` 聊天 · `/kb` 知识库录入 · `/review` 数据回流待审 · `/observability` 观测与成本 ·
`/topics` 主题分布 · `/acceptance` 分类器验收。

## 端口

| 端口 | 服务 |
|---|---|
| 8000 | 应用 |
| 8101 / 8102 | 业务 MCP Server（物流 / 售后） |
| 8110 | 主题分类器推理服务（`make classifier-up`） |
| 3000 | Langfuse（`make langfuse-up`） |
| 19530 | Milvus |

## 常用命令

```bash
make test               # 全部单测，不打真实模型
make eval-rag           # 四策略检索评估
make eval-agent         # 业务 Agent端到端评估
make smoke-interrupt    # 售后 / 建单 interrupt-resume 冒烟
make eval-flywheel      # 数据回流评估与趋势
make cost-report        # 按意图 token 成本
make classifier-up      # 启动 ONNX 分类器推理服务
make classifier-train         # 训练主题分类器（ml 依赖组）
```

`make help` 可看到带说明的完整目标清单。分类器训练需要额外安装 `ml` 依赖组：
`uv sync --group ml`。

## 工程要点

- **证据闸**：生成前按多信号加权算证据置信度，低于阈值走兜底应答并进入低置信待审队列，不硬编
- **同步写入一致**：知识入库 MySQL 与 Milvus 同步写入，支持切块去重与增量入库
- **审计**：每次工具调用落 `tool_audit_logs`，出参统一格式化与错误翻译
- **测试**：404 个测试函数覆盖图节点、工具、数据回流、评估与分类器链路
