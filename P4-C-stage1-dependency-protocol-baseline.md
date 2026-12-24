# P4-C Stage1 依赖与协议基线报告（离线隔离环境）

- 报告编号：P4-C-STAGE1-DEPENDENCY-PROTOCOL-BASELINE
- 基线根目录：`/tmp/p4c-stage1-baseline`
- 执行模式：只读证据整合；未联网；未安装依赖；未修改 `/home/user/personal-cloud` 与正式 venv；未启动或终止任何正式业务进程
- Python：`/opt/python3.12/bin/python3`，版本 `3.12.11 (main, Jul 23 2025, 00:34:44) [Clang 20.1.4 ]`
- pip：`25.0.1 from /opt/python3.12/lib/python3.12/site-packages/pip (python 3.12)`
- 平台：`Linux-6.6.95.bck.4-rc6-amd64-x86_64-with-glibc2.35`，x86_64，glibc 2.35
- 报告生成时间基准：2026-12-25（Asia/Shanghai, UTC+8）

> 重要阅读提示：本报告只汇总既有证据，不重复执行测试。全局站点包中可见的 `mcp 1.30.0`、`fastmcp 2.14.7`、`httpx 0.28.1` 等元数据，不等于已在隔离 venv 安装，也不等于通过了运行时测试。本轮所有 stdio / Streamable HTTP 协议用例均被环境前置条件阻断，状态为 `not_run_environment_blocked`。

## 1. 执行摘要

| 项目 | 结论 | 证据 |
|---|---|---|
| 正式项目保护 | CLEAN：72/72 基线文件哈希一致；补充 94/94 文件哈希一致；数据库主文件/WAL/SHM 哈希与 schema/行数一致；正式 venv 冻结清单无增删；3 个密钥哈希一致；无正式业务进程 | `evidence/formal-protection/formal-protection.json`、`formal-protection.md` |
| 隔离 venv | 创建成功且隔离生效；`system site-packages` 未启用；隔离 venv 内无任何应用依赖模块 | `metadata/dependency/venv-isolation-evidence.json` |
| 离线依赖安装 | 4 次安装尝试（mcp 1.30.0、fastmcp 2.14.7、httpx 0.28.1、mcp 1.30.0 带依赖）全部失败，退出码 1；本地无对应 wheel | `metadata/dependency/offline-install-attempt.json`、`logs/offline-install-0[1-4]-*.txt` |
| 候选 SDK 元数据 | mcp 1.30.0、fastmcp 2.14.7、httpx 0.28.1 仅在只读全局/用户 site-packages 中可见 dist-info 元数据；wheel 未核验；隔离安装失败；运行时未验证 | `metadata/dependency/dependency-metadata-audit.md`、`packages/sbom-partial.json` |
| 规范文本核对 | 本地未检索到 MCP 规范原文；全部规范符合性判定为 Unverified；SDK 源码只能作为静态实现线索，不能替代规范 | `metadata/spec/spec-search-inventory.json`、`mcp-spec-sdk-matrix.md` |
| 传输协议测试 | stdio C1-C4、Streamable HTTP D1-D3 共 7 个用例全部 `not_run_environment_blocked`；未启动服务、未发送任何协议请求、无响应/状态码/错误码实测结果 | `tests/transport-blocked-result.json`、`transport-blocked-result.md`、`run_transport_precondition.py` |
| SDK 候选判定 | **Unverified**（非永久 No-Go，亦非正式引入批准） | 第 17 章 |
| 阶段门结论 | **No-Go（当前证据门未通过）**：在离线 wheel、完整依赖锁、传输运行证据缺失的条件下，不进入下一阶段、不引入正式依赖；该结论不等同于否定 mcp 1.30.0 本身 | 第 21 章 |

## 2. 本轮执行范围

### 2.1 任务边界（允许事项）

- 读取 `/tmp/p4c-stage1-baseline` 下既有脚本、JSON、Markdown、日志、锁片段、wheel 哈希清单与测试阻断结果。
- 在 `/tmp/p4c-stage1-baseline/reports/` 与 `/tmp/p4c-stage1-baseline/evidence/` 下写入本报告与产物清单。
- 对关键证据文件计算 SHA-256（仅证据文件范围，不对隔离 venv 内数千个 pip 引导文件做全量哈希）。

### 2.2 禁止事项（本轮未实施）

- 未访问网络，未下载任何 wheel、源码包或规范文档。
- 未安装或卸载任何依赖；未修改 `/home/user/personal-cloud` 目录、正式 venv、配置、数据库、密钥或日志。
- 未启动、停止、重启或终止任何服务与进程。
- 未实施 SSRF 网关；未连接真实 Provider 或真实 MCP Server；未开启真实工具执行。
- HTTP/2 与代理能力仍保持 No-Go（本轮未做相关运行验证）。

### 2.3 运行时与环境记录

| 项 | 值 | 证据 |
|---|---|---|
| Python 可执行文件 | `/opt/python3.12/bin/python3` | `metadata/dependency/env-inspection.json` |
| Python 版本 | `3.12.11 (main, Jul 23 2025, 00:34:44) [Clang 20.1.4 ]` | 同上 |
| sys.prefix / base_prefix | `/opt/python3.12` / `/opt/python3.12` | 同上 |
| pip 版本 | `25.0.1` | 同上 |
| 平台 | `Linux-6.6.95.bck.4-rc6-amd64-x86_64`，glibc 2.35 | 同上 |
| pip 缓存目录 | `/runtime/cache/pip`；`pip cache list` 返回 `No locally built wheels cached.` | `logs/env-pip-cache-dir.txt`、`logs/env-pip-cache-list.txt` |
| pip 索引配置 | 环境变量 `PIP_INDEX_URL=https://pypi.org/simple`；本轮安装显式 `--no-index` 且 `PIP_NO_INDEX=1`、`PIP_OFFLINE=1` | `metadata/dependency/offline-install-attempt.json` |

## 3. 正式项目保护检查

证据：`evidence/formal-protection/formal-protection.json`（SHA-256 `4fbe6b1c2dd28fc676fbc365bd5fcea57fefdd9fbe9ace9ee1687c8eadceb11e`）、`formal-protection.md`（SHA-256 `a888275cf6f95e70f618380f2104b473f51109dfeb143efd3bca1450f770e1b7`）、日志 `logs/formal-protection-check.log`。检查模式为只读；未修改、移动、删除正式文件/数据库/venv/密钥/配置/日志，未增删依赖，未启停进程。

### 3.1 72 文件验收基线

| 指标 | 数量 |
|---|---:|
| 基线文件总数 | 72 |
| 未变更 | 72 |
| 已变更 | 0 |
| 缺失 | 0 |
| 相对基线范围新增 | 0 |

### 3.2 Stage2 宽口径补充基线

| 指标 | 数量 |
|---|---:|
| 基线文件总数 | 94 |
| 未变更 | 94 |
| 已变更 | 0 |
| 缺失 | 0 |

说明：Stage2 基线捕获时间与范围与 72 文件验收基线不同，除应用源码/配置/密钥外还包含引导脚本、SQLite 数据库及 `-wal`/`-shm` 侧车、运行日志、pid 文件与 supervisor 示例配置；仅作为宽口径补充参考，不与 72 文件基线等同。

