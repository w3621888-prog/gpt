# P4-C-2A 至 P4-C-2C · 补充验收综合最终报告

**项目：** Personal Cloud
**项目根目录：** `/home/user/personal-cloud`
**GitHub 仓库：** `https://github.com/w3621888-prog/gpt`
**阶段：** P4-C 第二阶段补充验收（2A 依赖与协议定型 / 2B SSRF 专项补测 / 2C 数据库 v2 隔离迁移演练）
**报告日期：** 2026-12-24（Asia/Shanghai，UTC+8）
**隔离实验根目录：** `/tmp/p4c-stage2-acceptance/`（本轮结束保留，未自动删除）
**基线快照目录：** `/home/user/.doubao/agent_mode/workspace/p4c-acceptance-baseline/`

> **边界声明：** 本轮为隔离实验验收，不增加业务功能。未修改 P1、P2、P3、P4-A、P4-B 及 AI Center 正式源码；未修改正式数据库、正式 venv、正式 Token/API Key/密钥配置；未执行正式数据库迁移；未安装正式项目依赖；未启动正式 AI Center 或其他正式业务服务；未修改平台 Supervisor、Caddy、Nginx 与系统服务配置；未开放新的公网监听端口；未调用真实 Provider API；未连接真实第三方 MCP Server；未探测云平台内网或元数据服务；未删除原有文件、数据库或实验记录。未实测项目一律标注「未验证」，未写成通过。

---

## 1. 验收背景

本轮对应任务书 P4-C-2A、P4-C-2B、P4-C-2C 三个独立验收模块，目标是验证前置设计在进入正式开发前是否可靠：

- **2A**：依赖与 MCP 协议最终定型——重新核实候选依赖（不沿用前轮结论），锁定版本、生成锁文件与 SBOM、许可证清单，并复核 MCP 协议兼容性边界场景。
- **2B**：HTTP 出站网关及 SSRF 安全专项补测——修补前轮遗留的连接池隔离、IPv6 真实 Socket、多跳重定向、响应处理、DNS-连接一致性、代理环境缺口。
- **2C**：数据库 v2 隔离迁移演练——在独立 SQLite 测试数据库上完成 fixture 生成、迁移前检查、正常迁移、故障注入、备份恢复、回滚边界与容量并发观察。

综合验收须回答任务书 §1 的五个问题：MCP SDK 与 HTTP 客户端能否定型；协议兼容性证据是否充分；SSRF 防御是否可靠；数据库 v2 能否安全迁移、恢复与回滚；当前架构是否具备进入 P4-C-2D Tool Gateway 开发的条件。

### 1.1 前序输入（正式项目只读引用）

| 文档 | 位置 |
|---|---|
| `P4-C-architecture-design.md` | `reports/`（v2 表组与模块职责） |
| `P4-C-security-review.md` | `reports/`（SSRF 与信任边界设计） |
| `P4-C-supplemental-review.md` | `reports/`（单向外键、审批/审计状态机、并发与 MCP/SSRF 补充审查） |
| `P4-C-stage2-preflight-final-spec.md` | `reports/`（前轮前置验证结论与遗留缺口清单） |
| `P4-C-dependency-review.md` | `reports/`（依赖原始评估，本轮不直接采信其版本结论） |

---

## 2. 实验环境

| 项 | 值 | 证据 |
|---|---|---|
| 操作系统 | Linux 容器 | 环境基线 |
| Python | 3.12.11（`/opt/python3.12/bin/python3`，pip 25.0.1） | 各模块独立 venv 实测 `sys.version` |
| 实验根目录 | `/tmp/p4c-stage2-acceptance/`（`2a-dependency/`、`2b-ssrf/`、`2c-database/`、`reports/`） | 目录结构快照 |
| 模块独立 venv | `2a-dependency/venv`、`2b-ssrf/venv`；2C 仅使用标准库 `sqlite3`，未引入第三方依赖 | 各模块 `venv/` 与 results JSON |
| 正式 venv | `/home/user/personal-cloud/runtime/python-venv`（本轮未安装/升级/卸载任何包） | 基线回归 diff 为空 |
| 本地模拟目标 | 仅 `127.0.0.1` 与 `::1` 回环地址；无真实内网、公网或元数据访问 | 2B `environment.real_network_access=false` |
| IPv6 | `socket.has_ipv6=True`，`::1` 可绑定；IPv6 路径在 B2 组真实 AF_INET6 Socket 验证 | 2B 结果 JSON B2-1…B2-8 |

### 2.1 隔离目录结构

```
/tmp/p4c-stage2-acceptance/
├── 2a-dependency/          # venv/ packages/ metadata/ licenses/ tests/
├── 2b-ssrf/                # venv/ source/ fixtures/ certificates/ tests/ results/
├── 2c-database/            # source/ fixtures/ databases/ backups/ migrations/ results/
└── reports/                # acceptance-summary.json（机器可读汇总）
```

---

## 3. 隔离边界

### 3.1 红线执行结果（基线回归复核）

基线快照在实验开始前采集：正式源码/脚本/配置哈希、正式 venv 包清单与文件数、正式 SQLite 库文件哈希与元数据、进程快照、reports 目录清单。结束后由 `p4c-acceptance-baseline/regression-check.py` 只读复核。

