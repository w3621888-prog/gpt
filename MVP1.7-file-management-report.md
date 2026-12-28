# MVP1.7 文件管理与上传下载功能实施报告

- 报告时间：2026-12-28 11:39（Asia/Shanghai）
- 项目根目录：`/home/user/personal-cloud`
- 本轮范围：在现有 Personal Cloud 管理面板中实现可用的文件浏览、上传、下载、预览和基础文件管理；未重写已有服务，未重复 P0–MVP1.6 已完成能力。
- 结论：**核心功能已完成并通过自动化 HTTP 测试、前端生产构建和桌面真实浏览器验收。** 非空文件夹递归删除按安全边界暂不开放；真实手机验收未执行。

状态定义：

- **PASS**：已实现并有实际测试证据。
- **PARTIAL**：主路径可用，但存在明确边界、补偿策略或未覆盖项。
- **BLOCKED**：受现有架构或安全边界限制，本轮不能安全交付。
- **NOT TESTED**：代码或界面已存在，但本轮没有完成对应验收。

---

## 1. 本轮实际完成的功能

### 1.1 文件浏览 — PASS

- Files 页面支持在两个授权根之间切换：
  - `documents`：`/home/user/personal-cloud/data/documents`
  - `uploads`：`/home/user/personal-cloud/data/uploads/files`
- 列表显示文件名、类型、大小、修改时间；文件夹优先展示并可进入。
- 支持面包屑、返回上级、根目录快捷入口和手动刷新。
- 空目录显示明确空状态，不展示服务器绝对路径。
- 前端不能传入任意服务器绝对路径；根目录由服务端白名单决定。
- `documents` 根中的外部文件通过只读对账纳入元数据；遇到符号链接逃逸项不会列入。

### 1.2 文件上传 — PASS

- 支持桌面和移动浏览器常见文件选择控件，支持单文件和多文件选择。
- 每个上传项独立显示文件名、大小、进度、成功/失败状态和错误信息。
- 上传成功后自动刷新当前目录和配额。
- 支持中文文件名；浏览器 multipart 原始 UTF-8 文件名和 `filename*=UTF-8''...` 均有处理。
- 客户端提供的文件名只用于展示；物理存储名使用服务端生成的 UUID 文件名，避免路径注入。
- 服务端流式解析 multipart、逐块写临时文件并统计字节，不只依赖前端限制。
- 保留既有上限：
  - 单文件：`50 MiB`
  - 逻辑配额：`1 GiB`
- 临时文件位于各授权根的 `.tmp/<upload_id>.part`，权限为 `0600`；上传异常、连接中断和启动清理均会处理临时文件与预留记录。
- 并发配额通过 SQLite `BEGIN IMMEDIATE` 事务和 `upload_reservations` 预留表串行化检查。
- 已处理两类一致性异常：
  - 数据库提交成功但物理移动失败：删除元数据记录、清理临时文件并记录失败审计。
  - 文件写入或数据库提交失败：回滚事务并删除当前临时文件/预留记录。

### 1.3 文件下载 — PASS

- 下载统一经过“文件 ID → 数据库元数据 → 授权根内物理路径解析”。
- 中文和特殊字符文件名使用：
  - `Content-Disposition: attachment; filename*=UTF-8''...`
- 下载响应带：
  - `Cache-Control: no-store, no-cache, must-revalidate, private`
  - `Pragma: no-cache`
  - `X-Content-Type-Options: nosniff`
- 文件不存在、元数据非 ready、物理文件缺失、路径越界和权限不足均返回明确错误。
- 浏览器端通过 Blob 下载，`cache: 'no-store'`，不使用公共缓存。

### 1.4 文件夹与文件管理 — PARTIAL

已实现并验证：

- 新建文件夹。
- 进入文件夹、返回上级。
- 文件重命名。
- 文件移动到同根内其他文件夹或根目录。
- 删除文件。
- 删除空文件夹。
- 删除文件和文件夹均有二次确认。
- 操作成功后刷新列表、面包屑和配额。

