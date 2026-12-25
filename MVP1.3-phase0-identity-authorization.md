# MVP1.3 Phase 0 身份、权限与 Agent 能力令牌设计

- 报告时间：2026-12-25（Asia/Shanghai）
- 本轮状态：**仅完成设计**。未实施认证系统、未创建用户/角色/Token、未修改数据库或业务代码。
- 适用范围：file-service、management-api/BFF、AI Center、未来 Agent 运行时，以及浏览器管理面板。

---

## 1. 本轮必须回答的五个问题

### 1.1 file-service 如何验证 scope、project_id 和操作权限？

当前 file-service **不能验证**这些维度。现有 `security.require_auth()` 只验证调用者是否持有共享 Bearer Token；路由拿到 `file_id`、`folder_id` 后直接操作，没有用户、项目、角色、动作或对象归属判断。

未来必须在服务端按以下顺序强制校验：

1. **认证**：验证凭证签名、有效期、签发方、客户端状态和 Token 版本。
2. **主体解析**：确定 actor 是用户、management-api、AI Center 还是 Agent。
3. **scope 校验**：凭证是否包含 `files:read`、`files:write`、`project_files:read`、`project_files:write` 等范围。
4. **project_id 校验**：请求中的项目、对象所属项目和凭证授权项目必须一致。
5. **动作校验**：该主体是否允许执行 `list/read/create/update/delete/rename/move/download/archive` 等动作。
6. **对象归属校验**：根据 `file_id` 或 `folder_id` 查询元数据，确认其 `scope`、`project_id`、owner 和路径前缀。
7. **路径与资源限制校验**：规范化路径、拒绝逃逸和特殊文件，检查配额、大小、速率和审批要求。
8. **审计**：成功和失败都记录 actor、项目、动作、对象、结果和错误码。

任何一步失败都必须拒绝，不能由前端隐藏按钮、Prompt 声明或请求头中的 `X-Project-Id` 单独决定授权。

### 1.2 Agent 能力令牌应如何设计？

Agent 不应使用管理面板超级 Token 或长期 file-service Token。应使用**短期、可撤销、按项目和路径限制、带动作白名单的能力令牌**。

令牌至少包含：

- `iss`：签发服务，例如 AI Center 或 file-service 授权模块。
- `sub/agent_id`：Agent 实例或运行任务 ID。
- `client_id`：Agent 客户端或运行时标识。
- `project_id`：唯一授权项目。
- `scope`：例如 `project_files:read`、`project_files:write`、`project_files:delete`。
- `actions`：允许的动作白名单。
- `path_prefix`：允许访问的项目内相对路径前缀。
- `resource_constraints`：单文件大小、总配额、并发、速率和允许的文件类型。
- `exp`：短过期时间，建议写入类令牌以分钟级有效期为默认。
- `jti`：令牌唯一 ID，服务端保存哈希和撤销状态。
- `token_version` 或 `grant_version`：用于批量撤销和权限变更后使旧令牌失效。
- `approval_id`：高风险操作对应的人工审批记录。
- `on_behalf_of`：若 Agent 代表用户操作，记录最终用户和委托链。

令牌可以是签名 JWT，也可以是不透明随机串加服务端会话记录。无论采用哪种形式，**数据库和日志中只保存令牌哈希或 `jti`，不保存明文**。

### 1.3 如何防止对象 ID 被替换后访问其他用户或项目的文件？

核心原则：**`file_id` 只能作为查找键，不能作为授权依据。**

服务端必须：

1. 用 `file_id` 查询元数据，而不是直接拼接物理路径。
2. 从元数据取得 `scope`、`project_id`、owner、`rel_path` 和状态。
3. 将对象归属与令牌中的 `project_id`、scope、路径前缀和动作权限比较。
4. 对下载、删除、重命名、移动等所有对象级操作执行同一套 PDP（策略决策点）校验。
5. 对项目路径做规范化和根目录包含校验，拒绝 `..`、绝对路径、符号链接和硬链接逃逸。
6. 拒绝跨项目访问，即使攻击者猜测或替换了 UUID。
7. 下载 URL 若使用签名，必须绑定 `file_id`、actor、过期时间和权限范围，不能只凭 URL 中的文件 ID 放行。
8. 自动化测试必须覆盖“项目 A 的有效 Agent Token 访问项目 B 的 file_id”这一 IDOR 场景。

