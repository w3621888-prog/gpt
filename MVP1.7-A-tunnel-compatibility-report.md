# MVP1.7-A — Tailscale Funnel 与 Cloudflare Quick Tunnel 双方案兼容性检测报告

- 调查时间：2026-12-28（Asia/Shanghai）
- 项目根目录：`/home/user/personal-cloud`
- 调查性质：只读调查；未安装软件、未登录 Tailscale、未启用 Funnel、未创建 Cloudflare Quick Tunnel、未修改 Worker/KV/Secret/Pinggy/DNS/sudo 配置。
- 密钥处理：未读取 `config/secrets/` 下文件内容，未在本报告输出任何 Token、Secret、密码或完整凭据。

> 环境边界：以下结果来自本轮实际执行命令的当前 Linux 容器/沙箱环境。若 Personal Cloud 的正式服务运行在另一台主机、容器或编排平台上，设备、能力集、重启策略、端口归属和出口策略需要在目标运行环境重新核验。

## 0. 结论摘要

| 方案 | 本轮判定 | 核心结论 |
|---|---|---|
| A. Tailscale Funnel | **PARTIAL**；标准内核 TUN 模式在当前环境存在明确障碍，用户态网络模式尚未实测 | 架构、DNS、控制面 TCP/TLS 连通性具备基础；但未安装 `tailscale`，无 `/dev/net/tun`，当前有效能力集为 0，Funnel 所需 tailnet 策略、MagicDNS、HTTPS 证书和节点身份均未验证。固定地址能力是其主要优势。 |
| B. Cloudflare Quick Tunnel | **PARTIAL**；作为长期生产入口存在方案性限制 | x86_64/glibc 架构兼容，DNS、Cloudflare API、Quick Tunnel 注册域名和边缘 `7844/TCP` TLS 连通性正常；但未安装 `cloudflared`、未实际建隧道，且 Quick Tunnel 每次创建都会更换随机 `trycloudflare.com` 地址，官方定位为测试/开发用途，不能满足“长期固定公网入口”目标。 |
| 综合本轮“可直接部署”结论 | **PARTIAL**；若按“本轮立即形成长期公网入口”的严格目标，则为 **BLOCKED** | 没有发现 x86_64 架构级硬阻断，但缺少实际隧道运行、容器重启恢复、UDP/QUIC、端到端认证和服务存活验证。Cloudflare Quick Tunnel 可作为授权后的短期 fallback；Tailscale Funnel 是更接近“固定地址、无需购买域名、长期运行”的首选候选，但必须先完成部署前门禁验证。 |

---

## 1. 两种方案的实际检测结果

### 1.1 系统基础信息

| 检查项 | 实际结果 | 兼容性判断 |
|---|---|---|
| 操作系统 | Ubuntu 22.04.5 LTS | 与 Tailscale、cloudflared 常见 Linux 发布包兼容。 |
| 架构 | `x86_64` / `amd64` | 两个方案均有对应官方 Linux amd64 产物；本轮未安装，因此未做二进制运行验证。 |
| 内核 | `6.6.95.bck.4-rc6-amd64` | 内核版本较新；但 Tailscale 内核模式还依赖 TUN 设备和容器能力，不能只看内核版本。 |
| glibc | `2.35`（Ubuntu GLIBC 2.35-0ubuntu3.15） | 满足常见 Go 静态/动态二进制运行基础；cloudflared 通常不依赖系统 glibc 版本。 |
| Node.js | `v22.24.0` | 现有 `public-router.mjs`、`agent-edge-proxy.mjs` 可使用当前 Node 运行时。 |
| Python | `3.12.11` | 现有管理 API、文件服务等 Python 服务具备运行时。 |
| 虚拟化/容器线索 | `systemd-detect-virt=container-other`；无 `/.dockerenv`；PID 1 为 `dumb-init` -> `runtime-agent` | 当前不是 systemd 直接管理的普通主机环境；更像平台托管容器/函数运行时。 |
| 容器运行时套接字 | 未发现 `/var/run/docker.sock`、`/run/docker.sock`、containerd 或 Kubernetes serviceaccount 线索 | 无法从容器内部检查宿主机 Docker/Compose/K8s 的 restart policy、capabilities、devices 和 volumes。 |

