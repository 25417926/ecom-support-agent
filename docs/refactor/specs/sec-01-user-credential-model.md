# SEC-01 用户与凭据模型（users 表、密码加密存储）

## 背景与问题

- 现状**没有账号概念**：`app/db/models.py` 只有 conversations / messages / faq / tickets 等业务表，
  身份是客户端自报的字符串——`conversations.user_id` 来自 `POST /api/chat` 请求体的 `req.user_id`
  （见 `app/api/chat.py`、`app/schemas/chat.py`），可任意伪造。
- 没有用户表、没有密码存储、没有校验能力，SEC-02 的「登录换令牌」无从谈起。
- 本次先把「用户是谁」这件事落库：账号、凭据、角色三样到位，密码只存哈希，绝不落明文。

## 目标（可验收）

- 新增 `users` 表（对齐现有 `sql/chNN-ddl.sql` 风格）：`id / username / password_hash / role / status /
  created_at / updated_at`，`role` 为 `customer|agent|admin`（默认 `customer`），`status` 默认 `active`，
  `uk_username` 唯一。
- 新增 `app/security/passwords.py`：`hash_password(raw) -> str`、`verify_password(raw, hash) -> bool`；
  哈希串自带算法与代价参数前缀（自描述，日后可平滑换算法）。
- 仓储能把新用户落库，读出来的密码列是哈希而非原口令。

## 验收标准

- `make test` 绿；新增 `tests/db/test_user_repository.py`：建用户后 `password_hash != raw`、
  `verify_password(raw, hash) is True`、错误口令为 `False`。
- 同 `username` 二次插入触发 `uk_username` 唯一键冲突，仓储层以明确异常暴露，不静默吞掉。
- 对真实 dev 库执行 `docker exec -i ecom_support-mysql mysql -uroot -proot ecom_support -e
  "SELECT username, password_hash FROM users"`，肉眼确认哈希前缀、无明文。

## 影响范围

- 新增 `sql/refactor/sec01-users.sql`；`tests/conftest.py` 的 `_DDL_FILES` 追加该文件、
  `_TABLES` 追加 `users`（删除顺序放在 `conversations` 之前）。
- `app/db/models.py` 追加 `User` 模型（沿用本仓库「单文件多模型」惯例，不拆文件）。
- `app/db/repository.py` 追加 `create_user` / `get_user_by_username` / `get_user_by_id`，
  写法沿用现有 `import app.db.base as db` + `async with db.async_session() as s:`。
- 新增 `app/security/__init__.py`、`app/security/passwords.py`；`pyproject.toml` 增依赖 `bcrypt`
  （`uv add bcrypt`）。

## 依赖与前置

- ENG-02（配置与密钥治理）先落地，后续 SEC-02 需要的密钥/开关才有统一的启动必填校验位。
- dev 库先应用 DDL：`docker exec -i ecom_support-mysql mysql --default-character-set=utf8mb4 -uroot -proot
  ecom_support < sql/refactor/sec01-users.sql`。

## 不做什么

- 不做登录/令牌签发（SEC-02）、不做角色拦截（SEC-04）。
- 不做注册开放、用户管理后台、找回密码、密码强度策略。
- **不改** `conversations.user_id` 的类型与语义（仍为 `VARCHAR(64)`，改造后存 `str(users.id)`），
  避免扰动既有会话数据与检索/飞轮链路。

## 风险与对策

- bcrypt 对超过 72 字节的口令会截断：在 schema 层限制口令长度（`max_length=72`）并在仓储注释写明，
  避免「长口令后半段无效」被当成安全实现。
- 测试用真 MySQL：沿用 `tests/conftest.py` 重建测试库的既有机制，不引入 sqlite，避免方言差异。
- 老库升级：本表为纯新建，不涉及历史数据回填；DDL 幂等（`CREATE TABLE IF NOT EXISTS` 语义按现网惯例）。