UUID 不可猜测只能提高攻击成本，不能替代对象级授权。

### 1.4 如何撤销泄露的 Agent Token？

撤销必须是服务端可验证的状态变更，不能只依赖令牌过期。

建议同时提供：

- **单令牌撤销**：按 `jti` 撤销，记录撤销人、原因和时间。
- **Agent 级撤销**：禁用 Agent 及其所有未过期令牌。
- **项目级紧急停止**：撤销某项目下全部 Agent 能力。
- **授权版本递增**：权限变更或泄露后递增 `grant_version`/`token_version`，使旧令牌失效。
- **刷新令牌家族撤销**：泄露后同时撤销访问令牌、刷新令牌和派生会话。
- **运行中请求处理**：新请求立即拒绝；正在进行的上传、下载或写入应在安全检查点中止，已打开文件句柄按策略关闭。
- **事件响应**：记录泄露、撤销、受影响项目、对象和操作时间线；必要时轮换服务间凭证和签名密钥。

令牌过期只限制窗口，不能替代主动撤销。

### 1.5 如何避免审计日志记录敏感凭证？

采用“结构化字段白名单 + 递归脱敏 + 落库前校验”：

- 不记录完整 `Authorization`、Cookie、Token、密码、私钥、连接串或环境变量。
- 审计表只保存 `token_jti`、`token_hash`、`client_id`、`agent_id` 等非秘密标识。
- 对嵌套 JSON、数组、表单和错误消息递归脱敏，不能只处理顶层字典。
- 敏感字段使用 `[REDACTED]`，需要关联时保存 SHA-256 哈希或短摘要。
- 日志、审计、API 响应和错误堆栈使用同一套脱敏规则。
- 审计写入前限制字段长度、数组长度和嵌套深度，防止超大对象或凭证形态泄漏。
- 审计存储应与业务事务解耦或使用 append-only/outbox 机制，避免失败操作完全无记录。

---

## 2. 身份模型

## 2.1 主体分类

| 主体 | 示例 | 凭证形态 | 信任边界 |
|---|---|---|---|
| 人类用户 | 管理面板登录用户 | 未来会话凭证或短期访问令牌 | 可按用户、项目成员和角色授权 |
| 管理面板/BFF | management-api | 服务间客户端凭证 + 用户会话透传 | 浏览器不持有 file-service Token |
| file-service | 文件存储与元数据服务 | 内部服务凭证 | 只接受经过 BFF 或授权模块签发的请求 |
| AI Center | Agent 编排和元数据服务 | 内部服务凭证 | 可发起受控文件操作，但不获得整机权限 |
| Agent 运行时 | 编码 Agent、工具执行器 | 短期项目能力令牌 | 仅能访问授权项目、动作和路径 |
| 匿名调用方 | 健康检查 | 无凭证 | 仅允许 `/health` 等公开端点 |

必须区分：

- **认证身份**：请求者是谁。
- **委托身份**：请求代表哪个最终用户。
- **资源归属**：文件属于哪个用户、项目和 scope。
- **操作身份**：实际执行写入、删除或审批的主体。

Agent 不能通过 Prompt、工具返回或请求体中的自报字段声明身份；身份只能来自服务端验证后的凭证和会话。

## 2.2 当前身份缺口

- file-service 只有共享 Bearer Token，没有 actor。
- `ai_center.db` 已有 `agents`、`agent_permissions`、`agent_runs`、`run_steps` 等表结构，但当前均为 0 行；不能视为身份系统已实现。
- management-api 当前主要是只读服务，尚未形成浏览器会话到 file-service 的完整委托链。
- 现有 Token 文件权限为 `0600`，但同 UID 进程仍可读取；这只是文件权限，不是服务间身份隔离。

---

## 3. 权限模型

## 3.1 三层授权

### 第一层：认证与客户端身份

服务端验证：

