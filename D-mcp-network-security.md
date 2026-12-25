# P5 第一阶段 · 子任务 D：P4-C MCP 研究成果盘点 + 网络与安全环境调查报告

- 执行时间：2026-12-25（UTC+8，Asia/Shanghai）
- 项目根：`/home/user/personal-cloud`（uid=1234, gid=1234, groups=1234）
- 执行身份：`uid=1234(user) gid=1234(user)`，Python 3.12.11，Node v22.24.0
- 只读声明：本次盘点全程只读。未修改/删除/移动任何项目文件、配置、数据库；未安装依赖；未启停服务；未执行 `pkill`/`killall`/`kill`；平台托管的 Caddy / Nginx / Supervisor / gost / mcp_vm_server（配置位于 `/etc/mcp-vm`、`/opt/gem`、`/runtime/...supervisor...`）只读取观察，未修改、未 reload、未重启。
- 报告输出：`/tmp/p5-phase1/D-mcp-network-security.md`（注意：`/tmp` 位于根 overlay 临时层，见 §5.4；长期保留须复制到持久盘 `/home/user`）。

## 0. 结论摘要

| 主题 | 结论 |
|---|---|
| 正式项目 MCP 源码 | `apps/mcp/`、`apps/agent/` 均为空占位目录；正式源码无 MCP SDK、无 stdio/tools/list/JSON-RPC/SSE/streamable-http 实现；正式 venv（21 包）不含 mcp/httpx。依赖仅 3 份 `requirements.txt`（fastapi/uvicorn/python-multipart），无锁文件、无 SBOM。 |
| 真实 MCP 实验资产 | 唯一完整、可复现的 MCP 实验环境在持久盘 `/home/user/.doubao/agent_mode/workspace/p4c-stage1c/`：隔离 venv-v2（Python 3.12.11，`mcp==2.4.1` + `mcp-types==2.4.1`）、锁文件、SBOM、wheelhouse（28 wheel + 哈希校验）、51 条协议测试用例（33 符合规范 / 13 SDK 实现差异 / 5 Unverified）、证据 A/B/C/E、重启后哈希全匹配基线。**属长期安全研究成果，建议保留，不得删除。** |
| P4-C 报告结论 | 2A 依赖与协议 **Conditional Go**（15/15 协议用例通过；SDK 内部 `httpx2/httpcore2` 与业务出站经典 `httpx 0.29.0` 两套栈分离）；2B SSRF 网关 **Conditional Go**（51 例：49 pass / 0 fail / 2 unverified）；2C 数据库迁移 **Conditional Go**（正常迁移 + 10 类故障注入 + 备份恢复通过；规模容量、多 Worker 并发未验证）。三份均为有条件通过，**非生产放行**。 |
| 2B/2C 可运行源码 | 原位于 `/tmp/p4c-stage2-acceptance/2b-ssrf`、`/tmp/p4c-stage2-acceptance/2c-database`，随 `/tmp` 清空已不在持久盘；持久盘仅剩报告文字结论、设计链与基线哈希。**可复用对象是报告中的设计与防护矩阵，不是可运行源码。** |
| 项目服务端口 | 18082（API）/18083（Website）/18084（File-service）/18085（AI Center）**当前全部未监听**；无项目进程在运行。 |
| 网络 | 出网可达 PyPI（直连 200，无强制代理）；公网出口 IP 3s 超时未取到（未重试）；eth0 `169.254.112.63/20`，网关 `169.254.112.1`，DNS `100.96.0.2/.3`；元数据地址 `169.254.169.254:80` TCP 可达（未做任何探测利用）。 |
| 域名 / TLS | 平台 Caddy 站点块 `:8080`，`auto_https off`，无业务域名；唯一证书 `/opt/gem/proxy-map-tls.crt`（CN=AIO Sandbox Proxy Map，自签，2026-12-25 → 2036-12-22）；密钥 root 600，本次未读取内容。项目端口未被平台反代规则引用。 |
| 隧道 | cloudflared / frp / ngrok / autossh / wireguard / tailscale 均 NOT FOUND；无隧道进程；仅有 `/usr/bin/ssh` 客户端，无 `~/.ssh`。 |
| 隔离能力 | **当前不能提供操作系统级命令隔离。** 无 docker/podman/nerdctl/containerd/ctr，无 firejail/bubblewrap；`unshare -U(--mount/--net)` 返回 OK（用户命名空间可用），但无 seccomp、无能力裁剪、无沙箱包装；全部项目服务共享同一 UID 1234。不能仅凭同 UID 服务、cwd、路径检查或 Token 认证宣称隔离。 |
| 持久化 | `/` 为 overlay（重启后不保证）；`/home/user`（含项目根）为独立持久挂载 `hpvs_fs`（fs-9fb67ab5ca44b2，10T，已用 638M）；P1 持久化标记与 stage1c 哈希重启后全匹配；未见独立磁盘配额工具。Swap=0；4 CPU；RAM 8128 MiB（可用约 7.3G）。 |

---

## 1. MCP 研究资产盘点

### 1.1 正式项目源码现状（`/home/user/personal-cloud`）

| 检查项 | 现状 | 证据 |
|---|---|---|
| `apps/mcp/` | 空目录（占位，无源码、无依赖锁、无 SBOM） | `ls -la apps/mcp/` 仅 `.` `..` |
| `apps/agent/` | 空目录（占位） | `ls -la apps/agent/` 仅 `.` `..` |
| MCP 关键词全项目搜索 | 正式 `.py/.sh/.json` 中 `mcp`/`ModelContextProtocol`/`streamable`/`tools/list`/`JSON-RPC`/`sse` 命中 0（venv 内部第三方包除外）；命中项均为英文注释 "never touched" 等无关词 | `grep -rniE 'mcp|tools/list|JSON-RPC|streamable|ModelContextProtocol|sse' apps bootstrap config runtime --include='*.py' --include='*.sh' --include='*.json'` |
| 依赖声明 | `apps/api/requirements.txt`（fastapi==0.168.4, uvicorn[standard]==0.58.0）；`apps/file-service/requirements.txt`（+python-multipart==0.0.37）；`apps/website/requirements.txt`（同 file-service，注释说明复用共享 venv） | 三份 requirements.txt；无 poetry.lock / package-lock.json / Pipfile / SBOM / SPDX 文件 |
| 正式 venv | `runtime/python-venv`，21 包；无 mcp、无 httpx；fastapi 0.168.4 / uvicorn 0.58.0 / pydantic 2.14.4 / starlette 1.11.2 等 | `pip list`；基线 `p4c-stage2-baseline/formal-venv-freeze.txt` |
| 预留枚举 | 归档 AI Center schema 中 `ResourceType` 含 `"mcp_tool"`（权限资源类型预留）；`run_steps` 预留 `tool_id`；`audit_logs` 为追加式动作审计 | `/tmp/p5-cleanup-archive/apps/ai-center/app/schemas/common.py:12`、`schemas/permissions.py:19`、`services/audit.py`、`services/runs.py` |

