# Personal Cloud 管理面板 · MVP1（演示）

本目录是 Personal Cloud 管理面板的 MVP1 预览工程，基于 React 18 + TypeScript（strict）+ Vite 5 + lucide-react，使用内置 hash 路由，不引入 react-router、antd、tailwind、echarts。

## Mock 声明（重要）

- MVP1 所有页面数据均为**显式 Mock**（固定字面量，不使用随机数），页面显著位置带有 Mock 标识。
- 当前为 Mock 演示模式：不发起任何真实业务请求，不读取本机真实负载，不连接正式数据库或监控服务。
- 界面中的操作仅作用于本地演示状态：不会启停进程、不会读写正式目录、不会创建真实凭证。
- 未接入的能力统一显示「未接入 / 未检测」，不伪造运行指标。

## 目录结构

```
admin-panel-mvp1/
  package.json            依赖与脚本（dev / build / preview）
  tsconfig.json           TypeScript strict 配置
  tsconfig.node.json      Vite 配置编译配置
  vite.config.ts          仅绑定 127.0.0.1:18091，strictPort
  index.html              挂载 #root，中文标题
  start.sh / stop.sh       预览启动 / 停止脚本
  README.md                本文件
  logs/                    运行日志与 PID 文件（preview.log / preview.pid）
  docs/CONTRACT.md        冻结契约（只读）
  reports/                基线文件（禁止删除或改写）
  src/
    main.tsx               Provider 装配：Theme > Toast > Confirm > App
    App.tsx                hash 路由表（八个页面静态 import）
    config.ts              版本、主机、端口、API 基址、Mock 开关
    index.css              主题变量与全部基础组件样式
    theme/ThemeContext.tsx 主题与侧栏折叠状态（localStorage 持久化）
    lib/format.ts         字节、时长、日期、相对时间、数字格式化
    lib/async.ts          useAsyncData（loading / 模拟延迟 / mvp1:refresh 事件）
    lib/apiClient.ts      统一请求入口（Mock 模式不发真实请求）
    data/types.ts         数据模型接口（字段名固定）
    data/mock.ts          Mock 数据集与状态元数据
    components/           Toast、Confirm、ui 基础组件、Layout 布局
    pages/                Dashboard、Settings 及其余六个页面（并行开发）
```

## 用法

前置环境：Node v22.24.0、npm 10.9.9（registry 已配置为 npmmirror）。

### 启动预览

```bash
./start.sh
```

- 首次运行若缺少 `node_modules`，脚本会自动执行 `npm install`。
- 服务绑定 `127.0.0.1:18091`，`strictPort`；端口已被占用时脚本打印原因并 `exit 1`，**不会终止占用进程**。
- 进程 PID 写入 `logs/preview.pid`，日志写入 `logs/preview.log`。
- 启动成功后访问：<http://127.0.0.1:18091/>

### 停止预览

```bash
./stop.sh
```

- 脚本只读取 `logs/preview.pid`，对记录的 PID 发送 TERM（最多等待 10s），必要时再 KILL；不使用 `pkill` / `killall`。
- 无 PID 文件时提示并正常退出。

### 常用 npm 脚本

```bash
npm run dev       # 本地开发（Vite，回环地址）
npm run build     # tsc 类型检查 + 生产构建
npm run preview   # 预览生产构建产物
```

## 访问范围与外部限制

- 预览仅监听本机回环地址 `127.0.0.1`，未对公网暴露；不配置域名映射，不做内网穿透。
- 其他设备无法直接访问本面板；如需对外提供服务，须在后续版本由正式部署流程单独评估与配置。
- 本工程目录之外的正式文件（`apps/`、`runtime/pc_service.py`、`bootstrap/`、`config/` 等）不属于本面板，面板不对其进行读写。

## 接入真实 `/api/v1` 的方式

1. 构建或预览时设置环境变量 `VITE_USE_MOCK=false`（默认 `true`）。
2. 在后端实现 `/api/v1` 下对应路由；前端统一通过 `src/lib/apiClient.ts` 的 `apiRequest` 发起请求，业务页面仍经由 `src/lib/async.ts` 的 `useAsyncData` 取数，不直接 `fetch` 业务接口。
3. `API_BASE` 默认为 `/api/v1`，可通过 `VITE_API_BASE` 覆盖。
4. 接入前请先完成真实鉴权、输入校验与错误处理；MVP1 不创建、不展示任何真实 Token。

## 安全边界

- 仅在本目录内读写；不使用 sudo，不修改系统配置、ACL 或权限。
- 不开放公网、不做端口转发或隧道；不执行 shell / 脚本执行类功能。
- 不创建真实 Token；不自动进入后续版本（MVP2）范围。
- `reports/protected-baseline.sha256` 与 `reports/env-baseline.txt` 为基线文件，禁止删除或改写。
