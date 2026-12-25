# MVP1.3 文件管理能力架构方案

- 调查时间：2026-12-25（Asia/Shanghai）
- 输入事实：见 `MVP1.3-file-service-investigation.md`
- 本轮状态：仅形成设计方案，不实施文件写入、数据库迁移或服务改造。

## 1. 设计目标与硬约束

MVP1.3 未来需要支持：

1. 单文件与多文件上传。
2. 文件夹上传。
3. 文件下载与文件夹 ZIP 打包下载。
4. 创建文件夹、重命名、移动、删除。
5. 文件大小、类型、上传时间等元数据展示。
6. 上传进度、失败提示和重试。
7. 后续文本文件在线编辑。
8. 后续为外部 AI Coding Agent 提供经过授权的项目文件读写能力。

必须满足：

- 最小权限和项目级授权。
- 文件大小、总配额和并发配额控制。
- 路径规范化、符号链接逃逸和特殊文件防护。
- 原子写入、并发冲突处理和数据库/文件系统一致性。
- 完整审计、删除恢复、备份和恢复。
- 不把 `shell=False`、回环绑定或 Bearer Token 宣称为操作系统级隔离。
- 当前 Personal Cloud 服务共享 UID/GID `1234`，操作系统权限不能在 file-service、management-api、Agent 之间形成有效隔离；隔离必须来自应用层授权、范围约束、审计和后续可能的独立低权限账户/文件系统 ACL。

## 2. 现状判断

### 2.1 可复用的 P3 能力

`apps/file-service` 已具备：

- 回环 HTTP 服务和 Bearer Token 鉴权。
- SQLite 元数据层：`files`、`folders`、`audit_logs`、`schema_version`。
- 单文件流式上传和 50 MiB 实际写入限制。
- 1 GiB 逻辑配额统计和 `BEGIN IMMEDIATE` 事务。
- `.part` 临时文件、同文件系统移动、文件权限设置。
- 单文件下载、删除、文件夹创建和空文件夹删除。
- 路径穿越和启动时符号链接检查。
- 中文文件名的 NFKC 规范化和危险字符替换。

### 2.2 不能直接满足 MVP1.3 的部分

- 只有单文件上传，没有多文件、文件夹上传和 ZIP。
- 没有重命名、移动、非空文件夹递归删除。
- 文件夹只存在于数据库，物理存储按 `YYYY-MM/<uuid>` 平铺。
- 没有项目、用户、角色、作用域或对象级授权。
- 审计缺少主体、来源、失败原因和下载记录。
- 配额不统计临时文件，缺少配额预留。
- 数据库提交与物理删除/移动之间没有崩溃补偿。
- 没有软删除、回收站、版本、哈希、备份校验和恢复流程。
- management-api 当前是只读 GET 服务，不代理 file-service 写请求；前端也没有写客户端。

因此，P3 file-service 值得作为**存储与元数据底座**复用，但不能原样作为 MVP1.3 管理面板的完整文件管理后端。

## 3. 三种架构方案对比

## 方案 A：直接复用并扩展 P3 file-service

### 形态

```text
浏览器
  -> 现有 Basic Auth / 管理面板会话
  -> management-api（BFF：鉴权、项目授权、参数校验、审计、流式代理）
  -> file-service（服务端 Bearer Token、文件存储、SQLite 元数据、配额、归档）
  -> data/uploads/files 与未来授权的 data/projects 作用域
```

management-api 不直接写文件系统或 `file_service.db`，只做：

- 浏览器身份与项目权限校验；
- 请求限流和参数约束；
- 调用 file-service；
- 向前端返回统一错误和进度信息；
- 记录管理面板层审计。

file-service 继续负责：

- 上传临时文件、原子移动、配额、文件元数据；
- 文件夹、文件版本、软删除、ZIP、下载；
- 项目作用域和 Agent 能力令牌校验。

### 优点

- 复用已有上传、大小限制、配额、UUID、临时文件、原子移动和审计骨架。
- `file_service.db` 可继续作为 P3 上传文件的唯一元数据来源，避免双元数据。
- 不需要立即新建独立文件服务或第二套存储。
- 与现有 `127.0.0.1:18084` 回环部署和服务注册表一致。
- 管理面板可以保持“浏览器不持有 file-service Token”的边界。
- 后续 Agent 可通过独立的项目作用域和能力令牌接入，而不是获得整机文件权限。

### 缺点与成本