| 约束 | 复核结果 |
|---|---|
| 正式源码 / bootstrap / config / backups 文件 | 变更 0、缺失 0、新增 0（哈希 diff 为空） |
| 正式 venv 包清单（pip freeze + site-packages 名称） | 无新增、无移除；无安装/升级/卸载行为 |
| 正式数据库 `ai_center.db` / `file_service.db` 及 `-wal` / `-shm` | 文件大小、mtime、SHA-256、表清单、行数、`schema_version` 全部与基线一致（未变更） |
| 正式 Token / API Key / 密钥配置 | 未读取、未复制、未修改；测试代码无凭据引用 |
| 正式业务进程 | 进程快照中无 Personal Cloud / AI Center 服务进程；本轮测试进程结束后无残留监听 |
| 实验数据 | 全部虚构；未复制正式数据库文件；测试服务仅绑定回环地址 |
| 既有实验目录与文件 | 未删除；前轮 `/tmp/p4c-stage2-preflight/` 保留只读参考，其结果未被引用为本轮证据 |

### 3.2 正式项目内本轮新增文件（任务书 §8 明确要求写入 `reports/`）

- `reports/P4-C-2A-dependency-protocol-acceptance.md`
- `reports/P4-C-2B-ssrf-security-acceptance.md`
- `reports/P4-C-2C-database-migration-acceptance.md`
- `reports/P4-C-2A-2C-final-acceptance.md`（本报告）

除上述四份 Markdown 外，正式项目内无其他新增、修改或删除文件。

---

## 4. 实际依赖版本（2A 锁定结果）

### 4.1 直接依赖定型

| 组件 | 锁定版本 | 许可证 | Python 约束 | 来源 | 3.12 兼容 |
|---|---|---|---|---|---|
| MCP SDK `mcp` | 2.4.1 | MIT | Requires-Python >=3.11 | PyPI 官方 + files.pythonhosted.org wheel（SHA-256 记录于锁文件） | 实测导入、实例化、本地握手通过 |
| 类型模型 `mcp-types` | 2.4.1 | MIT | Requires-Python >=3.11 | 同上，与 mcp 同版本发布 | 实测导入通过 |
| HTTP 客户端 `httpx`（经典） | 0.29.0 | BSD-3-Clause | Requires-Python >=3.10 | 同上 | 实测实例化通过 |

### 4.2 锁定与产物要点

- **锁文件：** `2a-dependency/requirements-lock.txt`——精确版本 + wheel SHA-256 + 来源 URL；可复现安装。
- **依赖报告：** `2a-dependency/dependency-report.json`——直接/间接依赖树、版本、约束来源、许可证、来源、哈希、冲突检查、运行探针结论。
- **SBOM：** `2a-dependency/sbom.json`——CycloneDX 1.5 JSON，31 个组件，组件哈希与 wheel 一致；本轮未使用专用 SBOM 生成工具，结构由 pip 元数据手工生成，原因已在 2A 报告 §4.4 记录（未为此向正式环境安装工具）。
- **许可证清单：** `2a-dependency/licenses/license-inventory.md`——逐包 SPDX、署名义务、copyleft 风险；集合内不存在 GPL / AGPL / LGPL 强 copyleft；`certifi` MPL-2.0 为文件级 copyleft，不传染主程序；`cryptography` Apache-2.0 OR BSD-3-Clause 双许可。
- **冲突检查：** 与正式 venv 共享的 13 个包版本全部一致，冲突 0；SDK 内部传输使用 `httpx2` / `httpcore2`，与业务出站网关使用的经典 `httpx 0.29.0` / `httpcore 1.0.9` 为两套独立栈，业务层不外露 SDK 内部传输细节。
- **安全公告（OSV API 快照）：** `mcp 2.4.1`、`mcp-types 2.4.1`、`httpx 0.29.0` 当前版本无未修复影响公告；历史记录与修复边界见 `metadata/osv/*.json`。
- **供应链核实：** 包名、发布者、项目 URL 与 PyPI 元数据一致；未发现仿冒或非官方镜像。wheel 数字签名 / Sigstore 链核验本轮未执行（见 §10 未验证项 U4）。

### 4.3 升级与锁文件策略（2A §9 结论）

精确版本锁定 + wheel 哈希；补丁/小版本升级先在隔离 venv 复跑协议矩阵与依赖检查，主版本升级须评审 API 变更；不跟随 floating `latest`；升级窗口复跑 OSV。尚未在独立环境验证的版本不得写入最终锁定结论。

---

## 5. MCP 协议测试结果（2A）

### 5.1 汇总（统计来自 `tests/mcp-compat-results.json`，非估算）

| 指标 | 值 |
|---|---:|
| 测试总数 | 15 |
| 通过 | 15 |
| 失败 | 0 |
| 未验证 | 0 |

### 5.2 覆盖场景（A3-01 … A3-15）

协议版本协商、无效 Session ID、过期 Session、重复初始化、多并发 Session、服务端重启后 Session 行为、工具 Schema 变化、工具名称重复、不合法工具返回值、结构不完整 JSON-RPC、不支持的协议能力、非预期 Content-Type、请求中断后状态、工具执行失败与协议错误区分；SDK 版本差异兼容以手工构造 JSON-RPC 消息形态模拟（本机仅安装单一版本 SDK）。

### 5.3 关键通道区分（实测可区分）

- **工具执行失败：** 工具内部异常走结果通道（`CallToolResult.is_error=True`）。
- **协议错误：** JSON-RPC 校验 / 方法不存在等表现为 `JSONRPCError` / 4xx 错误响应。
- **传输错误：** 连接关闭、超时类异常与工具结果通道分离。

### 5.4 兼容性证据边界

