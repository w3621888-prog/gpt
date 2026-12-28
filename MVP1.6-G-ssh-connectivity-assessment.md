# MVP1.6-G：Minis Linux 虚拟机与 Personal Cloud 服务器 SSH 连通性调查

- 调查时间：2026-12-28 12:56–13:00（UTC+8）
- 调查范围：仅当前可访问的服务器执行环境；未登录 Minis 虚拟机，未执行实际远程登录。
- 本轮未修改 SSH、防火墙、Caddy、Nginx、Supervisor、Worker、KV 或 Pinggy 配置；未创建用户、密钥或隧道；未读取或输出 `UPDATE_SECRET` 明文。

## 1. 结论

**BLOCKED：当前不具备可验证、可安全使用的 SSH 连通条件。**

主要原因：

1. 当前服务器未安装、未运行 OpenSSH Server，也没有 SSH 监听端口。
2. 未确认服务器对 Minis 可路由的公网或内网地址；当前仅观察到链路本地地址，且未发现 Tailscale、ZeroTier 等覆盖网络。
3. 当前登录账号 `user`（UID/GID 1234）拥有 `(ALL) NOPASSWD: ALL` 权限，且大量用户态进程共用 UID 1234。即使后续打通网络和 SSH，以该账号登录也不满足最小权限和可靠隔离要求。

安全隔离维度同时存在 **PARTIAL/不足** 问题：网络层尚未证明可达，但主机权限隔离风险已经明确，不能在未收敛 sudo 和服务账号前开放 SSH。

## 2. SSH 服务状态

| 检查项 | 结果 |
|---|---|
| SSH 客户端 | 已安装：OpenSSH 8.9p1 Ubuntu-3ubuntu0.18，`/usr/bin/ssh`、`/usr/bin/ssh-keygen` 存在 |
| SSH 服务端软件包 | `openssh-server` 状态为 `unknown ok not-installed`，未安装 |
| `sshd` 进程 | 未发现 `sshd` 进程 |
| SSH 监听端口 | 当前可见监听套接字中未发现 22、2222、2200、22222 等 SSH 端口 |
| 服务端配置 | `/etc/ssh/sshd_config` 与 `/etc/ssh/sshd_config.d` 均不存在 |
| systemd 服务状态 | 当前 PID 1 不是 systemd，无法通过 `systemctl` 判断 SSH 服务状态；但软件包、进程和端口检查均未发现服务端 |
| 公钥认证策略 | **无法确认**。服务端未安装、未运行，且没有 `sshd_config`，不能把上游默认值视为本机已验证策略 |
| 当前用户默认授权密钥 | `~/.ssh/authorized_keys` 不存在；`~/.ssh` 下仅观察到 `known_hosts` 文件名，未读取其内容 |

当前可见的 TCP 监听主要是本地桌面、代理、Python 服务和 Caddy 等非 SSH 服务；其中部分套接字绑定 `*:8080`、`*:10900`、`*:10901`，但没有证据表明它们是 SSH 服务。

## 3. 监听地址、网络与防火墙

### 3.1 本机地址和路由

- 主机名：`vefaas-yjhm35cc-y4x8e612ia-dcouno04n7a9958c6af0-sandbox`
- `eth0` 观察到地址：`169.254.113.178/20`
- 默认路由：`169.254.112.1 dev eth0`
- 未观察到 RFC 1918 内网地址或全局公网地址。

`169.254.0.0/16` 属于链路本地地址，通常不能作为跨网络 SSH 端点；是否存在平台 NAT、端口映射或同一二层网络，需要平台网络信息确认，不能据此猜测。

### 3.2 公网 IP

- 两次外部 IP 查询均未成功：一次返回空响应，另一次返回 HTTP 503。
- 因此**当前服务器公网 IP 未能确认**，也不能证明其可被 Minis 直接访问。

### 3.3 防火墙与平台策略

- `ufw` 不可用。
- `nft` 命令不存在。
- `iptables -S` 因当前权限无法读取规则（`/run/xtables.lock` 权限拒绝）。
- 云平台安全组、NAT、VPC、网络 ACL 和入站放行策略无法从客户机内部完整确认。

因此，本轮只能确认“未获得主机防火墙规则读取权限”，**不能断言主机没有防火墙，也不能断言平台已放行 SSH**。

### 3.4 内网穿透/覆盖网络

- 未发现 `tailscale`、`zerotier-cli` 等客户端命令。
- 未观察到 Tailscale、ZeroTier 等命名的网络接口。
- 未发现可直接用于 SSH 的现成覆盖网络。

## 4. Minis 虚拟机连接条件

当前执行环境无法直接检查 Minis Linux 虚拟机，因此以下项目均为**未知**，不得猜测：

1. Minis 是否安装 OpenSSH 客户端及 `ssh-keygen`。
2. Minis 的源 IP、路由表、DNS 和出口网络。
3. Minis 到服务器候选地址、候选 SSH 端口的网络可达性。
4. Minis 是否已有独立 SSH 密钥身份，或是否允许生成新的专用密钥。
5. Minis 是否能通过平台内网、公网、NAT 映射或覆盖网络到达服务器。
6. 服务器端是否存在可供 Minis 使用的受限 SSH 账号；本轮未创建账号，也未发现相关证据。

需要 DeepSeek 在其环境中提供的非敏感信息包括：