- file-service 需要扩展数据库 schema、路由、存储布局、配额、审计和授权，工作量中等偏大。
- management-api 当前是标准库 `http.server` 只读服务，增加 multipart 代理、流式下载、进度和错误映射需要新增模块；若继续在单文件 `main.py` 中堆叠，维护成本会上升。
- 现有共享 UID/GID 意味着 file-service 一旦被攻破，仍可访问该 UID 下所有数据；应用层授权不能替代未来的操作系统隔离。
- `data/projects` 与普通上传目录的信任级别不同，不能简单把所有路径都放进同一个无差别文件 API。

### 适用结论

**推荐作为 MVP1.3 主方案。** 但“复用”不是不改，而是把 file-service 扩展为带作用域、项目授权、配额预留、一致性对账和审计的文件存储服务；management-api 作为管理面板 BFF，而不是第二个文件存储实现。

## 方案 B：扩展 management-api，由它自身提供文件写入接口

### 形态

management-api 增加 POST/PUT/DELETE、multipart 解析、文件写入、配额、ZIP、回收站和数据库访问，可能直接操作 `data/uploads/files` 或 `file_service.db`。

### 优点

- 浏览器已经经过 management-api 的 Bearer/Basic 认证和代理链路。
- 可以复用现有项目白名单、路径安全和前端统一信封。
- 不新增服务进程，部署表面上更简单。

### 缺点与成本

- 会重复实现 file-service 已有的流式上传、50 MiB 限制、配额、临时文件、原子移动和审计逻辑。
- 如果 management-api 直接写 `file_service.db`，会形成 file-service 与 management-api 两个数据库写入者，schema 所有权、事务边界和迁移顺序会复杂化。
- 如果 management-api 只写文件系统而不写 `file_service.db`，会产生第二套元数据来源，file-service 原有列表、下载、删除和配额统计会失真。
- 当前 management-api 被设计为只读服务，`do_POST/do_PUT/do_DELETE/do_PATCH` 均返回 405；把文件写入、multipart、大文件流式处理和 ZIP 压缩塞进该服务，会显著扩大攻击面和测试范围。
- 后续 Agent 项目读写还会需要独立授权、审计和沙箱，management-api 会进一步变成“万能服务”。

### 适用结论

**不推荐作为文件存储和元数据实现。** management-api 可以作为 BFF/代理和管理授权层，但不应绕过 file-service 直接维护上传文件或 `file_service.db`。

## 方案 C：新建独立文件管理服务

### 形态

新建类似 `apps/file-manager/` 的服务，拥有自己的 API、数据库、上传目录、配额、审计和前端客户端；file-service 逐步退役或仅保留兼容接口。

### 优点

- 可以按 MVP1.3 需求重新设计 schema、目录布局、权限模型和异步任务。
- 对 Agent 项目工作区可以形成独立信任边界。
- 不被 P3 历史表结构和平铺存储布局约束。

### 缺点与成本

- 会重复实现上传、下载、配额、原子写入、路径安全、审计和备份恢复。
- 若仍使用 `data/uploads/files`，必须解决与旧 file-service 的存储所有权、数据库迁移、双写和文件锁问题。
- 若新建独立数据库，需要迁移现有 `file_service.db` 元数据；当前库虽为空，但仍需保留备份和回滚方案。
- 增加新进程、端口、Token、日志、PID、健康检查、备份和监控成本。
- 在当前需求尚未验证、数据量为 0 的阶段，属于“为了架构而架构”。

### 适用结论

**不作为 MVP1.3 首选。** 只有在以下条件之一成立时，才建议把“Agent 项目文件服务”从通用 file-service 中拆出：

- file-service 无法安全承载项目级授权和 Agent 能力令牌；
- `data/projects` 的安全等级要求独立进程、独立数据库或独立文件系统权限；
- 需要独立伸缩、限流、审计或部署节奏；
- 现有 P3 服务需要保持冻结，不能接受 schema 和路由扩展。

即便拆分，也建议先复用同一套存储库/审计库代码，而不是复制一套独立实现。

## 4. 推荐目标架构

### 4.1 控制面与数据面分离

```text
浏览器/管理面板
  │ 同源 HTTPS/Basic Auth（现有代理链路）
  ▼
management-api / 新增 file-proxy 模块
  │ 1. 校验登录态和管理权限
  │ 2. 校验 scope、project_id、动作和文件路径
  │ 3. 记录管理操作审计
  │ 4. 服务端调用 file-service
  ▼
file-service（扩展后的文件存储服务）
  │ 1. 校验服务间 Token、scope、project capability
  │ 2. 执行配额、路径、文件名、大小和并发检查
  │ 3. 写临时文件、原子移动、更新元数据、写审计
  ▼
SQLite：file_service.db（或未来的项目作用域表/独立项目库）
文件系统：data/uploads/files、data/documents，以及受控的 data/projects
```

