# MVP1.6-E：Worker 源码定位与安全交付报告

- 报告时间：2026-12-28（Asia/Shanghai，UTC+8）
- 任务范围：仅定位、验证、打包 MVP1.6 已完成离线测试的 Cloudflare Worker 源码，并准备交付物。
- 未执行：Cloudflare 登录或部署、GitHub 推送、Pinggy 隧道启动、平台 Caddy/Nginx/Supervisor 修改、P1–P5 数据库修改、正式服务修改、Secret 明文读取或复制。

---

## 1. 最终结论

**原始 Worker 源码已找到，源码与原有测试均完整，本地测试 35/35 通过。**

- 原始源码目录：`/home/user/personal-cloud/preview/public-entry-worker/`
- Worker 主入口：`/home/user/personal-cloud/preview/public-entry-worker/src/index.mjs`
- 原始测试文件：`/home/user/personal-cloud/preview/public-entry-worker/test/worker.test.mjs`
- Wrangler 配置：`/home/user/personal-cloud/preview/public-entry-worker/wrangler.toml`
- MVP1.6 报告：`/home/user/personal-cloud/reports/MVP1.6-stable-entry-report.md`
- 可检查交付目录：`/home/user/personal-cloud/delivery/mvp1.6-worker/`
- ZIP 交付包：`/home/user/personal-cloud/delivery/mvp1.6-worker-source.zip`

当前源码行为与 MVP1.6 报告描述的 Worker 安全边界**未发现差异**。需要注意：MVP1.6 原报告没有记录源码 SHA-256，因此无法独立证明文件自 2026-12-25 报告生成后从未发生字节级变化；本次报告记录的是当前定位版本及其原始测试结果。交付目录与原始目录中的 `src/index.mjs`、`test/worker.test.mjs` 已做逐字节比对，完全一致。

源码交付和离线验证条件已具备；**真实 Cloudflare 部署尚未具备完成条件**，仍需授权操作员配置 KV Namespace ID、设置 Worker Secret 并执行部署和真实端到端验收。

---

## 2. 源码定位结果

### 2.1 命中位置

在 `/home/user/personal-cloud` 内检索 `PINGGY_ORIGIN_HOST`、`ORIGIN_KV`、`/_control/update-origin`、`wrangler.toml` 和 `worker.test.mjs` 后，Worker 实现仅命中以下主目录：

```text
/home/user/personal-cloud/preview/public-entry-worker/
├── .gitignore
├── .mvp16-contract.md
├── README.md
├── deploy/
│   └── cloudflare-worker.example.json
├── package.json
├── src/
│   └── index.mjs
├── test/
│   └── worker.test.mjs
└── wrangler.toml
```

服务器侧更新客户端位于 `apps/agent/proxy/`，包括 `update-worker-origin.mjs` 及其测试；它们不是本次 Worker 源码包的必需组成部分，因此未复制进交付目录，也未修改。

### 2.2 配置与依赖检查

- `wrangler.toml` 中 Worker 名为 `personal-cloud-mvp16-entry`，启用 `workers_dev = true`。
- KV Binding 为 `ORIGIN_KV`，KV ID 是明确占位符 `<KV_NAMESPACE_ID>`。
- 配置中没有真实 Cloudflare Account ID、API Token、Secret 或真实 Worker URL。
- `package.json` 声明 `type: module`、Node `>=20`，运行时和开发依赖均为空。
- 目录中未发现 `.dev.vars`、`.env`、真实 `deploy/cloudflare-worker.json`、`node_modules/` 或 `.wrangler/`。

---

## 3. 源码与 MVP1.6 测试版本一致性核对

以下结论来自对实际文件内容的检查，不是仅凭目录名或报告描述判断。

