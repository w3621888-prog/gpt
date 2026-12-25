# Personal Cloud · P5 第一阶段综合总报告（报告 A–E）

- 报告日期：2026-12-25（Asia/Shanghai，UTC+8）
- 项目根：`/home/user/personal-cloud`
- 执行身份：`uid=1234(user) gid=1234(user)`；Python 3.12.11；Node v22.24.0；Ubuntu 22.04.5 LTS；无 sqlite3 CLI（使用 python3 `sqlite3` 模块，只读 URI 模式）
- 执行边界：**只读调查 + 受控清理 + 架构设计**。本轮未实施 P6 及以后任何开发；未安装依赖、未启停业务服务、未执行数据库迁移、未修改平台托管配置（`/etc/mcp-vm`、`/opt/gem`、平台 Supervisor include 目录）、未使用 `pkill`/`killall`。
- 输入依据：子报告 `A-p1-p2-inventory.md`、`B-p3-inventory.md`、`B-data-baseline.json`、`C-ai-center-cleanup.md`、`D-mcp-network-security.md`，台账 `/home/user/p5-cleanup-archive/MANIFEST.csv`（38 条记录）；与主协调人独立复核事实冲突时，以复核事实为准并在本报告注明。
- 产物：本文件为唯一新增交付物；项目其他源码、数据库、配置、用户数据保持只读。

## 状态图例（全文每个关键结论均带其一）

| 标签 | 含义 |
|---|---|
| **已实现** | 代码/脚本/目录在当前项目中真实存在并可被读取到 |
| **已验证** | 经命令、只读数据库查询、哈希比对或进程/端口复核确认其状态或完整性 |
| **仅设计** | 架构、表结构、API、路线图等草案；当前代码中不存在对应实现，不得视为已完成功能 |
| **尚未实现** | 当前代码、数据、运行态中明确不存在的能力 |
| **已清理** | 本轮受控清理动作已移除/隔离的 AI Center 专用组件 |
| **暂时保留** | 本轮按约束未删除、未移动，留待后续授权决策的对象 |

> 口径提醒：报告 D 全部内容为 **仅设计**；报告 E 全部内容为 **尚未实现（计划）**。本报告不出现任何 token 明文，仅记录 sha256 前缀。

---

# 报告 A：现有项目资产盘点

## A.0 环境基线（已验证）

| 项 | 实测值 | 状态 |
|---|---|---|
| 身份 | uid=1234 / gid=1234 / groups=1234 | 已验证 |
| 系统 | Ubuntu 22.04.5 LTS (jammy)，内核 6.6.95 x86_64 | 已验证 |
| 运行时 | Python 3.12.11；Node v22.24.0（npm 10.9.9，git 2.34.1） | 已验证 |
| 内存 / 交换 | 7.9 GiB RAM；Swap 0B | 已验证 |
| 磁盘 | 根 `/` 为 overlay，9.8G；`/home/user` 为独立持久挂载 `hpvs_fs`（fs-9fb67ab5ca44b2，约 10T，已用约 638M） | 已验证 |
| 容器 / init | 无 docker/podman/nerdctl/containerd/ctr；容器内无 systemd；无 cron 守护；PID 1 为 dumb-init | 已验证 |
| 沙箱工具 | 无 firejail/bubblewrap；`unshare -U`（含 mount/net）可用，但无 seccomp、无能力裁剪、无沙箱包装层 | 已验证 |
| 业务进程 / 端口 | 18082(api) / 18083(website) / 18084(file-service) / 18085(ai-center) **均无监听**；无项目 uvicorn/pc_service 进程；`runtime/pid/` 下 PID 与快照为陈旧残留 | 已验证 |
| 版本控制 | 项目不是 git 仓库，无版本控制兜底 | 已验证 |

## A.1 P1 基础环境

| 模块 | 文件位置 | 服务状态 | 数据库 | 依赖关系 | 可复用程度 | 当前问题 | 状态 |
|---|---|---|---|---|---|---|---|
| 目录约定 | `apps/`、`config/{app,secrets}`、`data/{cache,documents,sqlite,uploads}`、`logs/`、`runtime/{pid,supervisor,python-venv}`、`bootstrap/`、`backups/` | 目录存在；无运行服务 | 无 | 被各服务 config.py 引用 | 高 | `config/app/` 为空；`backups/` 为空；`data/cache`、`data/documents` 预留未用 | 已实现 |
| 共享 Python venv | `runtime/python-venv`（Python 3.12.11；fastapi 0.168.4、uvicorn 0.58.0、starlette 1.11.2、pydantic 2.14.4、uvloop 0.24.0、python-multipart 0.0.37、python-dotenv 1.2.4、PyYAML 6.0.5 等 21 个顶层包） | 未运行；venv 可正常 import fastapi | 无 | api、file-service、website 共用；ai-center 无独立 venv | 高 | 无锁文件、无 SBOM；MCP SDK 与 httpx 不在正式 venv；本轮未安装/升级任何包 | 已验证 |
| 配置 | 各服务 `app/config.py`（host/port/路径/DB 路径/token 文件引用）；`config/app/` 空目录 | 未运行 | 无 | token 以文件名引用，配置中不写值 | 中 | 配置硬编码于常量，未外置（无 env/配置文件覆盖）；缺集中配置与多环境默认值 | 已实现（分散实现） |
| Secrets | `config/secrets/`（目录 0700）；现存 `api_token.txt`、`file_service_token.txt`（各 44B，0600）；`ai_center_token.txt` 已清理（见报告 B） | 未运行；两现存 token 哈希与基线一致 | 无 | 各自被对应服务 security.py 读取；website 无 token | 中 | 单静态 token，无 TTL/轮换/撤销/作用域；每请求重读文件；明文不得进入报告/日志 | 已验证 |
| 日志 | `logs/`：bootstrap.log、api.stderr.log、api-foreground-test.log、file-service.stderr.log、website.stderr.log；ai-center 两份日志已归档 | 服务停止；stdout 全空（`--no-access-log`） | 无 | 由 bootstrap 脚本与 pc_service 写入 | 中 | 日志未轮转；只读动作未审计；stderr 仅启动/关闭 INFO，未见 traceback | 已验证 |
| 数据目录 | `data/uploads/files/`（空目录 `2026-12/`、`tmp/`，0 文件 0 字节）；`data/documents/` 空；`data/sqlite/` 两库；`data/cache/` 空 | 未运行 | file_service.db、ai_center.db（见 A.2/A.3） | file-service 依赖 uploads 与 file_service.db | 中 | 无上传文件；无文件类型策略；无系统配额工具（quota/xfs_quota/repquota 均不存在） | 已验证 |
| 备份目录 | `backups/` | 空目录 | 无 | 无代码引用 | 低（当前为空） | 无数据库导出、上传归档、备份校验与定时策略 | 尚未实现 |
| 启动/停止脚本 | `bootstrap/common.sh`、`start.sh`、`stop.sh`、`healthcheck.sh`、`file-service.sh`、`website.sh` | 本轮未执行启停 | 无 | start.sh 管理 API；file-service.sh/website.sh 转交 `runtime/pc_service.py` | 中 | healthcheck 仅覆盖 API；无自动拉起；脚本以 uid=1234 运行，未提权；未使用 pkill/killall | 已实现（部分缺口） |
| PID 与进程身份 | `runtime/pid/`：`api.pid`=1093、`file-service.pid`=1272、`website.pid`=1103；两份 `*.snapshot.json`；对应 `/proc/<pid>` 均不存在 | stale（陈旧残留），本轮未清理 | 无 | pc_service 用 PID 文件 + /proc 快照（starttime/cmdline/exe/cwd/pgid/sid/host/port）防 PID 复用 | 高 | 仅凭 PID 文件会误报存活；stale 清理依赖启动时顺带处理；进程 uid 已无法核实（进程不存在） | 已验证 |
| 服务控制器 | `runtime/pc_service.py`：注册 website(18083)、file-service(18084)；API(18082) 由 start.sh 管理；ai-center(18085) 条目已注释隔离；能力 status/start/stop/restart/health；`subprocess.Popen`（argv 数组、`shell=False`、`start_new_session=True`、stdin DEVNULL）；仅操作 `runtime/pid` 与 `logs` | 未运行；`py_compile` 通过 | 无 | 调用方仅 `bootstrap/file-service.sh`、`bootstrap/website.sh` | 高 | 控制器通用框架可作为未来 Server Core 服务管理参考；平台 Supervisor 模板 `runtime/supervisor/personal-cloud-example.conf` 为全注释模板，未被平台加载 | 已实现 |

## A.2 P2 核心 API（apps/api）

| 模块 | 文件位置 | 服务状态 | 数据库 | 依赖关系 | 可复用程度 | 当前问题 | 状态 |
|---|---|---|---|---|---|---|---|
| 源码骨架 | `apps/api/`：README.md(31)、requirements.txt(2)、`app/__init__.py`、`app/config.py`(42)、`app/main.py`(28)、`app/security.py`(58)、`app/routes/__init__.py`、`app/routes/health.py`(16)、`app/routes/system.py`(71)；合计约 250 行（含 README） | 未运行；端口 18082 无监听；PID 1093 stale | **无专属数据库**；无 sqlite 连接代码 | 依赖共享 venv；读取 `config/secrets/api_token.txt` | 中（框架可复用，业务能力薄） | 分层仅到 `routes/`；无 models/schemas/services/database/middleware；无 ORM；不能直接承担 Server Core 职责 | 已实现（骨架级） |
| 认证 | `app/security.py`：Bearer token 加载/惰性生成；`secrets.compare_digest` 常量时间比较；401 + `WWW-Authenticate: Bearer`；路由级依赖注入 | 未运行 | 无 | 被 system 路由器以 `Depends(require_auth)` 挂载；health 路由器无依赖 | 高（鉴权范式） | 单静态 token；无过期/轮换/作用域；每请求重读文件；`/docs`、`/openapi.json`、`/health`、根路径不鉴权；无限流；loopback 绑定为主要缓解 | 已实现（存在加固缺口） |
| 路由 | `GET /`（公开，元信息）；`GET /health`（公开）；`GET /api/status`（鉴权：uptime/Python/CPU/内存/磁盘）；`GET /api/info`（鉴权：版本/系统/模块/运行模式）；`/docs`、`/openapi.json`（FastAPI 内置） | 未运行 | 无 | 挂载于 `app/main.py` | 中 | 无全局 `/api/v1` 前缀；版本号仅体现在响应 `api_version`；无统一错误处理器、无 CORS、无请求日志中间件 | 已实现 |
| 配置与 Token | `app/config.py` 常量：127.0.0.1:18082、服务名、版本 0.1.0、`RUN_MODE="local-loopback"`、`ENABLED_MODULES=["health","system"]`；token 文件持久化、长期有效 | 未运行 | 无 | 不读环境变量 | 中 | 缺配置外置；token 删除后才会重新生成；多实例共享同一 token 文件 | 已实现（轮换/过期缺失） |
| 可观测性 / 错误处理 | 无自定义 `exception_handler`、无 CORSMiddleware、无请求日志中间件；uvicorn `--no-access-log`；系统端点仅返回非敏感信息；源码与响应不输出 token | 未运行 | 无 | — | 低 | 缺结构化请求日志、统一错误响应模型、审计日志；接入统一网关前需补齐 | 尚未实现（当前薄弱） |

**API 作为新架构 Server Core 基础的评估（仅设计判断）**：可直接复用 FastAPI 装配方式、配置路径隔离、Bearer + 常量时间比较、loopback 绑定约束、系统信息采集（/proc/meminfo、shutil.disk_usage、uptime）、PID/进程身份校验思路；需改造配置外置、路由版本化、鉴权扩展、统一错误处理与请求日志、跨服务健康聚合；缺失服务注册与生命周期管理、备份/恢复接口、审计存储与查询、用户/权限模型、配置管理接口、数据库与迁移管理。

## A.3 P3 文件服务（apps/file-service）与网站服务（apps/website）

### A.3.1 file-service（18084）

