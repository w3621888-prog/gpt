# P4-C-2A · 协议语义闭环与 2B 正式网关实施前审查报告

**任务编号：** P4-C-2A-Protocol-Closure-and-2B-Readiness
**项目：** Personal Cloud
**正式项目根目录（只读）：** `/home/user/personal-cloud`
**实验根目录：** `/tmp/p4c-protocol-closure/`
**报告日期：** 2026-12-24（Asia/Shanghai, UTC+8）
**本轮性质：** 独立实验、协议符合性验证、安全架构设计审查（不交付正式功能代码）

> **状态标签口径（强制）：** 仅使用 `Pass` / `Fail` / `Unverified` / `Conditional Go` / `No-Go`；不使用 Production Ready、Production Approved、已达到生产安全标准 等表述。本轮不以追求全部 Pass 为目的，目标是确定每个问题的真实状态、证据充分程度与后续实施条件。
>
> **授权边界声明：** 本轮完成不自动授权 P4-C-2D；不授权正式 SSRF 网关代码开发、正式 Provider API Key 存储、Provider 网络连接、真实 MCP Server 连接、正式 MCP 工具执行、Agent 工作流、审批机制正式实现、正式数据库 v2 迁移、正式服务启动或公网发布。

---

## 1. 执行摘要

### 1.1 本轮闭环结论一览

| 编号 | 上一轮结论 | 本轮结论 | 证据充分程度 | 要点 |
|---|---|---|---|---|
| A3-05 重复初始化 | Fail | **原断言不成立（部分观测成立）；SDK 规范符合性 Unverified** | 本地内存传输实测 + SDK 源码锚点；规范文本缺失 | 第二次 initialize 不报错并回全新 `InitializeResult`；源码无缓存结果复用；重复初始化是否必须拒绝，缺外部规范文本，未判定 SDK 缺陷 |
| A3-12 未知方法/能力 | Pass | **Pass（当前 SDK 重测）**；历史原始证据不可复得 | 当前 SDK 实测；上一轮 JSON/日志已丢失 | 未识别方法名 → `-32602`；已识别无处理器 → `-32601`；均为顶层协议错误，非工具结果通道 |
| A3-15 错误通道 | Fail | **Conditional Go** | 可达路径结构区分已实测；字节帧解析类场景 Unverified | 工具执行失败走 `CallToolResult(isError)` 结果层；协议失败走顶层 `error`；`isError` 不能单独作为区分依据；HTTP 200 ≠ 调用成功 |
| A3-09 重复注册 | Unverified | **SDK-specific Behavior**（运行时实测 Pass；协议符合性门禁 No-Go） | 两条 SDK 注册路径本地实测 | FastMCP first-wins（保留首次定义，可选告警）；lowlevel last-wins（覆盖）；属 SDK 实现约定，不得作为 MCP 协议符合性必过项 |
| 2B SSRF 网关 | Mock 层 Pass，生产网络 Unverified | **设计材料 Conditional Go；运行时防护 Unverified；正式项目当前无网关实现** | 只读源码核查 + 设计审查；历史 2B 原始实验证据已不可复得 | 正式项目仅有 scheme/host/userinfo 浅校验；无 DNS、IP 分类、TLS 策略、peer 核验、出站审计；HTTP/2 与代理当前 No-Go |

### 1.2 关键事实

1. **实际运行 SDK 为 `mcp 1.30.0`**（`/opt/python3.12/lib/python3.12/site-packages/mcp/__init__.py`），并非上一轮报告所写的 `mcp 2.4.1 / mcp-types 2.4.1`；旧隔离 venv 已不存在，2.4.1 行为在当前环境无法复现，相关条目按 Unverified 处理。不存在独立的 `mcp-types` 发行包，类型模型位于 `mcp.types`。
2. **协议版本：** 最新 `2025-11-25`；SDK 支持 `2024-11-05`、`2025-03-26`、`2025-06-18`、`2025-11-25`（锚点 `mcp/shared/version.py`）。
3. **正式项目全程只读未改：** 72 个基线源码文件 SHA-256 全部一致；本轮会话开始后正式项目无新增/修改文件；未启动服务、未执行数据库迁移、未联网、未安装或升级任何依赖。
4. **总体阶段判定：No-Go**（不进入 P4-C-2D 与任何真实出站能力）；协议复测材料与网关设计材料本身为 **Conditional Go**（可进入后续规划与隔离补测，不构成生产放行）。

### 1.3 最终交付摘要（对应任务书 §11）

| # | 问题 | 回答 |
|---|---|---|
| 1 | A3-05 是否真正闭环 | **部分闭环。** 行为事实已闭环（第二次 initialize 回全新结果、无报错、无缓存复用）；规范符合性未闭环（Unverified，缺规范文本对照）。原断言「返回已有 InitializeResult」不成立。 |
| 2 | A3-15 是否真正闭环 | **部分闭环（Conditional Go）。** 可达路径上协议层 `error` 与工具结果层 `CallToolResult(isError)` 的结构区分已实测；字节帧解析错误（PARSE_ERROR、非法信封拒绝）在内存传输上不可暴露，仍为 Unverified。 |
| 3 | A3-09 是否完成重新定性 | **是。** 分类为 **SDK-specific Behavior**；重复名注册/保留策略是 SDK 实现约定，不是协议强制要求；产品自研注册表规则属应用层策略。 |
| 4 | 使用的实际 SDK 版本 | `mcp 1.30.0`；`fastmcp 2.14.7`；`httpx 0.28.1`；`pydantic 2.14.4`；`anyio 4.16.0`；`starlette 0.46.2`；`uvicorn 0.40.0`；Python 3.12.11。 |
| 5 | 是否存在规范与 SDK 行为差异 | 本轮离线无法取得外部规范原文；已确认的是 **SDK 内部实现事实**（状态机、错误码常量、注册策略）；凡需规范条文才能判定的差异，标记 Unverified，未断言 SDK 存在协议缺陷。 |
| 6 | 正式 SSRF 网关是否已具备可实施设计 | **设计层面 Conditional Go：** 边界、25 项策略、DNS–Socket 一致性闭环、HTTP/2 与代理策略、审计字段与 fail-closed 设计、19 组验收矩阵已成型；运行时拦截行为全部尚未在当前环境实测。 |
| 7 | 未来网关仍有哪些未验证风险 | DNS 运行时闭环与并发、真实公网 TLS 链路、连接池并发压力、HTTP/2 多路复用、显式代理信任模型、响应处理边界复跑、审计 fail-closed 运行时行为、历史证据不可复得（详见 §12、§13）。 |
| 8 | 正式项目是否保持完全未修改 | **是。** 基线哈希 72/72 一致；无源码、配置、数据库、venv、密钥、日志改动；无服务启停；无网络连接。 |
| 9 | 当前阶段整体 Go / No-Go | **No-Go**（阶段放行）；设计材料 Conditional Go。 |
| 10 | 下一轮建议及前置条件 | 见 §15：先锁定隔离依赖并消解版本冲突 → 补规范文本对照与传输层协议测试 → 网关实现与矩阵隔离补测 → 授权/审批/审计管线 → 受控真实互通测试；每一步以前置证据为条件。 |

---

## 2. 本轮执行边界

### 2.1 正式项目保护（只读）

| 禁止项 | 本轮执行情况 |
|---|---|
| 修改正式项目源码 / P1–P4-B 已验收内容 | 未发生；基线哈希校验 72/72 一致（§2.4） |
| 修改正式数据库及 Schema、执行迁移 | 未发生；未打开正式数据库写连接；未执行 DDL/迁移 |
| 修改正式虚拟环境、安装/升级/卸载依赖 | 未发生；正式 venv `/home/user/personal-cloud/runtime/python-venv` 仅只读 `pip freeze` 比对 |
| 修改 Token、API Key、密钥或配置 | 未发生；`config/secrets/` 未读取写入、未改动 |
| 启动/重启/停止正式项目服务；修改平台 Caddy/Nginx/Supervisor 配置；开放公网访问 | 未发生；未使用 `pkill`、`killall`、`systemctl` 等进程操作 |
| 创建正式 Provider、MCP Server、Agent 配置；执行真实工具调用 | 未发生 |

### 2.2 实验隔离

