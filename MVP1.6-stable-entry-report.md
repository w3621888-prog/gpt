# MVP1.6：固定公网入口与 Pinggy 自动恢复报告

- 报告时间：2026-12-25 22:32（Asia/Shanghai，UTC+8）
- 项目根目录：`/home/user/personal-cloud`
- 本轮目标：在不购买域名、不购买隧道订阅、不使用 `sudo`、不使用 `pkill`/`killall`、不修改平台 Supervisor/Caddy/Nginx 和 P1–P5 正式数据库的前提下，实现 Cloudflare Workers Free + `workers.dev` + Workers KV 的固定入口，以及服务器侧 Pinggy 蓝绿轮换、探活、Worker 上游更新、失败保留和用户级启停脚本。
- 执行边界：未执行 `wrangler deploy`，未连接真实 Cloudflare/Pinggy，未执行 git commit/push，未修改平台配置、正式数据库或 MVP1.5 管理 API 核心业务逻辑。

---

## 1. 结论摘要

MVP1.6 的**离线源码、本地测试和运维脚本已经完成**；但**真实固定公网地址尚不存在**，因为 Cloudflare 登录授权、KV namespace、Worker Secret 和部署动作尚未由用户完成。

当前状态可以概括为：

| 项目 | 状态 |
|---|---|
| Cloudflare Worker 反向代理、KV 换源、控制接口、路由隔离 | 已实现，本地 35/35 测试通过 |
| 服务器更新客户端、密钥初始化、Pinggy 蓝绿轮换 watchdog、启停/状态脚本 | 已实现，客户端 10/10、Shell 状态机 14/14 测试通过 |
| Agent `HEAD` 端到端兼容 | 已做最小边缘代理修复，本地 mock 验证通过 |
| 本地更新密钥文件 | 已生成：`config/secrets/cloudflare_worker_update_secret.txt`，权限 `600` |
| Cloudflare Worker Secret `UPDATE_SECRET` | **未配置**，需用户部署时写入同一密钥值 |
| KV namespace 与 `wrangler.toml` 真实 ID | **未配置**，当前为占位符 `<KV_NAMESPACE_ID>` |
| 真实 `https://<name>.<account-subdomain>.workers.dev/` | **未部署、未确定**，不能把占位符或旧 Pinggy 临时地址当作固定入口 |
| 真实 Pinggy 隧道、公网 TLS、KV 全球传播、50 分钟长时轮换 | **未验证** |
| 服务器重启/用户会话退出后的开机自启动 | **未实现、未验证**；当前仅能用 `setsid` 尽量脱离当前 shell |

Worker 只解决“固定入口 + KV 动态换源”，不会把 Pinggy 免费层变成生产级 SLA 隧道。Pinggy 免费层仍有随机会话 URL、约 60 分钟会话限制和免费提示页等约束。

---

## 2. 地址与访问入口

### 2.1 部署后的固定公网地址

Cloudflare 部署成功后，固定入口形如：

```text
https://<worker-name>.<account-subdomain>.workers.dev/
```

当前仓库内没有真实子域，也没有真实 Worker URL。部署后应把非敏感地址写入：

```text
config/cloudflare-worker.json
```

示例结构见：

```text
preview/public-entry-worker/deploy/cloudflare-worker.example.json
```

### 2.2 管理面板地址

部署后的公网管理入口：

```text
https://<worker-name>.<account-subdomain>.workers.dev/
```

- Worker 不实现管理面板 Basic Auth，也不注入管理 Token。
- 请求继续转发到现有 MVP1.5 链路：Pinggy → 本地 `127.0.0.1:18094` → `127.0.0.1:18092` Basic Auth 管理代理 → `127.0.0.1:18091` 面板 / `127.0.0.1:18086` 管理 API。
- 浏览器访问仍需现有管理 Basic 凭据；凭据文件位于 `~/.personal-cloud-mvp1/auth.env`，本报告不读取、不输出。

本地排障地址仍为：

```text
http://127.0.0.1:18092/   # Basic Auth 管理代理
http://127.0.0.1:18091/   # Vite 面板预览
```

### 2.3 Agent API 地址

部署后的公网 Agent 入口：