明确未开放：

- **非空文件夹递归删除：BLOCKED（本轮安全策略下暂不开放）。**
  - 服务端检测到文件夹仍有子文件夹或文件时返回 `409 Conflict`。
  - 前端明确提示“仅支持删除空文件夹；非空文件夹递归删除本轮未开放，需先清空内容”，没有伪装成已支持。
  - 原因：递归删除需要同时保证文件、子文件夹、物理目录、外部对账文件和失败补偿的一致性；本轮不通过降低安全或一致性要求来宣称完成。

### 1.5 文件预览 — PASS

- 常见文本文件可在线预览，前端和服务端均有大小保护：
  - 文本预览上限 `1 MiB`。
- 图片可通过浏览器安全方式预览：
  - 图片预览上限 `10 MiB`。
- 非文本、非图片二进制文件不按文本解码，服务端返回 `415`，前端提示下载后查看。
- 预览与下载使用相同的文件 ID、授权根、路径边界和缓存策略。

### 1.6 前端交互 — PASS

- 在现有 `src/pages/Files.tsx` 内完成，没有另起管理界面。
- 沿用现有深色主题、布局、按钮、对话框和 Toast/确认组件。
- 移动端优先布局，操作按钮和触控区域适合手机宽度。
- 上传按钮固定可见；多文件逐项显示状态。
- 上传失败保留错误信息，不静默失败。
- 上传、移动、重命名、删除后刷新列表。
- Files 页面不使用 Mock 数据，也不导入 `src/data/mock.ts`。
- 未实现的递归删除没有显示为可用功能。

---

## 2. 修改和新增文件清单

项目目录不是 Git 仓库，无法通过 `git status` 可靠区分新增/修改。以下按本轮实际实施记录整理。

### 2.1 file-service 后端

| 文件 | 状态 | 本轮内容 |
|---|---:|---|
| `apps/file-service/app/config.py` | 修改 | 增加双授权根、预览上限、临时文件保留期；保留 50 MiB / 1 GiB 限制。 |
| `apps/file-service/app/database.py` | 修改 | 扩展到 schema v2；增加 `root_id`、`status`、`rel_path`、`upload_reservations`、迁移、配额、文件移动/改名和审计数据访问。 |
| `apps/file-service/app/roots.py` | 新增/重写 | 根白名单、安全文件名、MIME/文本/图片判断、路径 containment、符号链接检查和文件名编码。 |
| `apps/file-service/app/operations.py` | 新增/重写 | 目录对账、列目录、面包屑、文件夹树、建文件夹、删空文件夹、改名、移动、删除及失败补偿。 |
| `apps/file-service/app/uploads.py` | 新增/重写 | 流式 multipart 解析、服务端字节统计、配额预留、临时文件清理、启动残留清理和异常丢弃。 |
| `apps/file-service/app/routes/files.py` | 重写 | roots、list、upload、download、preview、PATCH、DELETE 路由和审计。 |
| `apps/file-service/app/routes/folders.py` | 重写 | root 感知的文件夹列表、全量文件夹树、创建文件夹、删除空文件夹。 |
| `apps/file-service/app/main.py` | 修改 | lifespan 中接入启动时临时上传清理。 |

### 2.2 management-api 后端

| 文件 | 状态 | 本轮内容 |
|---|---:|---|
| `apps/management-api/app/config.py` | 修改 | 增加 file-service Token 文件和 `FILE_SERVICE_URL` 配置。 |
| `apps/management-api/app/file_proxy.py` | 新增 | 服务端代理、管理认证后的 file-service Token 注入、上传流式转发、下载流式回传、响应头过滤和错误转换。 |
| `apps/management-api/app/main.py` | 修改 | GET 与写请求均在管理认证、限流后拦截 `/api/v1/files/managed/*`；旧 `/api/v1/files` collector 和 Agent 路由保持原有顺序与隔离。 |

