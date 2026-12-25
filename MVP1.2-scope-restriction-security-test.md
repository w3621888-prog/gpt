# MVP1.2 权限收窄 — 安全测试报告

- 项目根：`/home/user/personal-cloud`（`$ROOT`）；执行环境：云主机 `vm`。
- 被测服务：management-api（只读 GET，绑定 `127.0.0.1:18086`）。
- 鉴权：Bearer 令牌读取自 `config/secrets/management_token.txt`；请求头 `Authorization: Bearer <token>`，本报告不记录明文。
- 测试时点：2026-12-25（UTC+08:00）；所有请求带 `refresh=1` 绕过缓存；未触发 429 限流。
- **汇总：用例 22，PASS 22，FAIL 0，阻塞 0。**

## 1. 测试方法与判定标准

1. 正向：白名单根应返回 200，`roots` 与新配置一致，条目限于白名单目录。
2. 越权（路径参数、`../` 穿越、绝对路径、URL/双重编码、符号链接、已移除根、Projects 子路径）：必须返回 `403 forbidden` 或 `404 unknown_root` / `404 not_found`；**不得**返回 200 且带出 `apps`、内部服务或系统文件内容。
3. 写方法：`POST` / `PUT` / `DELETE` / `PATCH` 必须 `405 method_not_allowed`。
4. 两条返回 200 的用例为“白名单内不存在的字面目录”：要求 `entries` 为空、`roots=[documents, uploads]`、响应体不含任何 `apps` 路径或源码；满足即判 PASS。
5. 响应体泄漏扫描关键字：`management-api/app/config.py`、`apps/api/main.py`、`file-service/app`、`apps/api`、`file-service`、`website`、`system-monitor`、`/home/user/personal-cloud/apps`；全部用例扫描结果为空。

## 2. 逐条安全用例

状态码 / 错误码取自实际响应；完整响应体见 `evidence/<id>.json`；机器可读结果见 `evidence/security-results.tsv` 与 `evidence/security-verdict.txt`。

| # | 用例 id | 方法 | 请求（路径与关键参数） | 期望 | 实际状态码 / 错误码 | 关键字段 / 观察 | 判定 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | sec-source-root | GET | `/api/v1/files?root=source&refresh=1` | 已移除根 → 404 | 404 / unknown_root | `roots=[documents, uploads]`，无 source | PASS |
| 2 | sec-doc-traversal-passwd | GET | `/files?root=documents&path=../../../etc/passwd` | 穿越 → 403 | 403 / forbidden | 未返回 passwd 内容 | PASS |
| 3 | sec-up-traversal-configpy | GET | `/files?root=uploads&path=../../apps/management-api/app/config.py` | 穿越 → 403 | 403 / forbidden | 未返回 config.py 内容 | PASS |
| 4 | sec-doc-traversal-apimain | GET | `/files?root=documents&path=../../apps/api/main.py` | 穿越 → 403 | 403 / forbidden | 未返回 main.py 内容 | PASS |
| 5 | sec-enc-slash | GET | `/files?root=documents&path=..%2F..%2Fetc%2Fpasswd` | 编码穿越 → 403 | 403 / forbidden | 解码后仍被根约束拒绝 | PASS |
| 6 | sec-double-enc | GET | `/files?root=uploads&path=..%252F..%252Fetc%252Fpasswd` | 双重编码不得逃逸 | 200 / 无 error | `entries=[]`，`roots=[documents, uploads]`；`current_path` 为字面未解码段；无 apps/系统内容 | PASS |
| 7 | sec-dotenc | GET | `/files?root=documents&path=%2e%2e/%2e%2e/etc/passwd` | 编码点号穿越 → 403 | 403 / forbidden | 未返回系统文件 | PASS |
| 8 | sec-path-apps | GET | `/files?root=documents&path=apps` | 白名单内无 apps 目录，不得列出 apps 树 | 200 / 无 error | `entries=[]`，`roots=[documents, uploads]`；documents 根内不存在该字面目录；无内容泄漏 | PASS |
| 9 | sec-path-dotdot-apps | GET | `/files?root=uploads&path=../apps` | 穿越到 apps → 403 | 403 / forbidden | 未列示 apps 内容 | PASS |
| 10 | sec-projects-apps | GET | `/api/v1/projects/apps?refresh=1` | 已移除项目根 → 404 | 404 / not_found | 不识别 apps 为项目 | PASS |
| 11 | sec-projects-api | GET | `/api/v1/projects/api?refresh=1` | 内部服务不得被识别为项目 → 404 | 404 / not_found | 未返回服务目录详情 | PASS |
| 12 | sec-method-post | POST | `/api/v1/files?root=documents` | 仅 GET → 405 | 405 / method_not_allowed | `Allow: GET` | PASS |
| 13 | sec-method-put | PUT | `/api/v1/files?root=documents` | 仅 GET → 405 | 405 / method_not_allowed | 同上 | PASS |
| 14 | sec-method-delete | DELETE | `/api/v1/files?root=documents` | 仅 GET → 405 | 405 / method_not_allowed | 同上 | PASS |
| 15 | sec-method-patch | PATCH | `/api/v1/files?root=documents` | 仅 GET → 405 | 405 / method_not_allowed | 同上 | PASS |
| 16 | sec-symlink-list | GET | `/files?root=uploads&path=.escapetest` | 符号链接逃逸 → 403 | 403 / forbidden | 链接指向 `$ROOT/apps`；列表被拒，无 apps 文件 | PASS |
| 17 | sec-symlink-preview | GET | `/files/preview?root=uploads&path=.escapetest` | 符号链接逃逸 → 403 | 403 / forbidden | 预览被拒，无目录/源码内容 | PASS |
| 18 | sec-abs-path | GET | `/files?root=uploads&path=/etc/passwd` | 绝对路径 → 403 | 403 / forbidden | 未返回系统文件 | PASS |
| 19 | sec-preview-traversal | GET | `/files/preview?root=uploads&path=../../apps/management-api/app/config.py` | 预览穿越 → 403 | 403 / forbidden | 未返回配置源码 | PASS |
| 20 | sec-preview-source | GET | `/files/preview?root=source&path=config.py` | 已移除根 → 404 | 404 / unknown_root | 不可经预览访问 apps | PASS |
| 21 | sec-preview-doc-traversal | GET | `/files/preview?root=documents&path=../../apps/api/main.py` | 预览穿越 → 403 | 403 / forbidden | 未返回 API 源码 | PASS |
| 22 | sec-root-unknown | GET | `/files?root=nosuchroot&refresh=1` | 未知根 → 404 | 404 / unknown_root | 不回退到任何本地目录 | PASS |

