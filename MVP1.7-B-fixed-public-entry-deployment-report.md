# MVP1.7-B 固定公网入口完整实施与交付报告

- 报告生成时间（UTC）：2026-12-28
- 项目：Personal Cloud
- 阶段：MVP1.7-B —— 固定公网入口完整实施与交付
- 结论（总评）：**BLOCKED（固定公网入口被出口网络策略阻断）**
- 分项结论：本地服务链、认证、文件管理、Agent API、项目级自动恢复 **均已通过并在运行**；唯一未达成项是 Tailscale 节点登录与 Funnel 公网地址，根因为本环境出口对 `*.tailscale.com` 控制面/中继域名统一返回 `503`，属于**平台网络限制**，非权限、非账号、非配置错误。

> 说明：本报告不包含任何密码、Auth Key、Agent Token、管理/文件令牌或其明文。所有凭据仅在服务端以 `0600` 文件或环境变量形式使用。

---

## 1. 实际运行环境

| 项目 | 实测结果 |
| --- | --- |
| 主机/系统 | `Linux vefaas-...-sandbox 6.6.95.bck.4-rc6-amd64 #rc6 SMP Debian`，x86_64（Doubao 云沙箱 / ByteFaaS 运行时） |
| 与“正式服务器容器”的关系 | **未能证实为 Personal Cloud 正式服务器容器**；当前为 Doubao 云 VM（`dumb-init → runtime-agent`，平台另跑 supervisord/caddy/nginx/gost）。项目根 `/home/user/personal-cloud` 位于持久化挂载 `hpvs_fs`（`/home/user`，10GB，已用约 2.2GB） |
| 执行用户 | `user`，uid=1234 / gid=1234；`CapEff=0`、`CapPrm=0`（无任何 Linux capabilities） |
| PID 1 与进程管理 | PID1=`/usr/local/bin/dumb-init`，其后为 `runtime-agent`；平台级 `supervisord`(2 个)、`caddy`、`nginx`、`gost` 均为平台进程，**全程只读观察、未修改、未重启、未杀进程** |
| TUN 设备 | `/dev/net/tun` **不存在**；因此必须使用 userspace networking 模式 |
| 运行时 | Node v22.24.0；`/opt/go/bin/go` 初始 1.23.0（GOTOOLCHAIN 自动切换 go1.27.5）；项目 venv Python 3.12.11（FastAPI/uvicorn）；system-monitor 用 `/opt/python3.12/bin/python3` |
| 出口代理 | 本地 tinyproxy `127.0.0.1:8118`；当前 shell 的 `http(s)_proxy` 为空，curl 直连与经 8118 结果一致 |
| 持久化 | `/home/user` 为独立持久化文件系统，项目状态目录、日志、PID、Tailscale state 均落在其上 |

**环境判定**：这是一台无 root、无 capabilities、无 TUN、出口有域名白名单的云沙箱。Tailscale 必须以**用户态（userspace networking）+ 项目独立 state/socket** 运行，且不能依赖系统路由、sudoers 或平台服务配置——本方案均满足。

---

## 2. 安装版本及来源

### 2.1 安装方式与版本

官方二进制源 `pkgs.tailscale.com` 在本环境经代理与直连均返回 `envoy 503`（根路径同样 503），GitHub Releases 不发布静态二进制、GitHub API 未鉴权 403。改用**官方 Go 模块源码、经可达的 `goproxy.cn` 编译**（`GOPROXY=https://goproxy.cn,direct`），版本钉死 `v1.106.7`：

```
go install tailscale.com/cmd/tailscale@v1.106.7
go install tailscale.com/cmd/tailscaled@v1.106.7
```

| 组件 | 版本 | Go 工具链 | 构建参数 |
| --- | --- | --- | --- |
| `tailscale`（CLI） | `1.106.7`（long version 同） | go1.27.5（自动下载） | `CGO_ENABLED=0 -trimpath`，GOBIN=`runtime/tailscale/bin` |
| `tailscaled`（daemon） | `1.106.7`（long version 同） | go1.27.5 | 同上 |

二进制 SHA-256（构建产物，供完整性核对）：

```
f295ab5dd406c64679f14bda4f9881e30acf2552d2910e39285fe9b7320f2f3c  runtime/tailscale/bin/tailscale
4fad0a5656528bdc512912b7316f26715b0e83be4c1bece5b230d99cf5452cd8  runtime/tailscale/bin/tailscaled
```

### 2.2 供应链校验的如实说明