### 2.3 管理面板前端

| 文件 | 状态 | 本轮内容 |
|---|---:|---|
| `preview/admin-panel-mvp1/src/pages/Files.tsx` | 重写 | 真实文件管理页：根切换、浏览、上传队列、预览、下载、改名、移动、删除确认、空状态、配额和状态徽标。 |
| `preview/admin-panel-mvp1/src/lib/fileManager.ts` | 新增 | 管理 API 客户端、XHR 上传进度、Blob 下载、文本/图片预览和统一错误处理。 |
| `preview/admin-panel-mvp1/src/pages/Files.css` | 新增/重写 | 移动端优先的文件行、上传队列、配额条、对话框和预览样式。 |
| `preview/admin-panel-mvp1/dist/` | 构建产物更新 | `npm run build` 成功后生成最新静态资源。 |

### 2.4 数据库、备份和报告

| 路径 | 变化 |
|---|---|
| `data/sqlite/file_service.db` | 从 schema v1  additive migration 到 schema v2。 |
| `data/sqlite/backups/file_service.db.pre-mvp17-20261228112227.db` | 迁移前备份，约 32 KiB，权限 `600`。 |
| `reports/MVP1.7-file-management-report.md` | 本报告，唯一 MVP1.7 报告。 |

本轮没有修改 P1–P5 正式业务数据库，没有修改平台 Caddy、Nginx、Supervisor、启动配置或其他平台服务；没有执行 Git commit/push。

---

## 3. 前后端实际接口及调用关系

### 3.1 调用链

当前本地预览入口由 Vite 服务端代理注入管理令牌；生产/现有部署入口仍由 management-api 完成管理认证。完整链路为：

```text
React Files 页面
  -> src/lib/fileManager.ts
  -> /api/v1/files/managed/*
  -> management-api file_proxy.py
       1. 校验管理面板认证和限流
       2. 服务端读取 file-service Token
       3. 转发到 127.0.0.1:18084
  -> file-service FastAPI 路由
       1. file-service Token 校验
       2. 根白名单、文件 ID、路径和符号链接校验
       3. SQLite 元数据 + 授权根内物理文件操作
```

浏览器和前端构建产物均不包含 file-service Token 或 management Token。已扫描 `dist/` 下 JS/CSS/HTML/JSON/sourcemap，未发现两个密钥明文。

### 3.2 前端到 management-api 到 file-service 映射

| 前端操作 | 浏览器请求 | management-api 转发 |
|---|---|---|
| 根列表/配额 | `GET /api/v1/files/managed/roots` | `GET /api/files/roots` |
| 当前目录 | `GET /api/v1/files/managed/files?root=&folder_id=` | `GET /api/files?root=&folder_id=` |
| 全量文件夹树 | `GET /api/v1/files/managed/folders/all?root=` | `GET /api/folders/all?root=` |
| 新建文件夹 | `POST /api/v1/files/managed/folders?root=` | `POST /api/folders?root=` |
| 上传文件 | `POST /api/v1/files/managed/files/upload?root=&folder_id=` | `POST /api/files/upload?root=&folder_id=` |
| 下载 | `GET /api/v1/files/managed/files/{id}/download` | `GET /api/files/{id}/download` |
| 预览 | `GET /api/v1/files/managed/files/{id}/preview` | `GET /api/files/{id}/preview` |
| 重命名/移动 | `PATCH /api/v1/files/managed/files/{id}` | `PATCH /api/files/{id}` |
| 删除文件 | `DELETE /api/v1/files/managed/files/{id}` | `DELETE /api/files/{id}` |
| 删除空文件夹 | `DELETE /api/v1/files/managed/folders/{id}` | `DELETE /api/folders/folder/{id}` |

### 3.3 保留的旧接口