```text
https://<worker-name>.<account-subdomain>.workers.dev/agent-api/api/v1/agent/me
https://<worker-name>.<account-subdomain>.workers.dev/agent-api/api/v1/agent/projects
https://<worker-name>.<account-subdomain>.workers.dev/agent-api/api/v1/projects/{project_id}/...
```

本地链路：

```text
http://127.0.0.1:18094/agent-api/api/v1/...
http://127.0.0.1:18093/api/v1/...
```

Agent 请求仍使用：

```http
Authorization: Bearer <AGENT_TOKEN>
```

Worker 原样保留 `Authorization`，不覆盖、不删除、不替换，也不注入管理 Token。

### 2.4 旧 Pinggy 地址

`runtime/tunnel/public-url-mvp15.txt` 中的旧地址是 MVP1.5 临时地址，可能已随隧道过期或轮换；在没有存活进程和真实探活前，不应视为 MVP1.6 当前有效入口。MVP1.6 使用独立文件：

```text
runtime/tunnel/public-url-mvp16.txt
runtime/tunnel/public-url-mvp16-candidate.txt
runtime/tunnel/pinggy-mvp16-state.json
```

---

## 3. 已实现内容

### 3.1 Cloudflare Worker

目录：`preview/public-entry-worker/`

| 文件 | 作用 |
|---|---|
| `src/index.mjs` | 纯请求处理函数 `handleRequest(request, env, fetchImpl)` 与 Cloudflare default export；零 npm 依赖 |
| `wrangler.toml` | Worker 名 `personal-cloud-mvp16-entry`、`workers_dev = true`、KV binding `ORIGIN_KV`；KV ID 为占位符 |
| `package.json` | `type: module`，测试命令 `node --test`，无第三方依赖 |
| `test/worker.test.mjs` | Node 内置测试，mock KV 与 mock fetch |
| `README.md` | 本地测试、安全边界、部署步骤、免费额度和未验证项 |
| `deploy/cloudflare-worker.example.json` | 非敏感部署配置示例，无密钥 |
| `.gitignore` | 忽略 `.dev.vars`、`.wrangler/`、`node_modules/`、真实 `deploy/cloudflare-worker.json` |

核心行为：

- KV binding：`ORIGIN_KV`。
- KV key：`PINGGY_ORIGIN_HOST`。
- KV value 只保存小写主机名，例如 `abc.free.pinggy.net`；不保存完整 URL、Token、密码、Cookie、请求体或业务数据。
- 主机名白名单与服务器客户端统一为单个标签形式：

  ```regex
  ^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.free\.pinggy\.net$
  ```

- 控制接口：

  ```http
  POST /_control/update-origin
  X-Update-Secret: <WORKER_UPDATE_SECRET>
  Content-Type: application/json

  {"hostname":"<host>.free.pinggy.net"}
  ```

- 密钥缺失或错误时返回 `404`，不暴露控制端点是否存在；密钥使用 `timingSafeEqual` 做常量时间比较。
- 非法 JSON、非法主机名返回 `400`；错误方法返回 `405`。
- 写入 KV 前先探活：
  - `https://<hostname>/` 接受 `200/401`；
  - `https://<hostname>/agent-api/api/v1/agent/me` 接受 `200/401/403`；
  - `redirect: 'manual'`，约 10 秒超时；
  - 探活失败返回 `502`，不写 KV，旧值保留。
- KV binding 缺失或不可读返回 `503`；KV 写入异常返回 `500`。
- 代理保留原始 path、query、method、body 和必要请求头；`Authorization` 与显式复制的 `Cookie` 不被删除，Worker 不注入管理 Token 或新的 Authorization。
- 删除 hop-by-hop 头、`Host` 和 Cloudflare 边缘头；上游目标 URL 使用已校验主机名和原始路径/查询。
- Agent 边界：
  - 仅 `/agent-api/api/v1/` 前缀进入 Agent 流量；
  - 仅允许 `GET/HEAD`，其他方法返回 `405` 与 `Allow: GET, HEAD`；
  - `/agent-api`、`/agent-api/` 或不匹配 `/agent-api/api/v1/` 的路径返回 `404`，不会落到管理代理。
- 所有代理响应强制：

  ```http
  Cache-Control: no-store
  Pragma: no-cache
  Expires: 0
  ```