| 模块 | 文件位置 | 服务状态 | 数据库 | 依赖关系 | 可复用程度 | 当前问题 | 状态 |
|---|---|---|---|---|---|---|---|
| 源码结构 | `apps/file-service/`：README.md、requirements.txt（fastapi 0.168.4 / uvicorn 0.58.0 / python-multipart 0.0.37）、`app/{__init__,main,config,security,database,storage}.py`、`app/routes/{__init__,files,folders}.py`；9 个 Python 文件 | 未运行；端口 18084 无监听；PID 1272 stale | `data/sqlite/file_service.db`（WAL；integrity ok；files=0、folders=0、audit_logs=18、schema_version=1；sha256 `b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc`；mtime 2026-12-24 14:10） | 依赖共享 venv；读取 `config/secrets/file_service_token.txt`；物理文件落 `data/uploads/files/` | 高（安全机制可复用） | 单一全局工作区；单 token 全局放行；缺项目级授权/配额；缺重命名/复制/移动/在线编辑/搜索/批量操作/版本历史/分享链接；无扩展名/MIME 黑白名单 | 已实现 |
| 认证 | Bearer；`compare_digest`；缺失/方案不符/不匹配 → 401；业务路由逐路由注入 `require_auth`；仅 `GET /health` 公开 | 未运行 | 审计在 `audit_logs` | 与 api 鉴权同范式 | 高 | 无缓存失效处理；多用户改造时需替换凭证体系 | 已实现 |
| 文件 / 文件夹路由 | `GET /api/files/usage`；`GET /api/files`；`GET /api/files/{file_id}`；`POST /api/files/upload`(201)；`GET /api/files/{file_id}/download`；`DELETE /api/files/{file_id}`；`GET /api/folders`；`GET /api/folders/folder/{folder_id}`；`POST /api/folders`(201)；`DELETE /api/folders/folder/{folder_id}`（含子项/文件 → 409） | 未运行 | files / folders / audit_logs | storage.py 承担文件名清洗、路径解析、配额检查、临时落盘、物理删除 | 高 | 未实现重命名、复制、移动、文本编辑、搜索；下载/列表/详情等只读动作未写审计；无操作者/IP/请求 ID 字段（单用户本地设计） | 已实现 |
| 路径安全 | `resolve_store_path()`：拒绝空路径与绝对路径；resolve 后检查 `root in candidate.parents`；`candidate.is_symlink()` → 400；启动期 `validate_boundaries()` 扫描 UPLOAD_ROOT 拒绝既有符号链接；`safe_filename()` NFKC 规范化、控制字符替换、长度限制；`stored_name = uuid4().hex + ext`，display_name 不触达文件系统；目录 0700、文件 0600、临时文件 0600 | 代码层已实现；本轮未做渗透测试 | 元数据在 files 表 | config.py / storage.py | 高 | 改造多项目根时须沿用同一 resolve + 父级检查模式；folder_id 仅关联数据库文件夹，不拼接文件系统路径 | 已实现 |
| 上传限制 | 单文件 50 MiB（先校验声明大小，落盘按 1 MiB 分块累计，超限删临时文件并 413）；全局配额 1 GiB（`used_bytes = SUM(files.size_bytes)`，超限 413）；临时 `.part` 失败路径清理、不计配额；无扩展名/MIME 限制 | 未运行 | 配额由 files.size_bytes 求和 | database.py 事务：`BEGIN IMMEDIATE` 内文件夹校验 → 配额复核 → 移动临时文件 → 插入文件行 → 审计；异常回滚并清理残留 | 中 | 类型策略缺失；配额为全局单项目口径；无系统配额兜底 | 已实现 |
| 审计 | `audit_logs`：audit_id(自增主键)、action、object_type、object_id、detail、result、created_at；记录 upload/delete(create_file)、create_folder、delete_folder；result 当前均 success | 未运行；18 条历史测试动作残留 | 追加型表 | 与 DB 事务同提交 | 中 | 只读动作未审计；无 actor/project_id/请求 ID；历史 18 行对应已删除的测试文件/文件夹，是否归档待确认 | 已验证 |

### A.3.2 website（18083）

| 模块 | 文件位置 | 服务状态 | 数据库 | 依赖关系 | 可复用程度 | 当前问题 | 状态 |
|---|---|---|---|---|---|---|---|
| 静态站点 | `apps/website/`：`app/{__init__,main,config}.py`；`public/index.html`(597B)、`public/css/style.css`(882B)、`public/js/app.js`(205B)、`public/images/cloud.svg`(209B)；public 合计 **4 文件、1893 字节** | 未运行；端口 18083 无监听；PID 1103 stale | 无 | 纯 StaticFiles 挂载 `/`（html=True）；无后端 API、无上传/写接口、不依赖 file-service 或数据库 | 中（页面壳可复用，前端能力空白） | `js/app.js` 无 fetch/XHR/WebSocket、无后端 API 调用；当前为 landing/status 展示页；无多页面结构 | 已实现 |
| 边界校验 | config.py 启动期校验 public 目录不逃逸 website 根并拒绝符号链接；安全响应头 | 未运行 | 无 | — | 中 | 前端数据契约、聚合 API 通路尚未实现 | 已实现 |

## A.4 P4-B AI Center（已清理；盘点结论保留供追溯）

> 现状：`apps/ai-center/` 源码目录已不存在（33 个 Python 文件，清理前合计 90,374 字节，已删除；见报告 B）。下列结论来自清理前盘点（子任务 C）与归档元数据；源码正文副本未恢复（缺口披露见报告 B.3）。

| 模块 | 文件位置（清理前） | 服务状态 | 数据库 | 依赖关系 | 可复用程度 | 当前问题 | 状态 |
|---|---|---|---|---|---|---|---|
| AI Center 源码（33 文件） | `apps/ai-center/app/{config,database,main,masking,security}.py`、`migrations/`、`models/`、`routes/`（agents/audit/models/permissions/providers/runs/system/_denied）、`schemas/`、`services/`（agents/audit/models/permissions/providers/runs/_common） | 清理前即未运行；18085 无监听；清理后源码移除 | `data/sqlite/ai_center.db`（8 业务表全 0 行，schema_version=1，integrity ok；暂保留原位，见 A.5） | 无跨包 import；不被 api/file-service/website/agent/mcp 引用；独立 token；无独立 venv | 低–中（基础模式可参考，专用业务层废弃） | 所有功能开关（real_model_calls、external_provider_connection、mcp_tools、knowledge_base、web_fetch、multi_agent_workflow、scheduled_tasks）均为 False；无外部 Provider 调用、无出站请求、无 shell 执行 | 已清理 |
| A 类（通用基础模式） | `security.py`、`database.py`、`masking.py`、`services/audit.py`、`services/_common.py` | 已清理 | — | 认证、审计、DB、脱敏基础实现模式 | 中（作为未来服务设计参考；源码正文需重新检出，哈希可校验） | 源码正文随临时层丢失，仅有路径/行数/字节/sha256 元数据 | 已清理（元数据留存） |
| B 类（可改造复用骨架） | `routes/system.py`、`schemas/common.py`、`database.py` 迁移版本框架 | 已清理 | — | 骨架结构可迁移 | 中 | 当前绑定 ai-center 路径/端口/服务名，需改造后复用 | 已清理（元数据留存） |
| C 类（确定废弃专用） | Provider/Model/Agent 配置、权限元数据、Run/Step 记录层、迁移 v1 AI 元数据表 DDL、config.py/main.py/models 占位包、专用 token、专用日志、控制器 ai-center 注册条目 | 已清理 | ai_center.db 空骨架暂保留 | P1–P3、bootstrap、runtime 其他服务均不依赖 | 低 | AI Center 专用能力，在目标架构中不复活为同一服务；Agent/Gateway/Task 能力由报告 D 的新模块承接 | 已清理 |

### A.4.1 P4-B 分类结论（A/B/C）

| 分类 | 组件 | 处置口径 | 状态 |
|---|---|---|---|
| A 通用基础模式（可参考复用） | security.py、database.py、masking.py、services/audit.py、services/_common.py | 元数据/哈希归档；作为认证、审计、DB、脱敏的设计参考 | 已清理（元数据留存） |
| B 可改造复用 | routes/system.py、schemas/common.py、database.py 迁移版本框架 | 骨架结构迁移到新服务时重构，不沿用路径/端口/服务名 | 已清理（元数据留存） |
| C 废弃专用 | Provider/Model/Agent 配置、权限元数据、Run/Step 记录层、v1 AI DDL、占位包、token、日志、控制器注册条目 | 源码 33 文件备份台账后删除；token 与日志归档；控制器条目注释隔离 | 已清理 |

## A.5 P4-C MCP 研究资产（盘点；正式项目侧尚未实现）

| 模块 | 文件位置 | 服务状态 | 数据库 | 依赖关系 | 可复用程度 | 当前问题 | 状态 |
|---|---|---|---|---|---|---|---|
| 正式 MCP / Agent 占位 | `apps/mcp/`、`apps/agent/`（均空目录；无源码、无依赖锁、无 SBOM） | 未运行 | 无 | 正式 venv 不含 mcp/httpx | 低（仅目录预留） | 正式 `.py/.sh/.json` 中 mcp/tools/list/JSON-RPC/streamable-http/sse 关键词命中 0；无 MCP SDK、无 stdio/tools/list/JSON-RPC/SSE/streamable-http 实现 | 尚未实现 |
| 持久盘实验环境 | `/home/user/.doubao/agent_mode/workspace/p4c-stage1c/`：隔离 venv-v2（mcp 2.4.1 + mcp-types 2.4.1）、锁文件、SBOM（28 组件，partial/reconstructed）、离线 wheelhouse（28 wheel + 哈希校验）、51 条协议测试（符合规范 33 / SDK 实现差异 13 / Unverified 5）、证据 A/B/C/E、重启后哈希全匹配基线 | 实验环境留存；非项目运行服务 | 实验 DB 与正式库隔离；正式库零变更 | SDK 内部传输栈（httpx2/httpcore2）与业务出站经典 httpx 0.29.0 两套栈分离 | 中–高（作为未来 Adapter 的依赖基线、协议回归集与设计链参考；不得并入正式共享 venv） | 13 条 SDK 差异、5 条 Unverified 待补测；SDK 真实跨版本/第三方 Server 互通仅有模拟证据；SBOM 为 partial 重建；原始 PyPI/OSV JSON 快照随 /tmp 丢失 | 已验证（实验代码，未进生产基线） |
| P4-C 验收结论 | `reports/P4-C-2A…`、`2B…`、`2C…`、`2A-2C-final-acceptance.md` | 研究结论留档 | — | 2A 依赖与协议 Conditional Go（15/15）；2B SSRF 网关 Conditional Go（49 pass / 0 fail / 2 unverified）；2C 数据库迁移 Conditional Go（正常迁移 + 10 类故障注入 + 备份恢复通过；规模容量、多 Worker 并发未验证） | 中（防护矩阵与设计链可复用；可运行源码已不在持久盘） | 三份均为有条件通过，**非生产放行**；2B/2C 源码、脚本、fixtures、实验 DB、结果 JSON 原在 /tmp 已清空；复用对象是报告设计，不是可运行源码 | 已验证（报告结论） |

## A.6 复用清单汇总

### A.6.1 可直接复用（已实现 / 已验证机制）

- 目录与路径约定：`apps/<service>`、`config/{app,secrets}`、`data/{cache,documents,sqlite,uploads}`、`logs`、`runtime/{pid,supervisor,python-venv}`。
- 共享 venv 模式与锁定版本口径（fastapi/uvicorn/pydantic/uvloop/multipart 等）。
- Secrets 文件权限模型：目录 0700、token 文件 0600、内容不入日志/响应/报告；Bearer + `compare_digest` 鉴权依赖写法。
- 进程管理思路：PID 文件 + /proc 快照身份校验（starttime/cmdline/exe/cwd/pgid/sid/host/port），防 PID 复用；仅按 PID 文件停止，禁用 pkill/killall；平台进程隔离注释与代码边界。
- file-service 安全机制：resolve 根目录限定 + 符号链接拒绝、UUID 存储名隔离、配额事务一致性、0700/0600 权限、追加审计表、PID 快照身份校验。
- 系统信息采集：/proc/meminfo 内存、shutil.disk_usage 磁盘、进程 uptime；loopback（127.0.0.1）绑定原则。
- 脚本化健康检查骨架（目录 → venv → PID → HTTP /health，退出码语义）。
- FastAPI 装配与路由拆分方式；`schema_version` 表约定用于数据库迁移版本追踪。
- MCP 实验资产：依赖定型版本口径、锁文件格式、协议测试用例、SSRF 防护设计链、迁移与恢复设计结论、SDK 迁移对照表（详见报告 D.7）。