- 旧只读 collector：`GET /api/v1/files` 仍返回 `200`，未被新管理代理拦截。
- Agent API 路由仍在 management-api 的独立 Agent 认证分支中；`/api/v1/files/managed/*` 位于管理认证和限流之后，不进入 Agent 文件路由。
- 本轮没有开放 Shell、任意命令执行或 Agent 任意写入能力。

---

## 4. 上传、下载和文件管理实现方式

### 4.1 上传

1. 前端使用 `XMLHttpRequest` 发送 `FormData`，获得真实上传进度。
2. management-api 以流式方式转发请求体，不在浏览器暴露 file-service Token。
3. file-service 使用 `python-multipart` 回调逐块解析：
   - 收到文件头后创建 `.tmp/<upload_id>.part`。
   - 服务端累计接收字节，超过 `50 MiB` 立即拒绝。
   - 文件名先经过 Unicode 规范化、控制字符/路径分隔符清理和长度限制；物理文件名使用 UUID。
4. 上传完成后执行最终配额检查、写入正式元数据、删除预留记录，再把临时文件移动到正式位置。
5. 成功后前端刷新列表；失败时保留逐项错误状态。

### 4.2 下载

1. 前端只提交文件 ID。
2. file-service 从 SQLite 读取 `root_id`、`rel_path` 和状态。
3. 路径解析拒绝绝对路径、`..`、空片段、URL 编码穿越和已存在符号链接。
4. 下载响应使用附件文件名和安全响应头。
5. 前端将响应保存为 Blob，并用中文显示名触发浏览器下载。

### 4.3 文件夹、重命名、移动和删除

- 文件夹使用 `root_id + parent_id + rel_path` 表达层级；`rel_path` 由服务端根据父文件夹生成，不接受前端任意路径。
- 重命名只修改逻辑显示名；物理存储名继续使用上传时生成的 UUID，避免中文和特殊字符影响文件系统路径。
- 移动仅允许同一授权根内的目标文件夹；移动时更新 `folder_id`、`rel_path`，并做同根路径和重名检查。
- 删除文件先做元数据和物理文件一致性处理；物理删除失败时恢复元数据并返回错误。
- 删除文件夹前检查是否存在子文件夹或登记文件；非空时返回 `409`。空文件夹删除成功后再移除物理目录。
- `documents` 根的外部文件通过 `sync_documents_root()` 对账；对账过程不跟随符号链接。

### 4.4 预览

- 文本预览由服务端读取并统一以 `text/plain; charset=utf-8` 返回，避免浏览器错误解码二进制。
- 图片预览使用 inline `FileResponse`。
- 其他类型返回 `415`。
- 前端对文本和图片大小做二次提示，但真正限制在服务端执行。

---

## 5. 文件大小、配额和并发策略

### 5.1 固定限制

| 限制 | 值 | 处理 |
|---|---:|---|
| 单文件上限 | `50 MiB`（52,428,800 字节） | 流式累计字节，超过即返回 `413`，不等待完整文件落盘。 |
| 逻辑配额 | `1 GiB`（1,073,741,824 字节） | 上传开始、数据增长和完成提交三个阶段检查。 |
| 文本预览 | `1 MiB` | 超过返回 `413`。 |
| 图片预览 | `10 MiB` | 超过返回 `413`。 |
| 临时文件保留 | 24 小时 | 服务启动时清理过期 `.part` 和 active reservation；异常路径立即清理当前文件。 |

本轮没有提高 50 MiB 或 1 GiB 限制。

### 5.2 并发配额

- 每个上传开始时在 SQLite 立即事务中计算：

  ```text
  remaining = total_quota - used_bytes - reserved_bytes
  ```

- 初始预留为 `min(50 MiB, remaining)`。
- 数据增长时按已接收字节加 1 MiB 预读空间更新预留；事务内重新计算其他上传的预留量。
- 完成时再次执行最终配额检查，防止最后一块数据绕过增长检查。
- 独立配额测试进程通过 monkeypatch 仅修改本进程配置，不修改生产 `1 GiB`：
  - 100 字节恰好达到配额：PASS。
  - 101 字节流式拒绝：PASS。
  - 两个并发上传同时申请 3 MiB 配额：一个成功、一个返回 `413`：PASS。