- 日志只记录事件类型、状态码和分类，不记录 query、Authorization、Cookie、body、密钥或上游响应体。

### 3.2 服务器侧自动恢复

目录：`apps/agent/proxy/`

| 文件 | 作用 |
|---|---|
| `update-worker-origin.mjs` | 零依赖 Node CLI，校验主机名/URL/Worker base URL，调用控制接口；支持 dry-run、密钥文件、超时和脱敏输出 |
| `init-worker-update-secret.sh` | `umask 077` 生成/轮换 64 位 hex 密钥；只输出权限和 SHA-256 指纹，不输出密钥值 |
| `pinggy-mvp16-watchdog.sh` | 主状态机：flock、PID/cmdline 校验、健康检查、蓝绿轮换、Worker 更新、提升/丢弃、退避重启 |
| `pinggy-mvp16-start.sh` | 检查锁/PID，使用 `setsid -f` 启动 watchdog，等待初始 active URL |
| `pinggy-mvp16-status.sh` | 查看 watchdog/active/candidate、本地 18094、公网探活、最近 Worker 更新和日志路径；不输出密钥 |
| `pinggy-mvp16-stop.sh` | 通知 watchdog 清理，校验自有 PID/cmdline，必要时 TERM/KILL；不停止本地 18086/18091/18092/18093/18094 服务 |
| `test/update-worker-origin.test.mjs` | 更新客户端 10 项本地 mock 测试 |
| `test/run-shell-selftest.sh` | 临时 runtime/log 目录、假 ssh/curl/node 的 Shell 状态机自测 |

默认状态机参数：

| 环境变量 | 默认值 | 含义 |
|---|---:|---|
| `PINGGY_ROTATE_SECONDS` | `3000` | 约 50 分钟主动轮换 |
| `MVP16_HEALTH_INTERVAL` | `20` | 健康检查间隔 |
| `MVP16_MAX_ACTIVE_FAILS` | `4` | 连续失败后停止当前 active 并重启 |
| `MVP16_BACKOFF_STEPS` | `5 10 20 40 60` | 启动失败退避序列 |
| `MVP16_OUTER_WAIT_SECONDS` | `120` | 退避耗尽后的外层等待 |
| `MVP16_WORKER_RETRY_BACKOFF` | `60` | Worker 更新失败后的重试退避 |
| `MVP16_TUNNEL_PORT` | `18094` | 本地公网拆分路由端口 |

蓝绿轮换流程：

1. active 隧道常驻并做本地/公网健康检查。
2. 到达轮换阈值后启动 candidate。
3. candidate 必须通过根路径和 Agent 探测。
4. 调用 Worker 更新接口写入 candidate 主机名。
5. 只有 Worker 返回成功，才停止旧 active、提升 candidate、移动 PID/日志/URL/state。
6. Worker 失败时保留旧 KV 和旧 active，停止 candidate，记录有限退避；candidate 地址不会写成当前有效地址。
7. 停止前用 `/proc/<pid>/cmdline` 校验进程确实是本脚本启动的 Pinggy SSH 隧道，避免 PID 复用误杀。

### 3.3 本轮集成复核中的最小修复

复核发现并修复了三个集成细节：

1. **主机名正则统一**：更新客户端和 watchdog 的提取正则已与 Worker 对齐，只接受单个标签的 `*.free.pinggy.net`，拒绝 `a.b.free.pinggy.net` 等 Worker 必然拒绝的多级子域。
2. **Cookie 转发语义**：Worker 上游请求从 `credentials: 'omit'` 调整为 `credentials: 'include'`，确保显式复制的 Cookie 不被 Fetch 凭据模式丢弃；Worker 仍无 cookie jar，也不会注入 Authorization。
3. **Agent HEAD 兼容**：现有 `apps/agent/proxy/agent-edge-proxy.mjs` 原先只放行 GET；而管理 API 的 `do_HEAD` 明确返回 `405`。现已允许白名单路径的 `HEAD`，并在边缘把 HEAD 适配为上游 GET：向客户端只返回响应头、不转发响应体。未增加任何写方法或管理路由。

