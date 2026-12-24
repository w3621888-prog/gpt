# P4-C 第二阶段 · 前置验证与最终实施规格定稿报告

**项目：** Personal Cloud
**项目根目录：** `/home/user/personal-cloud`
**阶段：** P4-C 第二阶段前置验证（隔离实验 + 规格定稿；非正式功能开发授权）
**报告日期：** 2026-12-24（Asia/Shanghai，UTC+8）
**交付报告：** `reports/P4-C-stage2-preflight-final-spec.md`
**隔离实验目录：** `/tmp/p4c-stage2-preflight/`（本轮结束后保留，未自动删除）

> **边界声明：** 本轮未修改 P1–P4-B 业务源码、AI Center 正式源码、正式数据库、正式 venv、正式 Token/配置与服务启动脚本；未启动任何正式服务；未发起真实 Provider API 或第三方 MCP Server 连接。本报告中的数据库表结构、状态机、模块与流程均为**实施规格草案**，尚未编码落地。即使本轮实验全部通过，结论也仅为第二阶段实施建议；正式实施须等待用户明确授权。

---

## 1. 审查背景

### 1.1 前序输入

| 文档 | 位置 | 作用 |
|---|---|---|
| P4-C-architecture-design.md | `reports/` | 第一阶段架构设计 |
| P4-C-security-review.md | `reports/` | 安全审查 |
| P4-C-dependency-review.md | `reports/` | 依赖审查 |
| P4-C-readonly-acceptance.md | `reports/` | 只读验收 |
| P4-C-supplemental-review.md | `reports/` | 数据库、审批、审计、并发、MCP、SSRF、脱敏补充审查 |

### 1.2 本轮目标（对应任务书 §3–§9）

在不改动现有业务系统的前提下完成：候选依赖验证、MCP 协议验证、HTTP 安全连接（SSRF）验证、数据库 v2 设计定稿、审批/审计状态机定稿、资源限制定稿、MVP 实施规格定稿，并给出 Go / Conditional Go / No-Go 判断。

### 1.3 本轮必须回答的问题

MCP SDK 是否值得采用；HTTP 客户端选择；SSRF 防护是否有可验证实现路径；MCP Streamable HTTP 兼容性；数据库 v2 设计；审批/审计/调用状态机实现；正式开发所需测试与验收条件。

## 2. 环境信息

| 项 | 值 | 证据 |
|---|---|---|
| 操作系统 | Linux（容器内） | 环境基线 |
| Python | 3.12.11（`/opt/python3.12/bin/python3`） | 隔离 venv 实测 `sys.version` |
| 隔离 venv | `/tmp/p4c-stage2-preflight/venv`（独立创建，未复用正式 venv） | 实验目录结构 |
| 正式 venv | `/home/user/personal-cloud/runtime/python-venv`（本轮未安装任何候选依赖） | 基线冻结对比，未变化 |
| 候选依赖 | mcp 2.4.1、mcp-types 2.4.1、httpx 0.29.0 | `test-results/*.json` environment；dist-info |
| 实验监听地址 | `127.0.0.1`（MCP 18201；mock TLS 18301）；未绑定 `0.0.0.0` | 测试代码 host 参数 |
| 真实网络访问 | 无：未调用真实 Provider API、未连接真实第三方 MCP Server、未访问内网/云元数据 | SSRF 结果 `real_network_access=False`；测试代码仅本地模拟 |

## 3. 隔离环境说明

### 3.1 目录结构（`/tmp/p4c-stage2-preflight/`）

```
p4c-stage2-preflight/
├── venv/                  # 隔离 Python 虚拟环境（候选依赖仅安装于此）
├── research/              # 预留（本轮元数据证据并入 reports/）
├── packages/              # 下载的 wheel 存档
├── mcp-tests/             # Task B 测试代码 run_mcp_tests.py
├── ssrf-tests/            # Task C 测试代码 run_ssrf_tests.py
├── fixtures/              # 测试证书、证据 JSON（无敏感信息）
├── test-results/          # 机器可读结果矩阵 + 运行日志
└── reports/               # 分项证据报告（Task A–D–G）
```

### 3.2 隔离边界遵守情况

| 约束（任务书 §2） | 执行结果 |
|---|---|
| 独立虚拟环境，不复用正式 venv | ✅ 新建隔离 venv；正式 venv 冻结清单对比无变化 |
| 候选依赖只装在隔离 venv | ✅ mcp/httpx 仅存在于隔离 venv |
| 实验源码、模拟数据、结果全部在隔离目录 | ✅ 测试代码、fixtures、结果、报告均在 `/tmp/p4c-stage2-preflight/` |
| 不读取/复制正式 API Key、Provider Key、Token | ✅ 测试代码无凭据读取；无密钥文件引用 |
| 不复制正式数据库到实验目录 | ✅ 仅对正式库做只读元数据快照（大小/mtime/表清单），未复制库文件 |
| 实验服务不监听公网地址 | ✅ 全部绑定 `127.0.0.1` |
| 实验结束不自动删除目录 | ✅ 目录与证据保留 |
| 未在正式环境安装候选依赖、未启动正式 AI Center 或其他正式服务 | ✅ 进程快照无 Personal Cloud 服务进程 |

