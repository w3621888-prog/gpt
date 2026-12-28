# MVP1.6-I 本地服务与 Pinggy 隧道恢复报告

- 执行时间：2026-12-28 13:46–13:54（Asia/Shanghai，CST）
- 执行主机：`/home/user/personal-cloud`
- 本轮范围：恢复 MVP1.6-I 所需本地服务与 Pinggy 隧道，并完成本地/公网探活
- 明确未执行：更新 Cloudflare KV、调用 Worker 真实更新接口、读取或修改 `UPDATE_SECRET` 明文、修改 Worker 代码或部署版本、删除 Cloudflare 资源

## 最终结论

**PASS（本轮恢复与探活范围）**

必要本地服务、Agent edge proxy、public-router、Pinggy 隧道和 watchdog 均已恢复；本地回环探活与经新 Pinggy 地址的公网 HTTPS 探活均符合现有实现的预期。

保留边界：

- 未携带 Agent Bearer Token 时，Agent API 返回 `401`，证明路由、边缘白名单和后端认证门禁正常；本轮没有可用的 Agent 凭据文件，因此未执行认证成功的 `200` 用例，也未猜测或重置凭据。
- 本轮按要求未更新 Cloudflare KV 或 Worker，因此本地源站和 Pinggy 恢复不等同于 Worker 公网入口已经完成上游切换。

---

## 1. 启动前服务状态

### 1.1 端口状态

启动前检查的重点端口均未监听：

| 端口 | 服务 | 启动前状态 |
| --- | --- | --- |
| 18082 | 旧 API 服务 | 未监听 |
| 18083 | 旧静态网站 | 未监听 |
| 18084 | 文件服务 | 未监听 |
| 18085 | 系统监控 | 未监听 |
| 18086 | 管理 API / Agent API 上游 | 未监听 |
| 18091 | Vite 管理面板 | 未监听 |
| 18092 | Basic Auth 管理代理 | 未监听 |
| 18093 | Agent edge proxy | 未监听 |
| 18094 | public-router / Pinggy 本地目标 | 未监听 |

平台自身存在 `supervisord`、Caddy、Nginx 等进程，但其监听端口不属于本轮目标端口；未发现平台进程占用 18082–18086 或 18091–18094。本轮未修改平台 Caddy、Nginx、Supervisor 或其配置，也未使用 `systemctl`。

### 1.2 过期 PID 文件

启动前发现的 PID 文件均指向已退出进程：

| PID 文件 | 记录 PID | 进程状态 | 处理 |
| --- | ---: | --- | --- |
| `runtime/pid/api.pid` | 1093 | EXITED | 本轮未启动旧 API，保留现场 |
| `runtime/pid/website.pid` | 1103 | EXITED | 本轮未启动旧网站，保留现场 |
| `runtime/pid/file-service.pid` | 2483 | EXITED | 现有控制器识别为 stale，启动时按脚本逻辑清理 |
| `runtime/pid/management-api.pid` | 4217 | EXITED | 现有启动脚本识别为 stale，启动时清理 |
| `runtime/pid/system-monitor.pid` | 6122 | EXITED | 现有启动脚本识别为 stale，启动时清理 |
| `runtime/pid/agent-edge-proxy.pid` | 1767 | EXITED | 现有启动脚本识别为 stale，启动时清理 |
| `runtime/pid/public-router.pid` | 1861 | EXITED | 现有启动脚本识别为 stale，启动时清理 |
| `logs/pinggy-mvp15.pid` | 2003 | EXITED | 历史 MVP1.5 文件，未作为当前隧道使用 |
| `logs/pinggy-mvp15-watchdog.pid` | 1992 | EXITED | 历史 MVP1.5 文件，未作为当前 watchdog 使用 |
| `preview/admin-panel-mvp1/logs/preview.pid` | 3708 | EXITED | 历史预览进程，启动新实例时由现有脚本处理 |
| `preview/admin-panel-mvp1/logs/auth-proxy.pid` | 1500 | EXITED | 历史认证代理进程，启动新实例时由现有脚本处理 |
| `preview/admin-panel-mvp1/logs/pinggy.pid` | 16598 | EXITED | 历史预览隧道，未使用 |
| `preview/admin-panel-mvp1/logs/pinggy-watchdog.pid` | 16586 | EXITED | 历史预览 watchdog，未使用 |

