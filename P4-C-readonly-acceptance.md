# P4-C 第一阶段 · 只读调查与基线保护验收报告

**项目：** Personal Cloud
**项目根目录：** `/home/user/personal-cloud`
**阶段：** P4-C 第一阶段（只读调查、架构设计、安全审查；不实施执行功能）
**AI Center 现状地址：** `127.0.0.1:18085`
**报告日期：** 2026-12-24（Asia/Shanghai，UTC+8）
**交付文件：** `reports/P4-C-readonly-acceptance.md`

---

## 1. 授权边界遵守声明

本轮任务**只授权**只读命令、源码阅读、依赖清单检查、数据库结构查看、权限与进程状态查看，以及四份报告的编写。以下禁止事项本轮全部遵守：

| 禁止事项 | 本轮执行情况 |
|---|---|
| 修改 P1、P2、P3、P4-A、P4-B 业务源码 | 未修改；基线校验和比对无差异（§6.1） |
| 修改 `runtime/pc_service.py` | 未修改；校验和纳入基线比对，无差异 |
| 修改现有 SQLite 数据库或执行迁移 | 未执行；数据库以 `mode=ro` 只读 URI 打开；无 DDL/DML；无迁移运行 |
| 修改任何 Token、密钥或配置文件 | 未修改；仅检查文件权限与字节数，未读取凭证内容 |
| 安装 Python、Node 或系统依赖 | 未安装、未升级、未卸载；venv 包清单与基线一致 |
| 引入 MCP SDK、LangGraph、APScheduler 等依赖 | 未引入；venv 实测无上述包 |
| 启动任何 MCP Server 或子进程 | 未启动；未派生子进程 |
| 发起外部 Provider 或 MCP 网络请求 | 未发起；未解析外部域名；未建立外部连接 |
| 开放公网、隧道、反向代理或新端口 | 未开放；个人云端口 18082–18085 当前均未监听 |
| 修改 Caddy、Nginx、Supervisor 或平台启动配置 | 未修改；平台配置文件未写入 |
| 执行 Shell 命令功能测试或任意代码执行测试 | 未执行；AI Center 应用内无 `subprocess`/`os.system` 导入（源码确认） |
| 删除、移动、覆盖现有文件 | 未删除/移动/覆盖；仅新增四份 `reports/P4-C-*.md` 报告 |
| 自动进入 P4-C 第二阶段或其他实施阶段 | 未进入；未编写业务实现代码 |

---

## 2. 实际检查范围（任务 §4.1 指定目录）

| 目录 | 检查内容 | 方式 |
|---|---|---|
| `apps/ai-center/app/` | 路由、服务、模型 Schema、配置、数据库、安全、脱敏、迁移源码 | 只读源码阅读 |
| `config/` | 密钥文件存在性、目录/文件权限、字节数（不读取内容） | 文件系统只读检查 |
| `data/sqlite/` | 数据库清单、表结构、记录数、schema 版本、完整性（只读 URI） | SQLite 只读查询 |
| `runtime/` | 服务控制器 `pc_service.py`、PID/快照、venv 包清单、示例 Supervisor 配置 | 源码阅读 + 文件系统只读检查 |
| `logs/` | 日志文件清单、大小、AI Center stderr 历史；未发现 Token 写入 | 文件系统只读检查 |
| `reports/` | P1–P4-B 既有报告与证据清单，用于对齐基线术语与结论 | 只读阅读 |

### 2.1 检查到的 AI Center 源码文件（52 个 Python 文件中的 ai-center 部分）

- 入口与配置：`app/main.py`、`app/config.py`、`app/database.py`、`app/security.py`、`app/masking.py`
- 迁移：`app/migrations/__init__.py`、`app/migrations/v1.py`
- 路由：`routes/system.py`、`providers.py`、`models.py`、`agents.py`、`permissions.py`、`runs.py`、`audit.py`、`_denied.py`
- 服务：`services/agents.py`、`models.py`、`providers.py`、`permissions.py`、`runs.py`、`audit.py`、`_common.py`
- Schema：`schemas/common.py`、`agents.py`、`models.py`、`permissions.py`、`providers.py`、`runs.py`