- 凭证是否存在、签名是否有效、是否过期。
- 客户端是否启用、是否被撤销。
- 请求来源是否符合允许的网络边界。
- 令牌是否绑定当前客户端、Agent、项目和请求上下文。

### 第二层：粗粒度 scope 与角色

建议 scope 示例：

| scope | 含义 |
|---|---|
| `health:read` | 健康检查 |
| `files:read` | 读取普通上传文件和元数据 |
| `files:write` | 上传、创建、更新文件 |
| `files:delete` | 删除或移入回收站 |
| `files:admin` | 配额、审计、回收站清理和管理操作 |
| `project_files:read` | 读取授权项目文件 |
| `project_files:write` | 在授权项目内写入 |
| `project_files:delete` | 删除项目文件 |
| `agent:invoke` | 调用 Agent 或工具执行接口 |
| `audit:read` | 读取审计事件 |

角色不直接等于全部权限，应采用“角色模板 + 项目成员关系 + 资源归属 + 动作约束”的组合。

### 第三层：对象级和路径级授权

即使主体拥有 `project_files:write`，也必须满足：

- 目标 `project_id` 在令牌授权范围内。
- 目标路径位于 `path_prefix` 内。
- 文件状态允许该动作，例如未删除、未锁定、未归档。
- 目标文件的 owner 或项目成员关系允许操作。
- 高风险动作有有效审批或满足额外策略。

## 3.2 动作矩阵（设计建议）

| 动作 | 管理面板用户 | management-api/BFF | AI Center | Agent 能力令牌 |
|---|---|---|---|---|
| `health` | 允许 | 允许 | 允许 | 允许 |
| `list/read` | 按项目成员关系 | 允许并透传用户身份 | 按任务授权 | 仅授权路径前缀 |
| `upload/create` | 按项目策略 | 允许 | 按任务授权 | 仅 `write` 且受配额限制 |
| `update/rename/move` | 按资源归属和项目策略 | 允许 | 按任务授权 | 默认限制；覆盖和移动需额外策略 |
| `download` | 按读取权限 | 允许流式代理 | 按任务授权 | 仅授权文件 |
| `delete` | 按删除策略和回收站规则 | 允许 | 高风险，需审批 | 默认拒绝或仅允许受限删除 |
| `recursive_delete` | 需二次确认和高权限 | 不允许自动透传 | 需审批 | 禁止 |
| `audit:read` | 管理员 | 允许 | 按服务权限 | 禁止 |
| `secret:read` | 禁止通过文件 API 读取 | 禁止 | 禁止 | 禁止 |

该矩阵是设计基线，不是当前已实现行为。

## 3.3 授权决策伪代码

```text
def authorize(request, token, resource):
    if token is None or not verify_token(token):
        return deny("unauthenticated")

    if token.revoked or token.expired or token.grant_version != current_version:
        return deny("credential_invalid")

    if request.action not in token.actions:
        return deny("action_not_allowed")

    if request.scope not in token.scopes:
        return deny("scope_not_allowed")

    if resource.project_id != token.project_id:
        return deny("project_mismatch")

    if not path_is_within(request.relative_path, token.path_prefix):
        return deny("path_out_of_scope")

    if not actor_can_access_resource(token.actor, resource, request.action):
        return deny("object_ownership_denied")

    if request.action in HIGH_RISK_ACTIONS and not valid_approval(request.approval_id):
        return deny("approval_required")

    if quota_or_rate_limited(token, request):
        return deny("limit_exceeded")

    return allow()
```

实际实现应把该逻辑放在服务端统一授权模块中，而不是散落在每个路由里。

---

## 4. 服务间认证

## 4.1 当前问题

当前 file-service 使用单一共享 Bearer Token：

- 不区分 management-api、AI Center 和 Agent。
- 无法按调用方撤销。
- 无法携带最终用户、项目和委托关系。
- Token 一旦泄露，所有 file-service 接口均受影响。
- 回环绑定不是认证或隔离机制。

## 4.2 目标链路