### 1.2 Tailscale Funnel 检测结果

| 检查项 | 实际结果 |
|---|---|
| `tailscale` CLI | `PATH` 和常见路径均未找到，未安装。 |
| `tailscaled` 守护进程 | `PATH` 和常见路径均未找到，未安装、未启动。 |
| 当前用户 | `uid=1234(user) gid=1234(user)`，无额外用户组。 |
| 有效能力集 | `CapEff=0000000000000000`、`CapPrm=0000000000000000`、`CapInh=0000000000000000`；边界集为全量位，但当前进程没有有效能力。 |
| sudo | `/usr/bin/sudo` 存在；仅执行 `sudo -n true` 验证，返回成功，说明当前交互式 shell 可非交互提权。未读取或修改 sudoers。 |
| TUN 设备 | `/dev/net/tun` 不存在，`/dev/net` 目录不存在；`/proc/devices` 未发现 `tun`/`tunfs` 设备注册。 |
| Tailscale 网卡 | `tailscale0` 不存在；当前只有 `lo` 和 `eth0`。 |
| 控制面 TCP/TLS | `controlplane.tailscale.com:443`、`login.tailscale.com:443`、`derp1.tailscale.com:443` 均完成 DNS 解析、TCP 连接和 TLS 握手，证书 CN 与目标域名一致。 |
| UDP 出站 | 向 `derp1.tailscale.com:3478`、`derp2.tailscale.com:3478` 发送 STUN Binding Request 后超时，未收到响应。UDP 3478 直连可用性不能判定为通过；可能是出口策略丢弃 UDP、代理环境影响或对端不响应，需部署时用真实 `tailscaled` 验证。 |
| 登录/节点注册 | 未执行，按禁令不登录、不创建节点。 |
| Funnel 启用 | 未执行，按禁令不启用。 |
| 守护进程长期运行 | 未安装、未启动，无法实测；现有项目脚本使用 `nohup`/`setsid`，仅能证明用户级脱离终端的脚本模式存在。 |

**Tailscale 小结：**

- 架构、DNS、TCP 443 控制面和 DERP TLS 连接具备基础条件。
- 标准内核网络模式需要 `/dev/net/tun`、`CAP_NET_ADMIN`、`CAP_NET_RAW` 等条件；当前 TUN 设备缺失且非 root 有效能力为 0，**标准模式在当前容器内不能直接判定为可运行**。
- Tailscale 官方容器文档说明，用户态网络模式 `TS_USERSPACE=true` 是默认模式，可在没有内核 TUN 的情况下工作，但性能较低；内核模式才需要 `/dev/net/tun` 和额外 capabilities。该模式尚未安装和实测，且 Funnel CLI 在 Linux 上官方要求使用 `sudo`，LocalAPI socket、状态目录和重启策略仍需验证。
- Funnel 还依赖 tailnet 侧条件：Tailscale v1.38.3+、MagicDNS、HTTPS 证书、Funnel `nodeAttrs` 策略；这些均未登录核验。

### 1.3 Cloudflare Quick Tunnel 检测结果

| 检查项 | 实际结果 |
|---|---|
| `cloudflared` | `PATH` 和常见路径均未找到，未安装。 |
| 当前架构 | x86_64 / Ubuntu 22.04 / glibc 2.35，具备运行官方 Linux amd64 二进制的架构基础；未实际执行 `cloudflared --version`。 |
| DNS 解析 | `api.cloudflare.com`、`api.trycloudflare.com`、`region1.v2.argotunnel.com`、`region2.v2.argotunnel.com` 等均解析成功。 |
| HTTPS 443 出站 | `api.cloudflare.com:443`、`api.trycloudflare.com:443`、`cloudflare.com:443` TLS 握手成功，证书 CN 匹配。 |
| Cloudflare 边缘 7844/TCP | `region1.v2.argotunnel.com:7844`、`region2.v2.argotunnel.com:7844` 均完成 TCP 连接和 TLS 握手。 |
| Cloudflare UDP 7844/QUIC | 本轮未运行 `cloudflared`，未完成 QUIC 握手；不能仅凭 TCP 7844 成功推断 UDP 7844 可用。若 UDP 被阻断，需在授权部署时验证 cloudflared 的 HTTP/2 传输回退行为。 |
| Quick Tunnel 创建 | 未执行，按禁令不创建。 |
| 地址获取与更新 | 未实际获取 `trycloudflare.com` 地址；官方明确地址在每次创建 Quick Tunnel 时变化，进程停止后 URL 失效。 |
| 长期后台运行 | 未实测；cloudflared 本身可作为用户态前台/后台进程运行，但当前无 systemd，容器重启和进程守护需另行确认。 |

