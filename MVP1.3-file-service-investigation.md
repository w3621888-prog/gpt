# MVP1.3 P3 file-service 只读技术调查报告

- 调查时间：2026-12-25（Asia/Shanghai）
- 调查方式：静态阅读源码、只读 SQLite 连接、文件系统元数据统计；未读取业务文件内容、未读取 Token/密码/密钥、未发起 HTTP 请求、未启动或停止服务。
- 本轮明确不实施：文件上传、下载、删除、重命名、移动、创建目录、文件夹上传、ZIP 打包、数据库迁移或任何文件写入功能。

## 1. 实际检查路径

### 1.1 代码与配置

- `/home/user/personal-cloud/apps/file-service/app/main.py`
- `/home/user/personal-cloud/apps/file-service/app/config.py`
- `/home/user/personal-cloud/apps/file-service/app/database.py`
- `/home/user/personal-cloud/apps/file-service/app/storage.py`
- `/home/user/personal-cloud/apps/file-service/app/security.py`
- `/home/user/personal-cloud/apps/file-service/app/routes/files.py`
- `/home/user/personal-cloud/apps/file-service/app/routes/folders.py`
- `/home/user/personal-cloud/apps/file-service/README.md`
- `/home/user/personal-cloud/apps/file-service/requirements.txt`
- `/home/user/personal-cloud/apps/management-api/app/main.py`
- `/home/user/personal-cloud/apps/management-api/app/config.py`
- `/home/user/personal-cloud/apps/management-api/app/collectors.py`
- `/home/user/personal-cloud/apps/management-api/app/security.py`
- `/home/user/personal-cloud/preview/admin-panel-mvp1/src/pages/Projects.tsx`
- `/home/user/personal-cloud/preview/admin-panel-mvp1/src/pages/Files.tsx`
- `/home/user/personal-cloud/preview/admin-panel-mvp1/src/lib/mgmtClient.ts`
- `/home/user/personal-cloud/preview/admin-panel-mvp1/src/hooks/useMgmtResource.ts`
- `/home/user/personal-cloud/preview/admin-panel-mvp1/vite.config.ts`

### 1.2 文件系统与数据库

- `/home/user/personal-cloud/data/documents/`
- `/home/user/personal-cloud/data/uploads/`
- `/home/user/personal-cloud/data/uploads/files/`
- `/home/user/personal-cloud/data/projects/`
- `/home/user/personal-cloud/data/sqlite/`
- `/home/user/personal-cloud/data/sqlite/file_service.db`

## 2. 文件系统现状（仅元数据）

| 路径 | 是否存在 | 权限/属主 | 元数据统计 | 符号链接/特殊文件 |
|---|---:|---|---|---|
| `data/documents/` | 是 | `0755`，`1234:1234`（user:user） | 0 个文件/目录条目；目录自身 4,096 B | 无 |
| `data/uploads/` | 是 | `0700`，`1234:1234` | 递归 3 个目录、0 个普通文件；目录自身 4,096 B | 无 |
| `data/uploads/files/` | 是 | `0700`，`1234:1234` | 递归 2 个目录：`2026-12/`、`tmp/`；0 个普通文件；目录自身 4,096 B | 无 |
| `data/projects/` | 否 | 不适用 | 未创建，符合“不存在时显示尚未配置”的现状 | 不适用 |
| `data/sqlite/` | 是 | `0700`，`1234:1234` | 6 个普通文件，逻辑大小合计 258,048 B；均为 `0600` | 无 |

`data/sqlite/` 下实际有两个数据库及其 WAL/SHM 侧车：

| 文件 | 大小 | 权限/属主 |
|---|---:|---|
| `ai_center.db` | 159,744 B | `0600`，`1234:1234` |
| `ai_center.db-shm` | 32,768 B | `0600`，`1234:1234` |
| `ai_center.db-wal` | 0 B | `0600`，`1234:1234` |
| `file_service.db` | 32,768 B | `0600`，`1234:1234` |
| `file_service.db-shm` | 32,768 B | `0600`，`1234:1234` |
| `file_service.db-wal` | 0 B | `0600`，`1234:1234` |

