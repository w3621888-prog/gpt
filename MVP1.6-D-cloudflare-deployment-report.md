# Personal Cloud MVP1.6-D：Cloudflare 独立部署准备与验证 — 报告

- 报告时间：2026-12-28 12:40（Asia/Shanghai）
- 执行环境：Minis 沙箱（Android / Alpine Linux）；凭据来自设备环境变量 `CLOUDFLARE_TOKEN` / `GITHUB_TOKEN`（均未输出）
- 交付来源：用户通过附件上传 `mvp1.6-worker-source.zip`（原始目录 `preview/public-entry-worker/`）
- **总体状态：PARTIAL** —— Cloudflare 侧 KV 与 Worker 已部署并通过可执行的线上测试；**UPDATE_SECRET 尚未配置**（等用户通过安全文件通道提供服务器上那份密钥），依赖 Secret 的测试项（非法主机名 400、KV 更新成功/失败保留）以及依赖真实 Pinggy 上游的项（Agent 405/404、上游代理）尚未在线上验证。
- 未修改 GitHub 仓库（无 commit / push / 上传）、未修改任何服务器文件、未改动其他 Worker / DNS、未创建付费资源。

---

## 1. 交付包完整性（ZIP SHA-256 校验）

| 项 | 结果 | 状态 |
|---|---|---|
| ZIP 文件 | `mvp1.6-worker-source.zip`，17,342 字节 | — |
| 实际 SHA-256 | `0089ae204b3d42d8b3985edad8b35353e452908ecc8d8d1d7016da84a293cd52` | **PASS**（与预期完全一致） |
| 解压目录 | 独立工作目录 `/var/minis/workspace/mvp16d/src/mvp1.6-worker/` | PASS |
| 内置 `SHA256SUMS` 9 项逐个核对 | 9/9 全部 OK（`src/index.mjs`、`test/worker.test.mjs`、`wrangler.toml`、`package.json`、`README.md`、`.mvp16-contract.md`、`DEPLOYMENT.txt`、`.gitignore`、`deploy/cloudflare-worker.example.json`） | PASS |
| 清单完整性 | 入口 `src/index.mjs`、`wrangler.toml`、`test/worker.test.mjs`、`package.json`、`deploy/cloudflare-worker.example.json`、README、契约、DEPLOYMENT、SHA256SUMS 均在；无 `node_modules`/`.wrangler`/`.dev.vars`；包内无任何 Secret / Token | PASS |

## 2. 源码核验结果（未改写业务逻辑）

逐行阅读 `src/index.mjs`（346 行，零第三方依赖），按任务书第二阶段逐项确认：

