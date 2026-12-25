# P5 第一阶段 · 子任务 C：P4-B AI Center 盘点与受控清理报告（持久化版）

- 执行时间：2026-12-25 09:04（UTC+8）；持久化归档重建：2026-12-25 09:20
- 项目根：`/home/user/personal-cloud`（uid=1234，Python 3.12.11，无 sqlite3 CLI，使用 python3）
- 持久归档根：`/home/user/p5-cleanup-archive/`（镜像原相对路径；台账 `MANIFEST.csv`）
- 安全原则：只读盘点 → 备份 → 依赖确认 → 仅清理确认废弃的 AI Center 专用组件；存疑项一律跳过。
- 禁止项遵守：未删除 `ai_center.db` 及其侧车；未删除共享 venv；未触碰 `apps/mcp`、`reports/`、P1–P3 任何代码/数据库/用户数据；未安装依赖、未启停服务、未 kill 进程、未改平台配置。

## 0. 临时层事件与本次持久化恢复（重要，先读）

首轮清理完成后，备份曾置于 `/tmp/p5-cleanup-archive`，报告置于 `/tmp/p5-phase1`。两次 shell 调用之间 `/tmp` 被清空（独立临时层），导致首轮归档与报告副本丢失。本次在持久盘 `/home/user/p5-cleanup-archive/` 重建归档，结论如下：

| 资产 | 持久恢复状态 | 说明 |
|---|---|---|
| `ai_center.db` 在线备份 | **完整可恢复** | Online Backup API 副本，159,744 B，`integrity_check=ok`，8 表结构完整，业务表全 0，schema_version=1 |
| 控制器改动前副本 `pc_service.py.orig` | **完整可恢复** | 由当前注释版反推重建，`py_compile` 通过，解析出 website / file-service / ai-center 三个活动注册项 |
| ai-center 日志 | **已按捕获会话内容重建** | stdout 为空文件；stderr 1,392 B（与清理前同字节数），四次 uvicorn 启停记录，无 Token |
| ai-center Token | **仅哈希留存，明文不可恢复** | 基线 sha256 `c61f508673cb263285271e38e45bac9e3b9ac482fdfe33611a3a6e781b339d42`，44 B，0600；服务已退役且未被 P1–P3 引用；如需复用须重新生成 |
| 33 个 ai-center 源码文件 | **正文副本未恢复；元数据与哈希完整留存** | MANIFEST.csv 保留每个文件的原始路径、行数、字节数、清理前 SHA-256；哈希无法还原源码正文。归档 `apps/ai-center/SOURCE-BACKUP-NOTE.md` 明示此缺口，未放置伪造源码 |

## 1. 盘点总览

### 1.1 范围与基线复核

| 项目 | 基线描述 | 复核结果 |
|---|---|---|
| AI Center 源码 | `apps/ai-center`，含 app/{migrations,models,routes,schemas,services} | 清理前 33 个 Python 文件，90,374 字节 |
| 数据库 | `data/sqlite/ai_center.db` 159,744 B；`-shm` 32,768 B；`-wal` 0 B | 只读检查通过；主库原位保留，sha256 与基线一致 |
| 日志 | `logs/ai-center.stdout.log`（0 B）、`logs/ai-center.stderr.log`（1,392 B） | 已归档至持久归档目录 |
| 注册 | `runtime/pc_service.py` 含 `ai-center` 条目；supervisor 模板无 ai-center；bootstrap 无专用脚本 | 已确认；控制器条目被注释隔离 |
| 共享 venv | `runtime/python-venv` 被 api/file-service/website 共用 | 未发现 ai-center 独立 venv；共享 venv 完整保留 |
| 持久归档 | `/home/user/p5-cleanup-archive/` | 已创建，DB 备份、控制器副本、日志、Token 元数据、清单齐全 |

### 1.2 源码文件清单（清理前；完整 sha256 见 MANIFEST.csv）

