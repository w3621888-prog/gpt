# MVP1.5：稳定公网入口与外部 Agent 首次连接报告

- 报告时间：2026-12-25（UTC，Asia/Shanghai UTC+8）
- 项目根目录：`/home/user/personal-cloud`
- 本轮范围：在 MVP1.4 本地控制面与 Agent 只读 API 基础上，新增独立 Agent 边缘代理、公网拆分路由、临时 HTTPS 隧道，并经真实公网地址完成 Agent 认证、项目授权隔离、文件只读读取、管理路由隔离、Token 撤销即时失效的端到端验收；验收后清理全部测试数据。
- 明确不包含：Agent 写入/删除文件、Shell 或命令执行、依赖安装/构建/测试/服务启动接口、Runner、MCP、操作系统级隔离、生产级稳定域名与 TLS 证书、平台反向代理（Caddy/Nginx/Supervisor）改动。
- 安全约束遵守：未使用 `sudo`/`apt`、未创建系统用户、未改动平台 Supervisor/Caddy/Nginx、未触碰 P1–P5 正式数据库、未执行 git 提交/推送、未使用 `pkill`/`killall`，进程一律按各自 PID 文件停止。

## 1. 实际实现

### 1.1 总体链路（全部绑定 `127.0.0.1`，仅回环可达）

```text
公网 HTTPS（Pinggy 边缘 TLS 终止）
        │
        ▼
127.0.0.1:18094  公网拆分路由 public-router.mjs
        ├── /agent-api/*  →  127.0.0.1:18093  Agent 边缘代理 agent-edge-proxy.mjs
        │                            └── 127.0.0.1:18086  管理 API（Agent Bearer 认证）
        └── 其余所有路径  →  127.0.0.1:18092  现有 Basic Auth 管理代理（未改动）
                                        ├── 127.0.0.1:18091  Vite 管理面板预览
                                        └── 127.0.0.1:18086  管理 API（管理 Token 注入）
```

### 1.2 现有服务（MVP1.4 组件，本轮按既有脚本启动，未重构）

| 端口 | 组件 | 启动方式 | 说明 |
|---|---|---|---|
| 18086 | 管理 API（Python `http.server`） | `./apps/management-api/start.sh` | 健康检查 `GET /health`；Agent Bearer 只读 API 与管理 Token 写路由共存于同一后端。 |
| 18091 | 管理面板 Vite 生产预览 | `vite preview --host 127.0.0.1 --port 18091` | 复用已有 `dist` 构建产物，未重构前端。 |
| 18092 | 现有 Basic Auth 代理 | `./preview/admin-panel-mvp1/scripts/auth-proxy-start.sh` | 浏览器 Basic 认证通过后，对管理前缀注入服务间管理 Token；本轮未修改其认证与注入行为。 |

### 1.3 本轮新增：Agent 边缘代理（18093）

实现文件：`apps/agent/proxy/agent-edge-proxy.mjs`；启停脚本：`apps/agent/proxy/start.sh`、`stop.sh`。

职责与边界：

- **仅放行 6 类 GET 精确路径白名单**（路径参数约束为非斜杠段）：
  - `GET /api/v1/agent/me`
  - `GET /api/v1/agent/projects`
  - `GET /api/v1/projects/{project_id}`
  - `GET /api/v1/projects/{project_id}/instructions`
  - `GET /api/v1/projects/{project_id}/files`
  - `GET /api/v1/projects/{project_id}/files/content`
- 白名单正则：项目单项 `^/api/v1/projects/[^/]+$`；项目子资源 `^/api/v1/projects/[^/]+/(instructions|files|files/content)$`。
- **方法或路径不在白名单时在边缘直接拒绝**：GET 未命中返回 `404`，非 GET 返回 `405`，不触达上游。
- **Authorization 原样透传**：仅当请求头为 `Bearer <TOKEN>` 时保留原值；Basic、空值或其它类型一律删除，不上传给上游。代理不覆盖、不注入管理 Token，也不加载任何凭据文件。
- 上游固定 `http://127.0.0.1:18086`，保留原始 query；上游连接失败返回 `502`，不存在回退到管理 Token 认证的路径。
- 访问日志只记录：UTC 时间、来源 IP、方法、路径（不含 query）、状态码；绝不输出 Authorization、Cookie 或任何请求头。
- 本进程不读取 `config/secrets/` 下任何文件。

### 1.4 本轮新增：公网拆分路由（18094）

