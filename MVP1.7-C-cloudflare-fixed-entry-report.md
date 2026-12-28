# MVP1.7-C 固定入口与动态隧道自动切换 — 实施报告

- 项目：Personal Cloud
- 阶段：MVP1.7-C — Cloudflare 固定入口与动态隧道自动切换
- 报告生成时间：2026-12-28 16:58 CST（08:58 UTC）
- 固定 Worker：`https://personal-cloud-mvp16-entry.w3621888.workers.dev`（名称 `personal-cloud-mvp16-entry`）
- 结论（按任务三选一口径）：**BLOCKED**

> **结论范围说明（避免误读）**
> 本次 **BLOCKED 仅针对“经固定 Worker 域名的公网入口恢复 + 上游 KV 自动更新”这一目标**：
> 固定入口在当前出口与权限下未能恢复（持续 503，KV 写入 0 次成功），Quick Tunnel 备选在申请阶段即失败。
> 与此同时，**本地七服务、Pinggy 动态隧道、文件管理、Agent API 鉴权、隧道进程退出自动重建等数据面与安全项均已实测通过**（见对应小节）。
> 该 BLOCKED **不是因 Tailscale 失败而判定**：Tailscale 已按要求停止尝试；判定依据是两条独立的 Cloudflare 平台/出口侧故障（CF 边缘→Pinggy 连接超时、Quick Tunnel 申请 503）以及“禁止使用 CF API Token / 禁止自行部署 / 禁止直改 KV”的权限边界。
>
> 若评审口径把“固定入口不可用但数据面与自动化逻辑已完成”另记为 PARTIAL，本报告同样提供了全部证据；但按任务给定定义，PARTIAL 要求“固定入口可用”，而本轮固定入口不可用，故主结论取 **BLOCKED**。

---

## 1. 执行摘要

| 目标项 | 状态 | 说明 |
|---|---|---|
| 本地七服务恢复与健康 | 已验证（任务期间） | 08:44 UTC 七服务全部健康；异常终止后三个后端已由现有 watchdog 恢复，四个边缘/前端进程被进程组回收，见 §2 |
| 出口网络检测 | 已验证 | DNS/TCP/TLS 正常；应用层出现两类 503，见 §3 |
| Pinggy 动态隧道恢复 | 已验证（任务期间） | 多次建立 `*.free.pinggy.net` 隧道并指向 127.0.0.1:18094；免费版 60 分钟过期，发生过轮换 |
| 隧道进程退出自动重建 | 已验证 | 演练实测 21 秒重建并恢复 401，见 §8 |
| 文件上传/下载/中文名/SHA256/清理 | 已验证（本地/隧道链路） | 201/200、SHA 一致、删除 200、列表清空，见 §6 |
| Agent API 鉴权与不泄密 | 已验证（本地/隧道链路） | 匿名/错误 Token=401、正确=200、方法与前缀隔离、无内部信息泄露，见 §7 |
| 固定 Worker 入口恢复 | **未完成（BLOCKED）** | 外网根/Agent 持续 503；KV 上游更新 0 次成功，见 §4、§5 |
| Worker 上游自动更新状态机 | 部分实现/部分验证 | 20s 检查、健康后才写 KV、失败保留旧配置、退避、并发锁已实现并运行；但因边缘探活失败从未真正更新成功，见 §5 |
| Quick Tunnel 备选 | **未验证/受阻** | cloudflared 已下载，两次申请均 `provisioning failed with status 503`，未取得地址，见 §3.3 |
| Worker 白名单补丁 | 已生成、测试通过、**未部署** | 独立源码包 + SHA256；需 DeepSeek 部署，见 §9 |
| 20 分钟稳定性 | 部分完成 | 实采 58 轮 / 约 19.3 分钟，0 失败轮；Worker 维度全程 503，见 §10 |

---

## 2. 本地服务状态

### 2.1 任务期间（2026-12-28 08:44:19 UTC，证据 `runtime/state/mvp17c-local-services.json`）

| 组件 | 端口 | 健康路径 | HTTP |
|---|---:|---|---:|
| file-service | 18084 | `/health` | 200 |
| system-monitor | 18085 | `/health` | 200 |
| management-api | 18086 | `/health` | 200 |
| frontend | 18091 | `/` | 200 |
| Basic Auth proxy | 18092 | `/` | 401（匿名，符合预期） |
| agent-edge proxy | 18093 | `/api/v1/agent/me` | 401（匿名，符合预期） |
| public-router | 18094 | `/` | 401（匿名，符合预期） |