### 3.3 基线回归记录

基线快照目录：`/home/user/.doubao/agent_mode/workspace/p4c-stage2-baseline/`（venv 冻结清单、正式文件哈希、数据库元数据、进程快照）。

| 基线项 | 回归结果 |
|---|---|
| 正式 venv 包清单 | 未变化（diff 为空） |
| 正式业务文件哈希（apps/config/bootstrap/data/runtime/backups/logs，排除 venv 与 `__pycache__`） | 未变化（diff 为空） |
| 正式 SQLite 数据库文件大小与时间戳 | 未变化（`ai_center.db`、`file_service.db` 及 `-wal`/`-shm`） |
| 进程快照 | 平台系统进程（supervisord/Caddy/Chrome/VNC 等）仅 CPU 时间与内存 ticks 自然增长；无 Personal Cloud 服务被启动或停止；本轮自身 bash/ps 进程除外 |

## 4. 依赖研究结果（Task A）

### 4.1 选型表

| 组件 | 推荐方案 | 推荐版本 | 许可证 | Python 3.12 | 验证状态 |
|---|---|---|---|---|---|
| MCP 客户端/服务端 SDK | 官方 `mcp` | 2.4.1（锁版本） | MIT | 通过（隔离 venv 实测导入与握手） | 包元数据 + 本地实测；GitHub 活跃度指标未验证 |
| MCP 类型模型 | `mcp-types`（随 mcp 同版本锁定） | 2.4.1 | MIT | 通过 | 元数据 |
| 出站 HTTP 客户端 | `httpx`（经典） | 0.29.0（锁版本） | BSD-3-Clause | 通过 | 元数据 + Task C 实测 |
| HTTP 传输底层 | `httpcore` 1.0.9（httpx 传递依赖，不直接声明） | 1.0.9 | BSD-3-Clause | 通过 | 元数据 |
| 数据模型校验 | `pydantic` 2.14.4（传递依赖；应用层按需直接声明） | 2.14.4 | MIT | 通过 | 元数据 |
| JSON Schema 校验 | `jsonschema` 4.26.0（传递依赖；工具 Schema 校验复用） | 4.26.0 | MIT | 通过 | 元数据 |

### 4.2 关键事实（证据等级标注）

| 事实 | 结论 | 证据等级 |
|---|---|---|
| SDK 维护主体 | Model Context Protocol a Series of LF Projects, LLC.；仓库 `github.com/modelcontextprotocol/python-sdk` | 包元数据确认 |
| 当前稳定版本 | mcp 2.4.1（PyPI 上传 2026-12-23 00:59:11）；上一版 2.4.0（2026-12-18） | PyPI JSON API |
| Python 兼容性 | `Requires-Python >=3.11`；分类器含 3.12；3.12.11 实测导入、实例化、本地握手成功 | 元数据 + Task B 实测 |
| Streamable HTTP | 客户端 `mcp.client.streamable_http.streamable_http_client`；服务端 `StreamableHTTPServerTransport` / `MCPServer.streamable_http_app()` | 源码模块清单实测 |
| Session 管理 | 服务端传输持有会话；会话 ID 头 `Mcp-Session-Id`；客户端 `ClientSession` 经流收发 | 源码常量 + Task B 实测 |
| 协议版本 | `LATEST_PROTOCOL_VERSION = 2026-07-28`；本地握手协商为 `2025-11-25`；SDK v2 同时服务两个修订版 | 源码常量 + 实测 + 官方文档 |
| 工具接口 | `list_tools()` / `call_tool(name, arguments, read_timeout_seconds=...)`；`CallToolResult(content, is_error, structured_content)` | 签名实测 |
| 依赖树 | mcp 2.x 使用 **httpx2**（内部传输）；经典 httpx 0.29.0 为出站网关单独评估；二者连接池不混用 | 元数据 requires |
| 许可证冲突 | 未发现：MIT / BSD-3-Clause / Apache-2.0 / MPL-2.0 / PSF-2.0 / MIT-0 宽松集合；certifi MPL-2.0 为文件级 copyleft，不传染主代码 | dist-info 许可证文件 + 分类器 |
| 安全公告 | OSV 历史 mcp 漏洞 2.x 线最高修复版本 2.2.0；2.4.1 高于该边界；httpx 历史公告修复边界 ≤0.23.0 / 0.20.0，0.29.0 不受影响。正式上线前须复跑 OSV/SAST 与 wheel 哈希校验 | OSV API 快照 `reports/osv-check.md` |
| 维护活跃度 | PyPI 2026-09 至 2026-12 持续发布；GitHub star/issue/commit 计数本轮 API 403，**未验证** | 部分未验证 |

### 4.3 SDK vs 自研 Adapter 结论