### 5.3 异常一致性

- 上传解析失败、客户端中断或连接重置：删除当前临时文件和 reservation。
- 数据库提交成功但物理移动失败：删除已提交元数据、清理临时文件并返回 `500`。
- 物理文件写入失败：事务回滚并删除临时文件。
- 移动文件时数据库更新失败：尝试把物理文件移回原路径。
- 删除文件时物理删除失败：尝试恢复元数据并返回错误，不报告假成功。
- 极端进程崩溃发生在“数据库已提交、物理移动未完成”之间时，仍可能留下需要人工核对的元数据/物理文件状态；本轮未做进程 kill 故障注入，因此该项为 **PARTIAL**。

---

## 6. 安全措施与测试结果

### 6.1 安全措施

- 浏览器只访问 management-api；file-service Token 仅在 management-api 服务端读取和注入。
- 前端构建产物未发现 file-service/management 明文 Token。
- 每个文件操作都经过管理认证、file-service 认证和文件 ID 级授权。
- 根目录使用服务端白名单，不接受前端传入的绝对路径。
- 路径解析拒绝：
  - 绝对路径；
  - `..` 和空路径片段；
  - URL 编码穿越，例如 `..%2F..%2Fetc%2Fpasswd`；
  - 已存在的符号链接逃逸。
- 不信任客户端文件名、MIME 类型和文件大小；文件名仅用于展示，物理名由服务端生成。
- 下载和预览使用相同授权与路径边界。
- 审计日志记录操作类型、对象 ID、结果、时间和非敏感文件名/大小；不记录 Token 或文件正文。
- 未开放 Shell、命令执行或 Agent 任意写入。
- 未把路径校验描述为操作系统级隔离；当前仍属于应用层根目录白名单和路径 containment。

### 6.2 自动化端到端测试

测试通过 management-api 代理执行，使用独立 `MVP17-E2E-*` 测试数据，结束后已清理。最终结果：

```text
SUMMARY 19/19 passed
```

| 测试项 | 结果 | 证据 |
|---|---|---|
| 根列表 | PASS | `GET /roots` 返回 documents/uploads 和配额。 |
| 管理接口未授权 | PASS | 无 Token 返回 `401`。 |
| file-service 未授权 | PASS | 直连无 Token 返回 `401`。 |
| 创建文件夹 | PASS | 返回文件夹 ID。 |
| 创建目标文件夹 | PASS | 移动测试使用。 |
| 多文件上传 | PASS | 一次 multipart 请求返回 2 个文件记录。 |
| 中文文件名 | PASS | 列表和下载文件名均正确。 |
| 中文文件 SHA-256 | PASS | 下载字节与源文件一致，响应头含 UTF-8 文件名。 |
| 图片文件 SHA-256 | PASS | 下载字节与源文件一致。 |
| 文本预览 | PASS | `200 text/plain; charset=utf-8`，内容一致。 |
| 图片预览 | PASS | `200 image/png`，内容一致。 |
| 文件重命名 | PASS | 新显示名生效。 |
| 文件移动 | PASS | 目标文件夹和 `folder_id` 更新。 |
| 非空文件夹删除 | PASS（预期拒绝） | 返回 `409`，提示递归删除未开放。 |
| 编码路径穿越 | PASS | `..%2F..%2Fetc%2Fpasswd` 返回 `404`，未读到范围外文件。 |
| 不存在文件 ID | PASS | 返回 `404`。 |
| 恶意文件名清洗 | PASS | `../../...` 被清洗，物理 `rel_path` 不含 `..`。 |
| 符号链接逃逸 | PASS | documents 根列表不包含逃逸符号链接项。 |
| 超过 50 MiB | PASS | 50 MiB + 1 字节被服务端拒绝，返回 `413`。 |