### 3.3 数据库（只读打开，mode=ro）

| 数据库文件 | 大小（字节） | 大小一致 | SHA-256 一致 | Schema/行数一致 |
|---|---:|---|---|---|
| `data/sqlite/ai_center.db` | 159744 | 是 | 是 | 是 |
| `data/sqlite/ai_center.db-wal` | 0 | 是 | 是 | 不适用（WAL） |
| `data/sqlite/ai_center.db-shm` | 32768 | 是 | 是 | 不适用（SHM） |
| `data/sqlite/file_service.db` | 32768 | 是 | 是 | 是 |
| `data/sqlite/file_service.db-wal` | 0 | 是 | 是 | 不适用（WAL） |
| `data/sqlite/file_service.db-shm` | 32768 | 是 | 是 | 不适用（SHM） |

- `ai_center.db`：表集合与基线一致；行数：`agent_permissions=0`、`agent_runs=0`、`agents=0`、`audit_logs=0`、`models=0`、`providers=0`、`run_steps=0`、`schema_version=1`；schema 版本 `[1, 2026-12-24T08:06:23+00:00]`。
- `file_service.db`：表集合与基线一致；行数：`audit_logs=18`、`files=0`、`folders=0`、`schema_version=1`、`sqlite_sequence=1`。
- 侧车 mtime 说明：两个 `-shm` 文件在以只读方式打开 SQLite 时，其 mtime 可能较基线发生变化，但 SHA-256 与大小均与基线一致；本轮以哈希与大小作为一致性判定依据，不以 mtime 作为漂移判据。

### 3.4 正式 venv

| 指标 | 当前 | 基线 | 差异 |
|---|---:|---:|---|
| Python | Python 3.12.11 | Python 3.12.11 | 一致 |
| 文件数 | 2055 | 2055 | 0 |
| 总字节数 | 52777932 | 54010872 | 字节数差异源于文件内容/时间戳层面的基线记录口径；冻结清单与 site-packages 无增删 |
| 冻结清单 vs 验收基线 | 已添加 `[]`；已移除 `[]` | — | 无依赖增删 |
| 冻结清单 vs Stage2 基线 | 已添加 `['pip==25.0.1']`；已移除 `[]` | — | Stage2 口径差异，非本轮漂移 |

正式 venv 路径：`/home/user/personal-cloud/runtime/python-venv`；`pyvenv.cfg` 中 `include-system-site-packages = false`。

### 3.5 密钥（仅记录元数据与哈希，不记录明文）

| 密钥文件 | 大小（字节） | 权限 | 哈希一致 |
|---|---:|---|---|
| `config/secrets/ai_center_token.txt` | 44 | `0o600` | 是 |
| `config/secrets/api_token.txt` | 44 | `0o600` | 是 |
| `config/secrets/file_service_token.txt` | 44 | `0o600` | 是 |

漂移清单为空；明文未被打印、复制或存入证据。

### 3.6 进程与端口（快照；未发信号）

- 快照进程总数：41；正式项目应用进程：0。
- pid 文件：`api.pid`（pid 1093，未存活，cmd 为空）、`file-service.pid`（pid 1272，未存活）、`file-service.snapshot.json`（pid 1272，未存活）、`website.pid`（pid 1103，未存活）、`website.snapshot.json`（pid 为空，未存活）。
- 监听端口为平台基础服务（如 `127.0.0.1:8081`、`*:8080` caddy）；未观察到正式应用业务监听由本轮启动。

### 3.7 保护结论

**CLEAN**：未发现本轮导致的正式项目漂移。

## 4. Python 环境检查

证据：`metadata/dependency/env-inspection.json`（SHA-256 `04e00c9b1faf2593f4a492cf2f5a2b5e6c70c3bc818ced9570dcb78eb0a73700`）、`logs/env-python.txt`、`logs/env-pip-version.txt`、`logs/env-pip-config.txt`、`logs/env-venv-ensurepip.txt`、`logs/env-pip-cache-dir.txt`、`logs/env-pip-cache-list.txt`。

| 检查项 | 结果 |
|---|---|
| 指定 Python 可执行文件存在 | 是，`/opt/python3.12/bin/python3` |
| venv / ensurepip 模块可导入 | 是（`venv`、`ensurepip` 均定位成功） |
| pip 可执行 | 是，`25.0.1` |
| `pip cache list` | `No locally built wheels cached.` |
| 代理变量 | `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`/`http_proxy`/`https_proxy`/`all_proxy` 为空；本轮安装环境另设 `NO_PROXY=*` |
| 隔离 venv 创建前置依赖 | venv 模块与 ensurepip 可用；引导 wheel 见第 5 章 |

注意：环境变量中记录了 `PIP_INDEX_URL=https://pypi.org/simple`，但本轮所有安装命令均使用 `--no-index`、`PIP_NO_INDEX=1`、`PIP_OFFLINE=1`，未发起网络索引请求。

## 5. 本地 wheel 缓存检查

证据：`metadata/dependency/local-wheel-summary.json`（SHA-256 `7d767f8b0d94a4d09ebeb5464d9b084b31ea78e5332ff86d53109001d1b4f5a9`）、`packages/wheel-hashes.txt`（SHA-256 `0789887139e577e26995be819d85efa98f319b6d49efb535a1ab6e718f18f90e`）、`logs/local-wheel-scan.txt`。

### 5.1 扫描范围与计数

| 类别 | 数量 |
|---|---:|
| 本地归档总数（含 wheel 与非 wheel） | 7 |
| 可安装 Python wheel 总数 | 3 |
| sdist / 其他归档 | 4 |

扫描根：`/runtime/cache/pip`、`/runtime/cache/pip-system`、`/runtime/cache/uv`、`/runtime/cache/uv-system`、`/runtime/cache`、`/home/user/.local`、`/opt/python3.12`、`/tmp`；`/home/user/.cache` 不存在被 pip 忽略；扫描排除本轮生成目录 `/tmp/p4c-stage1-baseline`。

### 5.2 已核验的 3 个本地 wheel（SHA-256）

| SHA-256 | 大小（字节） | 路径 | 来源 |
|---|---:|---|---|
| `c46efd13b6aa8279f33f2864459c8ce587ea6a1a59ee20de055868d8f7688f7f` | 1841526 | `/opt/python3.12/lib/python3.12/ensurepip/_bundled/pip-25.0.1-py3-none-any.whl` | `/opt/python3.12` |
| `5a08f47025d7d2502ca1434017098ba9ad26ab253cbfde8065aa4accc0d22afb` | 1951159 | `/opt/python3.12/lib/python3.12/site-packages/virtualenv/seed/wheels/embed/pip-26.3.1-py3-none-any.whl` | `/opt/python3.12` |
| `ca140b45d5325a9478f880e351484f62fef15f336462e449ca0c03c873d589c2` | 876263 | `/opt/python3.12/lib/python3.12/site-packages/virtualenv/seed/wheels/embed/setuptools-84.2.1-py3-none-any.whl` | `/opt/python3.12` |

### 5.3 非 wheel 本地归档（不计入可安装 wheel 清单）