- 实验目录：`/tmp/p4c-protocol-closure/`（`tests/`、`evidence/`、`logs/`、`metadata/`、`venv/`）。
- 解释器：`/tmp/p4c-protocol-closure/venv/bin/python`（`venv` 以 `--system-site-packages` 创建；**未执行任何 pip 安装、升级、卸载；未联网下载依赖**）。
- 依赖来源优先级：已存在独立实验 venv → 已缓存可校验哈希安装包 → 否则停止对应测试并标记 Unverified。本轮复用系统站点中已预装的全局包，未新增安装；正式 venv 未被触碰。
- 全部 MCP 测试运行于本地内存对象流（`mcp.shared.memory`），无 HTTP/socket/stdio 字节帧层；未连接真实第三方 MCP Server、真实 Provider、公网目标；未做公网 DNS；未启用代理；未尝试绕过网络限制。

### 2.3 证据口径

- 每个协议场景保存原始 JSON（`evidence/a3-05-*.json`、`a3-12-*.json`、`a3-15-*.json`、`a3-09-*.json`）、运行日志（`logs/`）与可复跑脚本（`tests/`）。
- 无法取得原始证据的事项标记 Unverified；未伪造测试结果、规范引用或 SDK 行为。
- 上一轮实验目录 `/tmp/p4c-stage2-acceptance/` 本轮核查确认**已不存在**；其报告正文结论仅作为历史转述引用，不计入本轮通过证据。

### 2.4 正式项目完整性校验

- 基线清单：`/home/user/.doubao/agent_mode/workspace/p4c-acceptance-baseline/file-hashes.sha256`（72 个 `apps/` 源码文件）。
- 本轮复算结果：**OK 72 / DIFF 0 / MISSING 0**。
- `find /home/user/personal-cloud -newermt '2026-12-24 22:40'` 无输出：本轮会话开始后正式项目无新增或修改文件。

---

## 3. 实际 SDK 版本及依赖核验（任务 A1）

### 3.1 运行时版本与模块路径（importlib.metadata + 实际导入路径复核）

| Distribution | metadata 版本 | 导入模块文件 |
|---|---|---|
| mcp | 1.30.0 | `/opt/python3.12/lib/python3.12/site-packages/mcp/__init__.py` |
| fastmcp | 2.14.7 | `/opt/python3.12/lib/python3.12/site-packages/fastmcp/__init__.py` |
| httpx | 0.28.1 | `/opt/python3.12/lib/python3.12/site-packages/httpx/__init__.py` |
| pydantic | 2.14.4 | `/home/user/.local/lib/python3.12/site-packages/pydantic/__init__.py` |
| pydantic-core | 2.50.5 | `/home/user/.local/lib/python3.12/site-packages/pydantic_core/__init__.py` |
| anyio | 4.16.0 | `/opt/python3.12/lib/python3.12/site-packages/anyio/__init__.py` |
| starlette | 0.46.2 | `/opt/python3.12/lib/python3.12/site-packages/starlette/__init__.py` |
| uvicorn | 0.40.0 | `/opt/python3.12/lib/python3.12/site-packages/uvicorn/__init__.py` |
| jsonschema | 4.26.0 | `/opt/python3.12/lib/python3.12/site-packages/jsonschema/__init__.py` |
| sse-starlette | 3.0.3 | `/opt/python3.12/lib/python3.12/site-packages/sse_starlette/__init__.py` |
| httpx-sse | 0.4.3 | `/opt/python3.12/lib/python3.12/site-packages/httpx_sse/__init__.py` |
| python-multipart | 0.0.20 | `/opt/python3.12/lib/python3.12/site-packages/multipart/__init__.py` |
| pyjwt | 2.15.1 | `/opt/python3.12/lib/python3.12/site-packages/jwt/__init__.py` |
| pydantic-settings | 2.10.1 | `/opt/python3.12/lib/python3.12/site-packages/pydantic_settings/__init__.py` |
| websockets | 15.0.1 | `/opt/python3.12/lib/python3.12/site-packages/websockets/__init__.py` |

- Python：3.12.11（`/tmp/p4c-protocol-closure/venv/bin/python`，Clang 20.1.4，Linux 6.6.95 x86_64）。
- **独立 `mcp-types` 发行包：不存在**；类型模型在 `mcp.types`（证据 `metadata/runtime-versions.json` 字段 `mcp_types_distribution_present=False`）。
- `mcp` Requires-Dist 共 21 条，完整清单见 `metadata/runtime-versions.json` 与 `evidence/dependency-findings.md`。

### 3.2 重复 dist-info 与遮蔽

- `pydantic`：`~/.local` 存在 `pydantic-2.14.4.dist-info`，`/opt` 另存旧版 `pydantic-2.11.7.dist-info`；运行时实际解析到 `~/.local`。
- `pydantic-core`：`~/.local` 存在 `pydantic_core-2.50.5.dist-info`，`/opt` 另存 `pydantic_core-2.33.2.dist-info`；运行时实际解析到 `~/.local`。
- 结论：运行时版本以**实际导入路径**为准；多站点 dist-info 并存属环境卫生问题，正式依赖锁定时须在干净隔离 venv 中消除。

### 3.3 与正式 venv 的版本对照（只读 `pip freeze`）

| Distribution | 隔离实验环境 | 正式 venv | 对照结论 |
|---|---|---|---|
| mcp | 1.30.0 | 未安装 | 正式 venv 无 MCP SDK |
| httpx | 0.28.1 | 未安装 | 正式 venv 无 HTTP 客户端 |
| pydantic | 2.14.4 | 2.14.4 | 一致 |
| pydantic-core | 2.50.5 | 2.50.5 | 一致 |
| anyio | 4.16.0 | 4.16.0 | 一致 |
| starlette | 0.46.2 | 1.11.2 | **版本不同** |
| uvicorn | 0.40.0 | 0.58.0 | **版本不同** |
| python-multipart | 0.0.20 | 0.0.37 | **版本不同** |
| websockets | 15.0.1 | 17.4 | **版本不同** |
| fastmcp / jsonschema / sse-starlette / httpx-sse / pyjwt / pydantic-settings | 见 §3.1 | 未安装 | 正式 venv 缺失 |

**风险提示：** 隔离环境与正式 venv 在 `starlette`、`uvicorn`、`python-multipart`、`websockets` 上版本不同；未来把 SDK 引入正式运行时前，必须在干净隔离 venv 中完成依赖树解析、冲突排查与协议矩阵回归，不能直接沿用本轮全局站点的组合。

### 3.4 上一轮版本结论的处置

- 上一轮报告记录的 `mcp 2.4.1`、`mcp-types 2.4.1`、`httpx 0.29.0` 及其隔离 venv 现已不可复得；本轮**未将其作为当前已安装事实**。旧版本上的行为结论若需沿用，必须在对应版本环境重新实测；当前报告所有实测结论仅对 `mcp 1.30.0` + 上述依赖组合负责。

**证据文件：**
- `metadata/runtime-versions.json`、`metadata/closure-venv-freeze.txt`、`metadata/formal-venv-freeze.txt`
- `evidence/dependency-findings.md`
- 脚本：`tests/a1_versions.py`

---

## 4. MCP 规范版本及依据（任务 A2）

### 4.1 取证边界

本轮禁止联网，规范依据只能来自本地已安装 SDK 源码：`mcp/types.py`、`mcp/server/session.py`、`mcp/shared/version.py`、`mcp/client/session.py`、`mcp/shared/session.py`、`mcp/server/lowlevel/server.py`、`mcp/server/fastmcp/tools/tool_manager.py`。凡需外部规范文档原文（章节号、条款措辞）才能确认的条目，标记 **Unverified**，未编造章节号或链接。

### 4.2 本地可核实的结构事实（Verified-local）