> 说明：file/monitor/mgmt/agent-edge 的裸根路径 `/` 不提供页面，直接 GET `/` 会返回 404；采集器使用各自的健康/鉴权路径，因此上表为 200/401。

### 2.2 报告生成时（异常终止后的恢复情况）

执行代理在 08:56 UTC 被运行时安全机制终止（当时正在写出口探测脚本），其所在进程组被回收，七服务与 mvp17c 隧道守护均退出。

- 已用**现有** `scripts/mvp17-watchdog-start.sh`（setsid+nohup，未改平台配置、未用 pkill）重新拉起 mvp17 守护（PID 982）。该守护在 08:58 UTC 自动恢复了三个后端：
  - 18084 `/health` = 200
  - 18085 `/health` = 200
  - 18086 `/health` = 200
- 该 mvp17 守护**不管理** frontend(18091)、Basic Auth proxy(18092)、agent-edge(18093)、public-router(18094)；这四个边缘/前端进程在报告生成时仍处于停止状态（端口探测 000）。其既有启动脚本保留在 `apps/agent/proxy/`（如 `start.sh` 拉起 agent-edge、`router-start.sh` 拉起 public-router），前端与 Basic Auth 代理需按项目既有流程由操作员恢复。**未在本报告中临时拼凑其配置或凭据。**
- 未修改平台级 Caddy / Nginx / Supervisor 配置；未使用 pkill/killall。

---

## 3. 出口网络检测

证据：`runtime/state/mvp17c-exit-probe.json`（探测时间 08:43:01 UTC）与 `logs/mvp17c-exit-probe.log`。

### 3.1 DNS / TCP / TLS 层

| 目标 | 端口/协议 | DNS | TCP | TLS | 应用层 HTTP |
|---|---|---|---|---|---:|
| `personal-cloud-mvp16-entry.w3621888.workers.dev` | 443/HTTPS | ok | ok | ok | **503**（Worker KV 门禁，见 §4） |
| `a.pinggy.io` | 443/HTTPS | ok（192.46.230.162） | ok | ok | 裸 GET `/` 为 `000`（SSH 端点，非 HTTP 服务，属预期） |
| `api.cloudflare.com` | 443/HTTPS | ok | ok | ok | 301（可达） |
| `trycloudflare.com` | 443/HTTPS | ok | ok | ok | **503**（边缘响应） |
| `region1.v2.argotunnel.com` | 7844/TCP | ok | ok | n/a | n/a（Cloudflare Tunnel TCP 端口可达） |
| `github.com` | 443/HTTPS | ok | ok | ok | 200 |
| `registry.npmjs.org` | 443/HTTPS | ok | ok | ok | 200 |

结论：**不存在整体 DNS 或 TCP 出口阻断**；问题集中在应用层/边缘可达性（Worker 503、Quick Tunnel 申请 503、CF 边缘到 Pinggy 探活超时）。不能把单个 503 解读为“所有 Cloudflare 服务不可用”——`api.cloudflare.com` 为 301、7844 TCP 可达。

### 3.2 Cloudflare 边缘 → Pinggy 探活（关键故障）

由编排方做了一次**受控**诊断：密钥仅经文件重定向/命令替换进入请求头，未在终端、日志或报告中回显；只读取 HTTP 状态码与 Worker 响应体。

- 时间：约 08:29 UTC
- 目标主机：当时的新鲜 Pinggy 隧道 `qhniv-14-103-216-202.free.pinggy.net`
- 请求：`POST https://personal-cloud-mvp16-entry.w3621888.workers.dev/_control/update-origin`
- 结果：**HTTP 503**
  - 响应体：`upstream connect error or disconnect/reset before headers. reset reason: connection timeout`

判定：这是 **Cloudflare 边缘到 Pinggy 隧道的 TCP 连接超时**。对照事实：

- 同一主机名从本机 curl 返回 401（本机→Pinggy 正常）；
- 更换为全新隧道主机后仍超时，排除“单域名失效/隧道过期”；
- 该响应不是 Worker 源码设计的 `502 origin-unreachable` JSON（本地源码中探活失败应返回 502）。实际返回的是边缘层 503 超时串，说明已部署版本的探活异常处理与本地源码存在差异，或边缘子请求超时以边缘 503 形式上抛；在无 CF 访问权限的情况下无法进一步核对线上 Worker 日志。

