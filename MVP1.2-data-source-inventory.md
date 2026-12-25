# MVP1.2 数据源盘点与映射表（实施前只读调查）

- 调查时间：2026-12-25（Asia/Shanghai）
- 调查方式：仅只读命令 / 只读打开数据库（`mode=ro`）/ 读取源码与配置元数据；**未启动、停止、重启任何既有服务，未写入或迁移任何数据库，未修改 P1–P5 业务代码与平台配置。**
- 项目根：`/home/user/personal-cloud`（下称 `PC_BASE`）
- 前端：`preview/admin-panel-mvp1`（Vite + React 18 + TS，`node_modules` 已安装，39 个顶层包）

> 本表所有“有/无数据”结论均来自本次实际检查，不依据目录名臆测。

## 0. 运行链路现状（重要）

| 组件 | 约定端口 | 本次检查结果 |
|---|---|---|
| 前端 Vite 预览 | 127.0.0.1:18091 | **未监听**（进程已停止，PID 文件为历史残留） |
| Basic Auth 代理 | 127.0.0.1:18092 | **未监听** |
| system-monitor（MVP1.1） | 127.0.0.1:18085 | **未监听**（`runtime/pid/system-monitor.pid` 为残留） |
| Personal Cloud API（P1） | 127.0.0.1:18082 | **未监听**（残留 PID 1093） |
| Website（P2） | 127.0.0.1:18083 | **未监听**（残留 PID 1103，快照存在） |
| file-service（P3） | 127.0.0.1:18084 | **未监听**（残留 PID 1272，快照存在） |

- 结论：**P1–P3 与 MVP1.1 监控服务当前均处于停止状态**，与 MVP1.1 验收结论一致。本轮不会去启动/停止它们；Applications 页必须如实显示“服务未运行/已停止”，不得因存在 PID 文件或目录而误报运行中。
- 端口 18086/18087/18088 均空闲。**新增只读管理 API 选用 18086**，独立进程、独立 token、独立目录，不占用 18085。

## 1. 数据库现状（只读）

### 1.1 `data/sqlite/file_service.db`（P3，禁止迁移/重建/修改）

| 表 | 行数 | 说明 |
|---|---:|---|
| `files` | **0** | 无任何文件元数据记录 |
| `folders` | **0** | 无文件夹记录 |
| `audit_logs` | 18 | 历史审计（只读，不展示为业务数据） |
| `schema_version` | 1 | 版本 1 |

- 物理文件目录 `data/uploads/files/2026-12/` 与 `tmp/` **实际文件数为 0**。
- 结论：file-service 的“上传库”当前为空；它是**基于 DB + 上传存储**的服务，**不具备浏览任意工作区目录的只读接口**，且自带 upload/delete 写接口。本轮**不改动它、不读它的库做业务展示**；文件浏览由新增的独立只读服务承担，且不绕过其权限体系（新服务只做文件系统只读浏览，不接触 file_service.db）。

### 1.2 `data/sqlite/ai_center.db`（P5，禁止写入/恢复源码）

| 表 | 行数 |
|---|---:|
| `agents` | **0** |
| `agent_permissions` | 0 |
| `models` | 0 |
| `providers` | 0 |
| `agent_runs` | 0 |
| `run_steps` | 0 |
| `audit_logs` | 0 |
| `schema_version` | 1 |

- 结论：**没有任何已登记 Agent，也没有任何 Agent 运行记录**。`apps/agent`、`apps/mcp` 为**空目录**（P5 已清理 AI Center 源码），不得假定旧服务完整可用、不得恢复源码。
- `agent_runs` 是“Agent 执行运行”表，**不是任务系统**；本轮不把它当作 Tasks 数据源（且其本身也是 0 行）。

### 1.3 数据库回归基线（实施前固化，验收时比对）

```
ai_center.db       159744  2026-12-24 16:06:23  sha256=038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9
file_service.db     32768  2026-12-24 14:10:03  sha256=b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc
```

> 只读 `mode=ro` 打开与 `PRAGMA integrity_check` 不会修改库文件；验收将再次比对 sha256 与 mtime。

## 2. 目录与真实内容

