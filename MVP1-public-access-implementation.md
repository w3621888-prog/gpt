# MVP1 公网访问打通实施报告

- 生成时间：2026-12-25 11:31（UTC+8）
- 项目：Personal Cloud / MVP1 管理面板
- 本轮目标：让手机浏览器经公网 HTTPS 访问 `127.0.0.1:18092` Basic Auth 代理，再进入 `127.0.0.1:18091` MVP1 前端。

## 1. 本轮结论

已在 VM 外部网络视角下获得可建立 HTTPS 连接、可完成 Basic Auth 并加载八个页面模块的临时公网入口。当前采用的是 **Pinggy 免费 SSH 反向隧道**，不是平台原生入口，也不是生产级稳定域名方案。

当前记录的主入口：

- `https://gdktk-14-103-216-0.free.pinggy.net`

同一隧道还分配过 `.link` 备用域名：

- `https://modzz-14-103-216-0.run.pinggy-free.link`

注意：

1. Pinggy 免费层明确提示隧道约 60 分钟到期；到期或异常退出后，用户态守护进程会重连，但**新域名会变化**，最新地址以 `preview/admin-panel-mvp1/runtime/tunnel/public-url.txt` 和状态脚本输出为准。
2. 免费隧道在普通浏览器中可能先显示一次 Pinggy 提示页，需要点击 “Enter site” 后才进入 MVP1 Basic Auth。
3. 本轮没有真实手机设备或移动网络环境，因此**不能宣称真实手机访问已验收通过**；已完成的是 VM 内 iPhone 移动视口模拟和 VM 外部网络 curl 验收。
4. 该入口适合本轮临时演示和验证；长期稳定使用仍建议改用平台原生 Web 入口、Cloudflare 命名隧道或用户自有域名/付费隧道。

## 2. 实际服务拓扑

```text
手机或桌面浏览器
        │
        │ HTTPS（TLS 在 Pinggy 边缘终止）
        ▼
Pinggy 公网域名
        │
        │ SSH 反向隧道，仅回源到 127.0.0.1:18092
        ▼
MVP1 Basic Auth 代理（127.0.0.1:18092）
        │ 认证通过后转发
        ▼
MVP1 Vite 前端（127.0.0.1:18091）
```

隧道没有直接指向 `18091`。`18091` 和 `18092` 均保持仅监听 `127.0.0.1`，没有绑定 `0.0.0.0`。

## 3. 方案选择过程

### 3.1 平台原生入口

已检查当前 VM 上可只读查看的平台 Caddy、AIO Nginx、端口代理配置和环境变量名称。未发现可由 MVP1 自助开通、带真实外部域名、自动证书和访问认证的完整原生 Web 入口。

平台配置未被修改：

- `/etc/mcp-vm/Caddyfile`
- `/opt/gem/nginx-server-port-proxy.conf`
- `/opt/gem/nginx-server-active.conf`

未知主机名访问平台边缘时会被拒绝，因此没有猜测或伪造平台域名。

### 3.2 Cloudflare Tunnel

已下载官方 `cloudflared` 到 MVP1 独立运行目录，版本为 `2026.12.2`。免账号 Quick Tunnel 本轮先后遇到 `429` 和 `503`，未获得可用的 `trycloudflare.com` 地址。

命名 Cloudflare Tunnel 还需要以下任一用户侧条件：

- Cloudflare 账号授权；
- 隧道 Token；
- 自有域名和 DNS 管理权限。

本轮没有编造凭据，也没有尝试绕过登录或授权。

### 3.3 localhost.run

localhost.run 免账号 SSH 隧道曾成功分配 HTTPS 地址并完成认证访问，但免费层在连续请求时出现明显限速、域名轮换和 “slowed by 60 seconds” 提示。为避免把不稳定入口作为最终交付，本轮改用 Pinggy 做即时验证；localhost.run 的密钥和脚本仍保留在 MVP1 独立目录中，但当前未运行。

### 3.4 Pinggy 免费 SSH 隧道

Pinggy 免账号 SSH 隧道可直接分配 HTTPS 地址，且能透传 HTTP Basic Auth。它满足本轮“先获得可实际使用的公网 HTTPS 入口”的优先实施目标，但存在免费层到期、随机域名、浏览器提示页和无 SLA 限制。

