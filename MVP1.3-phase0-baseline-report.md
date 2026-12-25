# MVP1.3 Phase 0 基线报告：当前环境与数据基线

- 报告时间：2026-12-25 15:15:43（Asia/Shanghai，UTC+8）
- 项目根目录：`/home/user/personal-cloud`
- 本轮性质：**只读基线核查与设计文档撰写**。未上传、删除、重命名、移动文件，未创建项目目录，未修改数据库、业务代码、服务配置或服务状态。
- 证据等级：
  - **本轮实测**：本轮通过只读命令、只读 SQLite 连接、文件系统元数据检查取得。
  - **历史已验证**：2026-12-24/25 既有报告已验证，本轮未重复执行的事项。
  - **仅设计**：本报告提出的备份、恢复、测试环境和实施步骤，均未执行。
  - **尚未验证**：缺少运行时、动态攻击、备份恢复或跨重启证据的事项。

---

## 1. 执行边界与本轮实际操作

### 1.1 本轮允许并实际执行的只读操作

- 查看当前用户、组和进程身份：`id`。
- 以非交互方式列出 sudo 权限：`sudo -n -l`。
- 查看项目目录、数据库文件、密钥文件名与权限位、上传目录元数据。
- 查看磁盘、inode、内存和监听端口元数据。
- 检查 PID 文件对应进程是否存在。
- 使用 SQLite 只读 URI 执行 `PRAGMA`、`sqlite_master`、表结构和行数查询。
- 阅读既有 Markdown 报告和历史源码调查结论。

### 1.2 本轮明确未执行的操作

- 未执行 `sudo id`、`sudo -i`、`su` 或任何提权动作；因此本轮只验证了 sudo 规则列表，没有重新验证实际获取 root 的效果。
- 未修改 sudoers、未创建用户或组、未修改文件属主或权限。
- 未启动、停止或重启任何服务。
- 未调用 file-service、management-api 或 AI Center 的 HTTP 写接口。
- 未读取 Token 明文、环境变量值、普通用户文件正文或上传文件内容。
- 未执行数据库迁移、`CHECKPOINT`、`VACUUM`、写入 DML 或删除数据。
- 未创建 `data/projects/`，未创建备份文件、测试数据库、测试端口或公网隧道。

> 说明：只读打开 SQLite WAL 数据库时，SQLite 可能更新 `-shm` 等运行时辅助文件的访问/修改元数据；这不是业务数据写入，也未执行 DDL、DML、迁移或 checkpoint。主数据库文件的大小和修改时间在本轮查询前后保持为下述基线值。

---

## 2. 环境基线

### 2.1 身份与权限

| 项目 | 本轮结果 | 证据等级 |
|---|---|---|
| 当前用户 | `user` | 本轮实测 |
| UID/GID | `1234/1234` | 本轮实测 |
| 附加组 | 仅 `1234(user)` | 本轮实测 |
| sudo 规则 | `sudo -n -l` 显示两条 `(ALL) NOPASSWD: ALL` | 本轮实测 |
| sudo 实际提权效果 | 本轮未尝试；历史附件曾记录 `sudo -n id` 返回 `uid=0(root)` | 历史已验证，本轮未复测 |
| 当前进程有效能力 | 历史调查记录为 `CapEff=0`，但 `NoNewPrivs=0`、Seccomp 未启用、边界能力集较宽 | 历史已验证，本轮未复测 |

**关键结论：**

1. 当前服务运行上下文属于普通 UID/GID `1234`，但该用户存在历史报告和本轮 sudo 列表共同支持的免密 sudo 风险。
2. 即使未来增加项目级授权、scope 或 Agent 能力令牌，也**不能据此宣称已经实现操作系统级隔离**。
3. 应用层授权只能约束经过 file-service、management-api 或 AI Center 的请求；同 UID 进程、被攻陷的服务、继承环境的子进程或本地提权路径仍可能绕过应用层。
4. sudoers 两条规则的精确文件来源未读取；`/etc/sudoers` 与 `/etc/sudoers.d/user` 当前用户不可读，需在授权后由 root 或平台侧核验。

### 2.2 系统与资源