| 功能点 | 证据（代码） | 状态 |
|---|---|---|
| `ORIGIN_KV` 绑定 | `readCurrentHostname()` / `handleControlUpdateOrigin()` 读 `env.ORIGIN_KV` | PASS |
| KV 键 `PINGGY_ORIGIN_HOST` | `export const KV_KEY = 'PINGGY_ORIGIN_HOST'` | PASS |
| `POST /_control/update-origin` | `CONTROL_PATH`；`handleRequest()` 中按 pathname 精确匹配分流 | PASS |
| `X-Update-Secret` 校验 | 缺失/错误 → 404（不暴露端点）；`constantTimeEqual` 用 `node:crypto` 的 `timingSafeEqual`，长度不等直接 false | PASS |
| Pinggy 域名严格校验 | `const HOSTNAME_RE = /^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.free\.pinggy\.net$/`（单标签、小写、无端口/路径/query/userinfo/IP） | PASS |
| 探活通过后才写 KV | `probeUpstream()` 依次探测 `https://<host>/`（接受 200/401）与 `https://<host>/agent-api/api/v1/agent/me`（接受 200/401/403），`redirect:'manual'`，10s 超时；失败返回 502 不写 KV | PASS |
| 失败保留旧 KV | `kv.put` 仅在探活成功后调用；异常 500 时未写 | PASS |
| Agent 路径限制 + GET/HEAD | `AGENT_PREFIX='/agent-api/api/v1/'`，`classifyAgentRequest()`；非 GET/HEAD → 405 `Allow: GET, HEAD`；`/agent-api` 及 `/agent-api/…` 不匹配 v1 → 404 不进管理代理 | PASS |
| Bearer 原样透传 | `buildProxyHeaders()` 只剔除 hop-by-hop/Host/CF 边缘头，`authorization` 不在剔除列表，Worker 不新增 Authorization | PASS |
| 管理面板 Basic Auth 原样透传 | 同上（`authorization` 保留）；Worker 不做认证、不注入凭据 | PASS |
| 不记录敏感请求头/凭据 | `logEvent()` 只写 `event/status/reason/kind/method`，并对含 authorization/cookie/secret/token/password 的键二次删除 | PASS |
| 私有响应不缓存 | `applyNoStore()` 强制 `Cache-Control: no-store`、`Pragma: no-cache`、`Expires: 0`；控制接口 JSON 同样 no-store | PASS |
| 上游 URL 构造 | `buildTargetUrl()` 用白名单主机名 + 原始 pathname/search；`new URL` 归一化 dot-segment | PASS |
| 错误响应不泄漏内部信息 | 全部为固定 `{"error":"…"}` 常量 | PASS |
| 源码改动 | **`src/index.mjs` 0 字节改动**（sha256 `68edc211…e6dd` 与交付包一致） | PASS |

### 2.1 部署前发现的问题与处置

| # | 发现 | 影响 | 处置 | 状态 |
|---|---|---|---|---|
| F-1 | `wrangler.toml`：`compatibility_date = "2025-01-01"` 但**没有** `compatibility_flags`，而源码 `import { timingSafeEqual } from 'node:crypto'`。Cloudflare 文档：兼容日期 2024-09-23 ~ 2026-08-03 必须显式 `nodejs_compat`，否则 Workers 运行时无法解析该模块；`wrangler deploy --dry-run` 也给出同样告警。离线 Node 测试不会暴露此问题 | 不修复则 Worker 在 Cloudflare 上无法运行 | 在 `wrangler.toml` 增加 `compatibility_flags = ["nodejs_compat"]`（**唯一配置改动，源码不动**）；改动后重跑 35 项测试通过；diff 见 `evidence/wrangler.toml.diff`；`wrangler.toml` 同时按 `DEPLOYMENT.txt` 第 3 步把占位符 `<KV_NAMESPACE_ID>` 换成真实 ID | FIXED（已记录，需你知悉） |
| F-2 | 响应侧 hop-by-hop 头未显式剔除（`applyNoStore()` 复制上游响应头只覆盖三个缓存头）。请求侧已剔除（`STRIP_REQUEST_HEADERS` 16 项） | 低：Cloudflare 运行时会自行处理代理连接头；但任务书 §7「清除 hop-by-hop 请求头和响应头」只做到请求侧 | **未改源码**（按「不得擅自改变业务逻辑」），列为已知缺口 | 已知缺口 |
| F-3 | `handleProxy()` 先读 KV 再判 Agent 方法与 404 规则：KV 为空时 `POST /agent-api/...` 与 `/agent-api` 都返回 503，而不是 405/404 | 观察面：KV 为空时看不到 405/404；单元测试已覆盖 405/404 逻辑 | **未改源码**；线上记录为「受 KV 为空阻断」 | 已知 |
| F-4 | 控制接口先判方法再判 Secret：非 POST 返回 405（会暴露该路径存在）；Secret 缺失/错误才 404 | 与 MVP1.6 报告 §3.1 设计一致 | 不改 | 符合设计 |

## 3. 原测试结果（交付包自带测试）

```text
cd /var/minis/workspace/mvp16d/src/mvp1.6-worker
node --version            → v22.23.2
node --check src/index.mjs → 通过
node --test test/worker.test.mjs
  # tests 35
  # pass 35
  # fail 0
```