---

## 3. 证据等级定义（与 P4-B 验收口径一致）

| 等级 | 含义 |
|---|---|
| **实测通过** | 当前容器通过只读命令、SQLite 只读查询或文件系统检查直接验证 |
| **源码确认** | 阅读源码后确认的逻辑、结构与约束 |
| **配置确认** | 配置、权限、路径、快照、依赖清单、环境事实检查结果 |
| **设计推断** | 基于现有源码与任务目标的架构/安全判断；本轮未编码、未运行验证 |
| **尚未实现** | 任务排除或当前代码中不存在的能力 |
| **尚未验证** | 后续阶段运行时行为，本轮未实测 |

> 本轮未启动 AI Center，因此**没有 HTTP 接口实测项**；凡运行时行为（远程调用、工具执行、限流、审批、注入拦截）均标注**尚未验证**，不写成测试通过。

---

## 4. 检查命令、结果与证据等级

### 4.1 文件与目录枚举

| # | 命令 / 检查 | 目的 | 结果 | 证据等级 |
|---:|---|---|---|---|
| 1 | `find /home/user/personal-cloud -maxdepth 4 -type f` | 建立项目文件清单 | 枚举 apps、bootstrap、config、data、logs、reports、runtime；未发现 MCP/调度相关源码目录 | 实测通过 |
| 2 | `find apps/ai-center -type f` | 列出 AI Center 全部源码 | 入口、路由、服务、Schema、迁移、配置、安全、脱敏齐全；无独立 `requirements.txt`（复用共享 venv） | 实测通过 + 源码确认 |
| 3 | `ls -la data/sqlite/` | 查看数据库文件与权限 | `ai_center.db` 159744 字节、`-wal` 0 字节、`-shm` 32768 字节；`file_service.db` 存在；目录 `0700`，文件 `0600` | 配置确认 |

### 4.2 数据库只读检查（`mode=ro` URI，无写入）

| # | 检查 | 结果 | 证据等级 |
|---:|---|---|---|
| 4 | 只读连接 `ai_center.db`，查询 `sqlite_master` 表清单 | 业务表：`providers`、`models`、`agents`、`agent_permissions`、`agent_runs`、`run_steps`、`audit_logs`；另有 `schema_version` | 实测通过 |
| 5 | 各业务表记录数 | 七张业务表记录数均为 **0** | 实测通过 |
| 6 | `schema_version` | 版本 **1**，应用时间 `2026-12-24T08:06:23+00:00` | 实测通过 |
| 7 | `PRAGMA integrity_check` | 返回 **ok** | 实测通过 |
| 8 | `file_service.db` 表清单 | `schema_version`、`folders`、`files`、`audit_logs`、`sqlite_sequence`；结构未变 | 实测通过 |
| 9 | 迁移机制源码复核 | `init_db()` 每版本一个事务，失败 `ROLLBACK`；`schema_version` 与 DDL 同事务；v1 文件未被本轮触碰 | 源码确认 |

### 4.3 源码结构与安全机制复核

| # | 检查 | 结果 | 证据等级 |
|---:|---|---|---|
| 10 | 认证机制 | `security.require_auth`：Bearer 提取、`secrets.compare_digest` 常量时间比较；失败写审计；路由级 `Depends(security.require_auth)` | 源码确认 |
| 11 | 权限记录结构 | `agent_permissions(agent_id, resource_type, resource_id, permission_mode, constraints)`；唯一约束 `(agent_id, resource_type, resource_id)`；`resource_type` 枚举含 `mcp_tool`；FK `agent_id` ON DELETE CASCADE | 源码确认 + 实测（DDL 对照） |
| 12 | Run/Step 关联 | `agent_runs` 保存 Model/Provider 快照；`run_steps` 预留 `tool_id` 列与 `tool_call` 步骤类型；`input_hash` + 脱敏摘要 | 源码确认 |
| 13 | 审计机制 | `audit_logs` 追加式；服务层无删除接口；路由仅暴露 GET；无业务外键，元数据删除后历史保留 | 源码确认 |
| 14 | 脱敏实现 | `redact_mapping` 递归字典、不遍历列表；`redact_text` 正则 + 300 字符截断；`canonical_hash` SHA-256；数组内敏感字段覆盖不足（详见安全报告 §6.2） | 源码确认 |
| 15 | 出站能力现状 | AI Center 应用未导入 `subprocess`、`os.system`、`httpx`、`aiohttp`、`requests`、`urllib3`、`mcp`、`apscheduler`、`langgraph`；`validate_base_url` 仅校验 scheme/host/无 userinfo，不发起连接 | 源码确认 + 配置确认（venv 清单） |
| 16 | 功能开关 | `FEATURES`：`mcp_tools`、`knowledge_base`、`web_fetch`、`web_search`、`multi_agent_workflow`、`scheduled_tasks`、`real_model_calls`、`external_provider_connection` 均为 `False` | 源码确认 |
| 17 | 进程控制器 | `pc_service.py`：argv 数组、`shell=False`、`close_fds`、`start_new_session`；身份经 `/proc` 快照（starttime/cmdline/exe/cwd/pgid/sid/host/port）核验；不触碰平台 Supervisor/Caddy/Nginx | 源码确认 |