**采用官方 SDK。** 自研最小 Adapter 在协议正确性（Streamable HTTP 分块、SSE、会话恢复、取消、通知等边界）上无实测证据；协议升级维护成本、安全审计盲区与长期失效风险集中在项目内部。自研代码仅可作为调试探针，不作为生产客户端。详细维度对比见 `reports/task-a-dependency-research.md` §A.3。

### 4.4 HTTP 客户端结论

**出站网关采用 httpx 0.29.0 + 自定义 Transport**；标准库 `urllib.request` / `http.client` 不作为生产出站客户端（连接行为钩子粒度不足，固定 IP、Host/SNI 分离、对端 IP 核验需全部自建）。httpx 提供 Transport 注入、超时分离、`trust_env`、`follow_redirects` 等可控参数；固定 IP 与 peer 核验由自定义连接层承担（Task C 实测路径）。

### 4.5 依赖分组与策略

- **必须依赖**：mcp（含 mcp-types）、httpx；pydantic/jsonschema 纳入锁文件审计，应用层按需直接声明。
- **可选依赖**：truststore（系统原生 CA，按运行环境选择）；starlette/uvicorn/python-multipart 仅随 SDK 服务端本地模式带入，不作为项目直接运行时依赖。
- **暂缓引入**：opentelemetry-api（追踪二期）；httpx2（仅 SDK 内部使用，业务代码不引用）；aiohttp/requests（避免多 HTTP 栈并存）。
- **不推荐**：标准库手写生产出站 HTTP；未经隔离验证的第三方 MCP 胶水库；PyWin32（Linux 目标平台不适用）。
- **安装顺序**：独立 venv → 锁 `mcp==2.4.1` → 锁 `httpx==0.29.0` → 导出含哈希的锁文件。**升级策略**：补丁/小版本先在隔离 venv 复跑 Task B + Task C 矩阵；主版本升级评审 API 变更（参照 v1 FastMCP → v2 MCPServer 迁移）；不跟随 floating `latest`。

## 5. MCP SDK 选型结论

**值得采用（Conditional）。** 官方 SDK 在本地隔离环境完成初始化、能力声明、会话、工具发现、调用、错误分类、超时与清理全链路 20/20 测试；协议版本、Session、工具接口与错误通道可区分。条件：正式接入目标 Server 前，须对该 Server 单独复跑协议矩阵；SDK 内部传输细节（httpx2）不外露到业务层；锁定主版本并建立升级回归流程。

## 6. HTTP 客户端选型结论

**选择 httpx 0.29.0（经典）。** 理由：异步原生支持；Transport 可自定义；连接/读取超时分离；可禁用环境代理；可关闭自动重定向；TLS 上下文与证书校验可配置。SSRF 所需的固定 IP 连接、Host/SNI 保留、对端 IP 核验由自定义 Transport/连接工厂实现（Task C 已实测闭环）。

## 7. MCP 协议测试结果（Task B）

### 7.1 汇总

| 指标 | 值 |
|---|---|
| 测试总数 | 20 |
| 通过 | 20 |
| 失败 | 0 |
| 结果文件 | `test-results/mcp-test-results.json` |
| 日志 | `test-results/mcp-test-log.txt` |
| 测试代码 | `mcp-tests/run_mcp_tests.py` |

### 7.2 矩阵概览（详见 `reports/task-b-mcp-protocol.md` §B.3）

覆盖：初始化（B01）、版本协商（B02）、客户端能力（B03）、服务端能力（B04）、Session 初始化（B05）、工具列表（B06）、工具 Schema（B07）、正常调用（B08）、工具执行错误分类（B09）、无效参数（B10）、未授权请求（B11）、Session 过期（B12）、请求超时（B13）、连接中断（B14）、服务端异常隔离（B15）、不支持协议版本（B16）、畸形响应结构校验（B17）、重复请求（B18）、关闭清理（B19）、心跳 ping（B20）。

### 7.3 错误分类通道（实测可区分）

| 类别 | 典型异常/结果 | 边界 |
|---|---|---|
| MCP 协议错误 | JSON-RPC 校验、参数 Schema、方法不存在；`JSONRPCError` | 协议层消息结构与版本 |
| HTTP 传输错误 | `ConnectionClosedError`、`RequestTimeoutError`（嵌套 anyio ExceptionGroup，根因可剥离） | 连接与流生命周期 |
| 工具执行错误 | `UnexpectedToolError` / `CallToolResult.is_error=True` | 工具函数内部异常，不表现为传输层崩溃 |
| 权限拒绝 | 无会话/凭据访问被拒；正式网关叠加授权校验 | 授权决策层 |
| Session 错误 | `SessionNotFoundError`；raw HTTP 404 + `-32600 Session not found` | 会话有效性 |

### 7.4 未验证项（不得写成通过）

