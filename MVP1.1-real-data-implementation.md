# MVP1.1 真实服务器监控面板 — 实施报告

- 版本：MVP1.1（在 MVP1 静态演示面板基础上升级）
- 日期：2026-12-25（Asia/Shanghai）
- 范围：Dashboard 接入真实服务器指标；新增独立只读监控 API；公网 HTTPS + Basic Auth 链路打通；其余 7 页保留 Mock 并显著标注
- 结论：已实现并通过构建、浏览器交互、窄屏/桌面布局与端到端联调；监控服务保持运行

> 本报告不包含任何访问令牌、Basic 口令或完整公网隧道票据。凭据与令牌均以文件权限保护，值不进入日志、响应或本报告。

---

## 1. 目标与边界

### 1.1 本轮目标

1. Dashboard 从固定 Mock 数值升级为真实采集的 CPU / 内存 / 磁盘 / 网络 / 系统信息 / 服务状态。
2. 每 5 秒自动刷新；支持暂停 / 恢复 / 手动刷新；页面隐藏时降频；请求失败保留上一次成功数据并明确提示。
3. 新增独立、只读、全认证的系统监控 API，不破坏 P1–P5 既有服务与数据。
4. 公网 HTTPS 访问经过 Basic Auth；浏览器侧不持有任何服务间密钥。
5. 其余 7 个页面继续使用 Mock，但必须醒目标注“演示数据”，避免误导。

### 1.2 明确不做（边界）

- 不启动 / 停止 / 修改 P1–P3（api 18082、website 18083、file-service 18084）；本轮开始时它们即处于停止状态，结束时仍未被触碰。
- 不修改平台 Caddy / Nginx / Superisor / gost 等配置，不做数据库读写或迁移。
- 不把监控能力扩展为写操作、命令执行、文件浏览或环境变量读取。
- 不改造其余 7 页的业务数据来源（仅保留并强化“演示数据”标识）。

---

## 2. 交付清单

### 2.1 新增文件

| 组件 | 文件 | 职责 |
| --- | --- | --- |
| 后端 | `apps/system-monitor/app/__init__.py` | 包初始化 |
| 后端 | `apps/system-monitor/app/config.py` | 主机/端口/令牌路径等配置（默认仅回环 `127.0.0.1:18085`） |
| 后端 | `apps/system-monitor/app/security.py` | Bearer 令牌校验（`hmac.compare_digest` 常量时间比较）、首次启动生成 0600 令牌 |
| 后端 | `apps/system-monitor/app/collectors.py` | 只读采集：`/proc`、`os.statvfs`、`os.getloadavg`、`platform`、`/etc/os-release`、回环 TCP/HTTP 探测；后台 1s 采样 CPU 与网络速率 |
| 后端 | `apps/system-monitor/app/main.py` | 只读 HTTP 服务、统一信封、401/404/405 处理、访问日志 |
| 后端 | `apps/system-monitor/start.sh` / `stop.sh` / `status.sh` | 按 PID 文件启停与状态检查（端口占用即拒绝启动，不杀进程） |
| 后端 | `apps/system-monitor/README.md` | 服务说明与运行手册 |
| 前端 | `src/data/systemTypes.ts` | `/api/v1/system/*` 的 TypeScript 契约类型（可空/可选字段如实标注） |
| 前端 | `src/lib/systemClient.ts` | 只读 GET 客户端：同源凭据、8s 超时、错误分类、不持有密钥 |
| 前端 | `src/hooks/useSystemOverview.ts` | 轮询 Hook：5s/后台 30s、暂停/恢复/手动、并发与过期响应防护、失败保留旧数据、状态事件 |

### 2.2 修改文件

