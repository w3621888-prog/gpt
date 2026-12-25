# P3 网站服务 + 文件服务盘点与清理前数据安全基线（子任务 B）

> 全程只读：未修改/删除/移动任何用户文件、数据库、配置；未安装依赖、未启停服务、未执行 kill。数据库以 `file:<path>?mode=ro`（`uri=True`）只读打开，未执行写操作或迁移。
> 注：本报告与基线 JSON 持久化于 `reports/p5-phase1/`；首次采集于 `/tmp/p5-phase1/`，临时层重置后按未变化的现场数据重建。

## 一、结论摘要

| 项目 | 结论 |
|---|---|
| 文件服务（file-service） | FastAPI 本地回环服务，Host `127.0.0.1`，端口 `18084`；源码 9 个 Python 文件；Bearer Token 鉴权；实现上传/下载/列表/详情/删除 + 文件夹增删；**未实现**重命名、复制、移动、在线编辑、搜索。 |
| 网站服务（website） | FastAPI 纯静态托管，Host `127.0.0.1`，端口 `18083`；仅挂载 `apps/website/public/`，无后端 API、无上传/写接口；静态资源 4 个文件，共 1893 字节。 |
| 运行状态 | **两个服务当前均已退出（stale PID 记录残留）**：file-service PID 1272、website PID 1103，`/proc` 下均不存在；18083/18084 端口无监听。本次未清理 PID 文件。 |
| 数据库 | `data/sqlite/file_service.db`（32768 B），`integrity_check = ok`，WAL 大小 0，shm 32768 B；`files=0`、`folders=0`、`audit_logs=18`（历史测试动作残留）、`schema_version=1`、`sqlite_sequence=1`。DB 哈希与既有基线一致。 |
| 用户数据 | `data/uploads/files` 下 **0 个文件、0 字节**（仅空目录 `2026-12/`、`tmp/`）；`data/documents` 为空。 |
| 基线完整性 | `api_token.txt`、`file_service_token.txt` 哈希与基线一致（unchanged=true）；`ai_center_token.txt` 当前**缺失**（归属 ai-center 子任务，需复核）；public 4 文件哈希已全量记录。 |
| 可复用性 | 鉴权依赖注入、根目录限定 + 符号链接拒绝、UUID 存储名隔离、配额事务一致性、目录/文件权限、审计表、PID 快照身份校验等机制可复用于新架构；多项目工作区根、项目级授权、项目配额、重命名/移动/复制/搜索等需改造。 |

## 二、环境基线复核

| 项 | 复核结果 |
|---|---|
| 项目根 | `/home/user/personal-cloud`（uid=1234, gid=1234） |
| Python | 3.12.11（无 sqlite3 CLI，使用 python3 sqlite3 模块） |
| Node | v22.24.0 |
| 共享 venv | `runtime/python-venv/bin/python` 存在；两个服务复用同一 venv 依赖 |
| 端口观察 | `/proc/net/tcp` 监听列表中 **未见 18083、18084**；18082（api）、18085（ai-center）不在本子任务范围，仅记录现象 |
| PID/快照 | `runtime/pid/file-service.pid=1272`、`website.pid=1103`；对应 snapshot.json 记录 cmdline/exe/cwd/pgid/sid/host/port；两 PID 在 `/proc` 均不存在，控制器 `status()` 会判为 stale（本次未调用 start/stop） |

## 三、文件服务 apps/file-service 盘点

### 3.1 源码结构与入口

```
apps/file-service/
├── README.md                  # 服务说明：回环、18084、上传根、1 GiB 配额、单文件 50 MiB
├── requirements.txt           # fastapi 0.168.4 / uvicorn 0.58.0 / python-multipart 0.0.37
└── app/
    ├── __init__.py
    ├── main.py                 # FastAPI 实例、安全响应头、/health、路由挂载；关闭 docs/redoc/openapi
    ├── config.py              # 路径、Host/Port、配额常量、边界校验（目录 0700、符号链接拒绝）
    ├── security.py            # Bearer Token 读取/生成/校验（compare_digest）
    ├── database.py            # SQLite 连接、schema、行操作、配额统计、审计写入
    ├── storage.py             # 文件名清洗、路径解析、配额检查、临时文件落盘、物理删除
    └── routes/
        ├── __init__.py
        ├── files.py            # /api/files 路由
        └── folders.py          # /api/folders 路由
```