| SHA-256 | 大小（字节） | 路径 | 类型 |
|---|---:|---|---|
| `e3a75912308ad22bfaf6a9907ef7070dd347c47f525b9d52ae25897d4bd15356` | 31297 | `/opt/python3.12/lib/python3.12/site-packages/pre_commit/resources/rbenv.tar.gz` | sdist tar.gz |
| `36322fac5ddc177c510c3ae0b79cae22005f85c4fd4cf9f7a8d403b835d04839` | 93998 | `/opt/python3.12/lib/python3.12/site-packages/pre_commit/resources/ruby-build.tar.gz` | sdist tar.gz |
| `994ffb9cb15cfbb1446dff4e08d56d1c694a18d85eeae19968b34a795e2a9c27` | 5269 | `/opt/python3.12/lib/python3.12/site-packages/pre_commit/resources/ruby-download.tar.gz` | sdist tar.gz |
| `86dd9a4bf4aee45f1a84c9f61cf1947c1d6dce9b9e8d2a907105da7852460d2f` | 23415665 | `/tmp/phantomjs/phantomjs-2.1.1-linux-x86_64.tar.bz2` | 其他归档 |

### 5.4 关键应用依赖 wheel 缺失状态

| 包 | 本地 wheel 存在 | wheel 计数 |
|---|---|---:|
| mcp | 否 | 0 |
| fastmcp | 否 | 0 |
| httpx | 否 | 0 |
| starlette | 否 | 0 |
| uvicorn | 否 | 0 |
| anyio | 否 | 0 |
| pydantic | 否 | 0 |
| pydantic-core | 否 | 0 |
| python-multipart | 否 | 0 |
| websockets | 否 | 0 |
| sse-starlette | 否 | 0 |
| httpx-sse | 否 | 0 |

策略说明：扫描只记录扫描根下的物理文件；已安装的 dist-info 元数据不能证明 wheel 存在；本次扫描未将任何 wheel 复制进隔离 venv。

## 6. 干净隔离 venv 构建结果

证据：`metadata/dependency/venv-isolation-evidence.json`（SHA-256 `25f6fd02267ee208b09025dfea69c52308553301b413a2b8b38aa7e941150453`）、`logs/venv-create.txt`、`logs/venv-inspection.txt`、`logs/venv-pip-config.txt`、`logs/venv-freeze.txt`。

### 6.1 创建记录

| 项 | 值 |
|---|---|
| 创建命令 | `/opt/python3.12/bin/python3 -m venv /tmp/p4c-stage1-baseline/venv` |
| 退出码 | 0 |
| venv 可执行文件 | `/tmp/p4c-stage1-baseline/venv/bin/python` |
| venv prefix | `/tmp/p4c-stage1-baseline/venv` |
| base_prefix | `/opt/python3.12` |
| site-packages | `/tmp/p4c-stage1-baseline/venv/lib/python3.12/site-packages` |
| 系统 site-packages 未启用 | 是（`system_site_packages_not_enabled: true`） |
| 隔离结论 | `isolated: true` |

### 6.2 隔离 venv 内模块预检

12 个候选/传输相关模块在隔离 venv 中 `spec_found: false`，导入尝试全部失败，错误类型 `ModuleNotFoundError: No module named '<module>'`：

| 模块 | 规格定位 | 导入结果 |
|---|---|---|
| mcp | 未找到 | ModuleNotFoundError |
| fastmcp | 未找到 | ModuleNotFoundError |
| httpx | 未找到 | ModuleNotFoundError |
| pydantic | 未找到 | ModuleNotFoundError |
| starlette | 未找到 | ModuleNotFoundError |
| uvicorn | 未找到 | ModuleNotFoundError |
| anyio | 未找到 | ModuleNotFoundError |
| pydantic_core | 未找到 | ModuleNotFoundError |
| python_multipart | 未找到 | ModuleNotFoundError |
| websockets | 未找到 | ModuleNotFoundError |
| sse_starlette | 未找到 | ModuleNotFoundError |
| httpx_sse | 未找到 | ModuleNotFoundError |

隔离 venv pip 配置记录：环境 `PIP_NO_INDEX=1`、`PIP_OFFLINE=1`、`PYTHONPATH=`；未继承用户 site-packages 路径。

### 6.3 安装尝试结果（离线）

证据：`metadata/dependency/offline-install-attempt.json`（SHA-256 `24710fe5b2bf027c70320d3f6857d617c027538269f9bc2c01742543942bf89f`）。策略：仅离线；`--no-index`；`--find-links` 限定本地扫描目录；未复制全局 site-packages；未修改正式 venv；未尝试联网修复。

| 需求 | 退出码 | 安装成功 | 日志 |
|---|---:|---|---|
| `mcp==1.30.0`（`--no-deps`） | 1 | 否 | `logs/offline-install-01-mcp-1.30.0.txt` |
| `fastmcp==2.14.7`（`--no-deps`） | 1 | 否 | `logs/offline-install-02-fastmcp-2.14.7.txt` |
| `httpx==0.28.1`（`--no-deps`） | 1 | 否 | `logs/offline-install-03-httpx-0.28.1.txt` |
| `mcp==1.30.0`（带依赖解析） | 1 | 否 | `logs/offline-install-04-mcp-with-dependencies.txt` |

四次 stderr 关键报错一致：`ERROR: Could not find a version that satisfies the requirement <requirement> (from versions: none)`；`ERROR: No matching distribution found for <requirement>`。另有警告：`Location '/home/user/.cache' is ignored: it is either a non-existing path or lacks a specific scheme.`

汇总：`any_install_succeeded: false`；缺失需求：`mcp==1.30.0`、`fastmcp==2.14.7`、`httpx==0.28.1`、`mcp==1.30.0 (with dependencies)`。

## 7. MCP SDK 候选版本比较

证据：`metadata/dependency/dependency-metadata-audit.md`（SHA-256 `bcb173dcfec37e62a50cbb885ddc182826a851354889322a0be79cea7a9d1491`）、`packages/dependency-tree-partial.txt`（SHA-256 `d5b45ceb31c79739907bad0ef6935736279db5cc530c39c33b6b0710a70ceff9`）、`packages/sbom-partial.json`（SHA-256 `a6bfef59aa2fd86a418843a15d96497bc5d5743b34ff9fb4ef7a90ad04d70fa3`）。

### 7.1 候选包元数据状态（只读，非隔离安装）

| 候选 | 元数据可见 | 物理 wheel 核验 | 隔离 venv 安装 | Requires-Python | 许可证元数据 |
|---|---|---|---|---|---|
| mcp 1.30.0 | 是（全局 site-packages dist-info） | 否 | 否 | `>=3.10` | MIT；LICENSE |
| fastmcp 2.14.7 | 是（全局 site-packages dist-info） | 否 | 否 | `>=3.10` | Apache-2.0；LICENSE |
| httpx 0.28.1 | 是（全局 site-packages dist-info） | 否 | 否 | `>=3.8` | BSD-3-Clause |

### 7.2 候选依赖约束要点（来自 dist-info Requires-Dist；未在隔离环境解析）

