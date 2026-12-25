# MVP1.1 安全验收报告

- 日期：2026-12-25（Asia/Shanghai）
- 范围：只读监控 API 认证与方法限制、密钥与日志保护、边缘 Basic Auth、公网 HTTPS 链路、越界改动与 P1–P5 不回归
- 结论：通过。监控服务仅回环监听、全端点 Bearer 认证、仅 GET、无 shell/文件/环境变量泄漏；浏览器侧不持有服务间令牌；P1–P5 数据库与既有服务未被改动

> 本报告不记录任何令牌、Basic 口令或完整公网票据；所有密钥均以“是否存在/权限位/状态码”表述。

---

## 1. 认证与访问控制矩阵（2026-12-25 实测）

### 1.1 监控服务直连 `127.0.0.1:18085`

| 端点 | 无 Token | 错误 Token | 正确 Token |
| --- | --- | --- | --- |
| `/api/v1/system/overview` | 401 | 401 | 200 |
| `/api/v1/system/cpu` | 401 | 401 | 200 |
| `/api/v1/system/memory` | 401 | 401 | 200 |
| `/api/v1/system/disk` | 401 | 401 | 200 |
| `/api/v1/system/network` | 401 | 401 | 200 |
| `/api/v1/system/services` | 401 | 401 | 200 |
| `/health` | 200（公开，仅最小进程信息） | 200 | 200 |

- 401 响应体：`{"error":{"code":"unauthorized","message":"缺少或无效的访问令牌"}}`，并带 `WWW-Authenticate: Bearer`。
- 令牌比较使用 `hmac.compare_digest` 常量时间比较（`apps/system-monitor/app/security.py`）。
- 未知路径返回 404；`POST/PUT/DELETE/PATCH /api/v1/system/overview` 均返回 **405** 且 `Allow: GET`，即不接受任何写方法。

### 1.2 边缘代理 `127.0.0.1:18092`（Basic Auth）

| 场景 | 结果 |
| --- | --- |
| 无 Basic 头访问 `/api/v1/system/overview` | 401（`WWW-Authenticate: Basic realm="Personal Cloud MVP1"`） |
| 错误口令访问系统 API | 401 |
| 正确 Basic 访问系统 API | 200（代理向监控服务注入服务间 Bearer） |
| 正确 Basic 访问前端首页 `/` | 200 |
| 错误 Basic 访问前端首页 | 401 |

- Basic 凭据存于 Web 根目录之外的 `~/.personal-cloud-mvp1/auth.env`（目录 0700、文件 0600）；代理使用常量时间比较，长度不同也消耗一次等长比较以缓解时序侧信道。
- 认证通过后，浏览器的 Basic 头不会继续下传到监控服务；代理改为注入独立 Bearer。令牌缺失时显式删除 Authorization 头。

### 1.3 公网 HTTPS 链路（既有 Pinggy 隧道 + 边缘代理）

| 场景 | 结果 |
| --- | --- |
| 公网无认证访问 `/api/v1/system/overview` | 401 |
| 公网正确 Basic 访问系统 API | 200，返回真实采集数据 |
| 公网正确 Basic 访问首页 | 200 |
| TLS 校验 | 正常（无证书校验告警） |

- 公网地址为免费临时隧道，约 60 分钟过期、由看门狗重建；地址以 `preview/admin-panel-mvp1/runtime/tunnel/public-url.txt` 为准，本报告不固化该域名。
- 监控服务本身不绑定 `0.0.0.0`，公网无法绕过边缘代理直接访问 18085。

---

## 2. 密钥与日志保护

