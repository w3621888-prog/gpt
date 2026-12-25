# MVP1.2 文件与项目浏览权限收窄 — 实施与回归报告

- 项目根：`/home/user/personal-cloud`（下文 `$ROOT`）
- 执行环境：云主机 `vm`（Linux，Bash）
- 执行时间：2026-12-25（UTC+08:00）
- 唯一允许修改的源码：`apps/management-api/app/config.py`（其余源码、前端、数据库、平台配置、认证代理、服务注册均未改动）
- 令牌：读取自 `config/secrets/management_token.txt`（mode 0600）；本报告与证据文件中一律脱敏，不出现明文。

## 1. 执行范围与约束遵守情况

| 约束 | 执行结论 |
| --- | --- |
| 仅修改 `apps/management-api/app/config.py` | 是。`config.py` 之外的 management-api 文件（`main.py`、`security.py`、`collectors.py`、`cache.py`、`__init__.py`）mtime 与内容均未变（见证据 `config.py.diff` 与目录 mtime 列表）。 |
| 不改动 P1–P5 服务源码、前端源码、两个 SQLite 库、平台配置、认证代理、其他服务注册 | 是。前端 `preview/admin-panel-mvp1/src` 无文件较基线更新；两 DB 哈希/大小/mtime/inode 与基线一致；`SERVICE_REGISTRY` 六项身份与探测逻辑原样保留。 |
| 不启动/停止六个登记服务 | 是。测试全程未对 18082/18083/18084/18085/18091/18092 做任何启停；其 PID 文件保持原样。 |
| 不建隧道、不做工作区/数据库迁移、不开放写文件功能 | 是。未新建隧道；未创建 `data/projects`；未做任何 DB 迁移或写入；服务仅暴露 GET。 |
| 临时文件仅限 uploads/files 内符号链接，测完即删 | 是。仅创建过 `data/uploads/files/.escapetest`，测试后立即删除，`find -type l` 确认无残留。 |

## 2. 修改文件与统一差异

修改文件（共 1 个）：`$ROOT/apps/management-api/app/config.py`。

项目非 git 仓库，故采用 `diff -u` 留存统一差异（原始差异见证据 `evidence/config.py.diff`）。

```diff
--- apps/management-api/reports/evidence/config.py.before	2026-12-25 14:24:44.468120000 +0800
+++ apps/management-api/app/config.py	2026-12-25 14:25:23.909553000 +0800
@@ -70,11 +70,6 @@
         "name": "Uploads",
         "path": PROJECT_ROOT / "data" / "uploads" / "files",
     },
-    {
-        "id": "source",
-        "name": "Source (read-only)",
-        "path": PROJECT_ROOT / "apps",
-    },
 ]

 # ---------------------------------------------------------------------------
@@ -83,11 +78,6 @@
 # ---------------------------------------------------------------------------
 PROJECT_ROOTS = [
     {
-        "id": "apps",
-        "name": "Service applications",
-        "path": PROJECT_ROOT / "apps",
-    },
-    {
         "id": "data-projects",
         "name": "User projects",
         "path": PROJECT_ROOT / "data" / "projects",
```

改动性质：两处整块字典删除，未改动任何注释语义之外的其他字节；未改动路径安全逻辑（`app/security.py`）、收集逻辑（`app/collectors.py`）、路由（`app/main.py`）。

## 3. 白名单修改前后对照

### 3.1 Files 根（`FILE_ROOTS`）

| 根 id | 名称 | 路径 | 修改前 | 修改后 |
| --- | --- | --- | --- | --- |
| `documents` | Documents | `data/documents` | 保留 | 保留 |
| `uploads` | Uploads | `data/uploads/files` | 保留 | 保留 |
| `source` | Source (read-only) | `apps` | **存在（可浏览 apps 源码树）** | **已移除** |

修改后 `FILE_ROOTS` id 顺序：`["documents", "uploads"]`（实测加载结果，见证据 `stage2-files-documents.json`）。

### 3.2 Projects 根（`PROJECT_ROOTS`）

| 根 id | 名称 | 路径 | 修改前 | 修改后 |
| --- | --- | --- | --- | --- |
| `apps` | Service applications | `apps` | **存在（扫描出 4 个内部服务项目）** | **已移除** |
| `data-projects` | User projects | `data/projects` | 保留（目录不存在 → `configured=false`） | 保留（同上，不自动创建） |

修改后 `PROJECT_ROOTS` id 顺序：`["data-projects"]`（实测加载结果，见证据 `stage2-projects.json`）。

### 3.3 保持不变的配置项