### A.6.2 需改造

- **配置外置**：常量硬编码于各 config.py；需支持环境变量/配置文件、多环境默认值与覆盖顺序。
- **路由版本化**：引入统一前缀 `/api/v1`，区分公开健康检查与管理接口。
- **鉴权加固**：token 轮换/过期、多凭据或作用域（admin/read-only/agent）、鉴权信息可审计；token 不必每请求重读文件。
- **进程编排统一**：API 由 start.sh 管理、website/file-service 由 pc_service 管理；收敛为同一服务管理入口；healthcheck 覆盖全部在管服务。
- **错误处理与日志**：统一异常处理器、结构化请求/业务日志、日志轮转、敏感字段脱敏规则固化。
- **多项目工作区**：file-service 单一 FILE_STORE 需引入 project_id → 独立根目录映射；项目级 ACL/角色；项目级配额；Schema 增加 project_id 与外键/唯一约束。
- **历史状态清理**：stale PID 文件/快照的识别与清理流程纳入正式运维步骤。
- **DB 访问层规范**：Server Core 自建库时明确连接管理、只读/读写边界、迁移流程，并与现有 ai-center/file-service 库解耦。

### A.6.3 缺失能力（当前代码/数据中不存在）

- 服务注册表与服务发现；服务启动/停止/重启/状态聚合的管理 API；跨服务健康汇总与依赖关系展示。
- 备份/恢复：`backups/` 为空，无数据库导出、上传文件归档、备份校验与定时策略。
- 审计日志的服务端存储与查询接口；操作者/项目/请求 ID 字段。
- 用户、角色、权限模型；多操作者区分；Agent 独立凭证与项目级授权。
- 配置管理、功能开关、密钥轮换的管理接口；业务数据模型层（models/schemas/services）与数据库迁移工具链。
- API 限流、CORS 策略、请求追踪（trace/request id）；面向 website 前端的聚合 API 与契约。
- 自动拉起/崩溃重启机制（无 Supervisor 集成、无 systemd、容器内无 init 服务管理业务进程；无 cron）。
- 任意命令/第三方工具执行的 OS 级隔离（无容器运行时、无沙箱包装、单一服务账号）。
- MCP Adapter、Agent Gateway、Task Execution Engine、Application Manager、Web Admin 多页面前端（均见报告 D，仅设计）。

---

# 报告 B：旧功能清理记录

## B.1 清理动作汇总（台账 `MANIFEST.csv`，38 条：1 表头 + 33 deleted + 3 moved + 1 commented + 1 skipped）

| 清理对象 | 原始路径 | 原因 | sha256（前缀） | 备份位置 | 清理前后状态 | 可恢复性 | 状态 |
|---|---|---|---|---|---|---|---|
| AI Center 源码（33 个 Python 文件，按目录汇总；逐文件路径/行数/字节/完整 sha256 见 MANIFEST.csv） | `apps/ai-center/app/__init__.py`、`config.py`、`database.py`、`main.py`、`masking.py`、`security.py`、`migrations/{__init__,v1}.py`、`models/__init__.py`、`routes/{__init__,_denied,agents,audit,models,permissions,providers,runs,system}.py`、`schemas/{__init__,agents,common,models,permissions,providers,runs}.py`、`services/{__init__,_common,agents,audit,models,permissions,providers,runs}.py` | C 类 AI Center 专用元数据服务；P1–P3 / bootstrap / runtime 其他服务无 import；无独立 venv | 各文件见 MANIFEST.csv（如 config.py `831717d3…`、database.py `dd21e6c9…`、main.py `ac7a3830…`、security.py 见台账）；清理前合计 90,374 字节 | `/home/user/p5-cleanup-archive/apps/ai-center/SOURCE-BACKUP-NOTE.md`（仅元数据与哈希，未放置伪造源码） | 清理前 33 文件存在；清理后 `apps/ai-center/` 目录已移除 | **路径/行数/大小/sha256 可校验；源码正文需从 P4-B 受控版本重新检出；仅凭哈希无法还原正文** | 已清理 |
| AI Center 入站 Token | `config/secrets/ai_center_token.txt`（44B，0600） | C 类独立 token；仅 ai-center config.py 引用；服务已退役 | `c61f508673cb2632…`（明文不记录） | `/home/user/p5-cleanup-archive/config/secrets/ai_center_token.txt.meta`（基线哈希元数据） | 清理前存在；清理后原位移除 | **明文不可恢复**；复用须重新生成新 token（0600，目录 0700） | 已清理 |
| AI Center stdout 日志 | `logs/ai-center.stdout.log`（0B） | C 类运行时产物 | `e3b0c44298fc1c14…`（空文件哈希） | `/home/user/p5-cleanup-archive/logs/ai-center.stdout.log` | 清理前存在；清理后原位移除 | 可还原（空文件） | 已清理（归档） |
| AI Center stderr 日志 | `logs/ai-center.stderr.log`（1,392B；四次 uvicorn 启停记录，无 token） | C 类历史运行记录 | `2a3a29656b9776ce…` | `/home/user/p5-cleanup-archive/logs/ai-center.stderr.log` | 清理前存在；清理后原位移除；已按会话捕获内容重建（字节数与清理前一致） | 可还原 | 已清理（归档） |
| 控制器注册条目 | `runtime/pc_service.py`（14,627B；ai-center Service 块，端口 18085） | 通用框架保留；仅注释隔离 ai-center 条目；website/file-service 原样保留 | 改动前副本 `249c129987d01006…` | `/home/user/p5-cleanup-archive/runtime/pc_service.py.orig`（改动前完整副本；`py_compile` 通过；解析出 website/file-service/ai-center 三个活动注册项） | 清理前活动条目；清理后整段注释，附 P5 清理标记与恢复说明；活动注册仅剩 website、file-service | 用 `.orig` 可整文件回滚；或取消注释恢复条目；改动后须重新 `py_compile` | 已清理（注释隔离，通用代码保留） |
| AI Center 数据库 | `data/sqlite/ai_center.db`（159,744B；8 业务表全 0 行，schema_version=1，integrity ok；sha256 `038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9`；mtime 12-24 16:06） | 任务硬性禁止删除/移动；空元数据骨架，待用户确认 | 原位库 `038a6bf1aca670f3…`；在线备份 `40dd53cf54db1e5b…`（`…/db/ai_center.db.backup-20261225-092012`，159,744B，integrity ok） | Online Backup API 副本：`/home/user/p5-cleanup-archive/db/ai_center.db.backup-20261225-092012` | 原位保留未删；备份库可独立打开校验；原库未改 | 备份库可独立校验；如替换主库须先关闭相关连接，避免覆盖正在使用的主库 | 暂时保留（仅在线备份） |

## B.2 未清理项及原因

| 项目 | 处置 | 原因 | 状态 |
|---|---|---|---|
| `data/sqlite/ai_center.db`（及 WAL/SHM 运行时产物） | 仅在线备份，原位保留 | 任务禁止删除/移动；空元数据骨架；仍需用户确认后再决定是否归档移走 | 暂时保留 |
| `runtime/python-venv`（共享虚拟环境） | 完整保留，未改动 | api、file-service、website 共用；删除会破坏 P1–P3 运行；ai-center 无独立 venv | 暂时保留 |
| `apps/mcp/`、`apps/agent/`（空占位目录） | 保留 | 任务禁止；属未来 MCP/Agent 模块预留 | 暂时保留 |
| `reports/`（历史报告与测试证据） | 保留 | 任务禁止；历史决策、防护矩阵与回滚依据 | 暂时保留 |
| P1–P3 源码、`file_service.db`、两个现存 token、uploads/documents/website 静态文件 | 保留；基线 sha256 复核一致 | 业务代码、数据库与用户数据 | 暂时保留（已验证未变） |
| `runtime/pid/` 中 api/file-service/website 的 PID 文件与快照 | 保留；本轮未启动/停止任何服务 | 非 ai-center 产物；stale 识别与清理留待后续授权阶段 | 暂时保留 |
| 控制器通用身份核验、PID/快照、健康检查代码 | 保留 | 被 website、file-service 复用；不属于 AI Center 专用运行组件 | 已实现（保留） |
| `bootstrap/` 全部脚本 | 保留；仅语法校验（`bash -n` 通过） | 无 ai-center 专用脚本；P1–P3 启动链路依赖 | 已实现（保留） |
| 平台托管组件（`/etc/mcp-vm`、`/opt/gem`、平台 Supervisor include、gost/Caddy/Nginx） | 只读观察；未修改、未 reload、未重启 | 平台边界；项目不得自行改写 | 暂时保留（外部边界） |

## B.3 `/tmp` 临时层事件、源码正文恢复缺口与恢复路径（重要披露）

### B.3.1 事件经过

首轮清理完成后，备份曾置于独立临时层 `/tmp/p5-cleanup-archive`，报告置于 `/tmp/p5-phase1`。两次 shell 调用之间 `/tmp` 被清空（根 overlay 临时层，非独立持久挂载），导致首轮归档与报告副本丢失。本次在持久盘 `/home/user/p5-cleanup-archive/` 重建归档。

| 资产 | 持久恢复状态 | 说明 | 状态 |
|---|---|---|---|
| `ai_center.db` 在线备份 | 完整可恢复 | Online Backup API 副本，159,744B，integrity ok，8 表结构完整，业务表全 0，schema_version=1 | 已验证 |
| 控制器改动前副本 `pc_service.py.orig` | 完整可恢复 | 由当前注释版反推重建；`py_compile` 通过；解析出 website/file-service/ai-center 三个活动注册项 | 已验证 |
| AI Center 日志 | 已按捕获会话内容重建 | stdout 空文件；stderr 1,392B（与清理前同字节数）；四次 uvicorn 启停记录；无 token | 已验证 |
| AI Center Token | 仅哈希留存，明文不可恢复 | 基线 sha256 `c61f508673cb…`，44B，0600；服务已退役且未被 P1–P3 引用；如需复用须重新生成 | 已清理（缺口） |
| 33 个 AI Center 源码文件 | **正文副本未恢复；元数据与哈希完整留存** | MANIFEST.csv 保留原始路径、行数、字节数、清理前 sha256；哈希无法还原源码正文；归档 `SOURCE-BACKUP-NOTE.md` 明示缺口，未放置伪造源码 | 已清理（缺口） |

### B.3.2 恢复路径（仅说明，本轮未执行恢复）

1. **源码**：从 P4-B 实施阶段的受控版本重新检出到 `/home/user/personal-cloud/apps/ai-center/`；逐文件用 MANIFEST.csv 中的 sha256 校验路径、行数、字节与哈希一致。目标架构中该服务不复活；仅当需要追溯历史实现时才检出。
2. **Token**：不尝试恢复明文；需要时重新生成新 token，写入 `config/secrets/ai_center_token.txt`（0600，目录 0700），并纳入轮换流程。
3. **日志**：按需从归档还原 `logs/ai-center.*.log`。
4. **控制器**：用 `runtime/pc_service.py.orig` 覆盖，或取消注释 ai-center 条目；改动后重新 `py_compile`。
5. **数据库**：原库未动；如需使用备份副本，关闭相关连接后再替换。
6. **流程改进建议（仅设计）**：项目应纳入 git 版本控制（当前不是 git 仓库，无版本控制兜底）；唯一副本不得存放于 `/` overlay 或 `/tmp`；备份目录应指向持久盘 `/home/user`。

## B.4 回滚指引（仅供后续授权使用；本轮未执行回滚）

1. 源码：从 P4-B 受控版本重新检出，MANIFEST 哈希逐文件校验。
2. Token：重新生成（不恢复旧明文）。
3. 日志：从 `/home/user/p5-cleanup-archive/logs/` 按需还原。
4. 控制器：`pc_service.py.orig` 覆盖，或取消注释条目；改动后 `py_compile`。
5. 数据库：原位库未改；备份副本在关闭连接后替换。
6. 回滚属独立授权动作：本轮未启动、未停止任何业务服务，回滚前须先确认端口与 PID 状态，避免误杀复用 PID。

---

# 报告 C：数据安全报告

> 方法：数据库以 `file:<path>?mode=ro`（uri=True）只读打开，仅执行 `SELECT` 与 `PRAGMA integrity_check / journal_mode`；未执行 CREATE/INSERT/UPDATE/DELETE/VACUUM/迁移。文件哈希为 SHA-256 分块读取；Token 比对仅输出 unchanged 布尔与哈希前缀，不回显明文。

