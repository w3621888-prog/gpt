# Personal Cloud 管理面板 MVP1 实施报告

- 报告日期：2026-12-25
- 独立开发目录：`/home/user/personal-cloud/preview/admin-panel-mvp1/`
- 预览访问地址（仅本机）：<http://127.0.0.1:18091/>
- 预览进程：PID `8969`，绑定 `127.0.0.1:18091`（`strictPort`），日志 `logs/preview.log`，PID 文件 `logs/preview.pid`

> 结论先行：MVP1 已实际开发完成并真实启动，浏览器可打开完整管理面板；八个页面、导航、主题、搜索筛选排序、弹窗确认、Toast、加载/空/未接入状态、响应式均已实测。**全部业务数据为显式 Mock，未连接任何真实监控、数据库或 P1–P5 服务，未修改任何正式文件。**

---

## 1. 开发前检查结果

| 检查项 | 结果 |
|---|---|
| 项目根目录 `/home/user/personal-cloud` | 存在，含 `apps/`、`runtime/`、`config/`、`bootstrap/`、`data/`、`logs/`、`reports/` 等 |
| 现有前端目录 | `preview/` 与目标目录 `preview/admin-panel-mvp1/` 初始均不存在，无覆盖风险；已新建 |
| P1–P5 服务状态 | 未运行：无 `pc_service` 进程；`18082–18086` 端口全部空闲（`bootstrap/common.sh` 记录 API 端口为 18082） |
| 端口占用 | 18082–18086 空闲；候选预览端口 18091 空闲，已选用 |
| 工具链 | Node `v22.24.0`、npm `10.9.9`、Python `3.12.11`；npm registry 为 `https://registry.npmmirror.com` |
| 平台访问入口 | 未提供面向本预览的域名 / HTTPS / 端口映射；平台自身端口（如 8080、10000 等）属基础设施，不用于暴露本面板 |
| 磁盘空间 | `/home/user` 可用约 10T，充足 |

检查为只读操作，未启动、停止或修改 P1–P5 及任何系统服务。

## 2. 技术方案与实现

- 技术栈：React 18 + TypeScript（`strict`）+ Vite 5 + lucide-react；**未引入** react-router、antd、tailwind、echarts。
- 路由：内置 hash 路由（`#/dashboard` 等），刷新与直接访问子路径均可用，无需服务端 rewrite。
- 设计系统：统一 CSS 变量与组件类，默认深色、可切浅色；参考 Material Design 3 / Linear，使用 1px 边框与极轻阴影，**未使用廉价渐变或大面积毛玻璃**。
- 布局：左侧导航（桌面可折叠 248px↔72px，状态持久化）、顶部操作区（移动端菜单、Mock 标识、刷新、主题切换）、响应式（<960px 侧栏变抽屉，<560px 卡片降列）。
- 规模：`src/` 共 29 个文件、约 5112 行；生产构建 1599 个模块，JS 228.42 kB（gzip 68.06 kB）、CSS 15.51 kB（gzip 3.58 kB）。

### 2.1 目录结构（摘要）

```
admin-panel-mvp1/
├─ package.json / tsconfig*.json / vite.config.ts / index.html
├─ start.sh / stop.sh            # 仅管理本预览 PID，无 pkill/killall
├─ README.md
├─ docs/CONTRACT.md              # 并行开发冻结契约
├─ reports/                       # 基线、验收/实施/保护报告、截图
├─ logs/                         # preview.log / preview.pid
└─ src/
   ├─ main.tsx / App.tsx / index.css / config.ts
   ├─ theme/ThemeContext.tsx
   ├─ lib/ format.ts / async.ts / apiClient.ts
   ├─ data/ types.ts / mock.ts
   ├─ components/ Toast.tsx / Confirm.tsx / ui.tsx / Layout.tsx
   └─ pages/ Dashboard/Files/Projects/Applications/Agents/Tasks/Logs/Settings（各含可选同名 CSS）
```

### 2.2 八个页面