### 4.4 依赖清单检查（未安装、未修改）

| # | 检查 | 结果 | 证据等级 |
|---:|---|---|---|
| 18 | `pip list --format=freeze`（项目 venv） | 已装包见依赖报告 §1.3；无 `httpx`/`aiohttp`/`requests`/`urllib3`/`jsonschema`/`mcp`/`langgraph`/`apscheduler` | 实测通过 |
| 19 | 各服务 `requirements.txt` | API：fastapi、uvicorn；file-service：fastapi、uvicorn、python-multipart；website：复用 venv；AI Center 无独立 requirements | 配置确认 |

### 4.5 进程、端口与环境事实

| # | 检查 | 结果 | 证据等级 |
|---:|---|---|---|
| 20 | `ps` 进程扫描 | 未见个人云 uvicorn（18082–18085）进程；运行中的 supervisord / browser-supervisor / python-server 为平台既有进程，不属于 Personal Cloud 服务 | 实测通过 |
| 21 | PID 目录与快照 | 存在 `api.pid`、`file-service.pid` + 快照、`website.pid` + 快照；**无** `ai-center.pid` / `ai-center.snapshot.json`（AI Center 当前停止）；本轮未清理或改写任何 PID 文件 | 配置确认 |
| 22 | `ss -ltn` 端口监听 | 未见 18082/18083/18084/18085 监听；未新增端口 | 实测通过 |
| 23 | 操作系统 | `Ubuntu 22.04.5 LTS`（`/etc/os-release`） | 配置确认 |
| 24 | Python / Node | Python `3.12.11`（系统与 venv 一致）；Node `v22.24.0` | 实测通过 |
| 25 | CPU / 内存 / Swap | 4 逻辑 CPU；8128 MiB RAM；Swap **0** | 实测通过 |
| 26 | 用户身份 | `uid=1234(user) gid=1234(user) groups=1234(user)` | 实测通过 |
| 27 | Init / 容器 | PID 1 = `dumb-init`；`docker` 命令不存在；无 systemd 服务管理器运行 | 实测通过 |
| 28 | 密钥文件权限 | 三个 Token 文件均 `0600`，目录 `0700`；本轮仅记录字节数（各 44 字节），未读取、未打印内容 | 配置确认 |

---

## 5. 未检查 / 跳过事项及原因（任务 §4.1、§4.5、停止条件）

