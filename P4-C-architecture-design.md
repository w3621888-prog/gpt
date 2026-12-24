# P4-C 第一阶段 · MCP 管理与受限工具调用基础设施 —— 架构设计报告

**项目：** Personal Cloud
**项目根目录：** `/home/user/personal-cloud`
**阶段：** P4-C 第一阶段（只读调查、架构设计、安全审查；不实施执行功能）
**AI Center 现状地址：** `127.0.0.1:18085`
**报告日期：** 2026-12-24（Asia/Shanghai，UTC+8）
**交付文件：** `reports/P4-C-architecture-design.md`

> **边界声明：** 本轮只做只读调查、架构设计与报告编写。不修改 P1–P4-B 业务源码，不修改 `runtime/pc_service.py`，不创建或迁移数据库，不安装依赖，不启动 MCP Server 或子进程，不发起外部 Provider/MCP 网络请求，不开放新端口，不进入 P4-C 第二阶段。本报告中的表结构、模块与流程均为**设计草案**，尚未编码落地。

---

## 1. 证据等级与阅读约定

| 等级 | 含义 |
|---|---|
| **实测通过** | 本轮在当前容器通过只读命令、SQLite 只读查询或文件系统检查直接验证。 |
| **源码确认** | 阅读 `apps/ai-center/app/` 源码后确认的逻辑、结构与约束。 |
| **配置确认** | 配置文件、目录/文件权限、PID 快照、依赖清单、环境变量等检查结果。 |
| **设计推断** | 基于现有源码与任务目标做出的架构判断；本轮未编码、未运行验证。 |
| **尚未实现** | 任务明确排除或当前代码中不存在的能力。 |
| **尚未验证** | 后续阶段运行时行为，本轮未实测。 |

凡本轮未执行的测试，本报告一律不写成"通过"；运行时行为标注为**尚未验证**。

---

## 2. 现状基线复核（设计输入）

### 2.1 已确认的现有结构（源码确认 / 配置确认 / 实测）

| # | 事项 | 结论 | 证据等级 | 依据 |
|---:|---|---|---|---|
| 1 | 服务形态 | 独立 FastAPI 应用，路由：system、providers、models、agents、permissions、runs、audit | 源码确认 | `apps/ai-center/app/main.py` |
| 2 | 监听边界 | 仅绑定 `127.0.0.1`，端口 `18085`；`RUN_MODE=local-loopback` | 配置确认 | `app/config.py` `HOST/PORT/RUN_MODE` |
| 3 | 认证 | 独立 Bearer Token；`secrets.compare_digest` 常量时间比较；认证失败写入审计 | 源码确认 | `app/security.py` `require_auth` |
| 4 | 数据库 | 独立 SQLite `data/sqlite/ai_center.db`；WAL、`foreign_keys=ON`、`busy_timeout=5000` | 源码确认 + 实测 | `app/database.py`；只读查询 PRAGMA 与表清单 |
| 5 | 迁移机制 | `schema_version` 表；每个版本一个事务，失败 `ROLLBACK`，不留半应用 schema | 源码确认 | `app/database.py` `init_db`；`app/migrations/v1.py` |
| 6 | 现有业务表 | `providers`、`models`、`agents`、`agent_permissions`、`agent_runs`、`run_steps`、`audit_logs`（+ `schema_version`） | 实测 | 只读 `sqlite_master` 查询；七张业务表记录数均为 0，`schema_version=1` |
| 7 | 权限记录 | `agent_permissions(agent_id, resource_type, resource_id, permission_mode, constraints JSON)`；唯一约束 `(agent_id, resource_type, resource_id)`；`resource_type` 枚举已含 `mcp_tool` | 源码确认 + 实测 | `migrations/v1.py`；`services/permissions.py`；`schemas/common.py` |
| 8 | 运行与步骤 | `agent_runs` 保存 Model/Provider 不可变快照；`run_steps` 预留 `tool_id` 列与 `tool_call` 步骤类型；步骤保存 `input_hash` 与脱敏摘要 | 源码确认 | `services/runs.py`；`migrations/v1.py` |
| 9 | 审计机制 | 追加式 `audit_logs`；无业务外键（元数据删除后历史记录保留）；服务层无删除接口；仅路由暴露 GET | 源码确认 | `services/audit.py`；`routes/audit.py` |
| 10 | 脱敏 | 敏感键替换 + Bearer/键值正则脱敏；输入以 SHA-256 哈希与短摘要分离存储；摘要上限 300 字符 | 源码确认 | `app/masking.py` |
| 11 | 进程控制器 | `runtime/pc_service.py` 以 argv 数组、`shell=False` 启动；身份经 `/proc` 快照核验；不触碰平台 Supervisor/Caddy/Nginx | 源码确认 | `runtime/pc_service.py` |
| 12 | 出站能力现状 | AI Center 应用未导入 HTTP 客户端或 Provider/MCP SDK；Base URL 仅做 scheme/host/无 userinfo 校验，不发起连接 | 源码确认 + 配置确认 | `services/_common.py`；venv `pip list` 无 httpx/aiohttp/requests/urllib3/jsonschema/mcp |
| 13 | 功能开关 | `FEATURES` 中 `mcp_tools`、`knowledge_base`、`web_fetch`、`web_search`、`multi_agent_workflow`、`scheduled_tasks`、`real_model_calls`、`external_provider_connection` 均为 `False` | 源码确认 | `app/config.py` `FEATURES` |

### 2.2 对 P4-C 设计直接相关的现状判断

1. **权限模型可扩展到工具级，但当前粒度不足（源码确认 + 设计推断）。**
   现有 `agent_permissions` 以 `resource_type + resource_id` 记录 allow/deny，`resource_type='mcp_tool'` 已预留；但 `resource_id` 只是字符串，**未绑定工具版本、Schema 哈希或风险等级**，也没有独立的审批状态、约束有效期与授权失效机制。P4-C 需要在不破坏现有表的前提下，新增工具级授权表（见 §8），现有表作为 Agent/Provider/Model 维度的粗粒度记录保留。