## C.1 逐项验证结果

| # | 验证对象 | 结果 | 证据 / 数值 | 可验证性 | 状态 |
|---|---|---|---|---|---|
| 1 | P1–P3 文件完整性 | 目录与源码结构与子报告一致；P1–P3 全部 Python 文件 `py_compile` 通过；`bootstrap/*.sh` `bash -n` 通过；共享 venv 可正常 import fastapi 0.168.4 | 子任务 C §6.2；本轮目录清单复核 | 代码可编译、结构可读；运行行为未在本轮启动验证 | 已验证（静态层） |
| 2 | `file_service.db` 完整性与数据量 | integrity_check = ok；journal_mode = WAL；`-wal` 大小 0；files=0、folders=0、audit_logs=18、schema_version=1；sha256 `b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc`；mtime 2026-12-24 14:10 | 只读 SQLite 查询；哈希直接对主文件计算 | 完整性、行数、哈希均可复核；运行时并发一致性未在多 Worker 场景验证 | 已验证 |
| 3 | 现存两个 Token 未变 | `api_token.txt` sha 前缀 `2193108ddfcdab4edc…`；`file_service_token.txt` sha 前缀 `b0bf62669220ab50…`；unchanged=true；各 44B，0600，owner user:user | B-data-baseline.json `tokens[]`；本轮 `sha256sum` 前缀复核 | 哈希与基线一致；token 明文未读取、未记录；轮换/过期机制是否有效无法在静态层面验证 | 已验证（哈希未变） |
| 4 | 网站静态文件未丢 | public 4 文件齐全：index.html(597B, `85d1c621f7dd7…`)、css/style.css(882B, `0a0c86294a4ebbe…`)、js/app.js(205B, `a279f60f5d9444dd…`)、images/cloud.svg(209B, `c7bb27d18e461b25…`)；合计 1,893B；引用资源均存在 | baseline.json `website_public[]` | 文件存在性、大小、哈希可复核；页面渲染行为未在本轮浏览器验证 | 已验证 |
| 5 | uploads / documents 无变化 | `data/uploads/files/` 0 文件、0 字节（仅空目录 `2026-12/`、`tmp/`）；`data/documents/` 为空 | baseline.json `uploads[]`/`documents[]`；本轮 `find … -type f` 复核 | 空集可复核；历史是否曾有文件仅能由 audit_logs 18 行间接推断 | 已验证 |
| 6 | 关键配置未变 | `config/app/` 为空；各服务配置内嵌于 `app/config.py`；本轮未修改任何配置文件；无环境变量覆盖层 | baseline.json `configs[]`（空）；本轮只读 | 文件存在与内容可读；配置在多环境下的覆盖行为尚未实现，无从验证 | 已验证（零写入） |
| 7 | 平台托管配置未被修改 | `/etc/mcp-vm`（supervisord.conf、supervisord.proxy.conf、Caddyfile）、`/opt/gem`、平台 Supervisor include 目录仅读取 grep；项目 `runtime/supervisor/personal-cloud-example.conf` 为注释模板，未被平台加载；本轮无 reload/restart | 子任务 D N6；本轮未执行任何平台写操作 | 平台侧运行态是否被其他进程改动，不在本项目可观测范围；本会话对平台边界为零写入 | 已验证（本会话零写入） |
| 8 | `ai_center.db` 备份与原位状态 | 原位库保留：8 业务表 providers/models/agents/agent_permissions/agent_runs/run_steps/audit_logs 全 0 行，schema_version=1，integrity ok，sha256 `038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9`，mtime 12-24 16:06；在线备份 `…/db/ai_center.db.backup-20261225-092012`（159,744B，sha `40dd53cf54db1e5b…`，integrity ok，行数与源库一致） | 只读查询；备份库独立打开校验 | 备份完整性可复核；备份是否满足未来恢复场景（版本兼容、时间点恢复）尚未演练 | 已验证 |
| 9 | stale PID / 端口现状 | `api.pid`=1093、`file-service.pid`=1272、`website.pid`=1103；对应 `/proc/<pid>` 不存在；`ss -ltn` 无 18082/18083/18084/18085 监听；无项目 uvicorn/pc_service 进程；无 ai-center 残留 PID/快照 | 子任务 A §1.2、B §二、D A.1；本轮端口复核 | PID 复用风险只能在下次启动时由控制器快照校验防护；本轮未清理 PID 文件 | 已验证（运行态已失效） |

## C.2 已验证 vs 无法验证（边界说明）

**已验证（本轮有命令/查询/哈希证据）**

- 两数据库完整性（integrity_check=ok）、表行数、主文件 sha256、WAL 大小为 0。
- 两个现存 token 哈希与基线一致；文件权限 0600、目录 0700。
- 网站 4 个静态文件存在、大小、哈希；uploads/documents 为空。
- 项目端口全部未监听；PID 文件对应进程已退出。
- 本会话对项目业务文件、数据库、配置、平台托管配置为零写入；未安装依赖、未启停服务、未执行迁移。

**无法在本轮静态调查中验证（须在后续授权运行阶段补测）**

- 服务启动后的运行行为、响应正确性、并发与内存峰值；多 Worker / 长连接压测。
- token 轮换/过期/撤销流程的有效性；鉴权绕过的渗透测试。
- 备份在真实恢复场景下的可用性（版本兼容、时间点恢复、备份校验闭环）。
- 平台反代（若未来接入）下的鉴权前置、超时、请求体大小、WebSocket/长连接支持。
- 文件服务类型策略（扩展名/MIME）缺失所对应的实际风险暴露；当前仅 loopback 绑定与配额、大小限制作为缓解。
- 2B/2C 实验结论在正式代码上的复现（可运行源码已不在持久盘，须按报告设计重新实现并产出测试证据）。

## C.3 安全基线风险提示（仅现状记录，不代表已实施缓解）

1. 单静态 token、无过期/轮换；对外开放或多用户化前须改造凭证体系。
2. 未鉴权端点（/health、/、/docs、/openapi.json）当前依赖 loopback 绑定隔离；经网关暴露前须明确可对外端点范围。
3. 上传无扩展名/MIME 限制；无系统配额工具；应用层大小/数量限流是当前唯一口径。
4. 只读动作未写审计；审计表缺 actor/project_id/请求 ID。
5. 无容器/沙箱/第二服务账号；当前不得开放任意命令执行、第三方 STDIO MCP Server 常驻子进程或可自由指定可执行文件的工具（详见报告 D.8）。

---

# 报告 D：新架构设计（全部为 **仅设计**；当前代码中不存在对应实现）

> 本章所有模块、表结构、端点、隔离路线、页面与网络方案均为草案，不构成已完成功能；任何实现须在报告 E 对应阶段获得授权后进行。设计中心原则：**HTTP API 为核心，MCP 为可选适配层；认证、授权、业务规则、审计在核心侧共享，Adapter 不重复权限与文件逻辑；不存在第二条绕过核心鉴权/授权的执行路径。**

## D.1 总体架构图（仅设计）

```
                         ┌──────────────────────────────┐
                         │          Web Admin            │  (静态前端, 仅管理界面)
                         └───────────────┬──────────────┘
                                         │ HTTPS/本地 HTTP（仅设计的接入方式见 D.10）
                                         ▼
┌──────────────────────────────────────────────────────────────────────┐
│                          Server Core（核心服务，HTTP API /api/v1）      │
│  认证 · 项目授权 · 操作权限 · 统一错误模型 · 审计落表 · 系统状态聚合      │
└───────────────┬──────────────────────────────┬────────────────────────┘
                │                                │
   ┌────────────┼────────────┬─────────────┐      │
   ▼            ▼            ▼             ▼      ▼
File Manager  Project Manager  Application Manager  Task Execution Engine
(文件元数据/存储) (项目/成员/配额)   (应用注册表/配置)   (白名单执行器/任务状态/日志)
                └────────────┬──────────────────────────────┘
                             ▼
                     Agent Gateway（Agent 凭证签发、项目级授权、调用路由、审计）
                             ▲
        ┌────────────────────┴────────────────────┐
        │ HTTP API(/api/v1) 直连（外部 Agent）      │ MCP Streamable HTTP（可选适配层）
        └────────────────────┬────────────────────┘
                             ▼
                    MCP Adapter（仅协议翻译：JSON-RPC/工具名 ↔ 核心 HTTP 调用；
                             不做授权决策、不缓存敏感凭证、不直接访问文件系统）
                             └──────────────► 同一套核心业务服务（File/Project/Application/Task）
```

约束（仅设计口径）：MCP Adapter 与外部 Agent 直连 HTTP API 经过同一套核心鉴权与授权；文件访问、任务提交、审计写入只由核心业务服务执行；Adapter 不开放独立文件路径访问或独立命令执行。

## D.2 模块职责与边界（仅设计）

| 模块 | 职责 | 边界（不负责什么） | 对现有代码的关系 |
|---|---|---|---|
| Server Core | 统一 HTTP API 入口；认证依赖注入；项目/操作权限校验；统一异常与错误响应；请求 ID；系统状态聚合；审计写入调度 | 不直接读写用户文件；不执行业务工具；不承载前端页面 | 以 apps/api 骨架与鉴权范式为基线重构（A.2） |
| File Manager | 文件/文件夹元数据、物理存储、配额、路径安全（resolve 根限定 + 符号链接拒绝 + UUID 存储名）、上传/下载/列表/详情/删除、后续补齐重命名/移动/复制/搜索 | 不做项目授权决策（仅接受核心传入的项目上下文）；不提供公开文件链接 | 复用 file-service storage/database/security 模式，改造为多项目工作区（A.3.1） |
| Project Manager | 项目实体、成员与角色、项目级配额、项目工作区根映射、项目归档/删除策略 | 不管理 Agent 凭证（归 Gateway）；不管理应用运行态（归 Application Manager） | 新建；借鉴 folders 自引用外键与审计表口径 |
| Application Manager | 应用/可执行单元注册表、配置元数据、启用状态、版本与描述；不承载 AI 模型配置与编排 | 不做模型 Provider 管理；不做对话编排；不直接执行任务（提交给 Task Engine） | 新建；替代已清理 AI Center 的 Provider/Model/Agent 配置层定位，但不复活原表 |
| Agent Gateway | Agent 独立凭证签发与哈希存储；项目级授权（工具/资源/操作）；调用路由；调用明细与审计关联；撤销与过期 | 不实现 MCP 协议（归 Adapter）；不内置工具实现；不缓存明文凭证 | 新建；参考归档 ai-center `agent_permissions`/`audit_logs` 设计思路（源码正文需重新检出） |
| Task Execution Engine | 任务提交、状态机（排队/运行/成功/失败/取消）、执行记录与日志、超时/并发/资源限制、结果回收 | 不开放任意 shell 命令；不直连出站第三方网络（出站走受控网关，后续阶段评估）；不绕过授权 | 新建；隔离路线见 D.8 |
| MCP Adapter | MCP Streamable HTTP 接入；工具清单暴露；JSON-RPC 与核心 HTTP 调用互转；入参出参 Schema 校验；错误分类映射 | 不做授权决策；不重复文件路径安全逻辑；不缓存 token/密钥；不常驻 STDIO 第三方 Server（隔离达标前） | 新建；依赖基线参考 p4c-stage1c（A.5） |
| Web Admin | 8 个管理页面（D.9）；调用核心 HTTP API；响应式 | 不含 AI 聊天、模型管理、Agent 编排页面；不内置直连文件系统的脚本 | 以 website 静态壳为起点重建前端结构 |

## D.3 服务关系与请求链路（仅设计）

统一请求链路（所有入口——Web Admin、外部 Agent HTTP、MCP Adapter——共用）：

1. **认证**：请求携带凭证（Bearer 或 Agent 凭证）；核心认证依赖校验签名/哈希；失败返回 401，不泄露凭证信息。
2. **项目授权**：解析目标 project_id；校验调用方是否为该项目成员或持有项目级 Agent 授权；未授权 403。
3. **操作权限**：按资源类型（file/folder/project/application/task）与动作（read/write/delete/execute）校验最小权限；参数 Schema 校验。
4. **安全执行**：File Manager 执行文件操作；Task Engine 按白名单执行器提交任务；全程路径限定在项目工作区根内。
5. **结果返回**：统一响应模型（数据/分页/错误码/请求 ID）；敏感字段脱敏；不返回物理存储路径以外的内部信息。
6. **审计**：追加审计记录（actor_type、actor_id、project_id、action、resource_type、resource_id、result、detail_hash、detail_summary、request_id、created_at）；审计追加型，不物理删除历史主表。