| 文件 | 改动要点 |
| --- | --- |
| 前端 `src/pages/Dashboard.tsx` | 由 Mock 演示重写为真实监控面板：4 张资源卡、系统信息、文件系统表、服务状态表；真实卡带“真实数据”徽标与采集来源；资源计数/最近操作归入“演示数据”区块；错误条与“重试” |
| 前端 `src/components/Layout.tsx` | 顶栏徽标按路由区分：Dashboard 随监控状态切换（实时数据/加载中/连接异常/已暂停），其余 7 页固定“演示数据”；刷新按钮文案按页面区分 |
| 前端 `src/components/ui.tsx` | `StatCard.label` 放宽为 `ReactNode`；`MockBanner` 支持可选 `children`，默认文案不变 |
| 前端 `src/lib/format.ts` | 新增 `formatDateTimeSeconds`（`YYYY-MM-DD HH:mm:ss`），供“最后成功更新”精确到秒；原 `formatDateTime` 不变 |
| 前端 `src/config.ts` | 新增 `SYSTEM_API_BASE`（默认 `/api/v1/system`）；既有导出值未改 |
| 前端 `src/index.css` | 状态圆点、控制条、错误条、磁盘容量提示、窄屏响应式；修复长主机名/宽表格导致的横向溢出（网格子项与卡片 `min-width:0`、信息列表换行、窄屏工具栏换行）；资源卡标签不折行 |
| 边缘 `scripts/auth-proxy.mjs` | Basic 认证通过后，将 `/api/v1/system*` 转发到监控服务并注入服务间 Bearer；系统 API 响应 `Cache-Control: no-store`；不记录 query 与 Authorization |
| 边缘 `vite.config.ts` | dev/preview 增加 `/api/v1/system` 代理到 18085，并在服务端注入同一令牌（前端不持有密钥） |

> 未修改：`src/data/mock.ts`、`src/data/types.ts`、`package.json`、`index.html`、既有 `scripts/`（除 auth-proxy）、P1–P3 应用、数据库与平台配置。

---

## 3. 架构与数据流

```
浏览器（公网 HTTPS 隧道 / 本机回环）
   │  Basic Auth（边缘代理校验）
   ▼
auth-proxy 127.0.0.1:18092（node scripts/auth-proxy.mjs）
   ├── /api/v1/system* ──► system-monitor 127.0.0.1:18085
   │      （认证通过后注入服务间 Bearer；响应 no-store）
   └── 其余路径 ───────► Vite dev 127.0.0.1:18091（前端静态资源/HMR）
```

- 浏览器只与同源 `/api/v1/system/*` 通信，凭据为登录 Basic；**前端代码与浏览器存储中不存在监控令牌**。
- 监控令牌仅保存在 `config/secrets/system_monitor_token.txt`（目录 0700、文件 0600），由 auth-proxy 与 Vite 代理在服务端读取并注入。
- 监控服务仅绑定回环 `127.0.0.1:18085`，不直接对外。
- 公网可达性来自既有 Pinggy 免费隧道 + 看门狗（地址以 `preview/admin-panel-mvp1/runtime/tunnel/public-url.txt` 为准，免费隧道约 60 分钟过期、看门狗自动重建）；本轮未改动隧道与平台边缘配置。

---

## 4. 后端监控服务

### 4.1 端点（仅 GET；除 `/health` 外全部 Bearer 认证）

| 路径 | 说明 | 主要来源 |
| --- | --- | --- |
| `/health` | 公开最小健康信息 `{status,service,version}` | 进程自身 |
| `/api/v1/system/overview` | 聚合 cpu/memory/disk/network/system/services | 下列来源聚合 |
| `/api/v1/system/cpu` | 使用率、核数、型号、负载均值 | `/proc/stat`、`/proc/cpuinfo`、`os.getloadavg()` |
| `/api/v1/system/memory` | 总量/可用/已用/使用率、Swap | `/proc/meminfo` |
| `/api/v1/system/disk` | 挂载点、设备、类型、容量/已用/可用/使用率、虚拟盘标记 | `os.statvfs()` + `/proc/mounts` |
| `/api/v1/system/network` | 各网卡收发字节与速率、回环标记、合计速率 | `/proc/net/dev` 相邻采样差分 |
| `/api/v1/system/services` | 固定 5 项服务的回环 TCP 探测与只读 `GET /health` | 回环 connect + HTTP 探测 |

统一响应信封（camelCase）：