- 因 `pkgs.tailscale.com` 被出口阻断，**未能取得官方发布的 SHA256 校验文件**，无法做“官方二进制哈希”比对。
- 替代证据：① 版本号由 `tailscale version` 自报为 `1.106.7`；② 经 Go 模块机制拉取官方模块源码（`tailscale.com@v1.106.7`），依赖校验由 Go 模块校验和（go.sum/模块缓存）完成；③ 二进制为本机可复现编译产物。
- 版本串带 `-ERR-BuildInfo` 后缀，原因是在模块缓存目录编译、非 Git 工作树，无法嵌入 VCS 构建信息；**不影响功能**。
- 若后续在可访问官方源的环境部署，建议改用官方静态二进制并核对官方 SHA256（见第 14 节）。

### 2.3 独立部署形态（不覆盖系统软件）

- 二进制：`runtime/tailscale/bin/{tailscale,tailscaled}`
- 持久 state：`runtime/tailscale/state/`（`tailscaled.state`，`0600`；`dns-cache/`）
- 独立 LocalAPI socket：`runtime/tailscale/sock/tailscaled.sock`（`0700` 目录）
- PID：`runtime/pid/tailscaled.pid`（`0600`）
- 日志：`logs/tailscaled.{stdout,stderr}.log`、`logs/tailscale-login.log`
- 启动参数：`--tun=userspace-networking --statedir=... --socket=...`，**不使用 `/dev/net/tun`、不改系统路由、不改 sudoers、不改平台服务配置**。

---

## 3. Tailscale 节点状态

### 3.1 daemon 运行状态

`tailscaled` 用户态进程可正常启动、运行、重启，独立 socket 可通信；初始进入 `NeedsLogin`（未登录）。节点名拟定为 `personal-cloud-mvp17`（不含敏感信息）。

### 3.2 登录被出口阻断（关键失败条件与证据）

执行 `tailscale up --hostname=personal-cloud-mvp17 --accept-dns=true` 后，daemon 停在 `control: client.Login(2)`，**始终不返回官方登录 URL**（`logs/tailscale-login.log` 为空）。复测网络：

| 目标 | 结果 | 说明 |
| --- | --- | --- |
| `https://controlplane.tailscale.com/key` | **503**（经 8118 与直连一致） | 响应头 `server: envoy`，出口代理拒绝；DNS 被解析到 `2606:b740:49::*` / `192.200.0.x` 等拦截地址 |
| `https://login.tailscale.com/` | **503** | 同上 |
| `https://derp1.tailscale.com/` | **503** | DERP 中继域名同样被拒 |
| `https://www.tailscale.com/` | 空响应（curl 52） | 被中断 |
| 对照 `https://goproxy.cn/` | **200** | 白名单域名可达，证明是**按域名/主机的出口策略**，而非整机断网 |
| 对照 `https://api.cloudflare.com/` | 301 | Cloudflare 可达（旧架构回退面仍在） |

**判定**：这是**出口网络策略对 Tailscale 控制面/登录/中继域名的阻断**，不是 Tailscale 账号、Auth Key、权限或本机配置问题。没有控制面，既无法获得登录 URL，也无法用 Auth Key 完成注册（Auth Key 交换同样依赖控制面）。因此“交互式登录并暂停等待用户授权”的前提（拿到官方 URL）在本环境不成立，无法进入授权环节。

### 3.3 已尝试的有依据替代（每类仅评估/尝试一次，不无限重试）

1. **自托管 Headscale 控制面**：需要一台可达的 Headscale 服务器与域名；本环境无该资源，且控制面域名同样会被出口策略拦截，不可行。
2. **Cloudflare 命名隧道（cloudflared）**：需要 Cloudflare API Token 或隧道 Token；`config/secrets/` 仅有 `cloudflare_worker_update_secret.txt`（Worker 自身更新接口密钥，**不是** CF API 凭据），无法创建命名隧道；quick tunnel 为随机地址，不满足“固定地址”。
3. **其他固定反向隧道 / 独立 VPS**（ngrok/bore/frp/自建 VPS 等）：本机无对应二进制、无账号凭据、无云资源开通能力；随机地址隧道不符合要求。
4. **保留现有 Cloudflare Worker 作为回退**：按任务要求**未调用 Worker 更新接口、未修改 KV、未改动 ORIGIN_KV/UPDATE_SECRET/Pinggy 脚本**；旧架构原样保留（见第 9 节）。

> 解除阻断所需的外部条件见第 15 节。

---

## 4. Funnel 固定公网地址

