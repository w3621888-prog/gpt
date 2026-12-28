# MVP1.6-H Worker 公网根路径 HTTP 503 诊断报告

- 诊断时间：2026-12-28 13:43 CST（UTC 05:43）
- Worker：`personal-cloud-mvp16-entry`
- Worker URL：`https://personal-cloud-mvp16-entry.w3621888.workers.dev`
- 最新版本：`2371d1ee-56f0-40a7-afcd-3539c2f7b14f`
- 本轮性质：只读故障调查；未读取或输出 `UPDATE_SECRET` 明文，未修改 Secret、KV、Pinggy、Worker 代码或部署版本，未停止/重启服务，未执行真实上游更新。

## 最终结论

**PARTIAL：故障机制已明确定位，但 KV 键的物理状态、当前值内容和 Worker 运行时具体错误分支仍缺少直接读取证据。**

公网侧抓取到的 503 是 **Worker 主动返回的设计内 JSON 503**：

```json
{"error":"service-unavailable"}
```

结合源码，该响应发生在 Worker 读取 `ORIGIN_KV/PINGGY_ORIGIN_HOST` 并校验上游主机名阶段。当前 Worker 运行时没有可接受的有效上游地址；可能原因包括 KV 键缺失、值为空、值不是合法的 `*.free.pinggy.net` 主机名，或 Worker 读取 KV 时异常。历史 Wrangler 日志确认 `ORIGIN_KV` 绑定存在，因此“绑定完全不存在”的可能性较低，但未能通过 KV API 直接核验键和值。

本机直连或显式代理得到的纯文本 `upstream connect error ... connection timeout` 与 Worker 源码响应不一致，且没有 `cf-ray`，应归类为**本机诊断出口链路/代理异常**，不能直接当作 Worker 公网响应或 Pinggy 故障证据。

---

## 一、故障现象

已知现象：

- 公网访问 Worker 根路径返回 HTTP 503。
- `UPDATE_SECRET` 已成功写入，类型为 `secret_text`。
- `ORIGIN_KV` 绑定仍存在。
- 真实上游更新联调尚未执行。

本轮交叉验证结果：

1. 从第三方只读 HTTP 抓取服务访问 Worker 根路径，目标返回：
   - HTTP 状态：`503`
   - `Content-Type: application/json; charset=utf-8`
   - Body：`{"error":"service-unavailable"}`
2. 从当前云主机直接访问和经本地 `127.0.0.1:8118` 代理访问，均得到 `server: envoy` 的纯文本上游连接错误，且未观察到 `cf-ray`。该结果不能证明请求到达了 Cloudflare Worker，也不能证明是 Worker 代码生成的响应。
3. 当前执行环境内没有 MVP1.6 Pinggy watchdog、active/candidate 隧道、public-router、Agent edge proxy 或管理 API 进程；相关本地端口均未监听。

---

## 二、检查过程

### 1. Worker 源码与响应条件

检查文件：

- `preview/public-entry-worker/src/index.mjs`
- `delivery/mvp1.6-worker/src/index.mjs`
- `apps/agent/proxy/update-worker-origin.mjs`
- `apps/agent/proxy/public-router.mjs`
- `apps/agent/proxy/pinggy-mvp16-watchdog.sh`
- `apps/agent/proxy/pinggy-mvp16-status.sh`

预览目录与交付目录中的 Worker 源码哈希一致。

Worker 的 KV 键和主机名白名单为：

```js
export const KV_KEY = 'PINGGY_ORIGIN_HOST';

const HOSTNAME_RE =
  /^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.free\.pinggy\.net$/;
```

`readCurrentHostname()` 的失败分支包括：

- `env.ORIGIN_KV` 不存在或没有 `get()` 方法：`kv-unavailable`
- `kv.get(KV_KEY)` 抛异常：`kv-error`
- KV 值不是字符串或为空：`empty`
- KV 值不匹配 `*.free.pinggy.net`：`invalid`