> 说明：AI Center 历史源码（33 个 Python 文件）已由子任务 C 备份归档至 `/tmp/p5-cleanup-archive/apps/ai-center/`（台账 `MANIFEST.csv`，含 DB 备份、控制器 orig、Token、日志）；正式 `apps/` 下已无该目录。AI Center 数据库仍在原位 `data/sqlite/ai_center.db`（159,744 B，8 表，业务表行数全 0）；`file_service.db`（audit_logs 18 行历史残留）。

### 1.2 持久盘 MCP 实验资产表（`/home/user/.doubao/agent_mode/workspace/p4c-stage1c/`）

成熟度口径：**已验证**（有运行结果/哈希/退出码证据）｜**仅设计**（报告/规格草案，无运行实现）｜**实验代码**（隔离环境可运行，未进生产基线）。

| # | 资产 | 路径（绝对路径） | 类型 | 成熟度 | 复用建议 |
|---|---|---|---|---|---|
| A1 | 隔离实验 venv-v2 | `p4c-stage1c/venv-v2/`（Python 3.12.11；mcp 2.4.1 + mcp-types 2.4.1；SDK 内部 httpx2/httpcore2；经典 httpx 0.29.0 走业务出站网关，两套栈分离） | 实验代码 / 运行环境 | 已验证（pip check exit 0；wheel 28/28 哈希匹配） | 作为未来 MCP Adapter 的依赖基线参考；**不得并入正式共享 venv**，应在 Adapter 独立虚拟环境中复现；上线前补齐哈希/签名校验与 OSV 复扫 |
| A2 | 依赖锁文件 | `evidence/A/requirements/v2-lock.txt`（33 行，28 包）；`v2-freeze-after-install.txt`；`lock-vs-freeze-diff.json`（only_in_lock / only_in_freeze / mismatch 均空） | 依赖锁定 | 已验证 | 新 Adapter 锁文件格式与可复现性模板；正式发布时需把直接依赖在应用层显式声明 |
| A3 | SBOM | `evidence/A/sbom/v2-sbom.json`（28 components，`reconstructed=True`，partial） | 物料清单 | 实验代码（partial 重建） | SBOM 字段结构与组件记录模板；非完整官方 SBOM，正式交付须重新生成完整 CycloneDX/SPDX |
| A4 | 离线 wheelhouse + 哈希 | `evidence/A/wheelhouse/v2/`（28 个 `.whl` + `hash-verification.json`，28/28 匹配，yanked=false） | 依赖制品 | 已验证 | 离线安装与制品完整性校验参考；wheel 清单用于供应链审计留档 |
| A5 | 许可证摘要 | `evidence/A/licenses/v2-license-summary.md`；wheel LICENSE / dist-info METADATA 证据（原始 PyPI/OSV JSON 快照随 /tmp 清空，未在持久盘） | 许可证合规 | 已验证（文字结论保留）；原始 API 快照丢失 | 依赖许可证甄别清单模板；正式上线须重拉 PyPI JSON 与 LICENSE 复核 |
| A6 | MCP 协议测试用例 | `protocol/tests/protocol/`：results/（52 JSON，含 `combined-results.json`）、transcripts/（48 jsonl）、logs/；servers/（`server_v1.py` mcp 1.30.0、`server_v2.py` mcp 2.4.1）；scripts/（runner_d/e/f、runner_lib、harness_stdio、common、报告构建） | 测试代码 + 结果 | 已验证（51 例：符合规范 33 / SDK 实现差异 13 / Unverified 5；本次实时 v1 14 + 重启复跑 v2 32 + 重建 0） | Adapter 协议兼容回归测试基线；覆盖 discover、tools/list、tools/call、结构化内容、会话/无状态、通知、取消等；Unverified 5 项与 SDK 差异 13 项须在接入前补测 |
| A7 | Agent-A 依赖/SDK 评估摘要 | `evidence/A/agent-a-summary.md` / `.json`；`evidence/A/spec/github/` | 研究报告 | 已验证（部分元数据重建） | SDK 选型依据、依赖树与安全公告结论；GitHub star/fork 等指标未验证，不要在对外材料中引用 |
| A8 | Agent-B Stage1B 证据摘要（重建版） | `evidence/B/stage1b-evidence-digest.md`、`agent-b-summary.json` | 研究报告 | 仅设计（[reconstructed] / partial；Stage1B 源码在 /tmp 已清空） | 历史阶段结论线索；标注重建项，不得当作可复核运行证据 |
| A9 | Agent-C v1.30.0→v2.4.1 API 迁移对照 | `evidence/C/api-migration-table.md`（T01… 主题；FastMCP→MCPServer、装饰器→构造参数 on_*、ClientSession→Client 等破坏性变更）；`api-diff-summary.json`；`security-boundary-review.md`；`security-summary.json`（9 条源码级安全边界全 support）；`reconstruction-notes.md` | 设计文档 + 源码审查 | 实验代码（probe 派生字段 null，需恢复 venv 后重跑 probe） | Adapter 升级 SDK 版本时的迁移映射清单；安全边界结论（导入/构造不自发建立出站等）可直接写入选型评审 |
| A10 | Agent-E 共存实测 | `evidence/E/agent-e-summary.md` / `.json`；`results/E-A…G3.json`；`build_evidence.py`、`build_summary.py` | 测试代码 + 结果 | 已验证（FastAPI 0.168.4 与 mcp 2.4.1 同进程共存；pip check exit 0；共享包版本与正式基线一致） | 证明 Web 框架与 MCP SDK 可同进程共存；**不代表可上线**（未覆盖长连接压测、OAuth/鉴权、外部工具网关、TLS/跨域部署） |
| A11 | Stage1C SDK 评估报告 | `report/P4-C-stage1c-mcp-sdk-v2-evaluation.md`（同名 `.txt`） | 研究报告 | 已验证 | SDK 评估结论汇总，供选型决策引用 |
| A12 | 重启后保护/完整性检查 | `protection/post-reboot-check.json`：72 条验收哈希 + 94 条 stage2 哈希重启后全匹配；正式 venv 21 包一致；18083/84/85 全关闭；`scripts/protection_check.py` | 基线 + 测试脚本 | 已验证 | 重启后资产完整性校验脚本模板；可复用于未来发布后的基线比对 |
| A13 | Stage1 验收基线 | `p4c-acceptance-baseline/`：db-metadata.json、file-hashes.sha256、file-manifest.txt、processes.txt、final-regression.json、regression-check.py、reports-listing.txt、venv/、venv pip freeze | 基线快照 | 已验证 | 文件/进程/venv 回归比对基线；只读留档 |
| A14 | Stage2 基线 | `p4c-stage2-baseline/`：formal-db-files.txt、formal-db-snapshot.txt、formal-files-hashes.txt、formal-processes.txt、formal-venv-freeze.txt | 基线快照 | 已验证 | 正式库与正式 venv 冻结对照；2B/2C 实验库与正式库隔离的证据 |
| A15 | 持久化检查 | `p4c-persist-check/m.txt`（marker-ws） | 测试标记 | 已验证 | 持久盘存活标记样本 |
| A16 | P4-B 可复用测试脚本与结果 | workspace 根：`p4b_http_tests.py` + `p4b_http_results.json`；`p4b_db_regression.py` + `p4b_db_regression_results.json`；`p4b_collect_facts.py`；`p4b_process_evidence.py` + `p4b_process_evidence.json`；各 `p4b_*_baseline.json`、`p4b_venv_pip_freeze.txt`、`p4b_baseline_hashes.json` | 测试代码 + 结果 + 基线 | 已验证 | HTTP 健康/鉴权回归、DB 完整性回归、进程身份取证脚本可复用于新架构测试套件 |