| 项 | 值 |
|---|---|
| 入口模块 | `app.main:app`（uvicorn 启动） |
| 启动命令（经 `runtime/pc_service.py`） | `<venv-python> -m uvicorn app.main:app --host 127.0.0.1 --port 18084 --no-access-log`，cwd=`apps/file-service` |
| 启动脚本 | `bootstrap/file-service.sh` → `runtime/pc_service.py file-service <command>` |
| Host / Port | `127.0.0.1` / `18084` |
| venv | `runtime/python-venv`（共享项目 venv） |
| 上传根 | `data/uploads/files/`；元数据库 `data/sqlite/file_service.db` |

### 3.2 认证机制

| 点 | 实现 |
|---|---|
| Token 来源 | `config/secrets/file_service_token.txt`；不存在时由 `secrets.token_urlsafe(32)` 生成并写盘（0600） |
| 校验方式 | `Authorization: Bearer <token>`；`secrets.compare_digest` 恒定时间比较；缺失/方案不符/不匹配 → 401 + `WWW-Authenticate: Bearer` |
| 覆盖方式 | 每个业务路由以 `Depends(security.require_auth)` 注入依赖 |
| 未鉴权路由 | 仅 `GET /health`（返回 service/version/host/port/status 元信息，不读取任何用户文件）；其余路由全部鉴权 |
| 备注 | `require_auth` 每次请求调用 `load_or_create_token()` 读取文件；单用户本地场景下无缓存失效问题，多用户改造时需调整 |

### 3.3 功能路由清单

| 方法 | 路径 | 鉴权 | 功能 | 实现位置 |
|---|---|---|---|---|
| GET | `/health` | 否 | 健康检查（元信息） | main.py |
| GET | `/api/files/usage` | 是 | 配额用量：used/total/remaining/单文件上限 | routes/files.py |
| GET | `/api/files` | 是 | 文件列表（可按 folder_id 过滤） | routes/files.py |
| GET | `/api/files/{file_id}` | 是 | 文件元信息详情（404） | routes/files.py |
| POST | `/api/files/upload` | 是 | 上传（multipart，可选 folder_id）；201 | routes/files.py → storage.save_upload |
| GET | `/api/files/{file_id}/download` | 是 | 下载（FileResponse，display_name 作为下载文件名） | routes/files.py |
| DELETE | `/api/files/{file_id}` | 是 | 删除元数据行 + 物理文件；审计记录 | routes/files.py → storage.delete_stored_file |
| GET | `/api/folders`、`/api/folders/` | 是 | 根目录内容（文件夹 + 文件） | routes/folders.py |
| GET | `/api/folders/folder/{folder_id}` | 是 | 指定文件夹内容；文件夹不存在 404 | routes/folders.py |
| POST | `/api/folders` | 是 | 创建文件夹（name 1–120，可选 parent_id）；201 | routes/folders.py |
| DELETE | `/api/folders/folder/{folder_id}` | 是 | 删除空文件夹；含子项/文件 → 409 | routes/folders.py |

**未实现**：重命名、复制、移动、在线编辑（文本保存）、全文/名称搜索、批量操作、版本历史、分享链接。

### 3.4 路径安全（代码层评估）

| 风险点 | 防护实现 | 位置 | 评估 |
|---|---|---|---|
| 目录穿越 `../` | `resolve_store_path()`：拒绝空路径与绝对路径（`startswith("/")`）；`(FILE_STORE / rel).resolve()` 后检查 `root in candidate.parents`，越界 → 400 | storage.py | 根目录限定基于 resolve 后的真实路径，逻辑闭合 |
| 绝对路径注入 | 同上，`rel_path` 以 `/` 开头直接 400 | storage.py | 已覆盖 |
| 符号链接 | 解析后 `candidate.is_symlink()` → 400；启动时 `config.validate_boundaries()` 遍历 UPLOAD_ROOT 拒绝既有符号链接；website/public 同样校验 | config.py / storage.py | 启动期全量扫描 + 访问期单点检查 |
| 文件名注入 | `safe_filename()`：NFKC 规范化、去首尾空白；`.`/`..` 兜底为 `file`；`/ \\ 及控制字符(0x00–0x1f)` 替换为 `_`；base 限长 120、扩展名限长 20 | storage.py | 显示名仅入库，不参与物理路径拼接 |
| 物理文件名 | `stored_name = uuid4().hex + ext`；`rel_path = 月份目录 / stored_name`；用户可控的 display_name 不触达文件系统 | storage.py | 用户文件名与存储名隔离，防同名覆盖与路径注入 |
| 根目录越界 | 启动校验 UPLOAD_ROOT / FILE_STORE / SQLITE_DIR resolve 后必须位于 PC_BASE 之内；目录 `chmod 0700` | config.py | 启动期边界锁定 |
| 残余绕过观察 | 上传目标目录由服务自建（月份目录）；未提供用户指定物理子路径的接口；folder_id 仅关联数据库文件夹，不拼接文件系统路径 | routes / storage | 当前代码面未见可穿越到上传根之外的入口；改造多项目根时须沿用同一 resolve + 父级检查模式 |

