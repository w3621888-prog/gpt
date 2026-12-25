# P5 第一阶段盘点 · 子任务 A：P1 基础环境 + P2 核心 API（只读）

- 首轮盘点时间：2026-12-25（Asia/Shanghai）；持久化复核时间：同日 09:20（见第 6 节附录）
- 项目根：`/home/user/personal-cloud`
- 执行身份：`uid=1234(user) gid=1234(user)`；全程只读，未修改/删除/移动项目业务文件，未安装依赖，未启停服务，未改动 `/etc/mcp-vm`、`/opt/gem` 下平台托管配置，未使用 pkill/killall。
- 证据基线命令：`id`、`uname -a`、`lsb_release -a`、`python3 --version`、`node --version`、`free -h`、`df -h /`、`ss -ltn`、`ps`、`/proc/<pid>`、Python `sqlite3` 只读 URI 模式（`mode=ro`）。

## 1. 结论摘要

### 1.1 基线复核结果（与给定基线一致）

| 项目 | 实测 | 证据 |
|---|---|---|
| 身份 | uid=1234(user) gid=1234(user) | `id` |
| 系统 | Ubuntu 22.04.5 LTS (jammy)，内核 6.6.95 x86_64 | `lsb_release -a`、`uname -a` |
| 运行时 | Python 3.12.11；Node v22.24.0（npm 10.9.9，git 2.34.1 见 `reports/python-environment.txt`） | `python3 --version`、`node --version` |
| 内存/交换 | 7.9 GiB RAM，Swap 0B | `free -h`、`swapon --show`（无输出） |
| 磁盘 | 根分区 overlay，9.8G，已用约 56M（1%） | `df -h /` |
| 容器/进程管理 | 无 docker；PID 1 为 `dumb-init`，容器内无 systemd；无 sqlite3 CLI（使用 Python `sqlite3` 模块） | `which docker`（空）、`ps -p 1 -o comm=` |

### 1.2 运行状态（关键结论）

- **当前无任何 personal-cloud 业务进程在运行**：`ps` 中无 uvicorn / pc_service 进程；端口 **18082–18085 均无监听**（`ss -ltn` 复核）。
- `runtime/pid/` 下三个 PID 文件记录的进程（API 1093、file-service 1272、website 1103）**均已退出，PID 文件为陈旧残留**；`/proc/<pid>` 不存在。
- 平台侧托管进程（gost、caddy、mcp_vm_server、chrome、Xvnc、python-server 等）与本项目隔离；平台 supervisord 未注册任何 personal-cloud 程序，Caddy 未反代 18082–18085。

### 1.3 可复用度评级

| 范围 | 评级 | 依据 |
|---|---|---|
| **P1 基础环境** | **中** | 目录约定、共享 venv、secrets 权限模型、按 PID 文件/`/proc` 快照的进程身份校验、日志落盘、只读边界设计均已落地且代码清晰；但当前全部服务停止、PID 残留、`backups/` 为空、`config/app/` 为空、无自动拉起、无平台 supervisor 集成。骨架可复用，运行态与运维能力需补齐。 |
| **P2 核心 API（apps/api）** | **中（框架可复用，业务能力薄）** | FastAPI 结构、Bearer 鉴权依赖、系统状态端点、配置隔离方式可直接借鉴；但代码仅约 250 行（含 README），无数据库、无服务注册/管理、无备份、无审计、无多模块业务路由，距离统一管理 API（Server Core）缺口较大。 |

> 注：第 2–5 节为首轮实测快照；持久化复核发现 subtask C 已对 ai-center 相关源码/密钥/日志做隔离清理，差异与当前状态以第 6 节附录为准。

---

## 2. P1 逐项盘点表