说明：

- 未发现符号链接、设备文件、FIFO、Socket 或硬链接数大于 1 的普通文件。
- `data/uploads/files/2026-12/` 与 `data/uploads/files/tmp/` 当前均为空。
- 本轮没有创建 `data/projects/`。
- 只读 SQLite 连接可能更新 `file_service.db-shm` 这类 WAL 运行时侧车文件的修改时间；未执行写入、迁移或 checkpoint。主数据库 `file_service.db` 大小仍为 32,768 B。

## 3. file-service 当前结构与启动方式

### 3.1 目录结构

当前 `apps/file-service/` 非常精简：

```text
apps/file-service/
├── README.md
├── requirements.txt
└── app/
    ├── __init__.py
    ├── main.py
    ├── config.py
    ├── database.py
    ├── storage.py
    ├── security.py
    └── routes/
        ├── __init__.py
        ├── files.py
        └── folders.py
```

未发现 `tests/`、`test_*.py` 或其他自动化测试文件。因此本报告中的“真实实现”均来自源码阅读，不代表已经通过运行时测试。

### 3.2 应用入口

`app/main.py` 中：

- 创建 FastAPI 应用，标题为 `Personal Cloud File Service`。
- `lifespan` 启动时调用：
  - `database.init_db()`
  - `security.load_or_create_token()`
- 注册安全响应头中间件：
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `Referrer-Policy: no-referrer`
  - `Content-Security-Policy: default-src 'self'`
- 提供 `GET /health`。
- 挂载 `folders.router` 与 `files.router`。

`app/config.py` 中确认的常量：

- `PC_BASE = /home/user/personal-cloud`
- `UPLOAD_ROOT = data/uploads`
- `FILE_STORE = data/uploads/files`
- `SQLITE_DIR = data/sqlite`
- `DB_PATH = data/sqlite/file_service.db`
- `TOKEN_FILE = config/secrets/file_service_token.txt`
- `HOST = 127.0.0.1`
- `PORT = 18084`
- `TOTAL_QUOTA_BYTES = 1 GiB`
- `MAX_FILE_BYTES = 50 MiB`
- `MAX_NAME_LENGTH = 120`
- `MAX_EXTENSION_LENGTH = 20`

`validate_boundaries()` 在模块导入时执行：

- 确保 `data/uploads`、`data/uploads/files`、`data/sqlite` 存在。
- 将目录权限设为 `0700`。
- 检查路径仍位于 Personal Cloud 根目录内。
- 遍历上传根目录，发现符号链接即抛错。
- 确保 `config/secrets` 存在并设为 `0700`。

注意：该检查只在进程导入配置时遍历一次；运行期间新出现的符号链接不会被持续监控。

## 4. 数据库结构与当前数据

### 4.1 表结构

`database.init_db()` 创建 4 张表。

#### `schema_version`

```sql
CREATE TABLE IF NOT EXISTS schema_version (
    version INTEGER PRIMARY KEY,
    applied_at TEXT NOT NULL
);
```

当前有 1 行，`version=1`。

#### `folders`

```sql
CREATE TABLE IF NOT EXISTS folders (
    folder_id TEXT PRIMARY KEY,
    parent_id TEXT,
    name TEXT NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (parent_id) REFERENCES folders(folder_id) ON DELETE RESTRICT
);
```

#### `files`

```sql
CREATE TABLE IF NOT EXISTS files (
    file_id TEXT PRIMARY KEY,
    folder_id TEXT,
    display_name TEXT NOT NULL,
    stored_name TEXT NOT NULL,
    rel_path TEXT NOT NULL,
    size_bytes INTEGER NOT NULL,
    mime_type TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (folder_id) REFERENCES folders(folder_id) ON DELETE RESTRICT
);
```

#### `audit_logs`