| 路径 | 实际内容 | 可用性判断 |
|---|---|---|
| `data/documents/` | 空目录 | 可作为文件浏览根（当前为空 → 暂无数据） |
| `data/uploads/files/` | 仅空的 `2026-12/`、`tmp/`，0 个文件 | 可作为文件浏览根（当前为空） |
| `apps/api/` | 真实源码：`app/main.py`、`routes/system.py`、`config.py`、`security.py`、README、requirements | 真实代码项目（有 manifest） |
| `apps/file-service/` | 真实源码（FastAPI），README、requirements | 真实代码项目 |
| `apps/system-monitor/` | 真实源码（stdlib 只读监控），README、requirements、start/stop/status.sh | 真实代码项目 |
| `apps/website/` | 真实源码 + `public/` 静态资源，README、requirements | 真实代码项目 |
| `apps/agent/`、`apps/mcp/` | **空目录** | 不是项目（无 manifest，不得计入） |
| `config/app/` | 空目录 | 无额外应用配置 |
| `config/secrets/` | 3 个 `0600` token 文件（api/file_service/system_monitor） | **只检查存在性/权限，绝不读取内容、绝不回传** |
| `runtime/pid/` | 4 个残留 `.pid` + 2 个 `.snapshot.json`（website/file-service） | 仅作状态线索，需 `/proc` 身份校验 + TCP 探测 |
| `logs/` | 4 组服务日志；`system-monitor.stdout.log` 22035B 有内容，其余多为空或仅 stderr | 真实日志来源（见 §5） |
| `preview/admin-panel-mvp1/logs/` | `auth-proxy.log` 等（代理仅记录路径，不记 query/Authorization） | 可作为认证代理日志来源 |
| `runtime/tunnel/public-url.txt` | 存在（44B，临时 HTTPS 隧道地址） | 仅判断“已配置/更新时间”，不在 API 回传完整连接串 |
| `~/.personal-cloud-mvp1/auth.env` | 存在，`0600`（Basic Auth 凭据） | 仅判断“已启用”，不读取/不回传内容 |

- **Git 仓库：在 `PC_BASE` 内限定深度扫描，未发现任何 `.git` 目录。** 因此 Projects 的 Git 分支/状态字段对所有项目都应如实显示“非 Git 仓库”，不得伪造分支。
- 不存在 `workspace/`、`projects/`、`repos/`、`code/` 等用户项目根。

## 3. 权威服务注册与状态来源

`runtime/pc_service.py`（**在保护基线 sha256 内，禁止修改**）是 P 服务的权威注册与身份校验实现：

- 注册 `website`（18083）、`file-service`（18084）；`ai-center` 注册已被 P5 注释停用。
- 状态判定不是“PID 文件存在即运行”，而是：PID 存活 + `/proc/<pid>/stat` 的 `starttime` 与快照一致 + `cmdline/exe/cwd/pgid/sid` 匹配，否则为 `unknown/stale`。
- `apps/system-monitor/app/config.py` 的 `SERVICE_REGISTRY` 登记了 18082/18083/18084/18085/18091/18092 六个回环端点，可作为 Applications 固定注册表的来源参考。

本轮 Applications 采用**固定注册表 + PID/快照 `/proc` 身份校验 + 回环 TCP/HTTP 健康探测**，不做宽泛进程扫描，不启动/停止/重启任何服务。

## 4. 七模块数据源映射表（结论）

| # | 模块 | 真实数据源 | 本轮状态判定 | 前端默认状态 |
|---|---|---|---|---|
| 1 | Files | 白名单只读根：`data/documents`、`data/uploads/files`、`apps`（只读源码）；文件系统元数据 + 安全文本预览 | 根存在、可浏览；当前用户数据根为空 | `available`，空目录显示“暂无数据” |
| 2 | Projects | 授权项目根 `apps`（仅一级子目录，需 manifest 标记）；`data/projects`（不存在） | `apps` 下 4 个真实代码项目；无 Git | `available`（真实项目）；缺失的用户根标注“尚未配置” |
| 3 | Applications | 固定注册表 + PID/快照 + TCP/HTTP 探测 | 6 个登记项当前均停止/未知 | `available`，逐行显示“服务未运行/已停止” |
| 4 | Agents | 只读 `ai_center.db.agents` | 表存在、可读、**0 行** | `empty`：“暂无已登记 Agent” |
| 5 | Tasks | **无任务表/无执行引擎**；`agent_runs` 非任务且为 0 | 引擎未接入 | `engine_not_connected`：“任务执行引擎尚未接入” |
| 6 | Logs | 显式登记的 5 个日志文件（见 §5） | 来源固定、只读尾部、脱敏 | `available`，有内容的源显示真实日志 |
| 7 | Settings | 系统/平台信息、服务探测、文件权限与 DB 完整性（只读）、目录容量 | 全部可只读采集 | `available`，敏感项只给布尔/权限结论 |