| # | 未检查项 | 跳过原因（约束依据） |
|---:|---|---|
| 1 | AI Center HTTP 接口功能测试（认证、CRUD、拒绝路径） | 本轮禁止启动服务；P4-B 验收报告已记录当时实测结果，本轮不重复运行 |
| 2 | 远程 MCP Server 连接、工具发现、调用行为 | 任务禁止启动 MCP Server、禁止外部网络请求；相关链路尚未实现 |
| 3 | SSRF 防护、DNS 重绑定、重定向、TLS 校验的运行时用例 | 出站网关尚未实现；本轮只做策略设计；有效性待第二阶段实测 |
| 4 | 工具参数/返回的注入拦截、脱敏递归、限流与超时运行时验证 | 执行面尚未实现；属第二阶段验收范围 |
| 5 | 数据库写入、迁移 v2、备份恢复演练 | 任务禁止修改数据库与执行迁移；迁移方案仅在架构报告中设计 |
| 6 | 第三方依赖安装、许可证联网核对、兼容性压测 | 任务禁止安装依赖；许可证与兼容性标注为待验证（见依赖报告） |
| 7 | 平台 Caddy/Nginx/Supervisor 配置内容深度审查 | 平台配置由平台管理，本轮不读取改写、不纳入修改范围；仅确认项目内示例配置 `runtime/supervisor/personal-cloud-example.conf` 未被写入 |
| 8 | 现有 website/file-service/api 运行态健康检查 | 本轮不启动、不重启既有服务；PID 快照状态按现状记录，未做清理 |
| 9 | 知识库、网页搜索、代码分析、多 Agent、定时任务能力 | 属后续阶段；本轮仅保留网关与适配器契约设计 |
| 10 | 凭证明文内容核对 | 安全约束要求不读取 Token/密钥内容；仅校验权限与存在性 |

---

## 6. 文件与数据库变更记录

### 6.1 基线完整性校验（实测）

- **方法：** 写入报告前，对 `apps`、`runtime`、`config`、`data` 下排除 venv 与 `.pyc` 的全部文件计算 SHA-256 基线；报告编写完成后再次计算并 `diff`。
- **结果：** 业务源码、配置与主数据库文件校验和**无差异**；唯一新增的 SQLite `-shm`/空 `-wal` 为只读打开时的运行时侧车（见 §6.2），不含持久化数据；未发生既有文件的修改、删除、移动或覆盖。
- **新增文件：** 仅四份报告：
  - `reports/P4-C-architecture-design.md`
  - `reports/P4-C-security-review.md`
  - `reports/P4-C-dependency-review.md`
  - `reports/P4-C-readonly-acceptance.md`（本报告）

### 6.2 数据库变更记录

| 检查项 | 结果 |
|---|---|
| 连接方式 | SQLite URI `mode=ro`（只读） |
| DDL / 建表 / 迁移 | 未执行；`schema_version` 仍为 **1** |
| DML / 插入 / 更新 / 删除 | 未执行；七张业务表记录数仍为 **0** |
| 完整性 | `integrity_check = ok` |
| WAL 文件 | 两个数据库 `-wal` 大小均为 **0 字节**；未产生持久化脏数据 |
| `file_service.db` | 主库文件 SHA-256 与基线一致；表结构与清单未变 |
| 只读侧车说明 | 以 `mode=ro` 打开 SQLite 时，运行时按需重建了 `-shm` 共享内存侧车并生成空 `-wal`（0 字节）；主库数据文件校验和未变，无 DDL/DML，无持久化内容写入 |
| 备份/恢复操作 | 未执行 |

### 6.3 依赖、配置与进程变更记录

| 项 | 结果 |
|---|---|
| venv 包安装/升级/卸载 | 无；包清单与基线一致 |
| `requirements.txt` 修改 | 无 |
| Token / 密钥 / 配置文件写入 | 无；权限保持 `0600` / 目录 `0700` |
| `runtime/pc_service.py` 修改 | 无（纳入校验和基线比对） |
| 新端口 / 隧道 / 反向代理 | 无 |
| 平台 Supervisor / Caddy / Nginx 配置修改 | 无 |
| 子进程 / MCP Server 启动 | 无 |
| 外部网络连接 / 域名解析 | 无 |

---

## 7. P1–P4-B 基线保护结果

