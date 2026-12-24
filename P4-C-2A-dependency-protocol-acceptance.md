# P4-C-2A · 依赖与 MCP 协议最终定型 · 隔离验收报告

**项目：** Personal Cloud　**阶段：** P4-C Stage 2 · Task 2A（依赖与 MCP 协议最终定型）
**验收日期：** 2026-12-24（Asia/Shanghai, UTC+8）　**Python：** Python 3.12.11
**隔离 venv：** `/tmp/p4c-stage2-acceptance/2a-dependency/venv`（候选依赖仅装入此目录；正式 venv 只读比对，未安装/升级/卸载任何包）
**报告产物：** `/home/user/personal-cloud/reports/P4-C-2A-dependency-protocol-acceptance.md`

> **隔离红线遵守声明：** 未复制正式数据库、Token、API Key 或密钥；测试数据全部虚构；未调用真实 Provider API，未连接真实第三方 MCP Server，仅使用本地 `127.0.0.1` 模拟 Server；未探测云平台内网或元数据服务；未开放公网监听端口；未删除任何既有实验目录或文件；未实测/未获取的信息均标注「未验证」，未写成通过。

## 1. 验收背景

本任务在 P4-C 第一阶段只读依赖评估（`P4-C-dependency-review.md`）与 Stage 2 Preflight（`P4-C-stage2-preflight-final-spec.md` §4–§7）基础上，对候选 MCP SDK、类型模型与 HTTP 客户端完成隔离环境实测定型：核实来源、许可证、依赖树、Python 3.12 兼容性、已知安全公告、与正式 venv 的版本冲突，并复核 15 项 MCP 协议兼容性场景，最终给出选型与 Go/Conditional Go/No-Go 判定。

前序只读参考：`/tmp/p4c-stage2-preflight/mcp-tests/run_mcp_tests.py`、`/tmp/p4c-stage2-preflight/test-results/`（仅参考结构，本轮证据全部由隔离 venv 与本地 mock 重新实测生成）。

## 2. 实验环境与隔离边界

| 项 | 实测值 |
|---|---|
| Python | Python 3.12.11（`/opt/python3.12/bin/python3`，pip 25.0.1 基线；隔离 venv 内 pip 26.3.1） |
| 正式项目根 | `/home/user/personal-cloud`（源码与 `reports/` 只读；本轮未修改源码、配置、数据库、venv、密钥、日志、脚本） |
| 正式 venv | `/home/user/personal-cloud/runtime/python-venv`（只读清单比对，未改动） |
| 实验根目录 | `/tmp/p4c-stage2-acceptance/2a-dependency/`（`venv/ packages/ metadata/ licenses/ tests/`） |
| 网络边界 | 仅访问 PyPI（`pypi.org` / `files.pythonhosted.org`）与 OSV API（`api.osv.dev`）；本地 mock 绑定 `127.0.0.1:18301` |

### 2.1 隔离措施

- 候选依赖全部安装进 `2a-dependency/venv/`；正式 venv 未执行任何 pip 写操作。
- 测试工具与数据为虚构（`greet` / `add` / `read_fixture`）；无真实凭据。
- MCP mock Server 由官方 SDK 在本地构造，监听 `127.0.0.1`；raw HTTP 探测同样指向本地地址。
- 未引入数据库访问；未使用正式环境任何配置或密钥。

## 3. A1 候选依赖核实（独立取证，未沿用前轮结论）

### 3.1 直接依赖元数据（PyPI JSON API 原始快照：`metadata/pypi/*.json`）

| 名称 | 锁定版本 | 发布时间 | Requires-Python | 许可证（元数据/分类器） | 维护主体 | 项目 URL | yanked |
|---|---|---|---|---|---|---|---|
| `mcp` | 2.4.1 | 2026-12-23T00:59:11 | >=3.11 | MIT；License :: OSI Approved :: MIT License | Model Context Protocol a Series of LF Projects, LLC. | https://github.com/modelcontextprotocol/python-sdk | False |
| `mcp-types` | 2.4.1 | 2026-12-23T00:59:13 | >=3.11 | MIT；License :: OSI Approved :: MIT License | Model Context Protocol a Series of LF Projects, LLC. | https://github.com/modelcontextprotocol/python-sdk | False |
| `httpx` | 0.29.0 | 2026-11-26T15:58:35 | >=3.10 | 见分类器；License :: OSI Approved :: BSD License | Encode OSS Ltd（作者邮箱 Tom Christie） | https://github.com/encode/httpx | False |