A3-01、A3-08、A3-10 为消息形态/模型校验模拟；真实双 SDK 版本安装互通、真实第三方 MCP Server 跨实现兼容未在本机验证（§10）。本地 Streamable HTTP 握手、并发会话、重启后会话在 3.12.11 实测通过。

---

## 6. SSRF 专项测试结果（2B）

### 6.1 汇总（统计来自 `results/ssrf-test-results.json`）

| 分组 | 通过 | 失败 | 未验证 | 小计 |
|---|---:|---:|---:|---:|
| B1 连接池隔离（真实本地 Socket） | 7 | 0 | 0 | 7 |
| B2 IPv6 真实 Socket | 8 | 0 | 0 | 8 |
| B3 多跳重定向 | 10 | 0 | 0 | 10 |
| B4 响应处理安全 | 11 | 0 | 1 | 12 |
| B5 DNS 与实际连接一致性 | 9 | 0 | 0 | 9 |
| B6 代理环境 | 4 | 0 | 1 | 5 |
| **合计** | **49** | **0** | **2** | **51** |

### 6.2 核心防护闭环（本地真实 Socket 证据）

| 防护环节 | 证据编号 | 结论 |
|---|---|---|
| IP 分类（回环/私有/链路本地/保留/v4-mapped/文档段/IPv6 危险段） | B1 前置、B2-1、B5-2 | 拒绝类地址在建连前拦截 |
| 固定 IP 连接、建连阶段不再二次解析域名 | B5-3、B5-8 | lookup_count==1；rebinding 切换私有地址被拒 |
| Host 头保留原始域名 | B5-4、B2-3 | Host 不等于 IP 字面量 |
| SNI 使用原始域名 | B5-5、B2-4 | SNI 绑定 VerifiedTarget.host |
| TLS 证书链与主机名校验 | B5-6、B2-4 | 正确 CA 握手成功；错误 CA 拒绝 |
| 实际 peer IP 核验（`getpeername()` 规范化比对） | B5-7、B2-5 | peer 与预先验证 IP 不一致即关闭 |
| 连接池安全键隔离（scheme/verified IP/端口/SNI/TLS 身份/认证上下文） | B1-1…B1-7、B5-9 | 异目标不复用旧连接；复用前逐字段重比对 |
| 重定向逐跳完整复验（URL/DNS/IP/端口/TLS） | B3-1…B3-10 | 跨域名、跨端口、循环、超限、相对 URL、协议降级、userinfo 全部覆盖 |
| 解压后实际字节体积限制；压缩炸弹拦截 | B4-3、B4-6、B4-7、B4-12 | 限制作用于解压后数据；伪造 Content-Length 不能绕过 |
| 代理环境变量不被读取；无代理接入字段 | B6-1…B6-4 | 大写/小写变量均不影响直连；`used_proxy=False` |
| IPv4-mapped IPv6 解码内嵌 IPv4 后按 IPv4 规则拒绝 | B2-6 | v4_mapped 类别识别并解码 |

### 6.3 MVP 取舍记录

- **连接池：** MVP 默认关闭池化（每请求一条新连接，结束即关闭）；`IsolatedPool` 可选严格隔离实现仅用于 B1 证据。生产若启用池化，须在并发负载下复跑 B1 矩阵。
- **HTTP/2：** 连接层仅实现 HTTP/1.1，未做 ALPN h2 协商；h2 路径在补测完成前保持禁用（B4-8，未验证）。
- **代理：** MVP 直连，不连接任何代理；显式代理信任模型未实现（B6-5，未验证）。

### 6.4 测试矩阵字段

每条用例记录：编号、目的、代码位置、条件、预期结果、实际结果、结论、证据、绕过风险、日志引用（`results/ssrf-test-results.json`，字段见 JSON `cases[*]`）。原始分组日志存 `results/logs/B1…B6.log`。

---

## 7. 数据库迁移结果（2C）

### 7.1 汇总（统计来自 `results/test-summary.json`）

| 指标 | 值 |
|---|---:|
| 测试总数 | 43 |
| 通过 | 43 |
| 失败 | 0 |

### 7.2 Fixture 覆盖（C1，虚构数据）

隔离初始库 `databases/v1-fixture.db` 覆盖：3 个 MCP Server、4 个 Tool、5 个 Tool Version、3 个 Agent、4 条细粒度授权、6 条审批、6 条 Tool Call、4 条 Tool Step；调用状态覆盖 `succeeded`、`failed`、`outcome_uncertain`、`denied`、`waiting_approval`、`rate_limited`；审批状态覆盖 `approved`、`consumed`、`expired`、`rejected`、`canceled`、`requested`。外键、唯一约束、索引、`schema_hash` / `params_hash` / 指纹字段按 v2 设计落地。

### 7.3 迁移前检查（C2）与正常迁移（C3）

| 校验项 | 迁移前 | 迁移后 |
|---|---|---|
| `PRAGMA integrity_check` | `ok` | `ok` |
| `PRAGMA foreign_key_check` | 0 条违规 | 0 条违规 |
| Schema Version | 1 | 2 |
| 业务行数与表哈希 | 基线快照 | 全部保留，对比一致 |
| 第二次执行迁移 | — | 幂等无副作用（`already_applied=true`，无重复对象） |
| v1 表 / v2 表 | v1 表齐全 | v1、v2 表均齐全 |

单向外键方向：`tool_call_records.approval_id → approval_requests`；`approval_requests.call_id` 为普通元数据列、无反向外键，无循环依赖；历史主表（审批、调用记录、审计）不设置级联删除。

