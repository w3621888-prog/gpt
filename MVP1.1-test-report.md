# MVP1.1 测试报告（真实监控面板）

- 日期：2026-12-25（Asia/Shanghai）
- 环境：云主机 Linux，Python 3.12（`/opt/python3.12/bin/python3`）、Node/Vite 5.4.21、Chromium（`/usr/local/bin/chromium`）+ Playwright
- 被测对象：`apps/system-monitor`（127.0.0.1:18085）、边缘代理（127.0.0.1:18092）、前端 dev（127.0.0.1:18091）、公网 HTTPS 隧道
- 结论：**通过**。API 认证/方法矩阵、系统指标交叉核对、浏览器交互（16 项）、8 页双宽度布局、生产构建均通过；发现的 4 个缺陷已修复并复测

---

## 1. 测试范围与方法

1. 接口层：curl 对 6 个受保护端点做无/错/正确令牌矩阵，对写方法做 405 矩阵，校验统一信封字段。
2. 数据正确性：将 API 值与 `free`、`df`、`/proc/meminfo`、`/proc/uptime`、手动 `/proc/stat` 差分等系统来源交叉核对。
3. 浏览器层：Playwright 驱动 Chromium，经 18092 带 Basic 凭据访问，验证渲染、5s 轮询、暂停/恢复/手动刷新、失败保留旧数据、错误条、状态徽标、控制台错误。
4. 布局层：390×844 移动视口与 1280×900 桌面视口，对全部 8 条路由检测横向溢出并截图。
5. 构建层：`npm run build`（`tsc` 严格类型检查 + Vite 生产构建）。
6. 回归层：P1–P5 两个 SQLite 哈希、P1–P3 端口/进程、平台配置与既有文件 mtime/哈希。

---

## 2. 接口测试结果

### 2.1 认证矩阵（18085 直连）

| 端点 | 无 Token | 错误 Token | 正确 Token |
| --- | --- | --- | --- |
| overview/cpu/memory/disk/network/services | 401 | 401 | 200（6/6） |

- 401 均返回 `{"error":{"code":"unauthorized",...}}` 与 `WWW-Authenticate: Bearer`。
- 未知路径 404；`POST/PUT/DELETE/PATCH overview` 均 405（`Allow: GET`）。
- `/health` 公开 200：`{"status":"ok","service":"system-monitor","version":"1.1.0"}`。
- 6 个端点 JSON 可解析，信封含 `schema_version/endpoint/collected_at/generated_at/source/sampling_interval_seconds/data`；overview 含 cpu/memory/disk/network/system/services 六段。

### 2.2 边缘与公网

| 用例 | 结果 |
| --- | --- |
| 18092 无 Basic 访问系统 API | 401 |
| 18092 错误 Basic | 401 |
| 18092 正确 Basic 系统 API / 首页 | 200 / 200 |
| 公网无认证系统 API | 401 |
| 公网正确 Basic 系统 API / 首页 | 200 / 200 |
| 系统 API 响应缓存头 | `Cache-Control: no-store` |

---

## 3. 真实指标交叉核对（重启后复测）

| 指标 | API 实测 | 系统参考 | 结论 |
| --- | --- | --- | --- |
| 内存总量 | 8,523,505,664 B | `free -b` 与 `/proc/meminfo` MemTotal 完全一致 | 一致 |
| 内存已用/可用 | used 1,052,422,144 / available 7,471,083,520，usage 12.3% | 同一时刻 `free` available 7,549,771,776；used 差值来自 buff/cache 与采样漂移 | 量级一致 |
| `/home/user` 容量 | total 10,995,116,277,760 B；used 859,545,600 B | `df -B1 /home/user` total 完全相同，used 完全相同 | 一致 |
| `/` 容量 | total 10,464,022,528 B；used 89,108,480 B | `df -B1 /` total 完全相同，used 完全相同 | 一致 |
| 运行时间 | uptime 1750.09s | `/proc/uptime` 1750.19s（取数时刻不同，差 <1s） | 一致 |
| CPU 使用率 | 1.0%（低负载） | 手动两次 `/proc/stat` 差分同为低个位数量级（采样窗口不同） | 量级一致 |
| 网络速率 | 空闲时刻接近 0；活跃样本有收发 bps | 与 `/proc/net/dev` 相邻差分同量级；`lo` 不计入合计 | 机制有效 |
| 时区 | `Asia/Shanghai (UTC+08:00)` | `/etc/timezone=PRC`（IANA 别名）、偏移 +08:00 | 一致 |
| 服务探测 | api/website/file-service=stopped；frontend/auth-proxy=running | 与 18082/3/4 无监听、18091/18092 监听一致 | 一致 |