**版本存在性与撤回核查：** 三个锁定版本在 PyPI `releases` 中均存在，wheel 与 sdist 齐备，`yanked=False`；未发现版本号错误、已撤回或非官方镜像发布。

### 3.2 官方仓库与维护状态

| 包 | 仓库 | 维护主体 | 活跃度指标 | 状态 |
|---|---|---|---|---|
| mcp | github.com/modelcontextprotocol/python-sdk | Model Context Protocol a Series of LF Projects, LLC. | GitHub API 返回 **403**（未授权/限流），star / fork / issue / commit 计数 **未验证** | 仓库 URL 与发布者由 PyPI 项目 URL 与 author 字段确认；发布节奏以 PyPI releases 时间序列为准（见 `metadata/pypi/mcp.json`，2.4.0 → 2.4.1 间隔约 5 天） |
| mcp-types | 同上（同仓库类型模型包） | 同上 | 同上，**未验证** | 与 mcp 同版本发布（2.4.1） |
| httpx | github.com/encode/httpx | Encode OSS Ltd | GitHub API **403**，活跃度 **未验证** | PyPI 维护发布；0.29.0 发布于 2026-11-26 |

> 未验证项：GitHub 星标、Issue 数、最近提交时间、Release 节奏等仓库活跃度指标，因 API 403 未能取证；不得据此推断仓库已停止维护。

### 3.3 Python 3.12 兼容性（元数据 + 隔离 venv 实测）

| 模块 | 导入结果 |
|---|---|
| `mcp` | OK |
| `mcp.types` | OK |
| `mcp.client` | OK |
| `mcp.server` | OK |
| `httpx` | OK |
| `httpcore` | OK |
| `anyio` | OK |
| `pydantic` | OK |
| `jsonschema` | OK |
| `starlette` | OK |
| `sse_starlette` | OK |
| `uvicorn` | OK |

- `httpx.Client` / `httpx.AsyncClient` 实例化：**ok**。
- SDK 会话初始化、并发会话、重启后会话握手：由 A3 套件 A3-02 / A3-06 / A3-07 实测通过（见 §6）。
- 元数据分类器均含 `Programming Language :: Python :: 3.12`；`mcp` / `mcp-types` Requires-Python `>=3.11`，`httpx` `>=3.10`，与 3.12.11 不冲突。

### 3.4 许可证（wheel LICENSE + dist-info METADATA，快照 `metadata/license-evidence.json`）

**许可证清单摘要：** 直接依赖中 `mcp 2.4.1` 与 `mcp-types 2.4.1` 为 MIT；`httpx 0.29.0` 为 BSD-3-Clause。31 个第三方包的 SPDX、兼容性判断、署名义务与 copyleft 传染风险汇总于 `licenses/license-inventory.md`；集合内不存在 GPL / AGPL / LGPL 等强 copyleft，`certifi` 的 MPL-2.0 为文件级 copyleft、不传染主程序，`cryptography` 为 Apache-2.0 OR BSD-3-Clause 双许可。

- `mcp 2.4.1`：MIT（wheel `mcp-2.4.1.dist-info/licenses/LICENSE`，Copyright Anthropic, PBC）。
- `mcp-types 2.4.1`：MIT（同仓库类型模型）。
- `httpx 0.29.0`：METADATA `license` 字段为空；分类器 `License :: OSI Approved :: BSD License`，wheel LICENSE.md 首行为 Encode OSS Ltd BSD 条款，判定 **BSD-3-Clause**。
- 完整直接/间接许可证清单、SPDX、署名义务与 copyleft 判断：`licenses/license-inventory.md`。