```text
浏览器
  │ 会话/短期用户凭证
  ▼
management-api / BFF
  │ 1. 验证用户身份和项目权限
  │ 2. 生成内部请求上下文
  │ 3. 使用服务客户端凭证调用 file-service
  ▼
file-service
  │ 1. 验证服务客户端凭证
  │ 2. 验证 on-behalf-of 用户和项目授权
  │ 3. 执行对象级、路径级、配额和审计检查
  ▼
SQLite / 文件存储
```

Agent 不直接使用 management-api 的服务 Token：

```text
Agent Runtime
  │ 短期 project capability token
  ▼
project-file API / file-service 授权层
  │ 校验 agent_id、project_id、path_prefix、actions、limits
  ▼
受控文件操作
```

## 4.3 服务凭证设计

- 每个内部服务使用独立 `client_id` 和密钥，例如 `mgmt-bff`、`ai-center`、`file-service`。
- 优先使用短期签名 JWT、mTLS 或经评审的内部凭证交换机制；当前环境是否支持 mTLS 需另行验证。
- 内部令牌可包含 `client_id`、`scope`、`on_behalf_of`、`request_id`、`exp` 和 `jti`。
- file-service 不应信任浏览器直接传入的 `X-User-Id`、`X-Project-Id`；这些头只能由已认证的 BFF 在服务端覆盖和签名。
- 服务凭证应可单独轮换和撤销；不能把所有服务共用一个长期 Token 作为目标状态。
- 若短期无法完成完整服务间认证，至少应先实现独立 Token、调用方审计、最小权限和撤销表；但这只是过渡补偿，不能宣称完成零信任服务认证。

---

## 5. Agent 能力令牌详细设计

## 5.1 签发条件

Agent 能力令牌只能在以下条件满足后签发：

1. Agent 已注册并处于启用状态。
2. 项目存在且 Agent 被授予访问权限。
3. 已明确允许的动作、路径前缀、配额、速率和有效期。
4. 高风险动作策略已配置，例如删除、覆盖、批量操作和依赖安装。
5. 审计和撤销机制可用。
6. 若代表用户操作，存在有效委托或审批记录。

签发流程：

1. AI Center 或授权服务验证 Agent 身份和项目授权。
2. 生成短期令牌和唯一 `jti`。
3. 数据库保存 `jti` 哈希、Agent、项目、权限快照、过期时间和签发原因。
4. 向 Agent 运行时返回一次明文令牌；服务端不保存可还原明文。
5. 签发、续期、撤销和使用均写入审计。

## 5.2 权限约束

| 约束 | 建议默认值 | 说明 |
|---|---:|---|
| 有效期 | 15–60 分钟 | 写入令牌应更短；续期需重新验证 |
| 项目范围 | 单个 `project_id` | 不允许一个令牌跨项目 |
| 路径范围 | 项目内指定前缀 | 拒绝逃逸和越权目录 |
| 动作 | 白名单 | 默认只给 `list/read/write`；删除需单独审批 |
| 单文件大小 | 沿用或更严格限制 | 当前普通上传为 50 MiB |
| 项目总配额 | 单独配置 | 不能默认使用普通上传 1 GiB |
| 并发/速率 | 按 Agent 和项目限制 | 防止批量写入耗尽磁盘或 API |
| 网络范围 | 仅受控 file API | 不授予 shell、任意路径或 secrets 读取 |
| 刷新 | 独立刷新令牌或重新审批 | 刷新令牌也可撤销和轮换 |

## 5.3 子 Agent 委托

子 Agent 权限必须取交集，不能继承并扩大父 Agent 权限：

```text
子 Agent 权限 = 父 Agent 授权集合 ∩ 子 Agent 自身授权集合
```

- 动作、路径、配额、速率和有效期取更严格者。
- 子 Agent 不能申请父 Agent 未持有的权限。
- 委托链写入审计，包含父 Agent、子 Agent、任务 ID 和权限快照。

## 5.4 令牌存储

服务端表建议包含：

```text
agent_capability_tokens
- token_jti_hash
- agent_id
- project_id
- scope
- actions
- path_prefix
- expires_at
- revoked_at
- revoked_by
- revoke_reason
- grant_version
- created_at
- last_used_at
```

