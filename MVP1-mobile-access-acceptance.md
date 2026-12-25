# MVP1 公网与手机访问验收报告

- 生成时间：2026-12-25 11:31（UTC+8）
- 公网入口：`https://gdktk-14-103-216-0.free.pinggy.net`
- 验收边界：VM 内外部网络 curl、VM 内移动视口模拟已完成；**真实手机、移动网络、真机证书弹窗和触控操作尚未验证**。

## 1. 验收结论

| 类别 | 结果 | 说明 |
|---|---:|---|
| 本机 `18091` 前端 | 通过 | 正确认证后可加载 MVP1 页面。 |
| 本机 `18092` 代理 | 通过 | 无凭据和错误凭据均返回 `401`；正确凭据返回 `200`。 |
| 公网 HTTPS 连接 | 通过 | TLS 证书校验通过，域名匹配。 |
| 公网 Basic Auth | 通过 | 无凭据、错误凭据返回 `401`；正确凭据返回 `200`。 |
| 公网静态资源和 SPA 深路径 | 通过 | 资源、模块和前端路由可经公网加载。 |
| 八个页面模块公网加载 | 通过 | 最近一次完整公网脚本为 28 项通过、0 项失败。 |
| VM 内 iPhone 移动视口模拟 | 通过 | 390×844、移动 UA、触摸和设备像素比 2；八个路由均渲染出标题。 |
| 真实手机浏览器验证 | **未完成** | 当前执行环境没有真实手机、移动网络或设备接管能力，不能虚报通过。 |
| 生产级持续运行 | **未验证** | 仅验证用户态守护和一次 SSH 重建；未验证 VM 重启、容器重建或跨会话持久化。 |

## 2. 本机访问测试

| 项目 | 预期 | 实际 |
|---|---|---|
| `127.0.0.1:18091` | 前端可访问 | 监听回环，正确认证链路下返回 MVP1 页面。 |
| `127.0.0.1:18092` 无凭据 | `401` | `401 Unauthorized`。 |
| `127.0.0.1:18092` 错误凭据 | `401` | `401 Unauthorized`。 |
| `127.0.0.1:18092` 正确凭据 | `200` | 返回 `Personal Cloud 管理面板 · MVP1（演示）`。 |
| 监听地址 | 仅 `127.0.0.1` | `18091`、`18092` 均未绑定 `0.0.0.0`。 |

## 3. 公网访问测试

完整脚本：

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1
./scripts/public-access-check.sh
```

最近一次完整结果：

```text
PASS=28 FAIL=0
```

覆盖内容包括：

- 公网 HTTPS 状态码和 TLS 校验；
- 无凭据 `401`；
- 错误凭据 `401`；
- 正确凭据 `200`；
- 首页 HTML 和前端标题；
- 静态资源；
- Vite 模块请求；
- SPA 深路径；
- 八个页面模块对应的前端路由。

当前证书事实：

- 主题：`CN = gdktk-14-103-216-0.free.pinggy.net`
- 签发者：`volcengine / alb-outbound-gateway CA`
- 有效期至：`2027-12-25 03:27:56 GMT`
- `curl` 校验：`ssl_verify_result=0`

Pinggy 免费层可能在普通浏览器首次打开时显示一次性提示页。移动冒烟脚本按真实用户路径点击 “Enter site” 后继续验证；该提示页不是 MVP1 登录页，也不能替代 Basic Auth。

## 4. 移动视口冒烟测试

脚本：

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1
python3 scripts/mobile-smoke.py
```

最终退出码为 `0`，结果为：

```text
fatal_errors=0
nonfatal_errors=1
failed_requests=0
```

唯一非致命项是浏览器自动请求 `favicon.ico` 得到 `404`；不影响八个页面渲染和功能模块加载。