| # | 检查项 | 实际情况 | 证据路径 | 状态 | 问题/备注 |
|---|---|---|---|---|---|
| 1 | 项目目录结构与用途、体量（du） | 总计约 58M（首轮）。`apps/` 496K：agent 4K（空）、ai-center 192K（首轮存在，复核已移除，见附录）、api 84K、file-service 132K、mcp 4K（空）、website 76K；`bootstrap/` 28K；`config/` 24K（app 4K 空、secrets 16K）；`data/` 284K（cache 4K、documents 4K、sqlite 256K、uploads 16K）；`logs/` 32K；`reports/` 884K；`runtime/` 57M（python-venv 57M、pid 24K、supervisor 8K、`__pycache__` 28K）；`backups/` 4K（空） | `du -h --max-depth=1`；`find apps -type f ! -path '*__pycache__*'` | 已实现 | `apps/agent`、`apps/mcp` 为空占位目录；`reports/` 为历史报告，仅作线索，本次结论以实际文件/命令为准 |
| 2 | Python 虚拟环境 `runtime/python-venv` | `pyvenv.cfg`：home `/opt/python3.12/bin`，version 3.12.11，`include-system-site-packages=false`，由 `/opt/python3.12/bin/python3 -m venv` 创建。已装关键包：fastapi 0.168.4、uvicorn 0.58.0、starlette 1.11.2、pydantic 2.14.4、pydantic_core 2.50.5、uvloop 0.24.0、httptools 0.9.0、websockets 17.4、python-multipart 0.0.37、python-dotenv 1.2.4、PyYAML 6.0.5、anyio 4.16.0、watchfiles 1.3.0、opentelemetry-api 1.46.2 等（24 个顶层包目录）。venv 被 api / file-service / website 共用（各 `requirements.txt` 均指向同一 venv） | `runtime/python-venv/pyvenv.cfg`；`runtime/python-venv/bin/pip list`；`apps/*/requirements.txt` | 已验证 | 未执行任何安装/升级；website 注释说明 multipart 为 P3 授权时装入共享 venv |
| 3 | 配置文件 `config/app` | **`config/app/` 为空目录**（mode 755，user:user），无独立应用配置文件。各服务配置常量（host、port、路径、DB 路径、token 文件引用）定义在各自 `app/config.py`；token 以文件名引用，不在配置中写值；密钥值脱敏，未在本报告输出 | `config/app/`（`ls -la`）；`apps/api/app/config.py`；`apps/file-service/app/config.py`；`apps/website/app/config.py` | 仅设计/分散实现 | 缺少集中式环境配置；端口：api 18082、website 18083、file-service 18084；ai-center 18085 注册项已注释（附录） |
| 4 | Secrets：清单、权限、sha256（不输出内容） | 目录 `config/secrets/` mode 700 user:user。首轮三个 token 文件均 44 字节、mode 600、owner user:user：`api_token.txt` sha256 `2193108ddfcdab4edc0f55022932c1220aee40653f7d5570cca271f2483fd94b`；`file_service_token.txt` sha256 `b0bf62669220ab50e85853781a1bd4c1c605520d7af455ebdc1270cb7a3fa63f`；`ai_center_token.txt` 首轮 sha256 `c61f508673cb263285271e38e45bac9e3b9ac482fdfe33611a3a6e781b339d42`（复核时已不存在，见附录）。内容未读取、未记录 | `config/secrets/`；`stat`；`sha256sum`；清单见 `A-file-manifest.json` | 已验证（复核有变动） | 现存两 token 文件权限与目录隔离符合最小权限；无轮换/过期机制（见 P2 第 6 项） |
| 5 | 日志目录 `logs/`：大小、mtime、尾部报错（脱敏） | 首轮：`bootstrap.log` 6579B；`api.stderr.log` 942B；`api-foreground-test.log` 348B；`file-service.stderr.log` 3180B；`website.stderr.log` 1092B；`ai-center.stderr.log` 1392B；各 stdout 日志均 0B。尾部仅见 uvicorn 启动/关闭 INFO，未见 traceback 或 ERROR；`bootstrap.log` 记录 ai-center start/stop/start_denied 事件链。复核时 ai-center 两份日志已移除（附录） | `logs/`（`ls -la`）；各 `*.log` `tail -n 6`（token 正则脱敏） | 已验证 | stdout 全部为空（服务以 `--no-access-log` 运行，业务日志依赖 stderr）；日志未做轮转 |
| 6 | 数据目录 `data/`：体量与内容概览 | `cache/`、`documents/` 为空；`sqlite/`：`ai_center.db` 159744B + `-shm` 32768B + `-wal` 0B；`file_service.db` 32768B + `-shm` 32768B + `-wal` 0B；`uploads/files/` 下 `2026-12/`、`tmp/` 为空，目录 mode 700。无 api 专属数据库 | `du -ah data`；`find data/uploads data/documents data/cache -type f`；`data/sqlite/`（`ls -la`） | 已实现 | WAL 当前为空；上传目录尚无文件；`documents/`、`cache/` 预留未用 |
| 7 | 备份目录 `backups/` | **空目录**，无任何备份文件、快照或归档 | `backups/`（`ls -la`） | 尚未实现 | 数据库与上传文件均无备份策略；与 P2 管理 API 的备份能力缺口对应 |
| 8 | 启动/停止脚本源码：顺序、端口、用户、venv、PID 管理、ai-center 引用 | `common.sh`：定义 PC_BASE、PID_DIR、LOG_DIR、venv Python、API 目录/端口 18082；`pc_pid_alive`（`kill -0`）；`pc_stop_pid_file`（仅按 PID 文件停止，先 TERM 后 KILL，不用 pkill/killall）；`pc_log` 写 `bootstrap.log`。`start.sh`：仅启动 API；重复实例保护；清理陈旧 PID；`nohup venv-python -m uvicorn app.main:app --host 127.0.0.1 --port 18082 --no-access-log`，PID 写入 `api.pid`（chmod 600），sleep 2 后复核存活。`stop.sh`：遍历 `runtime/pid/*.pid` 逐个停止。`healthcheck.sh`：检查目录、venv 可运行、API PID 存活并 `curl /health` 期望 200；只覆盖 API。`file-service.sh` / `website.sh`：`exec venv-python runtime/pc_service.py <service>`。**bootstrap 中无 ai-center 包装脚本**；ai-center 仅曾在 `pc_service.py` 内注册（复核已注释，附录） | `bootstrap/common.sh`、`start.sh`、`stop.sh`、`healthcheck.sh`、`file-service.sh`、`website.sh`（全文已读） | 已实现（部分缺口） | 启动顺序：API 由 start.sh 独立拉起；file-service/website 经 pc_service；healthcheck 未覆盖 18083/18084；脚本以当前 user(1234) 身份运行，未提权 |
| 9 | PID 与进程身份记录 | `api.pid`=1093、`file-service.pid`=1272、`website.pid`=1103；三个 `/proc/<pid>` 均不存在 → **stale（陈旧）**。快照：`file-service.snapshot.json`（PID 1272，端口 18084，cwd `apps/file-service`）、`website.snapshot.json`（PID 1103，端口 18083，cwd `apps/website`）；无 ai-center PID/快照文件 | `runtime/pid/`；`/proc/1093`、`/proc/1272`、`/proc/1103`（不存在）；两份 `*.snapshot.json` | 已验证（运行态已失效） | PID 文件残留但进程已退出；`pc_service.status()` 会将此类判定为 `stale` 并在 start/stop 时清理；API 的陈旧 PID 由 `start.sh` 清理；进程 uid 已无法核实（进程不存在） |
| 10 | `runtime/pc_service.py`：定位、注册服务、调用方、ai-center；supervisor 模板是否被实际加载 | `pc_service.py` 为本地服务控制器：`SERVICES` 字典注册 **website(18083)、file-service(18084)**；**API(18082) 不在此控制器内**（由 start.sh 管理）。首轮曾含 ai-center(18085) 注册项；复核确认该 `Service` 块已被注释（subtask C 隔离，注释引用回滚归档路径，归档已不存在，附录）。能力：`status/start/stop/restart/health`；启动前 venv/工作目录/端口占用预检；`subprocess.Popen`（argv 数组、`shell=False`、`start_new_session=True`、stdin DEVNULL）；`/proc` 快照 + starttime/cmdline/exe/cwd/pgid/sid/host/port 多重身份校验，防 PID 复用；只操作 `runtime/pid` 与 `logs`，不触碰平台 Supervisor/Caddy/Nginx/gost。调用方：仅 `bootstrap/file-service.sh`、`bootstrap/website.sh`（grep 全项目确认）。`runtime/supervisor/personal-cloud-example.conf` 为**全注释模板**。平台配置复核：`/etc/mcp-vm/supervisord.conf`、`supervisord.proxy.conf` 中无 personal-cloud / 18082–18085 程序；`/etc/mcp-vm/Caddyfile` 无到上述端口的反代；模板**未被平台 supervisord 加载** | `runtime/pc_service.py`；`grep -rn pc_service bootstrap runtime`；`runtime/supervisor/personal-cloud-example.conf`；`grep personal-cloud /etc/mcp-vm/*`（无匹配）；`/etc/mcp-vm/supervisord.conf`、`supervisord.proxy.conf`、`Caddyfile`（只读） | 已实现（模板未启用；ai-center 注册已注释） | 控制器设计可作为未来 Server Core 服务管理的参考；平台托管组件边界保持只读，未 reload/restart |