停止脚本也修复了一个竞态：watchdog 清理超过等待窗口时，旧版本可能提前删除 PID 文件并留下孤儿进程。现在会先校验 watchdog cmdline、等待退出、必要时 KILL，再清理隧道 PID；若进程仍无法停止，则保留 PID 文件并报错。

---

## 4. 已验证内容（均为离线/本地 mock）

最终复跑结果：

```text
Worker:
  node --test preview/public-entry-worker/test/worker.test.mjs
  # tests 35 / pass 35 / fail 0

更新客户端:
  node --test apps/agent/proxy/test/update-worker-origin.test.mjs
  # tests 10 / pass 10 / fail 0

Shell 状态机:
  bash apps/agent/proxy/test/run-shell-selftest.sh
  PASS=14 FAIL=0
```

其他检查：

- `node --check`：Worker、更新客户端、Agent 边缘代理均通过。
- `bash -n`：MVP1.6 四个脚本、密钥初始化脚本和 Shell 自测脚本均通过。
- Shell 自测在修复候选 URL 删除时序后连续 10 次运行均为 `PASS=14 FAIL=0`，且未留下 dry-run 测试进程。
- Agent 边缘代理使用本地 mock 上游验证：
  - `HEAD /api/v1/agent/me` 返回 200、无响应体，上游实际收到 GET，Bearer 原样保留；
  - `GET` 正常返回 body；
  - `POST` 返回 `405` 与 `Allow: GET, HEAD`；
  - 未知路径的 `HEAD` 返回 `404`。
- 本地密钥初始化结果：
  - 路径：`config/secrets/cloudflare_worker_update_secret.txt`
  - 权限：`600`
  - 大小：65 字节（64 位 hex + 换行）
  - SHA-256 指纹：`611c59e4b84634111494f4d8fd195505cd460ddd4c5ddc0c405f2563462766ab`
  - 报告不包含密钥值。
- 更新客户端 dry-run 可读取本地密钥并正确脱敏：

  ```text
  [dry-run] target: https://<worker>.workers.dev/_control/update-origin
  [dry-run] hostname: abc.free.pinggy.net
  [dry-run] method: POST
  [dry-run] header: X-Update-Secret: <redacted>
  [dry-run] body: {"hostname":"abc.free.pinggy.net"}
  ```

### 4.1 已覆盖的 Worker 安全行为

- 密钥缺失/错误 → `404`，不暴露端点存在性。
- 错误方法 → `405`。
- 非法主机名、IP、localhost、其他域、端口、路径、query、userinfo、大写、前导连字符 → `400`，且不写 KV。
- 探活失败或网络异常 → `502`，旧 KV 保留。
- KV 空值/非法值/binding 缺失 → `503`。
- KV 写入异常 → `500`。
- GET 路径、query、方法、body 转发。
- Basic 与 Bearer 原样保留，不新增 Authorization。
- Agent POST/PUT/DELETE/PATCH → `405`，`Allow: GET, HEAD`。
- 非 v1 的 `/agent-api/*` → `404`，不进入管理代理。
- HEAD 转发到上游。
- 代理响应强制 no-store/no-cache/Expires 0。
- 上游 500 透传，网络异常转通用 `502`。
- 上游请求使用 `redirect: 'manual'`。

### 4.2 已覆盖的状态机行为

- Worker 更新成功：候选提升为 active，旧 active 停止，PID/日志/URL/state 原子切换。
- Worker 更新失败：旧 active 与旧 KV 保留，候选停止并丢弃，候选地址不写入当前 URL 文件。
- flock 阻止第二个 watchdog 实例。
- stop 只清理自有 PID；cmdline 不匹配时拒绝停止。
- 候选 URL 删除时序已通过等待条件覆盖，避免测试误报。

---

## 5. 尚未实现、尚未验证或需用户授权

### 5.1 Cloudflare 部署与真实地址

以下动作尚未执行，需要用户使用自己的 Cloudflare 账号授权：

1. 安装/运行 Wrangler 并完成 `wrangler login`。
2. 创建 KV namespace，把真实 ID 填入 `preview/public-entry-worker/wrangler.toml`。
3. 在 Cloudflare Worker Secret 中配置 `UPDATE_SECRET`，值必须与本地 `config/secrets/cloudflare_worker_update_secret.txt` 一致。
4. 执行 `wrangler deploy`。
5. 从 Wrangler 输出取得真实 `https://<name>.<account-subdomain>.workers.dev/`。
6. 写入 `config/cloudflare-worker.json` 或设置 `WORKER_BASE_URL`。

