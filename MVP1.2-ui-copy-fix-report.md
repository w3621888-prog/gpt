# MVP1.2 Projects 页面来源文案修正报告

- 调查/执行时间：2026-12-25（Asia/Shanghai）；构建完成时间约 14:59 CST。
- 项目根目录：`/home/user/personal-cloud`
- 本轮范围：仅修正 Projects 页面展示的过时来源说明，并执行前端构建验证。
- 本轮未实施文件上传、下载、删除、重命名、创建目录等任何文件写入功能。

## 1. 文案准确定位

用户描述的旧文案为：

> “apps 与 data/projects 一级目录只读扫描”

静态检索后确认，该字符串**不在** `preview/admin-panel-mvp1/src/pages/Projects.tsx`，而是由后端 `management-api` 的统一响应信封 `source` 字段下发：

- 后端文件：`apps/management-api/app/main.py`
- 位置：`ROUTE_META["projects"][1]`
- 修改前代码：

```python
"projects": ("projects", "apps 与 data/projects 一级目录只读扫描", config.CACHE_TTL_PROJECTS),
```

前端展示链路：

1. `src/pages/Projects.tsx` 调用 `useMgmtResource<ProjectsData>({ path: '/projects', pollMs: 0 })`。
2. `src/hooks/useMgmtResource.ts` 将响应中的 `envelope.source` 写入 `source`。
3. `Projects.tsx` 将 `source` 传入 `ModuleStatusBar`，因此页面来源说明实际来自后端元数据。

`Projects.tsx` 第 207 行的页面标题说明为：

```tsx
description="只读扫描授权根目录下的代码项目，查看目录路径、类型、Git 信息与说明摘要；不执行脚本、不安装依赖、不修改 Git。"
```

该说明没有包含“apps 与 data/projects 一级目录只读扫描”旧字样，因此本次没有修改 `Projects.tsx`，避免改动无关页面文案或布局。

## 2. 修改前后差异

修改文件：`apps/management-api/app/main.py`

```diff
-    "projects": ("projects", "apps 与 data/projects 一级目录只读扫描", config.CACHE_TTL_PROJECTS),
+    "projects": ("projects", "仅扫描 data/projects/ 下的用户项目目录；目录尚未配置时不显示项目。", config.CACHE_TTL_PROJECTS),
```

修改性质：

- 仅修改 `ROUTE_META["projects"]` 中的展示字符串。
- 未修改路由、HTTP 方法、鉴权、限流、缓存 TTL、项目根目录白名单、扫描逻辑、接口字段结构或其他模块文案。
- `config.py` 中实际项目根仍只有 `data/projects/`；`apps/` 已不在 `PROJECT_ROOTS` 中。
- `collectors.py::collect_projects()` 仍只遍历 `config.PROJECT_ROOTS`；目录不存在时在 `roots` 中返回 `exists=false`、`configured=false` 和“尚未配置”原因，同时项目列表为空。

说明：新文案中的“不显示项目”指项目列表为空；页面仍可能按现有逻辑显示“未配置的项目根目录”卡片或空状态，这是 MVP1.2 已有行为，本次未改变。

## 3. 构建验证

在前端项目目录执行：

```bash
cd /home/user/personal-cloud/preview/admin-panel-mvp1
npm run build
```

结果：

- 退出码：`0`
- `tsc && vite build` 成功。
- 转换模块数：1605。
- 产物：
  - `dist/index.html`
  - `dist/assets/index-BY6ZTpUu.css`
  - `dist/assets/index-CLaUMt6F.js`

构建输出中的 JS/CSS 文件名与修改前记录一致，内容哈希也一致：

| 文件 | 修改前/构建后 SHA-256 前缀 | 大小 |
|---|---:|---:|
| `dist/index.html` | `e0afd2116f07a508a11b7a04f722a8fa90e8c5078e0885fd109dda009185166a` | 455 B |
| `dist/assets/index-BY6ZTpUu.css` | `fe25a8a82d610382b4e262d431561f42ab3b54acf457593360d5286817f32288` | 21,467 B |
| `dist/assets/index-CLaUMt6F.js` | `d37d9a0e6423b090b7cf53744665280206174ad97469638cd00d4733ce8315d3` | 253,733 B |
| `src/pages/Projects.tsx` | `2c338e5bb76f8143d6be16f103c57ff02fd5430d461dd34f14c6d0be7b4c15e1` | 12,013 B |

这表明本次没有前端源码变化；`dist` 文件因重新构建而更新了文件修改时间，但内容哈希未变。

## 4. 修改范围检查

近 20 分钟内项目内发生修改时间变化的文件主要为：

- `apps/management-api/app/main.py`：本次唯一源码修改。
- `preview/admin-panel-mvp1/dist/*`：`npm run build` 重新生成，内容哈希与构建前一致。
- `data/sqlite/file_service.db-shm`：只读 SQLite 连接打开 WAL 数据库时可能更新的共享内存运行时文件；未执行 SQL 写入、迁移或 checkpoint。主数据库 `file_service.db` 大小仍为 32,768 B，修改时间为 2026-12-24 14:10。

未修改：

- `src/pages/Projects.tsx`、`Projects.css` 或其他前端页面。
- Files 页面及其他模块。
- `apps/management-api/app/config.py`、`collectors.py`、`security.py`。
- P1–P5 业务源码、平台配置、Caddy/Nginx/Supervisor 配置、Token、鉴权配置或权限。
- 未启动、停止或重启任何服务。

## 5. 尚未验证事项

- 未通过浏览器实际打开页面验证新来源标签；本次只完成静态定位、字符串修改和生产构建。
- 未重启 `management-api`。若旧进程仍在运行，其内存中的 `ROUTE_META` 仍会返回旧字符串；新文案将在该服务下次启动后生效。本次按要求未启停服务。
- 未发起 HTTP 请求验证运行中的 API 响应。

## 6. 结论

旧文案的准确位置是后端 `apps/management-api/app/main.py` 的 `ROUTE_META["projects"]` 来源标签，而不是 `Projects.tsx`。已将其改为符合当前 `data/projects/` 单根扫描和缺失时项目列表为空的描述；前端构建通过，未改变接口、鉴权、白名单或扫描逻辑。
