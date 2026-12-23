# FE-04 前端状态与缓存（会话列表、设置、草稿）

## 背景与问题

- 聊天页把「稳定用户标识」与「当前会话」塞 localStorage，键名各自散在代码里：
  `SESSION_KEY="ecom_support_session_id"`、`CONV_KEY="ecom_support_conversation_id"`（`index.html:545-546`、
  `574-592`）。会话列表每次 `loadConversations()` 都直接打 `/api/conversations`（`1203-1209`），
  失败静默（`1208`），刷新即空窗。
- 后台各页**无状态持久**：`/kb` 编辑框（`kb.html:576` 清空）、`/rageval` 的 ledger 筛选/分页/active 指标
  （`rageval.html:723-750`）、`/review` 的 seg（`review.html:328`）、`/acceptance*` 的作业日志尾
  （`acceptance.js:76` 的 `JOB_LOGS` 仅内存）在刷新后全部丢失；用户设置（主题）也无处存。
- 无统一命名空间/序列化/版本，键名随意、易冲突；草稿可能含敏感文本却长期留 localStorage。

## 目标（可验收）

- 新增 `app/static/store.js`（或并入 FE-01 的 `shell.js`）：统一 `get/set/remove`，键名统一前缀
  `ecom_support:`、JSON 序列化、带版本号；区分 `localStorage`（设置/会话 id）与 `sessionStorage`（草稿）。
- **会话列表缓存（SWR）**：`loadConversations()` 先渲染缓存列表再拉新；拉新失败保留缓存不空窗。
- **设置持久**：主题（接 FE-01 的 `ecom_support:theme`）、当前会话 id 迁到统一 store。
- **草稿持久**：`/kb` 文本编辑框、工单/退款模态表单（`index.html:906-972`）、`/rageval` 备注输入
  在输入时 debounce 落 `sessionStorage`，刷新/重开可回读；提交成功后清草稿。
- **筛选/分页/视图状态**：`/rageval` ledger、`/review` seg、`/acceptance*` 的 active 子页与日志尾接 store。

## 验收标准

- `/kb` 输入一段文本后刷新，编辑框内容仍在；点提交成功后草稿被清。
- `/rageval` 切到某指标/某筛选/某页后刷新，仍停在那一状态；`/review` 刷新 seg 不变。
- 聊天页刷新：侧栏会话列表**先出上次缓存**再更新；断网时侧栏不清空、有提示。
- 键名统一前缀 `ecom_support:`，可一行 JS 列出；退出登录（SEC-08）时清空草稿类键。

## 影响范围

- 新增 `app/static/store.js`（或进 `shell.js`）。
- 改 `app/static/index.html`（`getUserId/getConversationId/setConversationId/clearConversationId`
  `574-592`、`loadConversations` `1203-1209`、工单/退款模态 `906-972`）。
- 改 `app/static/kb.html`、`rageval.html`、`review.html`、`acceptance*.html` 的状态读写点。
- 后端不涉及（这是纯前端状态；服务端会话/检索缓存属 RAG/SEC 系列）。

## 依赖与前置

- FE-01（统一壳与命名空间约定）。SEC-08（退出登录时清理草稿/敏感键）。

## 不做什么

- 不做离线优先 / PWA / Service Worker / IndexedDB（几十字节的键状态，localStorage 足够）。
- 不做跨设备或跨标签页实时同步（可后续）；不做后端会话列表缓存。
- 不缓存接口响应体（除会话列表的「先显后刷」），避免陈旧数据误导。

## 风险与对策

- 草稿可能含敏感信息 → 草稿只进 `sessionStorage`，退出登录/提交后清理，不进长期 localStorage。
- 缓存陈旧误导 → 会话列表用 SWR（先显缓存再无条件拉新），并给「刷新」按钮。
- 键名冲突 → 统一前缀 `ecom_support:` + 版本号；一个模块集中管理，不散写。
