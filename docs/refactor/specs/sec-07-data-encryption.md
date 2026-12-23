# SEC-07 敏感数据加密与脱敏（工单/会话中的敏感字段）

## 背景与问题

- 现状敏感信息**明文入库**：`tickets.description`（含订单号、退款原因，见
  `app/db/repository.py: create_ticket`）与会话内容 `messages.content`（`append_message`）直接落 MySQL；
  库里 `SELECT *` 即可直读，日志里也原样打印（`logger.exception("... user_id=%s")` 等）。
- 密码已在 SEC-01 用哈希保护，但**业务敏感字段**仍裸露，不符合数据安全规范。

## 目标（可验收）

- 新增 `app/security/crypto.py`：AES-GCM（`cryptography` 库）`encrypt_field(text) -> str`
  （输出 `enc:v1:<base64>`）、`decrypt_field(value) -> str`；密钥来自 `data_encryption_key`
  （base64 的 32 字节），版本前缀便于日后密钥轮换。
- 落库加密：`tickets.description`、`messages.content` 写入前加密；读取时透明解密，业务侧无感知。
- 脱敏：新增 `mask_sensitive(text)`，在日志与对外文本中掩码订单号/手机号；在
  `app/api/actions.py`、`app/graph/runtime.py` 的日志点接入。
- 开关 `sensitive_encryption_enabled`：关闭时按明文写读（向后兼容旧库与本地调试）。

## 验收标准

- 新增 `tests/security/test_crypto.py` + 仓储用例：
  - 写入后 `SELECT description FROM tickets` 看到的是 `enc:v1:...`，直接 SELECT 不可读；
  - 经 `repository.get_conversation` / `create_ticket` 读取 / `/api/conversations/{id}/messages`
    返回的是原文，业务语义不变；
  - 明文旧数据（无前缀）读取原样返回，不报错；
  - 开关关闭时行为与现状一致。
- `make test` 绿。

## 影响范围

- 新增 `app/security/crypto.py`。
- `app/db/repository.py`：`create_ticket`、`append_message`、`list_messages`、`list_dialog_messages`
  等处对敏感列加密/解密（读取统一走 `decrypt_field`，自动识别 `enc:v1:` 前缀）。
- `app/config.py` + `.env.example`：`data_encryption_key`（空则加密关闭）、
  `sensitive_encryption_enabled=False`（默认关，显式开启后才加密）。
- `pyproject.toml` 增依赖 `cryptography`（`uv add cryptography`）。

## 依赖与前置

- SEC-01（承接凭据/密钥治理与配置位惯例）；ENG-02（密钥缺项/非法时的启动自检）。
- 无 DB 结构变更：`tickets.description` / `messages.content` 已是 `TEXT`，密文仍可容纳。

## 不做什么

- 不做整库/列级透明加密（TDE）；不做 Milvus 侧向量库字段加密（知识库内容非个人敏感数据）。
- 不做密文可检索（不引入确定性加密/索引），加密只保障静态存储安全。
- 不做密钥轮换自动化与 KMS 接入（前缀已预留轮换位，本期不实现流程）。

## 风险与对策

- RAG/挖知识读 `messages` 做语料 → 若在仓储层透明解密，则下游拿到的仍是原文，链路不回退；
  **务必在 repository 读取处解密，禁止在别处直读原始列**。
- 老数据明文与新数据密文并存 → 读取按 `enc:v1:` 前缀判定：有前缀解密、无前缀原样返回；写时统一加密，
  逐步自然收敛，无需一次性迁移。
- 密钥丢失导致数据不可逆 → `data_encryption_key` 入 `.env`、不进 git，附密钥备份说明；
  生产环境应外部注入。