浏览器永远不直接持有 file-service Token。management-api 到 file-service 的调用属于服务端内部调用，仍只绑定回环地址，不开放新的公网端口。

### 4.2 management-api 的推荐改造方式

不建议继续把所有文件逻辑写进 `app/main.py`。可新增：

- `apps/management-api/app/file_proxy.py`：文件操作代理、multipart 解析、流式下载、错误映射。
- `apps/management-api/app/file_authz.py`：管理面板用户、项目和动作授权。
- `apps/management-api/app/file_audit.py`：管理面板层审计。
- `apps/management-api/app/main.py`：只增加文件相关路由并调用上述模块。

当前 `main.py` 的 HTTP Handler 是标准库实现；若 multipart 和流式代理复杂度上升，也可以在不改变现有只读 API 的前提下，新增一个独立的内部 BFF 进程。但 MVP1.3 初期优先在 management-api 内增加薄代理层，避免新增不必要服务。

### 4.3 file-service 的推荐扩展

建议在现有服务内增加以下模块，而不是另起炉灶：

- `schemas.py`：请求模型、作用域、项目 ID、分页和错误模型。
- `authorization.py`：服务间调用主体、scope、project grant、动作权限。
- `quota.py`：配额预留、临时文件占用、并发上传计数。
- `storage.py`：安全打开、原子写、目录布局、移动/重命名、回收站。
- `metadata.py`：文件/文件夹/版本/回收站/项目作用域的数据访问。
- `audit.py`：统一审计写入，包含 actor、source、action、target、result、error。
- `archive.py`：ZIP 流式打包和目录上传清单处理。
- `reconcile.py`：启动或定时对账，只报告/修复可安全修复的不一致。
- `migrations/`：版本化 SQLite 迁移，当前版本为 1，后续从 v2 开始。

## 5. 元数据与数据库策略

### 5.1 `file_service.db` 是否继续作为唯一来源

对于 `data/uploads/files/` 下由 P3 file-service 管理的文件，建议：

- **继续以 `file_service.db` 作为文件元数据唯一权威来源。**
- management-api 的原始文件系统浏览只作为运维视图，不应成为第二套文件元数据。
- 未来文件列表、大小、类型、上传时间、文件夹层级、删除状态和配额均从该库读取。
- 物理文件存在性检查用于对账，不用于替代数据库状态。

当前 `files=0`、`folders=0`，但历史审计有 18 条记录；实施前仍应先备份数据库，并保留迁移前快照。

### 5.2 是否需要新数据库

MVP1.3 初期不建议立即新建数据库，优先通过版本化迁移扩展 `file_service.db`：

- `files` 增加 `scope`、`project_id`、`parent_id`、`content_hash`、`status`、`deleted_at`、`version` 等字段。
- `folders` 增加 `scope`、`project_id`、`parent_path`、`status`、`deleted_at` 等字段。
- 新增 `quota_reservations`、`upload_sessions`、`audit_events` 或等价表。
- 审计表从简单 `detail` 文本扩展为可查询的 actor、source、error_code 等字段；若不想破坏旧表，可新增 `audit_events` 并保留旧 `audit_logs`。

是否为 `data/projects` 单独建库，取决于安全边界：

- **同一信任域、同一套备份和审计策略**：可在 `file_service.db` 中用 `scope='project'` 和 `project_id` 隔离。
- **Agent 项目要求更强隔离、独立备份、独立密钥或独立进程**：可新增 `project_file_service.db`，但必须明确它只管理 `data/projects`，不能与上传库双写同一物理目录。
- 不建议让 management-api 另建一个与 file-service 并行的文件元数据库；那会造成双重来源和一致性问题。

## 6. 目录职责与权限规划

| 目录 | 当前权限/状态 | 未来职责 | 推荐访问边界 |
|---|---|---|---|
| `data/documents/` | `0755`，`1234:1234`，空 | 普通用户文档存储 | 管理面板按用户/会话授权；file-service 可作为受控读写入口；不应与 Agent 项目混放。 |
| `data/uploads/files/` | `0700`，`1234:1234`，空 | P3 file-service 管理的上传文件 blob 区 | 仅 file-service 可写；management-api 只通过 API 代理；不允许 Agent 直接遍历或写入。 |
| `data/projects/` | 不存在，本轮不创建 | 未来外部 AI Coding Agent 的项目工作区 | 独立 `project` scope、项目级授权、路径沙箱、审计和配额；Agent 只能通过授权 API 操作，不能获得整机文件系统权限。 |