1. 真实第三方 Server 跨实现互通；2. 完整 OAuth/Bearer 授权码与 JWT 流程；3. SSE 断线重连与 Last-Event-ID 恢复；4. 进度通知流式回调；5. 大响应体与分页翻页压测；6. 真实网络 RTT 下的超时阈值生效表现。

## 8. SSRF 测试结果（Task C）

### 8.1 汇总

| 指标 | 值 |
|---|---|
| 测试总数 | 27 |
| 通过 | 27 |
| 失败 | 0 |
| 结果文件 | `test-results/ssrf-test-results.json` |
| 日志 | `test-results/ssrf-test-log.txt` |
| 测试代码 | `ssrf-tests/run_ssrf_tests.py` |

### 8.2 TOCTOU 防护闭环（对应任务 C2 十步）

URL 策略校验 → 本地模拟 DNS 解析 → 全量 IP 分类 → 选定已验证 IP → 固定 IP socket 连接（不再解析域名）→ Host 头保留原始域名 → SNI 使用原始域名 → CA/证书域名校验 → `getpeername()` 读取实际对端 IP → 与预先验证 IP 比对，不一致立即终止。证据：C11（混合地址拒绝）、C12（rebinding 二次解析拒绝）、C22（合法目标 Host/SNI/peer 核验通过）、C24（peer 不一致拒绝）。

### 8.3 场景矩阵要点

| 场景类别 | 覆盖用例 | 结果 |
|---|---|---|
| 回环/私有/链路本地/v4-mapped/IPv6 分类 | C01–C09、C14–C17 | 全部拒绝 |
| 混合 DNS 结果 / DNS 变化（rebinding） | C11、C12 | 拒绝 |
| 明文 HTTP、非白名单端口、URL userinfo | C13、C18、C19 | 拒绝 |
| 代理环境变量隔离、禁止自动重定向 | C20、C21 | `trust_env=False`；`follow_redirects=False` |
| 合法 HTTPS 目标固定 IP + Host + SNI + 证书 + peer | C22 | 通过（本地模拟 TLS Server） |
| TLS 证书错误、peer IP 不一致 | C23、C24 | 拒绝 |
| 超大响应体、连接/读取超时、重定向至私有地址 | C25–C27 | 中止 / 拒绝 |

### 8.4 SSRF 结论回答（任务 C5）

| 问题 | 结论 |
|---|---|
| HTTP 客户端能否实现安全连接 | **可以**（httpx Transport 钩子 + 自定义连接层） |
| 是否需要自定义 Transport | **需要**：默认连接池在 httpcore 内部按主机名解析；固定 IP、peer 核验、Host/SNI 分离必须由自定义层承担 |
| 是否需要额外第三方依赖 | **不需要**：IP 分类用标准库 `ipaddress`；TLS 用标准库 `ssl`；cryptography 仅用于测试证书，不进入生产运行时 |
| 能否保留 Host 和 SNI | **能**（实测 C22） |
| 能否验证实际对端 IP | **能**（`getpeername()` 比对，实测 C22/C24） |
| 能否防止 DNS Rebinding | **连接路径上可以**：校验后不再解析域名；二次解析切换私有地址被拒；时间窗口由固定 IP + peer 核验闭环覆盖 |
| 尚未解决的绕过路径 | 见 §8.5 限制项 |

### 8.5 未验证 / 限制

1. 真实公网目标端到端 TLS（合规约束禁止真实互联网访问；C22 传输链路使用本地回环测试目标，公网 IP 分类由 C01–C10 单元测试覆盖）；2. 连接池复用的跨目标一致性；3. 响应 Content-Type 白名单用例；4. HTTP/2、压缩与分块编码边界；5. IPv6 真实 socket 固定连接路径；6. 多跳重定向链；7. DNS 缓存 TTL 与一致性策略；8. 生产异步解析器的超时与并发错误处理。

## 9. 数据库 v2 设计（Task D）

**状态：设计定稿；本轮未建表、未迁移、未改动正式数据库。** 完整规格见 `reports/task-dg-spec.md` §D。

### 9.1 表组

| 表 | 职责 | 主键 | 关键外键方向 |
|---|---|---|---|
| `mcp_servers` | Server 登记：传输、端点、风险基线、凭据引用（不落明文） | `server_id` | 下游工具 RESTRICT |
| `mcp_tools` | 工具主记录：名称、风险等级、启用/撤销状态 | `tool_id` | `server_id` → servers RESTRICT |
| `mcp_tool_versions` | 不可变版本与 Schema 快照、`schema_hash` | `version_id` | `tool_id` → tools RESTRICT |
| `agent_tool_permissions` | Agent ↔ 版本细粒度授权：版本 + Schema Hash + 策略版本 + 约束快照 | `permission_id` | agent RESTRICT/CASCADE；tool/version RESTRICT |
| `approval_requests` | 审批先导记录：主体指纹、参数快照、风险等级、策略版本、消费标记 | `approval_id` | agent/tool/version RESTRICT；server SET NULL；**无指向调用记录的 FK** |
| `tool_call_records` | 调用执行主记录：上下文、授权快照、参数/结果摘要哈希、状态、错误分类、计量 | `call_id` | `approval_id` → approvals SET NULL；run/step SET NULL；tool/agent RESTRICT |
| `tool_call_steps` | 调用内过程性子步骤 | `call_step_id` | `call_id` → records CASCADE（仅限过程步骤） |