```json
{
  "schema_version": "1.1.0",
  "endpoint": "/api/v1/system/overview",
  "collected_at": "2026-12-25T12:23:19.797+08:00",
  "generated_at": "2026-12-25T12:23:19.797+08:00",
  "source": "/proc/stat,/proc/cpuinfo,os.getloadavg; /proc/meminfo; os.statvfs + /proc/mounts; /proc/net/dev; platform + /proc/uptime + /etc/os-release; TCP/HTTP loopback probe（只读）",
  "sampling_interval_seconds": 1.0,
  "data": { "...": "..." }
}
```

错误信封：`{"error":{"code":"unauthorized|not_found|internal","message":"..."}}`；401 带 `WWW-Authenticate: Bearer`。

### 4.2 采集与探测要点

- 后台线程每 1.0s 采样 CPU 与网络速率并加锁保存快照，请求处理不 sleep、不阻塞。
- CPU 首次采样无基线时 `usage_percent` 为 `null`，第二次起返回数值。
- 网络速率在无流量时为 0 B/s，属正常空闲；`lo` 标记为回环且不计入合计。
- `hpvs_fs`、`overlay` 及未知文件系统类型一律保守标记 `is_virtual=true`，并附中文 `capacity_note`：“平台虚拟/覆盖文件系统，容量为运行环境分配值，不代表物理磁盘真实容量”。不把约 11 TiB 的分配容量表述为物理盘。
- 服务注册表固定 5 项：`personal-cloud-api:18082`、`personal-cloud-website:18083`、`personal-cloud-file-service:18084`、`mvp1-frontend:18091`、`mvp1-auth-proxy:18092`；状态为 `running / stopped / unknown`，并记录最后检查时间与 detail（如“TCP 连接拒绝或超时”“HTTP 404”“HTTP 401”）。
- 系统时区解析：优先 `/etc/timezone`（`PRC` 规范化为 `Asia/Shanghai`），其次合法 `TZ` 环境变量，最后回退 `tzname()`；输出形如 `Asia/Shanghai (UTC+08:00)`。

---

## 5. 前端 Dashboard

### 5.1 数据获取与刷新机制（`useSystemOverview`）

- 默认每 **5000ms** 拉取 `/overview`；`document.hidden` 时降为 **30000ms**，重新可见立即刷新并恢复 5s。
- `pause()`：中止在途请求、清定时器、状态置 `paused`；`resume()`：立即拉取一次后接续定时；`refresh()`：手动刷新。
- 并发安全：in-flight 守卫跳过重叠请求；请求序号 + `AbortController` 保证过期响应不覆盖新数据；卸载时清理定时器、abort 与监听。
- 失败保留旧数据：出错仅更新 `error/status`，旧 `overview` 继续展示；首次加载失败且无旧数据时才进入整页错误态。
- 成功后向 `window` 派发 `mvp1:system-status`（`{status,lastUpdated?}`）；监听全局 `mvp1:refresh`（顶栏刷新按钮）。

### 5.2 界面结构

- 四张资源卡：CPU（使用率/核数/负载均值/型号）、内存（已用/总量/使用率/Swap）、磁盘（已用/总量/使用率/挂载点/类型）、网络（收发速率）；进度条绑定真实百分比，每张卡右上角绿色“真实数据”徽标，小字展示采集 `source`。
- 系统信息卡：主机名、OS+版本、内核、架构/平台、运行时间、当前时间、启动时间、时区。
- 文件系统表：挂载点/设备/类型/已用·总量/使用率；虚拟盘原样展示 `capacity_note`。
- 服务状态表：名称、监听地址（优先原样显示 `listen_address`，避免端口重复）、运行状态徽标、最后检查、备注。
- “资源计数”与“最近操作”归入独立“演示数据（Mock）”区块并加中性徽标；顶部提示区分“指标已真实采集、操作记录仍为演示”。
- 错误条：标题“监控数据获取失败”，说明“当前展示的是上一次成功采集的数据，可能已过期”，提供“重试”。
- 顶栏：Dashboard 徽标随状态在 实时数据 / 加载中 / 连接异常 / 已暂停 间切换；其余 7 页固定“演示数据”。

### 5.3 其余 7 页