因此，Worker“先从 CF 边缘探活、通过后才写 KV”的安全门禁始终无法通过。

### 3.3 Quick Tunnel 备选（未成功）

- 二进制：`runtime/bin/cloudflared`（版本 `2026.12.2`，从官方 `.deb` 解包到用户目录，未安装到系统、未改平台包管理）。
- 两次启动（08:31:07、08:31:45 UTC）均停在 `Requesting new quick Tunnel on trycloudflare.com...`，随后：
  - `quick tunnel provisioning failed with status 503`
- **未取得任何 `*.trycloudflare.com` 地址**，因此 Quick Tunnel 的公网可达性本轮**未验证**；该 503 是申请阶段失败，可能与当前出口/IP 被 Cloudflare 限制或服务端临时错误有关，无账号/Token 无法查边缘日志进一步区分。
- 本机无 `cloudflared` 系统命令、无命名隧道凭据；未执行 `wrangler login`/`deploy`。

---

## 4. 固定 Worker 入口现状

- 外网直连 Worker 根路径与 Agent 路径，任务期间持续返回 **HTTP 503**，响应为 Worker 自身 KV 门禁 JSON：`{"error":"service-unavailable"}`（即 KV 中没有合法上游主机名，代理逻辑在门禁处直接拒绝）。
- 因为 KV 从未成功写入（见 §5），Worker 无法把流量转发到任何 Pinggy/Quick Tunnel 上游。
- 本轮**未通过固定 Worker 域名**完成管理页、Basic Auth 正确登录、文件上传下载、Agent API 的端到端验收（入口 503）。这些能力改在本地/隧道链路上验证，结果见 §6、§7；经固定入口的对应验收列为未完成项（§12）。

---

## 5. Worker 上游更新结果与自动切换状态机

### 5.1 更新结果

- 控制端 `POST /_control/update-origin` 本轮**成功 0 次**（状态文件 `update_count=0`）。
- 状态文件最后记录：`2026-12-28T08:46:56Z`，`error=worker-update-exit-4`，`update_fails=6`（早期日志中 07:51–08:24 另有约十几次同类 `rc=4`，状态计数在轮换/重写后以当前文件为准）。
- CLI 退出码 4 表示 Worker 返回非 2xx；CLI 按设计不打印响应体，故具体状态由 §3.2 的受控诊断确定为边缘连接超时（503），而非密钥(404)/主机名(400)/KV(503-JSON)/写失败(500)。
- 因更新从未成功，KV `PINGGY_ORIGIN_HOST` 保持为空/旧值，固定入口未恢复。

### 5.2 已实现的状态机（脚本 `scripts/mvp17c-tunnel-watchdog.sh`）

按任务要求实现并运行：

- 每 20 秒检查本地 public-router(18094) 与 SSH 隧道状态；
- 隧道失效时重建并获取新的真实 HTTPS 地址；
- **仅在新上游健康检查通过后才调用更新接口**；更新失败时保留最后一个有效配置（不写坏 KV）；
- 带退避重试、flock 单实例锁、状态与恢复耗时记录；
- 日志/状态只记录主机名、PID、HTTP 码、事件与耗时，**不记录任何 Secret/Token**。

### 5.3 状态机的实际边界（如实说明）

- “隧道进程退出 → 自动重建”这一段**实测通过**（§8）。
- “重建后更新 Worker KV → 固定入口恢复”这一段**未打通**：根因是 §3.2 的 CF 边缘→Pinggy 超时，更新请求在边缘即失败，状态机无法让 KV 写入成功。
- Pinggy 免费隧道约 60 分钟过期，任务期间发生过多次主动轮换（如 `nolov-…0` → `qhniv-…202` → `endsn-…215`）；这些轮换是免费版有效期与健康策略导致，不是为切换而主动关闭健康隧道。
- 报告生成时该 mvp17c 隧道守护已随执行代理终止而停止，最后记录的隧道为 `https://endsn-14-103-215-76.free.pinggy.net/`（PID 1817，08:41:25 UTC 启动，现已随进程组回收）。**报告生成时无活动 Pinggy 隧道。**

---

## 6. 文件管理验收（本地/隧道链路）

证据：`runtime/state/mvp17c-acceptance-evidence.json`（08:05:58 UTC）。