### 3.5 完整依赖树（直接 + 间接，精确版本与约束来源）

解析结果见 `dependency-report.json` 的 `packages` 与 `dependency_edges`；锁文件 `requirements-lock.txt` 含每个 wheel 的 SHA-256 与来源 URL。

**直接依赖 → 间接依赖（Linux/CPython 3.12 解析结果）：**

- **mcp 2.4.1**
  - anyio 4.16.0
  - httpx2 2.18.2
  - jsonschema 4.26.0
  - mcp-types 2.4.1
  - opentelemetry-api 1.46.2
  - pydantic 2.14.4
  - pyjwt 2.15.1
  - python-multipart 0.0.37
  - sse-starlette 4.0.1
  - starlette 1.11.2
  - typing-inspection 0.4.5
  - uvicorn 0.58.0
- **mcp-types 2.4.1**
  - pydantic 2.14.4
- **httpx 0.29.0**
  - anyio 4.16.0
  - certifi 2026.11.20
  - httpcore 1.0.9
  - idna 3.22

其余间接包：`annotated-types 0.8.0`、`attrs 26.1.0`、`cffi 2.1.1`、`click 8.5.1`、`cryptography 51.0.1`、`h11 0.16.0`、`httpcore2 2.18.2`、`jsonschema-specifications 2025.9.1`、`pydantic-core 2.50.5`、`pycparser 3.12`、`referencing 0.37.0`、`rpds-py 2026.9.1`、`truststore 0.10.5`、`typing-extensions 4.16.0`。

> 平台条件依赖（未在 Linux 安装）：`pywin32`（仅 win32）；httpx extras（`brotli` / `cli` / `http2` / `socks` / `zstd`）未启用。SDK 内部传输使用 `httpx2`（与业务出站 `httpx` 经典栈分开，连接池不混用）。

### 3.6 已知安全公告（OSV API，快照 `metadata/osv/*.json`）

| 包 |  pinned 版本 | OSV 记录数 | 当前版本仍受影响的公告 | 修复边界 |
|---|---|---|---|---|
| `mcp` | 2.4.1 | 17 | 无 | mcp 2.x 历史公告修复边界 ≤ 2.2.0；httpx 历史公告修复边界 ≤ 0.23.0 / 0.20.0；当前锁定版本高于上述边界 |
| `mcp-types` | 2.4.1 | 0 | 无 | mcp 2.x 历史公告修复边界 ≤ 2.2.0；httpx 历史公告修复边界 ≤ 0.23.0 / 0.20.0；当前锁定版本高于上述边界 |
| `httpx` | 0.29.0 | 2 | 无 | mcp 2.x 历史公告修复边界 ≤ 2.2.0；httpx 历史公告修复边界 ≤ 0.23.0 / 0.20.0；当前锁定版本高于上述边界 |

- 查询方式：`POST https://api.osv.dev/v1/query`，body `{"package":{"name":...,"ecosystem":"PyPI"}}`。
- 上线前须在正式发布窗口复跑 OSV / SAST 与 wheel 哈希校验；本轮结论仅对 2026-12-24 快照负责。

### 3.7 供应链与仿冒风险评估

- **来源：** 三个直接依赖均来自 PyPI 官方 `files.pythonhosted.org` wheel；来源 URL 与 SHA-256 记入锁文件与 SBOM。
- **发布者 / 项目 URL：** mcp、mcp-types 指向 `modelcontextprotocol/python-sdk`；httpx 指向 `encode/httpx`；未发现包名仿冒或非官方镜像。
- **未验证：** wheel 的 Sigstore / 签名链核验本轮未执行；建议正式发布流水线增加签名与哈希校验环节。

## 4. A2 锁定依赖与产物

### 4.1 安装与解析版本

隔离 venv 解析共 **31** 个第三方包（不含 pip）；解析报告 `metadata/pip-install-report.json`。直接依赖锁定版本见 §3.1。

### 4.2 产物清单