### 1.3 `reports/` 报告逐份提炼（项目根 `reports/`，日期均 2026-12-24，Asia/Shanghai）

#### 1.3.1 P4-C 第一阶段报告（10 份）

| 报告路径 | 研究内容 | 结论 | 可复用资产 |
|---|---|---|---|
| `reports/P4-C-architecture-design.md`（473 行） | MCP 管理与受限工具调用基础设施架构：传输适配器（远程 HTTP / STDIO / 内置受限工具）、工具治理表草案（mcp_servers / mcp_tools / mcp_tool_versions / agent_tool_permissions / tool_call_records / tool_call_steps / approval_requests）、调用链路（鉴权→授权→Schema 校验→限流→出站网关→适配器→脱敏→审计） | 架构边界与表结构草案；适配器不做授权决策、不缓存敏感凭证；STDIO 适配器列为后期受控子集 | 分层架构图、表结构草案与索引建议、调用时序、错误分类与限流位置；**DDL 未执行，属草案** |
| `reports/P4-C-dependency-review.md`（192 行） | 依赖评估（只分析不安装）：mcp/mcp-types、httpx、pydantic/jsonschema 定位 | 采用官方 SDK；出站网关用 httpx 0.29.0 + 自定义 Transport；标准库 urllib/http.client 不作生产出站客户端 | 依赖角色划分（SDK 内部传输 vs 业务出站栈）、Transport 注入/超时分离/trust_env/重定向可控参数清单 |
| `reports/P4-C-security-review.md`（365 行） | MCP 工具调用基础设施安全审查；§7 同 UID 环境隔离限制 | 同 UID 下不存在强进程隔离，边界仅为逻辑边界，不能作为安全沙箱承诺；T14 同 UID 子进程滥用风险 | 威胁条目（含 T14）、最小权限与脱敏要求、§7 不可靠隔离清单（用户/文件系统/内存/系统调用与能力） |
| `reports/P4-C-readonly-acceptance.md`（281 行） | 只读调查与基线保护验收：确认未触碰正式系统、基线哈希保留 | 只读边界达成；正式库零变更 | 只读操作口径、基线文件清单、验收检查项 |
| `reports/P4-C-supplemental-review.md`（1302 行） | 补充审查闭环：数据库、审批、审计、并发、MCP、SSRF、脱敏 | 审批/审计/调用状态机、单向 FK、Schema Hash 绑定授权、事务边界等设计问题闭环 | 授权绑定 version_id + schema_hash + policy_version；历史主表不物理删除；外部工具执行不在 DB 事务内等规则 |
| `reports/P4-C-stage2-preflight-final-spec.md`（427 行） | 第二阶段前置验证与最终实施规格定稿；Go/Conditional Go/No-Go 判断 | MVP 单 Worker；远程 HTTP 网关优先，STDIO 后置；SSRF 防护必须先于开放出站；未验证项清单（公网 TLS、连接池跨目标一致性、Content-Type 白名单、HTTP/2、IPv6 真实路径、多跳重定向、DNS 缓存 TTL、异步解析器并发错误处理） | 实施规格、前置条件清单、保持禁用项清单、表结构与审批状态机定稿依据 |
| `reports/P4-C-2A-dependency-protocol-acceptance.md`（321 行） | 依赖与 MCP 协议最终定型隔离验收；PyPI/OSV 元数据、许可证、协议矩阵 | **Conditional Go**：依赖来源真实、许可证可核实、3.12 兼容、依赖树完整、锁文件可复现；协议矩阵 15/15 通过；保留项为真实跨版本/第三方 Server 互通仅有模拟证据 | 定型版本：mcp 2.4.1 + mcp-types 2.4.1（MIT）、httpx 0.29.0（BSD-3）、Python 3.12.11；协议用例方法与验收口径；前提：发布流水线补齐哈希/签名校验、OSV 复扫 |
| `reports/P4-C-2B-ssrf-security-acceptance.md`（286 行） | HTTP 出站网关及 SSRF 安全专项补测；本地回环模拟 TLS/HTTP Server，DNS 内存模拟，无真实内网/公网/元数据探测 | **Conditional Go**：51 例（49 pass / 0 fail / 2 unverified）；IP 分类、固定 IP socket、Host/SNI、证书校验、peer 核验、连接池隔离、逐跳重定向复验、解压后体积限制、代理隔离有实测证据；HTTP/2 与代理信任模型未验证，保持禁用 | **SSRF 防护设计链**（报告 §6/§9，源码已不在持久盘）：URL 策略拒绝（明文 HTTP/非白名单端口/URL userinfo）→ 受控 DNS 解析 → IP 分类（公网/内网/环回/链路本地/元数据段）→ 固定 IP 建 socket（禁止解析结果漂移）→ Host 头与 SNI 分离 → TLS 校验与对端证书/主机名 peer 核验 → 响应体积上限（>256 KiB 中止）→ 逐跳重定向回到全链复验；连接池按目标隔离；禁止真实内网探测 |
| `reports/P4-C-2C-database-migration-acceptance.md`（325 行） | 数据库 v2 隔离迁移演练：v1 骨架 → v2 工具治理模型；事务边界、故障可恢复、备份恢复、回滚边界；实验副本操作，正式库零变更 | **Conditional Go**：正常迁移成功、数据完整、FK/完整性通过、重复迁移安全；10 类故障注入全部 ROLLBACK 撤销、完整性 ok、可重跑；SQLite Backup API 快照备份与恢复成功；规模容量与多 Worker 并发未验证 | **迁移与恢复设计结论**（源码/脚本/fixtures/实验 DB/结果 JSON 原在 /tmp，已清空；复用对象为报告设计）：迁移须在单版本事务内完成 DDL + schema_version 记录；迁移前备份失败即阻断；备份用 Backup API 而非裸拷贝；外部工具执行不纳入 DB 事务；历史主表不物理删除；回滚边界与未验证项清单（§9） |
| `reports/P4-C-2A-2C-final-acceptance.md`（497 行） | 2A–2C 补充验收综合最终报告 | 总体 **Conditional Go（有条件通过；非生产放行）**：2A 15/15；2B 49/0/2；2C 故障注入与备份恢复通过；§13 前置条件落实前不进入 2D Tool Gateway 开发；本轮通过不等于实施授权 | 三模块成熟度对照、条件清单、待补验证项、与新架构衔接的放行门槛 |

