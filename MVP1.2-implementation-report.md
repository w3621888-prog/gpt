# MVP1.2 管理面板真实只读数据接入 — 实施报告

- 日期：2026-12-25（Asia/Shanghai，UTC+8）
- 范围：Personal Cloud 管理面板（MVP1.2）七个演示页（Files / Projects / Applications / Agents / Tasks / Logs / Settings）由 Mock 数据改为**真实只读数据源**。
- 硬性边界：全程只读；不启动/停止/重启任何既有服务；不写数据库、不迁移、不改既有业务代码与平台配置；不新增任何写操作入口。
- 结论：七页全部完成真实数据接入；`npm run build`（`tsc && vite build`）通过；独立 API 验收 **26/26**；桌面 1920px 与移动 390px 浏览器巡检与关键交互通过；两个 SQLite 库与 39 个受保护文件哈希与基线一致。

---

## 1. 总体架构

新增一个独立的**只读**后端服务 `apps/management-api`（Python 3.12 标准库，无第三方依赖），前端通过 Vite/认证代理在服务端注入 Bearer 令牌后访问。

```
浏览器（无令牌）
  └─ Vite preview :18091 / Basic Auth 代理 :18092（服务端注入 Bearer）
       └─ management-api :18086（仅回环 127.0.0.1，GET only）
            ├─ 只读文件系统白名单根（documents / uploads / apps）
            ├─ 只读 SQLite（mode=ro，仅 integrity_check）
            ├─ 固定服务注册表 + /proc 身份校验 + 回环 TCP/HTTP 探测
            └─ 5 个显式白名单日志文件（尾部读取 + 脱敏）
```

### 1.1 后端（`apps/management-api/`）

| 文件 | 职责 |
|---|---|
| `app/config.py` | 路径、端口、文件白名单根、日志白名单、固定服务注册表、敏感文件清单、DB 清单、缓存/限流参数 |
| `app/security.py` | Bearer 常量时间校验、路径越界/符号链接拦截、敏感路径拦截、日志脱敏 |
| `app/cache.py` | 进程内 TTL 缓存 + 每 IP 滑动窗口限流 |
| `app/collectors.py` | 七个模块的只读采集器 |
| `app/main.py` | HTTP 入口、路由、统一信封、401/403/404/405/413/415/429 处理 |
| `start.sh` / `stop.sh` | 仅管理本服务自身 PID（0600），拒绝重复实例，不触碰其他服务 |

- 监听 `127.0.0.1:18086`；健康检查 `GET /health`（无需令牌）。
- 全部业务端点前缀 `/api/v1`，**仅允许 GET**；POST 等返回 `405 Allow: GET`。
- 统一成功信封：

```json
{
  "schema_version": "1.2.0",
  "endpoint": "...",
  "collected_at": "<UTC ISO>",
  "generated_at": "<UTC ISO>",
  "source": "<数据源说明>",
  "module": "files|projects|applications|agents|tasks|logs|settings",
  "state": "available|empty|not_configured|service_stopped|engine_not_connected|error",
  "data": { }
}
```

错误体：`{"error":{"code","message"},"collected_at":...}`；所有响应带 `Cache-Control: no-store`。

### 1.2 前端共享层（`src/`）

- `data/mgmtTypes.ts`：与后端冻结的 TypeScript 契约（含 `SettingsServiceStatus`、`SettingsOverviewData.services`）。
- `lib/mgmtClient.ts`：`mgmtGet` / `MgmtApiError`，只发 GET，自动剔除空查询参数。
- `hooks/useMgmtResource.ts`：统一取数 Hook。参数为对象 `{ path, query, pollMs }`；页面隐藏自动降频、防重叠/序号守卫、失败保留上一次成功数据，并派发 `mvp1:mgmt-status`、监听 `mvp1:refresh`。
- `components/ModuleStatusBar.tsx`：真实/尚未配置/引擎未接入/服务未运行/连接异常状态条（module 由 Hook 派发，组件本身无 module prop）。
- `components/Layout.tsx`：顶栏按状态显示真实数据/未配置/引擎未接入/服务未运行/连接异常徽标。
- `config.ts`：`MGMT_API_BASE='/api/v1'`。
- `vite.config.ts`：`/api/v1` 代理到 18086，服务端从 `config/secrets/management_token.txt` 读令牌注入（server 与 preview 均生效）。
- `scripts/auth-proxy.mjs`：Basic Auth 代理（18092），按前缀分流、注入 Bearer、`no-store`。