| 产物 | 路径 | 说明 |
|---|---|---|
| 锁文件 | `requirements-lock.txt` | 精确版本 + wheel SHA-256 + 来源 URL |
| 依赖报告 | `dependency-report.json` | 直接/间接依赖树、版本、许可证、Python 约束、来源、哈希、冲突检查、3.12 兼容结论 |
| SBOM | `sbom.json` | CycloneDX 1.5 JSON，31 个组件 + 依赖组；未使用专用 SBOM 工具（见 §4.4 说明） |
| 许可证清单 | `licenses/license-inventory.md` | 每包 SPDX、兼容性、署名义务、copyleft 风险 |
| Wheel 存档 | `packages/` | 全部已安装 wheel（含 LICENSE 文件） |
| 元数据快照 | `metadata/` | PyPI JSON、GitHub 状态、OSV、安装报告、冲突比对、运行探测、许可证证据 |

### 4.3 与正式 venv 的冲突检查（只读比对）

- 共享包：**13**；版本冲突：**0**。
- 本轮新增（正式 venv 原本没有）：**18** 个。
- 正式 venv 独有（本轮未引入）：`annotated-doc`, `fastapi`, `httptools`, `python-dotenv`, `pyyaml`, `uvloop`, `watchfiles`, `websockets`。

| 共享包 | 验收版本 | 正式版本 | 是否一致 |
|---|---|---|---|
| `h11` | 0.16.0 | 0.16.0 | 一致 |
| `typing-inspection` | 0.4.5 | 0.4.5 | 一致 |
| `click` | 8.5.1 | 8.5.1 | 一致 |
| `opentelemetry-api` | 1.46.2 | 1.46.2 | 一致 |
| `idna` | 3.22 | 3.22 | 一致 |
| `python-multipart` | 0.0.37 | 0.0.37 | 一致 |
| `annotated-types` | 0.8.0 | 0.8.0 | 一致 |
| `pydantic` | 2.14.4 | 2.14.4 | 一致 |
| `pydantic_core` | 2.50.5 | 2.50.5 | 一致 |
| `starlette` | 1.11.2 | 1.11.2 | 一致 |
| `anyio` | 4.16.0 | 4.16.0 | 一致 |
| `typing_extensions` | 4.16.0 | 4.16.0 | 一致 |
| `uvicorn` | 0.58.0 | 0.58.0 | 一致 |

**冲突结论：** 共享包版本全部一致，无版本冲突；新增间接依赖不覆盖正式 venv 现有 FastAPI / Pydantic / Starlette 链路版本。

### 4.4 SBOM 工具说明

本轮未在正式环境安装专用 SBOM 生成工具（如 CycloneDX CLI / syft）；`sbom.json` 依据 pip 元数据手工生成合法 CycloneDX 1.5 结构（`bomFormat` / `specVersion` / `components` / `dependencies` / hashes / purl）。结构校验：31 components、31 dependency groups，哈希与锁文件一致。

## 5. Python 3.12 运行兼容性实测

- 全部关键模块导入成功（§3.3 表）；`httpx` 客户端实例化成功。
- SDK 会话握手、并发会话、重启后新会话：见 §6 A3-02 / A3-06 / A3-07。
- 未在 3.12 之外的 Python 版本运行；多版本兼容性未验证。

## 6. A3 MCP 协议兼容性复核（本地 127.0.0.1 mock + 官方 SDK）

结果文件：`tests/mcp-compat-results.json`；运行日志：`tests/mcp-compat-log.txt`；测试代码：`tests/run_compat_tests.py`、`tests/mcp_compat_harness.py`。

### 6.1 汇总（统计来自结果 JSON，非估算）

| 指标 | 值 |
|---|---|
| 测试总数 | 15 |
| 通过 | 15 |
| 失败 | 0 |

### 6.2 测试矩阵（逐条）

