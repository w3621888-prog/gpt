# MVP1 公网访问安全报告

- 生成时间：2026-12-25 11:31（UTC+8）
- 当前临时入口：`https://gdktk-14-103-216-0.free.pinggy.net`
- 回源目标：`127.0.0.1:18092` Basic Auth 代理
- 禁止事项：未关闭 Basic Auth，未把 `18091/18092` 绑定到 `0.0.0.0`，未修改平台 Caddy/Nginx/Supervisor、防火墙或安全组。

## 1. 认证方式

公网入口后方保留现有 HTTP Basic Auth：

- 未携带凭据：HTTP `401 Unauthorized`
- 错误凭据：HTTP `401 Unauthorized`
- 正确凭据：HTTP `200 OK`，可访问 MVP1 八个页面模块
- 认证域：`Personal Cloud MVP1`

凭据保存在 VM 用户目录下的独立文件中：

- 路径：`~/.personal-cloud-mvp1/auth.env`
- 目录权限：`700`
- 文件权限：`600`
- 报告、日志、聊天记录和 Git 仓库均不写入密码明文。

Basic Auth 代理是现有认证层，但不是完整公网安全边界。本轮已确认隧道只回源到 `18092`，没有把 `18091` 直接发布到公网。

## 2. HTTPS 验证结果

当前 Pinggy 域名的 TLS 证书检查结果：

- 证书主题：`CN = gdktk-14-103-216-0.free.pinggy.net`
- 签发者：`C = CN, ST = Beijing, L = Beijing, O = volcengine, CN = alb-outbound-gateway CA`
- 有效期：`2026-12-25 02:27:56 GMT` 至 `2027-12-25 03:27:56 GMT`
- `curl` TLS 校验结果：`ssl_verify_result=0`
- 未认证响应包含：`WWW-Authenticate: Basic realm="Personal Cloud MVP1"`
- 响应头包含：`cache-control: no-store`、`x-frame-options: SAMEORIGIN`

这证明从 VM 外部网络访问时使用了有效 TLS 证书和 HTTPS 连接；但 TLS 终止发生在 Pinggy 边缘，因此 Basic Auth 凭据会经过第三方隧道服务商。

## 3. 公网暴露范围

当前公网入口仅能访问：

- Pinggy 分配的 HTTPS 域名；
- 反向隧道回源到的 `127.0.0.1:18092`；
- Basic Auth 代理允许转发的 MVP1 前端静态资源、SPA 路由和前端模块。

未开放：

- `127.0.0.1:18091` 的直接公网访问；
- 任意主机文件访问；
- 任意 Shell 执行；
- 未实现的管理能力；
- 平台原有 Caddy、Nginx、Supervisor 配置变更；
- 防火墙、安全组或系统级网络变更。

本机监听检查显示：

```text
127.0.0.1:18091  node
127.0.0.1:18092  node
```

两者均不是 `0.0.0.0` 监听。

## 4. 第三方隧道风险

Pinggy 免费层是本轮临时方案，剩余风险包括：

1. **第三方 TLS 终止**：Pinggy 边缘可看到 HTTPS 明文请求，包括 Basic Auth 凭据。
2. **免费层限制**：约 60 分钟到期、随机域名、带宽和可用性无 SLA。
3. **浏览器提示页**：普通浏览器首次访问可能需要点击 “Enter site”；这不是 MVP1 自身认证，不能替代 Basic Auth。
4. **域名轮换**：隧道重连后域名可能变化，旧地址可能失效。
5. **日志与审计**：第三方服务商可能记录连接元数据或请求日志；本轮无法替用户验证其日志保留策略。
6. **凭据强度**：Basic Auth 只能证明“知道凭据者可访问”，不能替代多因素认证、IP 限制、审计和完整后端授权。
7. **前端仍是 Mock 演示**：MVP1 当前页面明确标注演示数据；本轮没有把它扩展为真实主机管理、文件系统或命令执行能力。

因此，该入口适合临时演示和本轮连通性验证，不建议作为长期生产管理入口。

## 5. 秘密和运行文件保护

已将 MVP1 独立运行目录和日志目录加入 `.gitignore`：

```gitignore
logs/
runtime/
```

以下文件只保存在 VM 本地，不进入报告或 Git：

- Basic Auth 凭据文件；
- localhost.run SSH 私钥；
- 隧道 PID、URL、日志和运行状态；
- 任何 Token、密码或私钥内容。

报告和验收日志均未输出密码明文。

## 6. 关闭入口和撤销访问的方法

### 6.1 立即关闭公网入口

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1
./scripts/pinggy-tunnel-stop.sh
```

该脚本按本目录记录的 PID 停止 Pinggy 守护进程和 SSH 隧道，不使用 `pkill` 或 `killall`。停止后公网域名应无法继续访问回源服务。

如还保留 localhost.run 密钥但未运行，可删除其本地私钥和已知主机文件：

```bash
rm -f runtime/tunnel/localhostrun_ed25519 \
      runtime/tunnel/localhostrun_ed25519.pub \
      runtime/tunnel/lhr-known-hosts
```

### 6.2 撤销 Basic Auth 访问

Basic Auth 凭据保存在 `~/.personal-cloud-mvp1/auth.env`。轮换或撤销时：

1. 停止公网隧道；
2. 修改 `auth.env` 中的 Basic Auth 密码或用户名；
3. 重启 `18092` 认证代理；
4. 用新凭据验证 `401` 和 `200`；
5. 确认旧凭据不再可访问。

本轮不展示当前密码，也不在报告中记录。

### 6.3 长期稳定入口的安全建议

- 优先使用平台原生受保护 Web 入口，或用户自有 Cloudflare 命名隧道和域名；
- 隧道只回源 `18092`，不要直接暴露 `18091`；
- 为管理面板使用强密码，并在条件允许时增加 IP 限制、访问审计和多因素认证；
- 不把隧道 Token、私钥或 Basic Auth 密码写入 Git、报告、聊天或普通日志；
- 不用免费随机域名承载长期生产管理面板。

## 7. P1-P5 保护基线

本轮对项目根目录下受保护文件执行哈希校验：

```bash
cd /home/user/personal-cloud
sha256sum -c preview/admin-panel-mvp1/reports/protected-baseline.sha256
```

校验结果为全部列出的 P1-P5 受保护文件 `OK`；`protected-baseline.sha256` 与 `protected-current.sha256` 内容一致。本轮没有修改历史正式服务、数据库、源码或平台托管配置。