磁盘 `hpvs_fs`、`overlay` 均标记 `is_virtual=true` 并附中文容量说明，未把分配容量表述为物理盘。

---

## 4. 浏览器交互测试（Playwright，经 18092）

脚本：`/tmp/mvp11_interaction.py`（结果 `/tmp/mvp11_interaction_result.json`）。最终一轮 **16/16 PASS，无 pageerror**。

| # | 用例 | 结果 |
| --- | --- | --- |
| 1 | 真实数据徽标渲染（≥4 处） | PASS（8 处） |
| 2 | 服务状态表渲染（含 “MVP1 Basic Auth Proxy”） | PASS |
| 3 | 监听地址无端口重复（不出现 `18092:18092`） | PASS |
| 4 | 磁盘虚拟容量中文说明展示 | PASS |
| 5 | 演示数据区块保留并标注 | PASS |
| 6 | 5 秒自动刷新：overview 请求数增加 | PASS（2→3） |
| 7 | “最后成功更新”精确到秒且随刷新变化 | PASS（12:21:29→12:21:34） |
| 8 | 暂停后 6.5s 内无新 overview 请求 | PASS（0） |
| 9 | 暂停状态徽标“已暂停” | PASS |
| 10 | 恢复后立即发起一次请求 | PASS |
| 11 | 手动“立即刷新”触发请求 | PASS |
| 12 | 阻断接口后显示错误条 `.dashboard-error` | PASS |
| 13 | 失败时保留上一次成功数据（CPU 卡片文本不变） | PASS |
| 14 | 失败提示“可能已过期” | PASS |
| 15 | 390px Dashboard 无横向溢出 | PASS（390/390） |
| 16 | 390px 文件页演示标记 + 无横向溢出 | PASS |

失败保留旧数据的视觉证据：`reports/screenshots/mvp11-dashboard-error-retained.png`（红色错误条 + 旧指标继续展示 + 顶栏“连接异常”）。

---

## 5. 布局与多页测试

### 5.1 全路由横向溢出扫描（390px 与 1280px）

8 条路由（dashboard/files/projects/applications/agents/tasks/logs/settings）在两种宽度下 `scrollWidth == clientWidth`，**全部 ok**，无横向溢出。

### 5.2 演示数据标注

- Dashboard：同时存在“真实数据”与“演示数据”（资源计数/最近操作区块）。
- 其余 7 页：均存在“演示数据”，且无“真实数据”徽标，符合“仅 Dashboard 接入真实接口”的范围。

### 5.3 截图证据（`preview/admin-panel-mvp1/reports/screenshots/`）

| 文件 | 内容 |
| --- | --- |
| `mvp11-dashboard-desktop.png` | 1280 宽整页：4 资源卡、系统信息、文件系统、服务状态、演示区块 |
| `mvp11-dashboard-mobile-390.png` | 390 宽 Dashboard 首屏（单列、秒级更新时间） |
| `mvp11-files-mobile-390.png` | 390 宽文件页（演示数据标注、工具栏换行） |
| `mvp11-dashboard-error-retained.png` | 接口失败时错误条 + 旧数据保留 |
| `public-mobile-*.png`（8 张） | 经公网 HTTPS 的 390px 八页冒烟截图（修复前一轮，favicon 404/503 为既有无关噪声） |

