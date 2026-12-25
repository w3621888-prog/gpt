# MVP1 外部访问配置说明

- 适用目录：`/home/user/personal-cloud/preview/admin-panel-mvp1/`
- 适用版本：MVP1（Mock 演示面板，`VITE_USE_MOCK=true`，无真实后端请求）
- 本说明只覆盖**本机已实施**的认证代理与**待开通**的外部访问路径；不包含任何明文密码。

---

## 1. 数据流与组件

```text
手机浏览器（HTTPS）
        │  ① 平台边缘 / 安全隧道（待开通，本轮未改）
        ▼
127.0.0.1:18092  认证代理（scripts/auth-proxy.mjs，HTTP Basic Auth，仅回环）
        │  认证通过后反代（含 WebSocket 升级）
        ▼
127.0.0.1:18091  Vite 预览服务（PID 8969，仅回环，未改动）
        │
        ▼
     静态 SPA（Mock 数据，无真实 API）
```

- 18091：原有 Vite 预览，保持仅本机回环，**不要**直接对外。
- 18092：本轮新增的认证入口，是外部访问应指向的目标。
- 外部 HTTPS 终止、域名、端口映射、SSO 均由平台边缘或授权隧道提供；本 VM 内没有可独立完成的公网入口。

---

## 2. 本机操作

### 2.1 启动 / 停止 / 状态

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1

./scripts/auth-proxy-start.sh     # 启动 18092；首次自动生成凭据
./scripts/auth-proxy-stop.sh      # 按 logs/auth-proxy.pid 停止，不使用 pkill
./scripts/access-check.sh        # 8 项本地安全验收，期望全部 PASS

ss -tlnp | grep -E '18091|18092'  # 确认两者都只在 127.0.0.1
tail -f logs/auth-proxy.log       # 脱敏访问日志（无 query、无 Authorization）
```

### 2.2 访问账号

- 凭据文件：`~/.personal-cloud-mvp1/auth.env`（目录 0700、文件 0600，位于 Web 根目录之外）。
- 查看账号（仅在本机执行，勿粘贴到聊天/报告/日志）：

```bash
cat ~/.personal-cloud-mvp1/auth.env
```

- 浏览器登录：用户名/密码即该文件中的 `MVP1_AUTH_USER` / `MVP1_AUTH_PASS`。
- 轮换：停止代理 → 删除该文件 → 重新启动（自动生成新随机密码）；或启动前导出 `MVP1_AUTH_USER`、`MVP1_AUTH_PASS`。
- 改监听端口：`MVP1_AUTH_PORT=18093 ./scripts/auth-proxy-start.sh`（先停旧实例）。
- 改上游：`MVP1_UPSTREAM=http://127.0.0.1:18091 ./scripts/auth-proxy-start.sh`（一般无需改）。

### 2.3 验收脚本覆盖范围

`scripts/access-check.sh` 校验：上游 200、无凭据 401 与 Basic 挑战、错误凭据 401、正确凭据 200 且为面板、SPA 深路径回退、静态资源可加载、代理仅绑回环。脚本不打印密码。

---

## 3. 平台已有端口代理机制（调查结论，供开通时参考）

平台 AIO Nginx（`127.0.0.1:8079`）内置按子域名的端口代理：

```nginx
server_name ~^(?<port>\d+)-(.+)$;
location / { proxy_pass http://127.0.0.1:$port; ... }
```

- 本机实测：带 `Host: 18091-<后缀>` 请求 8079 可到达 18091（200）；未监听端口返回 502。
- 该 server 块**没有认证指令**；当前平台运行在无认证模式（`MCP_VM_AIO_AUTH=false`）。因此：
  - 对外目标应是 **18092（认证代理）**，让 Basic Auth 兜底；
  - 若平台能在边缘对该子域名启用 SSO/访问控制，建议与 Basic Auth 叠加。
- 真实外部主机名/后缀无法从 VM 内获得（环境变量、`/etc/hosts`、运行时配置均无面板域名；猜测 SNI 被边缘 403 拒绝）。需要平台侧签发并告知。

---

## 4. 两条可落地的外部访问路径（均需授权/配合）

### 路径 A：平台安全入口 / 端口映射（推荐）

1. 由平台/运维把 **18092** 纳入受保护 Web 应用入口或子域名端口映射，分配真实 `https://<主机名>/`。
2. 边缘启用 HTTPS 与（如支持）SSO/访问控制；确认回源到 18092 时保留 `X-Forwarded-Proto: https` 等头。
3. 手机首次打开时：先过平台登录（如有），再输入本面板 Basic Auth 账号。
4. 开通后按《MVP1-外部访问安全验收报告.md》第 5 节在真机复测。