## D.4 API 设计初稿（仅设计；统一前缀 `/api/v1`）

> 鉴权列：`Core` = Server Core 认证 + 项目授权；`Public` = 仅健康检查；`Agent` = Agent Gateway 凭证 + 项目授权。"复用"列标注对现有 file-service / api 代码模式的承接。

### D.4.1 系统与健康

| 方法 | 路径 | 鉴权 | 说明 | 复用现有模式 |
|---|---|---|---|---|
| GET | `/health` | Public | 服务名、版本、运行状态；不含敏感信息 | 复用 api `routes/health.py`、file-service `main.py` /health |
| GET | `/api/v1/system/status` | Core | uptime、Python 版本、CPU、内存、磁盘、在管服务健康聚合 | 复用 api `routes/system.py` 采集口径；扩展跨服务聚合 |
| GET | `/api/v1/system/info` | Core | 版本、运行模式、启用模块、schema 版本 | 复用 api `routes/system.py` info 模式 |

### D.4.2 文件（File Manager）

| 方法 | 路径 | 鉴权 | 说明 | 复用现有模式 |
|---|---|---|---|---|
| GET | `/api/v1/projects/{project_id}/files/usage` | Core/Agent | 项目配额用量（used/total/remaining/单文件上限） | 改造 file-service `/api/files/usage` 为项目维度 |
| GET | `/api/v1/projects/{project_id}/files` | Core/Agent | 文件列表（可按 folder_id 过滤） | 改造 file-service `routes/files.py` 列表 |
| GET | `/api/v1/projects/{project_id}/files/{file_id}` | Core/Agent | 文件元信息详情 | 改造 file-service 详情端点 |
| POST | `/api/v1/projects/{project_id}/files/upload` | Core/Agent | 上传（multipart，可选 folder_id）；项目内配额校验 | 复用 storage.save_upload 事务模式；项目根隔离改造 |
| GET | `/api/v1/projects/{project_id}/files/{file_id}/download` | Core/Agent | 下载（FileResponse，display_name 作为下载名） | 复用 file-service 下载模式 |
| DELETE | `/api/v1/projects/{project_id}/files/{file_id}` | Core/Agent | 删除元数据行 + 物理文件；审计 | 复用 storage.delete_stored_file + 审计 |
| GET | `/api/v1/projects/{project_id}/folders` | Core/Agent | 根目录内容（文件夹 + 文件） | 改造 file-service `routes/folders.py` |
| GET | `/api/v1/projects/{project_id}/folders/{folder_id}` | Core/Agent | 指定文件夹内容 | 改造 file-service 文件夹详情 |
| POST | `/api/v1/projects/{project_id}/folders` | Core/Agent | 创建文件夹（name 校验，可选 parent_id） | 复用 file-service 创建文件夹模式 |
| DELETE | `/api/v1/projects/{project_id}/folders/{folder_id}` | Core/Agent | 删除空文件夹；含子项/文件 → 409 | 复用 file-service 删除文件夹模式 |
| PATCH | `/api/v1/projects/{project_id}/files/{file_id}` | Core | 重命名（**新增能力**） | 新建；沿用路径安全与事务一致性模式 |
| POST | `/api/v1/projects/{project_id}/files/{file_id}/copy` | Core | 复制（**新增能力**） | 新建 |
| POST | `/api/v1/projects/{project_id}/files/{file_id}/move` | Core | 移动（**新增能力**） | 新建 |
| GET | `/api/v1/projects/{project_id}/files/search` | Core | 名称/元数据搜索（**新增能力**） | 新建；先限定项目范围 |

### D.4.3 项目（Project Manager）

| 方法 | 路径 | 鉴权 | 说明 | 复用现有模式 |
|---|---|---|---|---|
| GET | `/api/v1/projects` | Core | 当前调用方可见项目列表 | 新建 |
| POST | `/api/v1/projects` | Core | 创建项目（名称、配额、描述）；初始化项目工作区根 | 新建；目录 0700 权限口径参考 file-service config |
| GET | `/api/v1/projects/{project_id}` | Core/Agent | 项目信息、成员、配额、状态 | 新建 |
| PATCH | `/api/v1/projects/{project_id}` | Core | 更新项目配置/配额 | 新建 |
| DELETE | `/api/v1/projects/{project_id}` | Core | 归档/软删除；历史主表不物理级联删除 | 新建；参考审计追加保留口径 |
| GET | `/api/v1/projects/{project_id}/members` | Core | 成员与角色列表 | 新建 |
| POST | `/api/v1/projects/{project_id}/members` | Core | 添加成员/角色（owner/admin/member/read-only） | 新建 |
| DELETE | `/api/v1/projects/{project_id}/members/{member_id}` | Core | 移除成员 | 新建 |

### D.4.4 应用（Application Manager）

| 方法 | 路径 | 鉴权 | 说明 | 复用现有模式 |
|---|---|---|---|---|
| GET | `/api/v1/applications` | Core | 应用注册表列表 | 新建 |
| POST | `/api/v1/applications` | Core | 注册应用（名称、类型、版本、配置元数据、启用状态） | 新建；不存放明文密钥 |
| GET | `/api/v1/applications/{app_id}` | Core | 应用详情 | 新建 |
| PATCH | `/api/v1/applications/{app_id}` | Core | 更新配置/版本/启用状态 | 新建 |
| DELETE | `/api/v1/applications/{app_id}` | Core | 停用并移除注册记录（保留审计关联） | 新建 |

### D.4.5 Agent 凭证与授权（Agent Gateway）

| 方法 | 路径 | 鉴权 | 说明 | 复用现有模式 |
|---|---|---|---|---|
| POST | `/api/v1/agents/credentials` | Core | 为 Agent 签发独立凭证；仅存哈希，不返回可还原明文；一次性展示 secret | 新建；替代归档 ai-center 单 token 模式 |
| GET | `/api/v1/agents` | Core | Agent 列表与状态 | 新建 |
| GET | `/api/v1/agents/{agent_id}` | Core | Agent 详情（不含凭证哈希原值以外的敏感信息） | 新建 |
| DELETE | `/api/v1/agents/{agent_id}` | Core | 撤销 Agent 凭证；关联授权失效 | 新建 |
| GET | `/api/v1/agents/{agent_id}/grants` | Core | Agent 在各项目的授权列表 | 新建；参考归档 agent_permissions 思路 |
| POST | `/api/v1/agents/{agent_id}/grants` | Core | 授予项目级授权（项目、可访问资源/动作、约束、有效期） | 新建；授权绑定资源 + 版本/约束口径 |
| DELETE | `/api/v1/agents/{agent_id}/grants/{grant_id}` | Core | 撤销单项授权 | 新建 |

### D.4.6 任务（Task Execution Engine）

| 方法 | 路径 | 鉴权 | 说明 | 复用现有模式 |
|---|---|---|---|---|
| POST | `/api/v1/projects/{project_id}/tasks` | Core/Agent | 提交任务（白名单工具/应用 + 参数 Schema + 项目上下文）；返回 task_id | 新建；隔离约束见 D.8 |
| GET | `/api/v1/projects/{project_id}/tasks` | Core/Agent | 任务列表（状态/时间/结果摘要过滤） | 新建 |
| GET | `/api/v1/projects/{project_id}/tasks/{task_id}` | Core/Agent | 任务状态与结果摘要 | 新建 |
| GET | `/api/v1/projects/{project_id}/tasks/{task_id}/logs` | Core/Agent | 任务执行日志（分页；敏感字段脱敏） | 新建；日志保留期见 D.5 |
| POST | `/api/v1/projects/{project_id}/tasks/{task_id}/cancel` | Core/Agent | 请求取消（终态集合约束；不强制 kill 进程名通配） | 新建；控制器仅按任务 PID/身份快照停止 |

### D.4.7 审计与系统配置

| 方法 | 路径 | 鉴权 | 说明 | 复用现有模式 |
|---|---|---|---|---|
| GET | `/api/v1/audit` | Core | 审计记录查询（actor/project/action/时间/结果过滤；分页） | 新建；存储口径参考 file-service `audit_logs` 追加模式 |
| GET | `/api/v1/settings` | Core | 系统设置（功能开关、配额默认值、保留期） | 新建；当前 config 内嵌常量需外置（A.6.2） |
| PATCH | `/api/v1/settings` | Core | 更新设置；变更写入审计 | 新建 |

## D.5 数据库设计初稿（仅设计；本轮不执行迁移）

> 基线：在现有 `file_service.db`（files / folders / audit_logs / schema_version）之上演进；新表建议归入核心元数据库，与归档 `ai_center.db` 解耦。所有 DDL 为草案；迁移须沿用单版本事务、迁移前备份、失败回滚、schema_version 记录口径（参考 P4-C 2C 设计结论，源码需重新实现）。

### D.5.1 现有表演进（file_service.db 基线）

| 表 | 现状 | 演进草案（仅设计） | 索引 / 外键 | 保留期 |
|---|---|---|---|---|
| `files` | file_id, folder_id, display_name, stored_name, rel_path, size_bytes, mime_type, created_at, updated_at | 增加 `project_id`；与项目工作区根对应；display_name 仅入库不触达文件系统 | FK folder_id → folders(folder_id) ON DELETE RESTRICT；FK project_id → projects(project_id)；索引(project_id, folder_id) | 文件删除后元数据可按策略归档；审计行保留 |
| `folders` | folder_id, parent_id, name, created_at, updated_at | 增加 `project_id`；自引用父目录 | FK parent_id → folders(folder_id) ON DELETE RESTRICT；FK project_id → projects；索引(project_id, parent_id) | 同文件策略 |
| `audit_logs` | audit_id, action, object_type, object_id, detail, result, created_at | 扩展 actor_type、actor_id、project_id、request_id、detail_hash、detail_summary、ip_or_host；detail 存脱敏摘要/哈希，不存明文 token | 索引(project_id, created_at)、(actor_id, created_at)、(action, created_at) | 追加型；不物理删除；按保留期归档（草案：在线保留 ≥180 天，归档另存） |
| `schema_version` | version, applied_at | 沿用；每次迁移记录版本与应用时间 | PK version | 永久 |

### D.5.2 新增表草案

| 表名 | 关键字段 | 索引 | 外键 | 保留期 |
|---|---|---|---|---|
| `projects` | project_id PK, name, description, quota_bytes, status(active/archived), workspace_root, created_at, updated_at, archived_at | 索引(status, created_at) | — | 软删除归档；业务历史不级联物理删除 |
| `project_members` | member_id PK, project_id, principal_type(user/agent), principal_id, role(owner/admin/member/read-only), granted_at, granted_by, revoked_at | 唯一(project_id, principal_type, principal_id)；索引(project_id) | FK project_id → projects | 撤销后保留记录供审计追溯 |
| `agents` | agent_id PK, name, description, status(active/revoked), last_seen_at, created_at, updated_at | 索引(status, created_at) | — | 撤销后保留；profile 与凭证分离 |
| `agent_credentials` | credential_id PK, agent_id, hash_method, credential_hash, salt, created_at, rotated_at, revoked_at, last_used_at | 索引(agent_id, revoked_at) | FK agent_id → agents ON DELETE RESTRICT | 凭证只存哈希、不可逆；撤销记录保留；历史凭证不物理删除 |
| `agent_grants` | grant_id PK, agent_id, project_id, resource_type, resource_id, permission_mode, constraints(JSON), valid_from, valid_until, revoked_at, created_at | 索引(agent_id, project_id)；唯一(agent_id, project_id, resource_type, resource_id) | FK agent_id → agents；FK project_id → projects | 撤销后保留 |
| `applications` | app_id PK, name, app_type, version, description, config(JSON, 不含明文密钥), enabled, created_at, updated_at | 索引(enabled, name) | — | 停用记录保留，关联任务审计不失效 |
| `tasks` | task_id PK, project_id, submitted_by(actor_type/actor_id), app_id, tool_name, input_summary, status(queued/running/succeeded/failed/cancelled), started_at, finished_at, result_summary, error_category, error_message, concurrency_slot, created_at | 索引(project_id, status, created_at)；索引(submitted_by, created_at) | FK project_id → projects；FK app_id → applications | 任务记录按保留期归档；日志见 task_logs |
| `task_logs` | log_id PK, task_id, step_order, level, message_summary, detail_hash, created_at | 索引(task_id, step_order) | FK task_id → tasks ON DELETE RESTRICT | 与任务同保留期；消息存摘要/哈希，不存敏感明文 |
| `settings` | key PK, value(JSON), description, updated_at, updated_by | — | — | 当前值可更新；变更入审计 |