实现文件：`apps/agent/proxy/public-router.mjs`；启停脚本：`apps/agent/proxy/router-start.sh`、`router-stop.sh`。

- `/agent-api/` 前缀：剥掉前缀后转发到 18093，query 保留。示例：
  - 公网 `https://<host>/agent-api/api/v1/agent/me` → `http://127.0.0.1:18093/api/v1/agent/me`
- 其余所有请求原样转发到现有 18092 管理代理；管理面板的 Basic 认证与管理 Token 注入链路保持原样。
- 拆分进程自身不加载任何 Token、密码或凭据；认证分别由 18093（后端 Agent Bearer）与 18092（浏览器 Basic + 管理 Token）各自负责。
- WebSocket 升级（管理面板 HMR）按相同前缀拆分透传。

### 1.5 本轮新增：Pinggy 临时隧道脚本

目录：`apps/agent/proxy/`，目标本地端口为 18094（不复用、不破坏 MVP1.1 既有 Pinggy 脚本与 18092 链路）。

| 脚本 | 作用 |
|---|---|
| `pinggy-start.sh` | 启动隧道守护进程，等待公网 URL 落盘。 |
| `pinggy-status.sh` | 查看守护/隧道进程、公网地址、回环路由健康与 TLS 校验结果（不输出凭据）。 |
| `pinggy-stop.sh` | 仅按 PID 文件停止守护进程与 SSH 隧道；不停止本机回环服务。 |
| `pinggy-watchdog.sh` | SSH 隧道保活与自动重连；URL 写入 `runtime/tunnel/public-url-mvp15.txt`，全部候选写入 `runtime/tunnel/pinggy-urls-mvp15.txt`。 |

### 1.6 新增文件清单

```text
apps/agent/proxy/agent-edge-proxy.mjs      # 18093 Agent 边缘代理
apps/agent/proxy/start.sh / stop.sh        # 18093 启停（PID: runtime/pid/agent-edge-proxy.pid）
apps/agent/proxy/public-router.mjs        # 18094 公网拆分路由
apps/agent/proxy/router-start.sh / router-stop.sh  # 18094 启停（PID: runtime/pid/public-router.pid）
apps/agent/proxy/pinggy-start.sh / pinggy-status.sh / pinggy-stop.sh / pinggy-watchdog.sh
logs/agent-edge-proxy.{stdout,stderr}.log
logs/public-router.{stdout,stderr}.log
logs/pinggy-mvp15.log
runtime/tunnel/public-url-mvp15.txt       # 当前会话公网 URL（临时）
runtime/tunnel/pinggy-urls-mvp15.txt      # 本会话全部候选 URL
```

## 2. 免费公网入口选型与费用

### 2.1 选型结论：Pinggy 免费层 SSH 隧道（临时备用，非生产入口）

- 方式：`ssh -p 443 -R 0:127.0.0.1:18094 a.pinggy.io`，由 Pinggy 边缘提供 HTTPS 终止与公网域名，回源到本机 18094。
- 费用：免费层 0 元；本轮未购买 Pro、未绑定自定义域名。
- **免费层限制（必须知晓）**：
  - 隧道 **60 分钟过期**；
  - 每次重连 **URL 随机变化**，不是固定/永久地址；
  - 访客首次访问会看到 Pinggy 免费安全提示页（“Enter site”）；
  - 不适合作为生产稳定入口；生产部署需要固定域名、常驻 TLS 证书、入口访问控制与监控。

### 2.2 Tailscale 受阻确认（有界验证，已放弃并记录）

按任务要求只做一次有界确认，未安装系统包、未创建系统用户、未改系统配置：

- 本机未安装 `tailscale` / `tailscaled`。
- 直连与本地出口代理（`127.0.0.1:8118`）对 `pkgs.tailscale.com`、`controlplane.tailscale.com` 均返回 `503`，安装源与控制面不可达。
- Tailscale 落地还需要：系统级安装（`sudo`/`apt` 或等价系统包管理）、交互式设备登录认证、以及 Funnel/ACL 配置；与本轮“不用 sudo、不建系统用户、不改平台配置”的硬约束冲突。

**解锁 Tailscale 所需动作（留给具备系统权限的管理员）**：在可访问 Tailscale 网络的环境中安装 `tailscaled`；以管理员身份完成 `tailscale up` 交互式登录；按需开启 Funnel 或固定 Serve 地址；随后再评估把 18094 或管理入口接到 Tailscale 网络。在上述条件满足前，Tailscale 路径保持未启用。