| ID | 核对项 | 源码锚点 | SDK 源码观察 | 规范状态 |
|---|---|---|---|---|
| A2-03 | 协议版本协商 | `shared/version.py:3` `SUPPORTED_PROTOCOL_VERSIONS` | 支持 `2024-11-05 / 2025-03-26 / 2025-06-18 / LATEST`；客户端拒绝不被支持的服务端版本 | Verified-local |
| A2-06 | 初始化状态机 | `server/session.py:63` `InitializationState` | `NotInitialized / Initializing / Initialized`；无状态会话除外 | Verified-local |
| A2-08 | JSON-RPC Request 结构 | `types.py:152` `JSONRPCRequest` | `jsonrpc='2.0'`、`id`、`method`、`params` | Verified-local |
| A2-09 | JSON-RPC Notification 结构 | `types.py:161` `JSONRPCNotification` | 无 `id`；`jsonrpc='2.0'`、`method`、`params` | Verified-local |
| A2-10 | JSON-RPC Response 结构 | `types.py:168` `JSONRPCResponse` | `jsonrpc`、`id`、`result` | Verified-local |
| A2-11 | JSON-RPC Error 结构 | `types.py:214` `JSONRPCError` | `error{code:int, message:str, data:Any\|None}` | Verified-local |
| A2-12 | 错误码常量 | `types.py:186` 起 | `PARSE_ERROR=-32700`、`INVALID_REQUEST=-32600`、`METHOD_NOT_FOUND=-32601`、`INVALID_PARAMS=-32602`、`INTERNAL_ERROR=-32603`；`CONNECTION_CLOSED=-32000` 属 SDK 私有区间 `[-32000,-32099]`；`URL_ELICITATION_REQUIRED=-32042` | Verified-local |

### 4.3 需规范文本确认的条目（Unverified）

| ID | 核对项 | 源码观察 | 规范状态 |
|---|---|---|---|
| A2-01 | 客户端 initialize 请求携带协议版本、能力、客户端标识 | `client/session.py:185` 构造 `InitializeRequest` | Unverified |
| A2-02 | 服务端 Initializing → 回 `InitializeResult` → Initialized | `server/session.py:179` 分支处理 `InitializeRequest` | Unverified |
| A2-04 | 初始化成功后客户端发送 `notifications/initialized` | `client/session.py:207` `InitializedNotification` | Unverified |
| A2-05 | 服务端接收通知后置 Initialized；其他通知未初始化时拒绝 | `server/session.py:199`；未初始化通知抛 `RuntimeError` | Unverified |
| A2-07 | 会话生命周期：进入上下文启动接收循环，退出取消任务组并关闭流 | `shared/session.py:221` `__aenter__` | Unverified |
| A2-13 | tools/list 处理器刷新工具缓存并回 `ListToolsResult` | `server/lowlevel/server.py:440` | Unverified |
| A2-14 | tools/call 按名称取缓存定义、校验输入、执行、归一化结果 | `server/lowlevel/server.py:527` | Unverified |
| A2-15 | 工具执行异常转为 `CallToolResult(isError=True)`（结果层，非顶层 error） | `server/lowlevel/server.py:589` `except Exception` | Unverified |
| A2-16 | 不存在工具的处理：FastMCP 抛 `ToolError`；lowlevel 缓存未命中不主动生成协议错误 | `tool_manager.py:78`；`server.py` 缓存告警 | Unverified |
| A2-17 | 模型校验失败回 `INVALID_PARAMS` | `shared/session.py:389` | Unverified |
| A2-18 | 已识别类型但无处理器回 `METHOD_NOT_FOUND -32601` | `server/lowlevel/server.py:801` | Unverified |

**结论：** SDK 内部状态机、JSON-RPC 报文结构、错误码常量、tools/list、tools/call 的源码路径均可本地复核；握手顺序强制力、重复初始化是否必须拒绝、工具重名注册是否被规范强制等规范性要求，本轮 **Unverified**。

**证据文件：** `metadata/a2-source-evidence.json`、`evidence/protocol-findings.md` §2；脚本 `tests/a2_source_audit.py`。

---

## 5. A3-05 重复初始化复测结果（任务 B）

### 5.1 测试场景与原始记录

| 场景 | 方法 | 顶层 result | 顶层 error | 错误码 | 错误消息 | 证据 |
|---|---|---|---|---|---|---|
| S1 全新会话第一次 initialize | initialize | True | False | None | — | `evidence/a3-05-1.json` |
| S2 初始化成功后的 initialized 通知 | notifications/initialized | False | False | None | — | `evidence/a3-05-2.json` |
| S3 同一会话再次发送 initialize | initialize | True | False | None | — | `evidence/a3-05-3.json` |
| S4 未完成初始化时发送受状态约束请求（tools/list） | tools/list | False | True | -32602 | Invalid request parameters | `evidence/a3-05-4.json` |
| S5 传输关闭 / 会话不存在时发送请求 | tools/list | False | False | None | 无顶层错误体（流关闭路径） | `evidence/a3-05-5.json` |
| S6 建立新会话后重新 initialize | initialize | True | False | None | — | `evidence/a3-05-6.json` |

每条记录字段：请求方法、请求 ID、Session ID 是否存在、初始化状态、传输状态、完整脱敏 JSON-RPC 响应、`has_result`、`has_error`、错误码与消息、SDK 版本、协议版本、测试时间戳。内存对象流不分配/携带 MCP Session ID，该事实在记录 `session_note` 中说明。

### 5.2 源码事实

- `ServerSession._received_request` 的 `InitializeRequest` 分支：无 `AlreadyInitialized` 状态守卫；每次构造新的 `InitializeResult` 回给客户端；不存在缓存结果对象复用。
- 非 initialize 请求在状态未达 `Initialized` 时，`_received_request` 抛 `RuntimeError("Received request before initialization was complete")`，由共享会话接收循环转换为参数类协议错误。

### 5.3 结论 (a)：原断言「第二次 initialize 应返回已有 InitializeResult」

**断言不成立（部分观测成立）。**

- 被观测到的部分：第二次 initialize **不报错**，响应携带 `result`、无顶层 `error`（S3）。
- 不被源码支持的部分：SDK **每次新建** `InitializeResult`；不存在返回「已有/缓存结果对象」的复用路径。因此「返回已有 InitializeResult」的断言主体不成立。
- 本轮判定标签：**Conditional Go**（行为事实可观测；断言语义需按上述两层拆分理解）。

### 5.4 结论 (b)：实际 SDK 行为是否符合对应规范

**Unverified。**

- 离线环境无法取得规范原文，无法确认协议是否要求拒绝重复 initialize；本轮仅记录源码与线上行为事实：`InitializeRequest` 分支无重复初始化守卫。
- **不得因原断言错误就认定 SDK 存在协议缺陷。** 规范符合性判定留待取得规范文本并对照后给出。

### 5.5 与上一轮断言的关系

上一轮「第二次 initialize 不产生新会话冲突；SDK 返回既有 InitializeResult；raw 重放不导致 5xx」的表述中，「返回既有结果对象」缺乏本轮源码支持；「第二次不报错」与「无 5xx」在内存传输观测成立。传输层（HTTP）重放行为本轮未覆盖。

**证据文件：** `evidence/a3-05-summary.json`、`evidence/a3-05-1…6.json`、`logs/a3-05.log`；脚本 `tests/a3_05_reinit.py`。

---

## 6. A3-12 复现结果（任务 B 附带）

### 6.1 历史证据可得性核查

- 上一轮实验目录 `/tmp/p4c-stage2-acceptance/`：**不存在**；原始结果 JSON、日志文件数：**0**。
- 上一轮 A3-12 的 Pass 结论无法从原始制品独立复核；本轮以当前 SDK 重新实测作为复现性证据。

### 6.2 当前 SDK 复测

| 探针 | 顶层 result | 顶层 error | 错误码 | 错误消息 | 判定 |
|---|---|---|---|---|---|
| 12a 未识别方法名 | False | True | -32602 | Invalid request parameters | Pass |
| 12b 已识别类型但无注册处理器 | False | True | -32601 | Method not found | Pass |

**总体状态：Pass。** 两类探针均返回顶层 JSON-RPC 协议错误，不产生 `CallToolResult`。

### 6.3 错误码分布说明（与上一轮描述的差异）

- 未识别方法名：在共享接收循环的 `ClientRequest` union 校验阶段失败，本轮观测到 `-32602`（参数/结构校验），而非 `-32601`。
- 已识别但无处理器的请求类型：到达 lowlevel Server 处理器查找，回 `METHOD_NOT_FOUND -32601`。
- 上一轮记录的「未知 capability/方法返回协议错误」在结构层面得到复现；精确错误码按失败类别有所不同，实施适配时应以顶层 `error` 存在与否作为协议层判定依据，而非固定期望单一错误码。

**证据文件：** `evidence/a3-12-summary.json`、`evidence/a3-12-a.json`、`evidence/a3-12-b.json`、`logs/a3-12.log`；脚本 `tests/a3_12_unknown_method.py`。

