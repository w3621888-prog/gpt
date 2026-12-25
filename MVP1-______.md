# Personal Cloud 管理面板 MVP1 功能验收报告

- 验收日期：2026-12-25
- 验收方式：生产构建 + 真实启动 + 浏览器自动化逐项操作（桌面 1920px、移动断点模拟）+ HTTP/静态资源核验
- 预览地址：<http://127.0.0.1:18091/>（仅本机）

## 1. 构建与启动

| 验收项 | 结果 | 证据 |
|---|---|---|
| TypeScript 类型检查 | 通过 | `tsc` 无报错 |
| 生产构建 | 通过 | `vite build`：1599 modules，JS 228.42 kB / CSS 15.51 kB |
| 服务启动 | 通过 | `./start.sh` 输出已启动；PID 8969；`ss` 显示 `127.0.0.1:18091 LISTEN` |
| 首页 HTTP | 通过 | `GET /` → HTTP 200，标题「Personal Cloud 管理面板 · MVP1（演示）」 |
| 静态模块加载 | 通过 | `src/main.tsx`、`App.tsx`、`index.css` 及 8 个页面模块均 HTTP 200 |
| 子路径回退 | 通过 | `GET /files` → HTTP 200（hash 路由，客户端渲染） |
| 服务日志 | 通过 | `logs/preview.log` 无 error/failed/cannot 行；仅有 Vite 就绪与连接日志 |
| 进程清理 | 通过 | `stop.sh` 仅按 PID 文件终止；无 `pkill/killall` |

## 2. 八个页面（浏览器实测）

| 页面 | 关键内容/交互 | 结果 |
|---|---|---|
| Dashboard | 4 个资源卡（CPU 42%/内存 56%/磁盘/网络）、服务器信息、计数 8/8/6、最近操作 10 行、Mock 标识 | 通过 |
| Files | 根目录 5 项；搜索 `readme` 由 5 行→1 行，清空恢复 5 行；网格视图 5 卡且表格隐藏；详情弹窗可开可关；删除确认「取消」保留 5 行、「删除」后 4 行并 Toast | 通过 |
| Projects | 8 行；类型/Git 状态/项目状态筛选与排序；Git 徽章含分支值（main）；详情弹窗 | 通过 |
| Applications | 8 行；状态/类型筛选、端口/路径/PID/时长；日志弹窗；启停确认仅改本地状态并标注「演示操作」 | 通过 |
| Agents | 6 行；身份/权限筛选、ID 复制、授权项目标签、详情弹窗、吊销确认；Token 管理为「未接入」 | 通过 |
| Tasks | 8 行；状态筛选、创建时间/耗时排序、日志弹窗、取消确认（仅演示） | 通过 |
| Logs | 15 行；结果筛选「失败」15→2 行，重置恢复 15 行；导出 CSV 成功下载 `mvp1-logs-mock.csv`（1528 字节，含表头与 15 行，Toast 注明 Mock） | 通过 |
| Settings | 浅色/深色切换、侧栏折叠开关、Mock 模式、`/api/v1`、`USE_MOCK=true`、未接入说明、预览配置 127.0.0.1:18091、P1–P5 未接入/未检测 | 通过 |

## 3. 全局交互

| 验收项 | 结果 | 证据 |
|---|---|---|
| 页面导航 | 通过 | 侧栏 8 项点击/跳转正常，hash 与当前高亮联动；实测点击「文件」「应用」「日志」均正确切换 |
| 侧边栏折叠 | 通过 | 桌面点击折叠，宽度 248px→72px，状态持久化；再次展开恢复 |
| 深浅主题 | 通过 | 点击顶栏主题按钮，`document.documentElement.dataset.theme` 由 `dark`→`light`→`dark`；浅色 Settings 截图正常 |
| 搜索/排序/筛选 | 通过 | Files 搜索、Logs 结果筛选、各页下拉筛选与表头排序均真实改变结果集 |
| 弹窗与确认操作 | 通过 | 文件详情 Modal、删除确认 Dialog（含 Mock 警示文案）、取消/确认两条路径均验证 |
| Toast 通知 | 通过 | 删除、导出、复制等操作均出现反馈；导出 Toast 明确「Mock 演示数据，未请求后端」 |
| 加载状态 | 通过 | `useAsyncData` 固定 420ms 延迟，DataTable 内置 loading 态 |
| 空状态 | 通过 | 搜索无结果/筛选无匹配时显示 EmptyState |
| 未接入状态 | 通过 | Agents Token 管理、各页真实读写能力、Settings 真实 API/数据库均显示 UnconnectedState，不伪装可用 |
| 按钮反馈 | 通过 | 主要操作均有 loading/disabled/Toast/弹窗反馈；无无响应按钮 |

## 4. 响应式

| 验收项 | 结果 | 证据 |
|---|---|---|
| 桌面布局 | 通过 | 1920px 下侧栏 248px、顶栏与内容栅格正常；汉堡按钮隐藏（修复后 `display:none`） |
| 手机布局 | 通过 | 模拟窄屏（<960px）：汉堡显示、侧栏离屏（left=-248）、点击打开抽屉（left=0）、点击导航后抽屉自动收起；卡片降列、表格可横向滚动 |
| 缺陷修复 | 已修复 | 初版桌面端汉堡按钮因 `.icon-btn` 与 `.app-topbar__menu` 同特异性、源码顺序靠后而误显示；已将隐藏/显示规则提升为 `.app-topbar > .app-topbar__menu`，复测桌面 `none`、移动 `flex` |

## 5. Mock 标识与数据真实性

- 顶部 Mock 横幅、页面徽章、操作 Toast、Settings 数据来源均明确「演示数据 · Mock，未连接真实监控/数据库」。
- 浏览器网络层无业务 `fetch`/`apiRequest` 调用（Mock 模式在 `apiClient` 守卫处直接返回）；唯一外部资源为 Vite HMR 连接。
- 未将任何 Mock 指标表述为真实采集；P1–P5 显示「未接入/未检测」。

## 6. 静态资源与控制台

- 所有 JS/CSS 模块 200；构建产物 `dist/assets/` 正常生成。
- 控制台仅有 Vite 连接日志与 React DevTools 提示；开发服务器首次加载存在一次 favicon 404（无图标资源，不影响功能与页面渲染），后续可补 `favicon.svg` 消除。

## 7. 验收结论

MVP1 达到「可在浏览器实际打开并完整操作」的目标：八个页面、导航、主题、搜索筛选排序、弹窗确认、Toast、加载/空/未接入状态、桌面与移动布局、静态资源与 HTTP 服务均通过。遗留为 Mock 数据与未接入真实后端，属本轮既定范围，不视为缺陷。

### 附：验收截图（`reports/screenshots/`）

- `01-dashboard-dark.png`：深色 Dashboard
- `02-files.png`：Files 列表
- `03-settings-light.png`：浅色 Settings
- `04-mobile-agents.png`：手机端 Agents
- `05-mobile-drawer.png`：手机端抽屉导航