**Cloudflare 小结：**

- 网络层面对 Cloudflare API、Quick Tunnel 注册域名和边缘 TCP 7844 的可达性较好。
- Quick Tunnel 不需要 Cloudflare 账号或自有域名，也不需要本地开放入站端口、root 或 TUN。
- 但官方将 Quick Tunnel 定位为测试/开发用途：无可用性保证、每个隧道最多 200 个在途请求、不支持 SSE、主机名每次创建都会变化；因此它不能满足“长期固定公网入口”的最终目标。
- 若未来接受 Cloudflare 账号和自有域名，生产路径是 Named Cloudflare Tunnel；但这涉及账号、域名、DNS 和隧道配置，超出本轮只读范围，也未做任何修改。

---

## 2. 系统和权限兼容性

### 2.1 当前权限模型

- 当前 shell 用户为普通用户 `user`，有效 capabilities 为 0。
- 当前交互式 shell 存在非交互 sudo 能力；本轮只做了 `sudo -n true` 验证，没有修改 sudoers。
- 即使当前 shell 可 sudo，也不能据此推断：
  - 容器重启后入口进程仍以可 sudo 的用户运行；
  - 平台允许添加 `CAP_NET_ADMIN`/`CAP_NET_RAW`；
  - 平台允许创建设备节点或放行 `/dev/net/tun`；
  - 容器内 root 能突破设备 cgroup 或 seccomp 限制。

### 2.2 对两个方案的影响

| 方案 | root / 能力要求 | 当前判断 |
|---|---|---|
| Tailscale Funnel | 标准内核模式通常需要 root、TUN 设备和网络管理能力；Linux 上执行 `tailscale funnel` 官方说明使用 `sudo`。用户态模式可避免内核 TUN，但 tailscaled 状态目录、LocalAPI socket 和 CLI 权限仍需验证。 | 当前非 root 有效能力为 0，标准模式不能直接判定通过；用户态模式是待验证的替代路径。 |
| Cloudflare Quick Tunnel | 通常以普通用户运行，不需要 root、TUN 或本地入站端口。 | 权限模型更简单；但本轮未安装、未运行，且进程守护和重启恢复尚未验证。 |

### 2.3 与现有平台权限的边界

- 本轮没有修改 sudo、平台 Caddy/Nginx/Supervisor、防火墙或平台级服务。
- 现有项目脚本明确避免使用 `pkill`/`killall`，并通过 PID 文件和 `/proc/<pid>/cmdline` 校验管理自有进程；后续若做授权部署，应延续这一边界。
- 若 Tailscale 必须使用内核模式，需要平台侧提供 TUN 设备、capabilities 或等效容器配置；这些不是应用代码或普通用户 sudo 配置能在本轮只读条件下安全补齐的。

---

## 3. 网络兼容性

### 3.1 已验证的出站连接

| 目标 | 端口/协议 | 结果 |
|---|---:|---|
| `controlplane.tailscale.com` | 443/TCP + TLS | 成功，证书匹配。 |
| `login.tailscale.com` | 443/TCP + TLS | 成功，证书匹配。 |
| `derp1.tailscale.com` | 443/TCP + TLS | 成功，证书匹配。 |
| `api.cloudflare.com` | 443/TCP + TLS | 成功，证书匹配。 |
| `api.trycloudflare.com` | 443/TCP + TLS | 成功，证书匹配。 |
| `region1.v2.argotunnel.com` | 7844/TCP + TLS | 成功，证书匹配。 |
| `region2.v2.argotunnel.com` | 7844/TCP + TLS | 成功，证书匹配。 |
| Tailscale DERP STUN | UDP 3478 | 超时，未收到响应；不能证明 UDP 直连可用。 |

### 3.2 网络环境特征

