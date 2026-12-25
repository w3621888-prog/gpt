# 附件 E：统一核心数据库架构方案决策（只读调查）

- **项目**：Personal Cloud
- **任务**：P5 收尾核验 · 任务 E（统一核心数据库架构方案决策）
- **调查时间**：2026-12-25（Asia/Shanghai, UTC+8）
- **模式**：**只读（read-only）**。未创建任何数据库；未执行 DDL；未修改 `schema_version` 或任何业务记录；未执行迁移；未对 `.db` / `.db-wal` / `.db-shm` 做写入或 checkpoint；未安装依赖；审计敏感内容未在本报告输出。
- **证据口径**：结论附命令、路径、行号、SQL、哈希；证据不足处标“未验证”，不做推测。

## 状态图例

| 状态词 | 含义 |
|---|---|
| 已验证 | 本轮通过只读 SQL / 源码阅读 / 哈希计算直接取得证据 |
| 部分验证 | 仅部分条件或部分对象取得证据，其余缺证据 |
| 未验证 | 本轮无证据，需未来补充 |
| 仅设计 | 属未来架构草案，尚未编码、未落地 |
| 不具备实施条件 | 当前缺少前置证据或前置动作，不能进入实施 |

---

## 一、结论摘要

**推荐方案：方案 B（有条件的边界划分）——新建独立核心元数据库；`file_service.db` 继续承担文件服务本地元数据，核心域（projects / agents / agent_grants / tasks / task_logs 等）落入独立库；项目—文件关联采用应用层逻辑外键（跨库），不使用跨库物理外键。**

**核心理由（已验证证据支撑）：**

1. 当前 `file_service.db` 是单服务、单模块（file-service）的文件元数据库，其代码访问点集中在 `apps/file-service/app/database.py`，现有表仅 `files / folders / audit_logs / schema_version`，且 `files=0、folders=0、audit_logs=18、schema_version=1`（已验证，见第二节）。
2. file-service **不存在迁移框架**：无 `MIGRATIONS` 注册表、无 `ALTER TABLE`、无版本递增逻辑；`schema_version` 仅在首次 `init_db()` 插入一次 `version=1`（已验证，见第三节）。在该库上继续叠加核心多域表，等于让文件服务库承担 Agent / 任务 / 授权等新域的并发与事务压力，且缺乏现成的版本化迁移骨架。
3. 目标核心表（projects、agents、agent_grants、tasks、task_logs）与文件元数据属于**不同服务边界与生命周期**；独立库可隔离文件服务的备份 / 恢复 / 审计，避免核心域演进反向波及既有文件操作事务。
4. SQLite 为**单文件、单写者**并发模型；未来多服务并发写时，分库可缩小写锁竞争范围。跨库关联由应用层保证一致性（见第六节边界设计）。

**当前是否具备迁移条件：不具备实施条件。** 截至本轮：未做过针对正式库的真实隔离恢复演练；未建立生产备份节奏、WAL 归档与保留期；file-service 侧迁移框架与备份脚本尚未实现（详见第七、八节）。**本推荐仅为架构设计结论，不代表本轮或当前阶段实施。**

> 备注：长周期架构草案 `reports/long-term-architecture.md` §8.1（行 263）曾建议初期单库 `personal_cloud.db`；该草案为早期设计，且其 §7.5 / 行 372 同时写明“模块规模增大或备份隔离成为需求时，再评估分库”。本任务以当前已验证源码与现状为准给出推荐，历史草案不构成实施依据。

---

## 二、两库现状只读核验

### 2.1 核验方法（只读连接）

- 连接串：`file:<绝对路径>?mode=ro`（URI 只读）。
- 未执行任何写 SQL、未 checkpoint、未改文件 mtime；仅 `PRAGMA` 只读读取、`SELECT COUNT(*)`、`sqlite_master` 查询、`integrity_check / quick_check / foreign_key_check`。
- 哈希：直接对主文件 / 侧车文件分块 `sha256`。
- 脚本（只读）：`/home/user/.doubao/agent_mode/workspace/p5verify-scratch/inspect_db.py`。

### 2.2 文件清单、大小、mtime、sha256（已验证）