### 7.4 故障注入结果（C4，10 类，独立副本数据库）

| # | 故障场景 | 中断点 | 最终 Schema Version | 数据完整 | 可重新执行 | 是否需备份恢复 |
|---:|---|---|---|---|---|---|
| 1 | 迁移前备份失败 | 迁移 DDL 之前 | v1 | 是 | 是（修复备份目标后） | 否 |
| 2 | 迁移开始前进程退出 | 事务开始前 | v1 | 是 | 是 | 否 |
| 3 | 创建部分表后进程退出 | 部分 DDL 后 | v1 | 是 | 是 | 否 |
| 4 | 数据写入过程中异常 | 数据映射阶段 | v1 | 是 | 是 | 否 |
| 5 | 索引创建失败 | 索引阶段 | v1 | 是 | 是 | 否 |
| 6 | 外键约束失败 | 数据映射 FK 强制阶段 | v1 | 是 | 是（修复映射后） | 否 |
| 7 | 磁盘空间不足模拟 | 写入提交阶段 | v1 | 是 | 是 | 否 |
| 8 | 数据库锁定 | 持写锁竞争阶段 | v1 | 是 | 是 | 否 |
| 9 | 重复执行迁移 | 迁移守卫阶段 | v2 | 是 | 幂等 no-op | 否 |
| 10 | 版本号更新失败（迁移完成后） | 事务最后版本号语句 | v1 | 是 | 是 | 否 |

10 个案例故障后完整性检查均为 `ok`、外键无违规；未提交阶段失败由事务 ROLLBACK 撤销，无需备份恢复即可重跑。逐条注入方式、中断点与最终状态见 `results/fault-injection-results.json`。

### 7.5 容量与并发观察（C7，MVP 单 Worker 前提）

- 4 线程有限并发写入在 `busy_timeout` 内完成，无未解决锁错误；显式持写锁时竞争者在 busy_timeout（1.5 s）后收到 `database is locked`。
- WAL 增长、备份期间写入、长事务与磁盘不足模拟行为已记录于 `results/capacity-concurrency-results.json`；未模拟多 Worker / 多进程部署。

---

## 8. 备份恢复结果（2C · C5）

| 校验项 | 结果 |
|---|---|
| SQLite Backup API（`connection.backup()`）备份 | 通过；备份文件可干净打开 |
| WAL 模式下备份 | 通过；备份源库处于 `journal_mode=WAL` |
| 备份文件完整性 | 通过 |
| 恢复后 `integrity_check` | `ok` |
| 恢复后 `foreign_key_check` | 0 违规 |
| 恢复后记录数量 | 与源库匹配 |
| 恢复后关键数据表哈希 | 匹配 |
| 恢复后 Schema Version | 一致 |
| 重复恢复行为 | 第二次恢复未损坏数据，校验同样通过 |

裸拷贝正在使用的主文件仅作为对照记录（`backups/raw-copy-contrast.db`），不作为唯一备份方式；生产备份以 Backup API 链路为准。结果见 `results/backup-restore-results.json`。

### 8.1 回滚边界（C6，不得宣称无条件降级）

- **可事务回滚：** 迁移事务内未提交的 DDL、数据写入、索引创建、版本号更新语句；失败时整体 ROLLBACK，不留半应用 Schema。
- **必须备份恢复：** 迁移已提交（版本号升至 2）之后发现问题；此时不能依赖事务自动降级，只能用预迁移快照备份恢复。
- 本轮 10 个故障案例均属未提交阶段失败；正常迁移提交后的回退路径为备份恢复，结论见 `results/rollback-analysis.json`。

---

## 9. 未通过项目

| 模块 | 未通过项 | 说明 |
|---|---|---|
| 2A | 无 | 15/15 通过；无未解决协议失败用例 |
| 2B | 无失败用例 | 49 通过、0 失败；2 项为设计性未验证（不计入失败） |
| 2C | 无 | 43/43 通过；无完整性、外键、恢复类失败 |

未出现任务书 §9 列出的阻断性情形：实际连接 IP 可核验；Host/SNI 与目标域名一致；连接池未发现绕过目标验证的路径；重定向逐跳复验；代理环境不可绕过；解压后体积限制有效；IPv6 关键路径无未解释缺口；迁移可可靠恢复。

---

## 10. 未验证项目（不得视为通过）

### 10.1 2A 依赖与协议

| 编号 | 未验证项 | 原因 | 关闭条件 |
|---|---|---|---|
| U1 | GitHub 仓库活跃度（star / issue / commit 计数） | GitHub API 403 限流 | 上线流水线补充仓库元数据采集 |
| U2 | 真实旧版 SDK ↔ 新版 SDK 双版本安装互通 | 本机仅安装单一版本；以消息形态模拟 | 接入目标版本前在隔离环境双版本实测 |
| U3 | 真实第三方 MCP Server 跨实现兼容性 | 隔离红线禁止真实第三方连接 | 接入具体 Server 前对其复跑 A3 矩阵 |
| U4 | wheel 数字签名 / Sigstore 链核验 | 本轮未执行签名校验 | 发布流水线增加签名与哈希校验环节 |
| U5 | Python 3.12 之外版本运行表现 | 目标运行时为 3.12.11 | 若运行时变更，在对应版本隔离复测 |
| U6 | 生产网络条件下的超时、重连、限流与大负载行为 | 本地回环环境无真实 RTT 与负载 | 预发环境压测标定 |