#### 1.3.2 其他 P4 系列报告（架构 / 安全 / 依赖 / 库设计 / 计划）

| 报告路径 | 研究内容 | 可复用资产 |
|---|---|---|
| `reports/P4-architecture.md` | AI Center 总体架构设计（P4-A） | 历史服务分层思路；新架构以 HTTP API 为核心时，仅作背景参考 |
| `reports/P4-security-review.md` | AI Center 安全审查（P4-A） | 早期鉴权/脱敏/存储面安全要求清单 |
| `reports/P4-dependency-assessment.md` | 依赖与资源评估（P4-A） | 资源占用评估口径 |
| `reports/P4-database-design.md` | AI Center 数据库设计（P4-A） | 表/索引设计历史；注意 v1 骨架将由 v2 工具治理模型取代 |
| `reports/P4-implementation-plan.md` | P4-B→P4-F 分阶段实施计划 | 阶段划分与授权口径参考 |
| `reports/long-term-architecture.md` | 第二轮安全审查修订后的长期架构 | 长期目标形态线索 |
| `reports/architecture-security-review.md` | 架构安全审查 | 架构层风险与缓解对照 |
| `reports/P4-A-acceptance-report.md` / `P4-B-*.md`（验收/实现/数据库/结构交叉核对/安全测试/回滚/Go-NoGo 等） | P4-B 实现与验收过程证据 | 鉴权依赖注入、根目录限定 + 符号链接拒绝、UUID 存储名隔离、审计表、PID 快照身份校验等机制（与子任务 B 盘点一致）可复用于新架构 |

### 1.4 实验 venv / 隔离环境 / 测试脚本 / 结果文件清单（建议保留，禁止删除）

| 类别 | 位置 | 保留说明 |
|---|---|---|
| 隔离 venv | `p4c-stage1c/venv-v2/`（59M）；`p4c-acceptance-baseline/venv/`；`p4c-stage2-baseline/` 冻结清单 | 安全研究与协议测试运行环境；删除后协议测试无法在本机复跑 |
| 协议测试代码与结果 | `p4c-stage1c/protocol/tests/protocol/`（results JSON、transcripts jsonl、logs、servers、scripts） | 51 条用例的可复核证据；transcript 含 sha256 |
| 证据目录 | `p4c-stage1c/evidence/A|B|C|E/` | 依赖/锁/SBOM/许可证、迁移对照、源码安全边界、共存实测 |
| 基线与回归 | `p4c-acceptance-baseline/`、`p4c-stage2-baseline/`、`p4c-persist-check/`、workspace 根 `p4b_*` | 重启后完整性比对与 DB/HTTP 回归证据 |
| 正式项目数据库 | `data/sqlite/ai_center.db`、`file_service.db`（含 `-shm/-wal`） | 业务数据与审计历史；只读保留 |
| AI Center 归档 | `/tmp/p5-cleanup-archive/`（源码、DB 备份、Token、日志、控制器 orig、MANIFEST.csv） | **位于 /tmp overlay，重启可能丢失；建议在获得授权后复制到 `/home/user` 持久盘** |

### 1.5 未来 MCP Adapter 可复用清单 + 与新架构衔接建议

新架构定位（依据 P4-C 设计与本盘点）：**HTTP API 为核心，MCP 为可选适配层；业务逻辑、认证、权限、审计在核心侧共享，Adapter 只做协议翻译与受控调用。**

**可直接参考：**

1. **依赖与栈隔离**：定型 `mcp 2.4.1 + mcp-types 2.4.1`（MIT）；SDK 内部传输与业务出站经典 `httpx 0.29.0` 分两套栈，连接池不混用；Adapter 使用独立 venv，不与正式共享 venv 混装（依据 A1/A2/A10、2A 报告）。
2. **协议测试基线**：A6 的 51 条用例与 harness_stdio 可作为 Adapter 协议兼容回归集；先消除 13 条 SDK 实现差异、补测 5 条 Unverified。
3. **出站安全网关设计**：2B 防护设计链（§1.3.1）作为未来 Tool Gateway 出站层蓝本；源码需在授权下按设计重新实现，不依赖已丢失的 /tmp 源码。
4. **数据模型复用**：归档 AI Center 的 `agent_permissions`（`resource_type=mcp_tool` 预留）、追加式 `audit_logs`、`run_steps`（`tool_id` 预留）可被 Tool Gateway 复用；P4-C 表草案（mcp_servers/mcp_tools/mcp_tool_versions/tool_call_records/approval_requests）作为 v2 迁移目标，DDL 放入新增 `v2.py` 迁移，沿用单版本事务 + 失败回滚。
5. **鉴权/审计/权限共享**：核心 HTTP API 统一认证（Bearer Token 依赖注入）、授权决策、Schema 校验、审计落表；Adapter 不做授权决策、不缓存敏感凭证；工具调用明细写 `tool_call_records` 并向 `audit_logs` 追加动作记录，审计链不被替代。
6. **SDK 迁移映射**：A9 API 对照表用于未来 SDK 版本升级（FastMCP→MCPServer、装饰器→构造参数 on_*、ClientSession→Client 等破坏性变更）。
7. **共存证据边界**：A10 仅证明同进程可共存；上线前须补长连接压测、OAuth/鉴权、外部工具网关、TLS/跨域部署形态。

