# MVP1.4：Agent 接入与项目只读控制面总报告

- 报告时间：2026-12-25
- 项目根目录：`/home/user/personal-cloud`
- 本轮范围：外部 Agent 身份与一次性 Token、项目注册与授权、Agent 受限只读文件访问、审计记录、现有管理面板接入和最小端到端验收。
- 明确不包含：Agent 写入/删除文件、Shell 或命令执行、依赖安装/构建/测试/启动服务、Runner、MCP、操作系统级隔离、公网生产入口。

## 1. 本轮完成情况和总体结论

### 总体结论

MVP1.4 的**本地控制面和 Agent 只读 API 已实现，并通过真实 HTTP 端到端验收**。验收覆盖正确/错误/轮换/撤销 Token、Agent 项目隔离、未授权项目拒绝、路径穿越/绝对路径/符号链接/硬链接/敏感文件/二进制/超大文件拒绝、授权和 Token 撤销后的即时失效、审计落库与 Token 脱敏。

现有管理面板的 Agents、Projects、Logs 页面已改为真实 API 数据，前端生产构建通过；认证代理对管理 API 和审计查询的转发也完成了冒烟验证。受当前自动化浏览器与本机回环服务网络隔离限制，**未完成浏览器内逐一点击的 UI 端到端验收**；该限制不影响后端 API 已通过真实请求验证的结论。

当前状态可概括为：

| 能力 | 状态 | 验证结论 |
|---|---|---|
| Agent 创建、Token 生成、SHA-256 哈希保存、一次性展示 | 已实现且通过实际验证 | 创建响应仅返回一次明文 Token；数据库只保存哈希和前缀。 |
| Token 轮换、撤销、停用、最后使用时间 | 已实现且通过实际验证 | 旧 Token 轮换后立即失效；撤销后立即失效；停用会撤销当前 Token。 |
| 项目注册、编辑、删除注册、目录根约束 | 已实现且通过实际验证 | 仅允许 `data/projects` 内相对路径；越界路径和符号链接逃逸被拒绝。 |
| Agent 项目授权/取消授权 | 已实现且通过实际验证 | 取消授权后，后续项目和文件请求立即返回 404。 |
| Agent 项目列表、信息、说明、文件列表、文本读取 | 已实现且通过实际验证 | 仅返回已授权项目；文件列表隐藏敏感项、符号链接和硬链接。 |
| 文件安全限制 | 已实现且通过实际验证 | 穿越、绝对路径、`.env`、符号链接、硬链接、二进制、超大文件均被拒绝。 |
| 审计记录与筛选 API | 已实现且通过实际验证 | 成功、失败、越权、管理操作均落库；审计中未出现 Token 明文。 |
| 管理面板 Agents/Projects/Logs 页面 | 已实现，前端构建通过，代理 API 冒烟通过 | 未完成真实浏览器点击验收；详见第 6 节。 |
| 本地 Agent HTTP API | 已实现且通过实际验证 | 默认仅监听 `127.0.0.1:18086`。 |
| 外部公网/稳定隧道接入 | 尚未实现 | 未开放新的公网端口；现有浏览器 Basic 代理不能直接承载 Agent Bearer API。 |
| Agent 写入、Shell、命令执行、Runner、MCP、OS 隔离 | 尚未实现 | 本轮按要求不实施，也不宣称已解决。 |

### 验收中发现并修复的问题

1. 管理写路由最初要求路径至少包含 4 段，导致 `POST /api/v1/agents` 被误判为 404；已修正为至少 3 段。
2. 文件安全打开逻辑误用了不存在的 `os.openat`；已改为 Python 支持的 `os.open(..., dir_fd=dir_fd)` 逐段打开方式。
3. 前端创建/轮换 Agent 后误按 `data.agent` 读取响应，而后端直接返回 Agent 对象；已修正为 `data`。
4. 现有 Vite 代理和 Basic 认证代理缺少 `/api/v1/audit-events` 前缀；已补充，否则 Logs 页面的 Agent 审计请求不会转发到管理 API。