不保存明文 Token。若使用 JWT，服务端仍需维护撤销状态和 `grant_version`，因为无状态 JWT 本身不能立即撤销。

---

## 6. 对象 ID 替换与越权访问防护

## 6.1 攻击场景

- 攻击者持有项目 A 的有效 Agent Token，但把请求中的 `file_id` 替换为项目 B 的文件 ID。
- 管理面板用户修改请求中的 `project_id` 或 `folder_id`，尝试访问其他项目。
- 下载接口只检查文件是否存在，不检查文件归属。
- 上传时指定其他项目的 `folder_id`，把文件写入他人目录。
- 通过 `../`、符号链接或硬链接让物理路径指向授权根之外。

## 6.2 强制规则

1. **先查元数据，再做授权。**
2. **对象归属与令牌项目一致。**
3. **文件夹和文件都要校验项目与路径前缀。**
4. **移动、重命名、删除同样校验源对象和目标父对象。**
5. **目标文件夹必须属于同一项目和 scope。**
6. **路径规范化后必须仍在授权根内。**
7. **拒绝符号链接、硬链接逃逸、设备文件、FIFO 和 Socket。**
8. **下载响应不暴露服务器绝对路径。**
9. **签名 URL 或临时下载凭证必须绑定对象和 actor。**
10. **所有越权尝试记录为安全事件，即使请求未成功。**

## 6.3 测试用例

| 用例 | 预期 |
|---|---|
| 项目 A Token 访问项目 B `file_id` | 403/404，拒绝并审计 |
| 项目 A Token 上传到项目 B `folder_id` | 403，不创建文件 |
| 路径参数包含 `../` | 400/403，不访问根外文件 |
| 上传目录出现符号链接 | 拒绝并记录安全事件 |
| 硬链接指向根外 inode | 拒绝或隔离，不返回内容 |
| Agent 请求删除未授权文件 | 拒绝；高风险删除进入审批或禁止 |
| 过期、撤销或版本不匹配令牌 | 401，拒绝并记录原因码 |
| 普通用户请求管理审计接口 | 403 |

---

## 7. 令牌撤销与泄露响应

## 7.1 撤销层级

| 层级 | 动作 | 生效范围 |
|---|---|---|
| 单令牌 | 按 `jti` 撤销 | 单个访问令牌 |
| Agent 令牌家族 | 撤销 access/refresh/bootstrap | 某 Agent 的全部凭证 |
| 项目紧急停止 | 撤销项目内全部 Agent 授权 | 某项目所有 Agent |
| 服务凭证轮换 | 轮换 client secret 或签名密钥 | 某服务或全部内部调用 |
| 用户会话撤销 | 禁用会话和刷新令牌 | 某人类用户 |

## 7.2 撤销检查

每个受保护请求至少检查：

- 令牌是否过期。
- `jti` 是否在撤销表中。
- Agent 是否启用。
- 项目是否启用。
- `grant_version` 是否与当前版本一致。
- 权限快照是否仍包含请求动作和路径。

为避免每次请求都做重查询，可使用短 TTL 缓存，但撤销操作必须能在秒级或策略要求时间内使缓存失效；不能把缓存当作唯一撤销机制。

## 7.3 泄露后的处置顺序

1. 撤销泄露令牌及其刷新家族。
2. 禁用相关 Agent 或项目写入权限。
3. 轮换 Agent bootstrap secret、服务间凭证和必要的签名密钥。
4. 审计泄露时间前后的异常下载、上传、删除、批量操作和跨项目访问。
5. 对可能被访问的对象生成清单，必要时轮换签名下载 URL。
6. 通知项目负责人和安全负责人。
7. 修复签发、存储、日志脱敏和权限校验缺口。
8. 复盘后再恢复 Agent 接入；未完成整改前不得重新发放宽权限令牌。

---

## 8. 审计设计

## 8.1 审计事件字段

建议新增结构化 `audit_events` 或等价审计存储，保留旧 `audit_logs` 作为历史数据：

```text
event_id
created_at
request_id
session_id
actor_type
actor_id
client_id
agent_id
on_behalf_of_user_id
project_id
scope
action
object_type
object_id
object_path_hash
result
error_code
http_status
bytes_in
bytes_out
content_hash
approval_id
token_jti_hash
token_version
source_ip
user_agent
```