```sql
CREATE TABLE IF NOT EXISTS audit_logs (
    audit_id INTEGER PRIMARY KEY AUTOINCREMENT,
    action TEXT NOT NULL,
    object_type TEXT NOT NULL,
    object_id TEXT,
    detail TEXT,
    result TEXT NOT NULL,
    created_at TEXT NOT NULL
);
```

### 4.2 当前行数与聚合结果

| 表 | 行数 |
|---|---:|
| `schema_version` | 1 |
| `folders` | 0 |
| `files` | 0 |
| `audit_logs` | 18 |

审计动作分布：

| action | 数量 |
|---|---:|
| `create_folder` | 3 |
| `delete` | 6 |
| `delete_folder` | 3 |
| `upload` | 6 |

18 条审计记录的 `result` 均为 `success`，时间范围为 2026-12-24 12:59:04 至 14:10:03（CST）。

这说明历史上曾执行过上传、建文件夹和删除操作；但当前 `files`、`folders` 均为空，物理上传目录也没有普通文件。审计记录不是当前文件存在性的证明。

### 4.3 一致性只读检查

| 检查项 | 结果 |
|---|---:|
| `files.file_id` 重复 | 0（主键本身也禁止重复） |
| `stored_name` 重复分组 | 0 |
| `rel_path` 重复分组 | 0 |
| 绝对路径或含 `..`/反斜杠的 `rel_path` | 0 |
| `folders.parent_id` 指向不存在文件夹 | 0 |
| 有子文件夹或文件的文件夹 | 0 |
| 数据库记录指向的物理文件缺失 | 0 |
| 物理存在但无数据库记录的普通文件 | 0 |
| `tmp/` 临时文件 | 0 |
| 数据库逻辑文件大小合计 | 0 B |
| 已存在物理文件的大小合计 | 0 B |
| 已存在物理文件的磁盘分配块合计 | 0 B |

当前数据库逻辑配额统计与物理文件字节数在“文件内容字节”口径下一致，均为 0。但配额统计不包含目录元数据、`tmp/` 临时文件、孤立文件、WAL 文件或未来可能出现的其他占用。

## 5. API 路由与真实实现状态

### 5.1 文件路由

`app/routes/files.py`，前缀 `/api/files`：

| 方法/路径 | 函数 | 静态实现状态 |
|---|---|---|
| `GET /api/files/usage` | `usage()` | 已实现：返回 `used_bytes`、`total_quota_bytes`、`remaining_bytes`、`max_file_bytes`。 |
| `GET /api/files` | `list_files()` | 已实现：按 `folder_id` 列出文件；`folder_id` 为空时列出全部文件。 |
| `GET /api/files/{file_id}` | `file_info()` | 已实现：按 UUID 查询元数据；不存在返回 404。 |
| `POST /api/files/upload` | `upload_file()` | 已实现单文件上传，表单字段为 `file`，可选 `folder_id`；不支持多文件。 |
| `GET /api/files/{file_id}/download` | `download_file()` | 已实现：查询元数据、解析物理路径、检查文件存在并返回 `FileResponse`。 |
| `DELETE /api/files/{file_id}` | `delete_file()` | 已实现：调用 `storage.delete_stored_file()` 删除数据库记录和物理文件。 |

### 5.2 文件夹路由

`app/routes/folders.py`，前缀 `/api/folders`：

| 方法/路径 | 函数 | 静态实现状态 |
|---|---|---|
| `GET /api/folders` 与 `GET /api/folders/` | `list_root()` | 已实现：返回根级文件夹和文件。 |
| `GET /api/folders/folder/{folder_id}` | `list_folder_contents()` | 已实现：返回指定文件夹下的子文件夹和文件。 |
| `POST /api/folders` | `create_folder()` | 已实现：仅创建数据库文件夹记录，不创建物理目录。 |
| `DELETE /api/folders/folder/{folder_id}` | `delete_folder()` | 已实现：仅允许删除空文件夹；非空返回 409。 |

### 5.3 明确未实现的能力

源码中未发现以下接口或逻辑：