轮询策略：Files / Projects / Logs 手动刷新（`pollMs=0`）；Applications / Agents / Tasks 10s；Settings 30s。

---

## 2. 七个页面的真实数据接入结果

| 页面 | 数据源（真实） | 当前状态/数值（验收时） | 交互 |
|---|---|---|---|
| **Files** | 三个白名单根 `documents` / `uploads` / `source=apps`，单层列举 + 安全文本预览 | documents 0 项；uploads/files 2 个子目录；source=apps 7 个目录（含新增 `management-api`） | 切根、面包屑/返回上级、进入目录、搜索/类型筛选、列表/网格、文件文本预览（已实测） |
| **Projects** | 授权根 `apps` 下含标识文件的一级目录；`data/projects` 根缺失 | 4 个真实项目：api、file-service、system-monitor、website；空目录 agent/mcp 排除；`data/projects` 标记 `not_configured` | 搜索/筛选、详情抽屉（README 摘要、Git 状态、标识文件，已实测） |
| **Applications** | 固定 6 项注册表 + `/proc` 身份校验 + 回环 TCP/HTTP 探测 | 2 running：`mvp1-frontend:18091`、`mvp1-auth-proxy:18092`；4 stopped：18082/18083/18084/18085；Node 服务无 HTTP 健康端点，健康为中性“未探测” | 只读详情、状态徽标、PID 身份校验、“查看日志”跳转预选（已实测） |
| **Agents** | `ai_center.db` 只读，`agents` 表 | `state=empty`（表 0 行；DB 可读、integrity=ok） | 只读详情；契约无 project/scope 字段，如实显示“—” |
| **Tasks** | 无任务执行引擎、无任务表 | `state=engine_not_connected`，不渲染任何任务、不拿 `agent_runs` 冒充 | 仅保留筛选控件，引擎未接入时不构造数据 |
| **Logs** | 5 个显式白名单日志文件尾部只读 + 脱敏 | 默认源 `api`（20 行）；可切源/级别/关键字/行数 | 来源下拉、级别筛选、关键字、行数、`#/logs?source=<id>` 预选（已实测） |
| **Settings** | 系统元数据 + 只读 DB 完整性 + 目录容量 + 安全/敏感文件权限 + 服务状态 | overview/security/storage 三段；B 区 `services` 6 项与 `/applications` 同源一致 | 30s 轮询；敏感文件仅报权限模式，不回传内容 |

### 2.1 Files 白名单根

- `documents` → `data/documents`
- `uploads` → `data/uploads/files`
- `source` → `apps`（**只读源码根**，可浏览/预览白名单文本文件；不可写、不可越界）

### 2.2 Projects 识别规则

仅扫描授权根的一级子目录，且需含 manifest / README / `.git` 等标识；当前工作区无 `.git`，故全部项目 Git 状态为“非 Git 仓库”，不伪造分支/提交。`data/projects` 根当前不存在，前端明确显示“尚未配置”。

### 2.3 日志白名单（5 个，显式枚举，不接受任意路径）

| id | 文件（相对 PC_BASE） |
|---|---|
| `api` | `logs/api.stderr.log` |
| `file-service` | `logs/file-service.stderr.log` |
| `system-monitor` | `logs/system-monitor.stdout.log` |
| `website` | `logs/website.stderr.log` |
| `auth-proxy` | `preview/admin-panel-mvp1/logs/auth-proxy.log` |

---

## 3. 集成阶段发现并修复的真实缺陷

以下均在联调/浏览器验收中发现，已修复并复测：