- **mcp 1.30.0**：`anyio>=4.5`、`httpx-sse>=0.4`、`httpx<1.0.0,>=0.27.1`、`jsonschema>=4.20.0`、`pydantic-settings>=2.5.2`、`pydantic<3.0.0,>=2.11.0`（py<3.14）/`>=2.12.0`（py>=3.14）、`pyjwt[crypto]>=2.10.1`、`python-multipart>=0.0.9`、`sse-starlette>=1.6.1`、`starlette>=0.27`（py<3.14）/`>=0.48.0`（py>=3.14）、`typing-extensions>=4.9.0`、`typing-inspection>=0.4.1`、`uvicorn>=0.31.1`（非 emscripten）；可选 extra：`cli`、`rich`、`ws`。
- **fastmcp 2.14.7**：`authlib>=1.6.5`、`cyclopts>=4.0.0`、`exceptiongroup>=1.2.2`、`fakeredis[lua]<2.35.0`、`httpx>=0.28.1`、`jsonref>=1.1.0`、`jsonschema-path>=0.3.4`、`mcp<2.0,>=1.24.0`、`openapi-pydantic>=0.5.1`、`packaging>=20.0`、`platformdirs>=4.0.0`、`py-key-value-aio[disk,keyring,memory]<0.4.0,>=0.3.0`、`pydantic[email]>=2.11.7`、`pydocket>=0.17.2`、`pyperclip>=1.9.0`、`python-dotenv>=1.1.0`、`rich>=13.9.4`、`uvicorn>=0.35`、`websockets>=15.0.1`；可选 extra：`anthropic`、`openai`。
- **httpx 0.28.1**：`anyio`、`certifi`、`httpcore==1.*`、`idna`；可选 extra：`brotli`、`cli`、`http2`、`socks`、`zstd`。

### 7.3 状态口径区分

`metadata-visible` ≠ wheel 可用；`wheel-missing` 指本地物理 wheel 清单中无对应条目；`isolated-install-failed` 指离线 pip 安装退出码非零、包未进入干净 venv。依赖树（`dependency-tree-partial.txt`）由只读全局/用户元数据派生，不是隔离 venv 内解析出的依赖闭环。

## 8. 完整依赖锁与哈希

### 8.1 现状：未生成完整冻结锁

- `packages/requirements.in`（SHA-256 `25a62366dd50aa6389ef4f7898d539dcba4c68f3ffa41ff50064b35d346835c7`，311 字节）仅记录三个候选行：`mcp==1.30.0`、`fastmcp==2.14.7`、`httpx==0.28.1`；文件头明确标注：非冻结锁文件；离线隔离安装失败；以下条目仅为全局可见元数据候选；无应用依赖 wheel 在本地核验，也未安装进隔离 venv。
- 完整解析依赖闭环、精确冻结版本锁（如锁文件 / 解析器输出）未生成。原因：离线安装在取得本地 wheel 阶段即失败，隔离 venv 内不存在候选包，解析器无法产出已安装集合的冻结清单。
- `dependency-tree-partial.txt` 为 partial：来自只读元数据，未在隔离 venv 内解析；不可伪装为完整冻结。

### 8.2 已核验哈希范围

- 已核验物理 wheel 仅第 5.2 节列出的 3 个 pip/setuptools 引导 wheel；应用依赖（mcp、fastmcp、httpx 及其传递依赖）wheel 哈希缺失，原因是本地无对应物理 wheel。
- 隔离 venv 内文件（pip 引导复制结果）未纳入全量哈希清单；如后续需要，应在隔离环境成功安装候选依赖后，对 site-packages 做范围明确的哈希清单。

## 9. 许可证清单与 SBOM

### 9.1 许可证清单（partial，只读元数据；未在隔离 venv 安装）

证据：`packages/license-inventory-partial.md`（SHA-256 `79d21d76f315ca9f8e1fe87cf3a02f3d943df2d9d07c3787916cdced8a7a8c6e`）。下列许可证字段来自 dist-info 元数据与许可证文件路径；运行时安装许可证清单未产出。

| 组件 | 版本 | 状态 | 许可证元数据 |
|---|---|---|---|
| mcp | 1.30.0 | 元数据可见；wheel 未核验；未隔离安装 | MIT；LICENSE |
| fastmcp | 2.14.7 | 同上 | Apache-2.0；LICENSE |
| httpx | 0.28.1 | 同上 | BSD-3-Clause |
| anyio | 4.16.0 | 同上 | MIT；LICENSE |
| pydantic | 2.11.7 | 同上 | MIT；LICENSE |
| pydantic | 2.14.4 | 同上 | MIT；LICENSE |
| pydantic_core | 2.33.2 | 同上 | MIT；LICENSE |
| pydantic_core | 2.50.5 | 同上 | MIT；LICENSE |
| starlette | 0.46.2 | 同上 | BSD-3-Clause；LICENSE.md |
| uvicorn | 0.40.0 | 同上 | BSD-3-Clause；LICENSE.md |
| websockets | 15.0.1 | 同上 | BSD-3-Clause；LICENSE |
| sse-starlette | 3.0.3 | 同上 | BSD-3-Clause；AUTHORS |
| httpx-sse | 0.4.3 | 同上 | MIT；LICENSE |
| python-multipart | 0.0.20 | 同上 | Apache-2.0；LICENSE.txt |

### 9.2 SBOM（partial，非完整部署 SBOM）

证据：`packages/sbom-partial.json`。该文件手工生成，未使用专业 SBOM 工具；上下文明确：离线隔离安装失败，本文件为 partial，不得作为完整部署 SBOM 使用。

- `verified_local_components`：3 个本地引导 wheel（pip、pip、setuptools），状态 `verified_local_file_not_installed_in_isolated_venv`，附 SHA-256 与大小。
- `unverified_metadata_components`：14 条元数据候选，状态 `unverified_metadata_only`，`isolated_install: false`、`wheel_verified: false`。
- `missing_dependencies`：`fastmcp==2.14.7`、`httpx==0.28.1`、`mcp==1.30.0`、`mcp==1.30.0 (with dependencies)`。
- 影响：隔离 venv 内未安装 mcp/fastmcp/httpx 及其传递依赖；运行时 API 兼容性未演练；冻结版本、解析闭环、已安装许可证与运行时测试仍未验证。

## 10. 正式环境依赖兼容性

证据：`metadata/dependency/formal-compatibility-comparison.json`（SHA-256 `4f4f43de283ddca2598d1457e14dfb2f2e335ffdf921da638aae29e3a6e17e06`）、`packages/formal-vs-candidate-compatibility.md`（SHA-256 `25b922332d949e44b09683238d4ed63444793e6c1774ba1fd9a387d65368d523`）。比较为只读；未改动正式依赖。

### 10.1 版本对照与状态

| 依赖 | 正式 venv 版本 | 候选元数据版本 | 兼容状态 | API 兼容性 |
|---|---:|---:|---|---|
| starlette | 1.11.2 | 0.46.2 | `version_different_constraint_unknown` | 未验证（未隔离安装，未运行导入/接口测试） |
| uvicorn | 0.58.0 | 0.40.0 | `version_different_constraint_unknown` | 未验证 |
| python-multipart | 0.0.37 | 0.0.20 | `version_different_constraint_unknown` | 未验证 |
| websockets | 17.4 | 15.0.1 | `version_different_constraint_unknown` | 未验证 |
| pydantic | 2.14.4 | 2.14.4 | `identical` | 版本字符串一致；API/运行时兼容性仍未验证 |
| pydantic-core | 2.50.5 | 2.50.5 | `identical` | 版本字符串一致；API/运行时兼容性仍未验证 |
| anyio | 4.16.0 | 4.16.0 | `identical` | 版本字符串一致；API/运行时兼容性仍未验证 |
| mcp | 未安装 | 1.30.0 | `unknown` | 正式无对应包；集成与运行时未验证 |
| fastmcp | 未安装 | 2.14.7 | `unknown` | 同上 |
| httpx | 未安装 | 0.28.1 | `unknown` | 同上 |