### 3.5 上传限制

| 项 | 实现 / 默认值 |
|---|---|
| 单文件大小 | 50 MiB（`MAX_FILE_BYTES`）；先校验声明大小（`file.size` / Content-Length），落盘时按 1 MiB 分块累计，超限删除临时文件并 413 |
| 全局配额 | 1 GiB（`TOTAL_QUOTA_BYTES`）；`used_bytes = SUM(files.size_bytes)`；超限 413 |
| 配额统计口径 | 仅统计 `files` 表中已提交记录的 `size_bytes`；临时 `.part` 文件在失败路径清理，不计入配额 |
| 扩展名 / MIME 限制 | **无白名单或黑名单**；仅保存 `content_type` 到元数据；扩展名随文件名清洗保留 |
| 文件名处理 | 见 3.4；扩展名不做安全类型判定 |
| 权限 | 临时文件 0600，最终文件 0600，父目录 0700 |
| 一致性 | `BEGIN IMMEDIATE` 事务内：文件夹存在性校验 → 配额复核 → 移动临时文件 → 插入文件行 → 审计；提交后落盘结果持久化；异常回滚并删除临时文件/残留物理文件 |

### 3.6 操作审计

| 点 | 说明 |
|---|---|
| 存储位置 | SQLite 表 `audit_logs`（非独立文本日志） |
| 字段 | `audit_id`(自增主键)、`action`、`object_type`、`object_id`、`detail`、`result`、`created_at`(ISO 本地时区) |
| 已记录动作 | `upload`、`delete`（file）、`create_folder`、`delete_folder`；detail 含 size 或 name；result 当前均为 `success` |
| 未记录 | 下载、列表、详情、用量查询等只读动作；无操作者/IP/请求 ID 字段（单用户本地设计） |
| 运行日志 | uvicorn `--no-access-log`；stdout 日志为空，stderr 仅启动/关闭 INFO；业务错误经 HTTPException 返回 |

### 3.7 数据库 file_service.db（只读查询）

| 表 | 行数 | 用途 |
|---|---|---|
| `schema_version` | 1 | Schema 版本（SCHEMA_VERSION=1）与应用时间 |
| `folders` | 0 | 文件夹树：folder_id、parent_id（自引用外键，ON DELETE RESTRICT）、name、created_at、updated_at |
| `files` | 0 | 文件元数据：file_id、folder_id（外键 RESTRICT）、display_name、stored_name、rel_path、size_bytes、mime_type、created_at、updated_at |
| `audit_logs` | 18 | 操作审计（见 3.6） |
| `sqlite_sequence` | 1 | 自增序列（audit_id） |

- 完整性：`PRAGMA integrity_check = ok`；journal_mode = WAL；`-wal` 大小 **0**（无未提交残留）；`-shm` 32768 B（共享内存正常残留）。
- 元数据/配额/审计归属：文件元数据在 `files`；配额由 `files.size_bytes` 求和；审计在 `audit_logs`；物理文件位于 `data/uploads/files/`。
- 一致性观察：`files/folders` 为空而 `audit_logs` 保留 18 条历史记录，与上传目录为空一致（测试文件与文件夹已删除，审计行按设计保留）。
- 只读连接未产生写操作；DB 哈希直接对主文件计算（未依赖连接产生的 shm 状态）。

### 3.8 服务管理与组件关系