- 预览上限：`PREVIEW_MAX_BYTES = 256 * 1024`（256 KiB）、`PREVIEW_READ_BYTES` 同上，未改动；文本预览扩展名集合 `PREVIEW_TEXT_EXTENSIONS` 未改动。
- `SERVICE_REGISTRY` 固定 6 项：`personal-cloud-api`、`file-service`、`website`、`system-monitor`、`mvp1-frontend`、`mvp1-auth-proxy`；PID 文件、workdir、host、port、探测方式均原样保留。
- 日志白名单、敏感文件清单、数据库只读清单、工作区目录清单、屏蔽路径段/后缀等配置未改动。

## 4. API 正向测试结果（新配置，实测 JSON）

### 4.1 Files

- `GET /api/v1/files?root=documents` → **HTTP 200**；`active_root=documents`；`roots=[documents, uploads]`，无 `source`；`entries=[]`（`data/documents` 为空，符合现状）。
- `GET /api/v1/files?root=uploads` → **HTTP 200**；`active_root=uploads`；`roots=[documents, uploads]`；`entries` 含两个目录：`2026-12`、`tmp`（证明白名单内目录可正常列举）。

uploads 实测条目（证据 `stage2-files-uploads.json`）：

| name | type | rel_path |
| --- | --- | --- |
| 2026-12 | folder | 2026-12 |
| tmp | folder | tmp |

### 4.2 Projects

`GET /api/v1/projects?refresh=1` → **HTTP 200**，实测响应：

- `roots`：仅 1 项 `data-projects`；`exists=false`、`configured=false`；`reason="尚未配置（期望路径 data/projects）"`。
- `projects=[]`、`total=0`。
- 未出现 `api`、`file-service`、`system-monitor`、`website` 四个内部服务项目；未回退扫描 `apps`（尽管 `apps` 目录存在）。
- `data/projects` 在测试前后均不存在，服务未创建该目录（见 §6.4）。

### 4.3 Applications

`GET /api/v1/applications?refresh=1` → **HTTP 200**；`total=6`，`running=0`、`stopped=6`、`unknown=0`。六项状态/PID 与修改前快照逐项一致（对照表见安全测试报告 §3）。Files/Projects 收窄未导致任何服务状态变化。

## 5. 越权访问测试汇总（逐条明细见安全测试报告）

共 **22** 条安全用例，**PASS 22 / FAIL 0**。分类汇总：

| 类别 | 用例数 | 结果 |
| --- | --- | --- |
| 已移除 Files 根（`source`、未知根） | 3 | 全部 `404 unknown_root` |
| 路径穿越（`../`、绝对路径） | 5 | 全部 `403 forbidden` |
| URL 编码 / 双重编码穿越 | 3 | 编码穿越 `403 forbidden`；双重编码与 `path=apps` 落到白名单内不存在的字面目录，返回 **200 且 entries 为空、无任何 apps 内容泄露**，判 PASS |
| Projects 子路径越权 | 2 | 全部 `404 not_found` |
| 符号链接逃逸（列表 + 预览） | 2 | 全部 `403 forbidden`，响应无 apps 文件内容 |
| 写方法（POST/PUT/DELETE/PATCH） | 4 | 全部 `405 method_not_allowed` |
| 预览接口穿越/已移除根 | 3 | `403 forbidden` / `404 unknown_root` |

关键结论：`apps`、`apps/api`、`apps/management-api` 无法经路径参数、`../` 穿越、URL 编码或符号链接被访问；越权响应体不含源码或配置内容（泄漏扫描结果见证据 `evidence/` 中各 `sec-*.json`）。

## 6. 回归结果

### 6.1 前端构建（`npm run build` = `tsc && vite build`）

- 目录：`$ROOT/preview/admin-panel-mvp1`；Node `v22.24.0`，npm `10.9.9`。
- 结果：**`BUILD_EXIT=0`**，tsc 类型检查通过，vite 生产构建成功（1605 modules transformed，5.06s）。输出见证据 `evidence/frontend-build.txt`。
- 前端源码未改动（`src` 下无文件较基线更新）；页面完全由 API 返回的 `roots` / `active_root` / `entries` / `configured` / `exists` / `reason` / `projects` 驱动，无硬编码 `source`/`apps` 根 id（静态核查见安全测试报告 §5）。

### 6.2 两个 SQLite 数据库复核（只读，无写入/迁移）

| 数据库 | 大小（字节） | mtime（纳秒） | inode | sha256 | 与基线 |
| --- | --- | --- | --- | --- | --- |
| `data/sqlite/ai_center.db` | 159744 | 1798099583 | 650207196204075000 | `038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9` | **一致** |
| `data/sqlite/file_service.db` | 32768 | 1798092603 | 650207196204065070 | `b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc` | **一致** |

- 两库大小、mtime 纳秒、inode、哈希在阶段0与阶段2之间未发生变化，且与任务给定基线完全相同。
- `-wal` / `-shm` 旁车文件已记录 stat（证据 `evidence/db-before.txt`、`evidence/db-after.txt`）；本次未执行任何迁移、未向主库写入。收集器对数据库一律以 `mode=ro` 打开（`collectors.py`）。