- 当前接口：
  - `lo`：`127.0.0.1/8`、`::1/128`。
  - `eth0`：`169.254.112.226/20`，默认网关 `169.254.112.1`。
- 当前不存在 `tailscale0`，也没有 Tailscale 相关路由，因此未发现现成 Tailscale 网卡/路由冲突。
- 环境中存在多个代理相关变量名；为避免把可能包含凭据的代理 URL 写入报告，本轮只确认变量名，不输出其值。代理对 `tailscaled`、`cloudflared` 实际连接行为的影响未验证。
- 两个隧道方案都主要依赖出站连接，不需要在本机公网网卡上开放入站端口；但 Tailscale 内核模式可能新增 `tailscale0` 和策略路由，需在部署时检查与现有默认路由、代理和平台网络命名空间的相互作用。

### 3.3 未完成的网络验证

- Tailscale 真实节点注册、DERP 中继、UDP 3478/QUIC 或其他 UDP 端口连通性。
- Cloudflare QUIC/UDP 7844 连通性，以及 cloudflared 在 UDP 被阻断时是否成功回退 HTTP/2。
- 隧道建立后从公网访问 `http://127.0.0.1:18094` 的完整链路。
- 代理环境变量对隧道守护进程的实际影响。

---

## 4. 端口兼容性

### 4.1 当前端口监听状态

| 端口 | 当前状态 | 说明 |
|---:|---|---|
| `18094` | 未监听；本地探测返回 connection refused | `public-router` 默认端口，当前没有运行实例。 |
| `18092` | 未监听 | Basic Auth 代理默认端口。 |
| `18093` | 未监听 | Agent edge proxy 默认端口。 |
| `18086` | 未监听 | management-api 默认端口。 |
| `18084` | 未监听 | file-service 默认端口。 |
| `443` | `127.0.0.2:443` 已监听 | 未取得可确认的进程归属；即使使用只读 `ss -ltnp`，该监听也未显示进程名，可能受 PID namespace 或 `/proc` 权限限制。 |
| `8443` | 未监听 | 当前可用。 |
| `10000` | `127.0.0.1:10000` 已监听 | 进程为 `mcp_vm_server`（PID 55）。 |

### 4.2 Tailscale Funnel 端口评估

官方文档明确：Funnel 只能使用 `443`、`8443`、`10000`，且仅支持 TLS。

- `443` 和 `10000` 当前均有监听，存在潜在本地绑定冲突；不能在未确认 tailscaled 绑定地址、端口占用者和平台归属前直接启用。
- `8443` 当前未监听，可作为授权部署时优先验证的 Funnel HTTPS 端口候选。
- 现有 `public-router` 监听 `127.0.0.1:18094`，与 Funnel 允许的公网/隧道监听端口不是同一层概念；Funnel 可把本地 `127.0.0.1:18094` 作为反向代理目标，但实际 `tailscale funnel --https=<port>` 的本地绑定语义必须在部署时验证。
- 不得为了启用 Funnel 停止或占用现有平台 `443`、`10000` 服务。

### 4.3 Cloudflare Quick Tunnel 端口评估

- cloudflared 主动连接 Cloudflare 边缘，不在本地开放 `443/8443/10000` 监听端口。
- 本地目标仍为 `http://127.0.0.1:18094`，因此不会与现有平台端口发生本地监听冲突。
- 主要网络要求是出站到 Cloudflare 边缘 `7844`（TCP/UDP，具体传输协议以 cloudflared 实际协商为准）和 HTTPS 注册/API 连通性。

---

## 5. 后台进程运行能力

### 5.1 现有项目的进程脱离模式

- `apps/agent/proxy/router-start.sh` 使用 `nohup node ... >>log 2>>log &` 启动 `public-router`，并写入 `runtime/pid/public-router.pid`。
- `apps/agent/proxy/pinggy-mvp16-start.sh` 和 `pinggy-mvp16-watchdog.sh` 使用 `setsid -f`、PID 文件、日志文件、状态文件和 watchdog 实现后台常驻与蓝绿轮换。
- `setsid`、`nohup` 命令均存在。

因此，从脚本和工具链看，用户级 Node/Bash 进程具备脱离交互式终端运行的既有模式。

### 5.2 本轮不能确认的长期运行能力