### 2.1 P1 补充事实

- 根目录标记文件 `persistence-test.txt`：用于跨重启文件留存验证，未删除。
- `reports/python-environment.txt`：记录 Python/Node/npm/git 版本基线，与本次实测一致。
- 平台进程（非本项目，仅边界确认）：gost、caddy、mcp_vm_server、python-server、chrome、Xvnc 等；本盘点未读取其业务数据。

---

## 3. P2 核心 API（apps/api）逐项盘点表

### 3.1 源码结构、清单与行数

| 文件 | 行数 | 职责 |
|---|---|---|
| `apps/api/README.md` | 31 | 边界、端点、运行方式说明 |
| `apps/api/requirements.txt` | 2 | fastapi 0.168.4、uvicorn[standard] 0.58.0 |
| `apps/api/app/__init__.py` | 1 | 包标记 |
| `apps/api/app/config.py` | 42 | 绝对路径、host/port、服务名/版本、模块开关、运行目录自愈、secrets 目录 0700 |
| `apps/api/app/main.py` | 28 | FastAPI 实例；挂载 health/system 路由；根路径响应 |
| `apps/api/app/security.py` | 58 | Bearer token 加载/惰性生成、`secrets.compare_digest` 校验、401 依赖 |
| `apps/api/app/routes/__init__.py` | 1 | 路由包标记 |
| `apps/api/app/routes/health.py` | 16 | 公开健康检查 |
| `apps/api/app/routes/system.py` | 71 | 鉴权系统状态/信息端点（内存、磁盘、uptime、版本） |