---

## 7. A3-15 错误通道复测结果（任务 C）

### 7.1 场景记录

| 场景 | 错误层级 | 顶层 result | 顶层 error | CallToolResult | content | isError | JSON-RPC 错误码 | SDK 转换异常 | 证据 |
|---|---|---|---|---|---|---|---|---|---|
| S1 已注册工具正常执行 | 工具结果层 | True | False | True | True | False | None | False | `a3-15-1.json` |
| S2 已注册工具内部抛异常 | 工具结果层 | True | False | True | True | True | None | True | `a3-15-2.json` |
| S3 调用不存在的工具 | 工具结果层 | True | False | True | True | True | None | True | `a3-15-3.json` |
| S4 未知 JSON-RPC 方法 | 会话协议层 | False | True | False | 无 | 无 | -32602 | False | `a3-15-4.json` |
| S5 非法 JSON-RPC 请求对象 | 传输/帧层 | False | False | — | — | — | 未发射（Unverified） | — | `a3-15-5.json` |
| S6 JSON 格式错误文本 | 传输字节解析层 | False | False | — | — | — | 未发射（Unverified） | — | `a3-15-6.json` |
| S7 参数不符合方法要求 | 会话协议层 | False | True | False | 无 | 无 | -32602 | False | `a3-15-7.json` |

### 7.2 核心判定规则落实

**工具执行结果层：**
- 工具内部异常（S2）、FastMCP 下不存在的工具（S3，`ToolError("Unknown tool: name")`）均以 `CallToolResult` 返回，携带 `content` 与 `isError=True`；顶层报文承载 `result`，不承载 `error`。

**JSON-RPC 协议层：**
- 未知方法（S4）、非法参数（S7）在会话/union 校验阶段失败，返回顶层 `JSONRPCError`（标准 JSON-RPC 错误码）；响应中不存在 `CallToolResult`、`content`、`isError`。

**三条禁止性规则：**
1. **不得将 `isError` 单独作为区分协议错误与工具错误的依据：** S2 与 S3 都是结果层 `isError=True`；协议层失败根本没有 `result` 对象。
2. **不得将 HTTP 200 直接认定为调用成功：** JSON-RPC 语义下协议层错误可仍以 200 级 HTTP 状态在响应体内返回；本轮无 HTTP 层，该条为结构性备注，未在真实 HTTP 传输观测。
3. **不得将工具执行异常与协议错误混为一类：** 两层在报文结构、错误码来源、后续处理路径上均不同。

### 7.3 分项回答

1. **原报告测试标准是否合理：** 意图合理（区分协议错误与工具结果错误）；标准本身需修正：必须检查顶层 `result/error` 存在性，不能依赖 `isError`，不能把 HTTP 200 等同成功。
2. **SDK 能否在结构层面区分两类错误：** 可以。协议失败产生顶层 `JSONRPCError`；工具失败产生 `result` 内的 `CallToolResult(isError)`；该拆分在观测响应中可见。
3. **协议层条目：** S4 未知方法（观测 `-32602`）；S7 参数非法（观测 `-32602`）；S5 非法信封帧层拒绝（Unverified）；S6 畸形 JSON / `PARSE_ERROR -32700`（Unverified）。
4. **工具结果层条目：** S2 工具内部异常 → `CallToolResult(isError)`；S3 不存在工具（FastMCP `ToolError`）→ `CallToolResult(isError)`。
5. **SDK 版本 / 传输方式差异：** 错误码映射按失败类别分化：未识别方法名走 union 校验（`-32602`），已识别无处理器走 `-32601`；传输方式决定帧/字节错误能否在会话处理之前被发射。本轮结论仅覆盖 `mcp 1.30.0` 内存对象流。

### 7.4 场景 S5 / S6 为何 Unverified

- 内存对象流直接传递已解析模型，前置不存在字节 JSON 解码器与信封校验器；`-32700 PARSE_ERROR` 常量存在于 `mcp.types`，但其发射路径本轮未实测。
- 若未来启用 stdio / Streamable HTTP 传输，必须在对应传输层补测：畸形 JSON、非法信封（缺 `jsonrpc`、非对象、缺 `method`、`id` 类型错误等）的拒绝路径与错误码。

**A3-15 总体状态：Conditional Go**——可达路径结构区分已实测；字节帧解析类场景 Unverified。

**证据文件：** `evidence/a3-15-summary.json`、`evidence/a3-15-1…7.json`、`logs/a3-15.log`；脚本 `tests/a3_15_error_channels.py`。

---

## 8. A3-09 重复注册行为定性（任务 D）

### 8.1 两条注册路径实测

| 路径 | 重复时是否抛异常 | 清单条目数 | 保留方 | 第二次是否覆盖第一次 | 机制 |
|---|---|---|---|---|---|
| FastMCP `ToolManager`（告警开启） | False | 1 | 第一次定义 | False | 静默忽略第二次定义；保留已有工具；启用时发出告警 |
| FastMCP `ToolManager`（告警关闭） | False | 1 | 第一次定义 | False | 同上；不发日志告警 |
| lowlevel `Server` | False | 1 | 第二次定义 | True | last-wins：第二个装饰器覆盖单一请求处理器槽；工具缓存 dict 按键名覆盖早先 Tool 条目 |

实测细节：FastMCP 告警开启时记录 `WARNING: Tool already exists: dup`；清单 `listed_tool_names=["dup"]`，调用结果为 `first-implementation`。lowlevel 路径缓存最终为 `second-definition`，调用结果为 `second-handler`；`request_handlers[CallToolRequest]` 与 `request_handlers[ListToolsRequest]` 为单槽位，后注册装饰器胜出。

### 8.2 四选一分类

- **分类结论：SDK-specific Behavior**
- 运行时观测状态：**Pass**（两条路径行为本地复现成功）；协议符合性门禁：**No-Go**（不得将该 SDK 策略作为协议必过项）。
- **排除 Protocol Requirement：** 本地源码锚点未显示协议强制规定同名工具必须拒绝或必须保留；外部规范条文本轮未对照。
- **排除 Application-level Policy：** 观测到的 SDK 默认行为本身是 SDK 约定；产品自研注册表的规则才属应用层策略。
- **排除 Unverified：** 运行时行为已本地执行；仅「重名规则是否被规范强制」这一外部规范状态仍为 Unverified。

### 8.3 协议规范与 SDK 实现的边界

MCP 线路格式定义工具名称与清单内容；重复名注册的保留/覆盖策略不属于本轮在源码中观察到的协议强制项。FastMCP first-wins 与 lowlevel last-wins 是两种不同的 SDK 实现约定。**结论：重复工具名的注册/保留策略是 SDK 实现约定，不得继续作为 MCP 协议符合性测试的必过项目。**

### 8.4 未来 Personal Cloud 自研工具注册表设计约束（仅设计，不含正式代码）

1. **默认拒绝重名：** 注册阶段拒绝同名工具，而非静默覆盖或静默忽略。
2. **显式替换：** 同名定义切换必须经过显式注销或显式 `replace(version)` 操作；禁止第二个装饰器/注册静默遮蔽第一个。
3. **显式版本与稳定标识：** 携带独立于显示名称的工具版本与稳定 ID；允许别名，规范 ID 不可变。
4. **注册审计：** 每次注册、替换、移除均记录审计条目（主体、对象、时间、旧定义哈希、新定义哈希）。
5. **拒绝不一致定义：** 同名的输入 Schema、输出 Schema、描述不一致时，不得通过覆盖调和。
6. **命名空间隔离：** 按 Provider / Agent 划分命名空间前缀；清单解析与调用解析必须命中同一注册表条目。
7. **单一事实来源：** 面向协议的 tools/list 清单与内部注册表保持同源，防止 tools/list 与 tools/call 结果发散。

**证据文件：** `evidence/a3-09-summary.json`、`evidence/a3-09-fastmcp.json`、`evidence/a3-09-lowlevel.json`、`logs/a3-09.log`；脚本 `tests/a3_09_duplicate_registration.py`。

---

## 9. 2B SSRF 正式网关架构审查（任务 E1–E5）

### 9.1 现状确认（源码只读核查）

**正式项目目前不存在正式 SSRF 出站网关实现。**