- 本轮没有启动任何隧道或业务服务，因此没有验证进程在 shell 退出、会话结束、网络抖动或长时间运行后的稳定性。
- 当前 PID 1 不是 systemd，不能使用 `systemctl` 或系统级 service unit 作为已验证的开机自启/崩溃拉起机制。
- Tailscale 守护进程还需要：
  - 可写的状态目录；
  - 稳定的 LocalAPI socket 路径；
  - 合适的 root/能力或用户态运行方式；
  - 崩溃后由容器入口、supervisor 或外部编排重新拉起。
- Cloudflare Quick Tunnel 即使能后台运行，也需要外部 supervisor 负责进程退出后的重启；且重启后地址会变化，不能只做进程拉起而不更新本地入口状态。

---

## 6. 容器重启恢复能力

### 6.1 当前可观察事实

- 未发现 Docker、containerd 或 Kubernetes 客户端/套接字，无法检查容器 restart policy、挂载卷、环境变量、capabilities 和设备映射。
- `runtime/pid/` 下存在 `api.pid`、`website.pid`、`file-service.pid`、`system-monitor.pid`、`management-api.pid`、`agent-edge-proxy.pid`、`public-router.pid` 等 PID 文件，但实时端口探测显示对应服务当前未监听，说明这些 PID 文件可能是停止后的残留文件，不能据此认定服务仍存活。
- `bootstrap/start.sh` 当前主要启动 Personal Cloud API（`18082`），并通过 `nohup` 和 PID 文件管理；没有证据表明它是覆盖 API、文件服务、管理 API、Agent 代理、public-router 和隧道 watchdog 的统一全量启动入口。

### 6.2 Tailscale 重启恢复

- Tailscale 节点身份依赖持久化状态。官方容器参数说明：`TS_STATE_DIR` 对应状态目录，必须在容器重启间持久化，否则每次重启可能在管理后台表现为新节点。
- 若使用用户态网络，仍需保证状态目录、socket 目录和进程启动方式在重启后可恢复。
- 若使用内核模式，重启后还必须重新具备 TUN 设备和网络能力；否则守护进程可能启动失败。
- 本轮未验证容器重启后是否自动执行 Tailscale 启动、Funnel 配置恢复和 `18094` 上游恢复。

### 6.3 Cloudflare Quick Tunnel 重启恢复

- Quick Tunnel 地址与单次进程生命周期绑定；进程停止后 URL 失效，重新创建会得到新的随机地址。
- 即使容器重启后 cloudflared 被自动拉起，也不能恢复原 `trycloudflare.com` 地址；必须有地址提取、本地状态更新和上游引用更新机制。
- 现有 MVP1.6 Pinggy watchdog 已实现“日志提取地址 -> 探活 -> 状态文件 -> Worker 更新 -> 蓝绿切换”的模式，但本轮未运行、未修改；该模式不能直接证明适用于 Quick Tunnel，因为 Quick Tunnel 没有稳定主机名，且官方不承诺生产可用性。

---

## 7. 与现有 Personal Cloud 兼容性

### 7.1 现有请求链路

根据当前代码和默认配置，请求设计为：

```text
公网隧道
  -> http://127.0.0.1:18094  public-router
      -> /agent-api/* 剥前缀后转发到 127.0.0.1:18093（Agent edge proxy）
      -> 其他路径转发到 127.0.0.1:18092（Basic Auth proxy）
```

- `public-router.mjs`：
  - 默认绑定 `127.0.0.1:18094`；
  - 自身不做认证；
  - 保留 query 和大部分请求头，仅重写 `Host`；
  - 支持 HTTP 请求和 WebSocket upgrade 透传；
  - `/agent-api/` 前缀转发到 Agent 边缘代理，其余请求转发到 Basic Auth 代理。
- `auth-proxy.mjs`：
  - 默认绑定 `127.0.0.1:18092`；
  - 对未认证请求返回 `401` 和 `WWW-Authenticate: Basic realm="Personal Cloud MVP1"`；
  - 使用时序安全比较校验 Basic 凭据；
  - 认证通过后，对管理 API/监控 API 注入服务间 Bearer Token，并把请求转发到对应回环服务。