### 10.2 兼容性口径约束

- 状态图例：`identical` 仅表示版本字符串匹配；`version_different_constraint_unknown` 表示版本不同，离线元数据比较不能证明约束解析或运行时兼容；`unknown` 表示正式包缺失或证据不足。
- 正式 venv 当前未安装 mcp、fastmcp、httpx。
- 不得仅凭版本号一致、元数据约束可解析或源码可见，断言运行时 API 兼容。pydantic / pydantic-core / anyio 版本字符串一致，不代表候选 MCP/FastMCP API 表面在运行时兼容。
- 约束冲突需在具备本地 wheel 的离线解析器环境中判定；本轮在 wheel 缺失阶段即失败，未到达解析闭环判定。

### 10.3 正式 venv 已安装包（用于对照，非本轮新增）

PyYAML 6.0.5、annotated-doc 0.0.7、annotated-types 0.8.0、anyio 4.16.0、click 8.5.1、fastapi 0.168.4、h11 0.16.0、httptools 0.9.0、idna 3.22、opentelemetry-api 1.46.2、pip 25.0.1、pydantic 2.14.4、pydantic_core 2.50.5、python-dotenv 1.2.4、python-multipart 0.0.37、starlette 1.11.2、typing-inspection 0.4.5、typing_extensions 4.16.0、uvicorn 0.58.0、uvloop 0.24.0、watchfiles 1.3.0、websockets 17.4。

## 11. MCP 规范文本核对

证据：`metadata/spec/spec-search-inventory.json`（SHA-256 `692457b5705f6ec8e431488a276956af876ce48e3e5e8486417fdce9dc5fb9fd`）、`metadata/spec/mcp-spec-sdk-matrix.md`（SHA-256 `5d69c0ad4d95243e418876186317f9b9f9dc0cf7f859055a7a2cdaf3c1a9f669`）、`metadata/spec/sdk-static-behavior.json`（SHA-256 `ba23a523ed35effe65171290fc87bdb6917d360e9984bfa6fba99c391a1bb0f2`）。

### 11.1 规范检索结果

| 项 | 结果 |
|---|---|
| 规范来源找到 | 否 |
| 规范版本 | Unavailable |
| 规范绝对路径 | Unavailable |
| 扫描文件数 | 1746 |
| 命中关键词的文件数 | 22 |
| 类规范候选数 | 6（均为任务说明或 SDK 源码匹配，非正式规范文档） |

搜索根：`/home/user/personal-cloud`、`/home/user/.doubao/agent_mode/workspace`、`/opt/python3.12/lib/python3.12/site-packages/mcp`、`/tmp/p4c-stage1-baseline`；关键词：Model Context Protocol、MCP Specification、Initialize、JSON-RPC、Streamable HTTP、Tools List、Tools Call；允许扩展名 `.html/.json/.md/.rst/.txt`。

### 11.2 符合性矩阵（全部 Unverified）

| # | 规范要求（待规范文本确认） | 判定 | SDK 静态线索 | 未验证原因 |
|---:|---|---|---|---|
| 1 | Initialize 请求/响应与协议版本协商 | Unverified | 客户端发送 LATEST_PROTOCOL_VERSION 并校验服务端返回版本 | 必需版本集合、回退行为与错误呈现需规范文本与实链握手测试 |
| 2 | initialize 之后的 Initialized 通知 | Unverified | 客户端在 initialize 响应后发送 InitializedNotification；服务端收到后标记 Initialized | 本地规范文本缺失 |
| 3 | 会话生命周期、打开状态、空闲超时与关闭 | Unverified | BaseSession 跟踪待响应/在途响应器/读超时；FastMCP Client 有 ready/stop 事件与断开清理；HTTP 服务跟踪终止状态与会话 id | 重连/空闲/拆卸语义需隔离运行测试 |
| 4 | JSON-RPC 请求/响应/通知分离解析 | Unverified | 会话分发区分 JSONRPCRequest、JSONRPCNotification、JSONRPCResponse/JSONRPCError | 本地规范文本缺失 |
| 5 | parse error、invalid request、method not found、invalid params 错误码 | Unverified | 常量存在；method-not-found 与 invalid-params 路径已定位；HTTP parse error 映射 PARSE_ERROR/400 | 规范错误信封规则与映射需规范审查 |
| 6 | tools/list | Unverified | 请求/结果类型与 FastMCP/mcp 处理器已定位；挂载服务前缀/去重已定位 | 分页与 list-changed 语义需规范与运行时验证 |
| 7 | tools/call | Unverified | 请求/结果类型与处理器已定位；缺失/禁用工具映射 NotFoundError/McpError | 本地规范文本缺失 |
| 8 | 工具执行错误与 CallToolResult.isError 的划分 | Unverified | JSON-RPC ErrorData/McpError 路径与 CallToolResult.isError 布尔均存在；源码不能确立规范责任划分 | 协议错误与应用工具错误的规范分工无法仅凭源码确定 |
| 9 | 工具注册与名称约束 | Unverified | 共享校验器执行正则/长度/分隔符规则；FastMCP Tool 模型调用校验器 | 规范命名规则需对照规范 |
| 10 | stdio 传输 | Unverified | 服务端/客户端 stdio 流入口与 FastMCP 包装已定位；未启动子进程 | 进程握手、退出码、stderr 与管道行为需隔离 stdio 测试 |
| 11 | Streamable HTTP 传输：会话 id、头、Content-Type、状态码 | Unverified | 服务端/客户端头与状态码源码路径已定位；未发送 ASGI/HTTP 请求 | HTTP 线兼容性需隔离 ASGI/HTTP 测试与规范对照 |
| 12 | 取消、超时、关闭行为 | Unverified | 响应器取消作用域与取消通知；会话读超时；FastMCP 初始化/清理超时；HTTP DELETE 终止已定位 | 截止时间/取消传播与关闭保证需运行测试 |

### 11.3 静态证据边界

SDK 源码（mcp 1.30.0、FastMCP 2.14.7 全局安装包）只能证明实现存在与代码形态，不能替代规范原文。未验证事项包括：子进程 stdio 握手与进程退出；真实 Streamable HTTP ASGI 请求/响应循环、GET SSE 流、POST JSON/SSE 响应、DELETE 会话终止、重定向/认证/代理；运行中服务的 initialize/Initialized 握手与能力协商；负载下超时、空闲超时、取消通知与异常断连传播；挂载服务代理路由与中间件顺序；未安装的可选功能 extra。

## 12. stdio 正常通信测试