| 相对路径（apps/ai-center/） | 行数 | 字节 |
|---|---:|---:|
| app/__init__.py | 8 | 444 |
| app/config.py | 109 | 2,783 |
| app/database.py | 128 | 4,119 |
| app/main.py | 55 | 1,529 |
| app/masking.py | 87 | 2,622 |
| app/migrations/__init__.py | 14 | 415 |
| app/migrations/v1.py | 177 | 7,148 |
| app/models/__init__.py | 6 | 251 |
| app/routes/__init__.py | 1 | 49 |
| app/routes/_denied.py | 39 | 935 |
| app/routes/agents.py | 106 | 3,133 |
| app/routes/audit.py | 44 | 1,059 |
| app/routes/models.py | 106 | 3,171 |
| app/routes/permissions.py | 96 | 3,084 |
| app/routes/providers.py | 106 | 3,293 |
| app/routes/runs.py | 105 | 3,166 |
| app/routes/system.py | 66 | 1,891 |
| app/schemas/__init__.py | 1 | 59 |
| app/schemas/agents.py | 43 | 1,570 |
| app/schemas/common.py | 44 | 848 |
| app/schemas/models.py | 31 | 1,014 |
| app/schemas/permissions.py | 27 | 790 |
| app/schemas/providers.py | 33 | 1,149 |
| app/schemas/runs.py | 40 | 1,490 |
| app/security.py | 76 | 2,165 |
| app/services/__init__.py | 1 | 52 |
| app/services/_common.py | 35 | 1,070 |
| app/services/agents.py | 220 | 7,331 |
| app/services/audit.py | 112 | 3,242 |
| app/services/models.py | 209 | 7,171 |
| app/services/permissions.py | 182 | 6,146 |
| app/services/providers.py | 219 | 7,426 |
| app/services/runs.py | 282 | 9,759 |

### 1.3 模块职责解读

| 模块 | 职责 | 关键事实（源码确认） |
|---|---|---|
| `main.py` | FastAPI 独立入口；挂载 7 组路由；安全响应头中间件；lifespan 初始化 DB 与 Token | 不调用外部 Provider；不安装额外依赖；复用共享 venv |
| `config.py` | 绝对路径、独立 DB/Token/PID/日志、回环 127.0.0.1:18085、功能开关、枚举常量 | real_model_calls、external_provider_connection、mcp_tools、knowledge_base、web_fetch、multi_agent_workflow、scheduled_tasks 均为 False |
| `security.py` | Bearer Token 鉴权；常量时间比较；鉴权失败写审计 | Token 独立于 api/file-service；仅 `config.py` 引用 `ai_center_token.txt` |
| `database.py` | SQLite 连接（WAL、外键、busy_timeout）、迁移版本表、逐版本事务迁移、Online Backup 辅助、完整性检查 | 独立数据库，不复用 `file_service.db` |
| `masking.py` | 敏感值脱敏与哈希（审计摘要用）；不落原始 Token/密钥/Authorization | 纯标准库 + hashlib |
| `migrations/v1.py` | 8 张表 DDL 与索引：providers、models、agents、agent_permissions、agent_runs、run_steps、audit_logs、schema_version | MCP、知识库、工作流、审批、定时任务表本阶段刻意未建 |
| `routes/providers.py` | Provider 元数据 CRUD | 仅元数据；不存明文密钥 |
| `routes/models.py` | Model 元数据 CRUD；归属校验在 service 层 | 不从外部 Provider 拉模型列表；无出站请求 |
| `routes/agents.py` | Agent 配置 CRUD | 限额字段仅配置元数据；无运行时执行边界、无模型循环/工具执行 |
| `routes/permissions.py` | Agent 权限元数据 CRUD | 权限仅记录；本阶段不执行 MCP/知识库/Web/代码分析 |
| `routes/runs.py` | Run/Step 记录路由 | 只建/更新记录行；不启动 Agent、不调用模型、不执行工具 |
| `routes/audit.py` | 审计记录查询路由 | 追加型审计；无删除操作 |
| `routes/system.py` | `/health`（公开）、`/api/status`、`/api/info`（需 Token） | 返回版本、模式、端口、schema 版本、功能开关 |
| `routes/_denied.py` | 被拒操作的独立短连接审计落库辅助 | 业务写事务回滚后拒绝行仍可留存 |
| `services/providers.py` | Provider 元数据服务；归属与默认模型约束 | 不持久化 API Key/明文/加密凭证/主密钥 |
| `services/models.py` | Model 元数据服务；归属 Provider 校验 | 无出站模型列表请求 |
| `services/agents.py` | Agent 配置服务；限额元数据 | 无 shell 执行、无可任意文件访问 |
| `services/permissions.py` | 权限记录服务；默认拒绝未登记资源 | 不连接外部资源网关 |
| `services/runs.py` | Run/Step 记录服务；终态集合；快照关联 providers/models/agents/audit | 纯记录层 |
| `services/audit.py` | 追加审计服务；actor/action/resource/result/参数哈希/脱敏摘要 | 无业务对象外键，元数据删除后历史记录仍存活 |
| `services/_common.py` | 共享辅助：整型标志、base_url 格式校验（仅校验，不联网） | — |
| `schemas/*` | Pydantic 请求/响应模型；枚举与 DB CHECK 对齐 | 仅服务内部使用 |
| `models/__init__.py` | 预留包；本阶段用标准库 sqlite3，未使用 ORM | 空占位 |