**衔接约束（不得在 Adapter 层绕过）：** 授权绑定 tool_id + version_id + schema_hash + policy_version；Schema Hash 变化生成新版本行，旧授权不自动覆盖；授权加载时校验 Hash 一致性，不一致置 stale 拒绝；外部工具执行不在数据库事务内；历史主表不物理删除、无级联删除。

---

## 2. 网络与安全现状逐项结论表（只读实测）

| # | 调查项 | 现状 | 证据（只读命令 / 路径） | 风险 | 对新架构的约束 |
|---|---|---|---|---|---|
| N1 | 当前监听套接字 | 项目端口 18082/18083/18084/18085 **全部未监听**；无项目服务进程在运行。平台监听：`127.0.0.1:8118` 与 `18081` gost(pid 363)；`127.0.0.1:10000` mcp_vm_server(pid 53)；`127.0.0.1:8091` python-server(pid 583)；`127.0.0.1:9222` chrome(pid 398)；`127.0.0.1:5900` Xvnc(pid 369)；`127.0.0.1:8079/8081` nginx（root 托管，无 proc 权限可见）；`127.0.0.1:8091` forward_auth 后端；`127.0.0.2:80/443`；`*:8080` caddy(pid 52)；`*:10900/*:10901` 平台 eth0 数据通道；其余 127.0.0.1:6080/10080/8081/62987 为平台 nginx/hook，18080 为 gost 配置 API | `ss -tlnp` 全表（附录 A） | 平台回环服务与未来项目服务共处同一回环；端口占用须先核对平台表 | 项目服务只能绑定 `127.0.0.1`；启动前用 `ss -tlnp` 复核端口空闲；不得绑定 `0.0.0.0`；不得纳入平台 Supervisor 之外的自管理守护 |
| N2 | 公网出口能力 | 直连 `https://pypi.org/simple/` 返回 200（无需代理；`http_proxy/https_proxy/HTTP_PROXY/HTTPS_PROXY` 为空）；公网 IP 查询（ifconfig.me）3s 超时未取到，未重试；eth0 `169.254.112.63/20`，网关 `169.254.112.1`，DNS `100.96.0.2/.3`；元数据 `169.254.169.254:80` TCP 可达（未发送请求、未利用） | `ip -4 -br addr`；`/etc/resolv.conf`；`env \| grep -i proxy`；出站探测记录于 P4-B/P4-C 基线 | 出站网络默认可达第三方；元数据段在本机可达，SSRF 防护必须覆盖链路本地/元数据地址 | 核心 API 默认不主动开放出站；任何第三方工具调用必须经过受控出站网关与地址白名单；禁止服务端直接访问元数据地址；超时与失败须如实记录，不做反复重试 |
| N3 | 域名与 HTTPS（平台 Caddy） | Caddy 站点块 `:8080`；`auto_https off`；无业务域名；反代上游 `127.0.0.1:8079`（nginx）；`/vm/exec/api/*` 经 forward_auth `127.0.0.1:8091`；平台配置只读取证 | `/etc/mcp-vm/Caddyfile`（行 69/85/126/135/142/151；191–192 注释说明端口占用） | 平台反代为唯一对外链路；项目无自有 TLS 域名 | 项目自身不申请/管理证书；对外域名与 TLS 由平台链路负责；新架构文档不得假设自带公网域名 |
| N4 | 域名与 HTTPS（平台 Nginx） | `nginx-server-active.conf` listen `127.0.0.1:8079`、`127.0.0.1:8081`；`nginx-server-port-proxy.conf` `server_name ~^(?<port>\d+)-(.+)$`，`proxy_pass http://127.0.0.1:$port`（平台通用端口映射规则）；项目端口 18082–18085 **未被任何平台配置引用** | `/opt/gem/nginx-server-active.conf:14,15,36`；`/opt/gem/nginx-server-port-proxy.conf:2,3,4,11,41`；`grep 1808[2-5]` 平台配置无命中 | 平台可按 `<port>-<host>` 虚拟主机映射本地端口；该机制属平台管理，项目不得自行改写 | 若未来需对外暴露某项目端口，须由平台在其反代层配置；项目代码只监听回环，不假设反代路径 |
| N5 | 证书与密钥 | 唯一证书 `/opt/gem/proxy-map-tls.crt`（CN=AIO Sandbox Proxy Map，自签；notBefore 2026-12-25 00:51:51 GMT，notAfter 2036-12-22 00:51:51 GMT）；密钥 `/opt/gem/proxy-map-tls.key` root 属主 600，本次未读取内容；`/etc/mcp-vm` 下无其他 crt/pem | `openssl x509 -in ... -noout -subject -dates`；`ls -la /opt/gem/*.crt /opt/gem/*.key` | 自签证书仅用于平台内部映射；项目不应复用或导出该密钥 | 项目侧如做本地 TLS，须独立生成并隔离存储；禁止读取/复制平台密钥；报告与日志中不得出现密钥/证书正文 |
| N6 | 平台反向代理边界 | 平台链路：浏览器/平台 → Caddy `*:8080` → nginx `127.0.0.1:8079` → 后端（mcp_vm_server:10000 / python-server:8091 等）；gost 提供回环代理 8118/18081；Supervisor include：`/runtime/vm_supervisor/services/*.conf`、`/runtime/proxy_supervisor/services/*.conf`、`/opt/gem/supervisord/*.conf`；项目 `runtime/supervisor/personal-cloud-example.conf` 为注释模板，**不在 include 目录，平台不加载** | `/etc/mcp-vm/supervisord.conf:18,20`；`supervisord.proxy.conf:18,19`；`/opt/gem/gost.yaml:2,156`；项目模板路径 | 平台进程与项目进程在同一 OS 内并存；误操作平台配置会影响整个沙箱 | **明确边界：** `/etc/mcp-vm`、`/opt/gem`、`/runtime/*supervisor*` 只观察不修改、不 reload、不重启；项目服务由项目控制器 `runtime/pc_service.py` 按 PID 文件 + /proc 快照管理；不得把项目 conf 放入平台 include 目录 |
| N7 | 安全隧道 | cloudflared / frp / frpc / ngrok / autossh / wireguard / tailscale 均 NOT FOUND；无隧道进程；仅有 `/usr/bin/ssh` 客户端，无 `~/.ssh` | `which <bin>`；`ps`；`ls ~/.ssh` | 当前无出站持久隧道；账号具备 ssh 客户端是潜在通道风险点 | 新架构不得依赖自建隧道暴露本机；如确需远程接入，须在平台授权与审计下评估；禁止在项目内写隧道配置或长期后台 ssh |
| N8 | 独立 Linux 用户能力 | `id`: uid=1234 gid=1234 groups=1234；`/etc/passwd` 仅 root 与 user 两个可登录账户；`useradd/adduser` 二进制位于 `/usr/sbin/`（存在性已核对，**未执行创建**）；`sudo -n -l` 列出 `(ALL) NOPASSWD: ALL`（两条）；当前进程 `CapEff=0 / CapPrm=0 / CapAmb=0`，`CapBnd=000001ffffffffff` | `id`；`grep -v nologin /etc/passwd`；`sudo -n -l`；`grep Cap /proc/self/status`；`which useradd adduser` | sudo 免密条目存在，与进程空 capability 并存；若未来服务误以提权方式运行，隔离假设将进一步失效；当前项目服务均为普通 UID | 项目内禁止调用 sudo；不为服务新建共享高权限账号；任何需要额外权限的能力应通过最小权限执行器（§4）实现；sudo 条目收敛属平台/系统加固事项，本次未改动 |
| N9 | 隔离机制（容器 / 沙箱 / 命名空间） | docker / podman / nerdctl / containerd / ctr 均 NOT FOUND；firejail / bwrap / bubblewrap NOT FOUND；`nsenter` 存在；`unshare -U`、`unshare -U --mount`、`unshare -U --net` 均返回 OK（用户命名空间可用），但无 seccomp、无能力裁剪、无沙箱包装层 | `which` 各二进制；`unshare -U true` 等；`ps`/`/proc/self/status` | 用户命名空间不提供文件系统/内存/系统调用隔离；不能作为对外命令执行的安全边界 | 见 §4 隔离结论；任意命令执行、第三方子进程、STDIO MCP Server 在当前环境均不得开放 |
| N10 | 持久化磁盘 | `/` overlay（可写上层，重启不保证）；`/home/user` = `hpvs_fs` fs-9fb67ab5ca44b2（10T，已用 638M，1%）；`/sandboxdata/data`、`/sandboxdata/workspace`、浏览器 cookie 目录同为 hpvs_fs；`/tmp/user` = ext4 `/dev/pmem2`（9.8G）；`/runtime/aio/app-data/...` hpvs_fs；`/var/lib/mcp-vm/skills-loader/runtime` overlay | `awk /proc/mounts`；`findmnt -T /home/user`；`df -hT`；`P1-persistence-verification.md`；`protection/post-reboot-check.json` | overlay 上的代码/配置/备份重启后可能丢失；持久盘内数据须控制写入位置 | 项目代码、数据库、配置、报告产物落 `/home/user`（项目根在其上）；不要把唯一副本放 `/` overlay 或 `/tmp`；备份目录应指向持久盘 |
| N11 | 配额 | `quota` / `xfs_quota` / `repquota` 均 NOT FOUND；未见独立用户/目录配额配置 | `which quota xfs_quota repquota` | 无强制磁盘上限；失控写入可耗尽持久盘或根 overlay | 应用层须实现文件大小、数量、上传体积限流；不得依赖系统配额兜底 |
| N12 | 端口与进程全量区分 | 平台进程：root 启动的 dumb-init(pid1)、runtime-agent、vm_runtime_hook、supervisord(40/41/358)、gem.sh、lark_hijack_pro、nginx(361) 等；uid=1234 下运行的 caddy(52)、mcp_vm_server(53)、gost(363)、python-server(583)、chrome 全家桶、Xvnc、openbox、fcitx5、websocat、tmux、bash 等仍属**平台托管**（argv/路径在 `/etc/mcp-vm`、`/opt/gem`、`/runtime/aio`）；项目进程当前为空 | `ps -eo pid,uid,gid,comm,args`（附录 A） | 同一 UID 下平台进程与未来项目进程难以仅凭 UID 区分；PID 文件身份校验必须比对 argv 与工作目录 | 项目控制器只管理注册表内的项目服务；停止前用 /proc 快照核验命令行与 cwd；禁止按进程名通配清理；平台进程即使显示为 uid 1234 也禁止触碰 |
| N13 | 守护进程 / init | 无 cron / crond 进程；无 systemd 管理进程（`systemctl` 二进制存在但不可用）；项目定时任务不能依赖 cron/systemd timer | `ps \| grep -i cron`；`ps \| grep systemd` | 计划任务能力缺失；进程退出后无系统级自动拉起（除平台 Supervisor 托管项） | 新架构的定时/后台任务须由应用内调度或项目控制器管理；不得引入 systemd unit / crontab 假设 |
| N14 | 资源基线 | Swap=0；CPU 4；RAM 8128 MiB（used 670，available 7327）；根 overlay 9.8G 已用 58M；持久盘 10T 已用 638M；`ulimit -u` unlimited | `free -m`；`df -hT`；`ulimit -u` | 无交换分区，内存压力下 OOM 风险高于常规服务器；无内核任务数上限 | 服务须设置内存/并发/连接上限；长驻工具调用要有超时与资源回收；压测应覆盖内存峰值 |
| N15 | 浏览器内置 MCP（平台） | `/opt/gem/mcp-hub.json` 声明 streamable-http `http://127.0.0.1:8100/mcp`；`/opt/gem/mcp.disabled` 存在（0 B，root）；8100 未监听；浏览器 chrome 带 WebMCP/CDP 标志运行 | `ss \| grep 8100`；`ls -l /opt/gem/mcp.disabled`；`/opt/gem/mcp-hub.json:4,5` | 平台浏览器 MCP 通道当前禁用；重新启用属平台行为 | 项目不得依赖浏览器 MCP 通道做后端工具调用；避免与平台 CDP:9222 端口争抢用途 |