1. **Dashboard**：CPU/内存/磁盘/网络进度条、运行时间、主机信息、项目/应用/Agent 计数、最近操作记录表；每处均标注 Mock。
2. **Files**：路径面包屑与返回上级、搜索、类型筛选、名称/大小/修改时间排序、列表/网格切换、详情弹窗、删除确认（仅本地移除）。
3. **Projects**：名称/路径/描述搜索，类型、Git 状态、项目状态筛选与排序，Git 状态徽章含分支，详情弹窗。
4. **Applications**：搜索与类型/状态筛选，端口、项目路径、PID、运行时长，日志弹窗（级别着色），启动/停止确认（仅本地状态，不真正启停）。
5. **Agents**：搜索、身份状态/权限等级筛选，ID 复制、授权项目标签、详情弹窗、吊销确认；Token 管理处为「未接入」状态，**不生成任何真实 Token**。
6. **Tasks**：搜索、状态筛选、创建时间/耗时排序、日志弹窗、取消确认（仅演示）。
7. **Logs**：关键词、操作类型、结果、来源身份、时间范围筛选；详情弹窗；按当前筛选结果前端导出 `mvp1-logs-mock.csv`。
8. **Settings**：外观与主题、侧栏折叠、数据来源与 `/api/v1` 状态、预览配置（127.0.0.1:18091/版本）、P1–P5「未接入/未检测」、版本与免责声明。

### 2.3 数据策略与接口预留

- `src/data/mock.ts` 为固定字面量数据集（不使用随机数，保证渲染稳定），`MOCK_MODE=true`。
- 页面统一通过 `useAsyncData` 取数（含 loading、模拟延迟、`mvp1:refresh` 全局刷新事件）。
- 所有真实请求收敛到 `src/lib/apiClient.ts` 的 `apiRequest`；Mock 模式下不发请求。`API_BASE` 默认 `/api/v1`，可用 `VITE_API_BASE` 覆盖；接入真实后端时设置 `VITE_USE_MOCK=false` 并实现对应路由。
- 页面显著位置（顶部 Mock 横幅、徽章、Toast、Settings）明确「演示数据，未连接真实监控/数据库」，未把 Mock 表述为真实数据。

## 3. 启动与停止

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1
./start.sh     # 缺依赖时自动 npm install；绑定 127.0.0.1:18091；端口占用即报错退出（不杀进程）
./stop.sh      # 仅终止 logs/preview.pid 记录的进程；无 pkill/killall
```

启动实测输出：`Personal Cloud 管理面板 MVP1 已启动：http://127.0.0.1:18091/`，`curl` 首页 HTTP 200，日志无错误。

## 4. 访问范围与外部限制（如实说明）

- 服务**仅监听本机回环** `127.0.0.1:18091`，未对公网暴露，未做端口转发、内网穿透或域名映射。
- 本机浏览器访问 <http://127.0.0.1:18091/>；其他设备无法直接访问。
- 本平台未提供可用于该预览的安全端口映射/域名/HTTPS 入口，因此**不虚构公网地址**。若需外部访问，须由后续正式部署流程单独评估鉴权、HTTPS、反向代理与网络策略，本轮不擅自开放。

## 5. 安全边界执行

- 仅在独立目录内读写；未修改 `apps/`、`runtime/pc_service.py`、`bootstrap/`、`config/`、Caddy/Nginx/Supervisor 等任何正式文件或配置（哈希核验见《MVP1-文件保护核验报告》）。
- 未使用 sudo，未改用户/ACL/sudoers，未开放公网，未执行 shell 或脚本执行功能，未创建真实 Agent Token。
- 未使用 `pkill`/`killall`；停止脚本只处理自身 PID 文件。
- 未自动进入 MVP2，完成 MVP1 后停止，等待人工验收。

## 6. 已知限制（不夸大）

- 数据全部为 Mock；没有真实鉴权、真实文件读写、真实进程启停、真实日志采集。
- P1–P5 状态在 Settings 中统一显示「未接入/未检测」，不伪造健康指标；真实集成属于后续阶段。
- 日志时间范围筛选以 Mock 数据集最新时间为基准（数据为固定字面量）。
- 移动端视口模拟受无头浏览器最小宽度影响，实测断点（<960px）行为正确，但未在真实手机硬件上复测。

## 7. 交付物

- 完整前端源码：本目录 `src/`、工程配置、`index.html`。
- `start.sh`、`stop.sh`、`README.md`。
- 本报告、《MVP1-功能验收报告.md》《MVP1-文件保护核验报告.md》。
- 验收截图：`reports/screenshots/`（深色 Dashboard、Files、浅色 Settings、手机端、移动抽屉）。