| 项目 | 基线值 | 证据等级 |
|---|---|---|
| 操作系统 | Ubuntu 22.04.5 LTS，内核 `6.6.95.bck.4-rc6-amd64`，x86_64 | 历史已验证 |
| CPU | 4 逻辑核心；cgroup CPU 配额约 4 核 | 历史已验证 |
| 内存 | 总容量 8128 MiB；本轮 `free -m` 显示已用 646 MiB、可用 7352 MiB | 本轮实测 |
| Swap | 历史报告记录为 0 B；本轮未重新读取 swap 细节 | 历史已验证 |
| 项目文件系统 | `/home/user` 为 `hpvs_fs`，10 TiB | 本轮实测 |
| 磁盘使用 | 已用约 830 MiB，可用约 10 TiB，使用率 1% | 本轮实测 |
| inode | 总计 1,000,000,000；已用 17,186，可用约 999,982,814 | 本轮实测 |
| 初始化系统 | PID 1 为 `dumb-init`，无 systemd 业务服务管理 | 历史已验证 |
| 容器运行时 | 历史调查确认无 `docker`、`podman`、`nerdctl`、`ctr`、`crictl` | 历史已验证 |

### 2.3 端口与服务状态

本轮检查 `127.0.0.1:18082` 至 `18085`：

- **未发现监听进程。**
- 历史规划端口：
  - `18082`：P2/API 服务。
  - `18083`：Website。
  - `18084`：file-service。
  - `18085`：AI Center 或预留服务。
- PID 文件均为陈旧残留：

| PID 文件 | 记录 PID | `/proc/<pid>` 状态 |
|---|---:|---|
| `runtime/pid/api.pid` | 1093 | 不存在，陈旧 |
| `runtime/pid/website.pid` | 1103 | 不存在，陈旧 |
| `runtime/pid/file-service.pid` | 1272 | 不存在，陈旧 |
| `runtime/pid/system-monitor.pid` | 16784 | 不存在，陈旧 |

本轮还观察到平台自身的 `127.0.0.1:18080`、`127.0.0.1:18081` 监听；这些不是本轮管理对象，未触碰其进程、配置或端口。

**结论：**当前没有证据表明 Personal Cloud 业务服务正在运行；不能仅凭 PID 文件判断服务状态。后续实施前应在获得授权后通过进程、端口和健康检查再次确认。

---

## 3. 文件系统基线

### 3.1 关键目录

| 路径 | 本轮状态 | 权限/属主 | 说明 |
|---|---|---|---|
| `/home/user/personal-cloud` | 存在 | `drwxr-xr-x user:user` | 项目根目录 |
| `data/sqlite/` | 存在 | `drwx------ user:user` | SQLite 数据库目录 |
| `data/uploads/` | 存在 | `drwx------ user:user` | 上传根目录 |
| `data/uploads/files/` | 存在 | `drwx------ user:user` | file-service 物理文件区 |
| `data/uploads/files/tmp/` | 存在 | `drwx------ user:user` | 临时 `.part` 文件目录；本轮未见普通文件 |
| `data/uploads/files/2026-12/` | 存在 | 历史元数据为 `0700 user:user` | 月份存储目录；本轮未见普通文件 |
| `data/documents/` | 存在 | `drwxr-xr-x user:user` | 历史调查记录为空；本轮未读取文件正文 |
| `data/projects/` | **不存在** | 不适用 | 本轮未创建；未来 Agent 项目工作区仍待授权和设计 |
| `backups/` | 存在但为空 | `drwxr-xr-x user:user` | 本轮未执行备份，目录中未见备份产物 |
| `config/secrets/` | 存在 | 历史为 `drwx------ user:user` | 本轮只列文件名和权限，未读取内容 |
| `reports/` | 存在 | `drwxr-xr-x user:user` | 既有报告目录 |

### 3.2 密钥文件元数据（不读取内容）

`config/secrets/` 下存在 4 个文件，均为 `0600 user:user`：

- `api_token.txt`
- `file_service_token.txt`
- `management_token.txt`
- `system_monitor_token.txt`

本轮没有输出、复制、扫描或记录任何 Token 明文。报告中也不保存 Token 值。

### 3.3 上传文件与特殊文件