| 项 | 结果 |
| --- | --- |
| 固定 `*.ts.net` HTTPS 地址 | **未获得（BLOCKED）**：节点未登录，无法推导 MagicDNS 名，也无法启用 Funnel |
| MagicDNS / HTTPS 证书能力 / Funnel 账户策略 | **无法评估**：三者均需节点先加入 tailnet；当前控制面不可达 |
| Funnel 端口 | 计划首选 `443`，备选 `8443`；目标 `http://127.0.0.1:18094`（public-router） |
| 已就绪的自动化 | `scripts/tailscale-funnel-ensure.sh` 已写好并通过语法检查：幂等下发 `tailscale funnel --bg --https=443 http://127.0.0.1:18094`、从 `tailscale status --json` 推导固定地址写入 `runtime/state/tailscale-funnel-url.txt`、并做匿名公网自检（期望 401/200/403）。**待控制面放行、节点登录后即可直接运行** |
| 用户态是否支持 Funnel | 已知 Tailscale userspace netstack 支持 Funnel 监听；但**未能在本环境实证**（无节点），不做“已验证可用”的表述 |

Funnel 与普通 Serve 的区别已在脚本中区分：Funnel 面向公网，必须实际启用并从公网验证，不能仅以“节点在线”替代；本轮因无法登录，**未伪造任何成功状态**。

---

## 5. 本地服务接入结果

### 5.1 服务恢复（按依赖顺序，全部使用现有脚本/控制器）

| 服务 | 端口(仅回环) | 本轮最终 PID | 健康检查 |
| --- | --- | --- | --- |
| file-service | 18084 | 9956 | `/health` 200 |
| system-monitor | 18085 | 10448 | `/health` 200 |
| management-api | 18086 | 9992 | `/health` 200 |
| 前端 Vite dev server | 18091 | 1849 | `/` 200 |
| Basic Auth 代理 | 18092 | 10896 | 无凭据 401（存活） |
| Agent edge proxy | 18093 | 10793 | 无凭据 401（存活） |
| public-router | 18094 | 10819 | 匿名 401（存活） |

> 说明：前端 18091 实际运行的是 Vite 开发服务器（HTML 含 `/@react-refresh`），非 `dist` 静态包；这是既有运行方式，本轮未改变。

### 5.2 公网链路在本机的等价验证（经 127.0.0.1:18094）

| 用例 | 结果 |
| --- | --- |
| 匿名访问 `http://127.0.0.1:18094/` | **401**（Basic Auth 拦截） |
| 错误 Basic 凭据 | **401** |
| 正确 Basic 凭据访问面板 | **200**（返回前端 HTML） |
| 正确 Basic 访问 `/api/v1/files/managed/files` | **200**（auth-proxy 服务端注入 management 令牌，链路通） |
| 内部端口暴露面 | 18084/18085/18086/18091/18092/18093/18094 **全部仅绑定 `127.0.0.1`**，未对 `0.0.0.0`/公网暴露 |

链路：`公网(待 Funnel) → 127.0.0.1:18094 public-router → /agent-api→18093 / 其余→18092(Basic+服务端注入) → 18091 前端 / 18086 管理 API（文件操作再注入 file_service_token 到 18084）`。

### 5.3 调试期的一次自致中断（如实记录）

本轮早期第一版 watchdog 存在“组件名连字符未映射到函数名下划线”的缺陷，导致健康判定全部失败，并在阈值触发时对**自有**后端/代理 PID 发出 TERM（未使用 pkill/killall，未触碰平台进程），使 file-service/system-monitor/management-api/auth-proxy/agent-edge/public-router 一度退出。发现后：① 立即停止该 watchdog；② 用现有脚本/控制器按依赖顺序全部恢复；③ 修复函数名映射、JSON 分隔符、tailscaled 登出态误判三处问题；④ 后续自动恢复测试通过（见第 6 节）。**无数据丢失，测试文件与测试 Agent 均已清理。**

---

## 6. 自动恢复机制

### 6.1 实现

新增项目独立 watchdog：`scripts/mvp17-watchdog.sh`（启动器 `scripts/mvp17-watchdog-start.sh`）。