### 2.3 其它本地既有隧道脚本

MVP1.1 已有的 Pinggy/public-tunnel 脚本保持原样，本轮未改动；新链路使用独立 PID 文件、独立 URL 文件与独立日志，避免互相覆盖。

## 3. 管理面板地址

### 3.1 本机回环地址（验收与排障用）

```text
http://127.0.0.1:18092/   # Basic Auth 管理代理（浏览器入口）
http://127.0.0.1:18091/   # Vite 面板预览（内部，经 18092 访问）
```

### 3.2 本会话公网管理地址

```text
https://wsilu-14-103-216-84.free.pinggy.net/
```

- 访问需要管理面板 Basic Auth 凭据（存放于 `~/.personal-cloud-mvp1/auth.env`，不在报告中写出）。
- 该地址为 Pinggy 免费临时地址，60 分钟过期、重连后会变；重启隧道后以 `runtime/tunnel/public-url-mvp15.txt` 为准。
- 公网无凭据访问根路径返回 `401`；携带正确 Basic 凭据访问面板页面与 `/api/v1/agents` 返回 `200`（见第 6 节）。

## 4. Agent API 地址

### 4.1 本机回环地址（不经公网）

```text
http://127.0.0.1:18093/api/v1/agent/me
http://127.0.0.1:18093/api/v1/agent/projects
http://127.0.0.1:18093/api/v1/projects/{project_id}/...
```

### 4.2 本会话公网 Agent 入口（前缀 `/agent-api/`）

```text
https://wsilu-14-103-216-84.free.pinggy.net/agent-api/api/v1/agent/me
https://wsilu-14-103-216-84.free.pinggy.net/agent-api/api/v1/agent/projects
https://wsilu-14-103-216-84.free.pinggy.net/agent-api/api/v1/projects/{project_id}/files/content?path=...
```

认证请求头（Agent 一次性 Token，仅在创建/轮换时返回一次，不写入报告、日志或持久文件）：

```http
Authorization: Bearer <AGENT_TOKEN>
```

## 5. 两类入口认证与路由隔离方式

### 5.1 管理入口（根路径 `/`）

- 浏览器先通过 18092 的 HTTP Basic 认证；认证通过后，代理对管理前缀（`/api/v1/files`、`/projects`、`/applications`、`/agents`、`/tasks`、`/logs`、`/settings`、`/audit-events`）向下游注入服务间管理 Token；浏览器侧不持有管理 Token。
- 管理写路由（创建/轮换/撤销 Agent、项目注册与编辑删除、授权与取消授权、审计查询）只认管理 Token；Agent Bearer 无法通过这些路由。

### 5.2 Agent 入口（`/agent-api/` 前缀）

- 18093 只保留合法 Bearer 头并原样透传到 18086；后端按 Agent Token 校验哈希、状态、授权项目与只读文件规则。
- 18093 白名单在边缘二次拦截：管理路由 `/api/v1/agents`、`/api/v1/audit-events`、项目注册/授权/写删等，无论使用什么方法，都不会被转发到后端 Agent 路径。
- 隔离层次：
  1. 18094 前缀分流，Agent 流量无法进入管理代理；
  2. 18093 路径/方法白名单拒绝管理路由与写方法；
  3. 后端 Agent 认证与项目授权校验；
  4. 文件路径安全规则（沿用 MVP1.4，未改动）。

### 5.3 关键隔离事实（验收实测）

- 经 Agent 入口请求 `/api/v1/agents` → 边缘 `404`。
- 经 Agent 入口请求 `/api/v1/audit-events` → 边缘 `404`。
- 经 Agent 入口使用 `POST` 命中 Agent 路径 → 边缘 `405`。
- 经 Agent 入口 `POST /api/v1/projects` → 边缘 `405`（方法未放行）。
- 非 Bearer（Basic/空值）到达 18093 时被剥离，后端 Agent 认证返回 `401`；不存在管理 Token 兜底。

## 6. 外部 Agent 实际调用结果

### 6.1 测试方法与客户端位置

- 验收请求从本机通过公网 HTTPS 地址发出：先经 Pinggy 边缘 TLS 终止，再由隧道回源到 18094、18093、18086，属于真实公网入口链路（而非只打 `127.0.0.1`）。
- 限制说明：本轮未接入第三方独立网络 vantage（外部探测节点）；本机 curl 经过 Pinggy 边缘，可验证隧道、分流、认证与授权闭环，但不等同于互联网另一主机的独立网络探测。供服务器外自行执行的命令见 6.6（Token 使用占位符）。
- 验收前控制面库计数：`agents=0`、`agent_tokens=0`、`projects=0`、`project_grants=0`、`audit_events=0`。

