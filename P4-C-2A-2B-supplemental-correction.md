# P4-C-2A / 2B 补充验收与证据归档报告

**任务编号：** P4-C-2A-2B-Supplemental-Correction
**项目：** Personal Cloud（正式项目根 `/home/user/personal-cloud`，本轮只读）
**报告日期：** 2026-12-24（Asia/Shanghai, UTC+8）
**实验根目录：** `/tmp/p4c-supplemental-correction/`
**归档目录：** `P4-C-supplemental-evidence/`（清单见 `evidence-manifest.json`，校验值见 `checksums/SHA256SUMS`）
**依据前轮报告：**
- `reports/P4-C-2A-dependency-protocol-acceptance.md`
- `reports/P4-C-2B-ssrf-security-acceptance.md`
- `reports/P4-C-2C-database-migration-acceptance.md`
- `reports/P4-C-2A-2C-final-acceptance.md`

> **边界声明：** 本轮属于 P4-C 阶段补充验收与证据完善，**不是正式业务功能开发授权**。所有复测在独立实验目录完成；未修改正式项目源码、配置、数据库、虚拟环境、Token/密钥；未启动正式服务；未接入真实 Provider、第三方 MCP Server 或公网业务目标；未开放公网访问。本轮结论不升级为 Production Ready / Production Approved，也不构成进入 P4-C-2D 的授权。

---

## 1. 执行范围

### 1.1 本轮允许并实际执行的工作

- 只读检查前轮报告与基线快照；
- 在 `/tmp/p4c-supplemental-correction/` 独立目录中修正本地 Mock 测试脚本并重跑必要的本地测试；
- 核对测试预期与实际结果；
- 检查 SSRF 测试开关 `test_loopback` 是否可能进入生产配置（实验副本分析 + 隔离补测）；
- 整理非敏感实验材料并生成 SHA-256 清单；
- 编写本补充验收报告。

### 1.2 本轮未执行（明确排除）

- 未修改正式项目实现、数据库、迁移版本、依赖、配置、Token/密钥；
- 未将未通过或未验证项目标记为通过；
- 未用本地 Mock 结果代替真实第三方互操作测试；
- 未将 Conditional Go 改写为 Production Ready；
- 未执行 P4-C-2D、正式 Provider API Key 存储与调用、正式 MCP 连接、正式工具执行、远程网络访问、Agent 工作流、审批机制正式实现、正式数据库 v2 迁移、正式服务启动或公网发布。

### 1.3 实验环境

| 项 | 值 |
|---|---|
| Python | 3.12.11（`/opt/python3.12/bin/python3`） |
| 依赖 | 标准库；未在实验目录外安装第三方包 |
| 网络边界 | `real_network_access=false`；2A Mock 服务仅绑定 `127.0.0.1` 临时端口；2B 未创建 socket、未执行 DNS、未做 TLS |
| 正式项目 | `/home/user/personal-cloud` 只读；正式 venv `runtime/python-venv` 未改动 |

---

## 2. 正式项目保护检查（只读核验证据）

证据文件：`protection/formal-protection-check.json`（脚本 `protection/check_protection.py`）。核验方法：将当前正式项目状态与前轮基线快照（源码/配置哈希、venv 包清单、数据库文件哈希与表结构、进程快照）逐项比对。

| 保护维度 | 核验结果 | 证据 |
|---|---|---|
| 正式项目业务源码 | **未变化**：变更 0、缺失 0、新增 0（`formal_source.changed / missing / added` 均为空） | `formal-protection-check.json → formal_source` |
| 正式项目配置 | **未变化**：`apps/`、`config/`、`bootstrap/` 下文件哈希与基线一致；未新增配置项 | 同上 |
| 正式数据库 | **未变化**：`ai_center.db`、`file_service.db` 及 `-wal`/`-shm` 的大小、SHA-256 与基线一致；表清单、行数、`schema_version` 未变（`changed=false`） | `formal_database.files`、`formal_database.schema` |
| 正式虚拟环境 | **未变化**：依赖包无新增、无移除、无版本漂移（pip/setuptools/wheel 安装器自身条目已排除出依赖漂移比对） | `formal_venv` |
| Token / 密钥 | **内容未读取、未复制、未修改**；三个 Token 文件仅记录大小（44 字节）、权限 `0o600`、mtime 与 SHA-256，`content_recorded=false` | `secrets` |
| 正式业务服务进程 | **无** Personal Cloud / AI Center / file-service / website / uvicorn 正式服务进程（`formal_processes.count=0`） | `formal_processes` |
| 平台配置（Caddy / Nginx / Supervisor 等） | 本轮未写入；仅做只读目录清单记录，未改动平台服务配置 | `platform_config_readonly_listing` |