### 10.2 2B SSRF 网关

| 编号 | 未验证项 | 原因 | 部署限制 / 关闭条件 |
|---|---|---|---|
| B4-8 | HTTP/2 协商、多路复用并发、帧体积与响应体限制 | 实验 venv 未安装 h2；MVP 仅 HTTP/1.1 | 补测 h2 传输路径前，网关保持 HTTP/1.1 |
| B6-5 | 显式代理信任模型与代理目标一致性校验 | 隔离验收不启用真实代理；MVP 直连 | 代理受控登记、目标白名单二次校验、路径审计实现并通过测试前，不得接入第三方代理 |
| B-other-1 | 真实公网目标端到端 TLS（证书链、轮换、OCSP/CRL） | 红线禁止真实互联网访问 | 预发环境对真实登记目标完成链路 TLS 验证后再开放出站 |
| B-other-2 | 生产异步解析器（DNS 超时、并发上限、失败回退、短 TTL 缓存与主动失效） | `MockResolver` 为同步内存实现 | 接入受控解析器并记录解析耗时与结果到审计 |
| B-other-3 | 连接池高并发压力下的生命周期、超时回收、异常连接剔除 | B1 为单请求顺序证据 | 生产启用池化前并发复跑 B1 矩阵 |
| B-other-4 | DNS 缓存 TTL 与一致性策略 | 本轮未实现域名→IP 缓存 | 生产采用短 TTL 缓存并在记录变化后失效，不永久豁免 IP 类别检查 |
| B-other-5 | 真实负载、崩溃恢复与并发崩溃注入 | 不在本轮验收范围 | 列入 2F 集成压测与崩溃恢复演练 |

### 10.3 2C 数据库迁移

| 编号 | 未验证项 | 原因 | 关闭条件 |
|---|---|---|---|
| D-1 | 多 Worker / 多进程部署下写锁竞争与分布式协调 | MVP 单 Worker 前提 | 多 Worker 部署前补充并发与崩溃恢复演练 |
| D-2 | 生产规模数据量下查询性能、索引选择性与归档策略 | 结论基于小规模虚构数据集 | 生产规模数据集压测 |
| D-3 | 生产备份节奏、WAL 归档周期与备份保留期 | 仅验证单次 Backup API 链路 | 运维备份策略落地并纳入验收 |
| D-4 | 真实磁盘满（文件系统配额）场景 | SQLITE_FULL 为事务内模拟抛出 | 预发环境文件系统配额场景复核 |
| D-5 | v2 表在真实应用网关下的状态机守卫（非法状态跳转拒绝） | 本轮聚焦结构、约束、迁移与恢复 | 2D/2E 运行时状态守卫测试覆盖 |

---

## 11. 风险等级

| # | 风险 | 等级 | 缓解 / 归属阶段 |
|---:|---|---|---|
| R1 | SDK 主版本 API 变更导致适配失效 | 中 | 锁定主版本；升级前隔离复跑 A3 矩阵；业务层不依赖内部传输细节（2A 已定型，2D 封装时遵守） |
| R2 | 连接池复用跨目标携带旧放行结论 | 中 | 安全键隔离 + 复用前重比对；MVP 默认无池化；并发池化压测列入生产前置条件（2B） |
| R3 | DNS rebinding / 解析结果漂移 | 中 | 连接前单次解析全量分类；固定 verified_ip 建连；peer 核验闭环；受控短 TTL 缓存（2B） |
| R4 | SQLite 多 Worker 写锁与崩溃恢复未压测 | 中 | MVP 单 Worker；条件 UPDATE 推进状态；多 Worker 前补并发与崩溃演练（2C/2D） |
| R5 | 工具结果被当作指令或权限依据（提示注入传导） | 高 | 输出不可信边界；结果不进入授权/审批状态判断；脱敏与限制前置（2E/2F，设计已定稿） |
| R6 | 审批快照或参数明文进入日志/审计导致凭据泄露 | 高 | 递归脱敏前置；哈希与摘要分离；敏感字段不落正文（2E/2F） |
| R7 | 不确定状态被自动重试导致重复副作用 | 高 | `outcome_uncertain` 禁止自动重试；对账复核后人工确认（2E 运行时落实，2C 已验证状态可落库） |
| R8 | 上线前未复跑依赖漏洞扫描与哈希/签名校验 | 中 | 发布窗口复跑 OSV；wheel 哈希归档；可选签名核验（2A 准入条件） |
| R9 | 本地 mock 通过但真实 Server 行为不一致 | 中 | 接入目标 Server 前复跑协议矩阵；不自研生产客户端替代 SDK（2A） |
| R10 | HTTP/2 或未评审代理引入未验证出站路径 | 中 | 补测前保持禁用；代理信任模型独立评审（2B §10） |
| R11 | 迁移提交后 Schema 无法自动降级 | 中 | 版本化迁移脚本；上线前 Backup API 快照并校验；提交后回退以备份恢复为准（2C） |
| R12 | 生产解析器 / 备份节奏 / 规模容量未在真实环境标定 | 低-中 | 分别由 2B 解析器替换、2C 运维备份策略、2F 压测闭环 |

---

## 12. 跨模块综合复核（任务书 §7）