文件服务还存在 `runtime/pid/file-service.snapshot.json`，与过期 PID 对应；现有 `pc_service.py` 能识别进程已退出并在启动时清理 stale PID/snapshot。未手工删除或改写快照。

### 1.3 凭据与配置文件元数据

仅检查文件是否存在、权限、大小和修改时间，未读取或输出任何密钥内容：

| 文件 | 权限 | 大小 | 说明 |
| --- | --- | ---: | --- |
| `config/secrets/api_token.txt` | 0600 | 44 B | 既有服务令牌文件，本轮未读取内容 |
| `config/secrets/file_service_token.txt` | 0600 | 44 B | 文件服务令牌，由现有服务配置读取 |
| `config/secrets/management_token.txt` | 0600 | 44 B | 管理 API 令牌，由管理代理读取 |
| `config/secrets/system_monitor_token.txt` | 0600 | 44 B | 系统监控令牌，由管理代理读取 |
| `config/secrets/cloudflare_worker_update_secret.txt` | 0600 | 65 B | 本轮未读取、未输出、未修改 |
| `~/.personal-cloud-mvp1/auth.env` | 0600 | 96 B | Basic Auth 凭据文件；探活时由 shell 直接加载，未输出明文 |

未发现独立的 Pinggy API Token 文件；MVP1.6 watchdog 按现有脚本使用 SSH 隧道，不要求在启动命令中注入 Pinggy Token。

### 1.4 日志中的历史问题

启动前日志没有显示当前服务启动失败：

- 文件服务历史日志主要是正常启动、关闭和一个 Starlette/FastAPI 弃用警告。
- 系统监控、Agent edge proxy、public-router 的 stderr 日志为空或无当前启动错误。
- 管理 API 历史 stderr 中存在一次请求期异常：文件代理路径调用了不存在的 `HTTPConnection.end_headers`，应为 `endheaders`。该异常发生在 2026-12-25 的历史请求处理中，不是本轮进程启动失败；本轮未修改业务代码，也未将该历史缺陷视为已修复。
- Vite 历史日志中曾有系统监控 `18085` 连接被拒绝的代理错误，发生在系统监控启动前；本轮按依赖顺序先启动系统监控，新启动日志无同类错误。

旧的 `runtime/tunnel/public-url-mvp15.txt` 和 `runtime/tunnel/pinggy-urls-mvp15.txt` 属于 MVP1.5 历史地址，本轮未作为当前 Pinggy 地址使用。

---

## 2. 各服务启动方式

全部使用项目现有脚本，未重写启动脚本，未修改平台配置。

| 顺序 | 服务 | 启动命令 | 依赖与说明 |
| ---: | --- | --- | --- |
| 1 | 文件服务 18084 | `bootstrap/file-service.sh start` | 管理 API 的文件服务上游；由 `runtime/pc_service.py` 管理 PID、snapshot 和 `/health` |
| 2 | 系统监控 18085 | `apps/system-monitor/start.sh` | 管理代理在认证通过后向其注入服务间 Bearer Token |
| 3 | 管理 API 18086 | `apps/management-api/start.sh` | 依赖文件服务；同时是 Agent edge proxy 的固定上游 |
| 4 | Vite 管理面板 18091 | `preview/admin-panel-mvp1/start.sh` | 管理代理的非 API 路径上游；`node_modules` 已存在，未执行安装 |
| 5 | Basic Auth 管理代理 18092 | `preview/admin-panel-mvp1/scripts/auth-proxy-start.sh` | 启动时读取管理 API 与系统监控令牌；应在后端之后启动 |
| 6 | Agent edge proxy 18093 | `apps/agent/proxy/start.sh` | 仅放行白名单内 GET/HEAD，原样透传 Bearer Token，不注入管理凭据 |
| 7 | public-router 18094 | `apps/agent/proxy/router-start.sh` | `/agent-api/*` 转发至 18093，其余路径转发至 18092 |
| 8 | Pinggy watchdog | `PINGGY_ROTATE_SECONDS=999999999 apps/agent/proxy/pinggy-mvp16-start.sh` | 启动 active SSH 隧道并等待初始 HTTPS 地址 |