### D.5.3 数据库约束口径（仅设计）

- 外键 ON DELETE RESTRICT 为主；历史主表不物理删除、无级联删除；授权与历史记录在主体停用后仍可追溯。
- 凭证只存哈希（如 `hash_method`、`credential_hash`、`salt` 字段草案）；不存明文、不存可逆加密密钥；token/密钥不进入审计 detail、任务日志或响应。
- 外部工具执行不纳入数据库事务；事务边界仅覆盖元数据与审计写入（沿用 P4-C 2C 设计结论）。
- 本轮不创建上述任何表、不执行迁移、不改动现有两库。

## D.6 Agent 认证与权限模型（仅设计）

1. **独立凭证**：每个 Agent 一张凭证；核心签发后 secret 仅一次性展示，凭证表（`agent_credentials`）只保存哈希、哈希方法与盐值；不可还原；Agent 档案（`agents`）与凭证分离存储。
2. **项目级授权**：Agent 默认无任何项目访问；经 `agent_grants` 授予项目内资源（文件/文件夹/应用/任务）与动作模式（read/write/execute 等）；授权可设有效期，过期自动失效。
3. **最小权限**：授予范围限于完成任务所需资源；任务提交限定白名单工具与项目上下文；参数经 Schema 校验；禁止 Agent 自行指定物理路径或任意可执行文件。
4. **凭证不入日志**：认证失败与调用记录只记 agent_id/结果/摘要；authorization 头、secret、密钥不写入审计、任务日志、响应或报告。
5. **审计字段**：actor_type=agent、actor_id=agent_id、project_id、action、resource_type/resource_id、result、request_id、created_at；授权变更（授予/撤销/过期）单独审计。
6. **轮换与撤销**：凭证支持重新签发与撤销；撤销后关联授权立即失效；历史调用审计保留。

## D.7 MCP 适配方案（仅设计）

### D.7.1 工具到核心服务映射（9 个工具）

| MCP 工具 | 对应核心 API / 服务 | Adapter 职责 | 不重复实现的逻辑 |
|---|---|---|---|
| `list_projects` | Project Manager `GET /api/v1/projects` | 项目列表结果转 MCP 工具响应；分页封装 | 授权判断由核心完成；Adapter 不维护项目清单缓存 |
| `get_project_info` | Project Manager `GET /api/v1/projects/{project_id}` | 项目元数据映射为结构化内容 | 项目成员/配额校验在核心 |
| `list_files` | File Manager `GET /api/v1/projects/{project_id}/files`（含 folders） | 文件/文件夹清单映射 | 路径安全、配额、文件夹归属校验在核心 |
| `read_file` | File Manager 文件详情 + 下载链路（项目范围内） | 文件内容/元数据映射；大小上限与分页 | 根目录 resolve、符号链接拒绝、UUID 存储名隔离在核心 |
| `write_file` | File Manager 上传/写入链路（项目范围内） | 入参 Schema 校验；调用核心写接口 | 文件落盘、事务一致性、配额、权限 0600/0700 在核心 |
| `create_directory` | File Manager `POST /api/v1/projects/{project_id}/folders` | 目录名与父目录参数映射 | 目录命名清洗、父级存在性校验在核心 |
| `execute_task` | Task Engine `POST /api/v1/projects/{project_id}/tasks` | 工具名 + 参数转任务提交；返回 task_id | 白名单校验、隔离执行、超时/并发限制在核心 |
| `get_task_status` | Task Engine `GET /api/v1/projects/{project_id}/tasks/{task_id}` | 状态机结果映射 | 状态终态约束、错误分类在核心 |
| `get_task_logs` | Task Engine `GET /api/v1/projects/{project_id}/tasks/{task_id}/logs` | 日志分页与脱敏摘要映射 | 日志脱敏、保留期在核心 |

### D.7.2 Adapter 边界与实验资产复用

- Adapter **只做协议翻译**（MCP JSON-RPC / tools/list / tools/call ↔ 核心 HTTP 调用）；不做授权决策、不直接访问文件系统、不连接独立数据库、不缓存敏感凭证。
- 复用 p4c-stage1c 实验资产（A.5）：定型 `mcp 2.4.1 + mcp-types 2.4.1` 版本口径；锁文件格式；51 条协议测试作为回归基线（先消除 13 条 SDK 差异、补测 5 条 Unverified）；SDK 迁移对照表用于版本升级；共存证据仅证明同进程可共存，不代表可上线。
- Adapter 使用独立 venv，不与正式共享 venv 混装；上线前补齐制品哈希/签名校验、完整 SBOM、OSV 复扫与许可证复核。
- 授权绑定工具/资源标识 + 版本/约束；Schema Hash 变化生成新版本，旧授权不自动覆盖；加载授权时校验一致性，不一致置 stale 拒绝。

## D.8 任务执行隔离方案（仅设计；本轮不开放任意命令执行）

### D.8.1 当前隔离能力结论（已验证现状）

- 全部项目服务与可能的工具子进程共享 `uid=1234/gid=1234`；同 UID 不构成进程隔离，文件访问权限边界与主服务相同。
- cwd、路径前缀检查、Bearer Token 认证解决"谁调用了 API"，**不等于 OS 级隔离**；不能据此承诺被调用进程看不到本机文件、环境变量或出站网络。
- 无 docker/podman/nerdctl/containerd/ctr；无 firejail/bubblewrap；unshare 用户命名空间可用但无 seccomp、无能力裁剪、无沙箱包装。
- 本轮及隔离达标前，**不得开放**：任意 shell 命令执行、第三方 STDIO MCP Server 常驻子进程、可自由指定可执行文件的工具、绕过出站网关的进程级网络访问。

### D.8.2 分阶段路线（仅设计；每阶段含前置条件与验证方法）

| 阶段 | 形态 | 机制要点 | 前置条件 | 验证方法 |
|---|---|---|---|---|
| 近期：白名单最小权限执行器（路线 C） | 不执行任意命令；工具集为白名单内固定函数/受控适配器；参数 Schema 校验与类型约束；无 shell 拼接；单次任务超时、并发信号量、结果体积上限、调用审计；敏感环境变量不下发工具进程 | 工具能力清单与风险分级；入参/出参 Schema；错误分类与脱敏；审计表与调用明细；内存/连接回收策略；出站（若需要）走统一受控网关 | 核心鉴权/项目授权/审计已落地；白名单工具边界经评审；任务状态机与日志表就绪 | 跨工具参数注入测试；超时/并发/体积限制测试；审计完整性检查；敏感环境变量不出现在子进程环境；误调白名单外工具被拒绝 |
| 中期：独立 Linux 用户/组 + 目录 ACL/配额（路线 A） | 工具执行器分配独立 uid/gid、独立 home 与 umask；主服务与执行器分账号；文件按目录属主/权限隔离；执行器仅经受控 IPC（回环 Unix socket 或本地端口 + 凭据）接收任务 | 平台允许新建服务账号（useradd 可行性已核对，需授权）；独立账号文件所有权与目录权限方案；执行器降级启动方式；审计记录执行者账号 | 近期白名单执行器稳定运行；系统级授权与平台策略确认；目录权限与配额方案评审通过 | 跨账号文件访问尝试被拒绝；执行器进程身份与账号审计一致；无共享可读敏感目录；资源配额在账号/目录层生效 |
| 远期：容器或其他沙箱评估（路线 B / D） | 每个工具或工具组在独立容器运行：独立文件系统、进程树、网络 namespace、CPU/内存限额、只读根；主服务经受限接口提交任务并回收结果；或 bubblewrap/firejail/seccomp 作为容器不可用时的补充 | 容器运行时或替代 OCI 运行时可用；镜像构建与离线制品策略；默认拒绝出站、白名单放行；持久卷最小化挂载；镜像漏洞与 SBOM 审计；seccomp 规则与能力集设计（路线 D） | 中期账号隔离落地；运行时安装授权；镜像供应链审计；网络策略与资源限额体系建成 | 隔离边界测试：跨账号/跨容器文件访问、子进程出站、内存/环境变量可见性、资源耗尽压测；只读根与能力裁剪复核；退出后清理验证 |

> 路线顺序为设计意见，非执行授权；任何路线上线前须补做隔离边界测试。当前阶段只落地白名单函数级执行器，不承诺 OS 沙箱。

## D.9 Web Admin 页面结构（仅设计）

| # | 页面 | 内容 | 不包含 |
|---|---|---|---|
| 1 | 系统概览 | 服务健康、资源（内存/磁盘/uptime）、在管服务状态、最近审计摘要 | 不展示内部进程明细以外的平台进程 |
| 2 | 文件 | 项目内文件/文件夹浏览、上传/下载/删除、文件夹管理、搜索 | 不提供直连服务器文件系统的脚本入口 |
| 3 | 项目 | 项目列表/详情、成员与角色、配额、归档状态 | — |
| 4 | 应用 | 应用注册表、版本、启用状态、配置元数据 | 不含模型 Provider、API Key 管理界面 |
| 5 | Agent | Agent 列表、凭证状态（不含 secret 明文）、项目授权、撤销 | 不含 AI 聊天、对话记录、Agent 编排画布 |
| 6 | 任务 | 任务列表/状态/结果摘要/日志查看/取消请求 | 不提供任意命令输入框 |
| 7 | 日志审计 | 审计记录查询与过滤（actor/project/action/时间/结果） | 不提供审计记录删除接口 |
| 8 | 设置 | 功能开关、默认配额、日志/审计保留期 | 不内嵌平台 Caddy/Nginx/Supervisor 配置编辑 |

整体要求：响应式布局；前端仅调用核心 HTTP API；无 AI 聊天页面、无模型管理页面、无编排页面。

## D.10 网络接入方案（仅设计；基于现状约束）

现状约束（已验证）：项目端口仅绑定 127.0.0.1；平台 Caddy 监听 `:8080`（auto_https off、无业务域名），Nginx 在 `/opt/gem`，属平台托管，严禁修改；唯一证书 `/opt/gem/proxy-map-tls.crt` 为自签（2026-12-25 至 2036-12-22），项目不得复用或导出其密钥；无 cloudflared/frp/ngrok/wireguard/tailscale 隧道进程；出网可达 PyPI，公网 IP 查询超时；eth0 `169.254.112.63/20`，DNS `100.96.0.2/.3`；平台未反代 18082–18085。

| 方案 | 描述 | 利 | 弊 / 前置条件 | 状态 |
|---|---|---|---|---|
| W4 仅本地 / SSH 隧道 | 所有服务保持 loopback；跨端访问依托本机会话或按需 SSH 本地转发 | 暴露面最小；与当前实测状态一致；便于先完成核心 API、认证、权限、审计与白名单工具 | 不支持多设备直接访问；SSH 隧道凭据与生命周期需管理；无持久对外入口 | 仅设计（近期基线形态） |
| W2 平台反向代理 | 平台在其反代层把指定本地端口映射到对外虚拟主机；项目服务保持 127.0.0.1 | 复用平台既有 TLS 与连接管理；项目代码不处理对外域名/证书 | 映射规则由平台配置，项目不能自行修改；须平台授权新增上游；反代不等于授权，项目仍须自身鉴权；须确认路由白名单、超时、请求体大小、长连接支持；隔离与出站风险不消失 | 仅设计（对外暴露优先评估项） |
| W3 安全隧道 | 本机主动出站建立隧道到外部中继（cloudflared/frp/ngrok/ssh reverse tunnel 等） | 可穿越无入站端口的网络环境；不必开放本机入站 | 当前环境无隧道客户端与配置；引入外部信任域；凭据管理、生命周期、审计与隔离要求高；属平台策略敏感项；须独立账号、最小权限、进程隔离、全链路审计并获平台明确授权 | 仅设计（补充选项） |
| W1 自有域名 + HTTPS 直连 | 项目服务经自有域名、独立证书对外提供 HTTP | 链路可控 | 当前无固定公网入站 IP/域名；服务无独立 TLS；隔离能力缺失时直连放大暴露面；需平台开放入站端口、提供域名与证书、补齐鉴权/限流/隔离后方可评估 | 仅设计（暂不纳入路线） |