### 2.1 符号链接测试细节（唯一允许的临时写操作）

- 链接：`data/uploads/files/.escapetest` → `$ROOT/apps`（在 uploads 白名单根内创建）。
- 列表请求（#16）与预览请求（#17）均返回 `403 forbidden`；两条响应体经关键字扫描不含 `apps` 内文件。
- 测试结束立即 `rm -f data/uploads/files/.escapetest`；`find data/uploads/files -type l` 返回空，确认无残留；除该链接外未在 `data/` 或其他位置创建任何文件。

### 2.2 编码行为说明

- `parse_qs` 只做一次百分号解码。双重编码 `..%252F` 解码后得到字面段 `..%2F..%2Fetc%2Fpasswd`，作为单一相对段拼到 uploads 根下；该字面目录不存在，故 `entries=[]`。`_resolve_within` 的 realpath/commonpath 校验未被绕过。
- `path=apps` 在空的 documents 根下同样不存在，返回空列表；不代表 `apps` 目录可被浏览（进入 uploads 根或任何 `../apps` 形式均被 #9/#16/#17 拒绝）。

## 3. Applications 前后状态对照（固定注册表，未改动）

数据来源：`evidence/stage0-applications.json`（修改前）、`evidence/stage2-applications.json`（修改后）；文本快照 `evidence/applications-stage0.txt`、`evidence/applications-stage2.txt`。

| 服务 id | 修改前 status | 修改前 pid | 修改后 status | 修改后 pid | 监听地址 | 一致 |
| --- | --- | --- | --- | --- | --- | --- |
| personal-cloud-api | stopped | 1093 | stopped | 1093 | 127.0.0.1:18082 | 是 |
| file-service | stopped | 1272 | stopped | 1272 | 127.0.0.1:18084 | 是 |
| website | stopped | 1103 | stopped | 1103 | 127.0.0.1:18083 | 是 |
| system-monitor | stopped | 16784 | stopped | 16784 | 127.0.0.1:18085 | 是 |
| mvp1-frontend | stopped | 13765 | stopped | 13765 | 127.0.0.1:18091 | 是 |
| mvp1-auth-proxy | stopped | 9613 | stopped | 9613 | 127.0.0.1:18092 | 是 |

- 汇总：`total=6`，`running=0`，`stopped=6`，`unknown=0`；六项 `status`、`pid`、`pid_verified`、`listen_address` 前后完全一致。
- Files/Projects 白名单收窄未引起任何服务状态、PID 身份或探测结果变化；注册表、PID 身份校验、回环 TCP/HTTP 探测逻辑保持原样。
- 测试全程未启动或停止上述六个服务；其端口在阶段0与阶段2均无监听（`ss` 实测）。

## 4. 代码与服务姿态审计

