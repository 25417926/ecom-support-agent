# AGT-03 工具系统增强（MCP 动态发现、超时/重试集中策略）

## 背景与问题
- **每步重复拉清单**：`app/tools/registry.py::get_all_specs()` 每次调用都
  `await mcp_client.fetch_mcp_specs()` 现拉；`nodes.main_agent`（`bind_tools`）与
  `nodes.agent_tools`（执行）**各拉一次**，一步 ReAct ≈ 2 次 MCP HTTP。
- **无缓存无熔断**：`mcp_client.fetch_mcp_specs` 对每台 Server
  `asyncio.wait_for(..., timeout=settings.mcp_tool_timeout)`——Server 假死时每步都要等满 10s。
- **超时键一物两用**：`engine._timeout_of` 按 `spec.timeout`→`source`→`settings` 三级判断；
  `mcp_client` 又把 `mcp_tool_timeout` 复用为**清单拉取**超时（同一键管两件事）。
- **顺序是硬约束**：`get_all_specs` 注释点明 tools 与 system 同处可缓存前缀，顺序抖一下前缀整段 miss。

## 目标（可验收）
1. **MCP 动态发现加缓存 + 熔断**
   - 新增 `settings.mcp_manifest_ttl_seconds`（默认取不破坏「现问现拿」的小值）缓存清单。
   - 单 Server 连续失败达阈值后在 TTL 窗口内直接跳过（不重复等超时），并提供强制刷新入口。
   - TTL 语义保证 Server 侧加工具仍能较快可见（工具系统验收3 语义保留）。
2. **超时/重试集中**
   - 清单拉取超时独立成键 `settings.mcp_manifest_timeout`（与工具调用超时解耦）。
   - 工具调用的超时/重试解析收敛为单一策略函数（`registry`/`engine` 一处），
     `ToolSpec.timeout` / `ToolSpec.max_retries` → `settings` 的覆盖优先级不变。
3. **顺序与重名语义不变**
   - 缓存命中/未命中两条路径下 `get_all_specs()` 返回顺序一致。
   - 重名「后到丢弃 + warning」逻辑与 `WRITE_TOOLS` 权限口径不变。

## 验收标准
- 对照命令 `make eval-tools`：4a/4b/4c/4d（追问/预览卡/确认落 `tickets`/取消审计）+ 物流走 MCP 全绿，不回退。
- 对照命令 `make eval-agent-e2e`：验收2（自调 `query_logistics`）、验收5（`query_order`→`query_logistics` 链）不回退。
- 新增单测：同一轮内 `get_all_specs()` 只触发一次清单拉取（TTL 命中）。
- 新增单测：Server 连续失败触发熔断后不再 `wait_for`；TTL 过后自动重试一次。
- 新增单测：缓存命中与未命中两路径返回顺序逐元素相等。
- `uv run pytest tests/tools -v` 全绿：engine 校验拦下/权限拒绝/超时重试/写不重试/审计字段断言不改。
- 超时演示：`MOCK_DELAY_SECONDS` 下 `make eval-tools` 仍见 read 工具重试、write（`create_ticket`）`retry_count=0`。

## 影响范围
- `app/tools/{registry,mcp_client,engine}.py`：缓存/熔断、策略集中、超时键拆分。
- `app/config.py`：`mcp_manifest_ttl_seconds`、`mcp_manifest_timeout`。
- `tests/tools/*`。

## 依赖与前置
- 依赖 AGT-01（`main_agent`/`agent_tools` 已在新 `nodes/agent.py`）。
- 前置：基线 `make eval-tools` 报告先存档。

## 不做什么
- 不落库注册中心 / 跨进程注册中心（方案 B 仍否）。
- 不引入 MCP Server 侧鉴权；不改「权限只认我们侧 `WRITE_TOOLS`、不看 Server 声明」。
- 不引入 Redis 做清单缓存（Redis 用于限流/幂等，属 SEC 域）。

## 风险与对策
- **缓存使新工具延迟可见** → TTL 取小值 + 强制刷新入口，验收3 步骤文档同步。
- **缓存命中打乱顺序** → 回归测试逐元素比对；缓存键含 Server 名与顺序快照，两路径同源产出。
- **熔断掩盖真实故障** → 熔断只在本轮跳过、不打成永久「无工具」，每次跳过打 warning，TTL 过后自动重试。