| 组件 | 关系 |
|---|---|
| `bootstrap/file-service.sh` | 薄包装：定位共享 venv，转交 `runtime/pc_service.py file-service` |
| `runtime/pc_service.py` | 服务控制器：注册 service（模块、cwd、host、port、pid/snapshot/stdout/stderr 路径）；argv 数组启动（`shell=False`）；PID 文件 + snapshot.json 双重记录；身份校验比对 cmdline 前缀、exe、cwd、pgid、sid、host、port、starttime（防 PID 复用）；`/health` 轮询；仅管理本项目服务，不触碰平台 Supervisor/Nginx/Caddy/gost 等进程 |
| 健康检查 | `GET /health`；控制器启动后与 `health` 命令复用 |
| 错误处理 | 控制器 CLI 输出受控 JSON 错误，不向服务日志抛 traceback；业务层 HTTPException 带状态码与 detail |
| 当前状态 | PID 1272 已退出，PID 文件与快照残留；端口未监听；日志显示历史多次正常启动/关闭，最后一次启动后未见关闭记录（进程已不在） |

### 3.9 作为新架构 Project Manager / File Manager 工作区基础的评估

**可直接复用的安全机制**

1. Bearer Token 鉴权依赖注入模式（`Depends` 统一挂接，便于后续替换为会话/项目凭证）。
2. 根目录安全模型：resolve 后父级包含检查 + 符号链接拒绝 + 启动期边界扫描。
3. UUID 存储名与用户显示名隔离，避免同名覆盖与文件名注入。
4. 配额与元数据行同事务提交，失败回滚并清理临时/残留物理文件的一致性模式。
5. 权限基线：目录 0700、文件 0600、Token 文件 0600；安全响应头；关闭 OpenAPI 文档。
6. 审计表结构与写入点（动作/对象/详情/结果/时间）。
7. 进程身份快照校验控制器（PID 不复用校验、cwd/exe/cmdline 绑定）。

**需要改造的点**

1. **多项目工作区根**：当前单一 `FILE_STORE`；需引入 `project_id` → 独立根目录映射，每个项目根独立做 resolve 边界与符号链接校验。
2. **项目级授权**：当前单 Token 全局放行；需项目级 ACL / 角色（成员/只读/管理员），鉴权依赖需接收项目上下文。
3. **项目级配额**：全局 1 GiB → 按项目配额；`used_bytes` 按 project_id 分组统计。
4. **Schema 扩展**：`folders/files` 增加 `project_id` 与对应外键/唯一约束；审计表增加 `actor`、`project_id`、只读访问记录。
5. **缺失能力补齐**：重命名、移动、复制、目录/文件搜索、批量操作（新 File Manager 通常需要）。
6. **类型策略**：按需补充扩展名/MIME 白名单或黑名单（当前完全不限制）。
7. **Token 模型**：单文件静态 Token 需替换为可轮换、可撤销、可按项目授权的凭证体系。

## 四、网站服务 apps/website 盘点

### 4.1 源码与静态资源清单

| 路径 | 大小(B) | 最后修改 | 说明 |
|---|---|---|---|
| `app/main.py` | — | 2026-12-24 12:40 | FastAPI 实例；安全响应头；`/health`；StaticFiles 挂载 `/`，`html=True` |
| `app/config.py` | — | 2026-12-24 12:40 | Host/Port、PUBLIC_ROOT；启动期校验 public 目录不逃逸 website 根并拒绝符号链接 |
| `app/__init__.py` | — | 2026-12-24 12:40 | 包标记 |
| `public/index.html` | 597 | 2026-12-24 12:40:29 | 页面标题 `Personal Cloud Website`；中文界面；引用 css/js/svg |
| `public/css/style.css` | 882 | 2026-12-24 12:40:33 | 面板样式，支持浅色/深色自适应 |
| `public/js/app.js` | 205 | 2026-12-24 12:40:34 | DOM 状态文本更新；**无 fetch/XHR/WebSocket，无后端 API 调用** |
| `public/images/cloud.svg` | 209 | 2026-12-24 12:40:36 | 云图标 |

- public 合计 **4 个文件、1893 字节**；无嵌套目录以外的资源；无 HTML 内联脚本外链。
- 站点性质：本地静态展示页（landing/status 页），标题 “Personal Cloud Website”，副标题 “Local static website service”。

### 4.2 启动方式、端口、PID 状态