- 多文件上传：上传接口只有单个 `UploadFile = File(...)`。
- 文件夹上传：没有目录递归上传、相对路径清单或 multipart 多文件处理。
- 文件夹 ZIP 打包下载：没有 ZIP、归档或流式压缩代码。
- 文件/文件夹重命名：没有 `rename`、`PATCH` 或更新 `display_name`/`name` 的路由。
- 文件/文件夹移动：没有 `move`、`copy` 或更新 `folder_id` 的路由。
- 文件夹递归删除：非空文件夹会被拒绝。
- 文本在线编辑：没有文件内容更新、写入或版本保存接口。
- 上传进度回调：服务端只分块读取并写入临时文件，没有进度事件、WebSocket 或可查询的上传任务状态。
- 失败重试：没有幂等键、断点续传或重试任务表。
- 软删除/回收站：删除为物理删除。
- 文件内容哈希、版本历史、复制、分享链接或签名下载。

因此，不能仅凭路由名称或历史报告认定这些能力已经存在。

## 6. 上传、存储与删除细节

### 6.1 文件 ID、存储名和原始文件名

`storage.save_upload()` 中的关系为：

1. `file_uuid = uuid.uuid4().hex`，同时作为数据库 `file_id`。
2. `safe_filename(upload.filename)` 得到清洗后的原始文件名 `base + ext`，写入 `display_name`。
3. `stored_name = f"{file_uuid}{ext}"`。
4. `rel_path = f"{database.now_iso()[:7]}/{stored_name}"`，即按 `YYYY-MM` 月份分目录。
5. 物理路径为：

```text
data/uploads/files/YYYY-MM/<32位UUID><扩展名>
```

例如逻辑上可能是：

```text
file_id      = 9f0d5dee11603a427f0fcbffe802697d0d7
display_name = 报告.txt
stored_name  = 9f0d5dee11603a427f0fcbffe802697d0d7.txt
rel_path     = 2026-12/9f0d5dee11603a427f0fcbffe802697d0d7.txt
```

文件夹层级只存在于数据库 `folders` 表和 `files.folder_id` 中；物理文件并不按文件夹名建立真实目录。所有文件最终落在月份目录下。

### 6.2 临时文件与原子移动

上传时：

- 临时路径为 `data/uploads/files/tmp/<file_uuid>.part`。
- 临时文件权限通过 `os.fchmod(handle.fileno(), 0o600)` 设置。
- 以 1 MiB 分块读取。
- 每写入一块都检查累计大小，超过 50 MiB 会删除临时文件并返回 413。
- 最终路径父目录为 `data/uploads/files/YYYY-MM/`，权限设为 `0700`。
- 数据库事务使用 `BEGIN IMMEDIATE`。
- 事务内检查文件夹、配额，然后执行 `shutil.move(temp_path, final_path)`、设置最终文件 `0600`、插入 `files` 行和审计记录，最后提交。

因此，**正常路径下确实先写 `.part` 临时文件，并在同一文件系统内通过移动替换为最终文件**。但“原子性”只覆盖同文件系统的 `rename/move` 动作，不覆盖“物理文件 + SQLite 元数据”的跨存储事务。

### 6.3 配额与并发

- 配额总量和单文件上限在 `config.py` 中为 1 GiB 和 50 MiB。
- `check_quota()` 会检查声明大小、单文件上限和数据库已用字节。
- `save_upload()` 又在流式写入时检查实际写入字节，因此单文件大小限制在运行时真实生效。
- 数据库配额检查和插入位于 `BEGIN IMMEDIATE` 事务中，SQLite 写事务会串行化配额统计与插入，避免两个已提交上传同时绕过数据库配额。

但仍有以下缺口：

1. 配额只统计已提交的 `files.size_bytes`，不统计正在写入的 `.part` 文件。
2. 多个并发上传可以先各自把最多 50 MiB 写入 `tmp/`，之后才在数据库事务中因总配额不足失败；失败时会清理自己的临时文件，但峰值磁盘占用可能高于 1 GiB 逻辑配额。
3. 配额不统计目录、WAL、孤立文件或未来的回收站文件。
4. 没有配额预留表或上传任务表，无法在上传开始时冻结空间。