## 4. 新增和使用的脚本

所有新增内容均限制在 `preview/admin-panel-mvp1/` 下，未修改平台 Caddy、Nginx、Supervisor、防火墙或安全组。

### 4.1 Pinggy 隧道

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1

# 启动用户态守护进程
./scripts/pinggy-tunnel-start.sh

# 查看守护进程、隧道、本机端口和公网认证状态
./scripts/pinggy-tunnel-status.sh

# 停止隧道和守护进程；只按本目录 PID 文件停止
./scripts/pinggy-tunnel-stop.sh
```

- 守护脚本：`scripts/pinggy-tunnel-watchdog.sh`
- 启动脚本：`scripts/pinggy-tunnel-start.sh`
- 停止脚本：`scripts/pinggy-tunnel-stop.sh`
- 状态脚本：`scripts/pinggy-tunnel-status.sh`
- 隧道日志：`logs/pinggy.log`
- 守护进程 PID：`logs/pinggy-watchdog.pid`
- SSH 隧道 PID：`logs/pinggy.pid`
- 当前公网地址：`runtime/tunnel/public-url.txt`
- 全部候选域名：`runtime/tunnel/pinggy-urls.txt`

守护进程会在 SSH 退出、公网健康检查连续失败或本机 `18091/18092` 异常时尝试恢复。它是用户态进程，不接管平台 Supervisor，也不能保证 VM 重启、容器重建或会话销毁后的持久化。

### 4.2 公网验收和移动视口冒烟

```bash
# 从 VM 经公网域名验证 TLS、Basic Auth、静态资源、深路径和八个页面模块
./scripts/public-access-check.sh

# 使用 iPhone 移动视口在 VM 内渲染八个页面；不是真实手机测试
python3 scripts/mobile-smoke.py
```

验收结果和截图保存在：

- `logs/public-access-check.latest.txt`
- `logs/mobile-smoke.latest.json`
- `reports/screenshots/public-mobile-*.png`

### 4.3 MVP1 本机服务

前端和认证代理使用项目既有脚本恢复：

```bash
./start.sh
./scripts/auth-proxy-start.sh
./scripts/auth-proxy-stop.sh
./stop.sh
```

本轮没有使用 `pkill`、`killall`、sudo、防火墙变更或大范围进程终止。

## 5. 部署过程摘要

1. 确认 `18091`、`18092` 仅绑定回环，Basic Auth 代理仍为现有认证层。
2. 发现 MVP1 前端和代理进程曾退出，使用项目既有脚本恢复。
3. 依次尝试平台原生入口、Cloudflare Quick Tunnel、Serveo、localhost.run 和 Pinggy。
4. 选定 Pinggy 作为本轮可立即验证的临时公网入口，回源目标固定为 `127.0.0.1:18092`。
5. 增加用户态启动、停止、状态检查、日志和异常恢复脚本。
6. 完成公网 TLS、未认证、错误凭据、正确凭据、静态资源、深路径和八个页面模块检查。
7. 使用 Playwright/Chromium 完成 iPhone 移动视口渲染冒烟；真实手机验证仍未完成。
8. 校验 P1-P5 受保护文件哈希基线，全部为 `OK`。

## 6. 持续运行能力的真实边界

当前守护进程可处理以下情况：

- SSH 隧道进程异常退出后自动重连；
- 公网健康检查连续失败后重建隧道；
- 本机认证代理或前端无响应时，尝试调用既有启动脚本恢复；
- 停止脚本按 PID 文件关闭本目录启动的进程。

当前不能声称已经实现以下能力：

- VM 重启后的自动启动；
- 容器重建后的配置、密钥或隧道持久化；
- 跨用户会话的系统级服务托管；
- 免费域名长期不变；
- 免费隧道带宽、可用性或 SLA 保证。

若需要生产级持续访问，应在用户提供 Cloudflare 命名隧道 Token/账号、自有域名，或平台提供受保护 Web 入口后，切换到稳定方案。

## 7. 相关报告

- `MVP1-public-access-security.md`：认证、TLS、暴露范围、剩余风险和撤销方法。
- `MVP1-mobile-access-acceptance.md`：本机、公网、移动视口和真实手机验收结果。