合计约 250 行（含 README）。**不存在** `models/`、`schemas/`、`services/`、`database.py`、`middleware`、异常处理器目录；`__pycache__` 已排除。

### 3.2 逐项表

| # | 检查项 | 实际情况 | 证据路径 | 状态 | 问题/备注 |
|---|---|---|---|---|---|
| 1 | 源码结构（routes/models/schemas/services 等）、文件清单与行数 | 见 3.1 表；分层仅到 `routes/`，无模型/模式/服务层；无 ORM、无数据模型定义 | `find apps/api -type f ! -path '*__pycache__*'`；`wc -l` | 已实现（骨架级） | 结构轻量，扩展时需补齐 models/schemas/services 分层 |
| 2 | FastAPI 入口、启动方式（uvicorn 命令/端口/host）、当前是否运行（端口+PID 双核实） | 入口 `app.main:app`；启动命令（`start.sh`）：`venv-python -m uvicorn app.main:app --host 127.0.0.1 --port 18082 --no-access-log`，cwd `apps/api`。**当前未运行**：`api.pid`=1093 但 `/proc/1093` 不存在；`ss -ltn` 无 18082 监听；`ps` 无对应 uvicorn 进程 | `apps/api/app/main.py`；`bootstrap/start.sh`；`runtime/pid/api.pid`；`ss -ltn \| grep 18082`（空）；`ps -eo pid,args \| grep uvicorn`（空） | 已验证（已停止） | 双重核实一致：PID 失效 + 端口无监听；历史日志显示 1093 曾在 14:08 启动后退出 |
| 3 | 身份认证：token 读取/校验、依赖项、失败响应、绕过风险（仅代码层判断） | 方案：`Authorization: Bearer <token>`；`security.load_or_create_token()` 从 `config/secrets/api_token.txt` 读取，缺失时 `secrets.token_urlsafe(32)` 生成并写盘（0600）；`require_auth` 为 async 依赖，`compare_digest` 常量时间比较；失败抛 401 `detail="Unauthorized"`，带 `WWW-Authenticate: Bearer`。鉴权以**路由级依赖**挂在 system 路由器（`router = APIRouter(dependencies=[Depends(require_auth)])`）；health 路由器无依赖。代码层未见硬编码后门、未见跳过依赖的路由。风险点：单静态 token，无过期/轮换/作用域；每次请求重读 token 文件；`/docs`、`/openapi.json`、`/health`、根路径不鉴权；无速率限制；服务仅绑定 loopback 为主要缓解 | `apps/api/app/security.py`；`apps/api/app/routes/system.py`；`apps/api/app/routes/health.py`；`apps/api/app/main.py` | 已实现（存在加固缺口） | 未做渗透测试；loopback 绑定下外部不可直达；若未来经 Caddy/网关暴露，需补鉴权文档、token 轮换与限流 |
| 4 | API 路由清单：方法、路径、功能、是否鉴权、统一前缀 | 无全局 `/api/v1` 前缀；管理路由前缀 `/api`，健康检查在根路径。详见 3.3 路由清单表 | `apps/api/app/main.py`；`routes/health.py`；`routes/system.py` | 已实现 | 版本号仅体现在响应 `api_version`，URL 未版本化 |
| 5 | 数据库：api 专属库表结构、行数、integrity_check；无独立库需明确说明 | **apps/api 无数据库模块、无 sqlite 连接代码、无独立 DB 文件**（`data/sqlite/` 仅 `ai_center.db`、`file_service.db`）。现有两库结构与行数见 3.4 数据库表清单；integrity_check 均为 `ok` | `grep -rn sqlite/database apps/api/app`（无业务匹配）；Python `sqlite3` URI `mode=ro` 只读打开两库 | 尚未实现（api 无持久化存储） | 未来 Server Core 若需服务注册表、审计记录、备份台账，需新建库表；现有两库分属 ai-center、file-service，api 不应直接耦合 |
| 6 | 配置与 Token：来源、默认值、轮换/过期机制 | 配置全部为 `config.py` 内 Python 常量（绝对路径、127.0.0.1:18082、服务名、版本 0.1.0、`RUN_MODE="local-loopback"`、`ENABLED_MODULES=["health","system"]`）；未读取环境变量覆盖。Token：文件持久化、长期有效、无 TTL、无轮换接口、无失效重登；文件删除后才会重新生成 | `apps/api/app/config.py`；`apps/api/app/security.py` | 已实现（轮换/过期缺失） | 多实例部署时共享同一 token 文件；缺少配置外置（env/配置目录）能力 |
| 7 | 启停机制、健康检查、日志与错误处理（异常处理器、请求日志、敏感信息泄露） | 启停：`start.sh` 拉起 + PID 文件；`stop.sh` 按 PID 停止；`healthcheck.sh` 调 `/health`。错误处理：**未注册自定义 `exception_handler`、无 CORSMiddleware、无请求日志中间件**；uvicorn `--no-access-log`；系统端点仅返回内存/磁盘/版本/uptime 等非敏感信息；源码与响应中不输出 token；未发现堆栈直接回传客户端的路径（异常未被统一捕获，FastAPI/Starlette 默认错误结构） | `apps/api/app/main.py`；`bootstrap/healthcheck.sh`；`grep middleware/exception_handler/logger apps/api/app`（空） | 已实现（可观测性/错误模型薄弱） | 缺少结构化请求日志、统一错误响应模型、审计日志；接入统一网关前需补齐 |
| 8 | 评估：现有 apps/api 能否直接作为新架构统一管理 API（Server Core）基础 | **可作为骨架与鉴权范式复用，不能直接承担 Server Core 职责**。可直接复用：FastAPI 应用装配方式、配置路径隔离、Bearer 依赖与常量时间比较、loopback 绑定约束、系统信息采集（/proc/meminfo、shutil.disk_usage、uptime）、PID/进程身份校验思路（来自 pc_service）。需改造：配置外置与多环境、路由版本化前缀、鉴权扩展（多 token/作用域/轮换）、统一错误处理与请求日志、服务健康聚合（纳入 18083/18084）。缺失能力：服务注册与生命周期管理、系统状态总览聚合、备份/恢复接口、审计日志存储与查询、用户/权限模型、配置管理接口、与前端 website 的数据契约、数据库与迁移管理 | 本报告 3.1–3.7；`runtime/pc_service.py`；`backups/`（空）；`data/sqlite/` 现状 | 骨架可复用；业务能力缺失 | 建议新 Server Core 以 api 的代码风格为基线重构，而非在现有 5 个路由文件上堆叠 |