**保护核验判定：** `verdict.clean = true`。本轮未对正式项目源码、配置、数据库、venv、密钥、运行服务或平台配置产生可检测的变更。

> 说明：基线快照本身来自前轮验收；本轮脚本重新读取当前文件计算哈希并与基线比对，证据 JSON 中的 `checked_at` 时间戳为本轮采集时刻。

---

## 3. 2A MCP 协议测试结论修正

> 口径：以下复测为本地标准库 Mock 的协议语义验证。前轮原始脚本与原始响应样本位于已不存在的 `/tmp/p4c-stage2-acceptance/2a-dependency/`，本轮确认缺失，原始字节无法复核；结果 JSON 每项 `original_artifact_available=false`。本轮样本是新生成 Mock 证据，不得充当前轮原始证据。本地 Mock 结果不代表真实 SDK 或第三方 MCP Server 行为。

结果文件：`2A/raw-results/a3-corrected-results.json`；样本：`2A/protocol-samples/`；脚本：`2A/tests/`。

### 3.1 汇总

| 测试编号 | 修正后最终状态 | 一句话结论 |
|---|---|---|
| A3-05 重复初始化 | **Fail** | 第二次 initialize 未返回 InitializeResult；原"返回已有 InitializeResult"断言不成立，原 Pass 结论不能维持。 |
| A3-12 未知方法 | **Pass** | 会话层缺 Session ID（-32600）与分发后方法未找到（-32601）已拆分独立测试；仅有效会话样本可评价 -32601。 |
| A3-15 错误通道区分 | **Fail** | 仅凭 `is_error` 不足以区分协议层与工具结果层；原"通道已区分"结论证据不足。 |
| A3-09 重复注册 | **Unverified** | 重复注册语义属实现自定义；Mock 演示覆盖注册行为；原始脚本缺失且未连真实 SDK/服务端，无法定论。 |

### 3.2 A3-05 初始化重复请求 — 最终状态：Fail

| 项 | 内容 |
|---|---|
| 原始预期 | 第二次初始化返回已有 InitializeResult。 |
| 原始实际结果 | HTTP 200，但 `has_result=False`；原报告仍标记 Pass。 |
| 修正后测试方法 | 本地 Mock 会话服务（127.0.0.1 临时端口）四类场景：(a) 全新初始化；(b) 已初始化会话再次发送 initialize；(c) 已初始化会话中的非法状态请求；(d) 会话不存在/已失效请求。逐场景检查 HTTP 状态、JSON-RPC 正文、`result` 成员与 InitializeResult 字段（`protocolVersion` / `capabilities` / `serverInfo`）。 |
| 修正后实际结果 | (a) 200，含 `result` 与 InitializeResult 字段；(b) 200，错误体 `-32600` "Session already initialized; client must not send initialize again"，`has_result=false`、无 InitializeResult；(c) 200，`-32600` Invalid Request；(d) 400，`-32600` Session not found or expired。 |
| 协议依据 | 按初始化握手语义，会话初始化完成后客户端不应再次发送 `initialize`；HTTP 200 且缺少 `result`/InitializeResult，不能满足原断言"返回已有 InitializeResult"。 |
| 最终状态 | **Fail**（判定对象：原断言是否成立；原 Pass 结论不成立）。真实 SDK 与目标服务端在重复 initialize 上的具体返回，仍属真实互通待验证范围。 |
| 证据 | `2A/protocol-samples/A3-05-a…d-*.json`；`2A/raw-results/a3-corrected-results.json → A3-05` |

### 3.3 A3-12 未知方法测试 — 最终状态：Pass