### 6.3 额外边界测试

| 测试项 | 结果 | 证据 |
|---|---|---|
| 配额恰好边界 | PASS | 独立进程中 100 字节文件可完成。 |
| 配额超额 | PASS | 101 字节在流式检查中返回 `413`。 |
| 并发配额预留 | PASS | 两个并发上传中一个成功、一个 `413`。 |
| 超大文本预览 | PASS | 1,048,577 字节文本返回 `413`。 |
| 二进制预览 | PASS | `.bin` 返回 `415`。 |
| 上传中断清理 | PASS | 客户端超时断开后，临时 `.part` 和 active reservation 均被清理，未生成 ready 文件。 |
| 旧 `/api/v1/files` 路由 | PASS | 仍返回 `200`，未被新代理替换。 |
| 前端生产构建 | PASS | `tsc && vite build` 成功，1605 个模块转换完成。 |
| 后端编译 | PASS | `compileall` 检查 file-service 与 management-api 模块通过。 |

### 6.4 浏览器验收

已在桌面 Chromium 中通过现有 Vite 预览入口完成真实页面操作：

- Files 页面加载、根切换、空状态和配额展示正常。
- 中文文件 `mvp17-browser-中文.txt` 上传成功，页面显示进度、成功状态、大小和修改时间。
- 浏览器触发下载，文件名保持中文。
- 删除文件时出现二次确认对话框，确认后列表刷新为空。
- 浏览器验收过程中发现并修复两个问题：
  1. `/folders/all` 曾被代理误判为“删除指定文件夹”，导致移动文件夹树加载失败；已修正 GET 映射。
  2. Files 页面未向顶栏派发模块状态，导致顶栏长期显示“加载中”；已补充状态事件和全局刷新事件监听。
- 另外修复了代理在客户端上传 body 未完整结束时可能等待上游响应的问题；现在短读会关闭上游连接，使 file-service 能及时清理中断上传。

### 6.5 未完成的测试

| 项目 | 状态 | 说明 |
|---|---|---|
| 真实手机浏览器验收 | NOT TESTED | 当前云环境未进行真实手机操作；响应式 CSS 已实现，但不能等同于真机验收。 |
| 移动视口自动化模拟 | NOT TESTED | 本轮尝试通过 CDP 设置 390×844 移动视口，但浏览器自动化会话不支持该调用；未获得移动视口截图证据。 |
| 真实 Agent Token 调用 Agent 路由 | PARTIAL | 已验证路由顺序、管理认证和旧文件路由隔离；本轮没有可用的活跃 Agent Token/Agent 服务请求，因此未做真实 Agent 凭证请求。 |
| 生产部署入口和公网/TLS 链路 | NOT TESTED | 未修改平台 Caddy/Nginx/Supervisor；当前验证入口为本机 Vite 预览和 loopback 服务。 |
| 进程崩溃瞬间的物理/元数据一致性故障注入 | PARTIAL | 已实现常规异常补偿，但未模拟数据库提交后、物理移动前的硬崩溃。 |

---

## 7. SHA-256 一致性验证

### 7.1 自动化端到端

- 中文文本文件：下载字节与本地源文件 SHA-256 一致，响应头为：

  ```text
  Content-Disposition: attachment; filename*=UTF-8''mvp17-e2e-中文-<时间戳>.txt
  ```

- 图片文件：下载字节与源文件 SHA-256 一致。
- 文本预览返回内容与源文件一致。

### 7.2 真实浏览器下载

浏览器上传并下载的中文文件：

```text
文件名：mvp17-browser-中文.txt
大小：28 字节
源文件 SHA-256：0e838e711afae8a06c8f0a4269a2a922d06950e69f0f865b0984beba06e5d937
下载文件 SHA-256：0e838e711afae8a06c8f0a4269a2a922d06950e69f0f865b0984beba06e5d937
结果：MATCH
```

测试下载文件和临时脚本已在验收后清理。