- `apps/ai-center/app/`、`apps/api/app/`、`apps/mcp/`（空目录）、`apps/agent/`（空目录）中没有出站 HTTP 客户端封装、URL 安全网关、DNS 解析模块、IP 分类模块、代理设置或统一出站网关；无 `requests / httpx / aiohttp / urllib3 / socket / ssl / getaddrinfo` 出站导入；正式 venv 未安装 HTTP 客户端。
- 唯一 URL 校验：`apps/ai-center/app/services/_common.py:10–31` `validate_base_url`：仅检查 scheme ∈ {http, https}、主机非空、netloc 不含 `@`；不解析 DNS、不校验 IP 类别、不处理重定向、不校验 TLS 主机名、不限制响应大小；函数本身不发起网络请求。
- 出站能力开关当前全部关闭（`apps/ai-center/app/config.py:49–53`：`real_model_calls` / `external_provider_connection` / `mcp_tools` / `web_fetch` = False）。
- Provider 服务（`services/providers.py`）仅保存元数据；不持久化明文或加密凭证；`credential_status` 只表达配置状态，不代表已验证连接。

### 9.2 网关边界（E1）

未来网关统一纳管：Provider API 请求、Remote MCP 请求、Web Fetch 请求、其他受控外部 HTTP/HTTPS 请求。各业务模块不得各自实现不一致的 URL 校验逻辑。逻辑分层：

```
L1 策略校验（scheme / userinfo / 域名规范化 / 域名白名单 / 端口白名单）
L2 DNS 解析与全量 IP 分类（A/AAAA 全部记录校验；危险段拒绝；多地址策略）
L3 固定已验证 IP 连接（建连过程不再二次解析；Host 保留原始域名）
L4 TLS 包装（SNI=原始域名；证书链与主机名校验；禁止生产关闭校验开关）
L5 peer 核验（getpeername 实际对端 IP 与已验证 IP 规范化比对；不一致即关闭）
L6 响应处理（分块/解压后字节计数；Content-Type 白名单；体积上限；非法头拒绝）
L7 编排与审计（逐跳重定向复验；trace 记录；凭据排除；fail-closed）
```

### 9.3 URL 与目标地址策略（E2，25 项）

25 项策略明细表（scheme 限制、userinfo、主机名规范化、IPv4/IPv6 分类、IPv4-mapped IPv6、loopback/private/link-local/保留地址拒绝、DNS 结果检查、多地址解析、重绑定、DNS 缓存与 TTL、解析–连接一致性、Redirect 逐跳复验、TLS 校验、Socket 对端校验、连接/读取超时、响应体限制、解压后限制、Content-Type、并发限制、速率限制、代理环境变量）逐项含：风险、推荐策略、实施位置、测试方法、验收标准、当前实现状态。完整表见 `evidence/ssrf-gateway-review.md` §E2.1（#1–#25）。

**当前实现状态口径：** 正式项目 = 未实现；实验 mock 相关结论仅为历史报告转述（原始证据已不可得）；本轮未复跑的运行时行为 = Unverified。

### 9.4 DNS 与 Socket 一致性设计（E3）

闭环要点（不以「使用 ipaddress 检查」代替论证）：

- **解析结果验证：** 域名解析后对全部 A/AAAA 记录执行类别校验；任一记录命中危险段即拒绝；不允许只校验主机名字符串。
- **解析后地址变化（重绑定）：** 校验通过到建连之间存在 TOCTOU 窗口；防护方式为连接固定使用已验证 IP，建连阶段不再二次解析；再次解析出现危险 IP 时拒绝本次连接并记录不一致事件。
- **实际连接使用已验证地址：** 连接层以 L2 选定的 `verified_ip` 为目标，不复用后续解析结果。
- **对端核验：** `getpeername()` 读取实际对端，规范化后与 `verified_ip` 比对；不一致立即关闭。
- **Host 与 SNI：** Host 头与 TLS SNI 绑定原始目标域名；证书主机名校验针对原始域名，不使用 IP 字面量替换。
- **Redirect：** 每跳重新执行 scheme/白名单/端口/IP/DNS/TLS 校验；旧连接与旧放行结论不沿用；跳数上限与循环检测。
- **DNS 超时、并发与缓存：** 生产解析器须有超时、并发上限、失败回退、短 TTL 缓存与记录变更主动失效；缓存不得永久豁免 IP 类别检查。

### 9.5 HTTP/2、代理与连接池（E4）

| 项 | 本轮状态 | 说明 |
|---|---|---|
| MVP HTTP/1.1 直连 | Conditional Go（设计层面） | 设计方向明确；连接行为、超时与 peer 闭环须隔离实测后才能转 Pass |
| HTTP/2 启用 | **No-Go（当前阶段）** | ALPN h2 协商、多路复用并发、帧体积、流取消与流级响应限制均未测试；补测通过前保持禁用 |
| MVP 无代理直连 | Conditional Go（设计层面） | 环境隔离设计明确；运行时不读取代理变量的行为须隔离实测确认 |
| 显式代理 | **No-Go（当前阶段）** | 代理受控登记、目标白名单二次校验、直连/代理路径审计未实现且未测试 |
| 连接池复用 | Unverified | 历史 2B B1 为单请求顺序证据；生产并发池化压力未压测；MVP 默认无池化 |

前置条件（未来启用 HTTP/2 或代理时必须满足）：
- HTTP/2：完成 h2 传输、并发流配额、帧体积与流级响应限制、流取消隔离专项测试；连接身份纳入安全键；不与连接池复杂度同时引入。
- 代理：代理地址纳入受控登记配置；目标白名单与代理访问策略分别校验；直连/代理路径写入审计；未经评审不得接入第三方代理。

### 9.6 审计字段与凭据保护（E5）

**必须记录：** 请求发起模块、目标主机名、解析后目标 IP、实际连接对端 IP、目标端口、TLS 验证结果、Redirect 次数、响应字节数、请求耗时、最终状态。

**禁止记录：** API Key、Bearer Token、`Authorization` 头、Cookie、Session 凭据、连接串密码、完整敏感请求体（含工具参数中的密钥/令牌/私钥片段）、可复用 Session/登录态凭据、上游返回的敏感凭据副本；审计仅保存参数哈希与脱敏摘要。

**审计失败处理（fail-closed）：**
1. 审计/意图记录未持久化前不得发起外部调用；审计基础设施不可用时拒绝执行。
2. 结果或审计在记录前丢失、连接中断、进程退出、响应未完整接收、超时无法区分「未执行」与「已执行但响应丢失」时，状态记 `outcome_uncertain`；不得标记为干净成功。
3. `outcome_uncertain` 禁止盲目重放；对账只查询与记录，不自动重放写操作；重试须由人工或新的受控调用走完整授权/审批/网关校验；审计条目以调用主键 + 动作类型幂等去重。
4. 审计库锁超时、磁盘满、库损坏、进程退出分别对应既有补充报告策略；主审计库不可用时事件先写入受保护本地错误日志（同样执行排除规则）并上报告警。
5. 当前 MVP 审计为应用层追加式追溯记录；同一信任域内不承诺防篡改；未来不可抵赖要求须引入独立可信存储并单独评审。

**既有脱敏缺口（源码确认）：** `masking.py:62–72` `redact_mapping` 不遍历 list；嵌套数组中的敏感键可能进入审计摘要；出站请求头/请求体脱敏管线尚不存在。未来网关审计应复用并扩展同一脱敏管线，不得另写一套宽松规则。

**证据文件：** `evidence/ssrf-gateway-review.md`（E1–E5 完整审查）。

---

## 10. 正式网关安全验收矩阵（任务 E6）

矩阵交付：`evidence/acceptance-matrix.md`，共 19 组（M-01 … M-19）、76 条用例，每条含测试编号、预期、测试方式、通过标准、本轮状态。

### 10.1 覆盖分组

| 分组 | 主题 | 分组 | 主题 |
|---|---|---|---|
| M-01 | URL 分类（结构化策略） | M-11 | 响应体与解压后大小限制 |
| M-02 | IPv4 分类 | M-12 | 连接池隔离（如启用池化；MVP 默认无池化） |
| M-03 | IPv6 分类 | M-13 | 并发连接与速率限制 |
| M-04 | IPv4-mapped IPv6 | M-14 | 超时取消 |
| M-05 | DNS 重绑定（Rebinding） | M-15 | HTTP/2 |
| M-06 | 多地址解析 | M-16 | 代理 |
| M-07 | DNS 超时与缓存一致性 | M-17 | 审计失败与凭据保护 |
| M-08 | Redirect 逐跳复验 | M-18 | 配置冲突 |
| M-09 | TLS 证书与主机名验证 | M-19 | 测试模式与生产模式隔离 |
| M-10 | Socket 对端验证 | | |