### 3.3 路由清单表

| 方法 | 路径 | 鉴权 | 功能 | 源码 |
|---|---|---|---|---|
| GET | `/` | 否 | 服务名、状态、docs 链接（`include_in_schema=False`） | `main.py:26` |
| GET | `/health` | 否 | 状态、服务名、API 版本；不含敏感信息 | `routes/health.py:10` |
| GET | `/api/status` | 是（`require_auth`） | 运行状态、uptime、Python 版本、CPU 数、内存（MiB）、磁盘（GiB） | `routes/system.py:47` |
| GET | `/api/info` | 是（`require_auth`） | PC 版本、系统类型、Python 版本、启用模块、运行模式 | `routes/system.py:63` |
| GET | `/docs` | 否（FastAPI 内置 Swagger UI） | 本地 API 文档；loopback 内可访问 | `main.py:15` |
| GET | `/openapi.json` | 否（FastAPI 内置） | OpenAPI 模式 | `main.py:17` |

### 3.4 数据库表清单（只读检查；api 无专属库）

#### `data/sqlite/ai_center.db`（159744B，integrity_check = ok；业务表均 0 行）

| 表名 | 行数 | 主要列（摘要） |
|---|---|---|
| `agents` | 0 | agent_id, name, description, system_prompt, model_id, agent_type, max_steps, max_runtime_seconds, max_model_calls, max_context_tokens, max_concurrency, enabled, created_at, updated_at |
| `agent_permissions` | 0 | permission_id, agent_id, resource_type, resource_id, permission_mode, constraints, created_at, updated_at |
| `agent_runs` | 0 | run_id, agent_id, parent_run_id, model_id, model_name_snapshot, provider_id_snapshot, provider_name_snapshot, status, trigger_type, steps_used, model_calls_used, started_at, finished_at, error_category, error_message, input_summary, output_summary, created_at |
| `run_steps` | 0 | step_id, run_id, parent_step_id, step_order, step_type, tool_id, kb_document_id, kb_chunk_id, workflow_node_id, status, input_hash, input_summary, output_summary, error_category, error_message, started_at, finished_at, duration_ms, created_at, updated_at |
| `models` | 0 | model_id, provider_id, model_name, context_window, max_output_tokens, capability_tags, default_parameters, enabled, created_at, updated_at |
| `providers` | 0 | provider_id, name, protocol, base_url, timeout, retry_limit, enabled, credential_status, default_model_id, created_at, updated_at |
| `audit_logs` | 0 | audit_id, timestamp, actor_type, actor_id, action, resource_type, resource_id, result, detail_hash, detail_summary, ip_or_host |
| `schema_version` | 1 | version, applied_at |