### 6.1 普通文档与 Agent 项目是否隔离

应当隔离，而且不仅是目录名隔离：

- 普通文档属于用户资料域；Agent 项目属于代码执行和潜在依赖/密钥风险域。
- 两者应使用不同 scope、不同授权策略、不同审计标签和不同配额。
- `data/projects/` 不应被普通上传接口当作任意目录写入。
- 未来若 Agent 需要读写项目文件，应通过项目文件 API，而不是直接获得 `data/projects` 的 shell 或通用文件系统权限。

### 6.2 管理面板是否直接操作 Agent 项目目录

不建议管理面板绕过 file-service 直接对 `data/projects/` 做任意路径读写。管理面板可以：

- 只读展示项目元数据、文件树和差异摘要；
- 在明确项目 ID、路径和动作授权后，通过 file-service 执行上传、下载、重命名、删除；
- 对危险操作（批量删除、覆盖、压缩包解压、依赖安装）增加确认、审计和速率限制。

### 6.3 外部 Agent 是否只能通过授权 API

是。未来 Agent 应使用：

- 短期或可撤销的项目能力令牌；
- 项目 ID 和路径前缀限制；
- 动作白名单，例如 `read`、`write`、`delete`、`list`；
- 文件大小、总配额、并发和速率限制；
- 路径规范化、符号链接拒绝、原子写入和审计；
- 可选的内容扫描、密钥泄露检测和写入前备份。

不应向 Agent 提供共享 file-service 超级 Token、shell、任意路径读取或宿主机目录挂载。

## 7. 关键操作的目标实现方式

### 7.1 上传与多文件上传

- 前端使用 `XMLHttpRequest` 或 `fetch` 上传，以获得真实上传进度；当前 `mgmtClient.ts` 只有 GET，不能复用为上传客户端。
- 单文件接口可保留兼容；新增批量接口接收多个 `files` 和可选 `folder_id`。
- 每个文件使用独立 UUID、临时文件、大小检查和配额预留。
- 上传会话表记录：
  - `upload_id`
  - `actor`
  - `scope/project_id`
  - 文件名、声明大小、已写大小、状态、错误码、创建/更新时间。
- 客户端生成幂等键，服务端对同一幂等键的重复提交返回原结果，避免重试产生重复文件。
- 配额在开始时预留，写入完成后按实际大小结算；失败或超时释放预留。

### 7.2 文件夹上传

浏览器端遍历 `webkitdirectory` 或等价目录选择结果，提交相对路径清单。服务端：

1. 校验每个相对路径，禁止绝对路径、`..`、符号链接和控制字符。
2. 按批次上传文件。
3. 在数据库中创建文件夹层级。
4. 物理存储可保留项目内相对路径，或继续使用 UUID blob + 数据库路径映射；MVP1.3 建议先明确一种布局，避免同时维护两套路径。
5. 全部成功后返回汇总；部分失败时返回逐文件错误，不做半成功回滚的隐式承诺。

### 7.3 下载与 ZIP

- 单文件下载由 file-service 返回流式响应；management-api 可代理流，避免把文件读入 management-api 内存。
- 文件夹 ZIP 由 file-service 服务端流式生成，不调用 shell 命令。
- ZIP 内文件名必须经过编码和路径校验，防止 ZIP Slip、绝对路径和 `..` 条目。
- 大文件夹 ZIP 需要总大小、文件数、压缩耗时和并发限制；超阈值改为异步任务。
- 未来可提供带过期时间的签名下载 URL，但签名密钥和 URL 有效期必须由服务端控制。

### 7.4 创建文件夹、重命名、移动

- 文件夹创建同时写数据库；是否创建物理目录取决于最终存储布局。
- 重命名只改 `display_name` 或文件夹 `name`，不改变 UUID 物理存储名，避免物理文件迁移。
- 移动文件只更新 `folder_id` 和必要的 `parent_path`；若采用物理相对路径布局，则需要原子移动并更新 `rel_path`，同时处理子文件路径级联。
- 同一父目录下的显示名冲突需要明确策略：拒绝、自动追加 `(1)` 或覆盖；MVP1.3 建议默认拒绝并提示用户。
- 重命名和移动应记录旧值、新值、操作主体和结果。

### 7.5 删除与恢复

- 第一阶段可先做软删除：
  - 文件/文件夹增加 `status='deleted'`、`deleted_at`、`deleted_by`。
  - 物理文件移动到回收站或保留在原 blob 区但对普通列表隐藏。