在首次成功调用更新接口前，Worker 因 KV 为空返回 `503` 属于预期行为。

### 5.2 真实端到端验收未执行

当前测试全部基于 Node mock、本地临时目录和假 SSH/curl/node，未验证：

- 真实 `workers.dev` 域名、Cloudflare 边缘 TLS、KV 全球传播延迟；
- 真实 Pinggy SSH 隧道、免费提示页、随机 URL、60 分钟会话限制；
- 真实 Basic Auth、Agent Bearer、项目授权/未授权、Token 撤销、深层路由、静态资源和管理 API GET/POST；
- 真实 50 分钟蓝绿轮换、多轮切换、网络抖动和 Worker 故障恢复；
- 服务器重启、用户会话退出、平台回收后的进程存活。

### 5.3 进程常驻与开机自启动

已确认：

- `systemctl --user` 当前无法连接 bus，不能作为已可用的用户级 systemd 方案。
- 用户 crontab 检查时为空，未确认存在可用 cron 守护进程。
- 平台 root Supervisor 配置按约束未修改。
- `setsid -f` 只能让 watchdog 尽量脱离当前 shell；不能据此声称服务器重启或平台回收后会自动恢复。

若需要可靠开机自启动，需后续经用户授权评估用户级 cron `@reboot`、用户自有 supervisord 或其他用户级方案；本轮不声称已实现。

---

## 6. 用户部署步骤

以下命令需要用户在服务器上执行；本报告不代执行 Cloudflare 授权或部署。

### 6.1 配置 Cloudflare Worker

```bash
cd /home/user/personal-cloud/preview/public-entry-worker

# 如未安装 Wrangler，可由用户按官方方式安装：
# npm install -g wrangler

wrangler login

wrangler kv namespace create ORIGIN_KV
```

把输出的 namespace id 填入：

```toml
[[kv_namespaces]]
binding = "ORIGIN_KV"
id = "<KV_NAMESPACE_ID>"
```

设置 Worker Secret。不要把密钥写入 `wrangler.toml`、JSON、报告或日志：

```bash
wrangler secret put UPDATE_SECRET
```

Secret 值应与服务器本地文件一致：

```bash
# 在受控终端中查看/复制；不要把值粘贴到聊天、报告或截图中
cat /home/user/personal-cloud/config/secrets/cloudflare_worker_update_secret.txt
```

部署：

```bash
wrangler deploy
```

部署成功后，复制非敏感示例配置：

```bash
cp deploy/cloudflare-worker.example.json \
   /home/user/personal-cloud/config/cloudflare-worker.json
```

然后把真实 Worker URL 填入 `config/cloudflare-worker.json` 的 `worker_url` 字段。该文件已被 Worker 目录 `.gitignore` 规则覆盖；若放在项目根 `config/`，也应确保不提交到 git。

### 6.2 确认本地 MVP1.5 服务

MVP1.6 watchdog 只管理 Pinggy 隧道，不启动本地服务。启动前应确认现有服务已运行：

- `127.0.0.1:18086` 管理 API；
- `127.0.0.1:18091` 面板预览；
- `127.0.0.1:18092` Basic Auth 管理代理；
- `127.0.0.1:18093` Agent 边缘代理；
- `127.0.0.1:18094` 公网拆分路由。

### 6.3 启动 MVP1.6 自动恢复

```bash
cd /home/user/personal-cloud

bash apps/agent/proxy/pinggy-mvp16-start.sh
bash apps/agent/proxy/pinggy-mvp16-status.sh
```

启动脚本会等待初始 active URL；候选 URL 不算成功。watchdog 探活成功后会调用 Worker 更新接口。

也可以在隧道已启动时手动更新当前主机名：

```bash
node apps/agent/proxy/update-worker-origin.mjs \
  --hostname <host>.free.pinggy.net \
  --base-url https://<name>.<account-subdomain>.workers.dev
```

默认读取：

