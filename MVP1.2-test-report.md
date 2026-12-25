# MVP1.2 测试与验收报告

- 日期：2026-12-25（Asia/Shanghai）
- 测试环境：云主机 Linux；PC_BASE=`/home/user/personal-cloud`；前端 React18 + TypeScript + Vite5。
- 结论：构建通过；独立 API 验收 **26/26 PASS**；桌面 1920px 七页与移动 390px 巡检通过；关键交互（文件导航/预览、项目详情、应用日志跳转预选）实测通过；DB 与受保护文件回归一致。

---

## 1. 静态检查与构建

| 项 | 命令 | 结果 |
|---|---|---|
| 类型检查 | `npx tsc --noEmit` | 退出码 **0**，无类型错误（strict，未使用 `any`） |
| 生产构建 | `npm run build`（=`tsc && vite build`） | **成功**，退出码 0 |
| 产物 | `dist/assets/index-CLaUMt6F.js`（253,733 B，gzip 72.78 kB）、`index-BY6ZTpUu.css`（21,467 B，gzip 4.37 kB） | 已生成 |
| 后端编译 | `runtime/python-venv/bin/python -m py_compile apps/management-api/app/*.py` | 通过 |

> 说明：Files.tsx 路径修复后已重新构建（JS 哈希由 `index-BwJuCmTT.js` 更新为 `index-CLaUMt6F.js`）；后端 `log_source` 映射修改后已 `py_compile` 通过并仅重启 18086。

## 2. 独立 API 验收脚本

脚本：`/home/user/.doubao/agent_mode/workspace/verify_mgmt.py`（只读 HTTP 断言）。
最终结果：**26/26 passed**。覆盖：

- 健康检查 200；无令牌/错令牌 401；POST 405（`Allow: GET`）。
- 七端点统一信封（files/projects/applications/agents/tasks/logs/settings-overview/security/storage）。
- 路径穿越与编码穿越 403；敏感文件预览 403。
- 日志与设置响应无明文密钥（`leak=False`）。
- 应用状态真实性：仅 `mvp1-frontend`、`mvp1-auth-proxy` 为 running；`personal-cloud-api`、`file-service`、`website`、`system-monitor` 均 stopped（P1–P3 不误报）。
- `log_source` 映射精确：api→`api`、file-service→`file-service`、website→`website`、system-monitor→`system-monitor`、auth-proxy→`auth-proxy`、mvp1-frontend→`None`。
- 应用数=6；tasks=`engine_not_connected`；agents=`empty`。

## 3. 浏览器巡检（真实渲染）

### 3.1 桌面 1920×1080（直连 18091，避免 Basic Auth 弹窗）

七页均正常渲染状态条（真实数据/更新时间/来源/行数），无横向溢出；截图：
`reports/screenshots/mvp12-desktop-{files,projects,applications,agents,tasks,logs,settings}.png`。

实测数据：

- Files：Source 根 7 个目录，修改时间真实；Documents/Uploads 为空时显示空状态。
- Projects：4 个项目，Git 均“非 Git 仓库”，`data/projects` 显示“尚未配置”。
- Applications：frontend/auth-proxy 显示“运行中”，P1–P3 显示“服务未运行”；Node 服务健康为中性“未探测”。
- Agents：空状态“暂无已登记 Agent”。
- Tasks：引擎未接入空状态，无伪造任务行。
- Logs：默认 api 源 20 行，级别徽标与脱敏正文正常。
- Settings：系统信息、6 项服务状态、安全/存储分块正常。

### 3.2 移动 390×844（CDP 设备模拟，deviceScaleFactor=2）

七页页面级 `scrollWidth=390`，无页面级横向溢出；宽表格在 `.table-wrap` 内横向滚动属预期行为。Settings 修复后表宽 320px、`table-layout:fixed`。
截图：`reports/screenshots/mvp12-mobile-{files,projects,applications,agents,tasks,logs,settings}.png`。

### 3.3 关键交互实测（修复后复测）

| 交互 | 步骤 | 结果 |
|---|---|---|
| 文件切根 | Files 选择 Source (read-only) | 列出 7 个真实目录及 mtime |
| 进入子目录 | 点击 `system-monitor` | 面包屑 `Source > system-monitor`，显示 4 文件 + `app/` 目录（修复前误请求 `apps/system-monitor` 导致空列表，已改 `rel_path`） |
| 文件预览 | 点击 `start.sh` | 详情抽屉显示真实脚本文本（含 `set -e`、健康检查片段），无越权 |
| 返回上级 | 点击“返回上级” | 回到 Source 根列表 |
| 项目详情 | Projects 点击 file-service“详情” | 抽屉标题“项目详情 · file-service”，含目录存在/Git 状态/mtime/README 摘要/标识文件 requirements.txt |
| 应用日志跳转 | Applications 打开 api 详情→“查看日志” | hash=`#/logs?source=api`，来源下拉选中 “Personal Cloud API”，20 行（修复前 source 为文件路径无法匹配，已改为白名单 id） |
| 前端无日志入口 | Applications 打开 frontend 详情 | 仅“关闭”按钮（其 `preview.log` 不在白名单，`log_source=null`） |
| 日志 URL 预选 | 直接访问 `#/logs?source=system-monitor` | Logs 挂载时解析 hash 并预选；未知 id 自动回退首个存在源 |

## 4. 回归与一致性

- 两个 SQLite 库 sha256/大小/mtime 与基线完全一致（见安全报告第 5 节）。
- 39 个受保护文件 `sha256sum -c` 全部 OK；`protected-current.sha256` 与基线哈希列表一致。
- 后端 stderr 日志 0 字节；验收期间仅重启 management-api（18086），未启停 18082–18085，未改数据库。
- 验收时监听端口：18086（management-api）、18091（preview）、18092（auth-proxy）；18082–18085 未监听。

## 5. 未覆盖 / 未执行项（如实说明）

- 未做公网隧道/外网访问验收：当前无 `runtime/tunnel/public-url.txt`，未建立公网入口。
- 未对 Basic Auth 代理做压测或安全渗透，仅验证了无/错/正确凭据与 GET-only。
- 日志关键字过滤为**当前已加载行**的前端过滤，不触发后端二次检索（后端支持 `q` 参数，前端未额外下发）。
- 移动端为 CDP 模拟视口，未在真实手机设备上验证触控与手势。