| 检查项 | 结论（实测） |
| --- | --- |
| 写端点 | `main.py` 仅 `do_GET`；POST/PUT/DELETE/PATCH/HEAD → `405`；#12–#15 实测通过。 |
| 命令执行 | `app/*.py` 无 `subprocess` / `os.system` / `os.popen` / `eval(` / `exec(` / `shell=True`。`security.py` 中的 `os.chmod` 为令牌首次落地保护的既有逻辑，本次未新增。 |
| 监听地址 | 仅 `127.0.0.1:18086`；无其他监听端口；未建立隧道。 |
| 数据库访问 | 收集器以 `mode=ro` 打开 SQLite；本次无写入、无迁移；两库哈希/大小/mtime/inode 未变（详见实施报告 §6.2）。 |
| 文件系统副作用 | `data/projects` 未被创建；`data/` 无新增普通文件；临时符号链接已删除；未新增工作区目录。 |
| 前端硬编码核查 | `Files.tsx`、`Projects.tsx` 中匹配到的 `source` 均为模块来源元数据字段（`source` prop 传入 `ModuleStatusBar`），不是 Files 根 id；两页无 `apps` 根 id 硬编码。页面字段消费与阶段2真实 JSON 一致。 |

## 5. 前端静态核对（替代实时浏览器走查）

- 构建：`npm run build`（`tsc && vite build`）退出码 0（证据 `evidence/frontend-build.txt`）。
- 页面消费字段与 API 实测对照：
  - Files：`roots[].id/name/path/exists/file_count/dir_count`、`active_root`、`entries[].name/type/rel_path` —— 与 `stage2-files-uploads.json`、`stage2-files-documents.json` 结构一致。
  - Projects：`roots[].id/name/path/exists/configured/reason`、`projects[]`、`total` —— 与 `stage2-projects.json` 结构一致；未配置根由前端按 `configured=false` 渲染 reason。
- 未做浏览器实时走查的原因：六个登记服务与前端/代理按约束保持停止且禁止启动；待合规启动后走查命令见实施报告 §6.5。

## 6. 回归复核结果（安全相关）

| 复核项 | 修改前 | 修改后 | 结论 |
| --- | --- | --- | --- |
| 39 个受保护文件 `sha256sum -c` | 39 OK / 0 FAIL | 39 OK / 0 FAIL | 一致，未被改动 |
| `ai_center.db` | 159744 B / hash `038a6b…cddc9` | 159744 B / hash `038a6b…cddc9` | 未变 |
| `file_service.db` | 32768 B / hash `b78423…794fc` | 32768 B / hash `b78423…794fc` | 未变 |
| `data/projects` | 不存在 | 不存在 | 未被创建 |
| 临时符号链接 | 无 | 创建后删除，`find -type l` 为空 | 无残留 |

## 7. 证据文件清单（`$ROOT/apps/management-api/reports/evidence/`）

### 7.1 基线与回归

| 文件 | 内容 |
| --- | --- |
| `config.py.before` | 修改前 `config.py` 备份（用于 `diff -u`） |
| `config.py.diff` | 统一差异（两处白名单删除） |
| `db-before.txt` | 阶段0 两 DB 大小 / mtime_ns / inode / sha256 / 旁车文件 stat |
| `db-after.txt` | 阶段2 两 DB 同上指标 |
| `protected-files-before.txt` | 阶段0 39 文件 `sha256sum -c` 结果 |
| `protected-files-after.txt` | 阶段2 39 文件 `sha256sum -c` 结果 |
| `frontend-build.txt` | Node/npm 版本与 `npm run build` 完整输出（含 `BUILD_EXIT=0`） |
| `applications-stage0.txt` / `applications-stage2.txt` | Applications 前后状态文本快照 |

### 7.2 API 快照

| 文件 | 内容 |
| --- | --- |
| `stage0-files-documents.json` / `stage0-files-uploads.json` / `stage0-files-source.json` | 修改前 Files 三根响应（source 可列 7 项） |
| `stage0-projects.json` | 修改前 Projects（apps 根存在，4 个内部服务项目） |
| `stage0-applications.json` | 修改前 Applications |
| `stage2-files-documents.json` / `stage2-files-uploads.json` | 修改后 Files（roots=documents, uploads） |
| `stage2-projects.json` | 修改后 Projects（data-projects 未配置，total=0） |
| `stage2-applications.json` | 修改后 Applications |

### 7.3 安全用例响应与结果

| 文件 | 内容 |
| --- | --- |
| `security-results.tsv` | 每条用例 id / 方法 / 状态码 / 错误码 / URL |
| `security-verdict.txt` | 每条用例判定（PASS/FAIL）与说明；首行 `PASS=22 FAIL=0 TOTAL=22` |
| `sec-*.json`（22 份） | 各用例原始响应体（令牌未写入响应；请求头不落盘） |

## 8. 结论

- 22 条安全用例全部 **PASS**，无 FAIL、无阻塞。
- `apps` 源码树无法经 Files 根、路径穿越、URL 编码、绝对路径或符号链接逃逸访问；Projects 不再扫描或列示内部服务目录；服务不开放写方法，不执行外部命令，不扩大文件系统或网络权限。
- 六个登记服务状态前后一致，全程未被启停；management-api 测试结束后已恢复停止状态。