证据：`tests/run_transport_precondition.py`（SHA-256 `98d061f7e30240b5bddfeffc835fdf22aab435baa135c3cf6fdf8d56018cf974`）、`tests/transport-blocked-result.json`（SHA-256 `4d3db2df2a87de1e5499c1150b5a389a9ecbde34c5624e1e60b7f28559430836`）、`tests/transport-blocked-result.md`（SHA-256 `8549627324190e05bb6cd6ffc2a3e32a6b51fe50523f77610c2801e589930c25`）。

### 12.1 前置条件与阻断原因

- 阻断状态：`not_run_environment_blocked`；隔离 venv：`/tmp/p4c-stage1-baseline/venv`。
- 缺失模块：mcp、fastmcp、httpx、anyio、pydantic、starlette、uvicorn、multipart、websockets、sse_starlette、httpx_sse。
- 离线安装成功：否。未启动任何 stdio/HTTP 服务；未发送协议请求；未以全局 site-packages 替代隔离运行时。
- 运行时记录（阻断脚本执行时）：Python `3.12.11`；可执行文件 `/tmp/p4c-stage1-baseline/venv/bin/python`；sys.prefix `/tmp/p4c-stage1-baseline/venv`；base_prefix `/opt/python3.12`；平台 `Linux-6.6.95.bck.4-rc6-amd64-x86_64-with-glibc2.35`；`PYTHONPATH=`；网络未访问，模式 offline；脚本未创建进程。

### 12.2 C1 正常通信用例

| 用例 | 状态 | 阻断原因 | 实测请求 | 实测响应 | 实测错误码/退出码 |
|---|---|---|---|---|---|
| C1-normal-communication | `not_run_environment_blocked` | 隔离 MCP SDK/运行时不可用 | 未发送 | 未接收 | 未采集 |

说明：本章不存在任何已通过的 stdio 正常通信结果；不预填期望握手报文、`tools/list` 响应或成功状态。

## 13. stdio 错误处理测试

### 13.1 C2-C4 用例状态

| 用例 | 状态 | 阻断原因 |
|---|---|---|
| C2-malformed-json | `not_run_environment_blocked` | 隔离 MCP SDK/运行时不可用 |
| C3-invalid-jsonrpc-envelope | `not_run_environment_blocked` | 隔离 MCP SDK/运行时不可用 |
| C4-session-and-abnormal-close | `not_run_environment_blocked` | 隔离 MCP SDK/运行时不可用 |

### 13.2 错误通道综合表（设计期望与本轮实测分离）

下表“设计期望”来自 SDK 静态源码线索与一般 JSON-RPC/MCP 约定的待确认条目；“本轮实测”全部为 Unverified/blocked。表中不填写任何未在证据文件中出现的错误码、状态码、报文或通过结论。

| 错误类型 | 传输层实测 | JSON-RPC 层实测 | 工具结果层实测 | 证据 / 状态 |
|---|---|---|---|---|
| JSON 格式错误 | Unverified / blocked | Unverified / blocked | 不适用 | `transport-blocked-result.json` `error_channel_matrix.json_parse_error`；静态线索见 `sdk-static-behavior.json` finding 8 |
| 非法 JSON-RPC 信封 | Unverified / blocked | Unverified / blocked | 不适用 | `error_channel_matrix.invalid_jsonrpc_envelope` |
| 未知方法 | Unverified / blocked | Unverified / blocked | 不适用 | `error_channel_matrix.unknown_method`；历史非隔离证据不作为本轮证明 |
| 参数错误 | Unverified / blocked | Unverified / blocked | Unverified / blocked | `error_channel_matrix.invalid_params`；静态评审不能替代运行测试 |
| 工具不存在 | Unverified / blocked | Unverified / blocked | Unverified / blocked | `error_channel_matrix.tool_not_found` |
| 工具内部异常 | Unverified / blocked | Unverified / blocked | Unverified / blocked | `error_channel_matrix.tool_internal_exception`；`CallToolResult.isError` 未在干净 venv 执行 |
| 正常工具调用 | Unverified / blocked | Unverified / blocked | Unverified / blocked | `error_channel_matrix.normal_tool_call`；无干净 venv MCP 运行时 |

## 14. Streamable HTTP 正常通信测试

### 14.1 D1 用例

| 用例 | 状态 | 阻断原因 | 实测 HTTP 请求 | 实测响应状态码 | 实测响应体 |
|---|---|---|---|---|---|
| D1-http-normal-communication | `not_run_environment_blocked` | 隔离 MCP SDK/运行时不可用 | 未发送 | 未采集 | 未采集 |

未启动 ASGI/HTTP 服务；未构造 GET SSE 流或 POST JSON/SSE 请求；无 session id 交换、无能力协商实测记录。

## 15. Streamable HTTP 错误处理测试

### 15.1 D2-D3 用例

| 用例 | 状态 | 阻断原因 |
|---|---|---|
| D2-http-error-responses | `not_run_environment_blocked` | 隔离 MCP SDK/运行时不可用 |
| D3-http-transport-boundaries | `not_run_environment_blocked` | 隔离 MCP SDK/运行时不可用 |

### 15.2 HTTP 边界实测口径

静态源码线索显示服务端存在 JSON/SSE 内容类型、会话 id 头校验、404 会话不匹配、406 非法 Accept、415 非法 POST Content-Type、202 非请求消息、400/PARSE_ERROR body 解析失败等分支（见 `mcp-spec-sdk-matrix.md` finding 15、`sdk-static-behavior.json` finding 16）。上述均为代码形态线索；本轮未发送 HTTP 请求，未核验任何状态码、头字段或错误信封。HTTP/2 与代理能力本轮未验证，保持 No-Go。

## 16. A3-05 / A3-12 / A3-15 综合结论

### 16.1 历史结论来源与限制

A3-05、A3-12、A3-15 来自上一轮旧环境、旧 SDK 的验收报告：`/home/user/personal-cloud/reports/P4-C-2A-dependency-protocol-acceptance.md`（只读参考，非本轮证据）。该报告记录的是当时本地 SDK 实测结果，不能作为本轮 mcp 1.30.0 在隔离 venv 中的实测结论。

| 编号 | 历史场景 | 历史结论（旧环境/旧 SDK，仅作参考） | 本轮处置 |
|---|---|---|---|
| A3-05 | 重复初始化（同一 Session 再次 initialize） | 历史记录：第二次 initialize 复用会话；raw 重放 HTTP 200；has_result=False；通过 | 本轮未复现；隔离 venv 无 SDK 运行时；结论 Unverified |
| A3-12 | 不支持的协议能力 / 未知方法 | 历史记录：方法未找到分类为协议错误；HTTP 400；error code=-32600；Message=Bad Request: Missing session ID；通过 | 本轮未复现；未知方法通道实测 Unverified / blocked |
| A3-15 | 工具执行失败与协议错误的区分 | 历史记录：工具内部失败 → `is_error=True`；协议/缺失工具 → 错误结果 `is_error=True`；两类通道可区分；通过 | 本轮未复现；`CallToolResult.isError` 与 JSON-RPC 错误通道划分在干净 venv 未执行；Unverified |

### 16.2 目录与证据状态

- 旧证据目录 `/tmp/p4c-stage2-acceptance` 当前不存在（本轮检查：`No such file or directory`）。
- 本轮未在隔离环境复现上述任意 A3 场景；历史报告中的报文、状态码与通过结论不得平移为本轮证据。