| 路由 | 页面标题（h1） | 正文长度（字符） | 截图 |
|---|---|---:|---|
| `#/dashboard` | `Dashboard` | 994 | `reports/screenshots/public-mobile-dashboard.png` |
| `#/files` | `文件管理` | 489 | `reports/screenshots/public-mobile-files.png` |
| `#/projects` | `项目管理` | 1080 | `reports/screenshots/public-mobile-projects.png` |
| `#/applications` | `应用管理` | 958 | `reports/screenshots/public-mobile-applications.png` |
| `#/agents` | `Agent 管理` | 687 | `reports/screenshots/public-mobile-agents.png` |
| `#/tasks` | `任务` | 687 | `reports/screenshots/public-mobile-tasks.png` |
| `#/logs` | `日志` | 1104 | `reports/screenshots/public-mobile-logs.png` |
| `#/settings` | `设置` | 842 | `reports/screenshots/public-mobile-settings.png` |

移动视口截图显示窄屏顶部导航、卡片、进度条和中文内容可正常排版，没有出现明显横向溢出。该结果只代表 Chromium 移动模拟，不代表真实 iOS/Android 设备、移动网络、浏览器证书策略、Basic Auth 弹窗或触控手势全部通过。

## 5. 真实手机验证状态

**未完成。**

原因：

- 当前执行环境只有云主机 VM，没有可接管的真实手机；
- 没有移动网络、真机浏览器、系统证书弹窗或触控操作证据；
- 不能用 VM 内 `curl`、Playwright 移动视口或桌面浏览器结果替代真机验收。

用户需要在真实手机上完成以下步骤：

1. 打开当前最新公网 HTTPS 地址；
2. 若出现 Pinggy 提示页，点击 “Enter site”；
3. 在浏览器 Basic Auth 弹窗中输入既有 MVP1 凭据；
4. 确认证书警告不存在、页面标题正确；
5. 依次打开 Dashboard、Files、Projects、Applications、Agents、Tasks、Logs、Settings；
6. 检查手机竖屏布局、导航抽屉、滚动和触控点击。

如果免费隧道已到期或域名轮换，先在 VM 上运行：

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1
./scripts/pinggy-tunnel-status.sh
```

以 `runtime/tunnel/public-url.txt` 中的最新地址为准。

## 6. 稳定性和恢复测试

已验证：

- 用户态守护进程可在 SSH 退出后重连；
- 隧道异常后可能获得新的随机域名；
- 公网健康检查失败时会尝试重建；
- 停止脚本按 PID 文件关闭本目录启动的进程。

未充分验证：

- 认证代理被主动停止后，守护进程在 60 秒内自动恢复的能力曾未达标，后续由既有启动脚本恢复；因此不能宣称生产级自动恢复；
- VM 重启后是否自动启动未验证；
- 容器重建或工作区迁移后的持久化未验证；
- 免费隧道 60 分钟到期、限速和域名轮换仍会影响连续使用。

## 7. 未通过或未完成项目

| 项目 | 状态 | 原因 / 下一步 |
|---|---|---|
| 真实手机访问 | 未完成 | 需要用户用真实手机和移动网络验证。 |
| 长期稳定域名 | 未完成 | Pinggy 免费层会到期和换域名；需平台原生入口、Cloudflare 命名隧道或自有付费域名。 |
| 生产级自愈和重启持久化 | 未完成 | 当前仅用户态守护；未验证系统重启、容器重建和跨会话持久化。 |
| Cloudflare 命名隧道 | 未完成 | 缺少用户自己的账号授权、域名或 Token；未编造凭据。 |
| 平台原生公网入口 | 未发现可自助开通能力 | 未修改平台配置；如平台提供入口，应优先接入 `18092`。 |
| 真机多浏览器兼容 | 未完成 | 目前仅 Chromium 移动视口模拟。 |

## 8. 证据文件

- 公网验收：`logs/public-access-check.latest.txt`
- 移动冒烟结果：`logs/mobile-smoke.latest.json`
- 移动截图：`reports/screenshots/public-mobile-*.png`
- 隧道日志：`logs/pinggy.log`
- P1-P5 基线校验：`logs/p1-p5-baseline-check.latest.txt`
- 基线清单：`reports/protected-baseline.sha256`
- 当前清单：`reports/protected-current.sha256`

所有证据文件均不包含 Basic Auth 密码、隧道 Token、SSH 私钥或其他秘密明文。