| 项 | 值 |
|---|---|
| 入口模块 | `app.main:app`；cwd=`apps/website` |
| 启动命令 | `<venv-python> -m uvicorn app.main:app --host 127.0.0.1 --port 18083 --no-access-log` |
| 启动脚本 | `bootstrap/website.sh` → `runtime/pc_service.py website` |
| Host / Port | `127.0.0.1` / `18083` |
| PID / 快照 | PID 1103，snapshot 记录端口 18083、cwd `apps/website`；`/proc/1103` 不存在；端口未监听（stale） |
| 后端依赖 | 无；纯静态托管，无上传、无 shell、无管理写接口；不依赖 file-service 或数据库 |

### 4.3 网站数据完整性概览（未改动任何文件）

- public 目录 4 文件齐全，引用资源（css/js/svg）均存在；哈希见 JSON `website_public`。
- 服务自身不写数据目录；无独立网站数据库。

## 五、清理前数据安全基线摘要

机器可读清单：`reports/p5-phase1/B-data-baseline.json`（结构见第七节）。

| 基线对象 | 数量 | 体量 | 完整性结论 |
|---|---|---|---|
| `data/uploads/files`（递归常规文件） | 0 | 0 B | 仅空目录 `2026-12/`、`tmp/`；未超 500 文件阈值，全部计算哈希（空集） |
| `data/documents` | 0 | 0 B | 确认为空目录 |
| `apps/website/public` | 4 | 1893 B | 全量 sha256 已记录 |
| `data/sqlite/file_service.db` | 1 | 32768 B | sha256 与基线一致；integrity ok；WAL=0；mtime 2026-12-24 14:10:03 +08:00 |
| Token 文件 | 3（2 现存） | 现存各 44 B | `api_token.txt`、`file_service_token.txt` unchanged=true；`ai_center_token.txt` 缺失（status=missing，需 ai-center 子任务复核）；报告不输出哈希明文 |
| `config/app` | 0 文件 | — | 目录为空；P3 运行配置内嵌于 `apps/*/app/config.py`，无独立配置文件需哈希 |

### 5.1 数据库基线细节

- DB sha256：`b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc`（与基线 `file_service.db` 条目一致）。
- 表结构 CREATE 语句、行数、integrity 结果已写入 JSON `db.tables[]`。

### 5.2 基线方法说明

- 文件哈希：SHA-256，分块读取；DB 主文件直接哈希，未经过写连接。
- 数据库：URI `mode=ro` 只读打开；仅执行 `SELECT` 与 `PRAGMA integrity_check / journal_mode`；未执行 `CREATE/INSERT/UPDATE/DELETE/VACUUM/迁移`。
- Token 比对：仅输出 `unchanged` 布尔值与 `status`，不回显哈希或明文。

## 六、风险与待确认事项

1. **服务停止 + PID 残留**：18083/18084 未监听，PID 1103/1272 已退出；按只读要求未删除 PID/快照文件。后续由控制器 `status` 识别 stale 后在授权阶段清理，避免误杀复用 PID。
2. **历史审计记录保留**：18 条 audit_logs 对应已删除的测试文件/文件夹；清理数据库前需确认这些审计记录是否需保留归档。
3. **无文件类型限制**：上传不校验扩展名/MIME；当前仅回环访问、配额与大小受限，风险有限；对外开放或多项目化前应补充类型策略。
4. **只读动作未审计**：下载/列表/详情不写审计；若新架构有合规要求，需补充访问日志。
5. **`config/app` 为空**：若后续架构预期在此放置 P3 配置，当前无文件可纳入基线；现状以源码 `config.py` 为准。
6. **`ai_center_token.txt` 缺失**：该 Token 归属 ai-center（18085）服务，不在 P3 文件/网站服务范围内；需对应子任务确认是被清理、轮换还是尚未生成。
7. **未复核范围**：18082（api）、18085（ai-center）及其数据库/数据目录属其他子任务；本报告仅记录端口观察现象，未读取其业务数据。

## 七、交付物

| 文件 | 内容 |
|---|---|
| `reports/p5-phase1/B-p3-inventory.md` | 本盘点报告 |
| `reports/p5-phase1/B-data-baseline.json` | `generated_at, db{path,sha256,mtime,integrity_check,wal_size,shm_size,tables[{name,rows,sql}]}, uploads[{rel,size,mtime,sha256}], uploads_summary{file_count,total_bytes,hash_truncated}, documents[], website_public[{rel,size,sha256}], tokens[{name,path,sha256,unchanged,status}], configs[{path,sha256}]` |