### 9.2 关系与删除策略要点

- **单向 FK 消除循环**：`tool_call_records.approval_id → approval_requests`；审批行不反向持有调用记录 FK；`consumed_call_id` 为普通元数据列。
- 历史主表（审批、调用记录、审计）**不物理删除、无级联删除**；过程步骤可随主调用 CASCADE；元数据表采用停用/撤销状态而非物理删除。
- 事务边界：授权+槽位+意图记录+审计同一事务提交后才执行；审批决策与消费标记同事务；外部工具执行不在数据库事务内。

### 9.3 Schema 版本绑定

授权与审批同时绑定 `tool_id`、`version_id`、`schema_hash`、`policy_version`；Schema 哈希变化生成新版本行，旧授权不自动覆盖新版本；授权行加载时校验 Schema Hash 一致性，不一致置 `stale` 拒绝执行。

### 9.4 参数规范化与 Hash（实测确定性证据：`fixtures/evidence/param-hash-demo.json`）

- 对象键按 UTF-8 字节序递归排序；数组顺序保留；缺失字段与 `null` 显式区分；浮点数最短往返表示，NaN/Infinity 拒绝；不支持类型（二进制、函数、日期对象、非字符串键、循环引用）边界拒绝。
- Canonical JSON（紧凑分隔符、键排序、UTF-8）→ SHA-256 hex；实测：键序不同哈希相同；值变化哈希不同；null 与缺失哈希不同。
- Schema Hash 对规范化 Schema 快照执行同一哈希流程。

### 9.5 迁移策略（草案，本轮不执行）

迁移前文件级备份并校验可读；单版本事务、失败回滚、版本号幂等防重复迁移；迁移后表/约束/索引/完整性校验逐项核对；回滚依赖备份恢复；进程退出由 SQLite WAL 保证已提交事务持久化、未提交事务回滚，应用层 reconcile 清理悬挂记录。

## 10. 审批状态机（Task E1）

### 10.1 状态

`pending` → `approved` → `consumed`；`pending` → `rejected` / `invalidated`；`approved` → `expired` / `invalidated`。`rejected`、`expired`、`consumed`、`invalidated` 为不可逆终态。

### 10.2 绑定字段

`agent_id`、`server_id`、`tool_id`、`version_id`、`schema_hash`、`params_hash`、`risk_level`、`policy_version`、`constraints_hash`、有效期、一次性消费标记与 nonce；整体计算 `approval_fingerprint` SHA-256，执行前逐字段比对。

### 10.3 原子消费与防重放

条件 UPDATE（`status='approved' AND consumed=0 AND expires_at > now`）以影响行数 = 1 判定消费成功；并发下不使用先查后写竞态路径；参数变化、权限变化、版本/Schema 变化分别通过指纹字段不匹配触发 `invalidated`；重复 nonce 返回原申请；调用记录绑定幂等键；旧审批过期后不可重用。

## 11. 审计（调用）状态机（Task E2）

状态链：`created → authorized → execution_started → succeeded`；`approval_required → approved` 后进入 `authorized`；拒绝落点 `denied`；确定性失败 `failed`；结果不可确认 `outcome_uncertain`。非法跳转由网关守卫与数据库约束拒绝；每次转换追加审计条目。

### 11.1 失败处理边界（Task E3）

| 场景 | 处置 | 落点 |
|---|---|---|
| 关键审计写入失败 | fail-closed，拒绝继续执行敏感调用 | `denied` / 保持 `created` |
| 数据库锁定 | `busy_timeout` 重试，超时中止本次调用 | `failed`（db_lock_timeout） |
| 磁盘空间不足 | 阈值拒绝新敏感写入并告警，不删除历史 | `denied` / `failed` |
| 进程意外退出 | 重启 reconcile：未开始可取消/重排；状态不明置 uncertain | `failed` / `outcome_uncertain` |
| 执行成功但结果记录失败 | 不谎称成功，进入对账 | `outcome_uncertain` |
| 超时但远端可能已完成 | 不假设远端未执行；禁止自动重试 | `outcome_uncertain` |
| 审批消费成功但执行未开始 | 审批保持 `consumed`；新执行须重新授权/审批；悬挂调用标记未开始失败 | `failed`；审批终态不变 |

**强制规则**：不默认外部工具调用幂等；不默认超时等于远端未执行；`outcome_uncertain` 记录不得自动重试。

## 12. 资源限制（Task F）

后端强制执行（不依赖 Agent Prompt）：请求体 64 KB；参数 32 KB；结果体 256 KB；JSON 深度 16；节点数 10,000；单字符串 4,096 字符；单次调用超时 30 s（连接 5 s / 读取 30 s，可分级）；全局并发 8；单 Agent 并发 2；日志单条 1,024 字符；数据库用量 80% 告警、90% 拒绝新敏感写入。