| 用例 | 结果 |
|---|---|
| 上传中文名 `测试 文件 17c.txt` | HTTP 201，`file_id=6d6c74b0bc834987942f4ad1a2f4f069`，`status=ready`，根目录 `uploads` |
| 下载同一文件 | HTTP 200，`sha256_match=true` |
| 本地 SHA256 | `899f0cce01968e97ee8f23e1dedea433bd113810b209386c7b987051aa6823af` |
| 删除测试文件 | HTTP 200，`status=deleted` |
| 清理后列表 | 空（`post_cleanup_list_empty=true`） |

说明：以上为经本地 public-router/文件服务链路（即隧道所指向的同一后端）取得的结果；**经固定 Worker 域名的上传/下载因入口 503 未执行**（§12）。

---

## 7. Agent API 验收（本地/隧道链路）

证据同上 `mvp17c-acceptance-evidence.json`。

| 用例 | 结果 |
|---|---|
| 匿名请求 | 401，`code=invalid_agent_token` |
| 错误 Token | 401，`code=invalid_agent_token` |
| 正确 Token | 200，审计事件 `agent.auth_success` |
| 非 GET/HEAD 方法 | 405 |
| 非 `/agent-api/api/v1/` 前缀 | 404 |
| 内部地址/错误堆栈泄露 | `internal_detail_leak=false` |

说明：鉴权与隔离逻辑在本地 agent-edge 链路上验证通过；**经固定 Worker 的 Agent API 验收因入口 503 未执行**。Worker 侧仍保留“仅 GET/HEAD、仅 `api/v1/` 前缀、透传 Authorization/Cookie、剥离 hop-by-hop 与 `cf-*` 跳点头、`no-store`”的既有安全策略（补丁未改动这些逻辑，见 §9）。

---

## 8. 自动恢复演练（隧道进程级）

证据：`logs/mvp17c-recovery-drill.log`。

```
[2026-12-28T07:51:07Z] DRILL_START old_pid=16980 old_url=https://ssjtf-14-103-216-0.free.pinggy.net/
[2026-12-28T07:51:07Z] TERM sent to pid=16980
[2026-12-28T07:51:28Z] DRILL_END new_pid=18165 new_url=https://nolov-14-103-216-0.free.pinggy.net/ root=401 agent=401 recovery_seconds=21
```

- 对自有隧道进程发送 TERM 后，守护在 **21 秒**内重建隧道，新地址根路径与 Agent 路径均恢复 401。
- 口径说明：`runtime/state/mvp17c-tunnel-state.json` 中 `last_recovery.seconds=10` 是状态文件记录的另一口径（就绪时间戳差），与演练日志的端到端 21 秒不一致；**本报告以演练日志的 21 秒为准**，差异原因未在本轮进一步定位，列为待核对项。
- 未验证部分：重建后“更新 Worker KV → 固定入口恢复”的端到端闭环被 §3.2 阻断，不能记为通过。

---

## 9. Worker 白名单补丁（已生成、测试通过、未部署）

目录：`delivery/mvp1.7c-worker-patch/`；压缩包：`delivery/mvp1.7c-worker-patch.zip`。

### 9.1 改动内容（相对 MVP1.6 原始交付）

- `src/index.mjs`：主机名白名单由单一 `*.free.pinggy.net` 改为两个严格子正则的并集：
  - `*.free.pinggy.net`
  - `*.trycloudflare.com`（Cloudflare 自有 Quick Tunnel 域名）
- `update-worker-origin.mjs`（随包 CLI）：同步扩展为相同的两个子正则并集；拒绝规则不变（IP、localhost、其他域名、大写、端口、路径、query、userinfo、多级非法子域一律拒绝）。
- 测试：新增合法 `*.trycloudflare.com` 用例与非法 Quick Tunnel 域用例。

### 9.2 明确未放宽的安全边界

- 不允许任意主机名/IP/内网地址/localhost/端口/路径/query/userinfo；SSRF 防护保留。
- `X-Update-Secret` 常量时间比较、控制端主机名校验、**先边缘探活通过后才 `kv.put`**、KV 绑定名 `ORIGIN_KV` 与 key `PINGGY_ORIGIN_HOST`、控制端路径 `/_control/update-origin`、Secret 名 `UPDATE_SECRET` 均未改动。
- Agent API 方法/前缀隔离、Authorization/Cookie 透传、hop-by-hop 与 `cf-*` 头剥离、`no-store` 缓存策略均未改动。