| 核对项 | 实际源码情况 | 位置 | 结论 |
|---|---|---|---|
| `ORIGIN_KV` 绑定 | Wrangler 配置声明 `binding = "ORIGIN_KV"`；运行时从 `env.ORIGIN_KV` 读写。 | `wrangler.toml`；`src/index.mjs` | 一致 |
| KV 键名 | 常量 `KV_KEY = 'PINGGY_ORIGIN_HOST'`。 | `src/index.mjs:17` | 一致 |
| 更新入口 | 仅 `POST /_control/update-origin` 进入控制处理；其他方法返回 `405`。 | `src/index.mjs:18,151-155,335-337` | 一致 |
| `X-Update-Secret` 校验 | 从请求头读取 `X-Update-Secret`，与 `env.UPDATE_SECRET` 做常量时间比较；缺失或错误均返回 `404`。 | `src/index.mjs:157-167` | 一致 |
| Pinggy 严格域名 | 正则为 `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.free\.pinggy\.net$`，只允许 `.free.pinggy.net` 前有一个子域标签；拒绝多级子域、IP、localhost、端口、路径、query、userinfo 和大写域名。 | `src/index.mjs:24,73-75,174-178` | 一致 |
| 更新前健康检查 | 写入 KV 前依次探测 `https://<hostname>/` 和 `https://<hostname>/agent-api/api/v1/agent/me`；根路径接受 `200/401`，Agent 探测接受 `200/401/403`；使用 `redirect: 'manual'` 和约 10 秒超时。 | `src/index.mjs:113-145,186` | 一致 |
| 健康检查失败保留旧 KV | 探活失败时返回 `502` 并在 `kv.put` 前退出；测试确认旧值仍为 `old.free.pinggy.net`，且没有新增写入。 | `src/index.mjs:186-190`；`test/worker.test.mjs:180-230` | 一致 |
| Agent API 前缀 | 仅 `/agent-api/api/v1/` 前缀进入 Agent 边界；`/agent-api`、`/agent-api/`、`/agent-api/other`、`/agent-api/api/legacy` 均返回 `404`。 | `src/index.mjs:19,252-262,280-285` | 一致 |
| Agent 仅允许 GET、HEAD | Agent 前缀下的 `POST/PUT/DELETE/PATCH` 返回 `405` 和 `Allow: GET, HEAD`；HEAD 可转发上游。 | `src/index.mjs:275-279`；`test/worker.test.mjs:371-413` | 一致 |
| 保留原始 Bearer Token | 转发请求复制原始请求头；`Authorization` 不在删除集合中，测试确认 Bearer 值逐字保留且不新增 Authorization。 | `src/index.mjs:28-46,215-224,298-306`；`test/worker.test.mjs:330-345` | 一致 |
| 管理面板 Basic Auth | Worker 不删除或替换 `Authorization`，Basic 头逐字透传；测试确认只有一个原始 Basic Authorization。Worker 本身不实现管理认证，按 MVP1.6 设计由现有上游 Basic Auth 链路执行认证。 | `src/index.mjs:215-224`；`test/worker.test.mjs:310-328`；`README.md:71-72` | 一致；认证执行点仍在上游 |
| 禁止记录敏感信息 | 日志只输出事件、状态码、原因和分类；存在防御性敏感键删除逻辑，不记录 query、Authorization、Cookie、body、Secret 或上游响应体。 | `src/index.mjs:77-91,159-166,188-199,267-283,312-322` | 一致 |
| 私有响应不缓存 | 代理响应统一设置 `Cache-Control: no-store`、`Pragma: no-cache`、`Expires: 0`；JSON 错误响应也设置相同头。 | `src/index.mjs:54-63,226-236,321` | 一致 |

### 3.1 差异说明

未发现当前源码与 MVP1.6 报告在上述 Worker 行为上的功能差异，因此没有补写或替换任何实现。

唯一需要如实说明的是：MVP1.6 报告未包含源码文件 SHA-256，故缺少“报告生成时哈希”这一基线；本次只能证明当前文件通过原有测试、与报告描述一致，并记录交付时哈希。

---

## 4. 原始测试复跑结果

### 4.1 执行命令

```bash
cd /home/user/personal-cloud/preview/public-entry-worker
node --version
node --check src/index.mjs
node --test test/worker.test.mjs
```

### 4.2 结果

- Node 版本：`v22.24.0`
- 语法检查：通过
- 测试命令：`node --test test/worker.test.mjs`
- 测试总数：**35**
- 通过数量：**35**
- 失败数量：**0**
- 跳过、取消、待办：0
- 测试耗时：约 `233.38 ms`

测试直接导入原始源码：

```js
import { handleRequest, KV_KEY } from '../src/index.mjs';
```

测试使用原有 mock KV 与 mock fetch，没有重写测试来迁就当前代码。测试输出中的 `# {"event": ...}` 是 Worker 自身的最小结构化日志，不包含 Secret、Authorization、Cookie、query 或请求体。

---

## 5. SHA-256 校验结果

### 5.1 原始源码与测试文件

| 文件 | SHA-256 |
|---|---|
| `/home/user/personal-cloud/preview/public-entry-worker/src/index.mjs` | `68edc211bb74ec13c82e420b9501250d1408784ac4588cc65beb74ec7bcbe6dd` |
| `/home/user/personal-cloud/preview/public-entry-worker/test/worker.test.mjs` | `c1dc3bce93dd5f21a51747bd37bcdd431d444fa9f58c57395c947b2fd3ab03fa` |