需要用户/平台提供：外部域名或入口地址、HTTPS 证书（平台侧）、端口映射/SSO 开通权限。本轮**未**修改 Caddy/Nginx/Supervisor，也未改安全组。

### 路径 B：授权评估并部署安全隧道（备选）

仅在用户明确批准后执行；本轮未安装、未启动任何第三方隧道。

1. 选型与评估：如 cloudflared（自带 HTTPS 域名）或 frp（需自有域名/证书与公网中转），评估出网策略、账号/Token、费用与数据合规。
2. 隧道回源目标设为 `http://127.0.0.1:18092`，**不要**指向 18091，避免绕过 Basic Auth。
3. 隧道进程以普通用户运行、只做出站连接；不修改系统网络配置、不开放入站端口。
4. 拿到 HTTPS 地址后真机验收，并确认隧道日志不记录凭据。

需要用户授权：安装新依赖/二进制、提供隧道账号或域名证书、确认费用与合规。

---

## 5. 前端路径与代理兼容说明

- 当前 `vite.config.ts` 已设 `base: './'`，构建产物 `dist/index.html` 使用相对资源（`./assets/...`），适合“独立根域名/根 vhost”代理。
- 当前运行的是 dev 服务，入口 HTML 引用绝对路径 `/src/main.tsx`；在**根 vhost**（如 `https://18092-<token>.example.com/`）下正常。
- 若平台只能做**子路径前缀**代理（如 `https://<域名>/proxy/18092/`），需要让 Vite 以该前缀为 `base` 构建/启动，并核对：
  - `vite.config.ts` 的 `base`（可改为环境变量驱动，例如 `base: process.env.MVP1_BASE || './'`）；
  - 资源引用、HMR WebSocket 路径、`/api/v1` 前缀（Mock 模式下无真实请求，影响较小）；
  - 代理需正确改写 `X-Forwarded-Prefix`/`X-Forwarded-Proto`。
- 本轮未改动 `vite.config.ts`：因为已验证的平台机制是根 vhost 子域名代理，现有 `base` 已满足；如确定走子路径前缀，再做上述最小改动并重新构建/重启预览（仅重启本 MVP1 自己的进程，不影响其他服务）。

---

## 6. 安全边界（务必遵守）

- 不把 18091 直接绑到 `0.0.0.0` 或暴露公网；对外只暴露经过认证的 18092，且外层必须有 HTTPS。
- Basic Auth 仅保护 Mock 面板；**不**用于保护 `/vm/exec/api/*`、浏览器控制面或未来 Agent API。Agent API 需独立的令牌/签名/授权方案。
- 不在 URL query、日志、前端代码、报告中存放密码/Token/私钥。
- 不修改平台 Caddy/Nginx/Supervisor、防火墙/安全组、用户/sudoers/ACL；不使用 sudo 改系统配置；不使用 pkill/killall；不停止其他正式服务。
- 凭据文件仅存于本机用户目录；如怀疑泄露，删除该文件并重启代理即可轮换。

---

## 7. 故障排查

| 现象 | 排查 |
| --- | --- |
| 手机打不开外部地址 | 当前没有已开通的外部入口；先确认路径 A/B 是否已由平台/授权落实。VM 内无法自行获得公网域名 |
| 外部访问返回 401 | 认证代理生效，需输入 `~/.personal-cloud-mvp1/auth.env` 中的账号；若平台已有 SSO，先完成 SSO 登录 |
| 登录后页面空白/资源 404 | 多为子路径前缀与 `base` 不匹配，按第 5 节调整 `base` 与代理前缀改写 |
| 502 Bad Gateway | 上游 Vite（18091）未运行或被停止；用 `./scripts/start.sh` 恢复本预览（仅本目录进程） |
| 端口 18092 被占用 | 按脚本提示释放占用或改用 `MVP1_AUTH_PORT`；脚本不会强杀其他进程 |
| 本机 18091 仍可访问但外部不行 | 属预期：18091 仅回环；外部必须经 18092 与平台/隧道入口 |

---

## 8. 交付物清单（本轮新增）

- `scripts/auth-proxy.mjs`：Basic Auth 反向代理（HTTP + WebSocket）。
- `scripts/auth-proxy-start.sh` / `scripts/auth-proxy-stop.sh`：PID 管理的启停脚本。
- `scripts/access-check.sh`：本地安全验收脚本。
- `MVP1-外部访问实施报告.md`、`MVP1-外部访问安全验收报告.md`、本文件。
- 运行期产物：`logs/auth-proxy.log`、`logs/auth-proxy.pid`；凭据在 `~/.personal-cloud-mvp1/auth.env`（不在项目目录内）。