### 6.2 验收用例与结果（公网 HTTPS）

| 序号 | 用例（公网 Agent 入口） | 预期 | 实测 |
|---|---|---|---|
| 1 | `GET /agent/me`（正确 Agent Token） | 200，返回 Agent 身份、只读标记 | 200 |
| 2 | `GET /agent/projects` | 仅列出已授权项目 | 200，列表只含授权项目，未授权项目不在其中 |
| 3 | `GET /projects/{授权项目}` | 200 项目信息 | 200 |
| 4 | `GET /projects/{授权项目}/instructions` | 200 项目说明 | 200 |
| 5 | `GET /projects/{授权项目}/files` | 文件列表含 `README.txt` 与嵌套文件 | 200，列表 2 个普通文本文件 |
| 6 | `GET /projects/{授权项目}/files/content?path=README.txt` | 200，UTF-8 文本内容 | 200，内容与磁盘一致 |
| 7 | `GET /projects/{授权项目}/files/content?path=subdir/deep.txt` | 200，嵌套文件可读 | 200，内容正确 |
| 8 | `GET /projects/{未授权项目}` | 404（不暴露项目存在性） | 404 |
| 9 | `GET /projects/{未授权项目}/files` | 404 | 404 |
| 10 | `GET /projects/{未授权项目}/files/content?path=README.txt` | 404 | 404 |
| 11 | 错误/伪造 Token 调用 `/agent/me` | 401 | 401 |
| 12 | Agent 入口 `GET /api/v1/agents` | 边缘拒绝 | 404 |
| 13 | Agent 入口 `GET /api/v1/audit-events` | 边缘拒绝 | 404 |
| 14 | Agent 入口 `POST /api/v1/agent/me` | 边缘方法拒绝 | 405 |
| 15 | Agent 入口 `POST /api/v1/projects` | 边缘方法拒绝 | 405 |

### 6.3 管理面板公网认证结果

| 用例 | 预期 | 实测 |
|---|---|---|
| 公网根路径，无 Basic 凭据 | 401 | 401，TLS 校验结果 `0`（证书校验成功） |
| 公网 `/api/v1/agents`，正确 Basic 凭据 | 200 | 200 |
| 公网面板页面，正确 Basic 凭据 | 200 | 200 |

### 6.4 数据隔离与文件安全

- 授权项目与未授权项目分别注册；Agent 项目列表、项目信息、文件列表、文件内容均按授权隔离。
- 文件读取规则沿用 MVP1.4：仅普通 UTF-8 文本、项目根内相对路径；拒绝穿越、绝对路径、敏感后缀、符号链接/硬链接逃逸、二进制与超大文件。本轮未新增文件类型或写接口。

### 6.5 测试数据与清理

- 临时测试项目目录（授权/未授权各一，含 `README.txt` 与嵌套文本文件）在验收后从 `data/projects` 删除。
- 先在线备份控制面库：`backups/control_plane-pre-mvp1.5-20261225-210733.db`。
- 通过管理 API 撤销测试 Agent Token、删除项目注册；再按本次测试 Agent 的精确 `agent_id` 删除 `agents`、`agent_tokens`、`project_grants` 行；本次验收产生的审计行按动作与主体清理。
- 清理后计数恢复：`agents=0`、`agent_tokens=0`、`projects=0`、`project_grants=0`、`audit_events=0`。
- P1–P5 正式库 `ai_center.db`、`file_service.db` 未迁移、未清空、未重建；表结构保持原样。

### 6.6 供服务器外自行执行的 curl（Token 为占位符，不代表真实秘密）

```bash
# 管理面板 Basic 凭据由访问者自行输入；Agent Token 为占位符。
AGENT_BASE='https://<pinggy-host>/agent-api'
AGENT_TOKEN='pc_agent_<一次性 Agent Token>'

curl -sS -H "Authorization: Bearer $AGENT_TOKEN" "$AGENT_BASE/api/v1/agent/me"
curl -sS -H "Authorization: Bearer $AGENT_TOKEN" "$AGENT_BASE/api/v1/agent/projects"
curl -sS -H "Authorization: Bearer $AGENT_TOKEN" \
  "$AGENT_BASE/api/v1/projects/<PROJECT_ID>/files/content?path=README.txt"
```