这些分支在代理请求入口统一转换为：

```js
logEvent('proxy', { status: 503, reason: current.error });
return jsonResponse(503, { error: 'service-unavailable' });
```

也就是说，**当前公网看到的 JSON 503 对应 Worker 的 KV 读取/校验门禁，而不是上游连接失败后的 502。**

如果 KV 中存在合法主机名，但 Worker 访问上游时网络失败，源码返回的是：

```json
{"error":"bad-gateway"}
```

状态码为 502，而不是当前观察到的 JSON 503。

### 2. KV 绑定与 KV 读取验证

历史 Wrangler 日志显示：

- `2026-12-28T05:28:18Z`：`secret put` 成功上传 `UPDATE_SECRET`。
- `2026-12-28T05:28:26Z`：`secret list` 显示：
  - `UPDATE_SECRET`
  - 类型：`secret_text`
- `2026-12-28T05:28:48Z`：`versions view` 返回 Worker 绑定：
  - `env.ORIGIN_KV`
  - 类型：`KV Namespace`
  - 命名空间 ID 前缀：`2700914f****`

但历史 Wrangler 日志中没有执行 `kv key list`、`kv key get` 或 `wrangler tail`，因此没有留下 KV 键值内容或 Worker 运行时日志。

本轮尝试使用本机现有 Cloudflare 凭据直接调用只读 KV API 时，KV namespace、keys、value 以及 Worker script 接口均返回：

```text
HTTP 401
Authentication error
```

历史日志显示当时 Wrangler 使用的是 `CLOUDFLARE_API_TOKEN` 环境变量；该变量未保留在当前 shell 环境中。因此本轮无法直接枚举 KV 键或读取当前值。

### 3. Pinggy 隧道与本地服务状态

执行 MVP1.6 只读状态脚本后，结果为：

- watchdog：`STOPPED`
- active 隧道：`STOPPED`
- candidate 隧道：`STOPPED`
- 当前有效地址：未分配
- 候选地址：无
- 本地 `127.0.0.1:18094` 拆分路由：不可达
- 最近 Worker 更新状态：未知
- MVP1.6 active/candidate 日志和状态文件不存在

端口探测显示以下端口当前均未监听：

- `18082`、`18083`、`18084`、`18085`、`18086`
- `18092`、`18093`、`18094`

进程检查未发现：

- `pinggy-mvp16-watchdog.sh`
- `a.pinggy.io` SSH 隧道
- `public-router.mjs`
- `agent-edge-proxy.mjs`
- 管理 API 或 uvicorn 进程

`runtime/tunnel/` 下没有 MVP1.6 运行文件。旧 MVP15 URL 文件和日志停留在 2026-12-25；MVP15 脚本注释明确说明免费隧道约 60 分钟过期且 URL 每次随机，因此旧文件不能作为当前 KV 值或当前隧道可用的证据。

### 4. 管理面板与 Agent API 路径

Worker 源码中的代理顺序是：

1. 先读取并校验 KV 上游主机名；
2. 再判断请求是否属于 `/agent-api/api/v1/`；
3. 最后转发到 KV 指定的 Pinggy 上游。

因此，KV 门禁失败时，管理面板路径和 Agent API 路径都会在本地路由之前被同一 503 拦截。

本地拆分路由 `public-router.mjs` 的设计为：

- `/agent-api/*`：去掉 `/agent-api` 前缀后转发到 `127.0.0.1:18093`
- 其他路径：原样转发到管理代理 `127.0.0.1:18092`

当前 `18092` 和 `18093` 均未监听，所以即使 KV 恢复，若本地管理代理、Agent edge proxy 或其后端服务未恢复，端到端访问仍会失败。

---

## 三、关键日志及证据

### 1. 公网响应证据

第三方只读抓取结果：

```text
TARGET /
target_http_code=503
target_content_type=application/json; charset=utf-8
target_body={"error":"service-unavailable"}
```