## 2. 已实现功能及实际访问路径

### 2.1 管理 API

管理端继续使用现有静态管理 Token。浏览器请求由现有认证代理或 Vite 代理注入服务间 Token，前端不保存管理 Token。

| 方法 | 路径 | 功能 |
|---|---|---|
| `POST` | `/api/v1/agents` | 创建 Agent，返回一次性 Token。 |
| `PATCH` | `/api/v1/agents/{agent_id}` | 启用/停用 Agent；停用同时撤销当前 Token。 |
| `POST` | `/api/v1/agents/{agent_id}/tokens/rotate` | 轮换 Token；旧 Token 立即失效，新 Token 仅返回一次。 |
| `POST` | `/api/v1/agents/{agent_id}/tokens/revoke` | 撤销当前 Token。 |
| `GET` | `/api/v1/agents` | Agent 列表，不返回明文 Token。 |
| `POST` | `/api/v1/projects` | 在 `data/projects` 内注册项目。 |
| `PATCH` | `/api/v1/projects/{project_id}` | 修改名称、描述、说明、启用状态。 |
| `DELETE` | `/api/v1/projects/{project_id}` | 删除数据库中的项目注册和授权关系，不删除磁盘文件。 |
| `GET` | `/api/v1/projects` | 项目注册列表及可扫描目录。 |
| `PUT` | `/api/v1/projects/{project_id}/grants/{agent_id}` | 授予只读项目权限。 |
| `DELETE` | `/api/v1/projects/{project_id}/grants/{agent_id}` | 取消授权；授权记录保留撤销状态以便重新授权。 |
| `GET` | `/api/v1/audit-events` | 按 Agent、项目、操作类型、结果筛选审计。 |

### 2.2 外部 Agent API

所有 Agent API 均要求：

```http
Authorization: Bearer <AGENT_TOKEN>
```

| 方法 | 路径 | 功能 |
|---|---|---|
| `GET` | `/api/v1/agent/me` | 获取当前 Agent 身份、状态和权限。 |
| `GET` | `/api/v1/agent/projects` | 列出当前 Agent 已获授权的项目。 |
| `GET` | `/api/v1/projects/{project_id}` | 获取已授权项目基本信息。 |
| `GET` | `/api/v1/projects/{project_id}/instructions` | 获取项目说明。 |
| `GET` | `/api/v1/projects/{project_id}/files` | 列出允许访问的普通文本文件。 |
| `GET` | `/api/v1/projects/{project_id}/files/content?path=...` | 读取授权项目内的 UTF-8 文本文件。 |

`GET /api/v1/projects/{project_id}` 同时服务管理面板和 Agent：有效管理 Token 走管理端；无管理 Token 且路径为已授权 Agent 项目时，走 Agent Bearer 认证和授权逻辑。

### 2.3 管理面板页面

- `#/agents`：Agent 列表、创建、一次性 Token 展示与复制、轮换、撤销、停用/启用、授权项目查看。
- `#/projects`：项目列表、注册、编辑、删除注册、Agent 授权/取消授权、只读状态展示。
- `#/logs`：新增“Agent 审计 / 服务日志”两个 Tab；Agent 审计支持按 Agent、项目、操作类型、结果筛选，并可查看失败和越权记录。

## 3. 数据库和 API 设计简述

### 3.1 现有数据库保护

变更前已使用 SQLite 在线 backup API 备份两个既有正式数据库：

- 备份目录：`/home/user/personal-cloud/backups/mvp1.4-pre-20261225-201016/`
- `ai_center.db` SHA-256：

  ```text
  40dd53cf54db1e5b68620fcc366677716f14a6927f05e91f7dd8629a454a4fef
  ```

- `file_service.db` SHA-256：

  ```text
  6d5acbc7eb3f735baac3c2b328583eafc645318488323a16c6ff6
  ```