`object_path_hash` 可用于关联路径，避免在审计中保存不必要的完整敏感路径；若业务需要保存相对路径，应限制长度并排除查询参数、Token 和用户内容。

## 8.2 必须记录的事件

- 登录、登出、令牌签发、续期、撤销和轮换。
- 认证失败、授权失败、项目不匹配、路径越界和配额拒绝。
- 上传、下载、创建、更新、重命名、移动、删除、恢复和彻底删除。
- 文件夹创建、删除、递归删除和批量操作。
- Agent 调用、工具授权、审批通过/拒绝和高风险操作。
- 审计读取、配置变更、权限变更和服务凭证变更。
- 崩溃恢复、对账隔离、孤儿文件和缺失文件事件。

当前失败上传通常在写审计前抛出，未来应确保失败事件也能落审计；若审计系统不可用，敏感写操作应按 fail-closed 策略拒绝，普通健康检查可按降级策略处理。

## 8.3 脱敏规则

- 结构化字段白名单优先，不依赖正则黑名单。
- 递归处理 dict、list 和嵌套对象。
- 以下键名统一替换：`authorization`、`bearer`、`token`、`access_token`、`refresh_token`、`secret`、`password`、`passwd`、`cookie`、`api_key`、`private_key`、`connection_string`。
- 文本兜底正则只处理常见 Bearer 和键值凭证，不能作为唯一手段。
- 错误响应不返回内部路径、堆栈、SQL、Token 或数据库细节。
- 审计日志本身应限制访问，并定期备份；防止被同 UID 进程随意删除或篡改。当前同 UID 环境下不能宣称审计不可篡改，只能通过独立备份、权限收敛和后续 OS 隔离降低风险。

---

## 9. 与现有数据库的关系

### 9.1 `file_service.db`

当前 `audit_logs` 只有：

```text
audit_id, action, object_type, object_id, detail, result, created_at
```

未来可：

- 新增 `audit_events` 表，不破坏旧表；
- 为 `files`、`folders` 增加 `scope`、`project_id`、`owner_id`、`status`、`deleted_at`、`version` 等字段；
- 新增 `agent_capability_tokens`、`project_members`、`upload_sessions`、`quota_reservations` 等表；
- 所有迁移使用版本化脚本，先在测试库验证并备份生产库。

### 9.2 `ai_center.db`

已有 `agents`、`agent_permissions`、`agent_runs`、`run_steps`、`audit_logs` 等表，但当前为空。实施前必须核对真实列结构和迁移版本，不能仅凭本设计假设字段已经存在。

---

## 10. 验收标准

身份与权限系统达到可指导开发的状态，至少应满足：

1. 每个受保护请求都能确定 actor、client、scope、project 和动作。
2. 跨项目 `file_id`、`folder_id` 和路径替换均被拒绝并审计。
3. Agent 只能使用短期、可撤销、项目级、路径受限的能力令牌。
4. 令牌撤销后，新请求和刷新请求立即或在约定短时间内失效。
5. 管理面板浏览器不持有 file-service 长期 Token。
6. 所有成功和失败的文件操作都有结构化审计事件。
7. 审计、日志和 API 响应中不出现明文凭证。
8. 高风险删除、批量操作和 Agent 写入有审批、速率和配额控制。
9. 自动化测试覆盖 IDOR、跨项目、令牌过期、撤销、路径逃逸和权限提升。
10. 明确记录：应用层授权不是操作系统隔离；同 UID 和 sudo 风险仍需独立账号、权限收敛或沙箱方案处理。

---

## 11. 本轮结论

- 当前系统**尚未实现** scope、project_id、对象级授权、Agent 能力令牌、撤销机制和完整审计。
- 本报告给出的模型足以作为下一阶段开发和测试用例设计依据，但所有表结构、中间件、令牌签发和撤销逻辑均属于待实施内容。
- 在身份授权、对象级校验、审计脱敏和撤销机制完成并通过测试前，不应开放 Agent 对 `data/projects/` 的写入能力。