### 9.3 验证与校验

- 测试（编排方独立复跑）：`node --test` 合计 **48 tests / 48 pass / 0 fail**（Worker 37 + CLI 11）。
- `SHA256SUMS` 全部 `OK`（src、CLI、两个测试、package.json、wrangler.toml、README）。
- 压缩包 SHA256：
  `7726559015d40c710b4346e63864968dc57ec53a0d17546a9ef03765d69fd2f1  delivery/mvp1.7c-worker-patch.zip`
- 包内文件清单（10 项）：`README.md`、`package.json`、`wrangler.toml`、`src/index.mjs`、`update-worker-origin.mjs`、`test/worker.test.mjs`、`test/update-worker-origin.test.mjs` 及目录项。

### 9.4 部署状态与后续（需 DeepSeek/Cloudflare 管理员）

- **本补丁未在本机部署**；线上旧 Worker 在重新部署前仍会拒绝 `trycloudflare.com`（400）。
- 部署步骤（详见包内 `README.md`）：`wrangler login`（或受控 API Token）→ 确认 `ORIGIN_KV` 绑定 → 确认 `UPDATE_SECRET` 与本地 CLI 一致 → `wrangler deploy` → 部署后用 CLI 指向线上 base URL 更新上游。
- 部署补丁**不能单独解决**当前故障：Quick Tunnel 申请阶段 503（§3.3）与 CF 边缘→Pinggy 超时（§3.2）仍需网络/平台侧恢复；补丁只是在备选隧道可用时放行其域名。
- 线上 `apps/agent/proxy/update-worker-origin.mjs` 本轮**未修改**（仍仅允许 Pinggy），与当前线上旧 Worker 保持一致；部署补丁后需把包内 CLI 同步到线上。

---

## 10. 稳定性记录（E 节）

证据：`runtime/state/mvp17c-stability-state.json`（最后更新 08:24:41 UTC）、`logs/mvp17c-stability.log`。

- 实际完成 **58 轮**（目标 62 轮 × 20 秒，约 20.7 分钟），`round_status=ok`、`fail_rounds=0`，采集在 08:26–08:41 的服务重启/隧道轮换及后续异常终止中中断，**未跑满 20 分钟**，不凑数。
- 最后一轮（iter=58）：
  - 本地：file/monitor/mgmt/front=200，auth/edge/router=401；
  - 公网（经当时 Pinggy）：root=401、agent=401；
  - Worker：root=503、agent=503（**整个采集窗口内 Worker 维度均为 503**）。
- 因此“本地/隧道链路稳定”有证据；“固定公网入口稳定”在本轮无证据且实际不可用。

---

## 11. 修改文件清单

### 11.1 新增脚本（`scripts/`）

- `mvp17c-tunnel-watchdog.sh`：隧道+KV 状态机（20s、退避、flock、恢复计时）。
- `mvp17c-watchdog-start.sh` / `mvp17c-watchdog-stop.sh`：状态机启停（setsid 脱离；停止仅作用于自有 mvp17c 进程）。
- `mvp17c-stability-collect.sh`：稳定性采集（参数化轮数/间隔）。
- `mvp17c-recovery-drill.sh`：隧道退出恢复演练。
- `mvp17c-exit-probe.sh`：DNS/TCP/TLS/HTTP 一次性出口探测。
- `mvp17c-manual-update.sh`：经既有 CLI 的一次性手动更新（密钥仅经 `--secret-file` 读取，不回显）。

### 11.2 新增运行时状态/日志（`runtime/`、`logs/`）

- 状态：`runtime/state/mvp17c-{tunnel-state,stability-state,acceptance-evidence,local-services,exit-probe}.json`
- 进程/锁/URL：`runtime/pid/mvp17c-*.pid`、`runtime/locks/mvp17c-*.lock`、`runtime/tunnel/mvp17c-public-url.txt`
- 日志：`logs/mvp17c-active-tunnel.log`、`mvp17c-stability.log`、`mvp17c-recovery-drill.log`、`mvp17c-exit-probe.log`、`mvp17c-quick-tunnel*.log` 等。

### 11.3 新增交付物

- `delivery/mvp1.7c-worker-patch/`（源码、测试、清单、README）与 `delivery/mvp1.7c-worker-patch.zip`（见 §9）。
- `runtime/bin/cloudflared`：用户目录下的官方二进制（未系统安装）。