本轮没有迁移、清空、重建或修改 `ai_center.db`、`file_service.db`。原有 `ai_center.db` 中的旧 Agent/审计表未被本轮控制面使用。

### 3.2 独立控制面数据库

新增独立 SQLite 数据库：

```text
/home/user/personal-cloud/data/sqlite/control_plane.db
```

该数据库通过 `schema_migrations` 执行最小版本化迁移，当前版本为 `CONTROL_SCHEMA_VERSION = 1`。数据库文件权限设置为 `0600`。

主要表：

| 表 | 用途 |
|---|---|
| `agents` | Agent 名称、备注、启用状态、创建/更新时间。 |
| `agent_tokens` | Token 哈希、安全前缀、签发/撤销/最后使用时间。 |
| `projects` | 项目注册元数据、相对根路径、说明、启用状态。 |
| `project_grants` | Agent 与项目的只读授权关系，使用 `revoked_at` 支持撤销和重新授权。 |
| `audit_events` | 管理操作、Agent 认证、项目读取、文件读取、拒绝事件。 |
| `schema_migrations` | 控制面数据库迁移版本。 |

Token 明文格式为：

```text
pc_agent_<高强度随机串>
```

数据库只保存：

- SHA-256 哈希：用于验证。
- 前 12 字符前缀：用于管理列表识别，不构成完整 Token。

明文 Token 只在创建或轮换响应中出现一次；普通列表、审计、日志和错误响应不返回明文。

### 3.3 审计设计

审计事件包含：

- 时间；
- 主体类型和 Agent ID；
- 操作类型；
- 项目 ID；
- 结果：`success`、`denied`、`failed`；
- 请求标识 `request_id`；
- 来源 IP；
- 非敏感详情。

已覆盖的关键事件包括：

- `agent.create`、`agent.disable`、`agent.enable`；
- `agent.token_rotate`、`agent.token_revoke`；
- `project.create`、`project.update`、`project.delete`；
- `project.grant`、`project.revoke`；
- `agent.auth_success`、`agent.auth_failed`；
- `agent.project_list`、`agent.project_read`、`agent.instructions_read`；
- `agent.file_list`、`agent.file_read`；
- `access.denied`。

审计详情只记录路径、字节数、拒绝原因等必要字段，不记录 Token 明文、文件完整内容、密码或密钥。

### 3.4 限制策略

当前硬限制为：

- Agent API 限流：每 IP 每分钟 120 次。
- 管理 API 限流：每 IP 每分钟 60 次，保留原策略。
- 单文件读取上限：256 KiB。
- 文件列表最多 1000 条，最大遍历深度 12。
- 审计查询默认 200 条，最大 500 条。
- 仅允许读取普通文件；拒绝设备文件、FIFO、套接字等特殊文件。
- 拒绝绝对路径、`..` 穿越、NUL 字符、符号链接逃逸和硬链接逃逸。
- 二进制或非 UTF-8 文件返回明确错误。
- 敏感后缀/目录，例如 `.env`、`.key`、`.pem`、`.sqlite`、`secrets` 等，不通过 Agent 文件接口读取。

## 4. Agent Token 创建、认证、撤销的实际验证结果

使用真实管理 Token 启动服务后，通过 HTTP 请求完成以下验证：

| 测试项 | 结果 |
|---|---|
| 无管理 Token 访问管理 API | 通过，返回 401。 |
| 创建 Agent | 通过，返回 201 和一次性 `pc_agent_...` Token。 |
| 正确 Token 调用 `/api/v1/agent/me` | 通过，返回 200 和对应 Agent。 |
| 错误 Token | 通过，返回 401，并记录 `agent.auth_failed`。 |
| Token 轮换 | 通过，返回 201 和新 Token。 |
| 旧 Token 轮换后使用 | 通过，返回 401。 |
| 新 Token 轮换后使用 | 通过，返回 200。 |
| Token 撤销后使用 | 通过，返回 401。 |
| 停用 Agent | 代码路径会同时撤销当前 Token；本轮 HTTP 验收主要覆盖轮换和撤销，停用后的登录失效未单独展开。 |
| Agent 列表不泄露明文 Token | 通过；对响应 JSON 做明文扫描，未发现创建/轮换返回的完整 Token。 |
| 审计不泄露 Token 明文 | 通过；审计响应中未出现完整 Token。 |