### 2.1 防止本轮触发 Worker 更新的运行参数

watchdog 脚本默认在 active 运行达到 `PINGGY_ROTATE_SECONDS=3000` 后启动 candidate；candidate 健康后会调用现有 Worker 更新客户端。由于本轮明确禁止调用 Worker 真实更新接口，启动时通过脚本已支持的进程级环境变量将轮换阈值设为极大值：

```text
PINGGY_ROTATE_SECONDS=999999999
```

该参数只作用于本次启动的 watchdog 进程及其子进程，未修改脚本、配置文件、KV、Worker 或 Pinggy 白名单。watchdog 的 active 健康失败重启逻辑仍按原脚本运行；该重启只重建 SSH 隧道，不调用 Worker 更新接口。

### 2.2 启动过程中的超时与恢复

`pinggy-mvp16-start.sh` 首次等待初始 URL 时在 120 秒窗口内未取得地址，脚本返回失败并打印了空的最近日志尾部。此时 watchdog 与 SSH 进程仍存活，因此未重复启动第二个实例，也未进行强制清理。

继续观察一个健康周期后，watchdog 自动完成 active 隧道重建并取得 `*.free.pinggy.net` 地址，状态文件写入 `URL_READY`。最终 watchdog、active SSH 隧道和本地入口均正常。

---

## 3. 实际启动的服务

| 服务 | PID | 监听地址 | 启动/健康结果 |
| --- | ---: | --- | --- |
| 文件服务 | 3229 | `127.0.0.1:18084` | 脚本健康检查通过，进程身份校验通过 |
| 系统监控 | 3257 | `127.0.0.1:18085` | 脚本健康检查通过 |
| 管理 API | 3287 | `127.0.0.1:18086` | 脚本健康检查通过 |
| Vite 管理面板 | 3312 | `127.0.0.1:18091` | 根路径探活通过 |
| Basic Auth 管理代理 | 3355 | `127.0.0.1:18092` | 进程启动，现有 Basic 凭据探活通过 |
| Agent edge proxy | 3387 | `127.0.0.1:18093` | 端口监听并转发至管理 API |
| public-router | 3424 | `127.0.0.1:18094` | 端口监听并完成拆分路由 |
| MVP1.6 watchdog | 3514 | 不监听业务端口 | 持续运行，状态文件正常更新 |
| Pinggy active SSH 隧道 | 3662 | 出站 SSH 至 `a.pinggy.io:443` | 隧道建立，公网 HTTPS 探活通过 |

未启动的历史/范围外服务：

- 旧 API `18082`：不属于 MVP1.6 公网拆分链路的必要上游，本轮未启动；其过期 PID 文件保留未删。
- 旧静态网站 `18083`：不属于 MVP1.6 公网拆分链路的必要上游，本轮未启动；其过期 PID/snapshot 保留未删。

---

## 4. 各服务端口监听状态

最终 `ss -ltnp` 结果显示：