- 配置修正（F-1）**之后**复跑同样 35/35 通过（输出存 `evidence/worker-tests-post-config-change.txt`）。
- 测试为 Node 内置 test runner，使用 mock KV 与 mock fetch，**不代表真实 Cloudflare / Pinggy 端到端**。
- 覆盖：控制接口方法/缺密钥/错密钥/非法 JSON/各类非法主机名/探活失败 502/探活成功写 KV；代理 503（KV 空/非法值）、GET 保留 path+query、hop-by-hop 剔除、Cookie 保留、Basic/Bearer 原样、POST 管理路径透传、Agent 五种方法 405、`/agent-api` 非 v1 404、Agent HEAD 转发、no-store、上游 500 透传、网络异常 502、`redirect: manual`。

## 4. 部署前 Cloudflare 检查

| 检查项 | 结果 | 状态 |
|---|---|---|
| 账户 | `9e0da436c88b7484d43f7251cf0cd0c8`（W3621888@gmail.com's Account） | PASS |
| workers.dev 子域名 | 已有 `w3621888`（本轮未改动） | PASS |
| 同名 Worker 冲突 | 部署前 0 个 Worker；部署后仅 `personal-cloud-mvp16-entry` | PASS（无覆盖） |
| 同名 KV 冲突 | 部署前 0 个 KV；新建后仅 1 个 | PASS |
| 套餐 | 仅 `r2_paid` 订阅；Workers/KV 免费额度；未购买任何服务 | PASS |
| DNS / Zone | 账户内 0 个 zone，未触碰任何 DNS 记录 | PASS |
| Token 写权限 | 创建 KV 成功 → 具备 Workers KV 写权限；部署 Worker 成功 → 具备 Workers Scripts 写权限 | PASS |
| `wrangler.toml` 正确性 | 见 F-1（已修正）；`name`、`main`、`workers_dev = true`、`[[kv_namespaces]] binding = "ORIGIN_KV"` 与源码一致 | PASS（修正后） |

任务前快照：`pre-state/`（0 Worker / 0 KV / 0 Zone / subdomain=w3621888）。

## 5. Cloudflare 资源（已创建）

| 项 | 值 |
|---|---|
| Worker 名称 | `personal-cloud-mvp16-entry` |
| Worker 固定 HTTPS URL | **`https://personal-cloud-mvp16-entry.w3621888.workers.dev`** |
| 部署版本 ID | `eaf992d3-85b5-4f4e-925d-958d543ab0fd`（首次部署，wrangler 4.156.0；worker tag `f08115ecbc5643ce948ab586cbc50445`） |
| 部署时间（UTC） | 2026-12-28T04:29:03Z |
| 已部署 settings | `compatibility_date = 2025-01-01`，`compatibility_flags = ["nodejs_compat"]`，binding `ORIGIN_KV → kv_namespace 2700914f42834847bdd70c1c2fccd256`（经 API 读回核实） |
| 已部署 bundle `index.js` | 32,425 字节，sha256 `1fa04a1a8d530aa7004e08ae3df184ba7dc5e7eaf3e3f608b067b5661f036a5b`（从 API `/content/v2` 下载对照） |
| KV Namespace 名称 | `PERSONAL_CLOUD_ORIGIN_KV` |
| KV Namespace ID | `2700914f42834847bdd70c1c2fccd256` |
| KV Binding 名称 | `ORIGIN_KV` |
| KV 数据键 | `PINGGY_ORIGIN_HOST`（当前 KV 中 0 个 key，已核实） |
| Secret `UPDATE_SECRET` | **NO（未配置）** |

## 6. Secret 配置状态

**NO。** 未配置，未生成替代密钥（遵守「不得自行生成另一个密钥后声称服务器端可以正常认证」）。服务器上的 `/home/user/personal-cloud/config/secrets/cloudflare_worker_update_secret.txt`（SHA-256 指纹 `611c59e4…66ab`）我无法访问，也无法从指纹反推明文。