- Worker URL：`config/cloudflare-worker.json` 或 `WORKER_BASE_URL`；
- Secret：`config/secrets/cloudflare_worker_update_secret.txt`。

只检查请求结构、不发网络请求：

```bash
node apps/agent/proxy/update-worker-origin.mjs \
  --hostname abc.free.pinggy.net \
  --base-url https://<name>.<account-subdomain>.workers.dev \
  --dry-run
```

### 6.4 停止与排障

```bash
bash apps/agent/proxy/pinggy-mvp16-stop.sh
bash apps/agent/proxy/pinggy-mvp16-status.sh

tail -f logs/pinggy-mvp16-active.log
tail -f logs/pinggy-mvp16-candidate.log
cat runtime/tunnel/pinggy-mvp16-state.json
```

状态文件只包含主机名、PID、时间、URL 和最近 Worker 更新结果，不包含密钥。

常见返回：

| 现象 | 含义/处理 |
|---|---|
| Worker `503` | KV 未配置、为空、读取异常或主机名非法；首次更新前为空属预期 |
| Worker `502` | 探活失败、Pinggy 不可达或上游网络异常；旧 KV 应保留 |
| 控制接口 `404` | Secret 缺失/错误，或请求路径错误；接口故意不暴露存在性 |
| 控制接口 `400` | JSON 或主机名不合法 |
| 控制接口 `405` | 非 POST 方法 |
| 管理入口 `401` | 现有 Basic Auth 未通过；不是 Worker 注入凭据失败 |
| Agent `401/403` | Bearer 缺失、无效、撤销或项目授权不足 |
| Agent 写方法 `405` | Worker/边缘代理按只读边界拒绝 |

---

## 7. 部署后的外部验收清单

以下验收需在真实 Cloudflare 与真实 Pinggy 环境执行；当前不能标记为已通过。

### 7.1 固定入口与管理面板

```bash
WORKER='https://<name>.<account-subdomain>.workers.dev'

# 无 Basic 凭据：预期 401
curl -sS -D - -o /dev/null "$WORKER/"

# 带现有 Basic 凭据：预期 200
curl -sS -u '<ADMIN_USER>:<ADMIN_PASSWORD>' -D - -o /dev/null "$WORKER/"
```

还应验证：

- 面板静态资源、登录后 API、深层路由和 query 正常；
- 错误 Basic 凭据返回 `401`；
- Worker 响应包含 `Cache-Control: no-store`、`Pragma: no-cache`、`Expires: 0`；
- 管理 Token 不出现在浏览器请求或 Worker 日志中。

### 7.2 Agent API 与权限隔离

```bash
AGENT_TOKEN='<AGENT_TOKEN>'

curl -sS -D - -o /dev/null \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  "$WORKER/agent-api/api/v1/agent/me"

curl -sS -D - -o /dev/null \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  "$WORKER/agent-api/api/v1/agent/projects"
```

必须验证：

- 正确 Bearer 返回 200；
- 错误/撤销 Token 返回 401；
- 未授权项目返回 404，不暴露项目存在性；
- 非 Bearer Authorization 不能获得 Agent 访问；
- Agent 路径 POST/PUT/DELETE/PATCH 返回 405；
- `/agent-api/api/v1/agents`、`/agent-api/api/v1/audit-events` 等管理路由不能经 Agent 前缀进入管理 API；
- HEAD 请求返回与 GET 一致的响应头且无响应体；
- query、文件内容路径和中文/编码路径保持正确。

### 7.3 轮换与 KV 换源

1. 启动 MVP1.6 watchdog，确认 active URL 写入且 Worker KV 更新成功。
2. 等待或临时调短 `PINGGY_ROTATE_SECONDS` 触发蓝绿轮换。
3. 确认 candidate 探活成功后才提升；Worker 失败时旧地址不变。
4. 在 Cloudflare KV 控制台确认 `PINGGY_ORIGIN_HOST` 只保存主机名。
5. 从外部网络重复访问固定 Worker URL，确认 KV 传播后流量切换到新 Pinggy 主机。
6. 模拟 Worker 更新失败，确认旧 active 保留、candidate 被丢弃并进入退避。

---

## 8. 免费额度与费用

2026-12-25 检索 Cloudflare 官方文档：