| 端口 | 状态 | 进程 |
| ---: | --- | --- |
| 18084 | LISTEN | `python` PID 3229 |
| 18085 | LISTEN | `python3` PID 3257 |
| 18086 | LISTEN | `python` PID 3287 |
| 18091 | LISTEN | `node` PID 3312 |
| 18092 | LISTEN | `node` PID 3355 |
| 18093 | LISTEN | `node` PID 3387 |
| 18094 | LISTEN | `node` PID 3424 |
| 18082 | 未监听 | 本轮范围外，未启动 |
| 18083 | 未监听 | 本轮范围外，未启动 |

所有业务端口均只绑定 `127.0.0.1`，未直接暴露到公网；外部访问仅经 Pinggy HTTPS 隧道进入 `127.0.0.1:18094`。

---

## 5. 本地健康检查结果

以下状态码均为探活时的 HTTP 响应码；未记录响应正文、Authorization 头、Cookie 或查询参数。

### 5.1 后端与管理面板

| 检查路径 | 结果 | 解释 |
| --- | ---: | --- |
| `http://127.0.0.1:18084/health` | `200` | 文件服务健康 |
| `http://127.0.0.1:18085/health` | `200` | 系统监控健康 |
| `http://127.0.0.1:18086/health` | `200` | 管理 API 健康 |
| `http://127.0.0.1:18091/` | `200` | Vite 管理面板可访问 |
| `http://127.0.0.1:18092/` 无 Basic 凭据 | `401` | Basic Auth 门禁生效 |
| `http://127.0.0.1:18092/` 使用现有 Basic 凭据 | `200` | 认证代理到 Vite 的链路正常 |
| `http://127.0.0.1:18092/api/v1/agents` 使用现有 Basic 凭据 | `200` | Basic Auth 后管理 API 服务间令牌注入与转发正常 |
| `http://127.0.0.1:18092/api/v1/system/overview` 使用现有 Basic 凭据 | `200` | 系统监控代理与令牌注入正常 |

### 5.2 Agent API 与 public-router

| 检查路径 | 结果 | 解释 |
| --- | ---: | --- |
| `http://127.0.0.1:18093/api/v1/agent/me` 无 Bearer | `401` | Agent edge proxy 放行该只读路径，管理 API Agent 认证门禁生效 |
| `http://127.0.0.1:18094/` 无 Basic 凭据 | `401` | public-router 将管理路径转发至 Basic Auth 代理，门禁生效 |
| `http://127.0.0.1:18094/agent-api/api/v1/agent/me` 无 Bearer | `401` | 指定重点路径可达，前缀剥离、18094→18093→18086 链路和 Agent 认证均生效 |
| `http://127.0.0.1:18094/` 使用现有 Basic 凭据 | `200` | public-router 管理路径端到端正常 |
| `http://127.0.0.1:18094/api/v1/agents` 使用现有 Basic 凭据 | `200` | public-router 管理 API 转发正常 |

`401` 在这里表示请求已到达对应服务且认证检查按现有实现拒绝匿名访问，不等同于 Agent 身份认证成功。由于本轮没有可验证的 Agent Bearer 凭据，也未被授权重置或创建凭据，因此未执行带 Agent Token 的 `200` 成功用例。

---

## 6. Pinggy 隧道状态

watchdog 状态查询结果：

- watchdog：`RUNNING`，PID `3514`
- active 隧道：`RUNNING`，SSH PID `3662`
- candidate 隧道：`STOPPED`
- active 失败计数：`0`
- 最近 Worker 更新：`null`
- 最近轮换时间：空
- 状态文件：`runtime/tunnel/pinggy-mvp16-state.json`

active 日志确认：

- SSH 隧道已分配远程端口并转发至 `127.0.0.1:18094`。
- Pinggy 免费隧道提示有效期为 60 分钟。
- 日志中同时出现 `*.run.pinggy-free.link` 与 `*.free.pinggy.net` 两类地址；watchdog 按现有提取规则选择了 `*.free.pinggy.net`，该主机名格式与 Worker 侧现有白名单规则一致。
- `URL_READY` 后 watchdog 本地与公网探活均通过。