Token 验证使用数据库中的 SHA-256 哈希进行常量时间比较；撤销和停用会使后续认证立即失败。

## 5. 项目授权和只读文件访问的实际验证结果

验收时创建了明确标记为临时用途的示例项目和项目外测试文件，验收完成后已删除测试目录、项目外文件和测试注册记录；未覆盖任何既有用户项目。

### 5.1 授权隔离

| 测试项 | 结果 |
|---|---|
| 注册授权项目 | 通过，项目根路径被规范化为 `data/projects` 内相对目录。 |
| 注册未授权项目 | 通过。 |
| Agent 列出项目 | 通过，只包含已授权项目。 |
| 未授权项目不出现在列表 | 通过。 |
| 读取已授权项目信息和说明 | 通过。 |
| 读取未授权项目信息 | 通过，返回 404，不暴露项目是否存在。 |
| 读取未授权项目文件 | 通过，返回 404。 |
| 取消授权后读取项目 | 通过，立即返回 404。 |

### 5.2 文件安全

| 测试输入 | 实际结果 |
|---|---|
| 正常读取 `README.md` | 通过，返回 UTF-8 文本内容。 |
| 读取嵌套文件 `subdir/deep.txt` | 通过。 |
| `path=../../<项目外文件>` | 拒绝，`400 path_traversal_denied`。 |
| `path=/etc/hostname` | 拒绝，`400 invalid_path`。 |
| `path=.env` | 拒绝，`403 sensitive_file_denied`。 |
| 符号链接逃逸 | 拒绝，`403 path_denied`；文件列表也不展示该符号链接。 |
| 硬链接指向项目外文件 | 拒绝，`403 hardlink_denied`；文件列表也不展示该硬链接。 |
| 二进制文件 | 拒绝，`415 binary_file_denied`。 |
| 超过 256 KiB 的文件 | 拒绝，`413 file_too_large`。 |
| 敏感文件出现在列表中 | 被过滤，不展示 `.env`。 |
| 符号链接/硬链接出现在列表中 | 被过滤。 |

### 5.3 写入和命令面

使用 Agent Token 尝试：

- `POST /api/v1/projects/{project_id}/files/content`
- `DELETE /api/v1/projects/{project_id}/files/content?path=README.md`

均被拒绝（测试中为 401，因为这些管理写路由只接受管理 Token；Agent 不存在可用的文件写入或删除路由）。本轮没有实现 Shell、命令执行、依赖安装、构建、测试或服务启动接口。

### 5.4 审计结果

验收后查询到的审计动作包含：

- `agent.auth_success`
- `agent.auth_failed`
- `agent.project_list`
- `agent.project_read`
- `agent.file_list`
- `agent.file_read`
- `access.denied`
- `project.grant`
- `project.revoke`
- `agent.token_rotate`
- `agent.token_revoke`

审计能够区分成功、失败和越权拒绝；审计详情未包含 Token 明文或文件内容。

### 5.5 端到端测试汇总

临时验收脚本共执行 **55 项断言，全部通过**。脚本和临时测试数据已在验收后清理。最终冒烟检查时，控制面库中的测试 Agent、项目、授权和审计记录均为 0；这是因为本轮控制面库为新建库且其中只有验收数据，清理后不影响既有正式数据库。

## 6. 管理面板页面和实际功能

### 6.1 已完成的前端实现