| 项 | 内容 |
|---|---|
| 原始预期 | 返回 JSON-RPC `-32601 Method not found`。 |
| 原始实际结果 | HTTP 400，错误码 `-32600`，正文 "Missing session ID"；请求在到达未知方法处理逻辑前即被拒绝。 |
| 修正后测试方法 | 拆分为两个独立请求：(a) 未知方法且无 Session ID；(b) 同一未知方法携带有效 Session ID。请求结构、Session ID 有无、响应样本分别保存；仅场景 (b) 用于评价 -32601。 |
| 修正后实际结果 | (a) HTTP 400，`-32600` "Missing session ID"，会话层在分发前拒绝；(b) HTTP 200，分发后 `-32601` "Method not found: no/such/method"。 |
| 结论 | 会话层错误（-32600）与方法未找到（-32601）已分开取证；场景 (a) 样本不得作为 method-not-found 通过证据。 |
| 最终状态 | **Pass**。 |
| 证据 | `2A/protocol-samples/A3-12-a-no-session-id-*.json`、`A3-12-b-valid-session-id-*.json` |

### 3.4 A3-15 错误通道区分 — 最终状态：Fail

| 项 | 内容 |
|---|---|
| 原始预期 | 工具执行失败与协议错误属于可区分的独立错误通道。 |
| 原始实际结果 | 工具内部失败 `is_error=True`；协议错误/缺失工具同样出现 `is_error=True`；原报告声称通道已区分。 |
| 修正后测试方法 | 三类（实际四类场景）：(1) 已注册工具内部执行失败；(2) 未注册工具；(3) 畸形 JSON；(4) 合法 JSON 但缺 id/method 的非法请求。记录错误码、顶层 JSON-RPC 成员（`result` vs `error`）、`result.is_error` 标志、失败发生层级。 |
| 修正后实际结果 | (1) 工具内部失败：顶层 `result`，`result.is_error=true`，无顶层 `error` 成员（工具结果通道 / CallToolResult）；(2) 工具不存在：顶层 `error`，`-32601`，无 CallToolResult；(3) 畸形 JSON：`-32700` Parse error；(4) 非法请求形态：`-32600` Invalid Request。 |
| 可区分依据（Mock 内充分） | 顶层成员 `result`（工具结果通道）/ `error`（协议通道）；是否存在 CallToolResult 对象（content 数组、`is_error` 字段）；JSON-RPC 错误码（协议层仅 -32700 / -32600 / -32601）。 |
| 不足依据（Mock 内不充分） | **`is_error` 字段本身**：它只出现在工具结果上，不能据此识别协议层失败；HTTP 状态同样不能分离两类错误（Mock 多数 JSON-RPC 错误返回 200，仅会话层拒绝返回 400）。 |
| 最终状态 | **Fail**：原报告仅凭 `is_error` 即声称通道已区分，证据不足；实现与评审应按顶层 `result/error` 成员与错误码区分通道。 |
| 证据 | `2A/protocol-samples/A3-15-a…d-*.json`；`2A/raw-results/a3-corrected-results.json → A3-15` |

### 3.5 A3-09 重复注册行为 — 最终状态：Unverified

| 项 | 内容 |
|---|---|
| 原始预期（记录不完整） | 同名工具重复注册应被显式处理（拒绝/标记/唯一保留）。 |
| 原始实际结果 | 第二次重复注册未返回错误；注册列表仍只有一个 `shared`。 |
| 修正后测试方法 | 以两份不同定义注册工具 `shared` 两次；检查注册表条目数量、两次定义内容、重复注册后的调用行为；分类为幂等注册、覆盖注册或静默忽略。 |
| 修正后实际结果（Mock） | 注册表保持单条目 `shared`；第二次定义（v2）胜出；调用成功返回 `is_error=false`；Mock 分类为**覆盖注册（overwrite-registration）**，未拒绝重复条目。 |
| Unverified 原因 | 重复同名注册的语义（幂等 / 覆盖 / 静默忽略 / 拒绝）并非 JSON-RPC 或 MCP 基础规范强制规定，属实现自定义；前轮脚本与原始响应字节缺失无法复核；本轮未连接真实 SDK 或第三方 MCP Server，不能确认真实实现采用何种注册规则。 |
| 最终状态 | **Unverified**。需在具备原始脚本、明确 SDK 版本与目标服务端的环境下复测后方可定论。 |
| 证据 | `2A/protocol-samples/A3-09-0…d-*.json`；`2A/raw-results/a3-corrected-results.json → A3-09` |