本轮没有 candidate，也没有调用 Worker 更新客户端；状态文件中的 `last_worker_update.ok` 保持 `null`。

---

## 7. 新公网地址

当前有效 Pinggy HTTPS 地址：

```text
https://wgjcr-14-103-216-197.free.pinggy.net/
```

地址来源为 `runtime/tunnel/public-url-mvp16.txt` 与 watchdog 状态文件，未使用 MVP1.5 历史地址。

注意：免费隧道有 60 分钟有效期；若 watchdog 检测到 active 隧道失效并自动重建，地址可能变化。下一轮 KV 更新应使用当时 `public-url-mvp16.txt` 中的新鲜地址，并在更新前再次确认探活。

---

## 8. watchdog 状态

最终运行参数与状态：

| 项目 | 结果 |
| --- | --- |
| watchdog PID | 3514 |
| active SSH PID | 3662 |
| candidate | 无 |
| `PINGGY_ROTATE_SECONDS` | `999999999`（仅本次进程环境） |
| active 健康失败计数 | 0 |
| Worker 更新状态 | 未执行，`null` |
| 本地 `127.0.0.1:18094/` 探活 | `401`（匿名访问，符合 Basic Auth 预期） |
| 公网根路径匿名探活 | `401` |
| 公网 Agent API 匿名探活 | `401` |

watchdog 进程仍在运行并按默认 20 秒间隔执行健康检查。由于本轮禁用了计划内候选轮换，不会因 3000 秒阈值自动启动 candidate 或触发 Worker 更新。

---

## 9. 公网 HTTPS 探活

从本机经新 Pinggy 地址发起外部 HTTPS 请求，TLS 校验结果为成功（curl `ssl_verify_result=0`），HTTP 版本为 `1.1`。

| 公网路径 | 认证方式 | HTTP 状态 | 链路结论 |
| --- | --- | ---: | --- |
| `https://wgjcr-14-103-216-197.free.pinggy.net/` | 无 Basic | `401` | TLS、Pinggy、public-router、Basic Auth 门禁正常 |
| `https://wgjcr-14-103-216-197.free.pinggy.net/agent-api/api/v1/agent/me` | 无 Bearer | `401` | TLS、Pinggy、public-router 前缀剥离、Agent edge proxy 和后端认证门禁正常 |
| `https://wgjcr-14-103-216-197.free.pinggy.net/` | 现有 Basic 凭据 | `200` | 公网管理入口到 Vite 面板链路正常 |
| `https://wgjcr-14-103-216-197.free.pinggy.net/api/v1/agents` | 现有 Basic 凭据 | `200` | 公网管理 API 经认证代理注入服务间令牌后访问管理 API 正常 |

探活未输出响应正文，也未在报告中记录 Basic 密码、Agent Token、`UPDATE_SECRET` 或其他密钥。

---

## 10. 启动失败服务及原因

### 10.1 最终失败项

本轮最终没有必要服务启动失败：

- 文件服务、系统监控、管理 API、Vite、Basic Auth 代理、Agent edge proxy、public-router、Pinggy active 隧道和 watchdog 均处于运行状态。
- 所有最终监听端口与 PID 文件一致。
- 本地和公网 HTTPS 探活结果符合现有认证设计。

### 10.2 过程异常与限制