> 说明：`scripts/mobile-smoke.py` 公网冒烟 8 页全部渲染、`fatal_errors=0`、`failed_requests=0`；仅有的 3 条非致命控制台错误均为 `favicon.ico` 404/503（既有现象，与本轮功能无关）。修复窄屏溢出后，已用本地 18092 对全部 8 页复测通过。

---

## 6. 构建结果

```
> tsc && vite build
vite v5.4.21 building for production...
✓ 1601 modules transformed.
dist/index.html                   0.44 kB │ gzip:  0.34 kB
dist/assets/index-Cg67efQw.css   17.12 kB │ gzip:  3.85 kB
dist/assets/index-koNDDIKu.js   237.87 kB │ gzip: 71.06 kB
✓ built in 4.53s
```

无 TypeScript 错误，未新增依赖。

---

## 7. 缺陷与修复记录（均已复测关闭）

| # | 现象 | 根因 | 修复 |
| --- | --- | --- | --- |
| D1 | 服务表监听地址显示 `127.0.0.1:18082:18082`（端口重复） | 前端在已含端口的 `listen_address` 后又拼接 `:port` | 优先原样显示 `listen_address`；为空才用 `host:port`；都无则 `—` |
| D2 | “最后成功更新”只到分钟，5s 刷新在同一分钟内看不出变化 | `formatDateTime` 输出 `HH:mm` | 新增 `formatDateTimeSeconds`（`HH:mm:ss`）并用于 Dashboard |
| D3 | 390px 整页横向溢出（scrollWidth 548/554） | 网格/卡片子项默认 `min-width:auto`，长主机名与宽表格把轨道撑破；信息列表在窄屏 shrink-to-fit 不换行 | 网格子项/卡片/表格容器 `min-width:0`、`table-wrap` 约束与内部滚动；信息列表窄屏纵向堆叠、`dd` 宽度 100% 且 `overflow-wrap:anywhere`；文件页工具栏换行 |
| D4 | 系统时区显示 `+08` | 容器 `tzname()` 为固定偏移，`/etc/timezone=PRC` 未被利用 | 后端优先读 `/etc/timezone`（PRC→Asia/Shanghai），其次合法 `TZ`，输出 `Asia/Shanghai (UTC+08:00)` |
| D5 | 桌面端资源卡标签“CPU 使用率”被折成两行 | 标签行 flex 文本可折行 | 标签行 `white-space:nowrap`、徽标 `flex:none` |

---

## 8. 回归与不越界核查

- 两个 SQLite 数据库 SHA-256 与实施前完全一致，mtime 未变（见安全报告）。
- P1–P3 端口 18082/18083/18084 全程无监听、进程未被操作；18091（PID 1342）未重启；监控服务与代理仅按各自 PID 脚本启停。
- 未修改平台 Caddy/Nginx/Supervisor/gost，未使用 `pkill/killall`，未做数据库迁移。

---

## 9. 未覆盖项与局限（如实说明）

1. 未做真实手机/移动网络/真机触控测试；390px 为 Chromium 移动视口模拟。
2. 公网免费隧道约 60 分钟过期、URL 会变；长期稳定性需固定域名与正式证书。
3. P1–P3 未启动，服务表三项 `stopped` 为真实探测结果；未验证它们启动后的联动（本轮被明确禁止启停）。
4. CPU 首次采样 `usage_percent=null`（无基线），第二次起有值，属预期。
5. 未做高并发压测、长时间稳定性 soak test 与安全渗透测试；监控服务仅回环 + 边缘 Basic，风险面可控但非生产级多用户体系。
6. 其余 7 页仍为 Mock，仅强化“演示数据”标识，未接入真实接口。

---

## 10. 验收结论

本轮 11 项核心诉求（真实指标接入、5s 自动刷新、暂停/恢复/手动、失败保留旧数据并提示、后台降频、其余页醒目标注、独立只读认证 API、无 shell/文件/环境泄漏、公网 HTTPS+Basic、三份报告、P1–P5 不回归）均已落地并有上述证据支撑。已知局限均为环境约束或后续增强项，不影响 MVP1.1 验收。