### 3.6 2A 未覆盖边界（保持 Unverified，不得计为通过）

- 真实第三方 MCP Server 跨实现兼容性；
- 真实旧版 SDK ↔ 新版 SDK 双版本互通（本轮仅消息形态 / Mock 语义）；
- 真实网络 RTT 下的超时、重连、限流与大负载行为；OAuth/Bearer 授权码与 JWT 流程、SSE 断线重连与 Last-Event-ID 恢复、进度通知流式回调、大响应体与分页压测。

---

## 4. 2B SSRF 测试开关生产隔离结果

结果文件：`2B/raw-results/ssrf-isolation-results.json`；来源分析：`2B/configuration/config-analysis.md`；未验证清单：`2B/raw-results/unverified-production.md`。

### 4.1 正式项目只读扫描结论

正式项目 `/home/user/personal-cloud` 源码（`apps/`、`bootstrap/`、`config/`）中**不存在** SSRF 出站网关实现，也不存在 `test_loopback` 开关或 `GatewayConfig` 类；`apps/` 内 `loopback` 字样属于服务本机绑定运行模式（`RUN_MODE="local-loopback"`），与 SSRF 回环豁免开关无关。前轮实验网关代码位于已不存在的 `/tmp/p4c-stage2-acceptance/2b-ssrf/`；本轮在实验副本中重建加载器与分类器仅用于隔离验证，**不代表正式项目已被修复**（正式项目原本即无此实现）。

### 4.2 开关来源与加载顺序（实验副本 `source/config.py`）

| 项 | 结论 |
|---|---|
| 开关定义 | `GatewayConfig.test_loopback`，实验副本 `2B/configuration/config.py`；生产默认 **False** |
| 加载顺序 | 内置默认值（`mode=production`, `test_loopback=False`）→ 配置文件（JSON）→ 环境变量（`P4C_MODE`、`P4C_TEST_LOOPBACK`）→ 启动路径显式参数（`mode`、`test_entry`）；每条来源值与最终生效值记入 `load_trace` |
| 环境变量覆盖 | 变量可参与取值，但不参与豁免授权；生产模式下变量请求豁免被启动校验拒绝 |
| 配置文件覆盖 | 文件值覆盖默认值，优先级低于环境变量；生产模式下同样不能开启豁免 |
| 测试入口 vs 生产入口 | `test_entry` 是启动路径标志，不是配置项；配置文件与环境变量无法把普通启动伪装成测试入口；仅 `mode=test` 且 `test_entry=True` 可开启豁免 |
| 普通配置启用路径 | **不存在**：生产模式下文件、环境变量均无法使 `test_loopback` 生效；策略层再次校验豁免三条件（`mode=="test"` 且 `test_entry is True` 且 `test_loopback is True`） |

### 4.3 隔离补测矩阵（9 项，Pass 9 / Fail 0；`real_network_access=false`）

| 编号 | 场景 | 预期 | 实际结论 | 拒绝阶段 | 状态 |
|---|---|---|---|---|---|
| B3-1 | 测试入口显式开启豁免，目标 127.0.0.1 | 仅测试入口允许 | 放行（豁免限定回环字面量） | — | Pass |
| B3-2 | 生产默认配置，127.0.0.1 / ::1 | 拒绝 Loopback | 两者均拒绝 | classifier | Pass |
| B3-3 | 生产模式 + 环境变量请求豁免 | 启动拒绝 | `ConfigConflictError`，网关拒绝初始化（fail-closed） | startup_validation | Pass |
| B3-4 | 生产模式 + 配置文件请求豁免 | 启动拒绝 | `ConfigConflictError`，拒绝初始化 | startup_validation | Pass |
| B3-5 | 生产模式下文件 / 环境 / 模式矛盾 | 安全失败 | `ConfigConflictError`，fail-closed，拒绝初始化 | startup_validation | Pass |
| B3-6 | 公网样式主机名 `example.test` 与文档段 IP `203.0.113.10` | 按策略分类；不发起真实连接 | 策略拒绝；**可达性 Unverified**（无 DNS、无连接） | policy | Pass（可达性 Unverified） |
| B3-7 | IPv4 Loopback `127.0.0.2`（127.0.0.0/8） | 正式模式拒绝 | 拒绝 | classifier | Pass |
| B3-8 | IPv6 Loopback `::1` | 正式模式拒绝 | 拒绝 | classifier | Pass |
| B3-9 | IPv4-mapped IPv6 `::ffff:127.0.0.1` | 拒绝并解码内嵌 IPv4 | 拒绝；内嵌解码为 `127.0.0.1` | classifier | Pass |