交付副本中的对应文件已通过 `cmp` 逐字节比对：

- `src/index.mjs`：与原始文件一致。
- `test/worker.test.mjs`：与原始文件一致。

### 5.2 交付目录文件清单

`SHA256SUMS` 已在交付目录内生成，并通过 `sha256sum -c SHA256SUMS` 校验。

| 交付文件 | 大小（字节） | SHA-256 |
|---|---:|---|
| `deploy/cloudflare-worker.example.json` | 597 | `5a1f2fc78a3d916886cf1c3d8b306c233e15d3c9e262e571fdf885f154041d16` |
| `DEPLOYMENT.txt` | 2535 | `8f9e9a3d4a06a2eaf3de8ad616f5d131e3907a2b35845d8b824f74659186a5b2` |
| `.gitignore` | 241 | `d73600b383e04d342a50ca3c282759a80efdff328691d756f7d9c812e7cbf1b1` |
| `.mvp16-contract.md` | 5074 | `b5cc922dac90769dbfbbab9f5db6ed719a12fa4164c9f95eef30fac97637c25b` |
| `package.json` | 374 | `268802bc42eb5bd634661867d5f2bef7bcc1f00f434edf8437b04bdecea532f1` |
| `README.md` | 5988 | `07f7a0d977ee8eb0caeff0fe5cdcece3e4b3d6df88991398c5618da03b0e5dad` |
| `SHA256SUMS` | 767 | `1fd134f15703a7efaf0aadcbf686987d3cf3f98604fa7f4100618d4cfcaad973` |
| `src/index.mjs` | 11962 | `68edc211bb74ec13c82e420b9501250d1408784ac4588cc65beb74ec7bcbe6dd` |
| `test/worker.test.mjs` | 16273 | `c1dc3bce93dd5f21a51747bd37bcdd431d444fa9f58c57395c947b2fd3ab03fa` |
| `wrangler.toml` | 841 | `ecb4a5dc9c21bf818e64bad220c150cf760d3421443058aaea71a5fa7819e4f0` |

### 5.3 ZIP 校验

- ZIP 路径：`/home/user/personal-cloud/delivery/mvp1.6-worker-source.zip`
- 大小：`17342` 字节
- SHA-256：`0089ae204b3d42d8b3985edad8b35353e452908ecc8d8d1d7016da84a293cd52`
- ZIP 完整性检查：通过，无损坏条目。
- ZIP 条目数：10 个文件，顶层目录为 `mvp1.6-worker/`。

### 5.4 本地更新密钥文件元数据

仅检查了文件存在性、权限、大小和格式，未输出明文，也未复制到交付目录或报告：

- 路径：`/home/user/personal-cloud/config/secrets/cloudflare_worker_update_secret.txt`
- 存在：是
- 权限：`-rw-------`（`600`）
- 大小：`65` 字节
- 格式：1 行，64 位十六进制字符加单个换行，格式校验通过。
- 交付目录扫描结果：未发现该密钥的精确字节内容；未发现 `.dev.vars`、`.env`、真实 Cloudflare 配置、PEM/KEY 文件、`node_modules/` 或 `.wrangler/`。

---

## 6. 交付物内容

### 6.1 可直接检查的目录

```text
/home/user/personal-cloud/delivery/mvp1.6-worker/
├── .gitignore
├── .mvp16-contract.md
├── DEPLOYMENT.txt
├── README.md
├── SHA256SUMS
├── deploy/
│   └── cloudflare-worker.example.json
├── package.json
├── src/
│   └── index.mjs
├── test/
│   └── worker.test.mjs
└── wrangler.toml
```

其中：

- `wrangler.toml` 是配置模板，KV Namespace ID 保留为 `<KV_NAMESPACE_ID>`。
- `deploy/cloudflare-worker.example.json` 只含非敏感示例字段。
- `DEPLOYMENT.txt` 是本次新增的简短部署说明。
- `SHA256SUMS` 覆盖除自身以外的全部交付文件。
- 原有测试、源码、README、契约文件和 `.gitignore` 均原样保留。

### 6.2 明确未放入交付包的内容

以下内容均未复制到 ZIP 或交付目录：

- Cloudflare API Token；
- `UPDATE_SECRET` 明文；
- Basic Auth 密码；
- Agent Token；
- 服务器其他密钥；
- 含敏感凭据的 `.env`、`.dev.vars` 或真实部署配置。