## 17. SDK 候选版本判定

### 17.1 判定类别（任务规定）

`Candidate Approved for Further Isolated Testing` / `Conditional Candidate` / `Unverified` / `No-Go`。

### 17.2 本轮判定：**Unverified**

| 候选 | 元数据 | wheel | 隔离安装 | 运行时测试 | 判定 |
|---|---|---|---|---|---|
| mcp 1.30.0 | 全局 dist-info 可见 | 本地缺失 | 失败（exit 1） | 未执行 | Unverified |
| fastmcp 2.14.7 | 全局 dist-info 可见 | 本地缺失 | 失败（exit 1） | 未执行 | Unverified |
| httpx 0.28.1 | 全局 dist-info 可见 | 本地缺失 | 失败（exit 1） | 未执行 | Unverified |

判定说明：

- Unverified 不是永久 No-Go：当前结论受限于离线 wheel 缺失、依赖锁未生成与传输运行未执行。
- Unverified 不是正式引入批准：不得据此将 mcp/fastmcp/httpx 纳入正式 venv 或正式服务依赖。
- 转为其他类别所需前提见第 20 章。

## 18. 未验证事项

1. 隔离 venv 内未安装 mcp、fastmcp、httpx 及其传递依赖；导入冒烟、接口行为、类型签名与版本兼容均未演练。
2. 完整解析依赖闭环与精确冻结锁未产出；传递约束是否在 Python 3.12.11 / glibc 2.35 下无冲突，未由离线解析器判定。
3. 本地无 MCP 规范原文；12 项规范要求全部 Unverified；SDK 源码线索不构成规范符合性证明。
4. stdio C1-C4、Streamable HTTP D1-D3 全部未运行；无握手、请求、响应、错误码、退出码、超时、取消、断连与会话终止实测。
5. pydantic / pydantic-core / anyio 版本字符串与正式一致，但运行时 API 兼容性未验证；starlette、uvicorn、python-multipart、websockets 版本差异的约束解析与运行时兼容未验证。
6. 候选包许可证仅来自元数据；隔离安装后的许可证文件清单、依赖传递许可证与 SBOM 完整性未产出。
7. 真实第三方 MCP Server 跨实现互通、认证/授权流程、SSE 断线重连与 Last-Event-ID、进度通知流式回调、大响应分页与压测、真实网络 RTT 下超时阈值，本轮均未覆盖。
8. HTTP/2、代理路径、SSRF 防护网关、真实 Provider 与真实 MCP Server 连接、真实工具执行，本轮未实施。

## 19. 风险清单

| # | 风险 | 证据 / 状态 | 影响 |
|---:|---|---|---|
| R1 | 本地无应用依赖 wheel，离线隔离安装失败 | `offline-install-attempt.json`；4 次 exit 1 | 无法在干净 venv 构建可运行的候选环境；后续测试被环境前置条件阻断 |
| R2 | 完整依赖锁与完整 SBOM 未生成 | `requirements.in`、`dependency-tree-partial.txt`、`sbom-partial.json` 均为 partial | 部署版本可追溯性、供应链审计与复现性不足 |
| R3 | 规范文本缺失，符合性 Unverified | `spec-search-inventory.json`；`specification_source_found: false` | 无法确认候选 SDK 对 MCP 规范的符合性；静态源码线索可能与规范存在偏差 |
| R4 | 传输协议行为无运行证据 | `transport-blocked-result.json`；7 用例 blocked | 无法确认 stdio/HTTP 握手、错误通道、会话生命周期与边界行为 |
| R5 | 版本差异依赖兼容未知 | `formal-compatibility-comparison.json`；4 项 `version_different_constraint_unknown` | 引入候选依赖可能与正式 fastapi/starlette/uvicorn 栈产生约束或运行时冲突 |
| R6 | 版本字符串一致不等于 API 兼容 | 3 项 `identical` 但 API 兼容性标注未验证 | 可能存在方法签名、行为语义或模型校验层面的不兼容 |
| R7 | 历史测试结论不可平移 | 第 16 章；`/tmp/p4c-stage2-acceptance` 不存在 | 沿用旧报告通过结论会造成证据等级误判 |
| R8 | 未联网导致候选版本传递依赖未解析 | 离线策略记录于 `offline-install-attempt.json` | 缺失依赖（如 jsonschema、pydantic-settings、pyjwt、authlib、cyclopts 等）的可用性与版本未评估 |
| R9 | HTTP/2 与代理未验证 | 第 15.2 节；本轮无 HTTP 运行测试 | 若后续网关依赖 HTTP/2 或特定代理行为，存在未暴露风险 |

## 20. 下一阶段前置条件

在进入下一阶段或申请正式依赖安装前，需满足以下条件（本轮未代行授权）：

1. 取得与平台（Python 3.12.11、x86_64、glibc 2.35）匹配的候选包及全部传递依赖物理 wheel，并在隔离 venv 完成离线安装；安装结果以 site-packages 冻结清单与 wheel 哈希清单为准。
2. 生成完整解析依赖闭环与冻结锁；对锁定版本、传递依赖约束与正式 venv 既有栈做离线解析对照。
3. 在隔离 venv 执行导入冒烟、基础会话建立、`tools/list`、`tools/call` 正常路径与错误路径测试，采集真实请求、响应、错误码、退出码与日志。
4. 获取 MCP 规范原文（版本明确），逐条完成规范符合性核对；静态源码结论必须与规范文本对照。
5. 完成 starlette、uvicorn、python-multipart、websockets 等版本差异依赖的运行时兼容验证；pydantic/pydantic-core/anyio 一致性需经接口测试确认。
6. 产出完整 SBOM 与已安装许可证清单；复核许可证兼容性。
7. 旧环境历史证据目录如需引用，应先恢复并复核其有效性；不得仅凭旧报告推进阶段门。
8. SSRF 网关、Provider 连接、真实 MCP Server 对接与真实工具执行属于后续独立阶段，需单独授权与独立证据。

## 21. 最终 Go / No-Go

### 21.1 阶段门判定

**No-Go（当前证据门未通过）。**

依据：

- 隔离 venv 创建成功且隔离有效，但离线依赖安装全部失败；候选应用 wheel 本地缺失。
- 完整依赖锁、完整 SBOM、许可证运行时清单未生成。
- 规范文本本地缺失，规范符合性全部 Unverified。
- stdio 与 Streamable HTTP 共 7 个协议用例全部被环境阻断，无运行时通过证据。
- 正式环境依赖兼容性仅为元数据级别比较，未经运行时验证。

### 21.2 判定边界

- 本 No-Go 针对“当前离线 wheel / 锁 / 传输证据缺失条件下，进入下一阶段或正式依赖引入”这一阶段门；不等同于否定 mcp 1.30.0、fastmcp 2.14.7 或 httpx 0.28.1 本身的适用性。
- 本轮未批准任何正式服务启动、正式 venv 依赖变更、SSRF 实现、Provider 连接或真实 MCP 连接。

## 附录 A. 证据索引表

SHA-256 覆盖：本报告引用的关键证据文件；哈希由本轮只读计算（脚本见 `/tmp/p4c-stage1-baseline/scripts/build_artifact_manifest.py`）。运行时版本见第 2.3 节与第 12.1 节。