#### `data/sqlite/file_service.db`（32768B，integrity_check = ok）

| 表名 | 行数 | 主要列（摘要） |
|---|---|---|
| `folders` | 0 | folder_id, parent_id, name, created_at, updated_at |
| `files` | 0 | file_id, folder_id, display_name, stored_name, rel_path, size_bytes, mime_type, created_at, updated_at |
| `audit_logs` | 18 | audit_id, action, object_type, object_id, detail, result, created_at |
| `schema_version` | 1 | version, applied_at |
| `sqlite_sequence` | 1 | name, seq（自增序列残留） |

> 说明：以上两库属 ai-center / file-service 服务边界；api 不持有连接，盘点结果仅供 Server Core 规划时参考耦合度。

---

## 4. 可复用 / 需改造 / 缺失能力三栏清单

### 4.1 可直接复用

- 目录与路径约定：`apps/<service>`、`config/{app,secrets}`、`data/{cache,documents,sqlite,uploads}`、`logs`、`runtime/{pid,supervisor,python-venv}`。
- 共享 venv 模式与锁定版本（fastapi/uvicorn/pydantic/uvloop/multipart 等）。
- Secrets 文件权限模型：目录 0700、token 文件 0600、内容不入日志/响应/报告；Bearer + `compare_digest` 鉴权依赖写法。
- 进程管理思路：PID 文件 + `/proc` 快照（starttime/cmdline/exe/cwd/pgid/sid）身份校验，防 PID 复用；仅按 PID 文件停止，禁用 pkill/killall；平台进程隔离注释与代码边界。
- 系统信息采集：`/proc/meminfo` 内存读取、`shutil.disk_usage` 磁盘统计、进程 uptime；loopback（127.0.0.1）绑定原则。
- 脚本化健康检查骨架（目录 → venv → PID → HTTP `/health`，退出码语义）。
- FastAPI 装配与路由拆分方式；`schema_version` 表约定用于数据库迁移版本追踪。