| 基线对象 | 保护结果 | 证据 |
|---|---|---|
| P1 基础目录、运行环境、启动脚本（`bootstrap/`） | 未修改；校验和无差异 | §6.1 |
| P2 独立 FastAPI 核心 API（`apps/api/`） | 未修改 | §6.1；源码未触碰 |
| P3 Website 与 File Service（`apps/website/`、`apps/file-service/`） | 未修改 | §6.1；`file_service.db` 表清单未变（§4.2） |
| P4-A AI Center 架构设计与安全审查结论 | 报告基线保留；本轮结论与之一致，未推翻 | `reports/P4-A-acceptance-report.md`、`reports/P4-security-review.md` 只读复核 |
| P4-B 受限元数据骨架（`apps/ai-center/app/`、`data/sqlite/ai_center.db`） | 源码未改；数据库只读、记录数与版本不变、完整性 ok | §4.2、§6.1、§6.2 |
| P4-B 既有报告与证据目录（`reports/p4b-test-evidence/`） | 未修改、未覆盖 | §6.1 校验和比对 |
| 既有三套 Token | 文件存在、权限 `0600`、内容未读取未改写 | §4.5 第 28 项 |
| 进程身份与控制器 | `pc_service.py` 未改；未启动/停止任何既有服务 | §4.3 第 17 项、§4.5 第 20–21 项 |

**未发现 P1–P4-B 文件出现非预期变化。**

---

## 8. 停止条件触发情况（任务 §8）

| 停止条件 | 本轮是否触发 | 说明 |
|---|:--:|---|
| 需要修改现有业务文件才能继续 | 否 | 全部设计基于只读源码与现有结构 |
| 需要安装依赖才能验证 | 否 | 未安装；兼容性问题列入待验证 |
| 需要启动 MCP 子进程 | 否 | 未派生任何子进程 |
| 需要访问外部网络 | 否 | 无外部连接、无域名解析 |
| 需要修改数据库 | 否 | 只读连接；无 DDL/DML/迁移 |
| 发现 P1–P4-B 文件非预期变化 | 否 | 校验和比对无差异 |
| 现有服务身份或状态无法确认 | 否 | AI Center 停止状态由无 PID 文件、无监听端口、无进程三方一致确认；其余既有服务现状如实记录，未做身份改写 |
| 平台配置或权限边界与既有报告不一致 | 否 | 未发现冲突；平台配置未触碰 |

本轮**未触发**任何停止条件，检查在授权范围内完成。

---

## 9. 环境限制与边界声明（任务 §5）

| 环境事实 | 实测/背景 | 对架构的约束 |
|---|---|---|
| Ubuntu 22.04.5 容器 | `/etc/os-release` 实测 | 非完整 VPS；不假设宿主机管理权限 |
| Python 3.12.11 / Node 22.24.0 | 实测 | 后端依赖兼容性须以此版本为准 |
| 4 CPU / 8 GiB RAM / 无 swap | 实测 | 工具并发、响应大小、常驻内存必须配额控制 |
| 无 systemd、无 Docker | 实测 PID 1=`dumb-init`；`docker` 不存在 | 无平台级进程托管与容器隔离；STDIO 子进程不能视为沙箱 |
| 服务共用 UID/GID 1234 | 实测 `id` | 同 UID 共享信任域；不存在用户级文件隔离 |
| 平台管理 Caddy/Nginx/Supervisor | 任务背景 + 项目示例配置只读 | 应用层不修改平台启动与反向代理配置 |
| `/home/user` 容量不代表持久化配额；容器销毁后持久性需谨慎判断 | 任务背景声明 | 报告不假设数据持久化能力；备份与持久性属后续阶段验证项 |
| 新增服务默认仅 `127.0.0.1` | 现有 `config.py` `HOST=127.0.0.1` 配置确认 | 未来工具网关与适配器不绑定公网地址 |

---

## 10. 最终结论（任务 §9）

### 10.1 P4-C 架构是否可行

**可行（设计层面，运行时尚未验证）。** 现有 AI Center 的独立认证、独立 SQLite、追加式审计、Run/Step 关联、预留 `mcp_tool` 资源类型与 `tool_call` 步骤类型，可为 MCP Server 登记、工具版本/Schema 管理、细粒度授权与统一网关提供衔接基础。架构方向（管理面/执行面分离、统一 Tool Gateway、默认拒绝、版本与 Schema 绑定授权）与现有骨架兼容。

### 10.2 当前环境是否支持安全实施