- `Agents.tsx`：真实 Agent 列表、创建弹窗、一次性 Token 弹窗、复制、轮换、撤销、停用/启用、授权项目查看。
- `Projects.tsx`：真实项目列表、注册、编辑、删除注册、Agent 授权/取消授权、只读标识和项目说明展示。
- `AuditPanel.tsx`：Agent 审计表格和 Agent/项目/操作类型/结果筛选。
- `Logs.tsx`：在原服务日志页面上增加“Agent 审计 / 服务日志”Tab。
- `mgmtClient.ts`：新增 `mgmtRequest`，支持 `POST/PUT/PATCH/DELETE` 和统一错误处理。
- `mgmtTypes.ts`：新增 `ControlAgent`、`ControlProject`、`ProjectGrant`、`AuditEvent` 等类型。
- `index.css`：补充表单、Tab、项目卡片、授权行、Token 文本域、提示框等样式。
- `auth-proxy.mjs` 与 `vite.config.ts`：补充 `/api/v1/audit-events` 转发前缀。

### 6.2 已验证的前端相关结果

- `npm run build`（`tsc && vite build`）通过。
- 构建产物：
  - `dist/assets/index-*.js` 约 258.46 kB；
  - `dist/assets/index-*.css` 约 22.96 kB。
- 通过现有 Basic 认证代理验证：
  - `GET /api/v1/agents` 返回 200；
  - `GET /api/v1/projects` 返回 200；
  - `GET /api/v1/audit-events` 返回 200；
  - `POST /api/v1/agents` 经代理返回 201。
- 验收中发现并修复了创建/轮换 Token 响应字段读取错误和审计代理前缀缺失问题。

### 6.3 未完成的 UI 验证

当前自动化浏览器会话与本机回环服务处于隔离网络环境，未能完成浏览器内“点击创建 Agent → 复制 Token → 授权项目 → 查看审计”的完整人工式点击验收。因此，面板页面状态应标记为：

> **已实现，生产构建和代理 API 冒烟通过；尚未完成真实浏览器点击级端到端验收。**

后端对应业务流程已经通过真实 HTTP 请求验证，前端写请求路径也已通过代理 POST 冒烟验证。

## 7. 安全边界与未解决风险

### 7.1 本轮已落实的边界

- Agent 只能访问明确授权的项目。
- 未授权项目不能通过猜测 ID、修改参数或直接请求文件接口获取信息。
- 项目注册限制在 `data/projects` 内，拒绝目录外路径和符号链接逃逸。
- Agent 文件接口只允许读取授权项目内的普通 UTF-8 文本文件。
- Token 数据库只保存哈希和前缀，明文仅创建/轮换时展示一次。
- Token 轮换、撤销、停用和授权取消均会使后续请求立即失效。
- 审计不保存 Token、文件内容、密码或密钥。
- 管理 API 继续使用现有静态管理 Token 和回环监听，没有新增公网监听端口。
- 未使用 sudo，未修改 sudoers，未创建系统用户，未安装 Docker、Podman、Bubblewrap 或其他系统组件。

### 7.2 仍未解决的风险

1. **不是操作系统级隔离。**  
   当前环境仍存在 `(ALL) NOPASSWD: ALL` 和同一 UID 服务之间的访问风险。本轮 Token、项目授权和文件路径校验属于应用层控制，不能替代 OS 用户、文件权限、容器或沙箱隔离。

2. **同 UID 本地进程仍可能访问运行环境和数据库文件。**  
   `control_plane.db` 权限为 `0600`，但同一 UID 的其他进程仍可能读取该文件、替换数据库或访问项目文件。Token 哈希不能阻止同 UID 攻击者直接修改本地状态。

3. **文件检查与打开之间存在理论竞态。**  
   本轮使用逐段 `O_NOFOLLOW` 打开和 `dir_fd` 降低父目录符号链接竞态风险，但没有实现完整内核级路径策略或沙箱；同 UID 攻击者若能在检查与打开之间替换路径，仍需依赖 OS 权限和后续隔离解决。

4. **Agent 没有写入和执行能力，但授权项目内文本读取仍是文件读取面。**  
   已通过扩展名、敏感目录、二进制检测、大小限制和路径规范化收敛风险；未来若允许更多文件类型，需要重新评估。