### 4.4 生产隔离结论

**生产模式下 `test_loopback` 被代码强制关闭；配置文件或环境变量请求开启豁免即在启动阶段 fail-closed 拒绝初始化网关；不存在普通配置可在生产启用回环豁免的路径。** 隔离由启动校验与策略层双重强制，不依赖开发者自觉。

> 限制：以上结论基于实验副本的配置加载器与标准库 IP 分类器；未接入真实网络、真实 DNS、真实 TLS 与真实 socket。实验副本的隔离设计须在正式网关实现落地后于对应环境复核。

### 4.5 生产网络未验证事项（9 项，本地 Mock 不得标记为生产通过）

1. 真实公网 DNS 解析器；
2. DNS 超时与并发限制；
3. DNS TTL 与缓存一致性（含重绑定记录变更）；
4. 真实公网 HTTPS 证书链验证；
5. 证书轮换；
6. 真实公网连接对端 IP 一致性（TOCTOU / 重定向复验）；
7. 并发压力下的连接行为（连接复用隔离、配额限流、超时取消传播、资源泄漏）；
8. HTTP/2（多路复用、`:authority`/SNI 一致性、帧级异常输入）；
9. 代理环境（代理鉴权、绕过规则、Host/SNI/对端 IP 核验、代理变量被篡改时的隔离）。

明细与 Mock 覆盖/未覆盖边界见 `2B/raw-results/unverified-production.md`。

---

## 5. 证据归档结果

### 5.1 归档位置与校验

- 归档根目录：`P4-C-supplemental-evidence/`
- 文件清单（路径、字节数、SHA-256、来源、脱敏标记、原始材料可用性）：`evidence-manifest.json`
- 校验汇总：`checksums/SHA256SUMS`
- 敏感扫描：规则覆盖私钥、Bearer Token、Authorization 头、凭据赋值；扫描结果 `evidence-manifest.json → secret_scan.clean = true`。

### 5.2 前轮原始材料可用性记录

| 归档类别 | 前轮原始路径（已不存在） | 本轮状态 |
|---|---|---|
| 2A 测试脚本 | `/tmp/p4c-stage2-acceptance/2a-dependency/tests/` | 缺失；`2A/tests/` 为本轮新生成脚本 |
| 2A 原始 JSON 结果 | `2a-dependency/tests/mcp-compat-results.json` | 缺失；`2A/raw-results/` 为本轮新结果 |
| 2A 协议请求/响应样本 | `2a-dependency/tests/` 原始样本 | 缺失；`2A/protocol-samples/` 为本轮新 Mock 样本 |
| 2B SSRF 测试脚本 | `/tmp/p4c-stage2-acceptance/2b-ssrf/tests/` | 缺失；`2B/tests/` 为本轮新脚本 |
| 2B 测试矩阵与原始 JSON | `2b-ssrf/results/ssrf-test-results.json` | 缺失；`2B/raw-results/` 为本轮新矩阵 |
| DNS Mock 测试记录 | `2b-ssrf/results/` DNS 记录 | 缺失（`2B/dns/MISSING.md`） |
| Socket 对端验证记录 | `2b-ssrf/results/` peer 核验记录 | 缺失（`2B/socket/MISSING.md`） |
| 依赖锁定文件 | `2a-dependency/requirements-lock.txt` | 缺失（`2A/dependency-lock/MISSING.md`） |
| SBOM | `2a-dependency/sbom.json` | 缺失（`2A/sbom/MISSING.md`） |
| License 清单 | `2a-dependency/licenses/license-inventory.md` | 缺失（`2A/licenses/MISSING.md`） |
| 测试环境说明 | 前轮实验目录环境记录 | 未作为原始证据重建；本轮环境声明见 §1.3 与各结果 JSON `meta` / `environment` 字段 |