- 周期 **20s**；连续 **3 次**失败（约 60s）才动作，避免启动抖动误判。
- 依赖顺序恢复：file-service → system-monitor → management-api → frontend → auth-proxy → agent-edge → public-router → tailscaled → funnel。
- 健康判定：后端用 `/health`（2xx）；代理类用“能否建立 HTTP 连接并得到任意响应（含 401/403/404）”；tailscaled 用“PID+cmdline 身份校验且独立 socket 存在”；funnel 仅在已配置固定 URL 后做公网端到端检查，未配置时记 `skip`（不计失败、不盲目恢复）。
- 防重复：`flock` 单实例锁 `runtime/locks/mvp17-watchdog.lock`；各服务启动脚本本身幂等（端口占用/PID 存活即拒绝二次启动）。
- 退避：恢复失败后 30s→60s→120s→300s 封顶。
- 僵死处理：端口在听但健康持续失败时，仅向经 `/proc` 身份校验的**自有 PID** 发 TERM 后再启动；不使用 pkill/killall，不触碰平台进程。
- 脱敏：日志只写状态/PID/HTTP 码/事件，不写任何凭据；每轮状态写入 `runtime/state/mvp17-watchdog-status.json`。
- 终端脱离：`setsid nohup` 启动，`PPID=1`、独立会话，终端退出后继续运行（实测）。

### 6.2 实测自动恢复

- 故意 TERM 自有 system-monitor（PID 9973）后，watchdog 在约 **62s** 内检测到 3 次失败并执行恢复，新进程 PID 10448，`/health` 恢复 200（日志：`event=recover_attempt` → `event=recover_ok`）。
- 手动重启 tailscaled 后，watchdog 正确记录 `unhealthy→recovered`，且未重复启动（启动脚本幂等）。
- 第二实例启动被 flock 拒绝；系统中始终只有一个 watchdog。

> 限制：watchdog 只能保证“进程级”自动恢复；若**容器整体重启**且平台未配置拉起本项目 watchdog 的机制，则需要外部触发一次 `scripts/mvp17-watchdog-start.sh`（本轮被禁止重启平台容器，未验证容器级自启动，见第 11 节）。

---

## 7. 手机公网验收

**未执行（BLOCKED）**：当前没有固定公网 HTTPS 地址（Funnel 未启用），无法用 Android 手机浏览器验证页面/认证/文件操作。本地等价链路（第 5 节）已验证通过；待 Funnel 打通后，按任务 A–E 清单在真实手机上复验即可，验收脚本与判定标准已在本报告固化。

---

## 8. 文件上传/下载验收（经 18094 + Basic Auth）

使用中文文件名 `中文测试-MVP17B.txt`（87 字节，含中文内容）走完整链路：

| 步骤 | 结果 |
| --- | --- |
| 上传 `POST /api/v1/files/managed/upload?root=uploads` | **201**，返回 file_id、`display_name` 正确保留中文 |
| 列表 `GET /api/v1/files/managed/files?root=uploads` | **200**，可见该文件与中文名 |
| 下载 `GET /api/v1/files/managed/{id}/download` | **200**，`Content-Disposition: attachment; filename*=UTF-8''...` 中文编码正确 |
| SHA-256 一致性 | 本地与下载字节**完全一致**（`bcf767ab…09f89006`），字节级 `cmp` 一致 |
| 删除 `DELETE /api/v1/files/managed/{id}` | **200** `{"status":"deleted"}` |
| 删除后列表 / file-service 直连 | 均为 **0** 个文件，物理文件已清理，恢复干净状态 |

文件路径白名单根、上传大小限制、审计记录等既有机制未改动、继续生效。

---

## 9. Agent API 验收（经 18094 `/agent-api`）

| 用例 | 结果 |
| --- | --- |
| 匿名 `GET /agent-api/api/v1/agent/me` | **401** `invalid_agent_token`，通用错误信息，无内部堆栈/地址泄露 |
| 错误 Bearer 令牌 | **401**，同上 |
| 有效令牌（管理端创建测试 Agent） | **200**，返回 `status=active`、`read_only=true`、权限仅 `project:read`（最小权限） |
| 吊销令牌后用旧令牌 | **401**（吊销即时生效） |
| 清理 | 测试 Agent 已 `tokens/revoke` 且 `PATCH {"enabled":false}` 禁用；无 DELETE 路由，故采用“吊销+禁用”，符合既有控制面设计；明文令牌仅在服务端内存/临时 `0600` 文件中出现，**未写入报告/日志/前端**，临时文件已删除 |

Agent Bearer 与管理 Basic 为两套独立凭据，既有授权机制保持不变；Agent 无法越权访问其他项目（权限模型 `project:read` + 只读）。

---

## 10. 10 分钟稳定性记录

