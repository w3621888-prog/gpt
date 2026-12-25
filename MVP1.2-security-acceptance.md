# MVP1.2 安全验收报告（只读 / 认证 / 越权 / 脱敏 / 回归）

- 日期：2026-12-25（Asia/Shanghai）
- 验收对象：新增只读管理 API（18086）、Vite 代理（18091）、Basic Auth 代理（18092）与前端七页。
- 结论：认证、越权拦截、敏感信息脱敏、只读 DB、受保护文件完整性均通过；未发现令牌/密钥进入前端响应或浏览器。需用户确认的安全边界见第 7 节。

---

## 1. 认证与方法限制

| 用例 | 结果 |
|---|---|
| 无 `Authorization` 头访问业务端点 | **401** `error=unauthorized` |
| 错误 Bearer 令牌 | **401** `error=unauthorized` |
| 正确 Bearer 令牌 | **200**，信封字段齐全 |
| `POST` 任意业务端点 | **405**，响应头 `Allow: GET` |
| 健康检查 `/health` | 200（无需令牌，仅返回服务名/版本，不含敏感信息） |

- 令牌首启由 `secrets.token_urlsafe(32)` 生成，文件 `config/secrets/management_token.txt` 权限 **0600**；校验使用 `hmac.compare_digest` 常量时间比较。
- 浏览器不持有令牌：18091 由 Vite 服务端注入，18092 由 Basic Auth 代理注入；前端代码与响应中均无令牌明文。
- Basic Auth 代理：无凭据/错凭据 **401**，正确凭据 **200**；经代理访问 `/api/v1/settings/overview` 返回 200；代理同样只允许 GET（POST 405）。

## 2. 路径越权与任意文件读取

文件浏览与预览均限定在三个显式白名单根内，后端做规范化与符号链接校验：

| 攻击用例 | 结果 |
|---|---|
| `/files?root=source&path=../../../etc` | **403 forbidden** |
| `/files?root=source&path=%2e%2e%2f%2e%2e%2fetc%2fpasswd`（编码穿越） | **403 forbidden** |
| `/files/preview?...&path=../../config/secrets/manage...token.txt` | **403 forbidden**（敏感文件拒绝预览） |
| `/files/preview` 非文本/不支持类型 | **415 unsupported_type** |
| `/files/preview` 不存在文件 | **404 not_found** |
| `/logs?source=../../config/secrets/api_token.txt` | **404 not_found**（白名单外 id，不接受任意路径） |

- 日志源只能取 5 个枚举 id，不接受文件路径；不存在的 id 返回 404。
- 预览仅允许安全文本扩展名，单文件上限 256KB；数据库、二进制、证书/密钥类拒绝预览。
- 前端不提供任意路径输入框；Files 仅能在白名单根内浏览。

## 3. 敏感信息脱敏

- 日志读取后统一经 `security.redact()` 处理，覆盖 `Bearer`、`Authorization`、`Cookie`、`token/secret/password/api_key` 等及私钥块，替换为 `[REDACTED]`。
- 验收脚本对 `/logs` 与 `/settings/security` 响应做密钥特征扫描：`leak=False`（无明文密钥/连接串）。
- Settings 安全区块：敏感文件**只报存在性与权限模式**（如 0600）及是否合规，不回传内容；HTTPS 隧道只报是否配置与说明，不回传完整连接串/令牌。
- 访问日志只记录方法、路径、状态码，**不记录 query、不记录 Authorization 头**。

## 4. 只读与写入面收敛

- 前端七页移除全部写操作（删除/上传/重命名/启停/重启/创建/编辑/取消/签发令牌/权限授予/CSV 导出/日志清理等），仅保留 GET 与本地视图切换/搜索过滤。
- `mgmtClient` 只实现 GET；不存在 POST/PUT/DELETE 调用。
- 后端代码无 `subprocess` / `os.system` / `shell=True`；除首启令牌文件、自身 PID 与自身日志外不写其他文件。
- 两个 SQLite 库均以 `mode=ro` 打开，仅执行 `PRAGMA integrity_check` / `table_info`，无迁移、无写入。

## 5. 数据库回归（终检）

验收结束后重新计算哈希，与实施前基线**完全一致**（大小、mtime 亦一致）：

| 数据库 | 大小 | mtime | sha256（前 16 位） | 结论 |
|---|---|---|---|---|
| `data/sqlite/ai_center.db` | 159744 B | 2026-12-24 16:06:23 | `038a6bf1aca670f3a…` | 未改动 |
| `data/sqlite/file_service.db` | 32768 B | 2026-12-24 14:10:03 | `b784238d5de660089…` | 未改动 |

完整哈希：

```
038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9  data/sqlite/ai_center.db
b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc  data/sqlite/file_service.db
```

## 6. 受保护文件完整性

`reports/protected-baseline.sha256` 覆盖 `apps/api`、`apps/file-service`、`apps/website`、`bootstrap`、`config/secrets`、`runtime`、`runtime/supervisor` 等 39 个受保护文件。在 `PC_BASE` 下执行 `sha256sum -c`：

- **非 OK 数 = 0**（39/39 全部一致）。
- 本次新增/修改仅限：`apps/management-api/`（新服务）、前端 `src/`、`vite.config.ts`、`scripts/auth-proxy.mjs` 与报告/截图；这些不在受保护基线内。

## 7. 需用户确认的安全边界（重要）

以下为**有意保留的只读可见范围**，因涉及“能看到什么”，请用户确认是否认可；如不认可，可在后端 `config.py` 白名单/项目根中收窄（属于本次新增服务的配置，不触碰既有业务代码）：

1. **Files 的 `source` 根 = 整个 `apps/` 源码目录（只读）**：可浏览 `apps/api`、`apps/file-service`、`apps/website`、`apps/system-monitor`、`apps/management-api` 等源码与文本文件（密钥类文件仍被预览拦截，且 `config/secrets` 不在该根内）。若不希望在面板浏览源码，可移除该根或改为更窄的子目录。
2. **Projects 授权根 `apps/`**：会把含 manifest/README 的目录识别为项目（当前 4 个）。这是只读元数据展示，不执行脚本、不读取 Git 历史写操作。
3. **日志白名单**当前含 5 个文件；前端 Vite 预览自身的 `preview.log` 不在白名单，因此应用详情不提供其“查看日志”入口（避免跳转到无关源）。如需在面板查看前端访问日志，可显式把该文件加入 `LOG_SOURCES`（需确认其不含敏感 query/头）。
4. 管理 API 仅绑定回环 `127.0.0.1:18086`；对外暴露依赖 18092 Basic Auth 代理或既有隧道，当前未建立公网隧道（`runtime/tunnel/public-url.txt` 不存在）。

## 8. 其他运行时安全项

- 限流：同 IP 超过 60 次/分钟返回 **429 rate_limited**（进程内计数，重启重置）。
- 缓存/限流均为进程内状态，无外部存储；重启即清空，符合只读本地面板定位。
- 所有响应 `Cache-Control: no-store`，避免中间缓存留存数据。