---

## 8. 数据库、文件目录和保护基线变化

### 8.1 数据库

- 数据库：`/home/user/personal-cloud/data/sqlite/file_service.db`
- 迁移前备份：

  ```text
  /home/user/personal-cloud/data/sqlite/backups/file_service.db.pre-mvp17-20261228112227.db
  ```

- `schema_version`：
  - v1：`2026-12-24T12:58:29+08:00`
  - v2：`2026-12-28T11:26:31+08:00`
- v2 新增/扩展：
  - `folders.root_id`
  - `folders.rel_path`
  - `files.root_id`
  - `files.status`
  - `upload_reservations`
- 最终清理后：
  - `files`：0 条测试记录。
  - `folders`：0 条测试记录。
  - `upload_reservations`：0 条活跃预留。
- `audit_logs` 保留本轮操作审计；审计详情只包含动作、对象 ID、文件名、大小、结果和错误摘要，不包含 Token 或文件正文。

### 8.2 文件目录

- 授权根：
  - `/home/user/personal-cloud/data/documents`
  - `/home/user/personal-cloud/data/uploads/files`
- 两个根目录权限均为 `700`。
- 本轮测试文件和测试文件夹均已通过 API 或浏览器删除。
- 清理后 `.tmp` 中无残留 `.part` 文件。
- 原有空目录 `data/uploads/files/tmp` 和 `data/uploads/files/2026-12` 未被删除或改写。
- 未删除任何用户原有文件。

### 8.3 保护基线

- 未修改平台 Caddy、Nginx、Supervisor、系统启动配置或其他平台服务。
- 未使用 `pkill`、`killall` 或宽泛进程终止命令；重启 management-api 时先核验 PID 文件、`/proc/<pid>/cwd` 和命令行，再向指定 PID 发送 TERM。
- file-service 使用现有 `bootstrap/file-service.sh` 受控启动/状态检查方式；本轮测试期间未盲目重启 file-service。
- 未执行 GitHub push、commit 或上传操作。
- 未生成 TXT 报告或多份重复 Markdown 报告。

---

## 9. 未完成功能及原因

| 功能 | 状态 | 原因/后续建议 |
|---|---|---|
| 非空文件夹递归删除 | BLOCKED | 本轮无法在保证文件、子文件夹、外部对账文件和物理目录一致性的前提下安全实现；当前明确返回 `409` 并在 UI 说明。后续应先设计递归清单、批量删除事务、失败回滚和审计策略。 |
| 真实手机验收 | NOT TESTED | 云环境没有真实手机；建议用户在手机浏览器中验证触控、文件选择、下载和移动视口布局。 |
| 移动视口自动化截图 | NOT TESTED | 浏览器自动化工具未提供可用的设备模拟会话；响应式 CSS 已实现但缺少自动截图证据。 |
| 跨根移动文件 | 未开放 | 当前移动限定在同一授权根内，避免把 `documents` 与 `uploads` 的权限、配额和物理存储语义混在一起。 |
| 物理文件名随重命名变化 | 未采用 | 重命名只更新逻辑显示名，物理文件继续使用 UUID；这样可避免中文、特殊字符和重名导致的文件系统问题。 |
| 硬崩溃后的极端一致性自动修复 | PARTIAL | 常规异常已有补偿；“数据库提交后、物理移动前进程崩溃”的故障注入未执行。后续可增加启动时孤儿元数据/孤儿物理文件对账。 |
| 生产部署入口验收 | NOT TESTED | 本轮验证本机 Vite 预览和 loopback API；现有平台公网入口、TLS、鉴权和静态资源发布仍按既有部署流程验收。 |

---

## 10. 服务启动状态、访问入口和使用方法

### 10.1 当前运行状态