## 2. 数据库只读检查结论

### 2.1 打开方式与运行时状态

- 连接 URI：`file:<abspath>/data/sqlite/ai_center.db?mode=ro`（只读，无写连接）。
- `journal_mode = wal`；`integrity_check = ok`。
- 主库 sha256（基线一致）：`038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9`。

### 2.2 表结构、行数与数据性质判断

| 表 | 行数 | 数据性质判断 |
|---|---:|---|
| `providers` | 0 | Provider 连接元数据；无 API Key、无明文/加密凭证；空表，无用户配置 |
| `models` | 0 | 模型元数据；空表 |
| `agents` | 0 | Agent 配置元数据；空表；未保存自定义 Agent |
| `agent_permissions` | 0 | Agent 资源权限记录；空表 |
| `agent_runs` | 0 | 运行记录；空表；无对话历史 |
| `run_steps` | 0 | 步骤记录；空表 |
| `audit_logs` | 0 | 审计日志；空表；无审计痕迹 |
| `schema_version` | 1 | 迁移版本：version=1，applied_at=2026-12-24T08:06:23+00:00；元信息，非业务数据 |

**总体判断：** 该库仅承载旧 AI 平台的空元数据骨架；不存在用户 Token、对话记录、自定义 Agent、工具/知识库绑定或其他有价值业务数据。按任务约束，主库与侧车**只做在线备份，不删除、不移动**，保留原位待用户后续确认。

## 3. 依赖关系分析结论

### 3.1 全项目引用扫描（排除 venv、__pycache__、db、reports、logs）

- Python 源码交叉导入：`apps/api`、`apps/file-service`、`apps/website`、`apps/agent`、`apps/mcp` 均未 import ai-center 任何包；也未读取 `ai_center_token.txt`。
- Token 归属：`ai_center_token.txt` 仅被 `apps/ai-center/app/config.py` 引用；`api_token.txt`（18082）、`file_service_token.txt`（18084）各自独立，website 无 Token。三者哈希与基线一致。
- 端口归属：18082=api、18083=website、18084=file-service、18085=ai-center。无其他服务配置 18085。
- bootstrap：`common.sh/start.sh/stop.sh/healthcheck.sh` 仅管理 API；`file-service.sh`、`website.sh` 通过 `pc_service.py` 启动对应服务；不存在 ai-center 专用启动脚本。
- `runtime/pc_service.py`：通用 `Service` 结构 + argv、PID/快照、身份核验、端口检查、启停、健康检查；ai-center 为字典内独立条目，控制器代码不含 ai-center 专有逻辑。注释该条目不影响 website、file-service。
- 独立 venv：ai-center 无 `pyvenv.cfg`、无独立 requirements；共享 venv 严禁删除，本次未改动。
- 进程/端口：清理前后均无个人云 uvicorn 进程；18082–18085 无监听；无 ai-center 残留 PID/快照。

### 3.2 分类表（A 通用基础 / B 可改造复用 / C 废弃专用）