本轮对 `data/uploads/` 的元数据检查显示：

- 未发现普通上传文件。
- 未发现 `.part` 临时文件。
- 未发现符号链接、设备文件、FIFO、Socket 或硬链接数大于 1 的普通文件。
- 历史调查曾确认 `data/documents/` 为空；本轮未逐文件读取其内容。

---

## 4. 数据库基线

### 4.1 `file_service.db`

| 项目 | 基线值 |
|---|---|
| 路径 | `data/sqlite/file_service.db` |
| 主文件大小 | 32,768 B |
| 主文件修改时间 | 2026-12-24 14:10:03 +08:00 |
| 权限/属主 | `0600 user:user` |
| WAL 文件 | 0 B |
| SHM 文件 | 32,768 B（运行时辅助文件） |
| `PRAGMA integrity_check` | `ok` |
| `PRAGMA journal_mode` | `wal` |
| 当前连接 `foreign_keys` | `0`（连接级外键强制未开启；表内仍定义外键） |

表与行数：

| 表 | 行数 | 备注 |
|---|---:|---|
| `schema_version` | 1 | 历史调查记录版本为 1 |
| `files` | 0 | 当前无文件元数据 |
| `folders` | 0 | 当前无文件夹元数据 |
| `audit_logs` | 18 | 均为历史成功记录 |

审计动作分布：

| action | result | 数量 |
|---|---|---:|
| `create_folder` | `success` | 3 |
| `delete` | `success` | 6 |
| `delete_folder` | `success` | 3 |
| `upload` | `success` | 6 |

审计时间范围：2026-12-24 12:59:04 至 14:10:03（CST）。

`audit_logs` 当前列结构：

```text
audit_id    INTEGER PRIMARY KEY AUTOINCREMENT
action      TEXT NOT NULL
object_type TEXT NOT NULL
object_id   TEXT
detail      TEXT
result      TEXT NOT NULL
created_at  TEXT NOT NULL
```

**已确认缺口：**该表没有 `actor`、`agent_id`、`project_id`、`scope`、`source_ip`、`request_id`、`error_code`、`content_hash` 等字段；历史失败操作和下载操作也未形成完整审计。

### 4.2 `ai_center.db`

| 项目 | 基线值 |
|---|---|
| 路径 | `data/sqlite/ai_center.db` |
| 主文件大小 | 159,744 B |
| 主文件修改时间 | 2026-12-24 16:06:23 +08:00 |
| 权限/属主 | `0600 user:user` |
| WAL 文件 | 0 B |
| SHM 文件 | 32,768 B（运行时辅助文件） |
| `PRAGMA integrity_check` | `ok` |
| `PRAGMA journal_mode` | `wal` |
| 当前连接 `foreign_keys` | `0` |

表与行数：

| 表 | 行数 |
|---|---:|
| `schema_version` | 1 |
| `providers` | 0 |
| `models` | 0 |
| `agents` | 0 |
| `agent_permissions` | 0 |
| `agent_runs` | 0 |
| `run_steps` | 0 |
| `audit_logs` | 0 |

索引包括 Agent、模型、Provider、权限、运行步骤和审计相关索引。当前没有 Agent、模型、Provider 或运行记录。

### 4.3 数据库与物理文件一致性

历史只读调查曾确认：

- `files=0`、`folders=0`。
- 上传目录无普通文件、临时文件或孤立文件。
- 数据库逻辑配额统计与物理文件字节数在“已提交文件内容字节”口径下均为 0。

本轮没有重新执行完整的文件哈希、硬链接、inode 和逐文件对账，因此该一致性结论应视为“历史空库空目录状态下的检查结果”，不能替代未来备份前或迁移前的正式对账。

---

## 5. file-service 静态能力基线

以下来自 2026-12-25 既有源码调查，本轮未重新逐行阅读源码，也未进行动态测试。

### 5.1 已实现能力