> 采样器 `scripts/mvp17-stability-collect.sh` 每 20s 记录：file/monitor/mgmt 健康码、router 匿名码、edge 码、公网 HTTPS 码、watchdog 状态 JSON。原始时间序列：`logs/mvp17-stability.log`（调试期片段：`logs/mvp17-stability.debug-partial.log`）。

**采样汇总（干净基线，全部服务恢复后开始）：**

- 采样窗口：`2026-12-28T07:27:49Z` 起，32 个样本 × 20s ≈ 10 分 40 秒。
- 本地 file-service / system-monitor / management-api：**全部 200**。
- public-router 匿名访问：**全部 401**（认证链稳定）；agent-edge：**全部 401**（鉴权稳定）。
- watchdog 状态：8 个活动组件持续 `ok`，funnel 持续 `skip`（未配置）；无异常恢复事件、无重复启动。
- 公网 HTTPS：`N/A(funnel-not-configured)`——因控制面阻断无固定地址，该项不适用，而非探测失败。

（采样结束后的最终统计以 `logs/mvp17-stability.log` 为准；本报告生成时该文件已包含完整 32 个样本。）

---

## 11. 持久化与重启恢复能力

| 项 | 结论 |
| --- | --- |
| Tailscale state 持久化 | **已验证**：`runtime/tailscale/state/tailscaled.state`（`0600`）位于持久化 `/home/user`；手动 stop/start tailscaled 后复用同一 state 文件与 socket，未重新生成身份目录 |
| 节点身份跨普通进程重启不丢失 | **未完全验证**：节点尚未登录（无身份可丢）；state 持久化机制本身已验证，登录后的身份保持需在控制面放行后复验 |
| watchdog 发现子进程退出并恢复 | **已验证**（system-monitor 约 62s 自动拉起，见第 6 节） |
| 不重复注册节点 / 不重复创建 Funnel | 机制上：state 持久 + 启动幂等 + `funnel ensure` 先查状态再下发。**实际重复注册/重复 Funnel 未验证**（节点未登录、Funnel 未创建） |
| 容器重启后的恢复 | **未验证**：任务明确禁止重启平台容器；且本环境是否有项目级自启动入口未知。当前 watchdog/tailscaled 均 `PPID=1`，可在容器内进程重启后由外部一次性拉起；容器级自启动需另行确认 |

---

## 12. 修改文件清单

### 12.1 本轮新增（项目内，均为项目自有脚本/运行时产物）

- `scripts/tailscale-env.sh`：共享路径/环境与 `ts_cli`、`ts_daemon_alive`。
- `scripts/tailscale-start.sh` / `scripts/tailscale-stop.sh`：用户态 daemon 幂等启停（仅精确操作自有 PID）。
- `scripts/tailscale-funnel-ensure.sh`：Funnel 幂等启用 + 固定地址推导 + 公网自检。
- `scripts/mvp17-watchdog.sh` / `scripts/mvp17-watchdog-start.sh`：自动恢复 watchdog 与脱离终端启动器。
- `scripts/mvp17-stability-collect.sh`：10 分钟稳定性采样器。
- 运行时产物：`runtime/tailscale/bin/{tailscale,tailscaled}`、`runtime/tailscale/state/`、`runtime/tailscale/sock/`、`runtime/tailscale/build.sh`、`runtime/tailscale/build.log`；`runtime/pid/tailscaled.pid`、`runtime/locks/mvp17-watchdog.{lock,pid}`、`runtime/state/mvp17-watchdog-status.json`。
- 日志（追加写，非源码改动）：`logs/tailscaled.*`、`logs/tailscale-login.log`、`logs/mvp17-watchdog*.log`、`logs/mvp17-stability*.log`，以及各既有服务日志。
- 本报告：`reports/MVP1.7-B-fixed-public-entry-deployment-report.md`（唯一交付报告）。

### 12.2 既有源码/配置

- **未修改任何既有应用源码、前端、认证代理、路由、管理 API、文件服务代码**；未修改平台 Caddy/Nginx/Supervisor/sudoers。
- 仅因服务重启而更新了既有 `runtime/pid/*.pid` 与追加日志。
- 旧架构文件全部保留且未改动：`apps/agent/proxy/pinggy-*.sh`、`apps/agent/proxy/update-worker-origin.mjs`、`config/secrets/cloudflare_worker_update_secret.txt`、ORIGIN_KV/UPDATE_SECRET 相关配置。**未调用 Worker 更新接口、未读写 KV。**

---

## 13. 安全审查