文件、项目、应用、Agent、任务、日志、设置页保持原有 Mock 业务逻辑，顶栏与页面内均保留“演示数据”标识；本轮未接入真实接口。

---

## 6. 边缘链路

### 6.1 auth-proxy（18092）

- 仅绑定 `127.0.0.1`；HTTP Basic 认证，凭据存于 `~/.personal-cloud-mvp1/auth.env`（目录 0700、文件 0600），比较使用常量时间算法。
- 认证通过后：
  - `/api/v1/system` 与 `/api/v1/system/*` 转发到 `http://127.0.0.1:18085`，把浏览器 Basic 头替换为服务间 `Authorization: Bearer <token>`；令牌缺失时删除 Authorization 头（监控服务将返回 401）。
  - 其他路径转发到 Vite `127.0.0.1:18091`；WebSocket（Vite HMR）同样先认证再透传。
- 系统 API 响应加 `Cache-Control: no-store`；访问日志只记录时间、远端地址、方法、路径（剥离 query）、状态码，不记录 Authorization。

### 6.2 Vite 代理（18091）

- dev/preview 下 `/api/v1/system` 代理到 18085 并在服务端注入同一令牌，供本地直连开发使用；前端源码不包含令牌。
- 运行中的 Vite dev 服务（PID 1342）本轮未重启，源码改动经 HMR/新页面加载生效。

---

## 7. 运行手册

### 7.1 监控服务

```bash
cd /home/user/personal-cloud/apps/system-monitor
bash start.sh     # 端口被占用或旧 PID 存活即拒绝启动，不杀进程；启动后轮询 /health 最多 15s
bash status.sh    # PID 存活、监听、/health、令牌文件是否存在（不打印值）
bash stop.sh      # 仅按 PID 文件发 TERM，最多等 10s，必要时 KILL；不使用 pkill/killall
```

- 监听：`127.0.0.1:18085`；日志：`logs/system-monitor.{stdout,stderr}.log`；PID：`runtime/pid/system-monitor.pid`。
- 令牌：`config/secrets/system_monitor_token.txt`（首次启动自动生成，0600）。**不要打印、提交或写入日志/报告。**

### 7.2 边缘代理与前端

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1
bash scripts/auth-proxy-stop.sh     # 按其 PID 文件停止
bash scripts/auth-proxy-start.sh    # 启动 18092，启动时读取监控令牌并在日志确认“已加载”
npm run build                       # tsc 严格检查 + vite 生产构建
```

- 前端 dev：`127.0.0.1:18091`；边缘入口：`127.0.0.1:18092`（Basic Auth）。
- 公网地址以 `runtime/tunnel/public-url.txt` 实时内容为准；免费隧道过期后由看门狗重建，URL 可能变化。

### 7.3 回滚

- 监控服务：`bash stop.sh` 即可停止；它是独立新增服务，停止不影响 P1–P3 与前端静态资源。
- 前端：还原本轮修改的 8 个文件、删除 3 个新增文件即可恢复 MVP1 演示面板；数据库与 P1–P3 无任何变更，无需数据回滚。

---

## 8. 已知限制与后续建议

1. P1–P3（api/website/file-service）本轮未启动，服务表中三项 `stopped` 是真实探测结果；启动后状态会自动变为 `running`，无需改代码。
2. 公网免费隧道约 60 分钟过期且 URL 会变；长期使用应替换为固定域名/反向代理与正式证书（本轮未获授权改动平台边缘）。
3. 监控为只读快照，不提供历史曲线、告警阈值、鉴权之外的多用户权限或操作审计；可作为下一阶段（MVP1.2）候选。
4. 服务探测仅覆盖固定 5 项；新增服务需在后端注册表中登记。
5. 其余 7 页仍是 Mock；如需真实数据，应按 Dashboard 同样的“类型 + 只读客户端 + 轮询 Hook”模式逐页接入。
6. 容器内 `/etc/localtime` 指向 UTC、`TZ` 为 `Asia/Singapore`，后端已通过 `/etc/timezone=PRC` 规范化展示为 `Asia/Shanghai`；若未来部署到其他时区主机，建议显式配置期望时区。