---

## 3. 隔离能力结论

### 3.1 当前环境**不能**开放任意命令执行的技术原因

1. **无第二服务账号**：全部未来项目服务与可能的工具子进程共享 `uid=1234/gid=1234`；文件访问权限边界与主服务完全相同，无法按进程隔离文件（`reports/P4-C-security-review.md` §7.2）。
2. **无容器运行时**：docker/podman/nerdctl/containerd/ctr 均不存在；没有容器层提供独立文件系统视图、独立进程树或资源限额。
3. **无沙箱包装**：firejail/bubblewrap 不存在；未见 seccomp 过滤器、Linux capabilities 裁剪或能力 bounding 集裁剪到最小；工具子进程的系统调用不受网关约束。
4. **命名空间能力有限**：`unshare -U`（含 mount/net）可成功，证明用户命名空间可用；但用户命名空间本身不等同安全沙箱——不解决共享文件、内存可见性、系统调用面与 capability 风险，且本环境无配套 seccomp/只读根/独立 uid 映射方案落地。
5. **进程同信任域**：STDIO MCP Server / 任意命令子进程与主服务共享环境变量、可访问的 SQLite 与配置目录、出站网络；管道（stdin/stdout）通信不是安全边界。Token 认证只解决"谁调用了 HTTP API"，不解决"被调用进程能读到本机什么"。
6. **可被同 UID 滥用的面**：本机文件、数据库、环境变量、出站网络均对工具进程可见（安全审查 T14）；当前也无应用层配额（N11）兜底失控写入。