禁止项：不得直接公网暴露未鉴权 API；不得修改平台 Caddy/Nginx/Supervisor 配置；不得在项目内写隧道配置或长期后台 ssh；项目侧如需本地 TLS 须独立生成并隔离存储，禁止读取/复制平台密钥。

## D.11 与现有代码的映射（仅设计）

| 类别 | 对象 | 处置口径 |
|---|---|---|
| 直接复用（模式/代码范式） | FastAPI 装配与路由拆分；Bearer + compare_digest 鉴权依赖；loopback 绑定；系统信息采集；PID 文件 + /proc 快照身份校验；file-service 路径安全、UUID 存储名、配额事务一致性、0700/0600、追加审计表；schema_version 迁移版本约定；MCP 实验依赖基线与协议测试集 | 作为新模块实现的参考基线；不直接堆叠在现有 5 个路由文件上 |
| 改造 | api 鉴权扩展（多凭证/作用域/轮换）；file-service 单工作区 → 多项目根 + 项目授权 + 项目配额；配置外置；路由版本化 `/api/v1`；统一错误处理与结构化日志；进程编排统一；审计表扩展 actor/project/request_id 字段 | 在对应阶段（E）授权后重构 |
| 新建 | Server Core、Project Manager、Application Manager、Agent Gateway、Task Execution Engine、MCP Adapter、Web Admin 多页面前端；projects/members/agents/grants/applications/tasks/task_logs/settings 表；白名单任务执行器；受控出站网关（后续阶段评估） | 当前不存在，属报告 E 计划范围 |

---

# 报告 E：下一阶段实施计划（P6 及以后；全部为 **尚未实现（计划）**，本轮不实施）

> 依赖顺序：数据层与工作区基础 → 核心认证授权 → 文件/项目管理 → 应用管理 → Agent Gateway HTTP API → 白名单任务执行器 → Web Admin → MCP Adapter → 隔离增强与网络接入。每个阶段设独立授权检查点：未通过验收与回滚演练前，不进入下一阶段。本轮不自动启动任何阶段。

## E.1 阶段总览与依赖

| 阶段 | 主题 | 前置依赖 | 授权检查点 |
|---|---|---|---|
| P6 | 数据层与项目工作区基础 | 本报告评审通过；持久盘目录与备份策略确认 | 备份恢复演练通过、schema 迁移回滚验证通过后，方可进入 P7 |
| P7 | Server Core / 认证授权 | P6 数据库基础就绪 | 鉴权与授权用例全部通过、审计落表可查询后，方可进入 P8 |
| P8 | File Manager / Project Manager | P7 核心鉴权与项目模型就绪 | 多项目隔离、配额、路径安全测试通过后，方可进入 P9 |
| P9 | Application Manager | P8 项目上下文可用 | 应用注册/停用与任务关联审计通过后，方可进入 P10 |
| P10 | Agent Gateway HTTP API | P7 授权模型、P9 应用注册表就绪 | Agent 凭证哈希存储、项目级授权与撤销测试通过后，方可进入 P11 |
| P11 | 白名单任务执行器（隔离未达标前不开放任意命令） | P10 调用路由、P8 文件上下文就绪 | 白名单边界、超时/并发/资源限制、审计测试通过后，方可进入 P12 |
| P12 | Web Admin | P7–P11 核心 API 可用 | 页面数据契约与权限矩阵核对通过后，方可进入 P13 |
| P13 | MCP Adapter | P10 Gateway、P11 任务接口、协议回归基线就绪 | 9 工具映射测试、协议兼容回归通过后，方可进入 P14 |
| P14 | 隔离增强与网络接入 | 前述阶段稳定运行；隔离路线 D.8 评审 | 隔离边界测试与网络方案授权落地后，才评估对外暴露 |

## E.2 各阶段任务明细（8 字段）

### P6 数据层与项目工作区基础

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | 建立核心元数据库与迁移框架；落地 projects / folders / files 的 project_id 关联；项目工作区根目录约定与 0700 权限；备份与基线哈希流程；schema_version 单版本事务迁移口径。 |
| 修改文件范围 | 新建核心服务目录骨架（如 `apps/core/`）、迁移脚本目录；演进 `file_service.db` 表结构；项目工作区根目录在 `data/` 下的约定；备份脚本草案。不改平台配置、不改归档 ai_center.db。 |
| 新增依赖 | 沿用共享 venv 现有 fastapi/uvicorn/pydantic；如引入迁移辅助库须在本阶段单独评审并锁版本；不安装未评审依赖。 |
| 数据库变更 | 按 D.5 草案创建 projects、扩展 folders/files 的 project_id 与索引；迁移前 Backup API 快照；失败回滚；schema_version 记录。本轮报告不执行任何 DDL。 |
| 安全风险 | 迁移失败导致元数据不一致；项目根目录逃逸；备份缺失；历史审计行丢失。缓解：单版本事务、迁移前备份、根目录 resolve 校验、审计追加保留。 |
| 测试方法 | 只读完整性检查；迁移前后行数/哈希比对；故障注入回滚演练；项目根目录穿越用例；备份库独立打开校验。 |
| 验收标准 | 迁移可重跑且不重复加列；回滚后库可打开；项目目录权限 0700；files/folders 与 project_id 外键约束生效；备份文件完整性 ok。 |
| 回滚方法 | 用迁移前 Backup API 快照恢复主库；删除本阶段新增目录与脚本前先确认无业务写入；schema_version 回退记录保留。 |

### P7 Server Core / 认证授权

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | 统一 HTTP API 入口与 `/api/v1` 前缀；核心认证依赖；统一错误模型与请求 ID；系统状态聚合；审计写入调度；用户/角色基础模型。 |
| 修改文件范围 | 新建 `apps/core` 路由、security、middleware、审计服务；重构 api 骨架为核心基线；配置外置草案；不复活 ai-center 服务。 |
| 新增依赖 | 现有 fastapi/uvicorn/pydantic 范围；如需密码/凭证哈希库（标准库 hashlib 优先）单独评审；不引入未评审框架。 |
| 数据库变更 | 创建 project_members、agents/agent_grants 的基础结构视 P6 进度安排；审计表扩展 actor/project/request_id 字段。 |
| 安全风险 | 鉴权绕过；token 明文落日志；权限校验缺失；错误响应泄露内部信息。缓解：常量时间比较、凭证只存哈希、统一错误模型脱敏、审计覆盖认证失败。 |
| 测试方法 | 401/403 用例；未带凭证/错误凭证/越权项目访问测试；审计字段完整性检查；响应与日志敏感信息扫描。 |
| 验收标准 | 所有业务路由经认证依赖；项目授权在核心统一完成；审计可按 actor/project/action 查询；公开端点仅限 /health；错误模型不含堆栈与内部路径。 |
| 回滚方法 | 恢复 P6 末态代码与库快照；新增路由可按目录整体回退；配置外置草案回退到内嵌常量不影响数据。 |

### P8 File Manager / Project Manager

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | 将 file-service 单工作区改造为多项目 File Manager；Project Manager 实体、成员角色、项目配额；补齐重命名/移动/复制/搜索草案实现；项目根隔离与审计扩展。 |
| 修改文件范围 | 改造 file-service storage/database/routes；新建 project 路由与服务；项目工作区根映射；前端暂不涉及。 |
| 新增依赖 | 沿用现有 python-multipart；无新增网络/ORM 依赖评审通过前不引入。 |
| 数据库变更 | folders/files 项目化索引与外键；projects、project_members 表落地；配额按 project_id 统计。 |
| 安全风险 | 跨项目文件访问；路径穿越/符号链接；配额绕过；文件名注入。缓解：沿用 resolve 父级检查 + 符号链接拒绝 + UUID 存储名 + 事务一致性；项目上下文由核心传入。 |
| 测试方法 | 跨项目读写尝试被拒绝；穿越路径/绝对路径/符号链接用例；配额超限 413；同名文件隔离；重命名/移动/复制元数据与物理文件一致性；审计记录完整。 |
| 验收标准 | 文件操作限定项目根内；项目配额独立生效；外键 RESTRICT 约束生效；只读动作是否审计按设计补齐；删除回滚与残留物理文件清理验证通过。 |
| 回滚方法 | 恢复 file-service 改造前代码与库备份；项目化数据按备份快照回退；未提交的项目目录可在授权后清理。 |

### P9 Application Manager

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | 应用注册表（名称、类型、版本、配置元数据、启用状态）；应用与后续任务的关联；不含模型 Provider/密钥管理。 |
| 修改文件范围 | 新建 application 路由与服务；数据库 applications 表；与 Project/Task 的关联字段。 |
| 新增依赖 | 无新增；配置元数据以 JSON 字段存储，不引入配置中心。 |
| 数据库变更 | applications 表；tasks.app_id 关联草案；停用记录保留策略。 |
| 安全风险 | 应用配置携带明文密钥；停用应用被继续调用；审计关联失效。缓解：配置只存非敏感元数据；停用即拒绝提交任务；历史任务审计不级联删除。 |
| 测试方法 | 注册/更新/停用用例；停用应用提交任务被拒绝；历史任务与应用记录关联可查；配置字段敏感信息扫描。 |
| 验收标准 | 应用启用状态决定可提交性；应用元数据不含明文凭证；审计保留应用名称/版本快照口径。 |
| 回滚方法 | 回退 application 代码与表快照；停用状态记录随备份恢复。 |

### P10 Agent Gateway HTTP API

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | Agent 独立凭证签发与哈希存储；项目级授权（资源/动作/约束/有效期）；调用路由与审计关联；撤销与过期失效；HTTP API 供外部 Agent 直连。 |
| 修改文件范围 | 新建 gateway 路由、凭证服务、授权服务；agent/grants 表；与 Core 鉴权、Project Member 模型对接。 |
| 新增依赖 | 标准库 hashlib/hashlib 哈希口径；不引入外部身份服务商。 |
| 数据库变更 | agents、agent_credentials、agent_grants 表及索引；凭证哈希字段（hash_method、credential_hash、salt、created_at、revoked_at）；授权变更审计。 |
| 安全风险 | 凭证可逆存储；授权过宽；授权绕过核心直连文件/任务；secret 进入日志或响应。缓解：只存哈希、最小权限、所有 Agent 调用经 Gateway 路由、secret 一次性展示、脱敏审计。 |
| 测试方法 | 签发/校验/撤销/过期用例；跨项目授权拒绝；授权边界（资源/动作）矩阵；凭证字段不出现在日志/响应；审计链路完整。 |
| 验收标准 | Agent 默认无权限；授权可按项目回收；撤销后关联授权失效；MCP 与 HTTP 两条入口共用同一授权判定；审计可追溯 agent_id。 |
| 回滚方法 | 回退 Gateway 代码与表备份；已签发凭证在回退后视为失效，需重新签发；授权历史审计保留。 |

### P11 白名单任务执行器（隔离未达标前不开放任意命令）

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | 任务提交、状态机、白名单工具/受控函数执行；参数 Schema 校验；超时、并发信号量、结果体积上限；任务日志与审计；不开放 shell 拼接与任意可执行文件。 |
| 修改文件范围 | 新建 task 服务、执行器、白名单工具清单与 Schema；任务表与日志表；控制器按任务 PID/身份快照停止的口径。 |
| 新增依赖 | 不引入进程调度框架；并发与超时由标准库/现有 asyncio 实现；出站网络若需要，列入后续受控网关评审，本阶段默认不开放。 |
| 数据库变更 | tasks、task_logs 表及索引；任务状态约束；输入/结果摘要与哈希字段。 |
| 安全风险 | 白名单外工具被调用；命令拼接；子进程越权访问文件/环境变量；资源耗尽；任务卡死无法取消。缓解：无 shell 调用（argv 数组、shell=False）、参数类型约束、超时/并发/体积限制、敏感环境变量不下发、按身份快照停止。 |
| 测试方法 | 白名单外工具/任意命令被拒绝；注入参数用例；超时与并发上限；结果体积截断；环境变量隔离检查；取消流程与终态约束；审计与日志脱敏。 |
| 验收标准 | 仅白名单函数可执行；任务状态机合法流转；资源限制生效；任务执行全程审计；无任意命令执行入口；本阶段不承诺 OS 沙箱隔离。 |
| 回滚方法 | 停用执行器并回退 task 代码与表备份；运行中任务按受控方式收尾；未完成任务记录标记 cancelled/failed，不使用进程名通配清理。 |