| 项目 | 现象 | 处理与原因 |
| --- | --- | --- |
| Pinggy 启动脚本首次等待超时 | `pinggy-mvp16-start.sh` 在 120 秒内未等到 URL，返回退出码 1 | watchdog/SSH 仍存活；未重复启动，继续观察后隧道于 13:52:56 就绪。最终状态为运行中 |
| 旧 API 18082 未启动 | 端口未监听 | 不属于本轮 MVP1.6 公网拆分链路的必要上游；未执行启动，避免扩大变更范围 |
| 旧网站 18083 未启动 | 端口未监听 | 不属于本轮 MVP1.6 公网拆分链路的必要上游；未执行启动，避免扩大变更范围 |
| Agent API 未取得认证成功 `200` | 匿名请求为 `401` | 现有材料中没有可验证的 Agent Bearer 凭据；按要求未猜测、未重置、未修改认证配置。`401` 已证明路由和认证门禁正常 |
| 管理 API 文件代理历史异常 | 历史 stderr 存在 `HTTPConnection.end_headers` AttributeError | 非本轮启动失败；本轮未修改业务代码。直接文件服务健康检查通过，未把该历史请求期缺陷表述为已修复 |
| Cloudflare KV/Worker 未更新 | `last_worker_update=null`，无更新进程 | 本轮明确禁止更新 KV、调用真实更新接口、修改 Secret 或部署版本，因此属于有意保留的下一阶段动作 |

---

## 11. 下一阶段 KV 更新条件

### 11.1 已具备的条件

- 本地文件服务、系统监控、管理 API、管理面板、认证代理、Agent edge proxy 和 public-router 均已恢复。
- `127.0.0.1:18094/` 与 `127.0.0.1:18094/agent-api/api/v1/agent/me` 均可到达，匿名探活返回符合预期的 `401`。
- 新 Pinggy 地址为 `https://wgjcr-14-103-216-197.free.pinggy.net/`，TLS 校验通过，公网管理入口和管理 API 探活为 `200`。
- watchdog 正在运行，active 隧道健康失败计数为 0，当前没有 candidate 或 Worker 更新动作。
- 新主机名格式为 `*.free.pinggy.net`，与现有 Worker 侧上游主机名白名单格式一致。

### 11.2 下一阶段注意事项

1. Pinggy 免费隧道约 60 分钟过期；执行 KV 更新前应重新读取 `runtime/tunnel/public-url-mvp16.txt` 并确认地址仍可公网探活。
2. 下一轮应通过既有授权控制路径和 `update-worker-origin.mjs` 完成探活与更新；本轮未调用该脚本的真实更新路径，也未手工写入 KV。
3. 若下一轮重启 watchdog 且不设置 `PINGGY_ROTATE_SECONDS`，脚本会恢复默认 3000 秒轮换和候选健康后的 Worker 更新行为；这属于脚本既有行为，本轮仅通过进程级环境变量临时规避。
4. 在 KV 实际更新前，Worker 公网根路径仍可能保持此前的 `503 {"error":"service-unavailable"}` 状态；该现象不能用于判断本轮本地服务或 Pinggy 隧道失败。
5. 若需要验证 Agent 认证成功路径，应在下一轮使用经授权的现有 Agent 凭据或既有签发流程；本轮不擅自扩大 Agent 权限或重置凭据。

---

## 12. 安全与变更边界核对

- 未读取或输出 `UPDATE_SECRET` 明文。
- 未要求用户再次提供 Cloudflare API Token，未使用已撤销 Token。
- 未修改 `ORIGIN_KV`，未直接向 Cloudflare KV 写入数据，未删除任何 Cloudflare 资源。
- 未调用 Worker 真实更新接口，未修改 Worker 代码或部署版本。
- 未修改 Pinggy 域名白名单。
- 未修改平台 Caddy、Nginx、Supervisor 或其他平台级配置。
- 未使用 `systemctl`、`pkill`、`killall` 或广泛进程终止命令。
- 未修改 sudo 权限，未执行无关升级或安装。
- 未手工修改文件服务数据库或执行 SQL 迁移；文件服务仅按现有启动脚本执行其既有 lifespan 初始化。
- 未修改现有有效配置；本轮新增/更新的文件均为服务运行后自然产生的 PID、日志、隧道状态和本报告。

## 最终判定

**PASS：本轮必要本地服务与 MVP1.6 Pinggy 隧道已恢复，本地及公网 HTTPS 探活通过；具备在下一轮授权后执行 Cloudflare KV 上游地址更新的本地源站条件。**