| 项 | 措施 | 验证 |
| --- | --- | --- |
| 监控令牌 | 首次启动 `secrets.token_urlsafe(32)` 生成；先写后 `chmod 0600`，目录 `chmod 0700` | 文件存在、权限 600、目录 700；值不打印、不入日志/响应 |
| Basic 凭据 | 首次启动随机生成；文件 0600、目录 0700 | 仅在代理启动时读取，不写入访问日志 |
| 访问日志 | 仅记录时间、远端地址、方法、路径（剥离 query）、状态码 | `scripts/auth-proxy.mjs` 的 `accessLog()` 不读取/记录 Authorization；监控服务同样不记录 query 与 Authorization 头 |
| 前端密钥 | 浏览器只使用同源 Basic；`systemClient.ts` 不读取任何令牌/密码，`credentials:'same-origin'` | 前端源码无 token/私钥；构建产物不含服务间 Bearer |
| 响应缓存 | 系统 API 响应 `Cache-Control: no-store` | 代理对 `/api/v1/system*` 统一设置 |

---

## 3. 只读与无危险能力核查

对 `apps/system-monitor/app` 全量检索：

- **无** `subprocess` / `os.system` / `popen` / `eval` / `exec` / `shell=True`。
- 仅有的环境变量读取为 `SYSTEM_MONITOR_HOST`、`SYSTEM_MONITOR_PORT`（监听配置）与 `TZ`（时区展示）；不返回环境变量、密码、私钥。
- 不接受路径/命令/表达式参数；所有采集来自固定的 `/proc`、`/sys` 类只读来源、`os.statvfs`、`platform` 与回环 TCP/HTTP 探测。
- 服务探测只对固定注册表中的 5 个回环地址做 connect 与只读 `GET /health`，不向外部主机发起请求。
- 前端仅发起 `GET`，无任何写方法；错误分类覆盖 `unauthorized/timeout/network/http/bad_payload`，8 秒超时。

---

## 4. 越界改动与 P1–P5 不回归

### 4.1 数据库基线（实施前 = 实施后）

| 数据库 | SHA-256（前后一致） | mtime |
| --- | --- | --- |
| `data/sqlite/ai_center.db` | `038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9` | 2026-12-24 16:06（未变） |
| `data/sqlite/file_service.db` | `b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc` | 2026-12-24 14:10（未变） |

监控服务不连接、不读写任何 SQLite 数据库，也未执行迁移。

### 4.2 既有服务与平台配置

- P1–P3（`apps/api` 18082、`apps/website` 18083、`apps/file-service` 18084）本轮未启动、未停止、未修改；验收时三端口仍无监听（与本轮开始前一致）。
- `apps/api`、`apps/file-service`、`apps/website`、`bootstrap/`、`runtime/pc_service.py`、既有 `config/` 文件哈希无变化；`config/` 下唯一新增为 `secrets/system_monitor_token.txt`。
- 未触碰平台 Caddy / Nginx / Supervisor / gost，未使用 `pkill` / `killall`；监控服务与代理均按各自 PID 文件停止。
- 前端未改 `package.json`、`index.html`、`src/data/mock.ts`、`src/data/types.ts`；未新增 npm 依赖。

### 4.3 运行面

- 监控服务：`127.0.0.1:18085`（验收时 PID 6715），`/health` 200。
- 边缘代理：`127.0.0.1:18092`（重启后 PID 4409）；前端 dev：`127.0.0.1:18091`（PID 1342，全程未重启）。
- 18082/18083/18084 无监听，符合“P1–P3 保持停止”的现场状态。

---

## 5. 安全结论与残留风险

**结论：本轮新增能力满足最小权限、只读、全认证、密钥不落前端/日志、公网经 Basic Auth 保护的要求，未对 P1–P5 造成数据或配置回归。**

残留风险（均为既有环境/后续改进项，非本轮引入）：

1. 公网入口依赖免费临时隧道，地址会过期且无固定证书/域名；正式上线应替换为固定 HTTPS 反向代理与平台级访问控制。
2. Basic Auth 为单一共享口令，无多用户、审计与限流；不适合作为长期生产级身份体系。
3. 监控数据本身不含敏感文件内容，但主机名、挂载点、服务端口等属于内部拓扑信息，因此必须保持认证与 `no-store`，不应匿名暴露。
4. 监控服务当前仅校验 Bearer，未做请求速率限制；因仅绑定回环且经代理访问，风险可控，后续可在边缘增加限流与审计。