### 10.2 本轮状态口径

- **Pass：0**（本轮未执行运行时测试，不授予任何条目 Pass）；**Fail：0**（未观察到运行时失败）。
- 绝大多数实测条目为 **Unverified**；静态设计可判定条目标记 **Conditional Go**；HTTP/2 与代理启用前置条目为 **No-Go（当前阶段）**。
- 历史 2B 报告记录的 49 通过 / 0 失败 / 2 未验证（共 51）及预检 27 项，原始 JSON/日志已不可复得，仅作历史转述，不计入本轮通过。
- 正式实施前须在隔离环境按矩阵 §1.3 前置要求补测；生产模式必须关闭回环测试豁免。

---

## 11. 后续阶段依赖关系与实施顺序（任务 F）

### 11.1 九个判定问题

| # | 问题 | 判定 | 依据与前置条件 |
|---|---|---|---|
| 1 | MCP SDK 是否可以确定为正式候选依赖 | **尚不能定型（Conditional）** | 当前证据仅覆盖 `mcp 1.30.0` 内存传输；规范符合性 Unverified；与正式 venv 存在 starlette/uvicorn/multipart/websockets 版本差异；需干净隔离 venv 锁定版本、消解冲突、完成规范对照与传输层回归后，再做选型定型 |
| 2 | 是否需要进一步真实第三方 MCP 互操作测试 | **需要，且为接入前必需条件** | 当前无任何跨实现互通证据；接入具体目标 Server 前必须在隔离环境对该 Server 复跑握手、会话、错误通道、超时与重连矩阵 |
| 3 | 是否需要先完成正式 SSRF 网关实现 | **是。** 网关是任何出站能力（Provider API、Remote MCP、Web Fetch）的前置条件 | 出站请求必须经统一网关；网关矩阵补测通过前，不得开启真实出站连接 |
| 4 | Provider API Key 加密存储是否依赖网关 | **存储设计可先行；凭证的实际注入与使用依赖网关、授权与审计就绪** | 凭证存储与网络网关是两条工作流；但明文/加密凭证在审计管线、授权校验与网关出站保护完成前不得进入可调用状态；禁止把密钥写入工具上下文、日志、审计摘要或返回体 |
| 5 | MCP Server 配置管理是否依赖网关 | **配置 Schema 与注册表设计可先行；运行时连接依赖网关** | Server 登记（元数据、白名单、Schema 快照与哈希、版本绑定）可在本地设计；实际连接远程 Server 必须走网关 |
| 6 | 工具授权是否必须在工具调用之前完成 | **是，强制前置** | 授权、审批、Schema 校验、限流在网关发起调用之前完成；MCP Server 自身认证不替代网关授权 |
| 7 | Agent 是否必须通过统一工具网关执行 | **是** | Agent 不得绕过网关直连 Provider 或 MCP Server；所有工具调用经统一网关，复用同一安全策略、审计与限流 |
| 8 | 审批记录与工具调用记录是否需要原子关联 | **是** | 审批请求与调用记录通过不可变外键关联；审批在调用前一次性原子消费；参数快照、Schema 哈希与审批指纹绑定；审批记录与调用记录在同一事务边界内建立关联，避免重复提交与重放 |
| 9 | 正式数据库 v2 迁移应在什么条件下进行 | **后置条件最多：** 网关实现与矩阵补测通过；授权/审批/审计 fail-closed 管线就绪；SDK 选型与互通证据闭环；备份恢复与回滚演练通过；回归测试全绿；迁移守卫与版本号校验就位；经人工审查明确授权后执行 | 迁移不得为赶进度提前；迁移提交后问题恢复以预迁移快照备份为准，不依赖事务自动降级 |

### 11.2 阶段顺序（依赖图）

```
Stage 0（本轮已完成）
  ├─ 协议行为本地取证（A3-05 / A3-12 / A3-15 / A3-09）
  ├─ SDK 版本与依赖核验；规范锚点本地归档
  └─ SSRF 网关设计审查 + 验收矩阵（设计材料，运行时未验证）

Stage 1 依赖与协议基线（前置：干净隔离 venv；不得联网安装未记录依赖）
  ├─ 锁定 SDK / HTTP 客户端版本与 wheel 哈希；消解与正式 venv 的版本冲突
  ├─ 取得 MCP 规范文本，对照握手、重复初始化、错误通道、工具注册策略补规范符合性判定
  ├─ 补传输层测试：stdio / Streamable HTTP 帧解析、PARSE_ERROR、非法信封、HTTP 状态–错误体映射
  └─ 交付：依赖锁文件、SBOM、协议符合性对照报告、传输层回归证据

Stage 2 统一出站网关实现与隔离补测（前置：Stage 1 基线冻结）
  ├─ 策略层 / 解析分类 / 固定 IP 连接 / TLS / peer 核验 / 响应限制 / 审计 trace 实现
  ├─ 按 acceptance-matrix M-01…M-19 逐项隔离补测；HTTP/2、代理保持禁用
  ├─ DNS 解析器受控实现（超时、并发、短 TTL、主动失效）；连接池隔离压测（如启用池化）
  └─ 交付：网关实现 + 矩阵通过证据 + 审计 fail-closed 运行时验证

Stage 3 授权、审批与审计管线（可与 Stage 2 并行设计；运行时串联在网关之后）
  ├─ 工具注册表（§8.4 约束）、Schema 快照与哈希、版本绑定
  ├─ 审批指纹、不可变参数快照、一次性原子消费、重复提交/重放防护
  ├─ 审计追加写入、递归脱敏、outcome_uncertain 状态机、对账幂等补写
  └─ 交付：授权/审批/审计模块测试证据

Stage 4 受控互通与凭证接入（前置：Stage 2 矩阵通过 + Stage 3 管线就绪）
  ├─ 具体目标 MCP Server 隔离互通测试；Provider 元数据与凭证按批准方案加密存储
  ├─ 凭证注入走网关；不落日志/上下文/返回体；出站 trace 完整记录
  └─ 交付：互通测试报告、凭证存储与注入审计证据

Stage 5 Agent 工作流与数据库 v2 迁移（最后阶段）
  ├─ Agent 工具调用全部经网关；审批与调用记录原子关联
  ├─ 正式 DB v2 迁移：预迁移备份、迁移守卫、回滚演练、回归全绿、人工授权后执行
  └─ 生产开放前复跑依赖漏洞扫描、哈希校验与专项安全回归
```

### 11.3 跨阶段风险依赖

- **安全前置不可跳过：** 网关（Stage 2）未通过矩阵前，Stage 4 任何真实出站不得开启；授权/审批（Stage 3）未就绪前，工具调用不得放行。
- **证据缺口不得用设计文档替代：** 运行时拦截行为、并发、真实 TLS、传输层错误路径均须隔离实测证据。
- **版本纪律：** SDK 与 HTTP 客户端锁定精确版本；升级走隔离 venv → 协议矩阵回归 → 评审流程；禁止 floating latest。

---

## 12. 未验证事项清单