### 6.4 覆盖与冲突处理

- 最终存储名由 UUID 构成，实际碰撞概率极低，因此正常情况下不会覆盖已有文件。
- 数据库没有对 `stored_name` 或 `rel_path` 建唯一约束；当前依赖 UUID 随机性。
- 同一文件夹下允许同名 `display_name`，没有显示名冲突检测或自动加后缀。
- `shutil.move()` 在目标已存在时可能覆盖目标；但由于目标名包含新 UUID，常规上传不会触发覆盖。
- 没有文件内容哈希，无法做秒传、去重或完整性校验。

### 6.5 删除一致性

`storage.delete_stored_file()` 的顺序是：

1. 查询文件行。
2. `BEGIN IMMEDIATE`。
3. 删除数据库 `files` 行。
4. 写删除审计。
5. 提交数据库事务。
6. 提交后再删除物理文件。

这意味着：

- 如果数据库提交成功但物理删除失败，数据库记录已消失，物理文件会成为孤立文件。
- 如果进程在数据库提交后、物理删除前崩溃，也会留下孤立文件。
- 如果数据库删除失败并回滚，代码会抛出异常；此时物理文件尚未删除，状态相对一致。
- 删除没有回收站或软删除，物理文件删除后不能通过现有接口恢复。
- 文件夹删除只允许空文件夹，不会递归删除物理文件；当前文件夹本身也没有物理目录。

### 6.6 文件名编码与特殊字符

`safe_filename()` 使用：