脱敏与边界：dict/list 递归脱敏；敏感键值与 Bearer/凭据正则掩码；错误信息仅返回脱敏分类摘要；工具返回内容视为不可信数据，不得作为指令、权限依据或审批状态输入；审计先脱敏后落库，不保存原始大响应。

## 13. MVP 架构（Task G1）

### 13.1 模块职责

| 模块 | 职责 | 不负责 |
|---|---|---|
| 管理面 API | Server/Tool/Version/Permission 元数据与授权配置、审计查询 | 不直接发起工具调用 |
| Tool Gateway | 授权/审批/状态机/记录编排/限流 | 不实现协议细节（委托 SDK） |
| 出站安全网关 | SSRF 防护、TLS、超时与大小限制、代理隔离 | 不做业务参数语义校验 |
| MCP 客户端封装 | 会话管理、工具发现、调用与错误分类 | 不外露 SDK 内部传输细节 |
| 审计模块 | 状态转换记录、脱敏、追加写入、对账队列 | 不提供历史修改/删除 |
| 数据库层 | 表结构、约束、事务、迁移与备份恢复 | 不在事务内持有外部调用 |

### 13.2 数据流与信任边界

1. Agent 请求 → 网关：参数不可信；授权以后端持久化授权表与审批记录为准，不读取 Prompt 自报角色或工具返回文本。
2. 网关 → 出站目标：连接经安全网关校验；响应为不可信数据，仅作结果展示与摘要记录。
3. 认证沿用现有 Bearer Token；MVP 单管理员审批身份，不新增多用户体系。
4. 授权流程：加载有效授权（版本 + Schema Hash + 策略版本匹配）→ 约束检查 → 风险定级 → 需审批则等待决策 → 批准后消费审批 → 获准执行。
5. 调用流程：意图记录落库（`created/authorized`）→ 适配器调用（`execution_started`）→ 结果落库（`succeeded`）或分类为 `failed` / `outcome_uncertain`。
6. 审批流程：`pending` → 决策 → `consumed` 或 `expired` / `invalidated`。
7. 审计流程：每个状态转换追加脱敏条目；关键决策条目写入失败即 fail-closed。

### 13.3 MVP 范围与排除项

**允许进入实施**：Server 元数据注册、Tool 元数据发现、Schema 版本记录、Agent 权限配置、Tool Gateway、出站安全网关、人工审批、调用审计、调用状态管理、基础资源限制、安全测试与运行日志。

**明确排除（不得靠提高风险等级或人工审批绕过）**：任意 Shell、Web Terminal、任意 Python/Node 代码执行、宿主机 root、任意文件系统访问、第三方 STDIO MCP Server、未经授权公网访问、自动扩大 Agent 权限、多 Agent 自主协作、自动化调度、真实 Provider API 调用、真实第三方 MCP Server 接入。

## 14. 实施顺序（Task G2；规划用途，本轮不实施）

| 子阶段 | 主题 | 核心交付 | 主要验收 |
|---|---|---|---|
| P4-C-2A | 依赖与协议定型 | 锁文件；MCP 客户端薄封装；错误分类 | Task B 矩阵复跑通过；依赖来源/许可证/兼容性有据 |
| P4-C-2B | 安全出站网关 | URL 策略、IP 分类、固定 IP、Host/SNI/peer 核验、重定向重校验、超时与限制 | Task C 矩阵复跑；绕过路径清单逐项有防护或记录为限制 |
| P4-C-2C | 数据库 v2 与迁移 | 表组、约束、事务边界、备份/验证/回滚/reconcile | 隔离副本迁移演练通过；版本幂等；无循环 FK |
| P4-C-2D | Tool Gateway | 授权校验、约束检查、调用记录、并发槽位、幂等与重试关联、状态守卫 | 意图记录先于外部调用落库；非法状态跳转被拒 |
| P4-C-2E | 审批与审计 | 指纹绑定、原子消费、失效规则、审计追加、对账队列、fail-closed | 并发消费唯一；快照不可变；uncertain 不自动重试 |
| P4-C-2F | 完整集成验收 | 端到端本地模拟集成、限流压测、安全回归、日志告警、验收报告 | G1 齐备；G2 排除项不可达；证据可追溯 |

各子阶段的前置条件、允许修改文件范围、测试项目、回滚方案与禁止事项见 `reports/task-dg-spec.md` §G5。

## 15. 风险清单