> 隧道地址过期或更换后，`<pinggy-host>` 以当时 `runtime/tunnel/public-url-mvp15.txt` 为准。

## 7. Token 撤销验证

- 验收中先使用正确 Token 完成 `/agent/me`、`/agent/projects`、授权项目文件读取（均 200）。
- 经管理 API 调用 Token 撤销接口后，**同一 Token** 在公网 Agent 入口再次请求：

| 撤销后请求 | 实测 |
|---|---|
| `GET /agent/me` | 401 |
| `GET /agent/projects` | 401 |
| `GET /projects/{授权项目}/files/content` | 401 |

结论：Token 撤销立即生效，不存在缓存旧认证的窗口；后端按哈希与撤销/停用状态实时校验。项目取消授权与 Agent 停用的即时失效行为沿用 MVP1.4 验收结论，本轮未重复展开。

## 8. 手机/真实浏览器验收情况

### 8.1 结论：未完成浏览器点击级端到端验收（如实标记，未用 API 冒烟冒充）

**已完成**：浏览器成功加载管理面板外壳（侧栏导航、Agent 页面标题与“创建 Agent”按钮可见），公网 TLS 与面板静态资源加载正常；页面截图已留存于浏览器会话临时目录（不含明文 Token/密码；Agent Token 仅在管理 API 响应中出现一次，本轮浏览器流程未展示该弹窗）。

**未完成的点击流程**：登录（Basic 认证输入）→ Agents → 创建测试 Agent → 查看一次性 Token → Projects → 注册项目 → 授权 Agent → Logs 查看审计记录。

### 8.2 受阻原因（实测定位，非推测）

- 自动化浏览器对“URL 内嵌 Basic 凭据”的页面可以加载静态资源，但浏览器安全策略禁止在同源 `fetch` 中携带 URL 内凭据；前端 `mgmtClient.ts` 使用 `credentials: 'same-origin'` 的标准 `fetch`，未在请求头注入 Basic 凭据。页面内异步 API 请求因此抛出 `TypeError: Request cannot be constructed from a URL that includes credentials`，Agent/Projects/Logs 数据接口在浏览器内返回加载失败。
- 不带内嵌凭据访问时，浏览器未弹出可由自动化工具填写的系统级 Basic 认证对话框；访问被代理以 401 拒绝，无法进入受保护页面。
- 该问题属于“浏览器 Basic 认证与会话凭据如何进入前端 fetch”的交互适配问题；后端管理 API 与公网代理链路已由 curl 独立验证可用（第 6.3 节）。

### 8.3 后端对应流程的已验证部分

- Agent 创建、一次性 Token 返回、项目注册、授权、Token 撤销、审计落库，均通过公网/回环管理 API 真实请求验证；前端写请求路径沿用 MVP1.4 代理冒烟结论。
- 后续若要完成纯浏览器点击验收，可选择：让前端在受控环境读取并附加 Basic 认证头（注意不要把凭据固化到前端构建产物）、或由浏览器先通过标准认证对话框建立会话后再加载 SPA；该改动属于前端认证适配，本轮按约束未重构前端。

## 9. 安全边界与遗留问题

### 9.1 本轮已落实的边界

- Agent 仅持有只读能力；未开放 Shell、命令执行、文件写入/删除、依赖安装、构建、测试或服务启动接口。
- Agent 边缘代理与拆分路由只绑定 `127.0.0.1`，不对外监听新端口。
- Agent Bearer 原样透传，管理 Token 不进入 Agent 链路；Agent 入口无法触达管理路由。
- 代理代码不读取任何 secret 文件；访问日志不记录 Authorization、Cookie、query 中的敏感参数。
- 测试 Token 只保存在进程临时变量/临时文件用于验收，验收后删除；报告、日志、截图与数据库中不出现明文 Token 或 Basic 密码。
- 未使用 sudo、未创建系统用户、未安装容器/沙箱、未改动平台 Supervisor/Caddy/Nginx、未触碰 P1–P5 正式数据库、未执行 git 操作。

### 9.2 遗留风险与未决事项