**结论（明确口径）：** 不能仅凭同一 UID、相同 cwd、路径前缀检查或 Bearer Token 认证宣称操作系统级隔离。在上述基础能力补齐前，新架构不得开放：任意 shell 命令执行、第三方 STDIO MCP Server 常驻子进程、可自由指定可执行文件的工具、绕过出站网关的进程级网络访问。

### 3.2 可行路线与各自前提条件（仅设计，不实施）

| 路线 | 原理 | 前置条件（环境/权限/架构） | 当前差距 |
|---|---|---|---|
| **A. 独立 Linux 用户（最小起步）** | 为工具执行器分配独立 uid/gid，独立 home 与 umask；项目主服务与工具执行器分账号；文件按目录属主/权限隔离；执行器只能经受控 IPC（回环 Unix socket 或本地端口 + 凭据）接收任务 | 平台允许新建服务账号（`useradd` 可行性已核对，需授权）；独立账号的文件所有权与目录权限方案；执行器降级运行的启动方式；审计记录执行者账号 | 当前仅 root/user 两账号；项目内禁止 sudo；需要系统级授权与平台策略确认 |
| **B. 容器 / 容器化执行单元** | 每个工具或工具组在独立容器中运行：独立文件系统、进程树、网络 namespace、CPU/内存限额、只读根；主服务经受限接口提交任务并回收结果 | 容器运行时（docker/containerd/podman）或替代 OCI 运行时可用；镜像构建与离线制品策略；网络策略（默认拒绝出站，白名单放行）；持久卷挂载最小化；镜像漏洞与 SBOM 审计 | 运行时当前全部缺失；沙箱镜像、网络策略、资源限额体系需从零建设 |
| **C. 应用层最小权限执行器（无 OS 隔离时的降级设计）** | 不执行任意命令；工具集为白名单内的固定函数/受控适配器；参数经 Schema 校验与类型约束；无 shell 拼接；单次任务超时、并发信号量、结果体积上限、调用审计；敏感环境变量不下发工具进程 | 工具能力清单与风险分级；入参/出参 Schema；错误分类与脱敏；审计表与调用明细；出站全部走统一网关；内存/连接回收策略 | P4-C 架构与表草案已覆盖该方向；尚待把白名单工具、限流、审计落地为代码；**注意：本路线是风险收敛设计，仍不构成 OS 级沙箱承诺** |
| **D. 系统沙箱包装（bubblewrap/firejail/seccomp 等）** | 在单进程外附加文件系统只读视图、seccomp 系统调用白名单、能力清空、临时私有 tmpfs | 沙箱工具安装授权；seccomp 规则与能力集设计；退出后清理策略；与 Python/子进程链兼容验证 | 工具缺失；安装与规则编写需单独授权；效果须在本机实测复核 |

**推荐顺序（设计意见，非执行授权）：** 先落地 C（白名单 + 受控适配器 + 审计限流）作为近期形态；中期争取 A（独立账号）；外部/第三方工具再评估 B（容器）；D 作为 B 不可用时的补充。任何路线上线前须补做隔离边界测试（跨账号文件访问、子进程出站、内存/环境变量可见性、资源耗尽）。

---

## 4. 持久化磁盘与数据持久性结论

| 对象 | 文件系统 / 挂载 | 持久性证据 | 结论 |
|---|---|---|---|
| 项目根 `/home/user/personal-cloud` | `/home/user` hpvs_fs（fs-9fb67ab5ca44b2，10T） | `findmnt -T /home/user/personal-cloud` = hpvs_fs；P1 `persistence-test.txt`（2026-12-24 11:19 创建）重启后存活（`reports/P1-persistence-verification.md`：目录/venv/脚本完整）；stage1c 72 + 94 条哈希重启后全匹配，正式 venv 21 包一致（`protection/post-reboot-check.json`） | **持久**；项目代码、DB、配置、报告应继续存放于此 |
| AI Center 归档 `/tmp/p5-cleanup-archive/` | `/` overlay（`/tmp` 非独立挂载） | 本次会话生成；无重启存活证据 | **不保证持久**；长期保留须在授权下复制到 `/home/user`；含 DB 备份与源码，删除前须确认已备份到持久盘 |
| 本报告与兄弟产物 `/tmp/p5-phase1/` | `/` overlay | 同上 | 同上；建议汇总后归档到持久盘项目 `reports/` 或 workspace 持久目录 |
| `runtime/python-venv`（正式共享 venv） | `/home/user` 持久盘 | 21 包冻结基线重启一致 | 持久；但属运行时制品，重建脚本与 requirements 须留档 |
| 根 overlay `/`、`/runtime/aio/app-data/...`（部分） | overlay / hpvs_fs 混合 | overlay 上层重启不保证；app-data 子目录为 hpvs_fs | 区分对待；应用数据不要写裸 overlay 路径 |
| 配额 | 无 quota/xfs_quota/repquota | N11 | 无系统级硬配额；应用层限流必需 |

---

## 5. 网络接入方案候选（仅设计，不实施）