- 文件夹删除应明确：
  - 非空文件夹默认拒绝；
  - 显式 `recursive=true` 时，在一个事务中标记所有子项，并将物理文件移入回收站。
- 回收站保留期、容量上限和彻底删除策略需要配置化。
- 数据库删除与物理删除不能再采用“先提交数据库、后删文件”的无补偿顺序；应引入：
  - 软删除状态；
  - 物理删除任务；
  - 失败重试；
  - 启动对账；
  - 管理员可恢复窗口。

## 8. 数据库与文件系统一致性方案

### 8.1 写入顺序

推荐顺序：

1. 校验请求、路径、大小、配额和权限。
2. 开启数据库事务，创建上传会话或预留配额。
3. 写临时文件并分块校验实际大小。
4. `fsync` 临时文件和父目录。
5. 原子 `rename` 到最终路径。
6. 在同一事务中插入/更新元数据、配额结算和审计。
7. 提交事务。
8. 若事务失败，删除已移动的最终文件并释放预留。

若进程在第 5 步后、第 6 步前崩溃，启动对账应发现“有物理文件但无元数据”的文件，并按策略隔离或回滚，而不是让它成为永久孤儿。

### 8.2 对账任务

file-service 启动时和定时执行只读对账：

- 数据库有记录但物理缺失：标记 `missing`，不自动删除元数据。
- 物理有文件但数据库无记录：移入 `quarantine/` 或生成告警，不直接覆盖。
- `tmp/` 中超过保留期的 `.part`：记录后清理。
- 配额统计与物理字节不一致：输出差异报告。
- 审计成功但文件/文件夹已不存在：保留审计历史，不把审计当作当前状态。

### 8.3 并发控制

- 配额检查和插入继续使用 SQLite 立即事务。
- 文件夹重命名/移动/删除使用 `version` 或 `updated_at` 乐观锁，防止并发覆盖。
- 同一父目录名称唯一性由数据库唯一索引和事务共同保证。
- 上传配额预留避免多个大文件同时写满磁盘。
- 对同一文件的删除、重命名、下载使用文件 ID 级串行化或状态机校验。

### 8.4 备份与恢复

实施前必须：

- 备份 `file_service.db`、WAL/SHM 和 `data/uploads/files/`。
- 记录备份校验结果和恢复步骤。
- 数据库迁移使用版本化脚本，先在副本上验证。
- 备份不包含 Token；Token 单独按密钥管理流程备份或重新生成。
- 恢复演练应覆盖“数据库回滚但文件保留”和“文件恢复但数据库较新”两种差异。

## 9. 未来 Agent 项目权限模型

建议为 Agent 建立独立能力模型，而不是复用管理面板会话：

```text
agent_capability
  - agent_id
  - project_id
  - scope: project_files
  - allowed_actions: read/write/delete/list
  - path_prefix: 项目内相对路径
  - max_file_bytes
  - max_total_bytes
  - rate_limit
  - expires_at
  - revoked_at
```

请求链路：

1. Agent 使用短期能力令牌调用 file-service 或独立 project-file API。
2. 服务端校验令牌、项目归属、动作和路径前缀。
3. 所有路径先规范化并确认仍在项目根内。
4. 拒绝符号链接、硬链接逃逸、特殊文件和危险文件名。
5. 写入走临时文件、原子替换、配额和审计。
6. 审计记录 `agent_id`、`project_id`、动作、目标、结果、错误和时间。
7. 高风险操作（删除目录、覆盖文件、批量操作）要求额外确认或审批策略。

Agent 不应获得：

- 宿主机 shell；
- 任意绝对路径读取；
- `config/secrets` 访问；
- 其他项目或普通上传目录访问；
- 管理面板用户 Token；
- 公网隧道或新的公网端口。

## 10. 方案选择结论

1. **推荐复用并扩展 P3 file-service**，但管理面板写操作必须经 management-api BFF 或等价服务端代理。
2. **不推荐让 management-api 直接实现文件存储**，也不推荐它直接写 `file_service.db`。
3. **MVP1.3 初期不需要新建独立文件数据库**；通过版本化迁移扩展 `file_service.db`。若 Agent 项目要求独立信任域，再为 `data/projects` 拆分独立库或独立服务。
4. `data/uploads/files/` 的元数据唯一来源应是 file-service；management-api 的文件系统浏览只能作为只读运维视图。
5. `data/documents/`、`data/uploads/files/`、`data/projects/` 应使用不同 scope 和授权策略；管理面板不直接操作 Agent 项目目录，Agent 只能通过授权 API 访问。
6. 本轮只完成设计和只读调查，没有实施任何写入功能。