1. **Vite 令牌路径层级错误**：`vite.config.ts` 位于前端根目录，到 `PC_BASE/config/secrets` 需两级 `../..`，原写三级导致直连 18091 时代理读不到令牌（401）。已修正 monitor/mgmt 两处路径，18091 直连可正常取数。
2. **Logs 首屏 404**：前端首屏不带 `source`，后端在 source 为空时返回 not_found。已改为未指定时默认第一个存在的白名单源，仍回传完整 `sources`；显式传入未知 id 仍返回 404。
3. **Node 服务健康误报“失败”**：前端/代理是 Node 服务、无 HTTP `/health`，TCP 可达却被标红。后端以 `expected_module is not None` 区分：无 HTTP 端点时 `health.ok=null`、detail“仅 TCP 探测（无 HTTP 健康端点）”，前端显示中性“未探测”。
4. **390px Settings 横向溢出**：`.settings-table` 被长文本撑宽。在 `@media(max-width:560px)` 增加 `table-layout:fixed` 与 `white-space:normal; overflow-wrap:anywhere`，复检表宽 320px、`scrollWidth=390` 无页面级溢出。
5. **Files 进入子目录为空（路径语义错误）**：文件夹进入与文件预览误用 `entry.path`（相对 PC_BASE，含根目录名，如 `apps/system-monitor`），而接口 `path` 参数相对文件根目录。已改用 `entry.rel_path`（如 `system-monitor`）。复测：Source 根列出 7 目录，进入 `system-monitor` 正确显示 4 文件 + `app/` 子目录，`start.sh` 预览正文正确，返回上级正常。
6. **应用“查看日志”预选不命中（契约不一致）**：后端 `applications.log_source` 原返回文件相对路径（如 `logs/api.stderr.log`），而 Logs 源 `id` 是短 slug（如 `api`），导致 `#/logs?source=` 永远匹配不到、回退到首个源。已在后端新增 `_log_source_id()`，仅当登记日志文件命中白名单时返回其 source id，否则 `null`；前端对 `null` 隐藏“查看日志”。复测：api 详情跳转后 hash=`#/logs?source=api`、下拉选中 “Personal Cloud API”、20 行；前端（`preview.log` 不在白名单）详情仅显示“关闭”，不再给出会错误回退的入口。

---

## 4. 访问方式（验收时状态）

- 管理 API：`http://127.0.0.1:18086`（仅回环；`/health` 无需令牌，业务端点需 Bearer）。
- 前端预览：`http://127.0.0.1:18091`（Vite preview，服务端注入令牌，浏览器不持令牌）。
- Basic Auth 代理：`http://127.0.0.1:18092`（凭据存于 `~/.personal-cloud-mvp1/auth.env`，0600，不在报告回传）。
- 验收时监听：18086、18091、18092；18082–18085 保持停止。
- 公网隧道：当前 `runtime/tunnel/public-url.txt` 不存在，未建立公网入口；如需外网访问，按既有隧道流程另行确认，本报告不假设其可用。

### 4.1 启动/停止（仅本服务）

```bash
cd /home/user/personal-cloud/apps/management-api
bash start.sh     # 幂等；写 runtime/pid/management-api.pid 与 logs/management-api.*.log
bash stop.sh      # 仅按 PID + 工作目录校验身份后停止本服务
```

前端：`cd preview/admin-panel-mvp1 && npm run build`（已通过）；`npm run preview` 起 18091。

---

## 5. 交付物清单

- 后端：`apps/management-api/`（`app/` 6 个模块 + `start.sh`/`stop.sh`）。
- 前端共享层：`src/config.ts`、`src/data/mgmtTypes.ts`、`src/lib/mgmtClient.ts`、`src/hooks/useMgmtResource.ts`、`src/components/ModuleStatusBar.tsx(.css)`、`src/components/Layout.tsx`、`vite.config.ts`、`scripts/auth-proxy.mjs`。
- 前端七页：`src/pages/{Files,Projects,Applications,Agents,Tasks,Logs,Settings}.tsx` 及对应 CSS（Settings.css 为新建）。
- 报告：本文件、`MVP1.2-security-acceptance.md`、`MVP1.2-test-report.md`、`MVP1.2-known-limitations.md`，以及数据源盘点 `MVP1.2-data-source-inventory.md` 与四份实施过程 TXT。
- 证据截图：`reports/screenshots/mvp12-desktop-*.png`、`mvp12-mobile-*.png`。

> 各页改造的逐字段映射、空状态分支与移除的 Mock/写操作细节，见同目录四份 `*-report.txt` 过程记录。