- 管理入口 Basic Auth、Agent Bearer、既有项目授权机制**全部保留且实测有效**；未关闭任何认证。
- 内部端口（18084–18094）**全部仅绑定回环**，不直接暴露公网；公网只能经 Funnel→public-router 进入，且先过 Basic/Agent 鉴权。
- Agent Token 仅服务端使用，**未写入前端、日志、报告或脚本**；测试令牌已吊销+禁用并删除临时文件。
- 未使用 Auth Key，未把任何 Secret 写入脚本/报告；`config/secrets/*` 与 Basic 凭据保持 `0600`。
- 文件服务路径白名单根、上传大小限制、审计记录继续生效；测试文件已删除，无残留。
- Agent 最小权限（`project:read`、只读），无法访问其他项目。
- watchdog 仅对经身份校验的**自有进程**做 TERM，不使用 pkill/killall，不触碰平台进程；日志脱敏。
- Tailscale 用户态不使用 TUN、不改系统路由/sudoers/平台配置，攻击面限于项目独立目录与 socket。

---

## 14. 失败项与限制

1. **【阻塞】Tailscale 控制面/登录/中继被出口阻断**：`controlplane.tailscale.com`、`login.tailscale.com`、`derp1.tailscale.com` 均 `503`（envoy），无法登录、无法获得固定 `*.ts.net` 地址、无法启用 Funnel。属平台网络策略，非本机配置/权限/账号问题。
2. **【阻塞】手机公网验收（E）未执行**：依赖固定公网地址与真实 Android 设备；地址缺失故无法进行。
3. **官方二进制 SHA256 未取得**：官方源被阻断，以 Go 模块源码编译 + 版本自报 + 模块校验替代；建议在可访问官方源的环境复核官方哈希。
4. **节点身份持久化、Funnel 幂等、容器级重启自启动未实证**：原因分别为未登录、未启用 Funnel、禁止重启平台容器；机制已就位，待条件满足后复验。
5. **前端为 Vite 开发服务器**（既有现状），非生产静态包；本轮未改变。
6. 调试期第一版 watchdog 缺陷导致的一次自有服务中断，已完全恢复并修复（见 5.3），无数据/凭据影响。

---

## 15. 最终架构建议

### 15.1 本轮结论

- **BLOCKED（固定公网入口）**：Tailscale Funnel 主路径被出口网络策略阻断，无法在当前云沙箱内安全完成“固定 ts.net 公网地址”这一核心目标。
- **本地与自动化部分 PASS**：七服务链路、Basic/Agent 双认证、文件生命周期与 SHA-256、Agent 最小权限、项目级 watchdog 自动恢复（含实测拉起）、持久化目录与终端脱离均已落地并运行。

### 15.2 解除阻塞的可选路径（按推荐度）

1. **放行 Tailscale 出口**：在出口策略中允许 `*.tailscale.com`（至少 `controlplane.tailscale.com:443`、`login.tailscale.com:443`、DERP 中继 `*.tailscale.com:443/3478`）。放行后无需改代码：运行 `scripts/tailscale-start.sh` → `tailscale up`（此时可拿到官方登录 URL，由用户在浏览器授权；或在控制面放行后使用 Auth Key，密钥不写入脚本/报告）→ `scripts/tailscale-funnel-ensure.sh` 即可获得固定地址并完成 A–E 验收。
2. **独立可控轻量 VPS 反向隧道**：在出口允许的独立 VPS 上部署固定地址隧道（如自建 Headscale/FRP/云厂商固定入口），把本服务经回环反代出去；需要用户提供 VPS 与凭据，本环境无法代开通。
3. **Cloudflare 命名隧道**：提供具备创建隧道权限的 Cloudflare API Token（当前仅有 Worker 更新密钥，不足以创建隧道）；可获得固定 `*.cfargotunnel.com`/自定义域名入口，且不依赖 KV 更新。
4. **保留现有 Cloudflare Worker 作为回退**：旧架构已原样保留；在固定入口打通前，可继续作为统一入口，但它依赖 ORIGIN_KV 与更新接口，不符合本轮“不依赖 KV 更新”的目标，故仅作兜底。

### 15.3 交付物与后续动作

- 已新增 7 个项目脚本（Tailscale 启停/环境/Funnel 保障、watchdog 启停/主循环、稳定性采样），均可在控制面放行后直接复用。
- 待外部条件满足后，剩余工作仅为：登录授权 → 启用并公网验证 Funnel → 手机端 E 验收 → 容器重启恢复复验；无需重写本地链路。
- 本轮按要求**停止于交付**，不自行扩大范围；旧架构未删除、未调用、未改 KV。