### 11.4 未改动 / 未删除

- 未修改既有 Worker 源码与线上更新 CLI；未删除 Worker、KV、Secret 或任何旧配置。
- 未修改平台 Caddy/Nginx/Supervisor；未做 git 提交或推送。
- 未使用 pkill/killall；未继续尝试 Tailscale。

---

## 12. 尚未完成的事项（按重要性）

1. **固定 Worker 入口恢复（核心未完成）**：KV 上游更新 0 次成功，外网持续 503。需要：
   - 网络/平台侧排查 CF 边缘到 Pinggy 免费隧道的连接超时（§3.2）；或
   - 恢复 Quick Tunnel 申请（当前 503，§3.3）并由 DeepSeek 部署 §9 补丁、同步 CLI；或
   - 改用命名 Cloudflare Tunnel（需账号凭据，超出本轮授权，未自行获取）。
2. **经固定 Worker 的端到端验收 A/B/C/D**：管理页/Basic Auth 正确登录、文件上传下载、Agent API、“隧道重建→更新 KV→固定入口恢复”闭环，均因入口 503 未执行；现有证据仅覆盖本地/隧道链路。
3. **稳定性未跑满**：实采 58 轮/约 19.3 分钟（目标 62 轮/20 分钟），且 Worker 维度全程 503；入口恢复后需重跑完整 20 分钟。
4. **边缘/前端进程恢复**：报告生成时 frontend(18091)、Basic Auth(18092)、agent-edge(18093)、public-router(18094) 处于停止状态（异常终止回收）；三个后端已由 watchdog 恢复。需操作员按项目既有脚本恢复边缘层。
5. **恢复耗时口径核对**：演练日志 21s 与状态文件 10s 不一致，需统一统计口径。
6. **Quick Tunnel 公网可达性**：申请阶段失败，未取得地址，未验证。
7. **线上 Worker 版本核对**：本地源码探活失败应返回 502，实际收到边缘 503 超时串；需 DeepSeek 在有 CF 权限时核对线上部署版本与边缘日志。

---

## 13. 安全审查

- **密钥零泄露**：全程未读取、输出、复制或重新生成任何 Secret/Token/Basic 密码；更新密钥仅通过 `--secret-file` 或命令替换在进程内使用。对新增脚本的静态检查未发现 `set -x`、`echo $SECRET`、`cat <secret>` 等会把密钥写入终端/日志/历史的写法；状态 JSON 与日志仅含主机名、PID、HTTP 码、事件与耗时。
- **未越权操作**：未使用 Cloudflare API Token，未直接写 KV，未删除 Worker/KV/Secret/旧配置，未做 git 提交/推送。
- **SSRF 与鉴权未放宽**：补丁仅新增 Cloudflare 自有 `*.trycloudflare.com` 白名单，仍拒绝 IP/localhost/内网/任意主机；保留密钥校验、边缘探活后写 KV、Agent 方法与前缀隔离、跳点头剥离与 `no-store`。
- **进程操作克制**：仅对自有隧道进程在演练中发送 TERM，未使用 pkill/killall，未触碰平台进程与配置。
- **残留风险（如实提示）**：`runtime/bin/cloudflared` 为下载的第三方二进制（官方 `.deb`，版本 2026.12.2）；Quick Tunnel 为账号无关临时隧道，无可用性保证、不适合生产。

---

## 14. 最终结论

**BLOCKED（仅针对“固定 Worker 公网入口 + KV 自动上游更新”目标）。**

- 已验证：本地七服务（任务期间）、Pinggy 动态隧道与直连公网鉴权、文件上传/下载/中文名/SHA256/清理、Agent API 鉴权与不泄密、隧道进程退出 21 秒自动重建、状态机主体逻辑、Worker 白名单补丁（48/48 测试通过、校验一致、未部署）。
- 未打通：固定 Worker 入口持续 503，KV 更新 0 次成功；根因是 CF 边缘→Pinggy 连接超时，Quick Tunnel 申请又返回 503，且部署/凭据不在本轮授权内。
- 解封路径明确：网络/平台侧恢复 Pinggy 边缘可达性，或恢复 Quick Tunnel 并由 DeepSeek 部署 `delivery/mvp1.7c-worker-patch/`、同步 CLI、核对 `UPDATE_SECRET` 与 `ORIGIN_KV`；入口恢复后再补做经固定域名的 A–E 验收与完整 20 分钟稳定性。