| # | 未验证事项 | 原因 | 适用范围 / 解除条件 |
|---|---|---|---|
| U1 | 外部 MCP 规范原文对照（握手顺序、重复初始化强制性、工具重名注册规范要求） | 本轮离线禁止联网；未引用章节号/链接 | 取得规范文本后逐项对照 A2 表与 A3-05(b)、A3-09 规范状态 |
| U2 | A3-05 结论 (b)：SDK 重复初始化处理是否符合规范 | 仅有源码与内存传输行为事实，缺规范文本 | 同 U1 |
| U3 | `-32700 PARSE_ERROR` 发射路径 | 内存对象流传递已解析模型，无字节 JSON 解码器 | stdio / HTTP 传输测试中补测畸形 JSON 拒绝路径 |
| U4 | 非法 JSON-RPC 信封帧层拒绝（S5） | 内存流无前置帧解析器；可达的会话级参数非法已由 S4/S7（-32602）覆盖 | 传输层补测：缺 `jsonrpc`、非对象、缺 `method`、`id` 类型错误等 |
| U5 | HTTP 状态码与 JSON-RPC 错误体映射 | 本轮无 HTTP 层；「HTTP 200 ≠ 成功」为结构性备注 | 真实 HTTP 传输观测协议错误响应的状态码与响应体 |
| U6 | 上一轮 A3-12 原始 JSON / 日志复核 | `/tmp/p4c-stage2-acceptance/` 已不存在 | 历史 Pass 仅能作为转述；当前结论为本轮 1.30.0 重测 |
| U7 | 历史 SDK 版本（报告所写 mcp 2.4.1 / mcp-types 2.4.1）行为 | 旧隔离 venv 已不存在，当前 1.30.0 无法复现 | 若选型回到 2.4.x，须在对应版本环境重新实测 |
| U8 | 生产异步 DNS 解析器：超时、并发上限、失败回退、短 TTL 缓存与主动失效 | 本轮未实现生产解析器；历史 MockResolver 证据不可复得 | Stage 2 受控解析器实现后补测；重绑定固定 IP 建连与 peer 一致性需链路级复测 |
| U9 | 真实公网目标 TLS 链路：证书链、主机名、证书轮换、OCSP/CRL | 隔离红线禁止真实互联网访问；历史 2B 仅本地回环模拟 TLS | 预发环境对登记目标完成链路验证后再开放出站 |
| U10 | 连接池并发压力：生命周期、超时回收、异常连接剔除 | 历史 B1 为单请求顺序证据；原始证据已不可得 | 启用池化前并发负载复跑 M-12 矩阵 |
| U11 | HTTP/2 协商、多路复用并发、帧体积、流取消与流级限制 | h2 未测试；MVP 连接层仅 HTTP/1.1 | M-15 专项测试通过前保持禁用 |
| U12 | 显式代理信任模型：受控登记、目标二次校验、路径审计 | 未实现、未测试；MVP 直连且不读取代理变量 | M-16 专项测试与评审通过前不得启用代理 |
| U13 | 响应处理边界复跑：解压后限制、压缩炸弹、分块重组、Content-Type 白名单、非法头、空响应 | 本轮未复跑；历史 2B B4 组证据不可复得 | Stage 2 按 M-11 补测 |
| U14 | 审计 fail-closed 运行时行为、`outcome_uncertain` 识别、禁止盲目重试、对账幂等补写 | 设计已定稿；运行时未实现未测试 | Stage 3 审计管线实现后补测；含审计库不可用时拒绝执行的验证 |
| U15 | 真实第三方 MCP Server 跨实现互通、跨 SDK 版本互通 | 本轮无外部 Server；无旧版 SDK 并行安装 | Stage 4 对具体目标 Server 复跑完整协议矩阵 |
| U16 | 生产网络负载下的超时、重连、限流、大响应体与分页行为 | 隔离环境无真实 RTT 与负载 | 预发环境压测；阈值按实测校准 |
| U17 | wheel 数字签名 / Sigstore 链核验、OSV 公告在发布窗口复跑 | 本轮未执行供应链签名核验 | 正式发布流水线增加哈希/签名校验与发布窗口漏洞扫描 |

---

## 13. 风险清单

| # | 风险 | 等级 | 说明 | 缓解 / 前置条件 |
|---|---|---|---|---|
| R1 | 规范符合性证据不足，SDK 选型被过早冻结 | 中 | 当前协议判定基于源码事实，规范条文对照 Unverified；内存传输未覆盖帧层错误 | Stage 1 补规范文本对照与传输层测试后再定型；不把 1.30.0 观测直接外推为协议合规结论 |
| R2 | 依赖版本冲突引入正式运行时回归 | 中 | 隔离环境与正式 venv 在 starlette、uvicorn、python-multipart、websockets 上版本不同；pydantic 存在双 dist-info | 干净隔离 venv 解析完整依赖树；冲突排查通过后再锁定；正式引入前复跑协议矩阵 |
| R3 | 出站绕过统一网关（各模块自行校验/自行连接） | 高 | 若业务模块各自实现 URL 校验，策略不一致会形成旁路 | 网关作为唯一出站控制点；代码审查禁止业务层直连 HTTP 客户端；连接层安全键与 trace 强制对齐 |
| R4 | DNS 重绑定 / 解析–连接 TOCTOU | 高 | 校验后域名切换到内网 IP；二次解析漂移 | 固定已验证 IP 建连；全量 A/AAAA 分类；peer 核验；解析不一致事件拒绝并记录（E3） |
| R5 | Redirect 重新引入未验证目标 | 高 | 跨主机/跨端口跳转沿用前一跳放行结论 | 逐跳完整复验；跳数上限；循环检测；不复用前一跳连接 |
| R6 | HTTP/2 或代理在未测试情况下启用，放大隔离缺口 | 中-高 | 多路复用流隔离、代理目标二次校验均未验证 | 保持禁用至专项测试通过；不得与连接池复杂度同时引入 |
| R7 | 压缩炸弹 / 伪造 Content-Length / 超大响应耗尽资源 | 中 | 体积限制若作用于压缩前或声明长度可被绕过 | 限制作用于解压后实际字节；分块重组按实际计数；压缩体积 sanity 双重拦截（M-11） |
| R8 | 敏感凭证进入审计日志或工具上下文 | 高 | 工具参数、响应头、错误摘要可能携带密钥；现有脱敏不遍历 list | 落库前结构化剥离 + 正则兜底；递归补齐 list 脱敏；禁止记录 Authorization/Bearer/Session；参数哈希替代明文 |
| R9 | 审计不可用时静默放行出站 | 高 | 审计写入失败若不阻断，失控调用不留痕迹 | fail-closed：意图记录持久化前不发起调用；`outcome_uncertain` 状态机；禁止盲目重放；对账幂等补写 |
| R10 | 工具结果被当作授权依据或指令（提示注入传导） | 高 | 上游返回内容不可信，不得进入授权/审批状态判断 | 输出不可信边界；结果不参与权限决策；脱敏与体积限制前置；网关侧分类错误摘要 |
| R11 | 重复工具名静默覆盖导致调用到错误定义 | 中 | SDK 两条路径策略不同（first-wins / last-wins）；低层级覆盖不可见 | 自研注册表默认拒绝重名；显式版本与稳定 ID；注册/替换/移除审计；Schema 不一致拒绝覆盖（§8.4） |
| R12 | 历史实验证据丢失导致结论无法复核 | 中 | `/tmp/p4c-stage2-acceptance/` 已清空；前轮 2B/2A 原始 JSON 与日志不可得 | 后续阶段证据随产物归档；报告引用历史结论时标注转述口径；关键基线哈希纳入版本管理 |
| R13 | 供应链：未验签 wheel、未复跑漏洞扫描 | 中 | 本轮未做签名链核验；OSV 快照仅对特定时点负责 | 锁文件哈希 + 官方来源；发布窗口复跑 OSV；流水线补签名/SBOM 归档 |
| R14 | 会话/凭证状态被静默复用 | 中 | 旧会话过期后重放；MCP 会话标识不承载授权决策 | 授权由网关后端独立完成；会话过期/重启后重新初始化；凭证一次性引用化管理 |

---

## 14. 最终 Go / No-Go 判定

### 14.1 分项判定

| 范围 | 判定 | 说明 |
|---|---|---|
| A3-05 重复初始化（行为事实） | Conditional Go | 第二次 initialize 不报错、回全新结果、无缓存复用已观测；原断言「返回已有结果」不成立 |
| A3-05 规范符合性 | Unverified | 缺规范文本；未判定 SDK 缺陷 |
| A3-12 未知方法协议错误 | Pass | 当前 SDK 重测：顶层协议错误结构成立；历史制品不可复核 |
| A3-15 错误通道结构区分 | Conditional Go | 可达路径区分已实测；帧解析类场景 Unverified |
| A3-09 重复注册定性 | SDK-specific Behavior（运行时 Pass；协议门禁 No-Go） | 不纳入协议符合性必过项；注册表规则属应用层策略 |
| 依赖与 SDK 候选定型 | Conditional Go（不具备定型条件） | 版本冲突、规范对照、传输层证据补齐前不得锁定为正式候选 |
| SSRF 网关设计材料（E1–E5） | Conditional Go（设计层面） | 分层、策略、一致性闭环、审计设计完整；运行时拦截全部未验证 |
| SSRF 网关运行时防护 | Unverified | 矩阵实测条目本轮未执行；历史证据不可复得 |
| HTTP/2 | No-Go（当前阶段） | 专项测试通过前禁用 |
| 显式代理 | No-Go（当前阶段） | 信任模型与审计路径未实现未测试 |
| 正式项目只读完整性 | Pass | 基线哈希 72/72 一致；无文件改动；无服务启停；无网络连接 |