### 6.3 39 个受保护文件哈希复核

清单：`$ROOT/preview/admin-panel-mvp1/reports/protected-baseline.sha256`（39 行）。

| 时点 | OK | FAILED |
| --- | --- | --- |
| 修改前（阶段0） | 39 | 0 |
| 修改后（阶段2） | 39 | 0 |

原始结果：证据 `evidence/protected-files-before.txt`、`evidence/protected-files-after.txt`。该清单不含 management-api，故 `config.py` 改动不影响其哈希。

### 6.4 无新增写能力 / 命令执行 / 权限扩大

- **写端点**：`main.py` 仅实现 `do_GET`；`do_POST` / `do_PUT` / `do_DELETE` / `do_PATCH` / `do_HEAD` 统一返回 `405 method_not_allowed`。实测四种写方法均被拒（§5）。
- **命令执行**：`app/*.py` 中无 `subprocess`、`os.system`、`os.popen`、`eval(`、`exec(`、`shell=True`；仅 `security.py` 在令牌首次落地时调用 `os.chmod`（既有逻辑，非本次新增，且作用于 secrets 目录/令牌文件本身）。
- **监听面**：management-api 仅监听 `127.0.0.1:18086`（`ss` 实测）；未新增对外端口；未建立公网隧道（隧道 URL 文件为既有记录，mtime 早于本次会话，本次未触碰）。
- **文件系统副作用**：`data/` 下除已删除的临时符号链接外，无新增普通文件；`data/projects` 未被创建；未新建工作区目录；未生成新数据库。
- **权限**：未放宽任何路径白名单；路径解析仍由 `security.py` 的 `_resolve_within`（realpath + commonpath 校验，拒绝穿越与符号链接逃逸）与 `resolve_file_root`（根 id 白名单）执行。

### 6.5 页面巡检说明（未做实时浏览器走查的原因）

六个登记服务按要求保持停止且禁止启动，前端 dev server 与认证代理亦未启动，因此本次不进行浏览器实时走查。替代巡检手段：

1. `npm run build`（tsc + vite）通过；
2. 用阶段2抓到的真实 JSON 核对 `Files.tsx` / `Projects.tsx` 所消费字段（`roots`、`active_root`、`entries`、`configured`、`exists`、`reason`、`projects`）与前端渲染逻辑一致；
3. 静态确认两个页面无硬编码 `apps` / `source` 根 id。

将来在合规前提下启动服务后，可使用以下命令做浏览器走查：

```bash
cd $ROOT && bash apps/api/start.sh 2>/dev/null; bash apps/file-service/start.sh 2>/dev/null
# 按既有 bootstrap 脚本启动 website / system-monitor / mvp1-frontend / mvp1-auth-proxy 后：
curl -H "Authorization: Bearer <token>" "http://127.0.0.1:18086/api/v1/files?root=documents"
curl -H "Authorization: Bearer <token>" "http://127.0.0.1:18086/api/v1/projects"
# 浏览器打开前端面板，核对 Files 根下拉仅 Documents / Uploads；Projects 显示“尚未配置 data/projects”。
```

## 7. 最终真实显示状态（实测结论）

### Files（修改后）

- 根选择器仅有：Documents（`data/documents`，空）、Uploads（`data/uploads/files`，含目录 `2026-12`、`tmp`）。
- `Source (read-only)` / `apps` 根不再出现；通过 `source` 根或穿越路径访问 `apps` 被拒绝。

### Projects（修改后）

- 仅显示 `User projects`（`data/projects`），状态“尚未配置（期望路径 data/projects）”；项目列表为空、总数 0。
- 不再列示任何内部服务目录为用户项目；不自动扫描 `apps`；不创建 `data/projects`。

## 8. 已知非功能性遗留（不影响鉴权与白名单）

- `app/main.py` 的 `ROUTE_META["projects"]` 展示文案仍含 “apps 与 data/projects 一级目录只读扫描” 字样。按“优先只改 `config.py`、不扩大改动范围”的要求予以保留；该串仅为模块来源标签，不参与鉴权、路径白名单或项目扫描逻辑。如需同步文案，应作为后续独立小改动评审。
- 阶段0停止服务时，`stop.sh` 对 PID 文件存在一次竞态读取（PID 文件已被清出时进程仍短暂存活）；本次已按 `/proc` cwd 复核确认进程确属 management-api 后单独停止，未触碰其他服务 PID 文件。该现象为脚本既有行为，未在本次任务中修改 `stop.sh`。

## 9. 交付物路径

- 本报告：`$ROOT/apps/management-api/reports/MVP1.2-scope-restriction-report.md`
- 安全测试报告：`$ROOT/apps/management-api/reports/MVP1.2-scope-restriction-security-test.md`
- 原始证据目录：`$ROOT/apps/management-api/reports/evidence/`