| # | 复核项 | 结论 | 证据 / 依据 |
|---:|---|---|---|
| 1 | MCP SDK 与 HTTP 客户端是否存在版本冲突 | **无冲突** | 2A 冲突检查：共享包版本与正式 venv 全部一致；SDK 内部 `httpx2/httpcore2` 与经典 `httpx 0.29.0/httpcore 1.0.9` 栈分离 |
| 2 | HTTP 客户端能否满足 MCP Streamable HTTP 需求 | **本地满足，真实互通待验** | 2A 本地 Streamable HTTP 握手、会话、工具发现与调用实测通过；SDK 自行管理内部传输；经典 httpx 承担业务出站网关；第三方 Server 互通属 U3 |
| 3 | 安全连接方案能否集成到未来 Tool Gateway | **可集成（带条件）** | 2B 网关模块按 policy / classify / resolver / connection / response / gateway 分层，解析器接口可替换；MVP 无池化；接入条件见 2B §10 七项 |
| 4 | 数据库结构能否承载实际 MCP 工具调用 | **可以（结构层面）** | 2C fixture 覆盖 Server / Tool / Version / Agent / 授权 / 审批 / 调用 / 步骤全关系；单向 FK、唯一约束、索引、哈希字段落地；运行时状态守卫属 D-5 |
| 5 | 审批状态能否与数据库事务一致 | **结构与事务边界满足；并发消费正确性待运行时测试** | 单向 FK 与事务边界在 2C 验证；审批原子消费（条件 UPDATE、防重放）属 2E 运行时测试范围 |
| 6 | 审计状态能否正确记录不确定结果 | **可以落库；强制规则运行时落实** | fixture 含 `outcome_uncertain` 调用记录；不确定不自动重试为设计规则，运行时执行属 2E |
| 7 | 所有资源限制能否由后端执行 | **响应侧已实测；请求/参数/并发侧属 2D/2E 实现测试** | 2B 实测解压后体积、Content-Type 白名单、连接/读取超时；请求体 64 KB、参数 32 KB、JSON 深度、并发槽位等后端限制为规格定稿（spec §12），实现后须由 2D/2E 测试覆盖 |
| 8 | 所有安全边界是否具有可测试的验收条件 | **具备** | 2B 每条边界对应矩阵用例与通过/拒绝证据；2A 协议用例；2C 迁移/恢复/故障用例；未验证项均有明确关闭条件 |

**架构矛盾检查：** 未发现模块间不可调和的矛盾。需要在 2D 实施前对齐的接口边界：出站网关接口（解析器可替换、安全目标对象含 host/verified_ip/port/SNI/TLS 身份）、数据库迁移版本守卫、审批消费与调用记录的事务时序、审计追加写入与脱敏前置。

---

## 13. 后续实施条件（进入 P4-C-2D 前必须满足）

### 13.1 2A 条件

1. 锁文件、SBOM、许可证清单纳入发布归档；wheel SHA-256 校验上线；发布窗口复跑 OSV；补充可选签名核验。
2. 接入任何具体 MCP Server 前，在隔离环境对该 Server 复跑 A3 协议矩阵（会话、错误通道、超时、重连观察项）。
3. SDK 与 httpx 升级走「隔离 venv → A3 回归 → 评审」流程；禁止浮动版本。
4. 授权、SSRF 防护、参数审计、脱敏、限流由自研网关实现，不委托 SDK。

### 13.2 2B 条件

1. **HTTP/2 保持禁用**，直至 h2 传输、多路复用并发、帧体积与响应体限制完成专项测试。
2. **不得启用代理**，直至代理受控登记、目标白名单二次校验、直连/代理路径审计机制实现并通过测试。
3. 生产策略仅允许分类为 public 的 IP；关闭回环测试豁免；域名白名单从 Server 登记配置加载，不提供全局通配规则。
4. 替换 MockResolver 为受控解析器（DNS 超时、并发上限、失败回退、短 TTL 缓存、记录变化主动失效），解析耗时与结果入审计。
5. 在允许的预发环境对真实登记目标完成证书链、主机名、证书轮换验证后，再开放 Provider / MCP 出站。
6. 若生产启用连接池，在并发负载下复跑 B1 矩阵；MVP 默认无池化。
7. 审计记录包含校验结论、目标主机、已验证 IP、实际 peer、端口、TLS 校验结果、解压后字节数、耗时；不含凭证。

### 13.3 2C 条件

1. 生产迁移前必须通过 Backup API 完成只读快照，并校验可读、完整性与 FK 干净。
2. 迁移脚本保持单版本事务、版本号幂等守卫；重复执行不得创建重复对象。
3. 生产变更窗口确认无其他连接持写锁；配置合理 `busy_timeout` 与重试策略。
4. 保留预迁移备份与全部迁移脚本；提交后问题恢复以备份恢复为准，不依赖自动降级。
5. 多 Worker 部署、规模压测、WAL 归档与备份保留期在后续阶段补充验证。

### 13.4 跨模块条件

1. 2D Tool Gateway 实现时，意图记录先于外部调用落库；授权以持久化授权表与审批记录为准，不读取工具返回文本或 Prompt 自报角色。
2. 2E 完成审批原子消费唯一性、快照不可变、审计 fail-closed、`outcome_uncertain` 不自动重试的运行时测试。
3. 资源限制在网关后端强制实现并配套测试；响应体积限制沿用 2B 已验证的解压后字节计数口径。

---

## 14. 最终验收结论

### 14.1 分项判定