| 方案 | 描述 | 利 | 弊 / 前提条件 |
|---|---|---|---|
| **W1. 公网直连（项目服务监听对外网卡）** | 项目 API/服务直接绑定非回环地址对外提供 HTTP | 链路最短、无额外代理层 | **当前不推荐且不具备前提**：环境无固定公网入站 IP/域名；项目端口未在平台反代登记；服务无独立 TLS；隔离能力缺失（§3）时直连放大暴露面；需平台开放入站端口、提供域名与证书、补齐鉴权/限流/隔离后方可评估 |
| **W2. 平台反向代理（经由 Caddy/Nginx 既有链路）** | 平台在其反代层把指定本地端口映射到对外虚拟主机（`nginx-server-port-proxy.conf` 的 `<port>-<host>` 规则模式）；项目服务保持 `127.0.0.1` | 复用平台既有 TLS、鉴权前置（forward_auth:8091）、连接管理；项目代码无需处理对外域名/证书；与 N6 边界一致 | 映射规则由平台配置，项目不能自行修改；须平台授权新增上游；项目服务仍需自身应用鉴权（反代不等于授权）；须先确认平台路由白名单、超时、请求体大小与 WebSocket/长连接支持；隔离与出站风险不因反代而消失 |
| **W3. 安全隧道（cloudflared/frp/ngrok/ssh reverse tunnel 等）** | 本机主动出站建立隧道到外部中继，对外暴露本地服务 | 可穿越无入站端口的网络环境；不必开放本机入站 | **当前环境无隧道客户端且无配置**；引入第三方中继即引入外部信任域；凭据管理、隧道生命周期、审计与隔离要求高；属于平台策略敏感项；若采用，须独立账号、最小权限、隧道进程与项目服务隔离、全链路审计，并获平台明确授权 |
| **W4. 仅内网 / 回环访问（当前基线形态）** | 所有项目服务监听 `127.0.0.1`，仅本机或平台回环链路内访问；对外能力按需最小开放 | 暴露面最小；与当前实测状态一致；符合 P4-C "网关优先、受控开放" 的演进方向；便于先完成核心 HTTP API、认证、权限、审计与白名单工具 | 不支持多设备直接访问；跨端访问须依托平台桌面/浏览器会话或 W2 代理；未来扩展时再按 W2 评估 |

**设计建议：** 近期维持 W4；核心 API、认证/权限/审计与白名单工具在回环内完成并通过验收；对外暴露需求明确后，优先评估 W2（平台反代 + 应用自身鉴权 + §3 隔离措施）；W3 仅在平台策略允许且隔离到位时作为补充；W1 暂不纳入路线。

---

## 6. 阻塞项与待授权事项（供阶段决策引用）

1. **隔离能力缺口**：无容器运行时、无沙箱工具、单一服务账号；开放第三方/命令类工具前须先落实 §3.2 路线评估与边界测试。
2. **2B/2C 源码与实验副本不在持久盘**：SSRF 网关实现、迁移脚本、实验 DB、测试结果 JSON 仅存于已清空的 /tmp；复用须按报告设计重新实现，并重新产出可运行测试证据。
3. **协议测试遗留项**：13 条 SDK 实现差异、5 条 Unverified 用例待补测；SDK 真实跨版本/第三方 Server 互通仅有模拟证据（2A 保留项）。
4. **规模与并发未验证**：2C 仅覆盖 MVP 单 Worker、有限多连接；多 Worker 并发、容量规模、长连接压测、HTTP/2、IPv6 真实 socket 路径、多跳重定向链、DNS 缓存策略等待补。
5. **供应链交付件待补齐**：锁文件可复现已有实验基线；正式发布前需补制品哈希/签名校验、完整 SBOM、OSV 复扫与许可证复核（原始 PyPI/OSV JSON 快照已随 /tmp 丢失）。
6. **产物持久性**：`/tmp/p5-cleanup-archive/` 与 `/tmp/p5-phase1/` 在 overlay 临时层；获得授权后应复制到 `/home/user` 持久盘并记录哈希基线。
7. **平台配置边界**：`/etc/mcp-vm`、`/opt/gem`、平台 Supervisor include 目录本次未做任何改动；未来如需反代上游或服务托管变更，属平台侧单独授权事项。

---

## 附录 A：监听套接字与进程清单（只读快照，2026-12-25）

### A.1 `ss -tlnp`（回环 / 通配分组）

| 本地地址:端口 | 进程（PID / 命令） | 归属判断 |
|---|---|---|
| `127.0.0.1:8118` | gost(pid 363) | 平台托管 |
| `127.0.0.1:18081` | gost(pid 363) | 平台托管 |
| `127.0.0.1:18080` | gost 配置 API（Caddyfile 注释：18080 已用于 GOST 配置 API） | 平台托管 |
| `127.0.0.1:8081` | 无 proc 可见 | 平台 nginx |
| `127.0.0.1:8091` | python-server(pid 583)，`/opt/python3.12/bin/python /usr/local/bin/python-server ... --mcp-config /opt/gem/mcp-hub.json` | 平台托管 |
| `127.0.0.1:8079` | 无 proc 可见（nginx，root 启动 pid 361） | 平台托管 |
| `127.0.0.2:443` / `127.0.0.2:80` | 无 proc 可见 | 平台域名劫持映射 |
| `127.0.0.1:6080` | 无 proc 可见 | 平台（VNC/noVNC 链路） |
| `127.0.0.1:10000` | mcp_vm_server(pid 53)，`/runtime/mcp_vm_server/mcp_vm_server --host 127.0.0.1 --port 10000` | 平台托管 |
| `127.0.0.1:9222` | chrome(pid 398) CDP | 平台托管 |
| `127.0.0.1:62987` | 无 proc 可见 | 平台 hook |
| `127.0.0.1:5900` / `[::1]:5900` | Xvnc(pid 369) | 平台托管 |
| `127.0.0.1:10080` | 无 proc 可见 | 平台 nginx |
| `[::1]:8079` | 无 proc 可见 | 平台 nginx |
| `*:10901` / `*:10900` | 无 proc 可见 | 平台 eth0 数据通道（169.254.112.63） |
| `*:8080` | caddy(pid 52)，`caddy run --config /etc/mcp-vm/Caddyfile` | 平台托管 |
| **18082 / 18083 / 18084 / 18085** | **未监听** | 项目服务（当前退出） |
| `127.0.0.1:8100` | 未监听 | 平台浏览器 MCP（mcp.disabled） |

### A.2 项目相关进程（uid=1234，项目注册表内）

当前为空：`runtime/pid/*.pid` 对应进程在 `/proc` 下不存在；API / Website / File-service / AI Center 均未运行。项目控制器 `runtime/pc_service.py` 设计上只管理注册表内服务，进程身份以 `/proc` 快照（argv + cwd）核验，不依赖 PID 文件存在性或裸 `kill -0`。

### A.3 平台进程（禁止触碰，仅记录）

root：dumb-init(1)、runtime-agent(2)、vm_runtime_hook(13/51)、supervisord(40/41/358)、gem.sh(50)、python3(104)、lark_hijack_pro(166)、nginx(361)。uid=1234 但 argv/路径属 `/etc/mcp-vm`、`/opt/gem`、`/runtime/aio`：caddy(52)、mcp_vm_server(53)、dbus-daemon(360)、start-origin-backend.py(362)、gost(363)、openbox(366)、Xvnc(369)、fcitx5(372)、websocat(384)、chrome 进程组(398/416/422/436/437/449/489/490/683/691/698/706/741)、tmux(556)、python-server(583)。