本机出口异常响应（已脱敏，不作为 Worker 根因）：

```text
HTTP 503
Content-Type: text/plain
Server: envoy
Body: upstream connect error or disconnect/reset before headers.
reset reason: connection timeout
```

该响应缺少 Cloudflare 边缘常见的 `cf-ray`，且 body 与 Worker 源码定义不一致。

### 2. Wrangler 历史证据

```text
2026-12-28T05:28:18Z  Success! Uploaded secret UPDATE_SECRET
2026-12-28T05:28:26Z  name: UPDATE_SECRET
                      type: secret_text
2026-12-28T05:28:48Z  env.ORIGIN_KV (2700914f****)  KV Namespace
```

未发现 KV 读取、KV 写入、Worker tail 或运行时异常日志。

### 3. 本地隧道与端口证据

```text
watchdog: STOPPED
active 隧道: STOPPED
candidate 隧道: STOPPED
当前有效地址: 未分配
候选地址: 无
本机 18094 拆分路由: 不可达
```

```text
18082 NOT_LISTENING
18083 NOT_LISTENING
18084 NOT_LISTENING
18085 NOT_LISTENING
18086 NOT_LISTENING
18092 NOT_LISTENING
18093 NOT_LISTENING
18094 NOT_LISTENING
```

### 4. KV API 直接验证结果

当前本地 Cloudflare 凭据对 KV namespace、KV keys、KV value 和 Worker script 读取接口均返回 `401 Authentication error`。因此：

- 不能直接确认 `PINGGY_ORIGIN_HOST` 键是否物理存在；
- 不能读取或报告其完整主机名；
- 不能区分 `empty`、`invalid`、`kv-error` 或 `kv-unavailable` 中的具体运行时分支。

本轮没有尝试绕过权限、重置令牌或重新配置 Secret。

---

## 四、503 产生原因

### 已确认的直接原因

公网请求到达 Worker 后，`handleProxy()` 首先调用 `readCurrentHostname()`。当前 Worker 未能从 `ORIGIN_KV` 获得一个合法的 `*.free.pinggy.net` 主机名，因此在代理请求前主动返回：

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json; charset=utf-8
Cache-Control: no-store