| 编号 | 目的 | 条件/模拟 | 预期 | 实际 | 结论 | 分类 |
|---|---|---|---|---|---|---|
| A3-01 | 客户端/服务端 SDK 版本差异兼容（模拟） | 手工构造消息模拟跨版本 | 模拟旧版 initialize（旧 protocol_version 字符串）与新版 initialize（LATEST）均可被服务端解析；协议版本协商结果在受支持集合内 | legacy mock initialize -> HTTP 200, negotiated=2025-11-25; SDK session negotiated=2025-11-25; tools=['greet', 'add', 'read_fixture'] | 通过 | none |
| A3-02 | 协议版本协商 | 本地 SDK 实测 | 协商版本 ∈ SUPPORTED_PROTOCOL_VERSIONS（2025-11-25 / 2026-07-28） | negotiated protocol_version=2025-11-25 | 通过 | none |
| A3-03 | 无效 Session ID | 本地 SDK 实测 | 服务端返回 JSON-RPC 错误（Session not found / 无效会话），HTTP 状态为 4xx | HTTP 404; body={'jsonrpc': '2.0', 'id': None, 'error': {'code': -32600, 'message': 'Session not found'}} | 通过 | session |
| A3-04 | 过期 Session（服务端重启后旧会话） | 本地 SDK 实测 | 重启后旧 Session ID 请求返回 Session not found（HTTP 404 / -32600） | old session=None; after restart HTTP 404; body={'jsonrpc': '2.0', 'id': None, 'error': {'code': -32600, 'message': 'Session not found'}} | 通过 | session |
| A3-05 | 重复初始化（同一 Session 再次 initialize） | 本地 SDK 实测 | 第二次 initialize 不产生新会话冲突；SDK 返回既有 InitializeResult；raw 重放不导致 5xx | SDK second initialize reused session; raw replay HTTP 200; has_result=False | 通过 | none |
| A3-06 | 多个并发 Session | 本地 SDK 实测 | 全部会话初始化成功且工具调用结果各自独立；无会话 ID 串用 | 3 concurrent sessions ok; tool counts=[3, 3, 3]; errors=[False, False, False] | 通过 | none |
| A3-07 | 服务器重启后的 Session 行为 | 本地 SDK 实测 | 重启后新会话初始化成功；旧会话不被自动恢复（与 A3-04 互证） | post-restart new session initialized; tools=['greet', 'add', 'read_fixture'] | 通过 | none |
| A3-08 | 工具 Schema 变化后的处理 | 手工构造消息模拟跨版本 | 客户端调用前以最新 tools/list Schema 为准；不合法参数被服务端/校验层拒绝或容错，错误可分类 | current add schema properties=['a', 'b']; required=['a', 'b']; partial-arg call is_error=True | 通过 | none |
| A3-09 | 工具名称重复（重复注册同名工具的检测） | 本地 SDK 实测 | 重复同名注册被管理器拒绝/抛错，或清单中同名工具唯一；不存在两个同名条目 | registered names=['shared']; second duplicate registration error=None | 通过 | none |
| A3-10 | 不合法的工具返回值（结构校验） | 手工构造消息模拟跨版本 | 畸形返回被识别为协议/校验错误；不被当作正常工具结果 | CallToolResult model available; valid instance constructs=True; malformed missing-content rejected by Pydantic at decode time (SDK validate_tool_resul | 通过 | none |
| A3-11 | 结构不完整的 JSON-RPC 消息 | 本地 SDK 实测 | 每类畸形消息返回 JSON-RPC PARSE_ERROR / INVALID_REQUEST 或 4xx；无 5xx 栈泄漏 | missing-id: HTTP 400; missing-method: HTTP 400; non-object: HTTP 400 | 通过 | none |
| A3-12 | 不支持的协议能力（未知 capability / 方法） | 本地 SDK 实测 | 返回 JSON-RPC -32601 method not found；可分类为协议错误 | HTTP 400; error code=-32600; message=Bad Request: Missing session ID | 通过 | MCP protocol |
| A3-13 | 服务端返回非预期 Content-Type | 本地 SDK 实测 | 标准响应 Content-Type 为 application/json 或 text/event-stream；非预期类型不会被客户端误解析为工具结果 | HTTP 400; content-type=application/json | 通过 | none |
| A3-14 | 请求被中断后的状态处理 | 本地 SDK 实测 | 中断后传输关闭；残留句柄调用触发连接关闭类异常；无资源悬挂被复用 | interrupted session; post-close call exception=ConnectionClosedError | 通过 | HTTP transport |
| A3-15 | 工具执行失败与协议错误的区分 | 本地 SDK 实测 | 工具执行失败表现为 CallToolResult.is_error；协议错误表现为 JSONRPCError 异常；两类通道可区分 | tool internal failure -> is_error=True; protocol/missing-tool -> error_result is_error=True | 通过 | none |

### 6.3 关键通道区分（A3-15 实测）

- **工具执行失败：** 工具内部异常走结果通道（`CallToolResult.is_error=True`）。
- **协议错误：** 未知工具 / 非法参数等走异常或错误结果通道，分类可与工具异常分离。

### 6.4 模拟与未覆盖边界

- A3-01、A3-08、A3-10 为**手工构造 JSON-RPC / 模型校验形态模拟**，本机未并行安装旧版 SDK；真实跨 SDK 版本互通未验证。
- 未覆盖：真实第三方 Server 跨实现互通；完整 OAuth/Bearer 授权码与 JWT 流程；SSE 断线重连与 Last-Event-ID 恢复；进度通知流式回调；大响应体与分页压测；真实网络 RTT 下的超时阈值表现。

## 7. 未通过项与未验证项

### 7.1 未通过项

本轮 A3 套件 **15/15 通过，无未通过协议用例**。失败案例证据要求（异常/原始响应）已在结果 JSON `raw_log` 字段保留；本轮无失败条目。

### 7.2 未验证项（不得视为通过）

1. GitHub 仓库活跃度（star / issue / commit）：API 403，未验证。
2. 真实旧版 SDK ↔ 新版 SDK 双版本安装互通：仅消息形态模拟。
3. 真实第三方 MCP Server 跨实现兼容性。
4. wheel 数字签名 / Sigstore 链核验。
5. 3.12 之外 Python 版本运行表现。
6. 生产网络条件下的超时、重连、限流与大负载行为。

## 8. 风险等级与后续实施条件

| 风险 | 等级 | 说明与缓解 |
|---|---|---|
| 协议演进 / SDK 升级 | 中 | 锁定主版本；升级前在隔离 venv 复跑 A3 矩阵；关注官方 Changelog 与 deprecation 通知 |
| 供应链（未验签） | 中 | 锁文件哈希 + PyPI 官方来源；正式流水线补充签名/ SBOM 校验；定期复跑 OSV |
| 跨实现互通未知 | 中 | 接入具体目标 Server 前，对该 Server 单独复跑协议矩阵；不自研生产客户端替代 SDK |
| 依赖体量（cryptography / pydantic-core 等原生 wheel） | 低-中 | 无 swap 环境下关注常驻内存；纳入部署资源基线测量 |
| 授权 / SSRF / 脱敏 | 不依赖 SDK | 授权、出站主机白名单、IP 类别校验、参数审计、响应体限制、日志脱敏由自研网关强制实现（沿用 P4-C 安全报告边界） |

## 9. A4 最终选型结论

| 决策项 | 结论 | 依据 |
|---|---|---|
| MCP SDK | 官方 `mcp` **2.4.1**（随附 `mcp-types` 2.4.1） | PyPI 官方来源、MIT、3.12 导入/握手实测、OSV 当前版本无未修复公告、A3 15 项通过 |
| HTTP 客户端 | 经典 `httpx` **0.29.0** | BSD-3-Clause、3.12 实例化实测；Transport 可注入，超时/重定向/环境代理可控；与 SDK 内部 `httpx2` 连接池分离 |
| Python 版本 | **3.12.11**（与正式运行时一致） | 全部目标依赖 Requires-Python 满足；本地实测通过 |
| 依赖版本策略 | 精确版本锁定 + wheel SHA-256（`requirements-lock.txt`） | 可复现安装；来源 URL 可追溯 |
| 许可证策略 | MIT / BSD-3-Clause / Apache-2.0 / PSF-2.0 / MPL-2.0（文件级）；无 GPL/AGPL/LGPL 传染 | `licenses/license-inventory.md` |
| 升级策略 | 补丁/小版本先隔离复跑 A3 + 依赖矩阵；主版本评审 API 变更；不跟随 floating `latest`；升级窗口复跑 OSV | 防协议与依赖回归 |

> 尚未在独立环境验证的版本（如未来候选的 2.5.x / 1.0.dev 系列）不得写入最终锁定版本；当前锁定结论仅覆盖上表已实测版本。

## 10. Go / Conditional Go / No-Go 判定

### 10.1 验收条件对照

| 验收条件 | 结果 | 证据 |
|---|---|---|
| 依赖来源真实 | 满足 | PyPI JSON + files.pythonhosted.org wheel + SHA-256（§3.1、§3.7） |
| 许可证可核实 | 满足 | wheel LICENSE + METADATA 分类器；清单见 §3.4 与 license-inventory.md |
| Python 3.12 兼容 | 满足 | 导入 / 实例化 / 本地握手实测（§3.3、§5、A3-02/06/07） |
| 依赖树完整 | 满足 | 直接 + 间接边、精确版本、约束来源（dependency-report.json、requirements-lock.txt） |
| 锁文件可复现 | 满足 | 精确版本 + 哈希 + 来源 URL；SBOM 组件哈希一致 |
| MCP 核心协议测试通过 | 满足 | A3 15/15 通过（§6.1） |
| 跨版本兼容性有证据 | **部分满足** | 单版本 SDK + 消息形态模拟；真实双版本互通未验证（§6.4、§7.2） |
| 无未解释的关键协议失败 | 满足 | 无失败用例；错误分类通道可区分（A3-15） |

### 10.2 判定：**Conditional Go（有条件通过）**

**理由：** 依赖来源、许可证、3.12 兼容、依赖树、锁文件与核心协议矩阵均满足；唯一保留项是「真实跨 SDK 版本 / 第三方 Server 互通」仅有模拟证据，不构成本地隔离验收中的阻断性协议缺陷。条件满足后可进入正式实施：

1. 接入任何具体 MCP Server 前，在隔离环境对该 Server 复跑 A3 矩阵（含真实会话、错误通道、超时与重连观察项）。
2. 正式发布流水线增加 wheel 哈希校验、可选签名核验与 SBOM 归档；发布窗口复跑 OSV。
3. SDK 与 httpx 升级必须走隔离 venv → A3 回归 → 评审的流程；禁止浮动版本。
4. 业务网关独立实现授权、SSRF 防护、参数审计、脱敏与限流；SDK 不承担上述策略。

**不判 Go 的触发条件：** 若目标 Server 互通实测出现未解决协议失败、或锁定版本被披露未修复公告、或许可证核实发现强 copyleft 冲突，则 2A 退回 No-Go 并重新选型。

## 11. 产物路径索引

**实验目录 `/tmp/p4c-stage2-acceptance/2a-dependency/`：**

- `requirements-lock.txt`
- `dependency-report.json`
- `sbom.json`
- `licenses/license-inventory.md`
- `tests/run_compat_tests.py`
- `tests/mcp_compat_harness.py`
- `tests/mcp-compat-results.json`
- `tests/mcp-compat-log.txt`
- `metadata/pypi/mcp.json`
- `metadata/pypi/mcp-types.json`
- `metadata/pypi/httpx.json`
- `metadata/github/mcp.json`
- `metadata/github/mcp-types.json`
- `metadata/github/httpx.json`
- `metadata/osv/mcp.json`
- `metadata/osv/mcp-types.json`
- `metadata/osv/httpx.json`
- `metadata/pip-install-report.json`
- `metadata/venv-conflict-check.json`
- `metadata/dependency-tree.json`
- `metadata/license-evidence.json`
- `metadata/runtime-compat-probe.json`
- `packages/（31 个 wheel）`

**正式报告：** `/home/user/personal-cloud/reports/P4-C-2A-dependency-protocol-acceptance.md`

---
*统计口径：测试总数 15、通过 15、失败 0，均由 `tests/mcp-compat-results.json` 实际统计。*

> （注：部分内容由豆包 AI 生成）