| 类别 | 路径 | 用途 | SHA-256 |
|---|---|---|---|
| 保护检查 JSON | `/tmp/p4c-stage1-baseline/evidence/formal-protection/formal-protection.json` | 正式项目只读保护原始结果（基线哈希、数据库、venv、密钥、进程） | `4fbe6b1c2dd28fc676fbc365bd5fcea57fefdd9fbe9ace9ee1687c8eadceb11e` |
| 保护检查 Markdown | `/tmp/p4c-stage1-baseline/evidence/formal-protection/formal-protection.md` | 保护结论人读版本 | `a888275cf6f95e70f618380f2104b473f51109dfeb143efd3bca1450f770e1b7` |
| 环境检查 JSON | `/tmp/p4c-stage1-baseline/metadata/dependency/env-inspection.json` | Python/pip/平台/pip 缓存与配置记录 | `04e00c9b1faf2593f4a492cf2f5a2b5e6c70c3bc818ced9570dcb78eb0a73700` |
| 隔离证据 JSON | `/tmp/p4c-stage1-baseline/metadata/dependency/venv-isolation-evidence.json` | venv 创建、隔离配置、模块预检与导入失败记录 | `25f6fd02267ee208b09025dfea69c52308553301b413a2b8b38aa7e941150453` |
| 本地 wheel 汇总 JSON | `/tmp/p4c-stage1-baseline/metadata/dependency/local-wheel-summary.json` | wheel/归档计数与关键包 wheel 缺失状态 | `7d767f8b0d94a4d09ebeb5464d9b084b31ea78e5332ff86d53109001d1b4f5a9` |
| 离线安装尝试 JSON | `/tmp/p4c-stage1-baseline/metadata/dependency/offline-install-attempt.json` | 4 次离线安装命令、环境、退出码、stderr 与日志路径 | `24710fe5b2bf027c70320d3f6857d617c027538269f9bc2c01742543942bf89f` |
| 元数据审计 Markdown | `/tmp/p4c-stage1-baseline/metadata/dependency/dependency-metadata-audit.md` | 候选包 dist-info、依赖约束、许可证与安装状态 | `bcb173dcfec37e62a50cbb885ddc182826a851354889322a0be79cea7a9d1491` |
| 兼容性对照 JSON | `/tmp/p4c-stage1-baseline/metadata/dependency/formal-compatibility-comparison.json` | 正式 venv 与候选元数据版本对照、风险与证据路径 | `4f4f43de283ddca2598d1457e14dfb2f2e335ffdf921da638aae29e3a6e17e06` |
| 兼容性对照 Markdown | `/tmp/p4c-stage1-baseline/packages/formal-vs-candidate-compatibility.md` | 兼容性对照表人读版本 | `25b922332d949e44b09683238d4ed63444793e6c1774ba1fd9a387d65368d523` |
| wheel 哈希清单 | `/tmp/p4c-stage1-baseline/packages/wheel-hashes.txt` | 本地物理 wheel 与非 wheel 归档 SHA-256、大小、来源 | `0789887139e577e26995be819d85efa98f319b6d49efb535a1ab6e718f18f90e` |
| 候选需求文件 | `/tmp/p4c-stage1-baseline/packages/requirements.in` | 三个候选行；非冻结锁标注 | `25a62366dd50aa6389ef4f7898d539dcba4c68f3ffa41ff50064b35d346835c7` |
| 依赖树片段 | `/tmp/p4c-stage1-baseline/packages/dependency-tree-partial.txt` | 元数据派生依赖树（partial） | `d5b45ceb31c79739907bad0ef6935736279db5cc530c39c33b6b0710a70ceff9` |
| 许可证清单片段 | `/tmp/p4c-stage1-baseline/packages/license-inventory-partial.md` | 元数据级许可证清单（partial） | `79d21d76f315ca9f8e1fe87cf3a02f3d943df2d9d07c3787916cdced8a7a8c6e` |
| SBOM 片段 | `/tmp/p4c-stage1-baseline/packages/sbom-partial.json` | 已核验引导 wheel 与未核验元数据组件（partial） | `a6bfef59aa2fd86a418843a15d96497bc5d5743b34ff9fb4ef7a90ad04d70fa3` |
| 规范检索清单 JSON | `/tmp/p4c-stage1-baseline/metadata/spec/spec-search-inventory.json` | 离线规范检索范围、命中计数与候选 | `692457b5705f6ec8e431488a276956af876ce48e3e5e8486417fdce9dc5fb9fd` |
| 规范-SDK 矩阵 Markdown | `/tmp/p4c-stage1-baseline/metadata/spec/mcp-spec-sdk-matrix.md` | 12 项规范要求静态对照与未验证原因 | `5d69c0ad4d95243e418876186317f9b9f9dc0cf7f859055a7a2cdaf3c1a9f669` |
| SDK 静态行为 JSON | `/tmp/p4c-stage1-baseline/metadata/spec/sdk-static-behavior.json` | 20 条静态源码 findings 与未运行事项 | `ba23a523ed35effe65171290fc87bdb6917d360e9984bfa6fba99c391a1bb0f2` |
| 传输阻断脚本 | `/tmp/p4c-stage1-baseline/tests/run_transport_precondition.py` | 前置条件守卫；不安装依赖、不联网、不启动服务 | `98d061f7e30240b5bddfeffc835fdf22aab435baa135c3cf6fdf8d56018cf974` |
| 传输阻断结果 JSON | `/tmp/p4c-stage1-baseline/tests/transport-blocked-result.json` | 模块预检、阻断状态、C1-C4/D1-D3 与错误通道矩阵 | `4d3db2df2a87de1e5499c1150b5a389a9ecbde34c5624e1e60b7f28559430836` |
| 传输阻断结果 Markdown | `/tmp/p4c-stage1-baseline/tests/transport-blocked-result.md` | 阻断结论人读版本 | `8549627324190e05bb6cd6ffc2a3e32a6b51fe50523f77610c2801e589930c25` |
| 基线汇总文本 | `/tmp/p4c-stage1-baseline/reports/p4c-stage1-baseline-summary.txt` | 上一轮汇总（环境、venv、安装、版本与未验证项） | `bfcb73ec0ed88076555f633663d7950a6b2184c912350b377af5625c41d3b6a1` |

补充日志：`logs/offline-install-01-mcp-1.30.0.txt`、`02-fastmcp-2.14.7.txt`、`03-httpx-0.28.1.txt`、`04-mcp-with-dependencies.txt`；`logs/formal-protection-check.log`；`logs/venv-create.txt`、`logs/venv-inspection.txt`、`logs/venv-freeze.txt`、`logs/venv-pip-config.txt`。辅助脚本：`scripts/01_env_check.py`、`02_scan_wheels.py`、`03_create_isolated_venv.py`、`04_offline_install_attempt.py`、`05_metadata_audit.py`、`06_generate_partial_artifacts.py`、`07_formal_compatibility_compare.py`、`formal_protection_check.py`、`generate_static_review.py`。

---

本轮完成后停止；不自动授权 P4-C-2D、正式依赖安装、SSRF 实现、Provider 连接、真实 MCP 连接或正式服务启动。