### 14.2 总体阶段判定：**No-Go**

**不授权进入 P4-C-2D，不授权正式网关代码开发、正式凭证存储、真实 Provider/MCP 出站连接、Agent 工作流、审批机制正式实现、正式数据库 v2 迁移、正式服务启动与公网发布。**

理由：
1. 协议层证据覆盖内存传输；规范条文对照、帧解析错误路径、HTTP 错误体映射、跨实现互通仍为 Unverified；SDK 尚不能定型为正式候选依赖。
2. SSRF 网关目前只有设计材料；DNS 运行时闭环、真实 TLS、并发池化、HTTP/2、代理、响应边界与审计 fail-closed 均未取得运行时证据。
3. 历史 2B/2A 原始实验证据已不可复得，既往通过结论不能作为本轮运行时安全依据。

**Conditional Go 仅适用于设计与隔离补测工作本身**：可按 §11.2 阶段顺序推进依赖基线、网关实现、授权审批审计管线的设计与隔离环境补测；任一阶段前置证据未闭环，对应后续能力维持 No-Go。

### 14.3 不得使用的表述

本轮判定不代表 Production Ready、Production Approved 或已达到生产安全标准；Conditional Go 不构成生产放行。

---

## 15. 下一轮建议及前置条件

### 15.1 建议的下一轮工作顺序

1. **依赖基线冻结（Stage 1 前置）**
   - 建立干净隔离 venv；精确锁定 SDK、HTTP 客户端及全部传递依赖版本与 wheel SHA-256；消解与正式 venv 的 starlette/uvicorn/multipart/websockets 版本差异；输出锁文件、SBOM、冲突对照报告。
   - 前置条件：离线可获得已缓存且哈希可校验的安装包；否则对应依赖条目保持 Unverified，不得联网擅自安装。

2. **规范对照与传输层协议补测（Stage 1）**
   - 在允许的受控评审环境取得 MCP 规范文本，对照 §4.2/§4.3 条目补齐规范符合性判定；补 stdio / Streamable HTTP 帧层测试：PARSE_ERROR、非法信封、未知方法、参数非法、HTTP 状态–错误体映射。
   - 前置条件：隔离测试拓扑；不连接真实第三方 Server；测试数据全部虚构。

3. **统一出站网关实现与矩阵补测（Stage 2）**
   - 按 `evidence/acceptance-matrix.md` M-01…M-19 逐项实现并补测；DNS 解析器受控实现；MVP 保持无池化、HTTP/1.1、无代理直连；回环豁免仅允许测试模式，生产模式关闭。
   - 前置条件：Stage 1 依赖基线冻结；矩阵每条用例预期、测试方式、通过标准可执行；审计 trace 与凭据排除规则同步落地。

4. **授权、审批与审计管线（Stage 3，可与 Stage 2 并行设计）**
   - 工具注册表按 §8.4 约束实现；审批指纹与不可变参数快照；一次性原子消费；审计追加写入、递归脱敏、`outcome_uncertain` 状态机与对账幂等补写。
   - 前置条件：网关出站接口边界明确（解析器可替换；安全目标含 host/verified_ip/port/SNI/TLS 身份）。

5. **受控互通与凭证接入（Stage 4）**
   - 对具体目标 MCP Server 在隔离环境复跑完整协议矩阵；Provider 凭证按批准方案加密存储，经网关注入；审计记录完整 trace，不含凭证。
   - 前置条件：Stage 2 矩阵通过；Stage 3 管线就绪；网关与审计 fail-closed 运行时验证通过。

6. **Agent 工作流与数据库 v2 迁移（Stage 5，最后阶段）**
   - Agent 全部工具调用经网关；审批记录与调用记录原子关联；正式 DB v2 迁移须在备份恢复、回滚演练、回归全绿与人工授权后执行。

### 15.2 进入下一轮前必须保留的证据

- 依赖锁文件 + wheel 哈希 + 完整依赖树与许可证清单；
- 规范条文引用（章节号/链接可追溯）与 SDK 行为对照；
- 传输层错误通道实测报文（原始 JSON-RPC）；
- 网关矩阵逐条通过证据（脚本、原始结果、日志）；
- 审计 fail-closed 与不确定状态的运行时测试记录；
- 正式项目只读完整性基线（哈希清单与复算记录）。

### 15.3 本轮停止条件遵守情况

本轮完成报告后即停止；未启动 P4-C-2D 相关任何实施工作；未自行推断用户已批准后续阶段。

---

## 附录 A · 证据文件索引（绝对路径）

### A.1 协议复测（任务 A1 / A2 / B / C / D）

**汇总与依赖**
- `/tmp/p4c-protocol-closure/evidence/protocol-findings.md`
- `/tmp/p4c-protocol-closure/evidence/dependency-findings.md`
- `/tmp/p4c-protocol-closure/metadata/runtime-versions.json`
- `/tmp/p4c-protocol-closure/metadata/a2-source-evidence.json`
- `/tmp/p4c-protocol-closure/metadata/closure-venv-freeze.txt`
- `/tmp/p4c-protocol-closure/metadata/formal-venv-freeze.txt`

**A3-05**
- `/tmp/p4c-protocol-closure/evidence/a3-05-summary.json`
- `/tmp/p4c-protocol-closure/evidence/a3-05-1.json` … `a3-05-6.json`
- `/tmp/p4c-protocol-closure/logs/a3-05.log`

**A3-12**
- `/tmp/p4c-protocol-closure/evidence/a3-12-summary.json`
- `/tmp/p4c-protocol-closure/evidence/a3-12-a.json`、`a3-12-b.json`
- `/tmp/p4c-protocol-closure/logs/a3-12.log`

**A3-15**
- `/tmp/p4c-protocol-closure/evidence/a3-15-summary.json`
- `/tmp/p4c-protocol-closure/evidence/a3-15-1.json` … `a3-15-7.json`
- `/tmp/p4c-protocol-closure/logs/a3-15.log`

**A3-09**
- `/tmp/p4c-protocol-closure/evidence/a3-09-summary.json`
- `/tmp/p4c-protocol-closure/evidence/a3-09-fastmcp.json`
- `/tmp/p4c-protocol-closure/evidence/a3-09-lowlevel.json`
- `/tmp/p4c-protocol-closure/logs/a3-09.log`

**可复跑脚本**（`/tmp/p4c-protocol-closure/tests/`）
- `a1_versions.py`、`a2_source_audit.py`、`harness.py`、`a3_05_reinit.py`、`a3_12_unknown_method.py`、`a3_15_error_channels.py`、`a3_09_duplicate_registration.py`、`a4_assemble_findings.py`
- 复跑命令：`/tmp/p4c-protocol-closure/venv/bin/python tests/<script>.py`（本轮六组脚本复跑退出码均为 0）。

### A.2 SSRF 网关审查（任务 E）

- `/tmp/p4c-protocol-closure/evidence/ssrf-gateway-review.md`（E1 边界、E2 25 项策略、E3 DNS–Socket 一致性、E4 HTTP/2 与代理、E5 审计与凭据保护）
- `/tmp/p4c-protocol-closure/evidence/acceptance-matrix.md`（M-01 … M-19 验收矩阵）

### A.3 只读引用的正式项目报告（未修改）

- `/home/user/personal-cloud/reports/P4-C-2A-dependency-protocol-acceptance.md`
- `/home/user/personal-cloud/reports/P4-C-2B-ssrf-security-acceptance.md`
- `/home/user/personal-cloud/reports/P4-C-supplemental-review.md`
- `/home/user/personal-cloud/reports/P4-C-stage2-preflight-final-spec.md`
- `/home/user/personal-cloud/reports/P4-C-security-review.md`
- `/home/user/personal-cloud/reports/P4-C-2A-2C-final-acceptance.md`

### A.4 基线完整性材料

- `/home/user/.doubao/agent_mode/workspace/p4c-acceptance-baseline/file-hashes.sha256`（72 个源码文件；本轮复算 OK 72 / DIFF 0 / MISSING 0）