| # | 风险 | 等级 | 缓解 / 归属阶段 |
|---|---|---|---|
| R1 | SDK 主版本 API 变更（v1→v2 已发生一次）导致适配失效 | 中 | 锁主版本；升级前隔离环境复跑协议矩阵；业务层不依赖内部传输细节（2A） |
| R2 | 连接池复用时跨目标复用已验证 IP，绕过 peer 核验 | 中 | 连接池绑定目标决策；池化一致性测试列入 2B 未验证项补测 |
| R3 | 生产 DNS 解析器返回变化结果（rebinding/缓存不一致） | 中 | 连接前重新校验；固定 IP 连接；peer 核验；DNS 缓存 TTL 策略写入 2B 规格 |
| R4 | SQLite 并发写锁与崩溃恢复行为未在多 Worker 下压测 | 中 | MVP 单 Worker；状态推进使用条件 UPDATE；多 Worker 前补并发与崩溃演练（2C/2D） |
| R5 | 工具结果被当作指令或权限依据（提示注入传导） | 高 | 输出不可信边界；结果不进入授权/审批状态判断；脱敏与限制前置（2E/F） |
| R6 | 审批快照或参数明文进入日志/审计导致凭据泄露 | 高 | 递归脱敏前置；哈希与摘要分离；敏感字段不落正文（2E/F） |
| R7 | 不确定状态被自动重试导致重复副作用 | 高 | `outcome_uncertain` 禁止自动重试；对账复核后人工确认（2E/E3） |
| R8 | 正式上线前未复跑依赖漏洞扫描与哈希校验 | 中 | 上线前 SAST/OSV 复扫、wheel 哈希、SBOM 记录（2A 准入条件） |
| R9 | 本地 mock 协议通过但真实 Server 行为不一致 | 中 | 接入目标 Server 前对其复跑同一协议矩阵（2A/2F） |
| R10 | 单管理员身份无法区分自然人审批人 | 低（已知局限） | 文档明示；多用户身份体系属后续阶段，不在 MVP 承诺范围 |

## 16. 未解决问题（实施阶段必须闭环）

1. 真实目标 Server 的 Streamable HTTP 互通、授权流程与重连恢复测试（§7.4）。
2. 连接池复用一致性、Content-Type 白名单、HTTP/2/分块边界、IPv6 固定连接、多跳重定向、DNS 缓存策略（§8.5）。
3. SQLite 多 Worker 并发写、锁竞争、崩溃恢复与悬挂记录 reconcile 的运行时演练（§9.2 / R4）。
4. 正式迁移在隔离副本上的备份—迁移—校验—回滚全流程演练（§9.5）。
5. 资源限制数值（超时、并发、字节阈值）在真实负载下的压测标定（§12）。
6. SDK 内部依赖（httpx2、starlette、opentelemetry-api 等）的 SBOM 审计与上线前漏洞复扫。
7. 审计日志防篡改强度（追加式应用层约束 vs 真正防篡改存储）的后续安全专项评估。
8. 凭据存储方案（`auth_ref` 背后的密钥管理）未在本轮设计范围；须在涉及真实 Server 接入前完成安全专项。

## 17. 完整测试证据索引

| 证据 | 路径（隔离目录 `/tmp/p4c-stage2-preflight/`） |
|---|---|
| MCP 结果矩阵 | `test-results/mcp-test-results.json`（20 项，含预期/实际/通过/分类/证据） |
| MCP 运行日志 | `test-results/mcp-test-log.txt` |
| MCP 测试代码 | `mcp-tests/run_mcp_tests.py` |
| SSRF 结果矩阵 | `test-results/ssrf-test-results.json`（27 项，含限制阈值与环境声明） |
| SSRF 运行日志 | `test-results/ssrf-test-log.txt` |
| SSRF 测试代码 | `ssrf-tests/run_ssrf_tests.py` |
| 参数哈希确定性证据 | `fixtures/evidence/param-hash-demo.json` |
| 依赖元数据与选型报告 | `reports/task-a-dependency-research.md` |
| OSV 漏洞快照 | `reports/osv-check.md` |
| MCP 协议分项报告 | `reports/task-b-mcp-protocol.md` |
| SSRF 分项报告 | `reports/task-c-ssrf-verification.md` |
| 数据库 v2 / 状态机 / 限制 / MVP 规格 | `reports/task-dg-spec.md` |
| 下载 wheel 存档 | `packages/` |

证据等级标注约定：**实测通过**（隔离环境运行验证）、**源码确认**（安装包源码/签名检查）、**元数据确认**（PyPI/dist-info）、**设计推断**（基于前序源码与目标的架构判断）、**尚未验证**（本轮未运行或外部指标无法获取）。凡未实测项，本报告均未写成通过。

## 18. 最终 Go / Conditional Go / No-Go 判断

### 18.1 分项判定