- `agent-edge-proxy.mjs`：
  - 默认绑定 `127.0.0.1:18093`；
  - 仅允许白名单中的 GET/HEAD 只读路径；
  - 原样透传 `Authorization: Bearer ...`，非 Bearer 授权头不上游；
  - 上游固定为 `127.0.0.1:18086`。
- `management-api`：
  - 默认 `127.0.0.1:18086`；
  - 管理路由使用管理 Token，Agent 路由使用独立 Agent Bearer Token；
  - 文件管理代理在服务端注入 file-service Bearer Token，再转发到 `127.0.0.1:18084`。
- `file-service`：
  - 默认 `127.0.0.1:18084`；
  - 仅回环监听，文件令牌由管理 API 服务端注入，不直接面向公网。

### 7.2 两个隧道方案对该链路的适配性

| 兼容性问题 | Tailscale Funnel | Cloudflare Quick Tunnel |
|---|---|---|
| 能否代理到 `http://127.0.0.1:18094` | 可以作为本地 HTTP 反向代理目标；需 tailscaled 与 public-router 处于同一网络命名空间/可访问回环。 | 可以通过 `--url http://127.0.0.1:18094` 指向 public-router；本轮未实际创建。 |
| Basic Auth 是否需要删除 | 不需要。Funnel 在 tailscaled 终止 TLS 后以 HTTP 转发到本地，`Authorization` 头可继续到达 18092。 | 不需要。Cloudflare 在边缘终止 TLS 后，cloudflared 以 HTTP 转发到本地，Basic Auth 头可继续到达 18092。 |
| Agent Bearer 是否保留 | public-router 和 agent-edge 均按现有逻辑透传/校验；隧道层无需改写认证。 | 同左；但需验证 Cloudflare 不会剥离自定义 `Authorization` 头或改变请求体。 |
| 管理 API/文件服务令牌 | 仍由 18092/18086/文件代理在服务端注入，隧道不持有这些密钥。 | 同左。 |
| WebSocket | public-router 已实现 upgrade 透传；Funnel 对 HTTP 反向代理的实际支持需部署验证。 | 代码层面有 WebSocket 透传，但 Quick Tunnel 对 WebSocket 的实际表现需部署验证。 |
| SSE | 本轮在 `apps/` 和管理面板 `src/` 未发现 `text/event-stream`、`EventSource` 或 SSE 实现；不能据此保证未来新增路由也兼容。 | 官方明确 Quick Tunnel 不支持 SSE；若后续引入 SSE，需要改用 Named Tunnel 或其他方案。 |
| 文件上传/大请求体 | 现有文件代理支持流式转发；隧道超时、请求体大小和长连接行为需实测。 | Quick Tunnel 有并发和测试用途限制，大文件/长上传需实测，不适合作为生产文件服务入口。 |

### 7.3 端到端验证缺口

本轮 `18094`、`18092`、`18093`、`18086`、`18084` 均未监听，因此没有执行带认证的真实 HTTP 请求、文件上传、Agent API 或 WebSocket 端到端测试。隧道与现有认证链的兼容性目前是**代码路径和网络可达性推断**，不是运行时验证结论。

---

## 8. 两种方案的风险对比