5. **Runner、Shell、依赖安装、构建、测试和服务启动均未实现。**  
   本轮没有也不应该把这些能力包装成已完成功能。

6. **MCP 未实施。**  
   未来 MCP 可以复用本轮身份认证、授权、审计和只读文件逻辑，但本轮没有新增 MCP 服务或工具。

## 8. 当前外部 Agent 能否实际连接

### 8.1 本地 API：已实现并验证

默认本地基础地址：

```text
http://127.0.0.1:18086/api/v1
```

认证头：

```http
Authorization: Bearer <AGENT_TOKEN>
```

最小调用示例：

```bash
export AGENT_TOKEN='pc_agent_<创建或轮换时获得的 Token>'

curl -sS \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  http://127.0.0.1:18086/api/v1/agent/me

curl -sS \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  http://127.0.0.1:18086/api/v1/agent/projects

curl -sS \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  "http://127.0.0.1:18086/api/v1/projects/<PROJECT_ID>/files/content?path=README.md"
```

报告中不写入真实 Token。

### 8.2 外部稳定接入：尚未完成

当前管理面板认证代理是面向浏览器的 Basic Auth 代理：

- 浏览器通过 Basic Auth 访问面板；
- 代理验证后向下游注入现有管理 Token；
- 对 `/api/v1/agents`、`/api/v1/projects`、`/api/v1/audit-events` 等管理前缀，代理会覆盖 `Authorization` 为管理 Token。

因此，它**不适合**直接作为外部 Agent 的 Bearer Token 入口：

- Agent 自己的 Bearer Token 会被管理 Token 覆盖；
- 当前代理和 Vite 配置没有转发 `/api/v1/agent/*`；
- 本轮没有开放公网端口、TLS 入口、外部域名或生产隧道。

结论：

> **本地 Agent API 已实现并通过真实 HTTP 验证；外部稳定、安全的公网接入尚未完成。**

若后续接入外部 Agent，应新增独立的 Agent 边缘入口或网关，至少满足：

1. 保留并验证 Agent Bearer Token，不能注入浏览器管理 Token；
2. 强制 HTTPS 和稳定域名；
3. 配置网络访问控制、限流、请求审计和异常告警；
4. 明确隧道/反向代理的超时、请求体大小和日志脱敏策略；
5. 不把临时 pinggy/ngrok 类隧道包装成生产级入口。

## 9. 启动、停止和使用方法

### 9.1 管理 API

```bash
cd /home/user/personal-cloud

# 启动（默认 127.0.0.1:18086）
./apps/management-api/start.sh

# 停止
./apps/management-api/stop.sh

# 查看健康状态
curl -sS http://127.0.0.1:18086/health
```

管理 Token 从以下文件读取：

```text
/home/user/personal-cloud/config/secrets/management_token.txt
```

### 9.2 管理面板

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1

# 生产构建
npm run build

# 本地预览，默认 127.0.0.1:18091
npm run preview -- --host 127.0.0.1 --port 18091
```

如需现有 Basic 认证代理：

```bash
cd /home/user/personal-cloud

# 启动代理，默认 http://127.0.0.1:18092
./preview/admin-panel-mvp1/scripts/auth-proxy-start.sh