1. **临时隧道不等于生产入口**：Pinggy 免费层 60 分钟过期、URL 随机、存在访客提示页；生产需要固定域名、常驻 TLS 证书、入口限流、访问控制与异常告警。
2. **浏览器 Basic 认证与前端 fetch 的适配未完成**：管理面板在自动化浏览器内无法加载动态数据；需要认证会话方案后再做点击级 UI 验收。
3. **不是操作系统级隔离**：当前仍是同一 UID 下的应用层控制；同 UID 本地进程对数据库与项目文件的访问风险、`(ALL) NOPASSWD: ALL` 配置风险，沿用 MVP1.4 第 7.2 节结论，本轮未解决。
4. **文件检查与打开之间存在理论竞态**：沿用 MVP1.4 的逐段 `O_NOFOLLOW` 与 `dir_fd` 方案，未实现内核级路径策略或沙箱。
5. **Agent 无写入与执行能力**：Runner、Shell、依赖安装、构建测试、服务启动、MCP 均未实施；后续如需这些能力，需单独设计沙箱、权限模型、审计与资源限制。
6. **Agent 删除接口缺失**：当前只有停用、Token 轮换与撤销；本轮通过精确 ID 清理测试库行作为验收清理手段，正式产品应补充级联删除与审计保留策略。
7. **系统监控服务（18085）未在本轮启动**：`/api/v1/system/*` 沿用既有代理转发；其健康状态不属于 MVP1.5 Agent 接入验收范围。

## 10. 启动、停止与恢复方法

### 10.1 启动顺序（全部为用户级进程，回环绑定）

```bash
cd /home/user/personal-cloud

# 1) 管理 API（18086）
./apps/management-api/start.sh

# 2) 管理面板预览（18091）；复用已有 dist，必要时先在 preview/admin-panel-mvp1 执行 npm run build
cd preview/admin-panel-mvp1
nohup ./node_modules/.bin/vite preview --host 127.0.0.1 --port 18091 --strictPort > logs/preview.log 2>&1 &
echo $! > logs/preview.pid
cd ../../

# 3) 现有 Basic Auth 管理代理（18092）
./preview/admin-panel-mvp1/scripts/auth-proxy-start.sh

# 4) Agent 边缘代理（18093）
./apps/agent/proxy/start.sh

# 5) 公网拆分路由（18094）
./apps/agent/proxy/router-start.sh

# 6) Pinggy 临时隧道（唯一本地目标 18094）
./apps/agent/proxy/pinggy-start.sh
# 完成后公网地址见 runtime/tunnel/public-url-mvp15.txt
```

### 10.2 停止顺序（只按 PID 文件停止，禁止 pkill/killall）

```bash
cd /home/user/personal-cloud

# 隧道先停
./apps/agent/proxy/pinggy-stop.sh

# 拆分路由、Agent 代理
./apps/agent/proxy/router-stop.sh
./apps/agent/proxy/stop.sh

# 现有管理代理与面板、管理 API（沿用 MVP1.4 脚本）
./preview/admin-panel-mvp1/scripts/auth-proxy-stop.sh
# 面板预览：按 preview/admin-panel-mvp1/logs/preview.pid 记录的 PID 停止
./apps/management-api/stop.sh
```

### 10.3 状态检查

```bash
cd /home/user/personal-cloud

curl -sS http://127.0.0.1:18086/health
./apps/agent/proxy/pinggy-status.sh
ss -ltnp | grep -E '18086|18091|18092|18093|18094'
```

### 10.4 恢复与排障说明

- 隧道过期或更换网络后，重新执行 `pinggy-start.sh`；新 URL 覆盖写入 `runtime/tunnel/public-url-mvp15.txt`，旧 URL 立即失效。
- 18093 或 18094 启动失败时，查看 `logs/agent-edge-proxy.stderr.log`、`logs/public-router.stderr.log`；端口占用时脚本会拒绝启动第二个实例，不终止占用进程。
- 管理 API 异常时查看 `logs/management-api.stderr.log`；管理代理认证/注入问题查看 `preview/admin-panel-mvp1/logs/auth-proxy.log`。
- 控制面库备份位于 `backups/control_plane-pre-mvp1.5-20261225-210733.db`；如需回到验收前的空控制面状态，应先停止管理 API，再用备份文件替换 `data/sqlite/control_plane.db`，随后重启 API。P1–P5 正式数据库不在本恢复流程范围内。

### 10.5 本轮未重复执行的内容

- 未重复 Phase 0A/0B/0C 备份恢复、环境隔离与全量哈希审计；未重跑 MVP1.4 的 55 项断言。
- 仅针对公网接入、认证转发、权限边界与必要连接测试做验证；发现问题只修对应问题，未重构后端或前端。