### 4.2 需改造

- **配置外置**：当前常量硬编码于各 `config.py`；需支持环境变量/配置文件、多环境默认值与覆盖顺序。
- **路由版本化**：引入统一前缀（如 `/api/v1`），区分公开健康检查与管理接口。
- **鉴权加固**：token 轮换/过期、多凭据或作用域（admin/read-only）、鉴权信息可审计；token 不必每请求重读文件。
- **进程编排统一**：API 由 start.sh 管理、website/file-service 由 pc_service 管理；需收敛为同一服务管理入口；healthcheck 覆盖全部在管服务。
- **错误处理与日志**：统一异常处理器、结构化请求/业务日志、日志轮转、敏感字段脱敏规则固化。
- **历史状态清理**：陈旧 PID 文件/快照的识别与清理流程需纳入正式运维步骤（当前依赖启动时顺带清理）。
- **DB 访问层规范**：若 Server Core 自建库，需明确连接管理、只读/读写边界、迁移流程，并与现有 ai-center/file-service 库解耦。

### 4.3 缺失能力（当前代码/数据中不存在）

- 服务注册表与服务发现；服务启动/停止/重启/状态聚合的管理 API。
- 跨服务健康状态汇总与依赖关系展示。
- 备份/恢复：`backups/` 为空，无数据库导出、上传文件归档、备份校验与定时策略。
- 审计日志的服务端存储与查询接口（file-service 已有 18 行审计记录样例；api 无审计模块）。
- 用户、角色、权限模型；多租户或多操作者区分。
- 配置管理、功能开关、密钥轮换的管理接口。
- 业务数据模型层（models/schemas/services）与数据库迁移工具链。
- API 层面的限流、CORS 策略、请求追踪（trace/request id）。
- 面向 website 前端的聚合 API 与契约；静态站点与管理 API 的数据通路。
- 自动拉起/崩溃重启机制（当前无 supervisor 集成、无 systemd、容器内无 init 服务管理业务进程）。

---

## 5. 风险与待确认项

### 5.1 运行态风险

1. **全部业务服务停止 + PID 文件残留**：api.pid(1093)、file-service.pid(1272)、website.pid(1103) 对应进程均已退出；若外部流程仅凭 PID 文件判断存活，会误报运行中。待确认：下次授权启动前是否需要人工确认清理陈旧 PID/快照（本次只读未清理）。
2. **无自动重启**：容器内无 systemd，平台 supervisord 未注册本项目程序；进程退出后不会自行恢复。待确认：未来是否允许在用户态启动独立 supervisord（对应 `runtime/supervisor` 模板），以及授权边界。
3. **备份为空**：SQLite 与上传目录无快照；跨会话留存仅由 `persistence-test.txt` 标记验证，未做数据库级备份。待确认：备份目录策略、频率与保留期。

### 5.2 安全与边界风险