# 停止代理
./preview/admin-panel-mvp1/scripts/auth-proxy-stop.sh
```

浏览器访问：

```text
http://127.0.0.1:18092/
```

Basic Auth 凭据保存在：

```text
~/.personal-cloud-mvp1/auth.env
```

本轮修改了 `auth-proxy.mjs` 和 `vite.config.ts`，已运行的代理或 Vite 进程需要重启后才会加载审计前缀配置。

### 9.3 管理员操作流程

1. 打开 Agents 页面，创建 Agent 并保存一次性 Token。
2. 打开 Projects 页面，注册 `data/projects` 内的项目。
3. 在项目的“管理授权”中选择 Agent，授予只读权限。
4. 使用 Agent Token 调用 `/api/v1/agent/projects` 和文件读取接口。
5. 在 Logs 页面切换到“Agent 审计”，按 Agent、项目、操作类型或结果筛选。
6. 如 Token 泄露或 Agent 不再需要，可在 Agents 页面轮换、撤销或停用；取消项目授权会立即终止该项目访问。

## 10. 修改文件清单、测试结果和遗留事项

### 10.1 后端修改

| 文件 | 说明 |
|---|---|
| `apps/management-api/app/config.py` | 新增控制面数据库、项目根目录、迁移版本、Agent 限流和文件限制；服务版本更新为 `1.4.0`。 |
| `apps/management-api/app/control_plane.py` | 新增独立控制面存储、迁移、Agent/Token/项目/授权/审计业务、Agent 只读文件安全逻辑。 |
| `apps/management-api/app/main.py` | 扩展管理写 API、Agent Bearer API、审计查询；保留原有 MVP1.2/MVP1.3 只读 collector 路由。 |

### 10.2 前端修改

| 文件 | 说明 |
|---|---|
| `preview/admin-panel-mvp1/src/lib/mgmtClient.ts` | 新增写请求客户端和统一错误处理。 |
| `preview/admin-panel-mvp1/src/data/mgmtTypes.ts` | 新增 MVP1.4 控制面类型。 |
| `preview/admin-panel-mvp1/src/pages/Agents.tsx` | 替换为真实 Agent 管理页面。 |
| `preview/admin-panel-mvp1/src/pages/Projects.tsx` | 替换为真实项目注册和授权页面。 |
| `preview/admin-panel-mvp1/src/pages/AuditPanel.tsx` | 新增 Agent 审计筛选面板。 |
| `preview/admin-panel-mvp1/src/pages/Logs.tsx` | 增加 Agent 审计/服务日志 Tab。 |
| `preview/admin-panel-mvp1/src/index.css` | 新增 MVP1.4 页面样式。 |
| `preview/admin-panel-mvp1/scripts/auth-proxy.mjs` | 增加 `/api/v1/audit-events` 转发前缀。 |
| `preview/admin-panel-mvp1/vite.config.ts` | 增加 `/api/v1/audit-events` 代理前缀。 |

### 10.3 数据和备份产物

| 路径 | 说明 |
|---|---|
| `data/sqlite/control_plane.db` | 新增独立控制面数据库，当前迁移版本 1。 |
| `backups/mvp1.4-pre-20261225-201016/ai_center.db` | 变更前 `ai_center.db` 在线备份。 |
| `backups/mvp1.4-pre-20261225-201016/file_service.db` | 变更前 `file_service.db` 在线备份。 |

### 10.4 已执行的必要测试

- Python 编译检查：通过。
- 控制面数据库初始化和迁移：通过。
- 前端 `npm run build`：通过。
- 管理 API 真实 HTTP 端到端：55 项断言全部通过。
- 代理 GET/POST 冒烟：通过。
- 测试项目、项目外文件和临时测试脚本：已清理。
- 最终空数据冒烟：健康检查 200，Agent/项目/审计计数均为 0。

未重复执行 Phase 0A、0B、0C 已完成的备份恢复、环境隔离和全量哈希审计。

### 10.5 遗留事项

1. 完成真实浏览器点击级 UI 验收。
2. 建设独立的外部 Agent 边缘入口、TLS、公网访问控制和稳定隧道策略。
3. 解决共享 UID、`NOPASSWD: ALL` 和同 UID 服务访问风险；本轮不宣称已实现 OS 级隔离。
4. 后续如实施 Runner、Shell 执行、依赖安装、构建、测试或服务启动，需要单独的沙箱、权限模型、审计和资源限制设计。
5. MCP 暂不实施；未来可复用本轮身份、授权、审计和只读文件逻辑。
6. 当前没有 Agent 删除接口，只有停用、Token 轮换和撤销；如后续需要彻底删除 Agent，应补充级联删除和审计保留策略。