| 模块 | 判定 | 核心依据 |
|---|---|---|
| P4-C-2A 依赖与 MCP 协议 | **Conditional Go** | 依赖来源真实、许可证可核实、3.12 兼容、依赖树完整、锁文件可复现；协议矩阵 15/15 通过；保留项为真实跨版本 / 第三方 Server 互通仅有模拟证据 |
| P4-C-2B HTTP 出站网关 SSRF | **Conditional Go** | IP 分类、固定 IP、Host/SNI、证书校验、peer 核验、连接池隔离、逐跳重定向、解压后体积限制、代理隔离均有真实 Socket 实测证据；HTTP/2 与代理信任模型未验证，保持禁用 |
| P4-C-2C 数据库 v2 迁移演练 | **Conditional Go** | 正常迁移成功、数据完整、FK/完整性通过、重复迁移安全、10 类故障可恢复、备份恢复成功、回滚边界明确、正式库零变更；规模容量与多 Worker 并发未验证 |

### 14.2 阻断规则核对（任务书 §9）

1. 2A 核心 MCP 协议失败——**未发生**（0 失败用例，错误通道可区分）。
2. 2B 实际 IP、TLS、重定向或连接池存在安全绕过——**未发现**；未验证路径已要求保持禁用。
3. 2C 迁移无法可靠恢复——**未发生**；事务回滚与备份恢复两条路径均有演练证据。
4. 未完成的关键安全验证已在 §10 单独列出，未计入通过。
5. 未验证项未写成通过。

### 14.3 对任务书 §1 五个问题的回答

1. **MCP SDK 和 HTTP 客户端是否可以正式确定？** 可定型为 `mcp 2.4.1` + `mcp-types 2.4.1`（MIT）与经典 `httpx 0.29.0`（BSD-3-Clause），Python 3.12.11；前提是发布流水线补齐哈希/签名校验与 OSV 复扫。
2. **MCP 协议是否具备足够兼容性证据？** 本地隔离矩阵 15 项全部通过，覆盖会话、版本协商、错误分类、并发与重启边界；真实双版本互通与第三方 Server 跨实现兼容尚缺证据，接入前须单独复跑。
3. **HTTP 出站网关是否能够可靠防御 SSRF？** 核心防护闭环在本地真实 Socket 路径实测通过；残余风险集中在尚未实现/压测的生产环节（HTTP/2、代理、异步解析器、并发池化、公网 TLS），补测前相关能力保持禁用。
4. **数据库 v2 是否能够安全迁移、恢复和回滚？** 隔离演练证明事务内失败可自动回滚、提交后可经备份恢复；重复迁移幂等；备份恢复后完整性、FK、行数、哈希、版本号一致。提交后不支持无条件自动降级。
5. **当前架构是否具备进入 P4-C-2D Tool Gateway 开发的条件？** **Conditional Go（有条件具备）**：三个模块核心验收条件均满足，结构与接口边界清晰；须先落实 §13 各项前置条件。本轮通过不等于自动获得 P4-C-2D 实施授权；正式开发须等待人工审查与明确授权。

### 14.4 总体结论

**总体判定：Conditional Go（有条件通过；非生产放行）。**

三个模块均未达到无条件 Go 的原因相同：本地隔离环境验证了结构、协议与核心安全闭环，但真实第三方互通、生产网络负载、并发池化、规模容量与备份节奏等生产环节尚未验证。未出现任何 No-Go 阻断项。在 §13 条件逐项闭环并通过人工审查后，可建议进入 P4-C-2D Tool Gateway 开发；在此之前不得开启真实 MCP 工具调用能力，不得执行正式数据库迁移。

**本轮完成后停止：** 不擅自开始 Tool Gateway 开发；不执行正式数据库迁移；不开放真实 MCP 工具调用能力；等待人工审查与明确授权。

---

## 15. 测试统计与产物索引

### 15.1 测试数量汇总

| 模块 | 总数 | 通过 | 失败 | 未验证 | 判定 |
|---|---:|---:|---:|---:|---|
| 2A | 15 | 15 | 0 | 0 | Conditional Go |
| 2B | 51 | 49 | 0 | 2 | Conditional Go |
| 2C | 43 | 43 | 0 | 0 | Conditional Go |
| **合计** | **109** | **107** | **0** | **2** | **Conditional Go** |

### 15.2 三份独立验收报告

| 报告 | 绝对路径 |
|---|---|
| 2A | `/home/user/personal-cloud/reports/P4-C-2A-dependency-protocol-acceptance.md` |
| 2B | `/home/user/personal-cloud/reports/P4-C-2B-ssrf-security-acceptance.md` |
| 2C | `/home/user/personal-cloud/reports/P4-C-2C-database-migration-acceptance.md` |
| 综合 | `/home/user/personal-cloud/reports/P4-C-2A-2C-final-acceptance.md` |

### 15.3 2A 关键产物

| 产物 | 路径 |
|---|---|
| 依赖锁文件 | `/tmp/p4c-stage2-acceptance/2a-dependency/requirements-lock.txt` |
| 依赖报告 JSON | `/tmp/p4c-stage2-acceptance/2a-dependency/dependency-report.json` |
| SBOM（CycloneDX 1.5） | `/tmp/p4c-stage2-acceptance/2a-dependency/sbom.json` |
| 许可证清单 | `/tmp/p4c-stage2-acceptance/2a-dependency/licenses/license-inventory.md` |
| 协议测试结果 | `/tmp/p4c-stage2-acceptance/2a-dependency/tests/mcp-compat-results.json` |
| 协议测试日志 | `/tmp/p4c-stage2-acceptance/2a-dependency/tests/mcp-compat-log.txt` |
| 元数据快照（PyPI/GitHub/OSV/安装/冲突/探针） | `/tmp/p4c-stage2-acceptance/2a-dependency/metadata/` |
| wheel 存档（31 个） | `/tmp/p4c-stage2-acceptance/2a-dependency/packages/` |