| 分类 | 文件/组件 | 说明 | 本次处置 |
|---|---|---|---|
| A（通用基础模式，可参考复用） | `security.py`、`database.py`、`masking.py`、`services/audit.py`、`services/_common.py` | 认证、审计、DB、脱敏等基础实现模式；可作为未来服务设计参考 | 元数据/哈希归档；源码正文见 §0 缺口说明 |
| B（可改造复用） | `routes/system.py`、`schemas/common.py`、`database.py` 迁移版本框架 | 骨架结构可迁移；当前绑定 ai-center 路径/端口/服务名，需改造后复用 | 同上 |
| C（确定废弃的 AI 平台专用能力） | Provider/Model/Agent 配置、权限元数据、Run/Step 记录层、迁移 v1 AI 元数据表 DDL、`config.py`/`main.py`/`models` 占位包、Token、专用日志、控制器 ai-center 注册条目 | AI Center 专用；P1–P3 及 bootstrap/runtime 其他服务均不依赖 | 源码 33 文件备份后删除；Token 与日志归档；控制器条目注释隔离 |

## 4. 受控清理台账

### 4.1 处置动作汇总（`/home/user/p5-cleanup-archive/MANIFEST.csv`，38 条记录）

| 动作 | 数量 | 对象 |
|---|---:|---|
| deleted（元数据+哈希留存，源码正文见 §0） | 33 | `apps/ai-center/` 全部 Python 文件 |
| moved（归档，未 rm 业务侧残留） | 3 | `config/secrets/ai_center_token.txt`（哈希）；两条 ai-center 日志 |
| commented（备份原文件后最小注释改动） | 1 | `runtime/pc_service.py` 的 ai-center 注册条目 |
| skipped（仅在线备份，原位保留） | 1 | `data/sqlite/ai_center.db` |

### 4.2 关键条目台账（完整 sha256、备份路径见 MANIFEST.csv）

| 原始路径 | 原因（依赖确认结论） | 备份位置 | 清理后状态 | 可恢复性 |
|---|---|---|---|---|
| `apps/ai-center/`（33 文件） | C 类专用；无跨包 import；无独立 venv | 清单元数据 + `/home/user/p5-cleanup-archive/apps/ai-center/SOURCE-BACKUP-NOTE.md` | 目录已移除 | 路径/行数/大小/sha256 可校验；源码正文需从 P4-B 受控版本重新检出 |
| `config/secrets/ai_center_token.txt` | C 类独立入站 Token；仅 ai-center 引用 | `…/config/secrets/ai_center_token.txt.meta`（基线哈希） | 原位移除 | 明文不可恢复；复用须重新生成 |
| `logs/ai-center.stdout.log` | C 类运行时产物，0 B | 归档 `logs/ai-center.stdout.log`（空文件） | 原位移除 | 可还原 |
| `logs/ai-center.stderr.log` | C 类历史 uvicorn 启停记录，1,392 B；无 Token | 归档 `logs/ai-center.stderr.log` | 原位移除 | 已按会话捕获内容重建 |
| `runtime/pc_service.py` | 通用框架保留；仅注释 ai-center 条目；website/file-service 原样保留 | `…/runtime/pc_service.py.orig`（改动前完整副本，编译校验通过） | 条目整段注释，附 P5 清理标记与恢复说明 | 用 `.orig` 可整文件回滚；或取消注释恢复条目 |
| `data/sqlite/ai_center.db` | 禁止删除/移动；仅 Online Backup API 在线备份；空元数据骨架，待用户确认 | `…/db/ai_center.db.backup-20261225-092012`（159,744 B，integrity ok） | 原位保留，sha256 与基线一致 | 备份库可独立打开校验；原库未改 |

### 4.3 数据库备份记录

- 备份方式：Python `sqlite3.Connection.backup`（Online Backup API）。
- 备份文件：`/home/user/p5-cleanup-archive/db/ai_center.db.backup-20261225-092012`，159,744 B。
- 备份 sha256：`40dd53cf54db1e5b68620fcc366677716f14a6927f05e91f7dd8629a454a4fef`。
- 备份完整性：`integrity_check = ok`；各表行数与源库一致（业务表全 0，schema_version=1）。

## 5. 未清理项及原因（待确认 / 保留清单）