- `unicodedata.normalize("NFKC", name)`
- 去除首尾空白。
- 将 `/`、`\` 和控制字符替换为 `_`。
- 去掉基础名首尾的空格、点和下划线。
- 限制基础名 120 字符、扩展名 20 字符。

因此中文文件名可以保留；路径分隔符和空字节等危险字符会被处理。需要注意：

- `.gitignore` 这类以点开头的名字会被 `strip(" ._")` 去掉前导点，变成 `gitignore`。
- 该函数不检查 Windows 保留设备名，但当前运行环境为 Linux。
- 没有保留原始扩展名大小写之外的额外编码处理；Linux 文件系统本身支持 UTF-8 文件名。
- 未做运行时中文上传/下载测试，因此只能确认静态清洗逻辑，不能宣称已验证所有浏览器和文件系统组合。

## 7. 安全检查与潜在风险

### 7.1 已实现的保护

- 服务绑定 `127.0.0.1:18084`，默认不对外暴露。
- `security.require_auth()` 使用 Bearer Token。
- Token 从 `config/secrets/file_service_token.txt` 读取，文件权限预期为 `0600`。
- 使用 `secrets.compare_digest()` 做常量时间比较。
- `resolve_store_path()` 拒绝绝对路径、`..` 逃逸，并在解析后检查符号链接。
- `config.validate_boundaries()` 在启动时拒绝上传根内的符号链接。
- 上传临时文件和最终文件权限为 `0600`，目录权限为 `0700`。
- 下载前检查物理文件是否为普通文件；文件不存在返回 404。

### 7.2 未解决或需后续加固的问题

#### R-FS-1：检查与使用之间存在 TOCTOU 窗口

`resolve_store_path()` 先执行 `resolve()` 和符号链接检查，随后下载路由才通过 `FileResponse(physical)` 打开文件。若同一 UID 的其他进程在检查后、打开前把路径替换为符号链接，现有代码没有使用 `O_NOFOLLOW` 或安全目录句柄打开，理论上可能打开链接目标。

当前只有 file-service 正常写上传目录，且所有服务共享 UID/GID 1234；因此利用前提是攻击者已能在该 UID 下写入文件系统或控制其他同权限进程。它不是无需本地写权限的远程漏洞，但未来 Agent 或其他服务获得同 UID 能力时需要重视。

#### R-FS-2：未检查硬链接

代码没有检查 `st_nlink` 或拒绝指向上传根外的硬链接。当前上传接口只创建新文件，不会主动创建硬链接；但如果外部同权限进程预先放入硬链接，下载接口可能读取该 inode 指向的内容。

#### R-AUTH-1：只有共享 Bearer Token，没有用户、角色或项目主体

`require_auth()` 只验证“调用者是否持有 file-service Token”。Token 本身不包含：

- 用户 ID；
- 角色；
- 项目 ID；
- 可访问目录范围；
- 上传/下载/删除权限；
- 过期时间或撤销机制。

任何持有该 Token 的调用方都可以访问所有 `file_id`、`folder_id`，并执行上传、下载、删除。由于当前是单租户本地服务，这不一定是传统多用户 IDOR，但在未来多用户、Agent 或管理面板代理场景下属于对象级授权缺失。

#### R-AUTH-2：管理面板不能直接把 file-service Token 发给浏览器

当前前端 `mgmtClient.ts` 只发起 GET，且注释明确说明前端不存储 Token。`vite.config.ts` 仅在 Vite 服务端读取 `management_token.txt` 并注入 management-api 请求。

未来若浏览器直接调用 `18084`，会迫使 file-service Token 进入浏览器或前端运行环境，破坏现有密钥边界。管理面板应通过 management-api 或新的服务端 BFF 代理文件操作。

#### R-AUDIT-1：审计缺少操作主体和失败原因

`audit_logs` 表没有 `actor`、`subject`、`source_ip`、`user_agent`、`error_code` 或 `content_hash` 字段。

当前审计可以记录：

- 动作类型；
- 对象类型和对象 ID；
- 成功结果；
- 上传大小或删除时的显示名。

但不能回答：

- 是谁或哪个 Agent 执行的；
- 从哪个来源执行；
- 为什么失败；
- 下载发生了什么；
- 文件内容哈希是什么。

上传失败通常在写审计前抛出，因此失败上传没有审计记录；下载也没有审计。

#### R-DATA-1：数据库与文件系统没有自动对账

没有启动扫描、孤立文件清理、缺失文件报告或事务外补偿。崩溃、手工清理、磁盘故障或其他同 UID 写入都可能造成：

- 有数据库记录但物理文件缺失；
- 有物理文件但无数据库记录；
- 审计保留已删除文件的历史，但文件和元数据已不存在。

当前空库、空目录状态下未发现不一致，但不能证明未来运行期间不会出现。

#### R-QUOTA-1：配额不是物理预留

如第 6.3 节所述，`.part` 文件和并发临时写入不计入配额，可能造成短时磁盘峰值超过逻辑配额。

#### R-DELETE-1：删除不可恢复且无回收站

当前删除是物理删除。未来误删、恶意删除或 Agent 误操作后，只能依赖外部备份恢复；没有软删除、回收站、保留期或恢复 API。

## 8. 管理面板与 file-service 的调用关系

### 8.1 当前 management-api 不调用 file-service

`apps/management-api` 中没有 file-service 的 HTTP 客户端、Token 读取或代理转发逻辑。它只在以下位置把 file-service 作为“应用注册表”和“日志来源”：

- `config.py::SERVICE_REGISTRY` 中登记 `127.0.0.1:18084`、PID 文件、快照和日志。
- `config.py::LOG_SOURCES` 中登记 `logs/file-service.stderr.log`。
- `collectors.py::_probe_service()` 会做回环 TCP/HTTP 健康探测。
- `config.py::DATABASES` 中把 `file_service.db` 列为只读检查数据库。

这不是文件操作代理。

### 8.2 当前 Files 页面存在两套文件视图

MVP1.2 的 Files 页面通过 management-api 白名单直接浏览文件系统：

- `data/documents/`
- `data/uploads/files/`

而 file-service 自己维护 `file_service.db` 元数据。当前两者都为空，因此没有暴露差异；一旦 file-service 开始写入，可能出现：

- management-api 能看到物理文件，但 file-service 数据库没有对应记录；
- file-service 有元数据，但 management-api 的目录浏览口径不显示月份子目录或 `tmp/`；
- 删除时只删数据库或只删物理文件，导致两个视图不一致。

未来需要明确：

- 对 `data/uploads/files/`，file-service 数据库应是元数据唯一来源；
- management-api 的原始文件系统浏览应降级为运维只读视图，或改为调用 file-service API；
- 不应让 management-api 直接写 `file_service.db`，否则会形成两个写入者和两套事务边界。

### 8.3 前端当前只支持 GET

`src/lib/mgmtClient.ts` 的 `mgmtGet()` 只使用 `method: 'GET'`。`useMgmtResource.ts` 也只处理只读资源。未来上传、删除、重命名等需要新增独立的文件操作客户端，并处理：

- multipart 上传；
- 上传进度；
- 超时与重试；
- 错误码和失败提示；
- 幂等键；
- 大文件分片或断点续传；
- 下载流和文件名编码。

## 9. 服务停止状态与只读检查安全性

本次没有启动或停止服务，也没有调用 HTTP。只读 SQLite 连接成功打开了 `file_service.db`，并查询了 `sqlite_master`、表结构、行数和聚合数据。

观察到的运行时痕迹：

- `runtime/pid/file-service.pid` 存在，但 PID 对应的 `/proc/<pid>` 不存在；这是只读文件系统检查，不能单独证明端口一定未监听。
- `runtime/pid/management-api.pid` 不存在。
- 历史日志显示 file-service 曾多次启动和关闭。

结论：

- 在服务未运行或没有并发写入时，只读检查数据库和目录是安全的；本次没有修改主数据库内容。
- 若未来在服务运行时做人工检查，应使用 `mode=ro`、避免执行迁移或 checkpoint，并优先通过备份或 SQLite Online Backup 获得一致性快照。
- 本轮没有验证当前端口监听状态、HTTP 健康状态或真实上传行为；这些必须在后续实施阶段按测试计划进行。

## 10. 已确认事实与尚未验证事项

### 10.1 已确认

- file-service 监听配置为 `127.0.0.1:18084`。
- 数据库为 `data/sqlite/file_service.db`，schema version 为 1。
- 当前 `files=0`、`folders=0`，审计历史为 18 条成功记录。
- 当前上传根没有普通文件、临时文件、孤立文件或缺失文件记录。
- 单文件 50 MiB 限制有流式实际检查；总配额 1 GiB 只统计已提交数据库行。
- 上传使用 `.part` 临时文件和同文件系统移动。
- 文件夹当前是数据库元数据，不创建物理目录。
- 已有单文件上传、列表、详情、下载、删除和空文件夹删除接口。
- 没有多文件、文件夹上传、ZIP、重命名、移动、文本编辑、进度、重试或软删除实现。
- management-api 当前不代理 file-service 写请求；前端也没有文件写客户端。
- `data/projects/` 不存在，本轮未创建。

### 10.2 尚未验证

- 未进行真实 HTTP 上传、下载、删除、并发配额、路径穿越、符号链接或中文文件名测试。
- 未验证 file-service 当前是否仍有进程或端口监听；只做了 PID 与 `/proc` 的只读元数据检查。
- 未验证备份恢复、磁盘配额、文件系统挂载选项、ACL、审计日志外发或操作系统级隔离。
- 未验证 `file_service.db` 与 `ai_center.db` 的完整完整性检查；本轮只查询 file-service 所需表和统计。
- 未读取任何 Token、环境变量、业务文件正文或审计 detail 中的文件名以外内容；本报告也不记录这些敏感值。

## 11. 本轮声明

本轮只进行了只读调查、源码阅读、数据库只读查询和文件系统元数据统计；没有实施任何文件上传、下载、删除、重命名、移动、创建目录、数据库迁移或其他文件写入功能。