### 4.1 明确“没有真实数据 / 未配置”的情形

- **Agents**：数据库可读但 0 条 → 空状态“暂无已登记 Agent”，不把历史测试 Agent 当在线。
- **Tasks**：无任务执行能力 → “任务执行引擎尚未接入”，不创建测试任务、不把 `agent_runs` 冒充任务。
- **Projects 的用户工作区根 `data/projects`**：不存在 → 该根标注“尚未配置（期望路径 …）”，但不影响 `apps` 真实项目展示。
- **Files 的两个用户数据根**：存在但为空 → “暂无数据”，不是“尚未配置”。

## 5. 日志来源白名单（只读、尾部读取、脱敏）

| 来源 id | 文件（相对 PC_BASE） | 现状 |
|---|---|---|
| `api` | `logs/api.stderr.log`（stdout 为空） | 942B |
| `file-service` | `logs/file-service.stderr.log` | 3180B |
| `system-monitor` | `logs/system-monitor.stdout.log`（stderr 为空） | 22035B |
| `website` | `logs/website.stderr.log` | 1092B |
| `auth-proxy` | `preview/admin-panel-mvp1/logs/auth-proxy.log` | 存在（仅路径访问日志） |

- 不读取 `auth.env`、`config/secrets/*`、任何 `.env`；不接受任意路径参数；单文件仅读尾部上限（默认 256KB）、行数上限（默认 500）。
- 脱敏：`Bearer …`、`token=…`、`password=…`、`Authorization: …`、`Cookie: …`、私钥块等统一替换为 `***REDACTED***`。

## 6. 安全风险与边界（实施必须满足）

1. **路径隔离**：Files 所有路径 `resolve()` 后必须落在白名单根内；拒绝绝对路径越界、`..` 逃逸、符号链接逃逸；不允许访问白名单之外的宿主机路径。
2. **敏感信息**：不读取/回传 token、密码、私钥、Cookie、完整连接串、环境变量；Settings 只返回权限布尔与文件是否存在。
3. **只读**：新服务仅实现 GET；所有写方法返回 405；不写任何 DB、不改文件、不执行项目脚本、不装依赖、不启停服务。
4. **认证**：新服务独立 Bearer token（`config/secrets/management_token.txt`，0600，首次启动生成），仅绑定 127.0.0.1；浏览器不持有 token，由 auth-proxy / Vite 服务端注入。
5. **限流与缓存**：回环单 IP 简单令牌桶（约 120 次/分）；文件/项目/应用/Agent/任务/设置分级 TTL 缓存，手动刷新可绕过；扫描深度与条目数设硬上限，避免高频扫盘。
6. **不污染既有体系**：新增 `apps/management-api/` 独立目录与 18086 端口；**不改** `apps/api`、`apps/file-service`、`apps/system-monitor`、`apps/website`、`runtime/pc_service.py`、supervisor 示例、平台 Caddy/Nginx/Supervisor。
7. **前端不持密钥**：沿用 MVP1.1 同源 fetch + Basic 认证；token 只存在于服务端与代理/Vite 配置中。

## 7. 待用户确认的安全边界

- 文件浏览白名单默认包含 **`apps` 只读源码根**（便于在无用户文件时仍可验证真实浏览/预览）。若不希望在面板浏览服务源码，可在 management-api 配置中移除该根，仅保留 `data/documents` 与 `data/uploads/files`。
- Projects 默认把 `apps` 下含 manifest 的真实服务源码识别为项目（只读，不执行、不改 Git）。如不希望把部署中的服务列为“项目”，可移除该根或改为专用项目根。