**交接方式（2026-12-28 用户决定）**：**服务器端主动配置**。不经过聊天、GitHub 或普通文件传输；由服务器开发 Agent 在本机读取现有密钥文件，通过标准输入执行
`wrangler secret put UPDATE_SECRET --name personal-cloud-mvp16-entry`。本侧不接触密钥明文。

### 6.1 已核实：`wrangler secret put` 对本 Worker 可用

- 用 wrangler 4.156.0 + 账户级 API Token 实测：`wrangler secret put MVP16D_TEMP_CLI_CHECK --name personal-cloud-mvp16-entry` → `Success! Uploaded secret`；`wrangler secret list` 可见名字；`wrangler secret delete` 删除成功。**该临时占位 secret 已删除，当前 Secret 列表为空（0 项）**。
- 说明：`wrangler secret put` 走 `PUT /accounts/{acc}/workers/scripts/{name}/secrets`，需要**该 Worker 所在账户**的 API Token 带 `Workers Scripts: Edit` 权限；不再需要重新 deploy，Secret 写入后立即生效。
- 本侧无需也无法看到值：`GET …/secrets` 只返回 secret 名称。

### 6.2 供服务器端 Agent 使用的非敏感信息

| # | 问题 | 回答 |
|---|---|---|
| 1 | 已部署 Worker 的准确名称 | `personal-cloud-mvp16-entry` |
| 2 | Cloudflare Account ID 是否已确定 | 是：`9e0da436c88b7484d43f7251cf0cd0c8`（非敏感，Wrangler 需要 `CLOUDFLARE_ACCOUNT_ID`） |
| 3 | Worker 是否已部署到预期 workers.dev 地址 | 是：`https://personal-cloud-mvp16-entry.w3621888.workers.dev`（真实公网 HTTPS 已测通，版本 `eaf992d3-85b5-4f4e-925d-958d543ab0fd`） |
| 4 | 当前是否支持通过 Wrangler CLI 配置 Worker Secret | 是，已实测 `wrangler secret put <KEY> --name personal-cloud-mvp16-entry` 可写；需要带 `Workers Scripts: Edit` 的账户 API Token（或 `wrangler login`）；`CLOUDFLARE_ACCOUNT_ID` 设为上值 |
| 5 | 是否存在安全的服务器端 Cloudflare 凭据配置方式 | 有：① `wrangler login`（OAuth，凭据存 `~/.config/.wrangler/`，不进仓库）；② 专用账户 API Token 仅授 `Workers Scripts: Edit`，只放服务器环境变量或 600 权限文件（如 `~/.config/.wrangler/` 下），不写入项目目录、不提交 git。本侧无法查看服务器是否已有凭据，需服务器端自行确认（`[ -n "$CLOUDFLARE_API_TOKEN" ] && echo set` + `wrangler whoami`，不要打印 Token 值） |

### 6.3 服务器端执行命令（参考，不输出密钥、不落盘到临时文件）

```bash
cd /home/user/personal-cloud
# 先确认凭据存在（只判断是否设置，不打印值）
[ -n "${CLOUDFLARE_API_TOKEN:-}" ] && echo "CLOUDFLARE_API_TOKEN: set" || echo "CLOUDFLARE_API_TOKEN: not set"
export CLOUDFLARE_ACCOUNT_ID=9e0da436c88b7484d43f7251cf0cd0c8
wrangler whoami            # 应显示 W3621888@gmail.com's Account / 9e0da436…

# 标准输入直接读密钥文件（不 echo、不 cat 到终端、不建临时文件）
wrangler secret put UPDATE_SECRET --name personal-cloud-mvp16-entry \
  < config/secrets/cloudflare_worker_update_secret.txt

# 只核对名称，不显示值
wrangler secret list --name personal-cloud-mvp16-entry
# 期望：[ { "name": "UPDATE_SECRET", "type": "secret_text" } ]
```