| 对象 | 绝对路径 | 大小（字节） | mtime（本地） | sha256 |
|---|---|---:|---|---|
| file_service 主库 | `/home/user/personal-cloud/data/sqlite/file_service.db` | 32,768 | 2026-12-24 14:10:03 | `b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc` |
| file_service WAL | `…/file_service.db-wal` | 0 | 2026-12-25 09:19:01 | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`（空文件哈希） |
| file_service SHM | `…/file_service.db-shm` | 32,768 | 2026-12-25 09:31:41 | `fd4c9fda9cd3f9ae7c962b0ddf37232294d55580e1aa165aa06129b8549389eb` |
| ai_center 主库（原位） | `/home/user/personal-cloud/data/sqlite/ai_center.db` | 159,744 | 2026-12-24 16:06:23 | `038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9` |
| ai_center WAL | `…/ai_center.db-wal` | 0 | 2026-12-25 09:24:41 | `e3b0c442…b855`（空文件哈希） |
| ai_center SHM | `…/ai_center.db-shm` | 32,768 | 2026-12-25 09:31:41 | `fd4c9fda9cd3f9ae7c962b0ddf37232294d55580e1aa165aa06129b8549389eb` |
| ai_center 归档备份 | `/home/user/p5-cleanup-archive/db/ai_center.db.backup-20261225-092012` | 159,744 | 2026-12-25 09:20:16 | `40dd53cf54db1e5b68620fcc366677716f14a6927f05e91f7dd8629a454a4fef` |
| 备份 WAL（归档） | `…/ai_center.db.backup-20261225-092012-wal` | 0 | 2026-12-25 09:58 | `e3b0c442…b855`（空文件哈希） |
| 备份 SHM（归档） | `…/ai_center.db.backup-20261225-092012-shm` | 32,768 | 2026-12-25 09:58 | `fd4c9fda9cd3f9ae7c962b0ddf37232294d55580e1aa165aa06129b8549389eb` |

说明：两库 `-wal` 均为 0 字节；`-shm` 为共享内存索引文件，其哈希在两库之间相同不代表库内容相同。

### 2.3 PRAGMA 只读值（已验证）

| PRAGMA | file_service.db | ai_center.db（原位） | ai_center.db 备份 |
|---|---|---|---|
| journal_mode | wal | wal | wal |
| user_version | 0 | 0 | 0 |
| application_id | 0 | 0 | 0 |
| foreign_keys（连接态；库文件不持久化该开关） | 0（只读连接默认 OFF） | 0 | 0 |
| busy_timeout（连接态） | 5000 | 5000 | 5000 |
| page_size | 4096 | 4096 | 4096 |
| schema_version（SQLite 内部 schema 版本号，非业务表） | 4 | 25 | 1 |
| integrity_check | ok | ok | ok |
| quick_check | ok | ok | ok |
| foreign_key_check 违规条数 | 0 | 0 | 0 |

> 注意区分：PRAGMA `schema_version`（SQLite 内部，随 DDL 变化）与业务表 `schema_version`（版本登记行）。本节 `foreign_keys=0 / busy_timeout=5000` 为只读连接读取到的连接态；file-service 托管连接在 `database.py:38-39` 显式开启 `foreign_keys=ON`、`busy_timeout=5000`（见第三节）。

### 2.4 file_service.db 对象与行数（已验证，与基线核对）

**表清单（`sqlite_master`，`type='table'`）：** `audit_logs`、`files`、`folders`、`schema_version`、`sqlite_sequence`。

| 表 | 行数 | 基线（B-data-baseline.json） | 一致性 |
|---|---:|---:|---|
| files | 0 | 0 | 一致（已验证） |
| folders | 0 | 0 | 一致（已验证） |
| audit_logs | 18 | 18 | 一致（已验证） |
| schema_version | 1 | 1 | 一致（已验证） |
| sqlite_sequence | 1 | 1 | 一致（已验证） |

**DDL（取自 `sqlite_master`，与源码 `database.py:57-95` 对应）：**

- `files(file_id TEXT PK, folder_id TEXT, display_name TEXT NOT NULL, stored_name TEXT NOT NULL, rel_path TEXT NOT NULL, size_bytes INTEGER NOT NULL, mime_type TEXT, created_at TEXT NOT NULL, updated_at TEXT NOT NULL, FK folder_id → folders(folder_id) ON DELETE RESTRICT)`
- `folders(folder_id TEXT PK, parent_id TEXT, name TEXT NOT NULL, created_at TEXT NOT NULL, updated_at TEXT NOT NULL, FK parent_id → folders(folder_id) ON DELETE RESTRICT)`
- `audit_logs(audit_id INTEGER PK AUTOINCREMENT, action TEXT NOT NULL, object_type TEXT NOT NULL, object_id TEXT, detail TEXT, result TEXT NOT NULL, created_at TEXT NOT NULL)`
- `schema_version(version INTEGER PK, applied_at TEXT NOT NULL)`

**`schema_version` 业务表内容（已验证）：** `version=1`，`applied_at=2026-12-24T12:58:29+08:00`。

**`audit_logs` 结构与范围（仅结构 / 计数 / 元数据，未输出业务明细）：**

- 列：`audit_id, action, object_type, object_id, detail, result, created_at`。
- `audit_id` 范围：最小 1，最大 18，共 18 行（连续编号）。
- 时间范围（`created_at`）：最早 `2026-12-24T12:59:04+08:00`，最晚 `2026-12-24T14:10:03+08:00`。
- 去重后的 `action / object_type / result`：`upload/file/success`、`delete/file/success`、`create_folder/folder/success`、`delete_folder/folder/success`（result 全为 success）。
- `detail` 列未检出 `token / secret / key` 字样；本报告不打印 `detail` 原值。
- 审计行集合完整性参考哈希（含 `detail`，仅用于未来逐行比对，不输出明文）：`ce8ce32a1003ef64e9b5f03906d85ee59d5dd33dce74ba79c4c2516f9e8d01fc`。

### 2.5 ai_center.db（原位）对象与行数（已验证）

**表（7 张业务表 + 1 张版本表）：** `providers`、`models`、`agents`、`agent_permissions`、`agent_runs`、`run_steps`、`audit_logs`、`schema_version`。行数全部为 0；`schema_version` 行为 `version=1, applied_at=2026-12-24T08:06:23+00:00`。

**索引（已验证，共 26 个，含 `sqlite_autoindex_*`）：** `idx_agents_enabled / idx_agents_model / idx_agents_type`；`idx_audit_actor / idx_audit_resource / idx_audit_result / idx_audit_ts_action`；`idx_models_name / idx_models_provider`；`idx_perm_agent_resource / idx_perm_mode`；`idx_providers_enabled / idx_providers_protocol`；`idx_runs_agent_status / idx_runs_parent`；`idx_steps_run_order / idx_steps_status`；以及各表唯一索引 autoindex。

> 与 `P4-B-database-structure-cross-check.md` §1.1 一致：7 张业务表 + 1 张版本表；本报告未发现缺失表或循环外键，`foreign_key_check=0`。

### 2.6 原位 ai_center.db 与归档备份比对（已验证）

| 比对项 | 原位库 | 归档备份 | 判定 |
|---|---|---|---|
| 大小 | 159,744 | 159,744 | 一致 |
| `sqlite_master` 对象集合（表 + 索引 DDL） | 35 个对象 | 35 个对象 | **完全相同**（无仅一方存在的对象） |
| 各表行数 | 业务表全 0，版本表 1 | 业务表全 0，版本表 1 | 一致 |
| `schema_version` 行 | `(1, 2026-12-24T08:06:23+00:00)` | 同左 | 一致 |
| integrity_check / quick_check / FK | ok / ok / 0 | ok / ok / 0 | 一致 |
| 主文件 sha256 | `038a6bf1…4cddc9` | `40dd53cf…a454a4fef` | **不同** |

**判定（部分验证）：** 备份与原位库在**结构 DDL、索引、行数、版本行**上一致，可用于**结构骨架**恢复参考；但两主文件哈希不同，且备份生成于 2026-12-25 09:20、原位库 mtime 为 12-24 16:06——本轮未取得备份生成时刻的原位库快照哈希，无法证明备份是原位库某一时刻的逐页一致副本。备份为 **SQLite Online Backup API 副本**（见 P5 报告行 165、189；P4-B §8.3），不含源码恢复能力：`/home/user/p5-cleanup-archive/apps/ai-center/SOURCE-BACKUP-NOTE.md` 仅存元数据与哈希，无源码正文。

### 2.7 WAL / SHM 与裸拷贝风险（已验证现状；风险为说明，未执行拷贝）

- 现状：两库 `-wal` 均为 0 字节（无未落盘日志帧）；`-shm` 存在。
- **在未 checkpoint、未保证无写连接的情况下直接复制主库文件的风险（仅说明）：**
  1. WAL 非空时，最新已提交页帧只存在于 `-wal`，裸拷主库会丢失这些提交，导致恢复后数据回退。
  2. `-shm` 是共享内存索引，不能从旧文件可靠重建；恢复时若配套侧车不一致，可能读到错误索引状态。
  3. 备份期间若有写事务进行，主库页面处于迁移中间态，裸拷贝可能复制到撕裂页。
- 合规备份应使用 SQLite Online Backup API（`Connection.backup()`），或在服务停止、WAL 落盘一致后复制主库 + 配套 WAL/SHM；本轮未做任何备份拷贝动作。

---

## 三、现有代码数据库依赖（源码只读阅读）

### 3.1 file-service 数据库访问点（已验证；路径 + 行号）

| 文件 | 函数 / 位置 | SQL / 表依赖 | 说明 |
|---|---|---|---|
| `apps/file-service/app/config.py:14-15` | `SQLITE_DIR`、`DB_PATH` | 库文件 = `data/sqlite/file_service.db` | 连接路径唯一来源 |
| `apps/file-service/app/database.py:34-42` | `connect()` | `sqlite3.connect(config.DB_PATH, timeout=5)`；`PRAGMA foreign_keys=ON`（:38）、`busy_timeout=5000`（:39）、`journal_mode=WAL`（:40） | 唯一连接工厂；未设置 `user_version`、未使用迁移注册表 |
| `database.py:45-102` | `init_db()` | `CREATE TABLE IF NOT EXISTS schema_version / folders / files / audit_logs`；`SELECT version FROM schema_version`；首次 `INSERT INTO schema_version(version, applied_at)` | 仅幂等建表；**无版本递增、无 `ALTER TABLE`、无迁移脚本表** |
| `database.py:105-119` | `record_audit(conn, …)` | `INSERT INTO audit_logs(action, object_type, object_id, detail, result, created_at)` | 审计追加写；与调用方事务同提交/回滚 |
| `database.py:122-123` | `get_folder` | `SELECT * FROM folders WHERE folder_id = ?` | 读 folders |
| `database.py:126-134` | `list_folders` | `SELECT * FROM folders WHERE parent_id … ORDER BY name COLLATE NOCASE` | 读 folders |
| `database.py:137-147` | `create_folder_row` | `INSERT INTO folders(...)` | 写 folders |
| `database.py:150-153` | `folder_has_children` | `SELECT 1 FROM folders WHERE parent_id = ?`；`SELECT 1 FROM files WHERE folder_id = ?` | 读 folders + files |
| `database.py:156-157` | `get_file` | `SELECT * FROM files WHERE file_id = ?` | 读 files |
| `database.py:160-165` | `list_files` | `SELECT * FROM files [WHERE folder_id = ?] ORDER BY created_at DESC` | 读 files |
| `database.py:168-187` | `insert_file_row` | `INSERT INTO files(...)` | 写 files |
| `database.py:190-191` | `delete_file_row` | `DELETE FROM files WHERE file_id = ?` | 写 files |
| `database.py:194-196` | `used_bytes` | `SELECT COALESCE(SUM(size_bytes),0) FROM files` | 配额聚合读 files |
| `apps/file-service/app/routes/folders.py:49-65` | `create_folder` | `BEGIN IMMEDIATE` → 读父文件夹 → 插文件夹 → 写审计 → `commit`；异常 `rollback` | 文件夹创建事务；涉及 folders、audit_logs |
| `routes/folders.py:73-89` | `delete_folder` | `BEGIN IMMEDIATE` → 查存在 → 查子项 → `DELETE FROM folders` → 写审计 → `commit` | 文件夹删除事务 |
| `apps/file-service/app/storage.py:94-121` | `save_upload` | `BEGIN IMMEDIATE` → 查文件夹 → 配额 `used_bytes` → 移动物理文件 → `insert_file_row` → `record_audit` → `commit`；失败 `rollback` + 清理临时 / 残留文件 | 文件上传事务；涉及 folders、files、audit_logs、物理文件 |
| `storage.py:127-143` | `delete_stored_file` | `BEGIN IMMEDIATE` → `get_file` → `delete_file_row` → `record_audit` → `commit` → 删物理文件 | 文件删除事务；涉及 files、audit_logs |
| `routes/files.py:13-25, 28-38, 41-53, 70-89` | usage / list / info / download | 复用 `used_bytes / list_files / get_file` | 只读访问 files（usage 聚合） |

### 3.2 事务边界与并发口径（已验证）

- 写路径均使用 `BEGIN IMMEDIATE`（`folders.py:52,75`；`storage.py:96,133`），成功 `commit`，HTTP 异常或其他异常 `rollback`。
- 元数据（files/folders/audit_logs）与物理文件的一致性：先在事务内写元数据并提交，再处理物理文件；上传失败时回滚元数据并清理临时 / 残留文件（`storage.py:111-119`）。
- 连接为每请求新建、用完关闭（各路由 `try/finally: conn.close()`）；未观察到连接池。
- **file-service 源码中不存在** `MIGRATIONS` 注册表、版本号比较升级、`PRAGMA user_version`、`ALTER TABLE` 或独立迁移目录（grep 结果仅 `database.py` 内建表语句与 3 条 PRAGMA）。

### 3.3 api 服务数据库依赖（已验证）

- `apps/api/app/config.py` 仅创建 `DATA_DIR / "sqlite"` 目录（:37）；**未引用任何 `.db` 文件、未 `import sqlite3`、无数据库连接、无表查询**。
- `apps/api/app/main.py` 仅挂载 `health`、`system` 路由；`apps/api/app/routes/` 下未检出 DB / sqlite / audit 引用（grep 无命中）。
- 结论：api 当前为无状态门面；未来核心域数据库访问将由新建核心服务承担，不属于现有 api 代码依赖。

### 3.4 迁移机制现状（已验证）

| 项 | file-service | ai_center（源码已移除，仅库骨架在） |
|---|---|---|
| 版本表 | `schema_version`，单行 `version=1` | `schema_version`，单行 `version=1` |
| 迁移注册表 | **无**（未验证到任何 `migrations/` 或 `MIGRATIONS`） | P4-B §8 记录旧 `apps/ai-center/app/migrations/` 注册表与单事务迁移；**该源码本轮在 `apps/` 下已不存在**（`apps/agent`、`apps/mcp` 为空目录） |
| DDL 变更方式 | `CREATE TABLE IF NOT EXISTS` 幂等建表 | 旧实现为版本化脚本；现状库为空骨架 |
| 备份辅助 | **未实现**（源码无 `backup()` 调用） | 旧 `database.backup_database` 使用 Online Backup API（P4-B §8.3）；现源码缺失 |

> 服务运行状态（已验证）：`runtime/pid/` 内 `api.pid=1093`、`file-service.pid=1272`、`website.pid=1103`；对应 PID 在本轮查询中不存在，18082 / 18084 端口无监听。即当前无业务服务持有上述库写连接；该状态为只读观察，本轮未启动 / 停止任何服务。

---

## 四、P5 报告歧义定位

### 4.1 冲突原文与行号（`reports/p5-phase1/P5-phase1-final-report.md`）

**表述①——在现有 file_service.db 上演进（同库加表 / 加列）：**

- 行 408（D.5 引言）：
  > “基线：在现有 `file_service.db`（files / folders / audit_logs / schema_version）之上演进；新表建议归入核心元数据库，与归档 `ai_center.db` 解耦。……”
- 行 410（D.5.1 标题）：
  > “### D.5.1 现有表演进（file_service.db 基线）”
- 行 412–423（D.5.1 表）：把 `files`、`folders`、`audit_logs` 直接加 `project_id`、actor、索引等列；行 423 写明 `schema_version` 沿用。
- 行 553（P6 实施目标）：“建立核心元数据库与迁移框架；落地 projects / folders / files 的 project_id 关联……”
- 行 555（P6 修改文件范围）：“新建核心服务目录骨架（如 `apps/core/`）、迁移脚本目录；**演进 `file_service.db` 表结构**；……”
- 行 557（P6 数据库变更）：“按 D.5 草案创建 projects、扩展 folders/files 的 project_id 与索引；……”

**表述②——新表归入独立“核心元数据库”：**

- 行 408（后半句）：“**新表建议归入核心元数据库**，与归档 `ai_center.db` 解耦。”
- 行 553：“**建立核心元数据库**与迁移框架……”

**冲突点：** 行 408 前半句与 D.5.1（行 410–423、555、557）指向“同库演进 `file_service.db`”；行 408 后半句与行 553 指向“独立核心元数据库”。报告未说明：新增的 `projects / agents / agent_grants / tasks / task_logs` 究竟与 `files / folders` 同库，还是分库；也未说明 `files.folder_id` 与未来 `project_id` 的物理外键落在哪个库。这正是任务 E 需要消除的歧义。

### 4.2 B-data-baseline.json 记录了什么（已验证）

路径：`reports/p5-phase1/B-data-baseline.json`（生成于 `2026-12-25T09:19:45+08:00`）。

- `db.path = data/sqlite/file_service.db`；`sha256 = b784238d…794fc`；`mtime = 2026-12-24T14:10:03+08:00`；`integrity_check = ok`；`wal_size=0`、`shm_size=32768`。
- 表基线：`audit_logs=18`、`files=0`、`folders=0`、`schema_version=1`、`sqlite_sequence=1`，并附各表建表 SQL。
- `uploads` 为空（`file_count=0, total_bytes=0`）；`documents` 为空；website 静态文件清单与哈希；token 状态（`ai_center_token.txt` missing；`api_token.txt`、`file_service_token.txt` present，附哈希）。
- **该基线只记录 file_service.db，不含 ai_center.db 结构 / 行数；** 未记录任何“核心元数据库”目标文件路径或分库决策。

### 4.3 历史报告对数据库边界的口径（已验证摘录）

- `reports/long-term-architecture.md` 行 263：初期单库 `personal_cloud.db`；行 372：“初期单库配合 WAL、迁移版本表、备份完整性检查是合理选择；当模块规模增大或备份隔离成为需求时，再评估分库。”行 413：单库还是按模块分库属待确认项。
- `reports/P4-B-database-report.md` §8：旧 ai-center 使用独立 SQLite、版本表单事务迁移；§8.3 Online Backup API 辅助函数；自动备份调度尚未实现（行 231、258）。
- `reports/P4-C-2C-database-migration-acceptance.md`：隔离实验副本上的迁移 / 备份 / 恢复演练；正式库全程未被连接写入（行 4、33）。

---

## 五、方案 A / B 多维对比

> 表中“现状依据”来自第二、三节；并发与容量上限为 SQLite 通用约束说明，**生产规模表现本轮未压测（未验证）**。

| 维度 | 方案 A：演进 file_service.db（同库加核心表） | 方案 B：新建独立核心元数据库（推荐方向） |
|---|---|---|
| 目标表归属 | files / folders / audit_logs + projects / agents / agent_grants / tasks / task_logs / settings 等同库 | files / folders / 文件操作审计 留 file_service.db；projects / members / agents / agent_credentials / agent_grants / applications / tasks / task_logs / settings / 核心审计 入核心库 |
| 现有文件服务兼容性 | 直接改动既有 files/folders DDL（加 `project_id`、索引、可能扩 audit 列）；现有上传 / 文件夹 / 删除事务须回归测试；`database.py` 访问层要扩展 | file-service 表结构与现有事务原则上不动；关联键以应用层引用衔接，现有查询回归面更小 |
| 物理外键 | 可对 `files.project_id → projects`、`tasks.project_id → projects` 使用同库 FK，数据库层保证引用完整 | 跨库不能建物理 FK；项目—文件关联为逻辑外键，由应用事务 / 校验 / 对账保证一致性 |
| 事务边界 | 文件元数据与核心域实体可在同一本地事务提交；跨表回滚由单库事务承担 | 跨库写无单库原子事务；涉及“项目 + 文件登记 + 审计”的一致性需拆为有序本地事务 + 补偿 / 对账；失败补偿策略需设计 |
| 并发写（SQLite 单写者） | 所有域共享同一 WAL 写锁；核心任务高频写与文件上传 / 删除争用同一写锁；连接增多后锁等待风险集中在一个库 | 写锁按库分离；文件服务写与核心任务写各自排队；单库内部仍是单写者，但竞争面缩小 |
| 备份 / 恢复粒度 | 一份备份覆盖全部域；恢复核心域缺陷可能波及文件元数据；备份体积随任务日志增长 | 两库独立备份 / 独立恢复；核心库与文件库互不连带；可按域选择保留期与备份节奏 |
| 审计归属 | 单一 `audit_logs` 同时记文件操作与核心操作；需扩列（actor_type / actor_id / project_id / request_id / hash 等，见 D.5.1 行 422） | 审计分库：文件操作审计留文件库；核心操作审计入核心库；跨库审计关联用 `project_id / actor_id / request_id` 对齐，不依赖物理 FK |
| 历史审计保留 | 18 条既有 `audit_logs` 与新审计同库共存；扩列时须兼容旧行（旧行新列可为空） | 既有 18 条保留在 file_service.db；核心库审计从零开始；历史追溯通过项目 / 对象 ID 对齐，不跨库搬移旧行 |
| 迁移风险 | 现状无迁移框架（第三节 3.4）；在缺版本化迁移骨架的库上叠加多域 DDL，DDL 回滚与版本登记风险更高 | 核心库为全新空库，可一次建好初始 schema 与 `schema_version=1`；file_service.db 不参与核心 DDL，降低对既有数据的改动风险 |
| 双库管理成本 | 单一库、单一连接配置；运维概念最少 | 两套连接串、两套备份 / 完整性检查 / 保留期、两套版本表；需明确库边界与归属，避免后续表错放 |
| 数据迁移风险 | 主要风险在既有 files/folders 加列与审计扩列；当前 files=0、folders=0，空表改动成本低，但 audit_logs=18 行需保留兼容 | 无既有核心业务数据需搬迁（ai_center 业务表全 0）；风险集中在应用层关联与双库一致性设计，不在历史数据搬运 |
| 跨库一致性 | 同库 FK + 事务，引用完整性最强 | 需应用层校验存在性、唯一约束在各自库内、定期对账；须接受“跨库无原子提交”这一前提 |
| 未来规模 | 任务日志、授权、运行记录与文件元数据同库增长；单库体积 / WAL / 备份窗口压力叠加；规模上限未压测 | 各库按域增长；核心任务日志可独立归档；文件库保持小而稳定；规模表现仍需后续压测（未验证） |
| 回滚方案 | 回滚依赖整库迁移前快照；核心域与文件库快照绑定，回滚粒度粗 | 各库独立快照；回滚核心库不影响文件库，反之亦然；跨库补偿记录需另行留存 |
| 与已退役 ai_center 关系 | 若同库演进，易被误读为“复活 ai-center 表结构”；D.5 亦强调与 ai_center 解耦（行 408） | 核心库为新边界；ai_center.db 维持原位空骨架，不作为新库起点，解耦清晰 |
| 代码改造量（初判，未实施估算） | 需改造 `database.py`、路由事务、审计写入与配额查询；新增核心表访问层置于同连接 | 新建核心服务数据库模块与连接；file-service 仅按需要暴露项目上下文；api 维持无状态 |

### 5.1 关键专题分析

**项目—文件关联如何实现**

- 方案 A：`files.project_id` 物理 FK → `projects(project_id)`；删除项目受 `ON DELETE RESTRICT` 约束，历史文件行不级联物理删除（与 D.5.3 行 441 口径一致）。
- 方案 B（推荐）：核心库 `projects.project_id`；文件库 `files` 保存 `project_id` **作为普通引用列（逻辑外键）**；文件服务在上传 / 建文件夹时校验项目存在性（调用核心服务或读取受控视图快照）；删除 / 归档项目时由核心服务协调文件侧标记或归档，数据库层不强制 FK。一致性保障：写顺序（先核心项目落库，再文件登记）、唯一索引在各自库内、定期对账（项目存在性 vs 文件引用悬挂）。

**多服务并发写与 SQLite 写并发上限**

- SQLite WAL 允许多读单写；同一时刻仅一个写事务持有写锁；`busy_timeout=5000`（`database.py:39`）内排队，超时抛 `database is locked`。
- 方案 A 把核心任务写与文件写放入同一写锁队列；方案 B 分库后各自排队。**多 Worker / 多进程、生产数据量下的锁竞争与性能本轮未压测（未验证）**；P4-C 2C §11.2 亦记录未模拟多 Worker、未压测生产规模。

**WAL 检查点与备份策略**

- 当前源码未配置 checkpoint 策略（无 `PRAGMA wal_autocheckpoint` 语句）；WAL 0 字节为当前观察值。
- 备份必须走 Online Backup API；裸拷贝主库不适用于在线备份（见 2.7）。方案 B 可对两库分别制定 checkpoint、备份频次、保留期；方案 A 只能统一策略。

**审计记录归属**

- 文件操作（upload / delete / folder）与核心操作（项目变更、授权、任务提交、Agent 凭证变更）主体不同；分库审计便于各自保留期与权限边界；跨库检索需以 `project_id / actor_id / request_id` 关联。
- 既有 18 条文件审计行保持原位，不搬入核心库。

**未来规模**

- D.5.2 草案含 `tasks`、`task_logs`、`agent_runs` 类增长型记录；任务日志高频追加。分库可让文件库维持小体积；容量与查询性能须在后续阶段以真实规模压测验证（未验证）。

---

## 六、推荐方案与边界设计（仅设计；本轮不实施）

### 6.1 推荐：方案 B（独立核心元数据库），边界如下

**库 1：文件服务库（沿用现状）**

- 文件：`data/sqlite/file_service.db`（路径不变；不新建、不改名）。
- 表归属：`files`、`folders`、`sqlite_sequence`、文件操作 `audit_logs`、`schema_version`（文件库自身版本）。
- 职责：文件 / 文件夹元数据、配额字节聚合、文件操作审计；服务边界为 file-service。
- 关联列（逻辑引用）：`files.project_id`、`folders.project_id`（普通索引列，**不建跨库物理 FK**）。

**库 2：核心元数据库（新建，名称与路径未来阶段定稿；本轮不创建）**

- 建议路径约定：`data/sqlite/core_meta.db`（**草案名，未落地**）。
- 表归属（对应 D.5.2 草案）：`projects`、`project_members`、`agents`、`agent_credentials`、`agent_grants`、`applications`、`tasks`、`task_logs`、`settings`、核心 `audit_logs`、自身 `schema_version`。
- 职责：项目、成员 / 角色、Agent 档案与凭证哈希、授权、应用注册、任务与日志、系统设置、核心操作审计；服务边界为未来核心服务（草案 `apps/core/`）。

### 6.2 关联与一致性策略（仅设计）

1. **标识**：`project_id` 为两库共享业务键；`file_id / folder_id` 由文件库生成；核心库不复制文件物理路径，只存必要引用摘要。
2. **写顺序**：项目先在核心库提交；文件登记事务内校验项目有效（应用层）；文件元数据写文件库；各自审计写本库。
3. **约束**：各库内主键 / 唯一索引 / 同库 FK 由数据库保证；跨库引用不依赖 FK；悬挂引用由对账任务发现并报告（未来设计）。
4. **审计**：文件审计留文件库；核心审计入核心库；统一字段口径（actor_type、actor_id、project_id、request_id、result、时间、摘要 / 哈希），敏感值只存哈希 / 摘要，不存明文凭证。
5. **删除口径**：历史主表软删除 / 归档，不级联物理删除（沿用 D.5.3 行 441）；项目归档与文件归档由应用层编排。
6. **事务前提**：核心实体与文件元数据不存在单库跨库原子事务；设计上把可独立提交的单元切分清楚，并定义失败补偿与对账口径。

### 6.3 明确不纳入本轮的动作

- 不创建 `core_meta.db`；不建上述任何核心表；不改 `file_service.db` 的列或索引；不改 `schema_version`；不迁移 ai_center 表结构或数据；不复活 ai-center 服务。

### 6.4 推荐成立的前提与待确认项（未验证 / 需未来评审）

- 若未来 MVP 阶段明确为**单进程、单 Worker、表数量很少**，单库（方案 A）可降低双库运维成本；该取舍需在 P6 评审结合并发与备份隔离要求再确认。
- 核心库文件命名、连接配置、备份目录、迁移脚本目录、凭证表哈希方案，均为未来阶段定稿项（仅设计）。

---

## 七、P6 迁移前置验收清单（8 项；全部为未来执行项，本轮不执行）

> 本轮状态：以下 8 项**均未在正式库执行**；“验收方法 / 所需证据 / 通过标准”供未来授权阶段使用。

| # | 验收项 | 验收方法（未来执行） | 所需证据 | 通过标准 |
|---|---|---|---|---|
| 1 | 迁移前备份 | 停写或在一致状态下，用 SQLite Online Backup API 备份目标库（核心库 / 文件库分别备份）；记录备份时间、源库路径、源哈希 | 备份文件路径、大小、生成命令 / 脚本、源库与备份哈希、备份时刻服务状态（PID / 端口 / 连接数） | 备份文件生成成功；源库在备份期间无未提交写；备份路径与权限登记入台账 |
| 2 | 备份文件完整性验证 | 对备份执行 `PRAGMA integrity_check`、`quick_check`、`foreign_key_check`；计算备份 sha256 并与备份台账登记值比对 | integrity_check=ok、quick_check=ok、FK 违规=0；备份 sha256 记录；行数快照 | 完整性检查全部 ok；无 FK 违规；哈希与台账一致 |
| 3 | 实际恢复演练（隔离临时位置） | 把备份恢复到隔离临时目录（非生产路径），用只读 / 独立连接打开；核对表、索引、行数、版本号 | 恢复目录路径、恢复所用 Backup API 命令、打开成功截图 / 日志、对象清单、行数、schema_version | 备份可被独立打开；结构与行数与源库一致；重复恢复不损坏数据；生产库未被覆盖 |
| 4 | 行数与哈希比对 | 迁移前 / 后逐表 `COUNT(*)`；关键表行集合哈希（如 audit_logs 行集哈希）；索引 / DDL 文本比对 | 前后行数表、行集哈希、DDL / 索引 diff 报告；差异清单（仅限本次设计新增对象） | 既有表行数不变；历史审计行无丢失；新增对象与设计草案一致；非预期差异为 0 |
| 5 | 外键检查 | `PRAGMA foreign_key_check;` 在迁移前后各执行一次；托管连接保持 `foreign_keys=ON` | 前后 FK 违规条数与明细；连接 PRAGMA 记录 | 违规条数前后均为 0；新增同库 FK 行为（RESTRICT / CASCADE 等）与设计一致 |
| 6 | WAL / SHM 处理策略 | 备份前确认 WAL 状态；备份采用 Backup API；恢复时不手工拼凑旧 SHM；定义 checkpoint 时机、WAL 归档与保留期；记录备份期间 WAL / SHM 大小变化 | 备份前后 `-wal` / `-shm` 大小与哈希、checkpoint 策略说明、恢复侧侧车处理记录 | 备份不依赖裸拷贝主库；恢复后索引一致；WAL 归档与保留期形成书面策略 |
| 7 | 失败回滚方法 | 保留迁移前旧库副本；定义回退步骤（停止核心写连接 → 恢复旧库 → 回退服务版本 / 配置 → 对账审计）；明确 RTO / RPO 目标；区分事务内回滚与提交后备份恢复 | 旧库快照路径与哈希、回滚步骤文档、RTO / RPO 目标值、补偿 / 对账记录口径、演练结果 | 提交后失败可由预迁移快照恢复；回滚后库可打开且历史审计完整；RTO / RPO 满足书面目标；回滚不删除历史审计 |
| 8 | 迁移后历史审计记录验证 | 对 file_service.db 既有 18 条 `audit_logs` 逐行核对：`audit_id` 连续 1–18、行数 18、行集哈希与基线 `ce8ce32a…8d01fc` 一致；`detail` 不含明文凭证 | 前后审计行数、audit_id 范围、行集哈希、抽样字段（action/object_type/result/时间，不含明文 detail）比对报告 | 18 条记录全部存在且未被改写；行集哈希匹配；无敏感明文进入新审计表或日志 |

### 7.1 P4-C-2C 恢复演练性质核查（已验证引用）

- `reports/P4-C-2C-database-migration-acceptance.md` 行 4：“完全隔离的测试数据库迁移演练；正式数据库全程未被连接写入。”行 33：故障注入、并发写入、备份恢复全部作用于 `databases/` 下实验副本。
- 行 146–157（§8 备份与恢复 C5）：备份可正常打开、恢复后行数 / 表哈希 / 版本号匹配、重复恢复未损坏；备份与恢复使用 `Connection.backup()`；裸拷贝仅作对照（`raw-copy-contrast.db`），不被批准为备份方式。
- 行 187、226（§9.3、§11.2）：备份快照之后写入的数据不在快照内；生产备份节奏、WAL 归档周期、备份保留期未验证；备份恢复仅验证单次 Backup API 链路。
- **判定：** P4-C 2C 的恢复证据来自**隔离实验副本**（`/tmp/p4c-stage2-acceptance/2c-database/...`，本轮该 `/tmp` 路径不在持久盘，证据文件未在本轮复核到实体）；**不构成对当前正式 `file_service.db` / `ai_center.db` 的真实生产恢复演练。**

---

## 八、备份与恢复能力现状判定

| 能力项 | 现状判定 | 证据 |
|---|---|---|
| file_service.db 在线备份脚本 / 调度 | **未验证（源码未见备份调用；未实现）** | `apps/file-service/app/` 全量 grep 无 `backup()`、无定时任务配置 |
| ai_center.db 备份 | **部分验证**：存在一份 Online Backup API 归档副本，结构 / 行数与原位一致；未做正式库恢复演练 | 2.6 节哈希与对象比对；P5 报告行 165、189 |
| 正式库隔离恢复演练 | **未验证 / 不具备实施条件**：仅隔离实验副本演练（P4-C 2C §3、§11.2） | 7.1 节引用 |
| 完整性检查（当前快照） | **已验证 ok**：三库 `integrity_check / quick_check=ok`，FK 违规 0 | 2.3 节 |
| 备份完整性（sha256 + integrity）对正式 file_service.db | **未验证**：本轮未生成任何备份；基线哈希仅为当前主文件哈希 | B-data-baseline.json；2.2 节 |
| 生产备份节奏 / WAL 归档 / 保留期 | **未验证** | P4-C 2C §11.2；P4-B §8.3 行 231、258 |
| 恢复后审计行可追溯性 | **部分验证**：本轮取得 18 行行集哈希与元数据；未经历恢复过程 | 2.4 节 |

**总体判定：备份体系尚未通过生产验收；不得宣称现有备份可保证正式库在故障后完整恢复。**

---

## 九、未验证 / 阻塞项清单

1. **多 Worker / 多进程并发写下的 SQLite 锁竞争、吞吐与超时表现：未验证**（P4-C 2C §11.2 同口径；本轮未压测）。
2. **生产规模数据量下的查询性能、索引选择性、任务日志归档策略：未验证。**
3. **正式 file_service.db 的备份文件、备份哈希、隔离恢复演练：未验证（不具备实施条件）。**
4. **生产备份频次、WAL 归档周期、备份保留期、备份加密 / 权限台账：未验证。**
5. **核心库（方案 B）最终文件名、路径、连接配置、迁移脚本目录、凭证哈希算法：未验证（仅设计草案）。**
6. **跨库对账机制、悬挂引用检测、补偿事务流程：未验证（尚未设计编码）。**
7. **归档备份能否作为原位 ai_center.db 的逐页一致副本恢复：部分验证**——结构 / 行数一致，但两主文件哈希不同，缺备份时刻原位快照哈希对照。
8. **旧 ai-center 源码正文恢复：未验证 / 不具备条件**——归档仅存元数据与哈希，无源码文件（`SOURCE-BACKUP-NOTE.md`）。
9. **当前服务是否完全无遗留写连接：部分验证**——端口未监听、PID 不存在；本轮未枚举文件句柄或进程映射，不能排除其他进程持有未释放连接。
10. **方案 A 在真实文件操作事务上的回归成本：未验证**（本轮未编码、未跑接口回归）。

### 9.1 风险与禁止事项重申（本轮遵守情况）

- 本轮**未**创建数据库；**未**执行 DDL；**未**迁移；**未**修改 `schema_version`；**未**改任何业务记录；**未**对 `.db / -wal / -shm` 执行写入或 checkpoint；**未**安装依赖；报告未输出 token / secret / 密钥明文。
- 本报告为只读调查结论；第六节边界设计不构成实施授权。任何建库、建表、加列、迁移、备份恢复动作均须在后续独立授权与验收清单通过后执行。