2. **审计机制可承载未来工具调用记录，但需要补充结构化字段（源码确认 + 设计推断）。**
   `audit_logs` 是动作级、追加式、无业务外键的通用审计；工具调用还需要一次调用的结构化记录（入参摘要、结果摘要、错误分类、耗时、限流/审批结论、关联 Run/Step）。建议工具调用明细落新表 `tool_call_records`，同时向 `audit_logs` 追加一条动作记录，保持现有审计链不被替代。

3. **现有服务控制器可承载未来 MCP 管理服务，但执行面应与管理面分离（源码确认 + 设计推断）。**
   控制器目前管理 website、file-service、ai-center 三个元数据/静态服务；未来 MCP Server 进程的生命周期管理属于执行面，不应与元数据 API 混在同一进程内直接派生（见 §4、§7、§9 问题 2）。

4. **迁移机制支持安全升级，但新迁移必须沿用"单版本事务 + 失败回滚 + 不改写已应用 v1 文件"的模式（源码确认 + 设计推断）。**
   本轮**不得**修改 `migrations/v1.py`；P4-C 第二阶段如需建表，应新增 `v2.py` 迁移文件，并在事务内完成 DDL 与 `schema_version` 记录插入。

5. **脱敏机制对嵌套 JSON 与数组内敏感字段覆盖不足（源码确认，详见安全报告 §6）。**
   `redact_mapping` 只递归字典，不遍历列表元素；`summarize` 对列表直接走正则文本脱敏。工具参数与工具返回值常为嵌套数组/对象，P4-C 网关在落库前必须补齐递归到任意深度（含数组）的脱敏与大小截断。

---

## 3. 总体架构

### 3.1 分层视图（设计推断）