- Workers Free：每个请求 100,000 次/天；每次调用 10ms CPU time；免费计划无请求时长费用。
- Workers KV Free：
  - keys read：100,000 次/天；
  - keys written/deleted/list：各 1,000 次/天；
  - 存储：1GB；
  - 每日限额在 UTC 00:00 重置；超额后相关操作会失败。
- KV 读取不存在的 key 也会计入读取操作；Wrangler/控制台操作同样计入 KV 用量。

来源：

- <https://developers.cloudflare.com/workers/platform/pricing/>
- <https://developers.cloudflare.com/kv/platform/pricing/>
- <https://developers.cloudflare.com/workers/platform/limits/>
- <https://developers.cloudflare.com/kv/platform/limits/>

本方案没有购买 Cloudflare Paid、域名或 Pinggy 订阅。免费额度不代表 SLA；若后续流量、KV 写入或可用性要求提高，需要重新评估付费计划、自定义域名、常驻隧道和监控告警。

---

## 9. 文件与变更清单

### 9.1 新增 Worker 文件

```text
preview/public-entry-worker/src/index.mjs
preview/public-entry-worker/wrangler.toml
preview/public-entry-worker/package.json
preview/public-entry-worker/test/worker.test.mjs
preview/public-entry-worker/README.md
preview/public-entry-worker/deploy/cloudflare-worker.example.json
preview/public-entry-worker/.gitignore
```

### 9.2 新增服务器侧文件

```text
apps/agent/proxy/update-worker-origin.mjs
apps/agent/proxy/init-worker-update-secret.sh
apps/agent/proxy/pinggy-mvp16-watchdog.sh
apps/agent/proxy/pinggy-mvp16-start.sh
apps/agent/proxy/pinggy-mvp16-status.sh
apps/agent/proxy/pinggy-mvp16-stop.sh
apps/agent/proxy/test/update-worker-origin.test.mjs
apps/agent/proxy/test/run-shell-selftest.sh
```

### 9.3 本轮集成复核修改的已有文件

```text
apps/agent/proxy/agent-edge-proxy.mjs
  # 允许白名单路径 HEAD；HEAD 适配为上游 GET，不转发 body。

apps/agent/proxy/update-worker-origin.mjs
  # 主机名正则与 Worker 严格对齐。

apps/agent/proxy/pinggy-mvp16-watchdog.sh
  # 日志主机名提取正则与 Worker 严格对齐。

apps/agent/proxy/pinggy-mvp16-stop.sh
  # 增加 watchdog cmdline 校验、退出等待、KILL 兜底和 PID 文件保留逻辑。

apps/agent/proxy/test/update-worker-origin.test.mjs
  # 同步严格主机名用例，补充多级子域拒绝。

apps/agent/proxy/test/run-shell-selftest.sh
  # 修正 B 场景清理环境切换；等待候选 URL 删除后再断言。

preview/public-entry-worker/src/index.mjs
  # 显式复制 Cookie 时使用 credentials: 'include'。
```

未修改 P1–P5 正式数据库、平台 Supervisor/Caddy/Nginx、MVP1.5 管理 API 业务代码或管理面板前端。

---

## 10. 验收前必须记住的限制

1. **没有真实部署就没有固定公网地址。** 当前所有 `workers.dev` 地址均为示例或待部署值。
2. **Worker 不替代管理认证。** 管理面板仍依赖现有 Basic Auth；Worker 只负责透传和边缘 Agent 路由隔离。
3. **Worker 不保存业务数据。** KV 仅保存当前 Pinggy 主机名。
4. **Pinggy 免费层仍不稳定。** 约 60 分钟会话、随机 URL、免费提示页和网络波动仍存在；MVP1.6 只做自动恢复和固定入口换源。
5. **开机自启动未完成。** 服务器重启、用户会话终止或平台回收后的恢复能力需另行授权和验证。
6. **真实外部验收未执行。** 本地 mock 测试不能替代 Cloudflare、Pinggy、公网 TLS、真实 Token 和多轮轮换验收。

完成用户侧 Cloudflare 部署、Secret/KV 配置和真实隧道验收后，应再补充一份真实部署验收记录；本报告不把未执行的部署和端到端测试标记为已完成。