### 15.4 2B 关键产物

| 产物 | 路径 |
|---|---|
| 测试矩阵结果 | `/tmp/p4c-stage2-acceptance/2b-ssrf/results/ssrf-test-results.json` |
| 运行日志 | `/tmp/p4c-stage2-acceptance/2b-ssrf/results/ssrf-test-log.txt`；分组日志 `results/logs/B1…B6.log` |
| 网关源码 | `/tmp/p4c-stage2-acceptance/2b-ssrf/source/`（policy / ipclassify / resolver / connection / response / gateway / cert_gen） |
| 测试代码 | `/tmp/p4c-stage2-acceptance/2b-ssrf/tests/` |
| 测试证书 | `/tmp/p4c-stage2-acceptance/2b-ssrf/certificates/` |

### 15.5 2C 关键产物

| 产物 | 路径 |
|---|---|
| 结果 JSON 目录 | `/tmp/p4c-stage2-acceptance/2c-database/results/`（`pre-migration-check.json`、`normal-migration-results.json`、`fault-injection-results.json`、`backup-restore-results.json`、`rollback-analysis.json`、`capacity-concurrency-results.json`、`test-summary.json`、`production-unchanged-evidence.json`） |
| 实验数据库 | `/tmp/p4c-stage2-acceptance/2c-database/databases/` |
| 备份文件 | `/tmp/p4c-stage2-acceptance/2c-database/backups/` |
| 迁移脚本 | `/tmp/p4c-stage2-acceptance/2c-database/migrations/migrate_v1_to_v2.py` |
| 校验与演练源码 | `/tmp/p4c-stage2-acceptance/2c-database/source/` |
| Fixture 生成 | `/tmp/p4c-stage2-acceptance/2c-database/fixtures/` |

### 15.6 基线与汇总证据

- 基线快照与回归脚本：`/home/user/.doubao/agent_mode/workspace/p4c-acceptance-baseline/`
- 机器可读汇总：`/tmp/p4c-stage2-acceptance/reports/acceptance-summary.json`

---

## 16. 任务结束汇报清单（对应任务书 §10）

| # | 汇报项 | 结果 |
|---:|---|---|
| 1 | 三份独立验收报告路径 | 2A `reports/P4-C-2A-dependency-protocol-acceptance.md`；2B `reports/P4-C-2B-ssrf-security-acceptance.md`；2C `reports/P4-C-2C-database-migration-acceptance.md`（均位于 `/home/user/personal-cloud/`） |
| 2 | 综合验收报告路径 | `/home/user/personal-cloud/reports/P4-C-2A-2C-final-acceptance.md` |
| 3 | 2A 测试数量 / 通过 / 失败 | 15 / 15 / 0 |
| 4 | 2B 测试数量 / 通过 / 失败 | 51 / 49 / 0（另 2 项未验证） |
| 5 | 2C 测试数量 / 通过 / 失败 | 43 / 43 / 0 |
| 6 | 所有未验证项目 | 见 §10.1（U1–U6）、§10.2（B4-8、B6-5、B-other-1…5）、§10.3（D-1…D-5） |
| 7 | 所有关键风险 | 见 §11 R1–R12 |
| 8 | 依赖锁文件与 SBOM 路径 | 锁文件 `/tmp/p4c-stage2-acceptance/2a-dependency/requirements-lock.txt`；SBOM `/tmp/p4c-stage2-acceptance/2a-dependency/sbom.json` |
| 9 | 数据库迁移前后完整性结果 | 迁移前 `integrity_check=ok`、FK 0 违规；迁移后 `integrity_check=ok`、FK 0 违规；行数与表哈希一致；二次执行幂等 no-op |
| 10 | 备份恢复结果 | Backup API 备份可干净打开；恢复后完整性 ok、FK 干净、行数/表哈希/版本号匹配；重复恢复未损坏数据 |
| 11 | 是否产生正式项目文件变化 | 仅新增 §3.2 四份验收报告 Markdown；正式源码、脚本、配置、备份无变化 |
| 12 | 是否修改正式 venv | 否；包清单与 site-packages 无增删，未安装/升级/卸载任何包 |
| 13 | 是否修改正式数据库 | 否；两个正式库及 WAL/SHM 哈希、大小、行数、版本号与基线一致 |
| 14 | 是否修改正式 Token 或配置 | 否；未读取、未复制、未修改任何凭据或配置 |
| 15 | 是否启动正式服务 | 否；进程快照无 Personal Cloud / AI Center 业务进程，无残留测试监听 |
| 16 | 是否连接真实 Provider 或第三方 MCP Server | 否；全部为本地 127.0.0.1 / ::1 模拟目标 |
| 17 | 是否产生实验目录之外的文件变化 | 正式项目内仅四份报告；基线快照在 Agent 工作区；其余代码、fixture、结果、日志、证书、数据库、备份均在 `/tmp/p4c-stage2-acceptance/` |
| 18 | 三个模块各自判定 | 2A Conditional Go；2B Conditional Go；2C Conditional Go |
| 19 | 最终是否建议进入 P4-C-2D | **有条件建议（Conditional Go）**：满足 §13 前置条件并经人工审查授权后可进入；本轮不自动获得 2D 实施授权 |

> （注：部分内容由豆包 AI 生成）