测试文件中的 `test-secret-value`、`real-secret`、`wrong`、`Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==`、`Bearer eyJ.test.token` 等均为原有离线测试使用的明显模拟值，不是真实凭据。

---

## 7. Cloudflare 部署 Agent 如何取得交付物

### 7.1 同一台服务器上的 Agent

如果 Cloudflare 部署 Agent 与本任务运行在同一台服务器，可直接读取：

```text
/home/user/personal-cloud/delivery/mvp1.6-worker/
```

或读取 ZIP：

```text
/home/user/personal-cloud/delivery/mvp1.6-worker-source.zip
```

建议部署 Agent 先校验：

```bash
cd /home/user/personal-cloud/delivery/mvp1.6-worker
sha256sum -c SHA256SUMS
```

ZIP 本身的 SHA-256 应为：

```text
0089ae204b3d42d8b3985edad8b35353e452908ecc8d8d1d7016da84a293cd52
```

### 7.2 独立 Cloudflare 部署 Agent

如果部署 Agent 位于另一台主机或另一个执行环境，应由授权操作员通过安全文件传输通道取得：

```text
/home/user/personal-cloud/delivery/mvp1.6-worker-source.zip
```

传输后应核对 ZIP SHA-256，并在解压目录中执行：

```bash
sha256sum -c SHA256SUMS
node --check src/index.mjs
node --test test/worker.test.mjs
```

预期结果为 35/35 通过。

### 7.3 Secret 传递方式

`UPDATE_SECRET` 不包含在 ZIP 中。授权操作员应通过受控终端、秘密管理器或其他安全通道单独提供给部署流程，并在 Cloudflare 中执行：

```bash
wrangler secret put UPDATE_SECRET
```

不得把 Secret 写入 `wrangler.toml`、`package.json`、JSON 示例、报告、日志、Git 提交或 ZIP 包。

---

## 8. 当前部署条件与未解决事项

### 8.1 已具备的条件

- 原始 Worker 源码已定位且文件完整。
- 原有离线测试可运行，结果为 35/35 通过。
- 源码与测试副本逐字节一致。
- Wrangler 配置模板、非敏感示例、测试、部署说明和校验值已打包。
- 交付目录和 ZIP 均可直接检查。
- 本地更新密钥文件存在、权限为 `600`、格式合法，但未被读取为明文或复制进交付物。

### 8.2 尚不能标记为“部署完成”的事项

1. 尚未执行 `wrangler login` 或任何 Cloudflare 账户授权。
2. 尚未创建真实 KV Namespace，`wrangler.toml` 中仍是占位符 `<KV_NAMESPACE_ID>`。
3. 尚未在 Cloudflare Worker 中配置真实 `UPDATE_SECRET`。
4. 尚未执行 `wrangler deploy`，因此没有真实 `workers.dev` URL。
5. 尚未进行真实 Cloudflare 边缘、KV 传播、Pinggy 隧道、Basic Auth、Bearer Token 和公网端到端验收。
6. 本次测试全部为 Node mock 离线测试，不能替代真实部署验收。
7. MVP1.6 原报告未提供源码哈希基线；本次只能证明当前版本与报告描述一致、测试通过及交付副本一致。
8. 服务器侧 Pinggy 蓝绿轮换、watchdog 和更新客户端不属于本次 Worker ZIP 的必需内容；本次未启动、修改或验证这些进程。

### 8.3 部署 Agent 后续最小步骤

```bash
cd /home/user/personal-cloud/delivery/mvp1.6-worker

# 1. 校验包完整性
sha256sum -c SHA256SUMS

# 2. 复跑离线测试
node --check src/index.mjs
node --test test/worker.test.mjs

# 3. 由授权操作员完成 Cloudflare 登录、KV 创建和配置替换
wrangler login
wrangler kv namespace create ORIGIN_KV
# 将返回的 KV id 填入 wrangler.toml

# 4. 通过安全通道设置 Worker Secret
wrangler secret put UPDATE_SECRET

# 5. 部署（本报告未执行此步骤）
wrangler deploy
```

---

## 9. 边界遵守说明

本次仅执行源码定位、内容核验、离线测试、哈希计算、打包和报告生成。未推送 GitHub，未修改 Cloudflare 账户或 Worker，未部署 Worker，未启动 Pinggy 隧道，未修改平台 Caddy/Nginx/Supervisor 配置，未修改 P1–P5 数据库或正式服务，也未安装不必要的新依赖。