```
┌──────────────────────────────────────────────────────────────────────┐
│  管理面（Metadata / Control Plane）—— 现有 AI Center FastAPI 进程       │
│  ┌────────────┐ ┌────────────┐ ┌─────────────┐ ┌───────────────────┐ │
│  │ Provider/   │ │ Model/Agent │ │ MCP Server  │ │ 授权与审批元数据   │ │
│  │ 元数据 API  │ │ 配置 API    │ │ 注册/发现 API│ │ （Agent↔Tool 关系）│ │
│  └────────────┘ └────────────┘ └─────────────┘ └───────────────────┘ │
│                          │ 只读元数据 + 配置写入（Bearer Token）          │
└──────────────────────────┼───────────────────────────────────────────┘
                           │
┌──────────────────────────┼───────────────────────────────────────────┐
│  执行面（Execution Plane）—— 统一 Tool Gateway（未来实现，本轮仅设计） │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ 身份识别 → 启用检查 → 注册检查 → 授权检查 → Schema 校验 → 风险定级 │ │
│  │ → 次数/并发/超时/大小限流 → 出站安全网关 → 适配器 → 结果脱敏与    │ │
│  │ 不可信标记 → 调用记录 + 审计落库 → 错误分类                       │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│        │                          │                  │              │
│  ┌─────▼─────┐          ┌────────▼────────┐  ┌──────▼─────────┐    │
│  │ 远程 HTTP │          │ STDIO 适配器    │  │ 内置受限工具    │    │
│  │ MCP 适配器│          │ （默认禁用第三方）│  │（知识库/检索等）│    │
│  └───────────┘          └─────────────────┘  └────────────────┘    │
└──────────────────────────┼───────────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────────┐
│  存储与审计：SQLite（元数据 + 工具调用记录）｜追加式 audit_logs ｜日志  │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.2 设计原则

- **默认拒绝（Deny by default）：** 未登记的工具、未授权的 Agent、未通过校验的参数，一律拒绝；拒绝原因写入审计与调用记录。
- **后端强制授权：** 权限判断只在后端网关完成；Prompt、system_prompt、用户输入、工具返回内容都不能作为授权依据，也不能改变权限（详见安全报告 §5）。
- **管理面与执行面分离：** 元数据注册、授权配置与工具实际执行解耦；网关是所有工具调用的唯一入口。
- **一切调用可审计、可追溯：** 每次调用关联 Agent Run / Step，记录授权结论、风险等级、限流结论、错误分类与脱敏摘要。
- **最小权限与最小暴露：** 工具按 Server、Tool、Version 三级登记；高风险操作需人工审批；第三方 STDIO 默认禁用。
- **安全先于便利：** 不为减少依赖或提升体验牺牲 SSRF、注入、越权与资源限制防护。

---

## 4. 模块职责（设计推断）

| 模块 | 职责 | 不承担的职责 | 与现有代码的衔接 |
|---|---|---|---|
| **元数据 API（现有）** | Provider/Model/Agent/权限/Run/Step 元数据 CRUD；Bearer 认证；审计写入 | 不执行模型调用、不执行工具、不发起网络请求 | 复用现有 `routes/*`、`services/*` |
| **MCP 注册管理模块（未来）** | 登记 MCP Server（传输类型、端点/命令、状态、风险基线、凭证引用）；登记工具元数据、Schema、版本与 Schema 哈希；记录发现时间与审查状态 | 不直接调用工具；不保存明文凭证 | 新增表 §8；复用 `audit_logs` 记录变更 |
| **授权管理模块（未来）** | 维护 Agent↔Tool（绑定版本/Schema 哈希）授权关系；约束（次数、并发、参数范围、有效期）；审批记录；授权失效与重审查状态 | 不在 Prompt 层做授权；不继承父 Agent 超额权限 | 现有 `agent_permissions` 保留为粗粒度记录；细粒度授权落新表 |
| **统一 Tool Gateway（未来）** | 工具调用唯一入口；执行 §6 全部检查顺序；限流与超时；结果脱敏、不可信标记；调用记录与审计；错误分类 | 不自行解释工具结果为指令；不缓存授权结论绕过后端复核 | 复用 `run_steps(tool_id, tool_call)` 关联；复用审计服务 |
| **出站安全网关（未来）** | 远程 MCP/Provider 共用的出站连接策略：协议、白名单、IP 校验、DNS/重绑定、重定向、TLS、超时、响应大小、速率限制、失败降级 | 不承载业务参数语义；不绕过白名单 | 现有 Provider `base_url` 校验未来应迁入同一网关 |
| **传输适配器（未来）** | 远程 HTTP 适配器；STDIO 适配器（受控、默认禁用）；内置受限工具适配器；统一入参/出参契约与错误类型 | 适配器不做授权决策；不缓存敏感凭证 | 协议细节第二阶段按选定传输实现 |
| **存储与审计层（现有 + 扩展）** | SQLite 元数据；工具调用明细；追加式审计；日志脱敏 | 不提供审计删除接口 | 沿用现有迁移事务模式与文件权限策略 |

---

## 5. 数据流

### 5.1 Server 注册与工具发现流（设计推断）

1. 管理员经管理面登记 MCP Server：传输类型（remote_http / stdio）、端点或启动命令、状态、风险基线、凭证引用（不存明文）。
2. 网关/注册模块在**授权审查通过后**（第二阶段）拉取工具清单：工具名、描述、参数 JSON Schema、输出概要；计算 Schema 规范化哈希与工具版本。
3. 每个工具生成一条 `mcp_tools` 记录与一条初始 `mcp_tool_versions` 版本记录；描述/Schema/风险等级进入待审查状态。
4. 审查通过后工具方可进入"可授权"状态；审查未通过或未登记的工具保持拒绝状态。
5. 注册与变更动作写入 `audit_logs`（动作、资源、结果、脱敏摘要、哈希）。

### 5.2 授权流（设计推断）

1. 管理员为某 Agent 授予某工具的特定版本授权，附带约束（次数上限、并发上限、参数范围、有效期、是否需审批）。
2. 授权记录绑定工具 ID **+ 版本 + Schema 哈希**；高风险工具不允许仅凭 Agent 配置自动授权。
3. 工具 Schema 或版本变化时，旧授权自动进入"待重审查/失效"状态（§8.3）。
4. 子 Agent 授权范围不得超出父 Agent；派生时按交集计算，不做权限继承放大。

### 5.3 工具调用流（设计推断，执行面未来实现）

```
Agent 发起工具调用
  → Gateway 识别 Agent 身份（来自后端会话/运行上下文，非 Prompt 自报）
  → Agent 启用状态检查
  → 工具注册状态检查（存在、启用、未被撤销）
  → 授权检查（Agent × 工具 × 版本 × Schema 哈希；约束与有效期）
  → 风险等级检查；高风险 → 审批状态检查（未审批则挂起/拒绝）
  → 参数 Schema 校验（类型、范围、必填、附加属性限制）
  → 次数 / 并发 / 超时 / 输入大小限制检查
  → 出站安全网关（远程传输）：协议、白名单、IP/DNS、TLS、重定向、大小、速率
  → 适配器调用工具
  → 结果接收：大小截断、递归脱敏、标记为不可信数据、错误分类
  → 写 tool_call_records（关联 run_id/step_id）+ 追加 audit_logs
  → 返回脱敏后的不可信结果给调用方
```

### 5.4 审计与追溯流（设计推断）

- 每次调用在 `tool_call_records` 留结构化明细；`run_steps` 以 `tool_call` 类型与 `tool_id` 关联到 `agent_runs`。
- 关键动作（授权变更、Server 登记、审批、拒绝、调用失败、限流触发）同步追加 `audit_logs`。
- 审计记录不持有业务外键，元数据删除后历史调用与审计仍可独立追溯。

---

## 6. 工具调用生命周期（设计推断）

| 阶段 | 关键动作 | 失败/拒绝处理 | 记录 |
|---|---|---|---|
| 1. 登记 | Server/工具/版本/Schema 哈希入库；状态 `pending_review` | 未登记工具不可见、不可调用 | Server/Tool 记录 + 审计 |
| 2. 审查 | 人工/自动审查描述、Schema、风险等级；定级 `read_only / write / sensitive` | 审查不通过 → `disabled` | 审查状态、审查人/时间、审计 |
| 3. 授权 | Agent↔Tool 版本授权；约束；审批要求 | 未授权 → 默认拒绝 | 授权记录 + 审计 |
| 4. 调用前检查 | 身份、启用、注册、授权、Schema、风险、次数、并发、超时、输入大小 | 任一不满足 → 拒绝，分类记录 | 调用记录（拒绝结论）+ 审计 |
| 5. 审批（高风险） | 检查审批请求状态；未审批 → 挂起等待或拒绝 | 无有效审批 → 不执行 | `approval_requests` 关联 |
| 6. 执行 | 适配器调用；连接/读取超时；并发信号量；响应大小上限 | 超时、错误、超限 → 分类错误 | 调用记录耗时、错误分类 |
| 7. 结果处理 | 截断、递归脱敏、不可信标记、敏感字段剥离；错误信息分类脱敏 | 结果超限 → 截断；含敏感字段 → 脱敏后留存摘要 | 输出摘要 + 哈希 |
| 8. 落库与返回 | 关联 Run/Step；写明细与审计；返回不可信结果 | 落库失败 → 调用标记异常，审计留痕 | 调用记录 + 审计 |
| 9. 版本/Schema 变更 | 重新发现工具；比对哈希；旧授权失效；触发重审查 | 变更未复审前旧授权不可用于新调用 | 新版本记录 + 授权失效标记 + 审计 |
| 10. 退役 | Server/工具停用；历史记录保留；不物理删除审计与调用明细 | 停用后新调用拒绝 | 状态变更 + 审计 |

---

## 7. MCP 接入方案比较（任务 §4.2）

### 7.1 候选方案

- **方案 A：** 仅支持远程 MCP HTTP 服务。
- **方案 B：** 仅支持本地 STDIO MCP 服务。
- **方案 C：** 同时支持远程 HTTP 与本地 STDIO。

### 7.2 维度对照（设计推断；运行时表现尚未验证）

| 维度 | A. 远程 HTTP | B. 本地 STDIO | C. 混合（HTTP + STDIO） |
|---|---|---|---|
| **安全隔离** | 进程在容器外或独立边界；本容器内仅发起受控出站连接；风险集中在出站网关。注意：远程服务本身仍需认证与传输保护 | Server 子进程与 AI Center **同 UID 1234**，无 OS 级隔离；子进程可读写同一用户可访问的文件、环境变量与数据库文件；不存在真正沙箱 | 继承两者风险；STDIO 面需要额外的进程边界与禁用策略 |
| **进程管理** | 不占用本容器进程；连接由网关复用；生命周期简单 | 需自行管理子进程启动、心跳、僵尸回收、崩溃重启、stdin/stdout/stderr 管道；无 systemd、无 Docker，管理能力有限 | 两套生命周期逻辑并存，复杂度最高 |
| **身份认证** | 可在网关侧配置独立凭证（Header/Token），凭证不落工具上下文；需防凭证进入日志/返回 | 子进程继承父进程环境变量；凭证易随环境泄漏；进程间信任依赖本地管道，缺少网络层认证 | 需分别实现两套认证与凭证隔离 |
| **网络访问风险** | 风险为出站连接：SSRF、内网/元数据地址、重定向、重绑定、TLS 降级；可由统一出站网关集中管控 | 子进程可自行发起任意出站连接（同 UID 下网关难以约束子进程网络行为）；管道本身不提供网络隔离 | 出站风险 = HTTP 面 + 子进程自发网络风险 |
| **资源消耗** | 本容器不承担 Server 运行内存/CPU；仅承担客户端连接与序列化 | 每个 STDIO Server 常驻进程占用内存；4 CPU / 8 GiB / 无 swap 环境下，多 Server 常驻需配额控制；崩溃与重启放大资源抖动 | 资源预算需同时覆盖连接池与常驻子进程 |
| **故障恢复** | 远程端故障由对端负责；网关侧重连接重试与熔断；本容器无僵尸进程问题 | 子进程崩溃需检测管道 EOF/心跳并重启；重启期间调用失败；无进程管理器兜底 | 两类故障模式都要处理与告警 |
| **日志审计** | 调用日志在网关侧集中生成；Server 侧日志不可控 | 子进程 stdout/stderr 需采集、脱敏、限流；错误与日志可能混入敏感参数 | 审计链路最长，遗漏面最大 |
| **维护复杂度** | 低：复用 HTTP 客户端与统一出站策略；协议演进由 SDK/适配器跟踪 | 高：进程生命周期、管道协议、崩溃恢复、资源配额均需自研或维护 | 最高：两套适配器 + 两套隔离与监控 |
| **未来扩展能力** | 便于接入外部/团队托管工具；便于多实例与集中审计；与知识库、网页检索等远程能力同构 | 便于本地私有工具与无网络场景；但在同 UID 环境下安全代价高 | 功能覆盖最全，但首阶段投入与风险最大 |

### 7.3 同 UID 条件下 STDIO 的明确风险（源码/环境事实 + 设计推断）

**环境事实（实测/配置确认）：** 当前所有服务共用 Linux UID/GID `1234`（`id` 实测 `uid=1234(user) gid=1234(user)`）；无 Docker；PID 1 为 `dumb-init`，无 systemd；无 swap。

**风险结论（设计推断）：**

1. **不存在操作系统级进程沙箱。** 同 UID 的 STDIO 子进程与 AI Center 进程共享同一文件访问权、同一用户环境与同一 SQLite 文件访问权限；不能把 STDIO 子进程描述为"隔离进程"。
2. **子进程网络行为不受网关强制约束。** 网关能管控父进程发出的连接，但同 UID 子进程可自行打开套接字访问内网/元数据地址；管道隔离不等于网络隔离。
3. **凭证与环境变量共享。** 子进程继承父进程环境，密钥、Token 易被工具进程读取；错误日志与返回可能回传敏感上下文。
4. **进程生命周期缺少平台兜底。** 无 systemd/Docker，崩溃重启、僵尸回收、资源上限只能在应用层实现，可靠性受限。

**建议（设计推断）：**

- **首阶段优先远程 HTTP（方案 A）**；STDIO 列入后置评估。
- **第三方 STDIO MCP 默认禁用**；仅允许经过严格审查、来源可信、固定命令与参数、资源受限的受信任本地工具；即便如此，也应在文档与架构评审中明确其"同 UID、非沙箱"的残余风险。
- 方案 C 不作为首阶段目标；待远程 HTTP 网关、授权、审计与资源限制稳定落地后，再单独评估 STDIO 适配器的最小受控子集。

---

## 8. 数据库设计草案（本轮不创建、不迁移、不改写 v1）

> 以下为 P4-C 第二阶段候选表结构设计。所有 DDL 未来应放入新增迁移文件（如 `v2.py`），沿用"单版本事务 + 失败回滚"模式；**本轮不执行任何建表语句**。命名、约束与索引为草案，实施前需结合第二阶段评审定稿。

### 8.1 实体清单与关系

```
mcp_servers 1 ──< mcp_tools 1 ──< mcp_tool_versions
agents 1 ──< agent_tool_permissions >── mcp_tools（绑定 version + schema_hash）
agent_runs 1 ──< tool_call_records 1 ──< tool_call_steps
tool_call_records >── approval_requests（一次调用对应至多一条有效审批）
```

### 8.2 表设计明细

#### 8.2.1 `mcp_servers`（MCP Server 登记）

| 项 | 设计 |
|---|---|
| 主键 | `server_id TEXT PRIMARY KEY` |
| 外键 | 无上游业务外键；凭证以引用 ID 保存，不存明文 |
| 唯一约束 | `name TEXT NOT NULL UNIQUE`；远程端点 `endpoint_url` 可建唯一索引（STDIO 命令串另列） |
| 状态字段 | `status TEXT NOT NULL CHECK (status IN ('pending_review','enabled','disabled','revoked'))`；`transport TEXT NOT NULL CHECK (transport IN ('remote_http','stdio'))` |
| 连接配置 | `endpoint_url TEXT`（HTTP）；`command TEXT` / `args_json TEXT`（STDIO，仅登记不启动）；`auth_ref TEXT`（凭证引用，非明文）；`risk_baseline TEXT`；`constraints_json TEXT` |
| 时间字段 | `created_at TEXT NOT NULL`、`updated_at TEXT NOT NULL`、`last_discovered_at TEXT` |
| 索引 | `idx_mcp_servers_status(status)`、`idx_mcp_servers_transport(transport)` |
| 删除行为 | **不物理删除**；停用置 `disabled/revoked`；历史工具与调用记录通过 ID 保留可追溯 |
| 审计关系 | 登记/变更/停用动作写入 `audit_logs(resource_type='mcp_server')` |

#### 8.2.2 `mcp_tools`（工具主记录）

| 项 | 设计 |
|---|---|
| 主键 | `tool_id TEXT PRIMARY KEY` |
| 外键 | `server_id TEXT NOT NULL REFERENCES mcp_servers(server_id) ON DELETE RESTRICT` |
| 唯一约束 | `UNIQUE (server_id, tool_name)`；`tool_name TEXT NOT NULL` |
| 状态字段 | `status TEXT NOT NULL CHECK (status IN ('pending_review','enabled','disabled','revoked'))`；`risk_level TEXT NOT NULL CHECK (risk_level IN ('read_only','write','sensitive'))`；`requires_approval INTEGER NOT NULL DEFAULT 0` |
| 元数据 | `description TEXT`；`current_version_id TEXT`（指向当前生效版本，可延迟加外键）；`review_state TEXT` |
| 时间字段 | `created_at`、`updated_at`、`last_reviewed_at` |
| 索引 | `idx_mcp_tools_server(server_id, status)`、`idx_mcp_tools_risk(risk_level)`、`idx_mcp_tools_status(status)` |
| 删除行为 | `ON DELETE RESTRICT` 保护 Server；工具停用不删除；历史调用经 `tool_id` 追溯 |
| 审计关系 | 工具登记、定级、状态变更写入 `audit_logs(resource_type='mcp_tool')` |

#### 8.2.3 `mcp_tool_versions`（工具版本与 Schema 快照）

| 项 | 设计 |
|---|---|
| 主键 | `version_id TEXT PRIMARY KEY` |
| 外键 | `tool_id TEXT NOT NULL REFERENCES mcp_tools(tool_id) ON DELETE RESTRICT` |
| 唯一约束 | `UNIQUE (tool_id, version_tag)`；`version_tag TEXT NOT NULL` |
| Schema 快照 | `schema_json TEXT NOT NULL`（规范化参数 Schema）；`schema_hash TEXT NOT NULL`（规范化 JSON 的 SHA-256）；`output_schema_json TEXT`；`description_snapshot TEXT` |
| 状态字段 | `status TEXT NOT NULL CHECK (status IN ('active','superseded','revoked'))`；`review_state TEXT` |
| 时间字段 | `created_at`、`reviewed_at` |
| 索引 | `idx_tool_versions_tool(tool_id, version_tag)`、`idx_tool_versions_hash(schema_hash)` |
| 删除行为 | 旧版本保留为 `superseded`，不删除；授权按版本 + 哈希绑定，历史调用可还原当时 Schema |
| 审计关系 | 新版本发现、Schema 变更、版本撤销写入审计 |

#### 8.2.4 `agent_tool_permissions`（Agent ↔ 工具细粒度授权）

| 项 | 设计 |
|---|---|
| 主键 | `permission_id TEXT PRIMARY KEY` |
| 外键 | `agent_id TEXT NOT NULL REFERENCES agents(agent_id) ON DELETE CASCADE`；`tool_id TEXT NOT NULL REFERENCES mcp_tools(tool_id) ON DELETE RESTRICT`；`version_id TEXT NOT NULL REFERENCES mcp_tool_versions(version_id) ON DELETE RESTRICT` |
| 唯一约束 | `UNIQUE (agent_id, tool_id, version_id)`；授权同时记录 `schema_hash TEXT NOT NULL`，与版本快照一致性校验 |
| 授权模式与约束 | `permission_mode TEXT NOT NULL CHECK (permission_mode IN ('allow','deny'))`；`max_calls INTEGER`、`max_concurrency INTEGER`、`param_constraints_json TEXT`；`valid_from TEXT`、`valid_until TEXT`；`approval_required INTEGER NOT NULL DEFAULT 0` |
| 授权失效状态 | `grant_state TEXT NOT NULL CHECK (grant_state IN ('active','stale','revoked','pending_review'))`；`invalidated_reason TEXT`（schema_changed / version_changed / tool_disabled / agent_disabled / expired） |
| 时间字段 | `created_at`、`updated_at`、`granted_at`、`expires_at` |
| 索引 | `idx_agent_tool_perm_agent(agent_id, grant_state)`、`idx_agent_tool_perm_tool(tool_id, version_id)` |
| 删除行为 | Agent 删除时级联清理其授权（沿用现有 `agents` 级联模式）；工具/版本被 RESTRICT 保护，避免授权悬空 |
| 审计关系 | 授权创建、变更、失效、撤销写入 `audit_logs(resource_type='permission')` |

**授权失效机制（设计推断）：** 工具 Schema 哈希变化或版本切换时，关联旧版本授权置 `stale/pending_review`，在复审通过前不得用于新调用；Agent 停用、工具停用、授权过期同样置失效状态。

#### 8.2.5 `tool_call_records`（工具调用主记录）

| 项 | 设计 |
|---|---|
| 主键 | `call_id TEXT PRIMARY KEY` |
| 外键 | `run_id TEXT REFERENCES agent_runs(run_id) ON DELETE SET NULL`；`step_id TEXT REFERENCES run_steps(step_id) ON DELETE SET NULL`；`agent_id TEXT NOT NULL REFERENCES agents(agent_id) ON DELETE RESTRICT`；`tool_id TEXT NOT NULL REFERENCES mcp_tools(tool_id) ON DELETE RESTRICT`；`version_id TEXT REFERENCES mcp_tool_versions(version_id) ON DELETE SET NULL`；`server_id TEXT REFERENCES mcp_servers(server_id) ON DELETE SET NULL`；`approval_id TEXT REFERENCES approval_requests(approval_id) ON DELETE SET NULL` |
| 唯一约束 | 业务上不设唯一自然键；`call_id` 为 UUID 十六进制 |
| 状态字段 | `status TEXT NOT NULL CHECK (status IN ('pending','authorized','rejected','waiting_approval','succeeded','failed','denied','canceled','timeout','rate_limited'))`；`error_category TEXT`；`error_message TEXT`（脱敏后） |
| 调用上下文 | `agent_version_snapshot` 不需要；`input_hash TEXT`、`input_summary TEXT`、`output_summary TEXT`；`risk_level TEXT`；`auth_decision TEXT`（allow/deny + 原因码）；`duration_ms INTEGER`；`concurrency_slot` 信息可选 |
| 限制记录 | `requested_input_bytes INTEGER`、`response_bytes INTEGER`、`timeout_ms INTEGER`；`rate_limit_hit TEXT`（次数/并发/大小/超时） |
| 时间字段 | `started_at TEXT`、`finished_at TEXT`、`created_at TEXT NOT NULL` |
| 索引 | `idx_tool_calls_run(run_id, created_at)`、`idx_tool_calls_agent(agent_id, created_at)`、`idx_tool_calls_tool(tool_id, created_at)`、`idx_tool_calls_status(status)` |
| 删除行为 | 历史调用记录不物理删除；外键多为 SET NULL，保证元数据删除后明细仍留存 |
| 审计关系 | 每次调用追加 `audit_logs`；拒绝/失败/限流/审批挂起均单独留痕 |

#### 8.2.6 `tool_call_steps`（调用内子步骤，可选）

| 项 | 设计 |
|---|---|
| 主键 | `call_step_id TEXT PRIMARY KEY` |
| 外键 | `call_id TEXT NOT NULL REFERENCES tool_call_records(call_id) ON DELETE CASCADE`；`parent_step_id TEXT REFERENCES tool_call_steps(call_step_id) ON DELETE SET NULL` |
| 步骤字段 | `step_order INTEGER NOT NULL`；`step_type TEXT`（adapter_call / retry / approval_check / sanitize / error）；`status TEXT`；`input_summary`、`output_summary`、`error_category`、`duration_ms`；`started_at`、`finished_at`、`created_at` |
| 索引 | `idx_tool_call_steps_call(call_id, step_order)` |
| 删除行为 | 随主调用级联删除仅用于中间临时步骤；正式调用明细以 `tool_call_records` 为准，不做物理清理 |
| 审计关系 | 关键子步骤异常可追加审计；常规步骤以明细记录为准 |

#### 8.2.7 `approval_requests`（人工审批请求）

| 项 | 设计 |
|---|---|
| 主键 | `approval_id TEXT PRIMARY KEY` |
| 外键 | `agent_id TEXT NOT NULL REFERENCES agents(agent_id) ON DELETE RESTRICT`；`tool_id TEXT NOT NULL REFERENCES mcp_tools(tool_id) ON DELETE RESTRICT`；`call_id TEXT REFERENCES tool_call_records(call_id) ON DELETE SET NULL`；`requested_by TEXT`（发起方标识，非凭证） |
| 状态字段 | `status TEXT NOT NULL CHECK (status IN ('requested','approved','rejected','expired','canceled'))`；`risk_level TEXT`；`reason TEXT`；`decision_summary TEXT`（脱敏） |
| 审批上下文 | `input_summary TEXT`、`input_hash TEXT`；`constraints_snapshot_json TEXT`；`reviewer_id TEXT`（审批人标识） |
| 时间字段 | `requested_at TEXT NOT NULL`、`decided_at TEXT`、`expires_at TEXT`、`created_at` |
| 索引 | `idx_approval_status(status, requested_at)`、`idx_approval_call(call_id)`、`idx_approval_agent(agent_id, tool_id)` |
| 删除行为 | 审批记录保留不删除；与调用记录双向可追溯；撤销/过期不物理清除 |
| 审计关系 | 申请、批准、拒绝、过期均写入 `audit_logs(resource_type='approval')` |

### 8.3 关键数据库约束检查（任务 §4.7）

| 检查点 | 设计结论 |
|---|---|
| 外键删除策略 | 元数据表（Server/Tool/Version）对下游采用 `RESTRICT`，防止授权与调用悬空；Agent 授权随 Agent 级联；调用明细对外键多 `SET NULL`，保留历史明细；审计表不设业务外键（沿用现有模式） |
| 版本变化后授权失效 | `agent_tool_permissions.grant_state` + `invalidated_reason`；Schema 哈希/版本不一致即置 `stale/pending_review`，新调用拒绝直至复审 |
| 调用记录与 Agent Run 关联 | `tool_call_records.run_id / step_id` 关联 `agent_runs` / `run_steps`；`run_steps.tool_id` 与 `step_type='tool_call'` 对应 |
| 审批记录与实际调用关联 | `tool_call_records.approval_id` ↔ `approval_requests.call_id`；高风险调用无有效审批不得进入执行 |
| 并发调用状态一致性 | 授权检查、占用并发槽、状态流转在事务内完成；并发上限以网关信号量 + 数据库约束双保险；调用状态机只允许合法迁移（pending → authorized/waiting_approval → succeeded/failed/denied/timeout/rate_limited） |
| 迁移失败回滚 | 新迁移单版本事务：DDL 与 `schema_version` 插入同事务，失败整体 `ROLLBACK`；不改写已应用的 v1；迁移前做备份（复用现有 Online Backup API 辅助函数） |

### 8.4 与现有 P4-B 表的衔接（不破坏既有结构）

- 现有 `agent_permissions` 继续承载 Provider/Model 与粗粒度 `mcp_tool` 记录；细粒度、版本/Schema 绑定授权由新表承担，二者通过 `agent_id` 关联，不互相替代。
- `run_steps.tool_id` 与 `step_type='tool_call'` 作为调用记录挂接点；`agent_runs` 快照机制继续保证历史运行可追溯。
- `audit_logs` 结构不变；新模块只追加动作类型与资源类型。

---

## 9. 架构设计必须回答的十个问题（任务 §6）

> 每条给出：**建议 → 原因 → 风险**。结论为设计推断，运行时可行性需第二阶段实测验证。

### 问题 1：MCP 是否应该与 AI Center 主服务运行在同一进程？

- **建议：** 元数据/管理 API 与未来 Tool Gateway 可在第一版同进程内模块化部署；但**工具执行适配器（尤其 STDIO 子进程）不应与主服务共享无边界的执行上下文**；中长期将执行面独立为受限进程/服务。
- **原因：** 现有 AI Center 是元数据骨架，同进程模块化便于复用认证、DB 与审计；但工具执行带来不可信输入、网络出站与资源消耗，与管理面的稳定目标不同。
- **风险：** 同进程下一个工具适配器崩溃或内存泄漏会拖垮元数据 API；同进程内的异常难以做权限与资源隔离。缓解：模块边界清晰、异常捕获、资源配额；第二阶段评估独立进程。

### 问题 2：MCP Server 管理和 MCP Tool 执行是否应该分离？

- **建议：** **应当分离。** 管理（登记、发现、授权配置、审批元数据）与执行（网关调用、限流、出站、结果处理）分为两层；执行必须经过统一网关，管理面不直接调用工具。
- **原因：** 分离后授权与审计集中在网关；管理面变更不影响在途调用；便于对执行面单独做资源限制与故障隔离。
- **风险：** 两层之间需要清晰契约（工具 ID、版本、Schema 哈希、约束快照）；契约不一致会导致授权与执行脱节。缓解：契约由版本表与 Schema 哈希强制对齐。

### 问题 3：是否应该先实现远程 HTTP MCP，再考虑 STDIO？

- **建议：** **是。** 首阶段远程 HTTP；STDIO 后置，第三方默认禁用。
- **原因：** 远程面不占用本容器常驻进程，生命周期与网络风险更易集中管控；同 UID 下 STDIO 缺少 OS 隔离，进程管理与凭证泄漏风险高（§7.3）。
- **风险：** 远程方案依赖对端可用性与网络安全；需完整出站网关防护。STDIO 延后意味着本地私有工具暂不可用。

### 问题 4：是否应该为每个 MCP Server 建立独立权限边界？

- **建议：** **是。** Server 作为独立授权与审查单元：独立状态、风险基线、凭证引用、工具集合；授权可下钻到 Tool，但不能跨 Server 隐式继承。
- **原因：** 不同 Server 可信等级不同；按 Server 便于停用整体来源、审计来源归属与故障隔离。
- **风险：** 边界过细会增加授权管理成本；缓解：Server 级默认策略 + Tool 级细粒度授权组合。

### 问题 5：工具授权应该绑定工具 ID，还是同时绑定工具 Schema 哈希和版本？

- **建议：** **同时绑定工具 ID + 版本 + Schema 哈希**；仅绑定工具 ID 不足以防 Schema 漂移越权。
- **原因：** 同一工具 ID 的参数 Schema 可能被收紧或放宽；绑定版本与哈希可保证授权对应已审查过的具体契约。
- **风险：** 版本管理与哈希比对增加实现复杂度；工具频繁更新会触发授权复审。缓解：版本快照表 + 自动失效标记 + 复审流程。

### 问题 6：工具 Schema 变化后是否应自动撤销原授权？

- **建议：** **应自动置为失效/待复审（stale/pending_review）**，复审通过前旧授权不得用于新调用；历史已完成调用记录保留原版本快照。
- **原因：** Schema 变化可能改变参数语义与风险面；继续沿用旧授权等于未审查变更即放行。
- **风险：** 变更频繁时授权短暂不可用影响连续性；缓解：变更检测前置、复审 SLA、兼容版本快速通道。

### 问题 7：高风险工具是否必须经过人工审批？

- **建议：** **是。** `sensitive` 级工具（写入、删除、外部状态变更、凭证访问、大范围数据导出）必须有有效人工审批记录方可执行；不得仅凭 Agent 配置自动授权。
- **原因：** 自动授权无法约束被注入或被误导的 Agent；人工审批是高风险动作的最后控制点。
- **风险：** 审批成为流程瓶颈；审批人疲劳导致形式化批准。缓解：审批上下文展示参数摘要、风险等级与约束；审批记录可审计；审批有效期与次数受限。

### 问题 8：Tool Gateway 是否应成为未来 Provider、MCP、知识库、网页搜索和代码分析的统一执行入口？

- **建议：** **是。** 网关作为所有外部能力调用的统一入口，复用身份、授权、Schema 校验、限流、出站安全、脱敏、审计与记录链路。
- **原因：** 统一入口避免各能力各自实现授权与防护导致策略漂移；审计口径一致；新增能力只需接入适配器。
- **风险：** 网关成为关键路径与性能瓶颈；职责膨胀。缓解：网关保持薄策略层，适配器承载业务协议；资源配额与熔断保护。

### 问题 9：在当前同 UID 环境下，哪些隔离能力根本无法可靠实现？

- **建议（明确不可靠项）：**
  1. **进程 UID/用户隔离：** 所有进程同 UID 1234，无法用不同用户权限限制文件访问。
  2. **文件系统隔离：** 子进程可访问同一用户可读/可写的文件与 SQLite 数据库文件。
  3. **内存与地址空间隔离：** 无独立进程沙箱/容器，不能假设内存边界可靠。
  4. **系统调用与能力隔离：** 无 seccomp/能力裁剪配置；子进程系统调用不受网关约束。
  5. **网络命名空间隔离：** 子进程可自行发起出站连接，网关无法强制其走受控代理/白名单。
  6. **平台级进程托管：** 无 systemd、无 Docker，崩溃重启、资源限额与僵尸回收缺少平台兜底。
- **原因：** 环境事实为同 UID、无 Docker、无 systemd（§7.3、安全报告 §7）。
- **风险：** 任何把 STDIO 子进程或第三方工具描述为"沙箱隔离"的设计都不成立；安全结论必须基于"同 UID 共享信任域"这一前提。

### 问题 10：P4-C 最小可交付版本（MVP）应该包含哪些能力，哪些应该推迟？

**MVP（第二阶段建议范围，仍需授权后实施）：**

1. MCP Server 与工具/版本元数据登记（远程 HTTP 类型优先）；工具名、描述、参数 Schema、风险等级、Schema 哈希入库。
2. Agent ↔ 工具版本细粒度授权表与默认拒绝策略；授权绑定版本 + Schema 哈希。
3. 统一 Tool Gateway 的检查骨架：身份、启用、注册、授权、Schema 校验、风险定级、次数/并发/超时/输入大小限制、调用记录与审计。
4. 远程 HTTP 适配器接入受控出站网关（协议/白名单/IP 校验/TLS/超时/响应大小）。
5. 工具结果递归脱敏、大小截断与不可信标记；调用记录关联 Run/Step。
6. 高风险工具审批记录模型与挂起/拒绝流程（审批 UI 可后置，先有记录与状态机）。

**推迟项：**

- STDIO MCP 适配器与第三方本地工具进程管理。
- 真实知识库、网页搜索/抓取、代码分析适配器（接入网关但能力实现后置）。
- 多 Agent 工作流编排、定时任务、自动重试策略与复杂熔断。
- 独立执行进程/服务拆分、分布式并发与配额调度。
- 工具市场、动态插件加载、Server 自动发现与热更新。

---

## 10. 最小可交付版本与推迟项对照（汇总）

| 能力 | MVP | 推迟 | 说明 |
|---|:--:|:--:|---|
| Server/Tool/Version 元数据登记（HTTP） | ✅ | | 含 Schema 哈希与审查状态 |
| 细粒度授权 + 版本/哈希绑定 + 默认拒绝 | ✅ | | 高风险不自动授权 |
| Gateway 检查骨架与限流/超时/大小限制 | ✅ | | 策略集中在网关 |
| 远程 HTTP 适配器 + 受控出站网关 | ✅ | | 与 Provider 出站共用策略 |
| 结果脱敏、截断、不可信标记、调用记录/审计 | ✅ | | 关联 Run/Step |
| 审批数据模型与状态机 | ✅ | | 审批交互界面后置 |
| STDIO 适配器 / 本地子进程管理 | | ✅ | 同 UID 风险，后置评估 |
| 知识库 / 网页 / 代码分析真实执行 | | ✅ | 先留适配器契约 |
| 多 Agent 编排 / 定时任务 | | ✅ | 属后续阶段 |
| 执行面独立进程拆分 | | ✅ | 视 MVP 运行压力再评估 |

---

## 11. 与安全报告、依赖报告、验收报告的关系

- 威胁模型、信任边界、SSRF、提示词注入、凭证保护、同 UID 隔离限制与风险等级清单：见 `reports/P4-C-security-review.md`。
- 候选依赖（MCP SDK、HTTP 客户端、Schema 校验、进程管理、日志审计）必要性、许可证、兼容性与引入建议：见 `reports/P4-C-dependency-review.md`。
- 本轮检查范围、命令、证据等级、未检查事项、文件/数据库变更记录与基线保护结果：见 `reports/P4-C-readonly-acceptance.md`。

---

## 12. 架构可行性初步结论（设计推断，运行时尚未验证）

1. **架构方向可行：** 现有元数据骨架（认证、独立 DB、追加审计、Run/Step 关联、预留 `mcp_tool` 资源类型与 `tool_call` 步骤）可为 MCP 管理与工具网关提供衔接基础。
2. **首阶段应以远程 HTTP + 统一网关 + 默认拒绝 + 版本/Schema 绑定授权为核心**；STDIO 在同 UID 环境下后置并默认禁用第三方。
3. **阻断性架构风险不在代码结构，而在环境隔离前提：** 同 UID、无 Docker、无 systemd 决定了本地子进程不能被当作沙箱；任何执行面设计必须接受这一残余风险并以网关策略、最小权限与审计补偿控制。
4. 第二阶段实施前必须满足安全报告 §9 列出的前置条件；本轮不进入实施。

> （注：部分内容由豆包 AI 生成）