| 稳定性维度 | Tailscale Funnel | Cloudflare Quick Tunnel |
|---|---|---|
| 固定地址能力 | **较强**：节点和 tailnet 身份稳定时，可使用 `https://<node>.<tailnet-name>.ts.net` 或配置的路径/端口；不要求购买自有域名，但依赖 Tailscale 账号、tailnet 名称和 MagicDNS/HTTPS 配置。 | **弱**：每次创建 Quick Tunnel 都生成新的随机 `*.trycloudflare.com` 地址；进程停止后原地址失效。 |
| 断线自动恢复 | tailscaled 具备内置重连和 DERP 中继能力，但本轮未验证；UDP 3478 无响应是风险点。 | cloudflared 可维护出站连接并重连，但 Quick Tunnel 进程退出或重启后地址会变，单纯重连不能恢复原 URL。 |
| 容器重启恢复 | 依赖持久化 Tailscale 状态、启动入口、root/能力或用户态配置；当前均未验证。 | 依赖进程 supervisor 和新地址发现/状态更新；地址变化使“恢复同一入口”无法仅靠进程重启实现。 |
| 是否依赖 systemd | 不强制依赖 systemd；但当前环境没有 systemd，系统服务安装和开机自启未验证。 | 不强制依赖 systemd；可用户态运行，但当前环境的自启/守护未验证。 |
| 是否需要 root | 标准内核模式和 Linux Funnel CLI 通常需要 root/sudo；用户态模式可能降低 TUN/内核能力要求，但未实测。 | 通常不需要 root。 |
| 是否需要 TUN | 内核模式需要 `/dev/net/tun` 和网络能力；用户态模式可避免内核 TUN，但性能较低且需验证 Funnel 支持。 | 不需要 TUN。 |
| 平台权限冲突 | 可能涉及设备 cgroup、capabilities、网络命名空间、UDP 出站、tailnet ACL、HTTPS 证书和本地端口冲突。 | 主要涉及出站 7844 TCP/UDP、代理环境、Cloudflare 条款/速率限制和进程守护；本地端口冲突较小。 |
| 长期运行风险 | Funnel 仍为 beta；有非可配置带宽限制、证书签发速率限制、tailnet 策略和节点身份管理要求。 | 官方定位测试/开发：无 uptime 保证、200 在途请求限制、不支持 SSE、地址随机变化；不适合作为生产长期入口。 |
| 对现有 Basic Auth 的影响 | 不替代 Basic Auth；公网暴露后仍必须保留 18092 的认证和 Agent 白名单。 | 同样不替代 Basic Auth；Quick Tunnel URL 本身不是访问控制，任何拿到 URL 的人都能到达认证代理。 |
| 与“不依赖 Pinggy 随机地址”目标的匹配度 | 高：地址可随节点身份稳定，且不需要购买域名。 | 低：只是把 Pinggy 随机地址替换成 Cloudflare 随机地址，未解决固定入口问题。 |

---

## 9. 最终推荐方案

### 9.1 推荐结论

1. **若目标是“不依赖 Pinggy 随机地址、无需购买域名、能够长期运行”的最终公网入口，首选授权验证 Tailscale Funnel。**
   - 它是两个候选中唯一在设计上提供稳定 tailnet 域名入口的方案。
   - 当前环境尚未满足直接部署证据：未安装、无 TUN、有效能力为 0、UDP 直连未证实、容器重启和状态持久化未验证。
   - 建议下一轮在明确授权后按“用户态网络优先验证；若用户态不满足 Funnel 要求，再由平台侧补齐 TUN/capabilities”的顺序推进。

2. **Cloudflare Quick Tunnel 不建议作为最终长期方案，只可作为授权后的短期连通性/兼容性 fallback。**
   - 它的权限、TUN、本地端口和出站 TCP 条件相对简单，适合快速验证 `18094` 链路。
   - 但随机地址、无 uptime 保证、200 并发限制、不支持 SSE 和测试/开发定位，使其无法替代固定公网入口。
   - 若未来接受 Cloudflare 账号和自有域名，应评估 Named Cloudflare Tunnel；但这涉及域名、DNS、账号和隧道配置，不属于本轮只读范围。

3. **本轮综合判定为 PARTIAL；若要求“本轮直接完成长期入口部署”，则为 BLOCKED。**
   - PARTIAL：架构、DNS、TCP/TLS 出站和现有 HTTP 路由结构具备验证基础。
   - BLOCKED：实际隧道未安装/未创建，服务未运行，UDP/QUIC、端到端认证、容器重启、状态持久化和固定地址恢复均未验证；Quick Tunnel 还存在方案性的随机地址限制。

### 9.2 Tailscale Funnel 授权部署前的门禁清单

1. 在目标运行环境确认 `tailscale`/`tailscaled` 版本满足 Funnel 要求，并确定使用：
   - 用户态网络：验证 `tailscaled --tun=userspace-networking`、LocalAPI socket、状态目录和 Funnel CLI 权限；或
   - 内核模式：由平台提供 `/dev/net/tun`、`CAP_NET_ADMIN`、`CAP_NET_RAW` 及必要的设备 cgroup 权限。