| 服务 | 监听地址 | 状态 |
|---|---|---|
| file-service | `127.0.0.1:18084` | `health=ok`，PID 2483。 |
| management-api | `127.0.0.1:18086` | `health=ok`，PID 4217。 |
| 管理面板 Vite 预览 | `127.0.0.1:18091` | HTTP `200`，PID 3708；启动参数为 `--host 127.0.0.1 --port 18091 --strictPort`。 |

### 10.2 访问入口

当前已验证的本机入口：

```text
http://127.0.0.1:18091/#/files
```

使用方法：

1. 打开管理面板并进入左侧“文件”页面。
2. 在顶部下拉框选择“文档”或“上传文件”。
3. 点击“上传文件”或“上传第一个文件”选择一个或多个文件。
4. 上传过程中查看逐项进度；成功后列表自动刷新。
5. 对文件可执行预览、下载、重命名、移动和删除。
6. 新建文件夹后可进入文件夹；空文件夹可删除，非空文件夹会被拒绝并提示先清空。
7. 若通过现有平台入口访问，使用用户原本的管理面板地址和登录方式；本轮未修改平台反向代理配置。

直接调用 management-api 时必须携带管理令牌；浏览器正常使用面板时不需要手动填写 file-service Token。file-service 直连仅用于服务端排障，不应暴露给浏览器。

### 10.3 受控启动/停止参考

```bash
# file-service
/home/user/personal-cloud/bootstrap/file-service.sh status
/home/user/personal-cloud/bootstrap/file-service.sh restart

# management-api
/home/user/personal-cloud/apps/management-api/start.sh

# 前端预览
/home/user/personal-cloud/preview/admin-panel-mvp1/start.sh
/home/user/personal-cloud/preview/admin-panel-mvp1/stop.sh
```

这些脚本均为项目现有受控脚本；端口被占用时不会盲目终止其他进程。

---

## 11. 需要用户手动验收的项目

1. **真实手机浏览器**
   - 验证文件选择、多文件上传、进度条、下载、预览、重命名、移动和删除确认。
   - 检查窄屏下列表、操作按钮和上传区域是否便于触控。

2. **现有正式访问入口**
   - 通过用户日常使用的域名/反向代理入口打开 Files 页面。
   - 确认登录态、Cookie/Basic Auth、超时和公网访问策略符合预期。

3. **中文与特殊字符文件名**
   - 建议再尝试空格、括号、Emoji、全角符号和较长文件名。
   - 检查下载文件名是否符合浏览器和操作系统保存规则。

4. **大文件和配额提示**
   - 在不实际填满 1 GiB 的前提下，可由用户在接近配额时观察错误提示。
   - 50 MiB 限制已通过自动化测试，不建议为测试而上传超大文件。

5. **文件夹层级和移动**
   - 手动创建多层文件夹，进入/返回上级，移动文件到子文件夹和根目录。
   - 验证同名文件、同名文件夹和跨根移动的错误提示。

6. **删除行为**
   - 验证文件删除二次确认。
   - 验证空文件夹可删除；非空文件夹应明确提示暂不支持递归删除。

7. **预览体验**
   - 打开常见文本、Markdown、JSON、图片和不支持的二进制文件。
   - 确认超大文本提示下载，而不是浏览器错误解码。

8. **上传中断**
   - 在弱网或手动取消上传时，确认页面显示失败/中断，且刷新后不出现半成品文件。

---

## 12. 最终交付判断

本轮达到的交付标准：

- Files 页面已从只读演示页变为可实际操作的文件管理页。
- 单文件、多文件、中文文件名上传和下载已通过自动化与真实浏览器验证。
- 上传前后 SHA-256 一致。
- 浏览、新建文件夹、重命名、移动、删除文件和删除空文件夹可用。
- 认证、路径穿越、编码绕过、符号链接逃逸、服务端大小限制和并发配额检查通过。
- 前端生产构建通过。
- 非空文件夹递归删除按安全边界明确未开放，未伪装为已完成。
- 真实手机、移动视口自动化、生产公网入口和硬崩溃故障注入仍需按本报告第 9、11 节继续验收。