### P12 Web Admin

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | D.9 的 8 个管理页面；响应式；仅调用核心 HTTP API；权限矩阵与前端路由守卫；无 AI 聊天/模型管理/编排页面。 |
| 修改文件范围 | 重建 website 前端静态结构；页面脚本调用 `/api/v1`；样式与资源；后端 API 缺口在 P7–P11 补齐。 |
| 新增依赖 | 前端框架选型须单独评审；优先轻量静态方案；不引入未评审重型框架；无后端直连文件系统脚本。 |
| 数据库变更 | 无新业务表；如前端偏好设置落库，归入 settings 表。 |
| 安全风险 | 前端隐藏按钮被绕过直接调 API（须后端鉴权兜底）；页面展示敏感凭证；XSS。缓解：后端逐路由授权、secret 不返回前端、输出编码、CSP 等安全响应头。 |
| 测试方法 | 各页面权限矩阵核对；未授权访问 API 被拒；页面无 secret/内部路径泄露；静态资源完整性检查；响应式布局抽查。 |
| 验收标准 | 8 页面均可通过 API 数据渲染；前端不直连文件系统或数据库；页面不含被禁用的 AI/模型/编排功能入口。 |
| 回滚方法 | 回退前端静态目录；后端 API 不受影响；历史版本静态资源可按备份恢复。 |

### P13 MCP Adapter

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | Streamable HTTP MCP 接入；9 工具与核心服务映射；协议翻译与 Schema 校验；Adapter 不做授权/文件逻辑；独立 venv 与依赖锁定；协议回归测试。 |
| 修改文件范围 | 新建 `apps/mcp` Adapter 服务；独立依赖声明与锁文件；复用 p4c-stage1c 测试基线；对接 P10 Gateway 与 P11 任务接口。 |
| 新增依赖 | mcp 2.4.1 + mcp-types 2.4.1（版本口径来自实验基线）；独立 venv，不并入正式共享 venv；锁文件、哈希校验、SBOM 草案补齐。 |
| 数据库变更 | Adapter 不建独立业务库；调用记录复用核心 tasks/audit_logs；工具版本/约束映射如需缓存，归入核心表设计评审。 |
| 安全风险 | Adapter 越权直连文件；凭证缓存；协议层绕过授权；SDK 版本差异导致兼容问题。缓解：Adapter 仅 HTTP 调用核心；无文件系统直访；授权复用 P10；先补测 13 条 SDK 差异与 5 条 Unverified。 |
| 测试方法 | 9 工具端到端映射测试；51 条协议用例回归；授权拒绝用例；Adapter 无独立文件访问的代码审查；依赖哈希与 SBOM 核对。 |
| 验收标准 | 工具调用经核心鉴权与授权；Adapter 不维护独立权限/文件逻辑；协议兼容回归通过；依赖可复现安装；安全边界审查记录在案。 |
| 回滚方法 | 停用 Adapter 服务并回退目录；核心 HTTP API 不受影响；依赖 venv 独立可整体移除。 |

### P14 隔离增强与网络接入

| 字段 | 内容（计划） |
|---|---|
| 实施目标 | 按 D.8 路线推进账号隔离（中期）并评估容器/沙箱（远期）；按 D.10 评估网络接入形态；补齐出站受控网关设计；隔离边界测试与供应链审计闭环。 |
| 修改文件范围 | 执行器部署形态与账号/权限方案；网络接入配置草案（经平台授权部分仅限项目侧代码）；出站网关；监控与资源限额。本阶段不修改平台 Caddy/Nginx/Supervisor。 |
| 新增依赖 | 容器运行时或沙箱工具须经环境授权与安全评审；镜像离线制品与漏洞扫描；不在本轮预装。 |
| 数据库变更 | 执行器账号/资源限额、网络策略相关元数据如需要，新增表并入核心库迁移流程。 |
| 安全风险 | 隔离承诺超出实际能力；对外暴露未鉴权 API；出站 SSRF；供应链漏洞；隧道引入外部信任域。缓解：隔离测试先行；对外前置鉴权/限流；SSRF 防护设计链落地；默认拒绝出站；隧道须平台授权与审计。 |
| 测试方法 | 跨账号/跨容器文件访问、子进程出站、内存/环境变量可见性、资源耗尽压测；网络方案链路鉴权复核；镜像与依赖 OSV 复扫；证书与 TLS 边界核对。 |
| 验收标准 | 隔离能力与文档承诺一致；对外端点全部经鉴权；出站访问受控；平台配置边界保持只读；回滚路径与隔离降级方案明确。 |
| 回滚方法 | 回退到 W4 仅本地形态；停用新增执行器形态与网络接入；账号/容器资源在授权后清理；核心服务与数据不回滚至不安全配置。 |

---

# 结尾

## F.1 本轮最终验收对照（用户验收标准逐条）

| # | 验收标准 | 结论 | 证据 / 说明 |
|---|---|---|---|
| 1 | P1–P3 资产完成盘点并有明确状态结论 | 已满足 | 报告 A.1（P1）、A.2（P2 API）、A.3（P3 file-service/website）逐项表，含服务状态、数据库、依赖、复用程度、问题与状态标签。 |
| 2 | P4-B AI Center 完成依赖确认与受控清理，台账完整 | 已满足 | 报告 B.1 汇总 33 deleted + 3 moved + 1 commented + 1 skipped；MANIFEST.csv 38 条；依赖扫描结论：无跨包 import、无独立 venv、无其他服务引用（子任务 C §3.1）。 |
| 3 | 现存用户数据、数据库、token、静态文件完整性经校验且未变 | 已满足 | 报告 C.1：file_service.db integrity ok、行数与哈希；两 token 哈希前缀一致；website 4 文件哈希；uploads/documents 为空；ai_center.db 原位与备份完整性 ok。 |
| 4 | 平台托管配置边界保持只读、本会话零写入 | 已满足 | 报告 C.1 #7、D.10：`/etc/mcp-vm`、`/opt/gem`、平台 Supervisor include 仅读取；未 reload/restart；未安装依赖、未启停服务、未迁移。 |
| 5 | MCP 实验资产与 P4-C 验收结论完成梳理，复用口径明确 | 已满足 | 报告 A.5、D.7：p4c-stage1c 资产清单与成熟度；2A/2B/2C Conditional Go 结论；复用对象为防护矩阵与设计链，非丢失的可运行源码。 |
| 6 | 隔离能力缺口如实披露，未开放任意命令执行 | 已满足 | 报告 C.3 #5、D.8.1：同 UID 不隔离；无容器/沙箱/第二账号；本轮未开放任意命令、STDIO 常驻子进程或自由可执行文件；隔离路线分阶段设计。 |
| 7 | 新架构形成设计草案，且未写成已实现 | 已满足 | 报告 D 全章标注仅设计；架构以 HTTP API 为核心、MCP 为可选适配层；无第二条绕过鉴权授权的执行路径；代码中不存在对应实现（已在 A.6.3 列明缺失能力）。 |
| 8 | 下一阶段计划分阶段，含授权检查点与回滚方法 | 已满足 | 报告 E：P6–P14 依赖顺序、每阶段 8 字段（含安全风险、测试方法、验收标准、回滚方法）、独立授权检查点。 |
| 9 | 清理缺口（源码正文、token 明文、/tmp 事件）如实披露并给出恢复路径 | 已满足 | 报告 B.3：/tmp 临时层经过、33 文件正文不可恢复（仅元数据/哈希）、token 明文不可恢复；恢复路径、git 改进建议与 B.4 回滚指引齐备。 |

**部分满足 / 尚未闭环事项（不改变本轮只读与清理结论）**

- 备份恢复尚未在真实场景演练；多 Worker 并发、规模容量、长连接压测未验证（2C 保留项；报告 C.2）。
- 协议测试 13 条 SDK 差异、5 条 Unverified 待补测；SBOM 为 partial；原始 PyPI/OSV 快照已随 /tmp 丢失（A.5、D.7.2）。
- 隔离增强、对外网络接入、Web Admin、Adapter 均为计划，未实施（报告 E）。

## F.2 状态总表

### 已实现（当前项目中真实存在并可读）

- 目录约定与 `bootstrap/` 脚本骨架；共享 venv `runtime/python-venv`；secrets 权限模型。
- apps/api FastAPI 骨架、Bearer 鉴权依赖、health/system 路由。
- apps/file-service 文件/文件夹路由、路径安全、UUID 存储名、配额事务、审计表、PID 快照控制器。
- apps/website 静态站点（public 4 文件）。
- `runtime/pc_service.py` 通用服务控制器（website/file-service 注册；ai-center 条目注释隔离）。
- file_service.db（files/folders/audit_logs/schema_version）；ai_center.db 空骨架原位保留。

### 已验证（经命令/只读查询/哈希/进程端口复核）

- 环境基线：uid=1234、Ubuntu 22.04.5、Python 3.12.11、Node v22.24.0、8GiB RAM 无 swap、磁盘挂载口径。
- 四端口 18082–18085 无监听；PID 1093/1272/1103 对应进程已退出（stale）。
- file_service.db integrity ok：files=0、folders=0、audit_logs=18、schema_version=1，哈希 `b784238d…`。
- 两现存 token 哈希前缀 `2193108d…`、`b0bf6266…`，权限 0600；website 4 文件哈希与大小；uploads/documents 为空。
- ai_center.db integrity ok（8 业务表全 0 行），原位哈希 `038a6bf1…`；在线备份 `40dd53cf…` 完整性 ok。
- 平台监听与进程边界；无隧道客户端；隔离工具与容器运行时缺失；项目非 git 仓库。

### 仅设计（草案；代码中不存在）

- 报告 D 全部：总体架构、模块职责、请求链路、API 初稿、数据库草案、Agent 权限模型、MCP 9 工具映射、隔离分阶段路线、Web Admin 8 页面、网络接入候选、代码复用/改造/新建映射。

### 尚未实现（当前明确不存在，列入报告 E 计划）

- Server Core、Project Manager、Application Manager、Agent Gateway、Task Execution Engine、MCP Adapter、Web Admin 多页面前端。
- 服务注册/生命周期聚合、备份/恢复接口、用户角色模型、限流/CORS/请求追踪、配置外置、自动拉起机制。
- 多项目工作区、项目级授权与配额、文件重命名/移动/复制/搜索、Agent 凭证体系、白名单任务执行器、受控出站网关、容器/账号级隔离、对外网络接入。

### 已清理（本轮受控移除/隔离）

- apps/ai-center 33 个 Python 文件（源码正文未恢复，元数据/哈希留存 MANIFEST.csv）。
- config/secrets/ai_center_token.txt（明文不可恢复；复用须重新生成）。
- logs/ai-center.stdout.log、logs/ai-center.stderr.log（归档至持久盘归档目录）。
- runtime/pc_service.py 的 ai-center 注册条目（注释隔离；改动前副本 `.orig` 留存）。

### 暂时保留（本轮按约束未删除/移动，待后续授权决策）

- data/sqlite/ai_center.db 原位库及 WAL/SHM；备份副本在归档目录。
- runtime/python-venv 共享虚拟环境；apps/mcp、apps/agent 空占位；reports/ 历史报告与测试证据。
- P1–P3 源码、file_service.db、两现存 token、uploads/documents/website 静态文件；runtime/pid stale PID 文件与快照；bootstrap 全部脚本；平台托管组件（外部只读边界）。

## F.3 本轮边界声明

- 本轮未安装任何依赖、未启停业务服务、未修改平台配置、未执行数据库迁移；本总报告为整合产物，A–D 分报告与 `/home/user/p5-cleanup-archive/` 清理归档为过程留痕。
- 报告 D 的新架构与报告 E 的 P6–P14 计划均未实施；**本轮不自动启动 P6**，等待用户审阅本报告并就下一阶段范围、授权检查点与回滚策略作出决定。
- 如需恢复已清理的 AI Center 源码或 token，须按报告 B.3/B.4 路径在独立授权下执行；当前服务定位以报告 D 的新模块为准，不复活原 AI Center 服务。