- 配置默认绑定 `127.0.0.1:18084`。
- 总配额 1 GiB，单文件上限 50 MiB。
- 使用独立 Bearer Token；Token 文件权限预期为 `0600`。
- 使用 `secrets.compare_digest()` 做常量时间比较。
- 文件 ID 使用随机 UUID；物理存储名包含 UUID。
- 上传使用 `tmp/<uuid>.part` 临时文件，分块写入并检查大小，完成后同文件系统移动到月份目录。
- 已实现单文件上传、列表、详情、下载、删除、文件夹创建、空文件夹列表和空文件夹删除。
- 路径规范化会处理绝对路径、`..`、控制字符和危险文件名；启动时检查上传根内符号链接。
- 正常上传路径使用 SQLite 立即事务检查配额并插入元数据。

### 5.2 尚未实现或未验证的能力

- 多文件上传、文件夹上传、ZIP 打包下载。
- 文件/文件夹重命名、移动、复制、文本在线编辑。
- 软删除、回收站、版本历史、内容哈希、签名下载 URL。
- 上传进度持久化、断点续传、幂等键和失败重试任务。
- 项目、用户、角色、scope、project_id 和对象级授权。
- Agent 能力令牌、撤销列表、令牌轮换和短期凭证。
- 完整审计主体、来源、失败原因、下载事件和请求关联。
- 配额预留、在途 `.part` 统计、启动对账、孤立文件隔离和崩溃补偿。
- 真实 HTTP 上传/下载/删除、并发竞态、TOCTOU、硬链接、崩溃注入和恢复演练。

---

## 6. 已确认事实清单

1. 当前 UID/GID 为 `1234/1234`；`sudo -n -l` 显示两条 `(ALL) NOPASSWD: ALL`。
2. 本轮未尝试实际提权，因此没有把“本轮重新获得 root”作为已验证事实。
3. 项目根目录为 `/home/user/personal-cloud`，位于 10 TiB `hpvs_fs` 文件系统；当前空间和 inode 充足。
4. `data/projects/` 不存在，本轮未创建。
5. `backups/` 目录存在但为空；本轮未执行备份。
6. `file_service.db` 与 `ai_center.db` 均为 `0600`，只读完整性检查均为 `ok`，WAL 大小为 0。
7. `file_service.db` 当前有 18 条历史成功审计，`files` 和 `folders` 均为 0。
8. `ai_center.db` 业务表均为空，仅有 schema 元数据。
9. 上传目录当前未见普通文件或 `.part` 临时文件。
10. `18082` 至 `18085` 本轮未见监听；现有 PID 文件均为陈旧残留。
11. 密钥文件存在且权限为 `0600`，但本轮未读取其内容。
12. 当前没有证据表明业务服务正在运行；服务状态仍需在授权后通过进程、端口和健康检查复核。

---

## 7. 尚未验证事项

1. sudo 两条规则的精确来源文件、平台是否允许收敛 sudoers，以及实际 root 提权路径在当前运行时是否仍可复现。
2. 服务启动后的真实进程 UID、环境变量、子进程继承关系和 `/proc/<pid>/status`。
3. `hpvs_fs` 是否支持 ACL、不可变文件、快照、硬链接限制或服务端加密。
4. 操作系统磁盘配额、cgroup 子组限额、网络 namespace、seccomp 和能力裁剪的实际落地状态。
5. 数据库备份、文件备份、校验、恢复和跨版本迁移的可执行性。
6. 服务运行时的 HTTP 行为、并发配额、TOCTOU、硬链接、符号链接替换和崩溃恢复。
7. 数据库与物理文件在未来写入、删除、崩溃或手工清理后的一致性。
8. 备份文件的异地副本、加密密钥管理、保留策略和恢复 RTO/RPO。
9. 管理面板、management-api、file-service 与未来 Agent 之间的真实身份传递和授权链路。

---

## 8. 对下一阶段的基线要求

- 任何写入型实施前，必须先完成经授权的数据库与文件备份，并验证备份可打开、可恢复。
- 任何数据库迁移前，必须记录 `schema_version`、表结构、行数、主文件哈希和备份位置。
- 任何测试写入必须在独立测试目录、测试数据库和测试端口中进行，不得使用生产数据库或生产上传目录做破坏性实验。
- 任何 Agent 项目写入前，必须先完成身份、项目授权、路径边界、审计、配额、撤销、备份和恢复设计验收。
- 本报告仅建立基线；不代表备份、恢复、测试环境、身份系统或安全改造已经实施。