4. **单静态 token、无过期/轮换**：现存 api、file-service 各一份；api token 文件缺失时会自动重建。待确认：暴露到网关前的鉴权方案、轮换流程与泄露处置流程。
5. **未鉴权端点**：`/health`、`/`、`/docs`、`/openapi.json`；当前依赖 loopback 绑定隔离。待确认：若经 Caddy/网关反代，哪些端点可对外、哪些必须内网。
6. **平台托管组件只读边界**：`/etc/mcp-vm`（supervisord.conf、supervisord.proxy.conf、Caddyfile）、`/opt/gem` 属平台托管；本次仅读取 grep，未修改、未 reload/restart。`personal-cloud-example.conf` 为注释模板，未被加载；后续接入必须单独授权。
7. **ai-center 定位待确认**：源码、密钥、日志在复核时已被 subtask C 移除/隔离，数据库 `ai_center.db` 保留；`pc_service.py` 注册项注释。待确认：ai-center 在目标架构中是常驻服务、独立隔离模块，还是仅保留历史数据库。

### 5.3 数据与耦合待确认

8. api 无专属数据库；现有 `ai_center.db`、`file_service.db` 的表结构与 0 业务行状态，是否作为 Server Core 元数据库的设计基础，或各自独立演进。
9. `apps/agent`、`apps/mcp` 为空占位；`data/cache`、`data/documents`、`data/uploads/files/{2026-12,tmp}` 为空。待确认：这些目录在新架构中是否保留。
10. 历史 `reports/` 下大量 P1–P4 报告描述的能力，本次仅以当前文件、进程、端口、数据库实测为准；报告与实现不一致之处需在后续阶段逐项核对（本任务未照抄历史结论）。

---

## 6. 持久化复核附录（2026-12-25 09:20）

### 6.1 持久化动作

首轮输出位于独立临时层 `/tmp/p5-phase1/`，临时层文件随后被清空；本次已将两份交付物重建并持久化到项目目录：

- `/home/user/personal-cloud/reports/p5-phase1/A-p1-p2-inventory.md`（本文件）
- `/home/user/personal-cloud/reports/p5-phase1/A-file-manifest.json`（22 条记录；文本关键文件含 sha256，secrets 仅元数据与哈希，不含内容）

### 6.2 复核时与首轮快照的差异（实测，非推断）

| 项目 | 首轮快照 | 持久化复核实测 |
|---|---|---|
| `apps/ai-center/` 源码目录 | 存在（37 个 Python 文件） | **不存在**（目录已移除） |
| `config/secrets/ai_center_token.txt` | 44B，mode 600，sha256 `c61f…39d42` | **文件不存在**；清单中标记 `status: absent`，保留首轮哈希备查 |
| `logs/ai-center.stdout.log` / `ai-center.stderr.log` | 存在（0B / 1392B） | **已移除** |
| `runtime/pc_service.py` ai-center 注册项 | 活动 `Service(...)` 条目，端口 18085 | **整块被注释**，注释标注 “P5 cleanup (subtask C, 2026-12-25): ai-center dedicated metadata service isolated”，并提及回滚归档 `/tmp/p5-cleanup-archive/runtime/pc_service.py.orig`；该归档在复核时也已不存在 |
| `data/sqlite/ai_center.db` | 保留，8 业务表 0 行，integrity ok | **保留**，行数与完整性复核一致 |
| `data/sqlite/file_service.db` | files/folders 0 行，audit_logs 18 行，integrity ok | **保留**，复核一致 |
| 业务进程 / 端口 18082–18085 | 无进程、无监听 | 复核一致：`ps` 无 uvicorn/pc_service；`ss -ltn` 无监听 |
| `api_token.txt`、`file_service_token.txt` | 44B mode 600 | 保留，sha256 与首轮一致（`2193…fd94b`、`b0bf…63f`） |

### 6.3 当前在管服务（以复核时代码为准）

- pc_service `SERVICES`：website 18083、file-service 18084；API 18082 由 `bootstrap/start.sh` 单独管理；ai-center 18085 未注册、无进程、无监听。
- 现存应用源码：`apps/api`、`apps/file-service`、`apps/website`；`apps/agent`、`apps/mcp` 为空。

### 6.4 交付物完整性

- `A-file-manifest.json` 在 `/tmp/p5-phase1/` 与 `reports/p5-phase1/` 两份副本 sha256 一致（`6b94180e225889b85de1c09c0dc4e7ae2e31fdf1979f8cbc62dbb23d51da72e0`）。
- 项目其他业务文件未做改动；本附录之外的源码、配置、数据库保持只读。