2. 持久化 Tailscale 状态目录，确认容器重启后节点身份不变。
3. 确认容器入口或 supervisor 能启动 `tailscaled`、public-router、Basic Auth 代理、Agent 代理、management-api 和 file-service。
4. 在 Tailscale 管理侧确认 MagicDNS、HTTPS 证书和 Funnel `nodeAttrs` 策略；节点名称避免敏感信息。
5. 优先评估 `8443` 作为 Funnel 端口；不要占用现有 `443` 或 `10000` 平台监听。
6. 将 Funnel 目标指向 `http://127.0.0.1:18094`，验证：
   - 管理面板 Basic Auth；
   - `/agent-api/*` 前缀剥离和 Agent Bearer；
   - 管理 API 与文件服务令牌链；
   - WebSocket、文件上传/下载和长请求超时。
7. 重启容器后验证 Funnel URL 不变、tailscaled 自动重连、public-router 和上游服务自动恢复。
8. 验证 UDP 3478/DERP 或实际 Tailscale 连接路径；若 UDP 被阻断，确认是否可通过 DERP TCP 443 中继维持可用。

### 9.3 Cloudflare Quick Tunnel 仅建议的临时验证方式

若后续获得明确授权，可在服务全部启动后用 Quick Tunnel 做短时验证，目标仍为：

```text
http://127.0.0.1:18094
```

验证重点应包括：

- cloudflared 版本、架构和后台进程；
- UDP 7844/QUIC 是否可用，或 HTTP/2 回退是否成功；
- 随机 URL 的日志提取、探活和本地状态更新；
- Basic Auth、Agent Bearer、文件代理和 WebSocket 是否经 Cloudflare 正常工作；
- 进程重启后新 URL 的发现与上游状态更新。

但不应把该随机 URL 写入长期 Worker、DNS 或平台配置作为最终入口。

---

## 10. 尚未验证的条件

1. **Tailscale 实际运行条件**：未安装二进制，未验证 `tailscaled` 启动、用户态网络、LocalAPI、登录、节点注册、MagicDNS、HTTPS 证书和 Funnel ACL。
2. **Tailscale UDP 与中继质量**：UDP 3478 STUN 超时；真实 DERP、UDP 出站、NAT 映射和断线重连未验证。
3. **Cloudflare 实际隧道行为**：未安装 `cloudflared`，未验证 Quick Tunnel 创建、URL 输出、QUIC/UDP 7844、HTTP/2 回退、断线重连和进程退出行为。
4. **端到端业务链路**：本轮 `18094` 及上游服务未监听，未验证 Basic Auth、Agent Bearer、管理 API、文件服务、上传下载、WebSocket 和错误码透传。
5. **容器重启与自动恢复**：无 Docker/K8s/systemd 访问能力，无法确认 restart policy、挂载卷、入口脚本、崩溃拉起和全量服务启动顺序。
6. **Tailscale 状态持久化**：未确认 `TS_STATE_DIR` 或等价状态目录是否在容器重启后保留。
7. **端口绑定语义**：`127.0.0.2:443` 的归属和 tailscaled 实际绑定地址未确认；`8443` 虽当前空闲，但仍需部署时验证。
8. **代理环境影响**：代理相关环境变量的具体值和对隧道守护进程的影响未检查，避免在报告中暴露可能的凭据。
9. **Cloudflare Quick Tunnel 状态更新**：现有 MVP1.6 watchdog 面向 Pinggy 主机名和 Worker 更新；尚未实现或验证 Quick Tunnel 随机地址的安全本地状态更新。
10. **正式运行环境一致性**：若生产服务不在当前执行容器中，需要在目标主机/容器重新执行系统、权限、端口、网络、重启和服务存活检查。

---

## 附：主要官方依据

- Tailscale Funnel 官方文档：<https://tailscale.com/docs/features/tailscale-funnel>
- Tailscale Funnel CLI 文档：<https://tailscale.com/docs/reference/tailscale-cli/funnel>
- Tailscale 容器配置参数（`TS_USERSPACE`、`TS_STATE_DIR` 等）：<https://tailscale.com/docs/features/containers/docker/docker-params>
- Cloudflare Quick Tunnels 官方文档：<https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/>
- Cloudflare Tunnel Setup（7844 端口与 Quick Tunnel 限制）：<https://developers.cloudflare.com/tunnel/setup/>

本轮调查到此停止，未进行实际部署。