{"error":"service-unavailable"}
```

这不是 Pinggy 隧道超时直接产生的响应。若 KV 主机名合法但 Pinggy 或本地服务不可达，源码通常会进入 `fetch()` 异常分支并返回 502 `{"error":"bad-gateway"}`；若 Pinggy 边缘自身返回 HTTP 错误，Worker 会透传上游响应。当前 JSON body 与 KV 门禁分支完全匹配。

### 仍未闭合的具体分支

以下四种情况都会产生同一个对外 503：

1. `PINGGY_ORIGIN_HOST` 键不存在；
2. 键存在但值为空或不是字符串；
3. 值存在但不符合 `*.free.pinggy.net` 白名单，例如使用了其他域名后缀、IP、带端口/路径的 URL；
4. Worker 运行时读取 KV 抛异常，例如 KV 绑定权限、命名空间状态或临时读取故障。

历史日志证明 `ORIGIN_KV` 绑定曾成功配置，但不能证明当前 KV 值正确，也不能排除 KV 读取异常。

---

## 五、重点问题回答

### 1. HTTP 503 是由 Worker 主动返回，还是其他环节产生？

**从公网侧第三方抓取证据看，是 Worker 主动返回的 JSON 503。**

本机直接访问或经本地代理得到的 Envoy 纯文本 503 是诊断出口链路异常，不能作为 Worker 响应证据。

### 2. 触发 503 的具体代码条件是什么？

触发位置是 `index.mjs` 的代理入口：

- `ORIGIN_KV` 不可用；
- `kv.get('PINGGY_ORIGIN_HOST')` 抛异常；
- KV 值为空或不是字符串；
- KV 值不匹配 `^[a-z0-9](...)?\.free\.pinggy\.net$`。

以上任一条件都会记录内部 reason，但对外统一返回 `{"error":"service-unavailable"}`。

### 3. 当前 KV 中是否存在有效上游地址？

**Worker 运行时视角：当前没有可接受的有效上游地址。**

- KV 键物理存在性：未直接验证；
- KV 当前值：未取得，因此没有可脱敏报告的主机名；
- 历史 Wrangler 日志确认 `ORIGIN_KV` 绑定存在；
- 旧 MVP15 本地 URL 文件不能被当作当前 KV 值。

### 4. 当前 Pinggy 隧道是否正常？

**在当前执行环境内不正常：未发现 MVP1.6 watchdog、active/candidate 隧道或 SSH 进程，没有有效 URL/状态文件，本地 `18094` 也不可达。**

这只能证明当前主机/网络命名空间内的隧道和本地入口未运行；不能替代 Cloudflare 侧 KV 状态核验。

### 5. Worker 能否访问当前上游？

**当前请求在 KV 读取/校验阶段就被拦截，尚未进入向上游发起 `fetch()` 的阶段，因此无法证明 Worker 已访问到 Pinggy 上游。**

即使 KV 恢复为合法主机名，当前本地 `18094`、`18093`、`18092` 及后端端口均未监听，端到端访问仍可能失败；但那种失败按当前源码更可能表现为 502 或上游透传错误，而不是本次 JSON 503。

### 6. 管理面板与 Agent API 分别受到什么影响？

- **管理面板**：所有非 `/agent-api/` 路径都经过同一 KV 门禁，因此公网管理面板当前会收到该 503；本地管理代理 `18092` 和管理 API `18086` 也未监听。
- **Agent API**：`/agent-api/api/v1/...` 同样先经过 KV 门禁，因此当前公网 Agent API 也被同一 503 阻断；本地 Agent edge proxy `18093` 未监听。KV 恢复后，Worker 仍只允许 Agent API 的 `GET`/`HEAD`，其他方法会在 Worker 边界返回 405。

### 7. 下一轮最小修复方案是什么？

下一轮需另行授权，建议按以下顺序执行：

1. **只读核验 KV**：使用服务器上已有授权方式或 Cloudflare 控制台确认 `PINGGY_ORIGIN_HOST` 是否存在、是否为空、是否为合法 `*.free.pinggy.net` 主机名；报告中继续脱敏。
2. **恢复本地服务与 MVP1.6 隧道**：按现有脚本启动管理 API、Agent edge proxy、public-router 和 Pinggy watchdog；本轮未执行启动或重启。
3. **验证本地入口**：确认 `127.0.0.1:18094/`、`/agent-api/api/v1/agent/me` 以及 Pinggy 公网 URL 的探活结果符合脚本预期。
4. **通过既有控制端更新 KV**：使用 `update-worker-origin.mjs` 和现有 `UPDATE_SECRET` 文件提交新鲜主机名。Worker 会先探测上游，探测通过后才写入 KV；不应在未探活时手工改 KV。
5. **公网复验**：从外部网络验证 Worker 根路径和 Agent API，预期不再返回 `{"error":"service-unavailable"}`。
6. **若域名格式不匹配**：当前白名单只接受 `*.free.pinggy.net`。如果实际隧道只提供 `*.pinggy.link` 或其他域名，需要先确认是否应使用受支持的免费域名；只有确认域名策略或代码缺陷后才考虑修改 Worker 代码。

### 8. 修复是否需要修改 KV、Pinggy 或 Worker 代码？

- **KV：大概率需要写入有效主机名**，但应优先通过现有 Worker 控制端和探活流程更新，不建议绕过探活直接手工写入。
- **Pinggy/本地服务：很可能需要恢复运行**，因为当前环境没有活动隧道和本地监听；但本轮未修改 Pinggy 配置或进程。
- **Worker 代码：当前没有证据表明需要修改或重新部署**。现有 503 是源码定义的预期门禁行为。只有在确认 KV 读取异常、域名白名单策略不匹配或代码缺陷后，才需要代码变更。
- **`UPDATE_SECRET`：无需重新配置**。历史日志已确认写入成功且类型正确。

---

## 六、受影响功能

当前可能受影响的功能包括：

- 公网管理面板首页、静态资源和管理 API 代理；
- 公网 Agent API 的 `GET`/`HEAD` 请求；
- 依赖 Worker 公网入口的前端登录态、项目列表和文件管理请求；
- MVP1.6 蓝绿隧道自动更新流程：当前 watchdog 未运行，因此不会自动产生新的 Pinggy 主机名并更新 KV。

不受当前 KV 门禁影响的是 Worker 控制端点 `POST /_control/update-origin` 的方法与密钥校验逻辑；但该端点本轮未被调用，且真实更新必须等上游健康检查通过。

---

## 七、风险与回滚方案

### 本轮变更风险

本轮只执行只读 HTTP 请求、进程/端口检查、日志读取和源码阅读，没有修改 Cloudflare 资源、KV、Secret、Pinggy、本地服务或 Worker 代码，因此无需回滚本轮操作。

### 下一轮修复风险

1. **KV 更新风险**
   - 控制端会先从 Cloudflare 边缘探测上游；探测失败时不会写入 KV，可避免把明显不可达的主机名写入。
   - 若 KV 写入返回 500，应检查 KV 绑定、命名空间权限、配额和临时故障，不应反复提交同一更新。

2. **Pinggy 免费隧道风险**
   - 免费隧道 URL 随机且会过期；当前 MVP1.6 watchdog 未运行，无法自动轮换。
   - 若新隧道在 Worker 探活时不可达，更新会停留在 502 `origin-unreachable`，旧 KV 不会被覆盖。

3. **回滚方式**
   - 下一轮更新前，如具备只读权限，应记录 KV 当前值的脱敏主机名、元数据和更新时间。
   - 若新主机名更新后异常，可在获得授权后通过同一控制端恢复到已知且仍健康的旧主机名；若旧免费 URL 已过期，则回滚价值有限，应先恢复隧道并生成新 URL。
   - 若更新后出现 502 或上游透传错误，应优先排查 Pinggy、public-router、Agent edge proxy 和后端服务，而不是回滚 Worker 代码。

4. **Worker 版本回滚**
   - 当前没有新部署，也没有证据表明需要回滚 Worker 版本。
   - 若后续确认是新版本代码缺陷，应使用既有版本管理和部署流程处理；本轮不执行部署或资源删除。

---

## 八、未闭合证据

1. 未能直接读取 KV namespace、`PINGGY_ORIGIN_HOST` 键和值；当前 Cloudflare 凭据返回 401。
2. 未取得 Worker 运行时日志，因此无法在 `empty`、`invalid`、`kv-error`、`kv-unavailable` 之间确定唯一内部 reason。
3. 当前云主机出口到 `workers.dev` 的链路存在 Envoy 异常，本机 curl 结果不能替代公网第三方抓取或 Cloudflare 日志。
4. 当前执行环境中的本地服务和隧道均未运行；无法判断这些进程是被有意停止、异常退出，还是运行在其他执行环境/命名空间。

## 最终判定

**PARTIAL：**

- 已明确：公网 JSON 503 由 Worker 在 KV 上游主机名缺失、为空、非法或读取异常时主动返回；当前不是已证实的 Pinggy 超时响应。
- 已明确：当前环境内 Pinggy 隧道和本地拆分路由/后端端口均不可用，端到端恢复前需要另行授权启动和验证。
- 未闭合：KV 键物理存在性、当前脱敏主机名、Worker 运行时具体错误分支和运行日志。下一轮应先做只读 KV 核验，再恢复隧道与本地服务，并通过既有控制端执行经过探活的真实上游更新。