- wrangler 会去掉 stdin 末尾换行，得到 64 位 hex 值；与 Worker 内 `timingSafeEqual` 比较的 `X-Update-Secret` 值一致即可。
- 若服务器没有 Cloudflare 凭据：**暂停**，不要改走聊天或普通文件；由用户在可信终端用 `wrangler login` 或另一把带 `Workers Scripts: Edit` 权限的 Token 完成上述同一条命令。
- 服务器端完成后告知一声，本侧立即补跑线上测试 6/7（非法主机名 400、不写 KV）并复抓 `wrangler tail` 日志确认无 Secret 明文；本报告 §6/§7 状态随之更新。
- 服务器端切勿：重新生成密钥、改动原密钥文件、把密钥写入 `wrangler.toml`/`.dev.vars` 以外的日志或仓库。

## 7. Cloudflare 侧线上测试结果

测试对象：`https://personal-cloud-mvp16-entry.w3621888.workers.dev`（真实公网 HTTPS，经 Cloudflare 边缘；`wrangler tail` 实时日志同时抓取）。原始输出见 `evidence/live-tests-stage1.txt`。

| # | 任务书 §8 测试项 | 实测 | 结论 |
|---|---|---|---|
| 1 | Worker HTTPS 入口可访问 | TLS 正常、HTTP/2 响应、Cloudflare 边缘可达 | **PASS** |
| 2 | 未配置上游时返回 503 | `GET /` → `503 {"error":"service-unavailable"}`，`GET /favicon.ico` → 503，`HEAD /` → 503；带 `Cache-Control: no-store`、`Pragma: no-cache`、`Expires: 0`，无内部信息 | **PASS** |
| 3 | 更新接口缺少 Secret 时拒绝 | `POST /_control/update-origin`（空/无 `X-Update-Secret`，合法主机名 body）→ `404 {"error":"not-found"}`；KV 仍为 0 个 key | **PASS** |
| 4 | 更新接口错误 Secret 时拒绝 | 带 `X-Update-Secret: wrong-secret-for-test-only` → `404 {"error":"not-found"}`；KV 仍为空 | **PASS** |
| 5 | 错误 HTTP 方法被拒绝 | `GET` → `405`、`PUT` → `405`，均带 `Allow: POST` | **PASS** |
| 6 | 非法主机名被拒绝 | 无法执行：Secret 未配置时任何请求都在 Secret 阶段返回 404，到不了主机名校验。仅在单元测试覆盖（35/35 含 IP、其他域、大写、端口、路径、userinfo 等用例） | **BLOCKED**（依赖 Secret 配置） |
| 7 | 非法上游地址不会写入 KV | 同上；KV 目前 0 key（旁证：所有被拒请求后 KV 仍空） | **BLOCKED**（依赖 Secret 配置） |
| 8 | KV 更新成功后可以读取 | 无法执行：探活要求真实 `*.free.pinggy.net` 主机返回 200/401，本轮无真实 Pinggy 隧道。单元测试用 mock 覆盖 | **BLOCKED**（需真实上游 + Secret） |
| 9 | 更新失败时原 KV 值保持不变 | 同上；单元测试用 mock 覆盖（探活 500 → 502、KV 不变） | **BLOCKED**（需真实上游 + Secret） |
| 10 | Agent API 非 GET/HEAD 返回 405 | 线上 `POST /agent-api/api/v1/agent/me` 得到 `503`（KV 为空时先返回 503，见 F-3），未观察到 405。单元测试覆盖五种方法 405 | **NOT TESTED（线上）** / PASS（mock 单测） |
| 11 | 未知 Agent API 路径返回 404 | 线上 `GET /agent-api`、`GET /agent-api/api/v2/x` 得 `503`，同上受 KV 为空阻断 | **NOT TESTED（线上）** / PASS（mock 单测） |
| 12 | 不存在任何明文 Secret 日志 | 已抓 `wrangler tail` 实时日志：Worker 自身日志只有 `{"event":"control-update","status":404,"reason":"missing-secret"}` 这类事件/状态字段，无 Secret、无 Authorization、无请求体；响应体只有固定错误码。Secret 尚未配置，配置后会再抓一次 | **PASS（当前状态）** / 配置 Secret 后复测 |