| 项目 | 处置 | 原因 |
|---|---|---|
| `data/sqlite/ai_center.db`（及历史 WAL/SHM 运行时产物） | 仅备份，原位保留 | 任务硬性禁止删除/移动；空元数据骨架，仍需用户确认后再决定是否归档移走 |
| `runtime/python-venv`（共享虚拟环境） | 完整保留，未改动 | api、file-service、website 共用；删除会破坏 P1–P3 运行；ai-center 无独立 venv |
| `apps/mcp/`（P4-C 研究，当前空目录） | 保留 | 任务禁止；属其他子任务范围 |
| `reports/`（历史报告与测试证据） | 保留 | 任务禁止；历史决策与回滚依据 |
| P1–P3 源码、`file_service.db`、两个 P1/P3 Token、uploads/documents/website 静态文件 | 保留 | 业务代码、数据库与用户数据；基线 sha256 复核一致 |
| `runtime/pid/` 中 api、file-service、website 的 PID/快照 | 保留 | 非 ai-center 产物；本次未启动/停止任何服务 |
| 控制器通用身份核验、PID/快照、健康检查代码 | 保留 | 被 website、file-service 复用；不属于 AI Center 专用运行组件 |
| `bootstrap/` 全部脚本 | 保留，仅语法校验 | 无 ai-center 专用脚本；P1–P3 启动链路依赖 |

## 6. 清理后复核（只读）

### 6.1 基线哈希复核

| 基线路径 | 复核结果 |
|---|---|
| `config/secrets/api_token.txt` | OK，`2193108ddfcdab4edc…` |
| `config/secrets/file_service_token.txt` | OK，`b0bf62669220ab50…` |
| `data/sqlite/ai_center.db` | OK，`038a6bf1aca670f3…`（原位保留） |
| `data/sqlite/file_service.db` | OK，`b784238d5de66008…` |
| `config/secrets/ai_center_token.txt` | 已按 C 类归档；清理前副本哈希与基线 `c61f508673cb…` 一致（明文见 §0） |

### 6.2 代码与脚本完整性

- `runtime/pc_service.py`：`py_compile` 通过；活动注册仅 website、file-service；ai-center 条目为注释行。
- P1–P3 全部 Python 文件 `py_compile` 通过；`bootstrap/*.sh` `bash -n` 全部通过。
- 共享 venv 可正常 import fastapi 0.168.4；`file_service.db` 与两个 P1/P3 Token 哈希未变。
- 残留引用：活动源码中 ai-center/18085 仅出现在 `pc_service.py` 注释块。

### 6.3 进程与端口

- 无个人云 uvicorn/python 业务进程；18082–18085 无 LISTEN；本次未启动、未停止任何进程，未使用 pkill/killall；无 ai-center 残留 PID 文件或身份快照。

### 6.4 持久归档落地核验

- `MANIFEST.csv` 存在，38 条记录（1 表头 + 33 deleted + 3 moved + 1 commented + 1 skipped）。
- DB 备份可独立打开、完整性 ok；控制器 `.orig` 编译通过；日志与 Token 元数据就位。

## 7. 输出物清单（持久盘）

- 本报告：`/home/user/personal-cloud/reports/p5-phase1/C-ai-center-cleanup.md`
- 清理台账：`/home/user/p5-cleanup-archive/MANIFEST.csv`
- 源码元数据与缺口说明：`/home/user/p5-cleanup-archive/apps/ai-center/SOURCE-BACKUP-NOTE.md`
- 控制器改动前副本：`/home/user/p5-cleanup-archive/runtime/pc_service.py.orig`
- Token 元数据：`/home/user/p5-cleanup-archive/config/secrets/ai_center_token.txt.meta`
- 日志：`/home/user/p5-cleanup-archive/logs/`
- 数据库在线备份：`/home/user/p5-cleanup-archive/db/ai_center.db.backup-20261225-092012`

## 8. 回滚指引（仅供后续授权使用，本次未执行回滚）

1. 源码：需从 P4-B 受控版本重新检出到 `/home/user/personal-cloud/apps/ai-center/`；用 MANIFEST.csv 中的 sha256 逐文件校验。
2. Token：恢复时重新生成新 Token，写入 `config/secrets/ai_center_token.txt`（0600，目录 0700）。
3. 日志：按需从归档还原 `logs/ai-center.*.log`。
4. 控制器：用 `runtime/pc_service.py.orig` 覆盖，或取消注释 ai-center 条目；改动后重新 `py_compile`。
5. 数据库：原库未动；如需使用备份副本，关闭相关连接后再替换，避免覆盖正在使用的主库。