**可在附加补偿控制下实施 MVP，但不能提供 OS 级隔离承诺。** 同 UID 1234、无 Docker、无 systemd、无 swap 的环境决定了：进程文件隔离、内存隔离、系统调用隔离、网络命名空间隔离均不可靠；应用层只能通过网关授权、出站防护、脱敏、限流与审计降低风险。远程 HTTP 方案把工具进程放在本容器之外，是当前环境下风险更可控的选择。

### 10.3 远程 HTTP 与 STDIO 哪种应优先

**优先远程 HTTP MCP；STDIO 后置，第三方 STDIO 默认禁用。** 远程面不占用本容器常驻进程，生命周期与网络风险可由统一出站网关集中管控；STDIO 在同 UID 下与主服务共享信任域，进程管理、凭证泄漏与自发网络风险高，且无 systemd/Docker 兜底。仅经严格审查的受信任本地工具可在后续阶段单独评估受控子集。

### 10.4 是否存在阻断性安全问题

- **当前代码阶段：无已发生的阻断性安全事件**——现有骨架未实现 Provider 调用、MCP、工具执行、子进程派生或外部网络连接。
- **进入第二阶段前必须关闭的高风险前置项：** 统一出站 SSRF 防护网关；版本/Schema 绑定的默认拒绝授权与高风险审批分离；不可信数据边界（注入与伪造状态防护）；递归脱敏与资源配额；调用明细与 Run/Step 关联的完整审计。
- **无法在应用层消除的残余风险：** 同 UID 共享信任域与缺少容器/进程隔离，须在架构与评审记录中明示并由决策方接受。

### 10.5 建议的 P4-C 第二阶段范围（MVP，须另行授权后实施）

**纳入：**

1. MCP Server（远程 HTTP）与工具/版本元数据登记；工具名、描述、参数 Schema、风险等级、Schema 哈希入库与审查状态。
2. Agent ↔ 工具细粒度授权表；绑定工具 ID + 版本 + Schema 哈希；默认拒绝；授权失效与复审状态。
3. 统一 Tool Gateway 检查骨架：身份、启用、注册、授权、Schema 校验、风险定级、次数/并发/超时/输入大小限制。
4. 远程 HTTP 适配器接入统一出站安全网关；Provider 未来出站共用同一策略。
5. 工具结果递归脱敏、截断、不可信标记；调用记录关联 Run/Step；追加审计。
6. 高风险工具审批数据模型与状态机（审批交互界面可后置）。

**推迟：** STDIO 适配器与本地子进程管理；知识库/网页/代码分析真实执行；多 Agent 编排与定时任务；执行面独立进程拆分；工具动态热更新与市场。

### 10.6 进入实施阶段前必须满足的前置条件

1. 架构、安全、依赖、数据库迁移方案经评审定稿；明确 MVP 范围与远程 HTTP 优先路线。
2. 新增迁移采用独立版本文件、单事务、失败回滚；不改写已应用的 v1 迁移；迁移前完成数据库备份。
3. 出站白名单与危险地址段校验规则（IPv4/IPv6/IPv4-mapped、DNS 重绑定、逐跳重定向、TLS、超时、响应大小、速率、失败降级）经测试用例验证。
4. 授权模型、风险等级、审批状态机、失效复审规则与子 Agent 权限交集约束定稿。
5. 凭证引用化存储方案确认；明文凭证不落库、不进日志/审计/响应。
6. 资源配额初始值（并发、次数、超时、响应字节、嵌套深度）确定并预留压测。
7. 候选依赖完成隔离安装验证、许可证核实、传递依赖与安全风险评估，版本锁定。
8. 验收用例覆盖越权拒绝、Schema 漂移拒绝、无审批拒绝、SSRF 拦截、注入不改变权限、脱敏无敏感字段、审计完整、限流与超时降级。
9. 书面确认不修改 P1–P4-B 业务源码、`runtime/pc_service.py`、现有数据库与平台配置。

### 10.7 本轮交付与状态

- **交付报告：** 架构设计、安全审查、依赖评估、本验收报告共四份，位于 `reports/`。
- **服务状态：** AI Center 未启动；无 MCP Server；无依赖安装；无数据库变更；未进入第二阶段；P1–P4-B 成果完整保留。

> （注：部分内容由豆包 AI 生成）