- `ssh -V`、`which ssh-keygen` 的结果。
- Minis 的 `ip addr`、`ip route` 和出口 IP 类型（公网/NAT/内网/链路本地）。
- 到服务器候选 IP 和端口的路由或连通性诊断结果；诊断过程中不得提交密钥、密码或 Token。
- 是否已有专用 SSH 公钥，以及密钥指纹（不需要提供私钥）。
- Minis 侧是否允许使用独立账号、独立密钥和受限命令执行环境。

在这些信息缺失时，不能认定 Minis 已具备 SSH 连通条件。

## 5. 当前安全隔离能力

### 5.1 账号权限

当前账号信息：

- 用户：`user`
- UID/GID：`1234/1234`
- Shell：`/bin/bash`

`sudo -n -l` 显示：

```text
(user) NOPASSWD: ALL
```

即当前账号无需密码即可通过 sudo 执行任意命令。任何以该账号运行的 SSH 会话、被攻陷的用户态服务或恶意依赖，都可能直接获得 root 执行能力。

### 5.2 进程 UID 分布

当前可见进程的 UID 分布为：

- UID 1234：30 个进程
- UID 0：11 个进程
- UID 65534：1 个进程

UID 1234 的用户态进程包括 Caddy、MCP 服务、Python 服务、代理、桌面环境和 Chrome 等；root 进程包括 PID 1、runtime-agent、supervisord 和 nginx master，nginx worker 以 `nobody` 运行。

因此，不能简单表述为“所有服务都共用 UID 1234”：系统级守护进程仍有 root/nobody 分离。但**大量用户态业务、桌面和代理进程确实共用 UID 1234，且该 UID 可免密 sudo**，同 UID 进程之间无法形成可靠安全边界。

### 5.3 SSH 最小权限能力

本轮未发现以下隔离能力：

- 专用 SSH 用户或服务账号。
- 禁用密码登录、仅允许公钥认证的有效 `sshd` 配置。
- `AllowUsers`、`AllowGroups`、`AuthorizedKeysFile`、`ForceCommand`、受限 shell 或 chroot 等限制。
- 独立 SSH 密钥身份或密钥管理流程。
- 可限制 SSH 命令范围的 sudoers 策略。

本轮被禁止创建用户、导入密钥、修改 SSH 配置或建立隧道，因此这些能力没有被实施。

### 5.4 不修改平台服务时是否有安全捷径

未发现可直接启用的安全 SSH 方案：

- 安装 `openssh-server`、开放防火墙、创建用户或密钥均属于本轮禁止变更。
- 现有 Caddy、Nginx、Supervisor 等平台服务不能在本轮修改，也不能假定其可被安全地复用为 SSH 入口。
- 即使用户态临时 SSH 服务在未来被启动，它仍会以 UID 1234 运行；由于该账号拥有 `NOPASSWD: ALL`，它不能解决当前的权限隔离缺陷。

## 6. 敏感信息处理

- 服务器密钥文件 `/home/user/personal-cloud/config/secrets/cloudflare_worker_update_secret.txt` 存在，元数据显示权限为 `600`、属主为 `user:user`；本轮未读取文件内容，也未在报告或聊天中输出密钥。
- 未接收、要求或使用 Cloudflare API Token。
- 未修改 Worker、KV、Pinggy 或任何平台配置。

## 7. 建议的下一步方案

**当前不建议建立 SSH 连接。** 建议按以下顺序进入独立变更窗口：

1. **先补齐网络事实**
   - 确认服务器真实公网/内网地址、NAT 与端口映射、平台安全组和主机防火墙策略。
   - 由 DeepSeek 提供 Minis 侧网络、路由和 SSH 客户端信息。
   - 不使用链路本地地址作为跨环境 SSH 端点，除非平台明确证明其可达。

2. **先收敛主机权限，再开放 SSH**
   - 取消或收窄 `user` 的 `NOPASSWD: ALL`，改为精确命令级 sudo 规则。
   - 为 Caddy、应用服务和 SSH 访问分别建立独立低权限账号。
   - SSH 账号不得拥有 sudo，不得复用管理员账号。

3. **若未来启用 SSH，采用最小权限配置**
   - 仅允许专用密钥认证，禁用密码认证。
   - 使用独立 SSH 密钥和专用 `authorized_keys`。
   - 配置 `AllowUsers`、来源 IP 限制、登录审计和失败连接告警。
   - 如业务只需要执行固定操作，优先使用 `ForceCommand`、受限命令或专用自动化身份，而不是开放交互式 shell。

4. **评估免入站 SSH 的替代路径**
   - 如果目标只是把服务器本地 `UPDATE_SECRET` 安全更新到 Cloudflare Worker，应优先考虑服务器本地读取密钥后通过受控、短期凭据或批准的秘密分发机制完成更新。
   - 不建议把密钥明文复制到 Minis、聊天记录或未加密的远程会话中；具体替代方案需另行评审，本轮不实施。

5. **下一轮调查门槛**
   - 服务器端确认 SSH 服务、防火墙、网络地址和专用账号方案。
   - Minis 端确认客户端、路由、密钥身份和受限访问方式。
   - 两边均满足“网络可达 + 密钥认证 + 最小权限 + 审计可追溯”后，才可将结论从 `BLOCKED` 调整为 `PASS` 或 `PARTIAL`。