**部署后第一轮请求的异常与澄清**：部署完成约 1 分钟内，`GET /` 与 `GET /_control/update-origin` 曾分别返回 Cloudflare 边缘错误 `1042` / `1104`（不是 Worker 代码返回）；约 30 秒后重试用相同请求得到预期的 503 / 405，且 `wrangler tail` 中 Worker 脚本版本为 `eaf992d3…`、无异常。判定为部署后边缘传播时序，**不作为 Worker 缺陷**记录；重测结果见上表。

## 8. 仍未完成 / 服务器端后续联调

| 项 | 状态 | 说明 |
|---|---|---|
| 配置 `UPDATE_SECRET` | 待服务器端执行 | 服务器端 Agent 通过 `wrangler secret put UPDATE_SECRET --name personal-cloud-mvp16-entry` 从本机密钥文件的标准输入写入（见 §6.2/§6.3）；本侧不接触明文 |
| 线上验证测试 6/7（非法主机名 400、不写 KV） | BLOCKED | 等服务器端写入 Secret 后本侧立即补测 |
| 线上验证测试 8/9（需真实 Pinggy 隧道） | BLOCKED | 本轮不负责 Pinggy；由服务器端 watchdog 首次调用时验证 |
| 线上验证测试 10/11（Agent 405/404） | BLOCKED | 需 KV 有合法主机名；真实隧道写入后补测，或评估用隔离测试 Worker（会额外创建资源，未做） |
| 服务器端 `config/cloudflare-worker.json` 写入真实 `worker_url` | 未做（服务器文件本轮禁止修改） | 由服务器端 Agent 填：`https://personal-cloud-mvp16-entry.w3621888.workers.dev` |
| 服务器 watchdog 首次调用 + 真实端到端验收 | 未做 | MVP1.6 报告 §7 的验收清单 |

## 9. 回滚（可回到任务实施之前）

- 任务前快照：`pre-state/`；创建资源登记：`deployed-state.json`
- `rollback.sh`：默认 dry-run；`sh rollback.sh --apply` 只删除 `personal-cloud-mvp16-entry` 与 KV `PERSONAL_CLOUD_ORIGIN_KV (2700914f42834847bdd70c1c2fccd256)`，幂等；不删 workers.dev 子域名 `w3621888`（任务前已有）；Secret 随 Worker 删除消失。
- dry-run 已执行并核对输出（识别到 1 Worker + 1 KV）；`--apply` **未执行**。

## 10. 证据文件

| 文件 | 内容 |
|---|---|
| `pre-state/*.json` | 任务前 Cloudflare 状态（0 Worker / 0 KV / 0 Zone / subdomain） |
| `deployed-state.json` | 本轮创建的资源、版本 ID、bundle 哈希 |
| `rollback.sh` | 幂等回滚脚本 |
| `evidence/wrangler.toml.diff` | 交付配置 → 部署配置的唯一改动（F-1 + 真实 KV ID） |
| `evidence/worker-tests-post-config-change.txt` | 改配置后复跑 35/35 |
| `evidence/wrangler-deploy.txt` | wrangler deploy 输出（含 URL 与版本 ID） |
| `evidence/live-tests-stage1.txt` | 线上测试原始响应 |
| `evidence/worker-settings.json` / `kv-keys.json` / `kv-create-response.json` | 部署 settings、KV 空、KV 创建响应 |
| `evidence/deployed-bundle-v2.js` | 从 Cloudflare 下载的已部署 bundle（multipart） |