| 领域 | 判定 | 依据 |
|---|---|---|
| MCP SDK 选型 | **Go（设计与本地实测）** | 20/20 本地矩阵通过；兼容性、许可证、3.12 支持有据；剩余为真实互通待验 |
| HTTP 客户端选型 | **Go** | httpx 0.29.0 能力满足；自定义 Transport 路径 Task C 实测可行 |
| SSRF 安全连接路径 | **Conditional Go** | 核心闭环 27/27 实测通过；连接池复用、真实目标 TLS、IPv6、多跳重定向等待补测 |
| 数据库 v2 设计 | **Conditional Go（设计定稿）** | 表关系、绑定、规范化、迁移策略闭环；运行时与迁移演练待实施阶段验证 |
| 审批状态机 | **Conditional Go（设计定稿）** | 状态、绑定、原子消费、失效规则定稿；并发正确性待实施测试 |
| 审计状态机与失败边界 | **Conditional Go（设计定稿）** | 状态链与不确定性区分定稿；fail-closed 与对账流程待运行验证 |
| MVP 实施规划 | **Conditional Go** | 子阶段划分与门禁清晰；须按 2A→2F 顺序逐阶段验收 |

### 18.2 总体结论：**Conditional Go（有条件进入正式实施规划；非生产放行）**

**通过本轮验证的部分**：官方 MCP SDK 与 httpx 选型成立；Streamable HTTP 本地协议链路可用；SSRF 核心防护路径（DNS 分类、固定 IP、Host/SNI、证书校验、peer 核验、代理隔离、重定向禁止、超时与大小限制）有实测证据；数据库 v2、审批/审计状态机、资源限制与 MVP 子阶段规格已定稿。

**转为正式实施前必须满足的条件**：

1. 依赖锁文件（含 wheel 哈希）、SBOM、OSV/SAST 复扫通过；未验证的 GitHub 活跃度与供应链签名指标补齐记录。
2. 2B 出站网关在受控测试环境补测：连接池一致性、真实白名单目标 TLS、IPv6 固定连接、多跳重定向、Content-Type 白名单。
3. 2C 在隔离副本数据库完成备份—迁移—校验—回滚—崩溃恢复演练；无循环外键与重复迁移幂等性验证通过。
4. 2D/2E 并发消费唯一性、幂等键、失效规则、审计 fail-closed、uncertain 不重试的运行时测试通过。
5. 接入任何真实 MCP Server 前，对该 Server 复跑 Task B 协议矩阵；真实 Provider API 与第三方 Server 连接在授权批准前保持禁用。

**不得执行的事项**：本轮及后续验收阶段不得开启排除范围能力（Shell、代码执行、文件系统访问、STDIO Server、自动权限放大、多 Agent 协作、调度、真实外部调用）；不得将本地 mock 通过结论等同于生产放行；正式实施必须等待用户明确授权。

---

## 附录 A. 任务结束汇报清单（对应任务书 §12）

| # | 汇报项 | 结果 |
|---:|---|---|
| 1 | 新增报告准确路径 | `/home/user/personal-cloud/reports/P4-C-stage2-preflight-final-spec.md` |
| 2 | 隔离实验目录 | `/tmp/p4c-stage2-preflight/`（保留未删除） |
| 3 | Python 版本 | 3.12.11（隔离 venv） |
| 4 | 候选依赖名称及版本 | mcp 2.4.1；mcp-types 2.4.1；httpx 0.29.0；传递依赖见 `reports/task-a-dependency-research.md` §A.1 |
| 5 | MCP 测试通过 / 失败数量 | 通过 20；失败 0（共 20） |
| 6 | SSRF 测试通过 / 失败数量 | 通过 27；失败 0（共 27） |
| 7 | 未完成验证项目 | 见 §7.4、§8.5、§16（真实互通、重连、连接池复用、IPv6 连接、多跳重定向、迁移演练、并发与崩溃恢复、真实负载压测、SBOM 复扫等） |
| 8 | 数据库 v2 设计是否定稿 | 是（设计定稿；未建表、未迁移、未改动正式库） |
| 9 | 审批与审计状态机是否定稿 | 是（设计定稿；运行时正确性待实施阶段测试） |
| 10 | P1–P4-B 是否保持不变 | 是；正式业务文件哈希基线 diff 为空 |
| 11 | 正式 venv 是否保持不变 | 是；冻结清单 diff 为空；候选依赖仅在隔离 venv |
| 12 | 正式数据库是否保持不变 | 是；库文件大小与时间戳基线 diff 为空；未复制库文件到实验目录 |
| 13 | 正式 Token 和配置是否保持不变 | 是；未读取、未修改任何正式凭据/配置；测试代码无凭据引用 |
| 14 | 是否启动正式服务 | 否；进程快照无 Personal Cloud 服务进程 |
| 15 | 是否有任何外部真实 Provider/MCP 调用 | 否；全部为本地 127.0.0.1 模拟目标 |
| 16 | 是否有实验环境之外的文件变动 | 正式项目内仅新增本报告文件（任务书 §10 要求）；业务源码、配置、脚本、数据库、venv 无变动；其余实验文件均在 `/tmp/p4c-stage2-preflight/`；基线证据在 Agent 工作区 `p4c-stage2-baseline/` |
| 17 | 最终结论 | **Conditional Go**（有条件进入正式实施规划；非生产放行；正式实施须等待明确授权） |

> （注：部分内容由豆包 AI 生成）