缺失材料未被伪造或以新文件冒充原始证据。

### 5.3 归档文件与 GitHub 路径

每个文件的相对归档路径与 SHA-256 以 `evidence-manifest.json` 为准；提交到 GitHub 仓库 `https://github.com/w3621888-prog/gpt` 后，文件 URL 为 `https://github.com/w3621888-prog/gpt/<default-branch>/P4-C-supplemental-evidence/<path>`。提交 commit 哈希与实际文件链接见 §7 与最终交付说明（若推送受阻，记录失败原因与本地证据位置）。

---

## 6. 未验证事项汇总（不得在本轮计为通过）

**协议 / 互操作（2A）**
- 真实第三方 MCP Server 跨实现互通；真实 SDK 双版本互通；授权流程、断线重连、流式回调、压测。

**生产网络 / 出站安全（2B）**
- 真实公网 DNS 解析器、DNS 超时与并发、TTL 与缓存一致性；公网 TLS 证书链与轮换；连接对端 IP 一致性；并发压力连接行为；HTTP/2；代理环境。

**供应链（沿用前轮未验证项）**
- wheel 数字签名 / Sigstore 链核验；GitHub 仓库活跃度指标；3.12 之外 Python 版本运行表现。

---

## 7. 最终判定

### 7.1 分项状态

| 范围 | 状态 | 说明 |
|---|---|---|
| 2A A3-05 重复初始化 | **Fail** | 原断言不成立；原 Pass 结论撤销 |
| 2A A3-12 未知方法拆分测试 | **Pass** | 会话层错误与 -32601 已分离取证 |
| 2A A3-15 错误通道区分 | **Fail** | 原"已区分"证据不足；须按顶层 `result/error` 与错误码区分 |
| 2A A3-09 重复注册 | **Unverified** | 实现自定义语义；原始证据缺失；待真实环境复测 |
| 2B 测试开关生产隔离（Mock 层） | **Pass**（9/9） | 生产模式强制关闭豁免；冲突 fail-closed；策略层二次校验 |
| 2B 生产网络条件 | **Unverified**（9 项） | Mock 策略正确不等于生产链路安全 |
| 正式项目保护 | **未变化**（clean=true） | 源码/配置/数据库/venv/密钥/服务/平台配置无可检测变更 |

### 7.2 整体判定：**No-Go（不具备进入 P4-C-2D / 正式实施的条件）**

理由：

1. 2A 两项协议用例（A3-05、A3-15）原 Pass 结论经复测不成立，一项（A3-09）Unverified；协议错误通道与重复注册语义尚不能在真实 SDK / 服务端环境确认。
2. 2B 隔离结论仅覆盖实验副本的配置与分类逻辑；真实 DNS、TLS、对端 IP 一致性、并发、HTTP/2、代理等生产环节仍未验证。
3. 前轮 Conditional Go 的前提条件（接入具体 Server 前隔离复跑协议矩阵、发布流水线签名/SBOM 校验、正式网关独立实现授权与 SSRF 防护等）尚未在正式实施中闭环。

**状态口径约束：** 本报告仅使用 Pass / Fail / Unverified / Conditional Go / No-Go；未使用 Production Ready 或 Production Approved。测试通过不等于生产安全；实验环境通过不等于正式项目已修复；报告归档不等于下一阶段获得授权。本轮不授权 P4-C-2D、正式 Provider API Key 存储与调用、正式 MCP 连接、正式工具执行、远程网络访问、Agent 工作流执行、审批机制正式实现、正式数据库 v2 迁移、正式服务启动或公网发布。

### 7.3 GitHub 提交状态

- 仓库 `https://github.com/w3621888-prog/gpt`，分支 `main`；本地 commit（父提交 `b701725`，哈希以克隆目录 `git rev-parse HEAD` 为准），59 个新增文件、0 修改、0 删除。
- **推送未成功**：环境无写入凭据（`GITHUB_TOKEN` 为空、无 credential helper、匿名只读克隆），`git push origin main` 退出码 128（`could not read Username`）；未重试、未绕过权限。
- 明细见 `protection/github-push-record.md`；在凭据可用并完成推送前，远程文件链接不可访问，本地 commit 不得表述为已发布。

> （注：部分内容由豆包 AI 生成）