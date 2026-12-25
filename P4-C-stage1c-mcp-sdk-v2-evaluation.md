# P4-C Stage1C · MCP SDK 2.x 评估与新旧协议双兼容验收报告

- 报告编号：P4-C-stage1c-mcp-sdk-v2-evaluation
- 生成时间：2026-12-25（CST，UTC+8）
- 执行环境：云主机 vm，Python 3.12.11（/opt/python3.12/bin/python3），Linux x86_64
- 实验根目录（持久盘）：`/home/user/.doubao/agent_mode/workspace/p4c-stage1c/`
- 历史易失工作副本：`/tmp/p4c-stage1c/`（容器重启后已清空，见 §3.3）
- 正式项目（全程只读，未修改）：`/home/user/personal-cloud`

---

## 1. 结论摘要（四态判定）

**最终判定：Conditional Candidate（条件候选）——可在补齐本报告 §21 所列条件后，进入下一阶段的隔离测试；不构成正式采用、生产可用或上线结论。**

判定依据（均有持久化证据，见 §22）：

1. **供应链可复现**：mcp 2.4.1 / mcp-types 2.4.1 为 PyPI 真实发行、非 yanked、MIT、Requires-Python>=3.11；28 个依赖 wheel 的 SHA-256 与 PyPI 逐一匹配（28/28），独立锁文件、CycloneDX 1.5 SBOM、许可证清单齐备；v1.30.0 对照环境 29/29 哈希复现。
2. **关键历史偏差在 v2 已修正（实时实测）**：未知方法由 v1 的 `-32602 Invalid request parameters` 改为规范的 `-32601 Method not found`（F03-v2）；在途取消不再回 `code:0 "Request cancelled"`，取消后零服务端帧（F07-v2 / D5-01）；畸形请求体缺 jsonrpc 成员由 v1 无响应改为 `-32600 Invalid request`（F02-v2）。
3. **新旧协议双向兼容成立（实时实测）**：旧客户端可握手 v2 server 并完成 tools/list、tools/call（E8-01，协商 2025-06-18）；v2 高层 Client 的 `mode='auto'` 先探测 `server/discover`、失败回退 initialize，可对接 v1.30.0 server（E9-02，协商 2025-11-25）。
4. **新协议能力在 loopback 下可用**：stateless 无握手 tools/list、tools/call（D2/D6）、`server/discover` 版本协商（D1）、Streamable HTTP 无会话头与 JSON 响应（D7-01/02/06）、取消通知语义（D5）均符合。
5. **与正式基线框架可共存**：FastAPI 0.168.4 + Starlette 1.11.2 + uvicorn 0.58.0 与 mcp 2.4.1 同进程 `pip check` 零冲突，7 项运行时用例（lifespan、工具调用、SSE 断开、取消传播、10 并发、stateless、大请求体）全部通过（E-A～E-G）。
6. **安全源码审查 9 项全部 support**：导入/构造期无外联、TLS 校验默认开启、重定向限同源、超时/连接池默认值明确、OTel 默认 no-op 不外发、凭证走 Auth 对象（S1–S9）。
7. **正式项目当前无 MCP SDK 集成代码**：静态扫描未发现 `import mcp/fastmcp/httpx/httpx2/sse_starlette`，`mcp` 字样仅存在于 5 个文件的特性开关/枚举字符串/注释，`apps/agent`、`apps/mcp` 为空目录。本轮属于**绿地选型评估**，不存在对既有 MCP 代码的迁移回归。

**阻止无条件批准（Candidate Approved）的未闭合项**：

- 漏洞扫描 **Unverified**：本机无 pip-audit/safety/cyclonedx 扫描器，按约束未扩大安装范围；PyPI 元数据 `vulnerabilities: []` 不是本地扫描结论。
- MRTR/elicitation 端到端流程（D4-01）未执行；HTTP 客户端早期断开的服务端命运（D7-04）、服务端进程级中止（D7-05）受 in-process harness 限制未验证。
- 仍存在需在应用层归一化的 SDK 行为：畸形 JSON 解析错误不回 JSON-RPC 错误帧（F01，两版均如此）、工具缺参/处理器异常/未知工具走 tool-result `isError=true` 而非 JSON-RPC 错误码（F04/F05/F12）、非法 `_meta` 仍回 `-32602`（F08）、HTTP 未知方法返回 200+JSON-RPC body 而非 HTTP 404（D7-03）、重复 Request ID 规范未定义拒绝语义（F10）。
- 未做长连接压测、OAuth/DPoP（SEP-1932）/workload-identity jwt-bearer、真实 Provider 连接；SDK 内置 HTTP 客户端**不等于** Personal Cloud 统一出站 SSRF 网关（S9），网关须另行授权实现。

---

## 2. 任务范围、授权边界与合规声明

### 2.1 本轮授权范围（延续 Stage1B 之后的分阶段授权）

- 在独立隔离环境中对照评估 `mcp==1.30.0` 与 `mcp==2.4.1`：PyPI 元数据/供应链、API 差异、2026-07-28 新协议、旧协议双向兼容、错误码与取消双版本对照、FastAPI/Starlette 运行时兼容、安全边界审查。
- 所有安装、运行、抓包均限定在隔离 venv 与 loopback 临时端口；仅 PyPI 下载阶段联网，不连接任何真实 Provider。

### 2.2 明确禁止且已遵守

- 不修改、不删除、不移动正式项目 `/home/user/personal-cloud` 任何文件（全程只读；DB 仅 stat，未以写模式打开）。
- 不向正式 venv `runtime/python-venv` 安装任何包；不启动正式服务；不占用 18083/18084/18085。
- 不打印密钥明文（仅记录大小/模式/sha256）；不执行 git commit/push；不使用 pkill/killall/systemctl。
- 不自行推断用户已批准下一阶段；本报告只给“下一阶段候选”建议。

### 2.3 结论词汇约束

本报告只使用四态词汇：Candidate Approved for Further Isolated Testing / **Conditional Candidate** / Unverified / No-Go。不使用“正式采用”“生产可用”“可上线”等表述。

---

## 3. 环境、方法与证据完整性

### 3.1 隔离环境

| 环境 | 路径（持久盘） | 内容 | 用途 |
|---|---|---|---|
| v2 venv | `p4c-stage1c/venv-v2` | mcp 2.4.1 + mcp-types 2.4.1，28 包，`include-system-site-packages=false` | v2 实时协议/兼容测试 |
| v1 运行时 | 系统 `/opt/python3.12`（预装 mcp 1.30.0） | 未向系统/正式 venv 写入；v1 子进程 stdio 测试 | v1 错误矩阵与对照 |
| E 兼容 venv | 历史 `venv-v2-formalbase`（重启丢失，结论由 E 报告重建） | fastapi 0.168.4 + mcp 2.4.1 | FastAPI 共存测试 |

> 说明：v1 对照的离线 wheelhouse 与独立 venv-v1 在重启前已建立并完成 29/29 哈希核验；重启后 v1 实时矩阵使用系统预装的 1.30.0 运行（版本与 Stage1B 一致），其结果与 Stage1B 归档相互印证。

### 3.2 测试方法与证据等级

- **实时证据（live）**：真实 stdio 子进程 / loopback TCP+HTTP，保留请求-响应 JSONL 转录、stderr 日志、HTTP 状态码与响应头、转录 sha256；HTTP 用例不只看状态码。
- **重建证据（reconstructed）**：08:35 容器重启清空 `/tmp` 后，依据各代理保留的对话历史重建的文本/JSON 产物，文件头均显式标注 `[reconstructed]`；凡无法精确还原的字段置 `null`/`partial`，未凭记忆补全签名或伪造 wire 帧。
- 重启前观测、重启后可复跑的用例，**已全部升级为实时证据**（D 组 32 条 v2 实时复跑）；最终 `combined-results.json` 中不存在“重建转录冒充原始抓包”的情况。

### 3.3 基础设施事故与处置（透明披露）

- 2026-12-25 08:35:15（CST）容器重启，`/tmp` 为临时 overlay，`/tmp/p4c-stage1c` 与 `/tmp/p4c-stage1b` 被清空（venv、wheelhouse、锁、SBOM、保护核验、规范副本等丢失）。
- 处置：① 正式项目与持久盘基线位于 `/home/user`（10T 持久卷），未受影响；② 全部新产物改写到持久盘 `p4c-stage1c/`；③ A/B/C/E 从各自保留的对话历史重建文本证据并标注置信度；④ D 在持久盘重建 v2 venv（28/28 哈希复核）并把阻塞的 v2 用例全部实时复跑。
- 重启后与收尾两次保护核验均为 Go（见 §4），证明事故与测试均未波及正式项目。

---

## 4. 正式项目保护核验（开始/重启后/结束）

核验脚本（只读、纯标准库）：`p4c-stage1c/scripts/protection_check.py`；输出：

- `protection/post-reboot-check.json`（重启后）
- `protection/end-protection.json`（收尾）

| 核验项 | 基线 | 重启后 | 收尾 |
|---|---|---|---|
| 验收 72 文件 sha256 | 72/72 | **72/72 match，changed=0，missing=0** | **72/72 match，changed=0，missing=0** |
| Stage2 94 文件 sha256 | 94/94 | **94/94 match，changed=0，missing=0** | **94/94 match，changed=0，missing=0** |
| 正式 venv freeze（21 包） | `formal-venv-freeze.txt` | **identical** | **identical** |
| 正式端口 18083/18084/18085 | 未监听 | **全部关闭** | **全部关闭** |
| 数据库文件 stat（不打开） | `formal-db-snapshot.txt` | 大小一致（-shm 为内核管理，无服务打开） | 同左 |
| 三个密钥文件 | mode 600，44B | 仅记录 sha256/大小/模式，未读取明文 | 同左 |

结论：**Go**。正式项目在整个任务（含一次容器重启）前后字节级一致，正式 venv 无增减，无正式服务进程/端口。

---

## 5. 正式项目现状只读扫描（B 代理）

证据：`evidence/B/stage1b-evidence-digest.md`、`evidence/B/agent-b-summary.json`（重建版，标注 `[reconstructed, not re-verified after reboot]`）。

- 全量扫描 `/home/user/personal-cloud`：**未发现任何 MCP SDK 集成代码**——`import mcp`、`fastmcp`、`httpx`、`httpx2`、`sse_starlette` 命中数为 0。
- “mcp” 字样仅出现在 5 个文件的特性开关、枚举字符串或注释中，不构成 SDK 调用。
- `apps/agent/`、`apps/mcp/` 为空目录；现有后端框架为 FastAPI + Pydantic，`starlette/anyio` 无直接 import，uvicorn 由 bootstrap/start.sh 子进程启动。
- 含义：本轮结论是**绿地引入评估**；v1→v2 的 12 项破坏性变更（§16）在当前代码库没有既有调用点需要改写，但未来一旦引入，须按迁移指南改造。

---

## 6. 供应链：PyPI 元数据与官方发布事实（A 代理）

证据：`evidence/A/spec/github/release-facts.md`、`release-facts.json`、`agent-a-summary.md/json`（重建版；4 个 wheel 经 PyPI 只读复核）。

### 6.1 发行物

| 包 | 版本 | 上传时间（PyPI） | wheel 大小 | wheel sha256（前/后） | yanked |
|---|---|---|---|---|---|
| mcp | 2.4.1 | 2026-12-23T00:59:11Z | 515,883 B | `172d0b4eca9ec477363d66482792d4f94fffed40d63983403bf4ed9d179f0681` | false |
| mcp-types | 2.4.1 | 2026-12-23T00:59:13Z | 69,836 B | `7de6ba58ee5448a5609e7b78781c84bea90d6dbf624eaee0f62ff1adc8be8f3a` | false |

- sdist：mcp 2.4.1（5,019,459 B，`9617ceb4…5030d`）、mcp-types 2.4.1（66,594 B，`330e190e…7295a`）。
- 许可证：mcp/mcp-types 均为 MIT；Requires-Python >=3.11；PyPI JSON `vulnerabilities: []`（仅元数据，非本地扫描，见 §8）。
- 日期差异：GitHub tag v2.4.1 发布于 2026-12-21T13:12:47Z，PyPI wheel 上传于 2026-12-23T00:59:11Z——公告在先、打包上传在后，无版本/名称冲突。

### 6.2 官方发布时间线（GitHub Releases 归档）

| Tag | 发布时间（UTC） | 要点 |
|---|---|---|
| v2.0.0 | 2026-07-28T13:41:36Z | 稳定 v2；支持 2026-07-28 协议（无握手 stateless、`server/discover`、subscriptions/listen、multi-round-trip）；同一 MCPServer 同时服务 2025 旧客户端（stdio/Streamable HTTP，“with nothing to configure”）；`FastMCP`→`MCPServer`；独立 `mcp-types`；OTel 默认开启；已知缺口：tasks 扩展 SEP-2663、客户端 DPoP SEP-1932、workload-identity jwt-bearer 未实现 |
| v2.4.1 | 2026-12-21T13:12:47Z | #4170 受限 JSON 解码（`pydantic_core.from_json()`，PARSE_ERROR 保留 recover_request_id）；#4173 ElicitResult 多选上限 1000；#4166 Rich 日志截断/关闭高亮；文档更新 |
| v1.30.0 | 2026-09-07T14:03:59Z | 1.x 维护线；#3448 同源重定向限制；#3426 空闲 Streamable HTTP 会话 30 分钟过期（会话上限 10000）；#3431 OAuth issuer 校验；两条新 DeprecationWarning |

- **1.x 维护状态**：v2.0.0 说明 1.x 进入维护模式（仅关键缺陷修复 + 安全补丁）；v1.30.0 晚于 v2.0.0 发布，证实 1.x 仍在维护。若短期保留 v1，官方建议依赖上界 `mcp>=1.28,<2`。
- **迁移指南位置**：根 `MIGRATION.md` 为 HTTP 404（14 字节错误体已留证）；官方指南实际位于 `docs/migration.md`（HTTP 200，194,390 字节）。

---

## 7. 依赖锁、哈希、SBOM 与许可证

### 7.1 v2 完整解析锁（28 包，exact ==）

证据：`evidence/A/requirements/v2-lock.txt`；重启后 D 在持久盘 venv-v2 离线复装，`pip freeze` 与锁 **28/28 一致，无版本差异**（`evidence/A/requirements/lock-vs-freeze-diff.json`）。

```
PyJWT==2.15.1            annotated-types==0.8.0    anyio==4.16.0
attrs==26.1.0            cffi==2.1.1               click==8.5.1
cryptography==51.0.1     h11==0.16.0               httpcore2==2.18.2
httpx2==2.18.2           idna==3.22                jsonschema-specifications==2025.9.1
jsonschema==4.26.0       mcp-types==2.4.1          mcp==2.4.1
opentelemetry-api==1.46.2 pycparser==3.12          pydantic==2.14.4
pydantic_core==2.50.5   python-multipart==0.0.37  referencing==0.37.0
rpds-py==2026.12.2       sse-starlette==4.0.1      starlette==1.11.2
truststore==0.10.5       typing-inspection==0.4.5  typing_extensions==4.16.0
uvicorn==0.58.0
```

- 未安装 cli/rich/skills extras（无 dotenv/typer/rich/yaml），未安装 fastmcp。
- 相对正式基线（21 包）新增的 MCP 侧包：`httpx2`、`httpcore2`、`truststore`、`opentelemetry-api`、`mcp`、`mcp-types`、`jsonschema`、`jsonschema-specifications`、`referencing`、`rpds-py`、`cffi`、`pycparser`、`cryptography`、`PyJWT`、`attrs` 等（其中 starlette/uvicorn/anyio/pydantic/python-multipart/sse-starlette/typing-extensions/typing-inspection/idna/h11/click/annotated-types/pydantic-core 与正式基线同版本）。

### 7.2 哈希与 SBOM

- v2：28/28 wheel 本地 sha256 与 PyPI `digests.sha256` 一致，全部 `yanked=false`，anomalies=[]（重启后复装复核：`evidence/A/wheelhouse/v2/hash-verification.json`）。
- v1：29/29 与 Stage1B 记录一致（重启前完成；本轮系统 1.30.0 运行结果与之吻合）。
- SBOM：CycloneDX 1.5，28 components / 28 dependencies（重启前生成；重建精简版 `evidence/A/sbom/v2-sbom.json`，依赖边列表因历史未保留置 null，已标注 reconstructed）。
- 许可证：28 包许可证清单 `evidence/A/licenses/v2-license-summary.md`（MIT/BSD/Apache-2.0/Apache-2.0 OR BSD-3-Clause/MIT-0 等，均为宽松许可；逐包 LICENSE 原文随 /tmp 丢失，标注 partial）。

---

## 8. 漏洞扫描与未覆盖项（Unverified 如实登记）

- **漏洞扫描：Unverified**。本机无 pip-audit/safety/cyclonedx 扫描器，按“不扩大安装范围”约束未安装；漏洞数据库版本/时间 N/A。PyPI 元数据 `vulnerabilities: []` 不能替代本地扫描。
- 建议下一阶段在隔离 venv 内以 `pip-audit`（或 safety + 离线漏洞库）对 28 包做一次扫描并归档；在扫描完成前，供应链结论限于“来源真实、哈希一致、许可证清晰”，不含“无已知漏洞”。
- 其他未覆盖：未做依赖源可信镜像审计、未做构建期供应链（如 sdist 内容审计）、未做运行期漏洞利用测试。

---

## 9. v1.30.0 复现基线

- 隔离 venv-v1 离线复用 Stage1B wheelhouse 与锁安装，`import mcp` 版本 1.30.0，29 个 wheel 哈希与 Stage1B 全部一致（重启前 Verified）。
- 本轮以系统预装 1.30.0 复跑 stdio 错误矩阵（F01–F13、E9-01），关键偏差与 Stage1B 完全一致（见 §12），证明基线可复现。
- v1 传输面：stdio 可用；Streamable HTTP 可用；`mcp.client.websocket` 磁盘存在但可选依赖 `websockets` 未装（ModuleNotFoundError），v2 已整体移除该传输。

---

## 10. v2 新协议（2026-07-28）能力实测（D 组，实时）

证据：`protocol/tests/protocol/results/D*.json`、`transcripts/D*.jsonl`、`reports/agent-d-summary.md`。

| 能力 | 用例 | 实测结果 |
|---|---|---|
| 服务发现 | D1-01/02/03 | 现代 `_meta` 下 `server/discover` 返回 `supportedVersions=["2026-07-28"]`、capabilities、serverInfo、`cacheScope=private`、`ttlMs=0`；缺 `_meta` 的 discover 被路由到 legacy 时代并回 `-32601`；版本协商正确 |
| 无握手 stateless | D2-01/02/03、D6-01 | 无 initialize 帧即可 tools/list、tools/call；现代流程帧清单中无 initialize |
| 工具清单/结构化内容 | D3-01/02/03 | echo/add 正常返回，`isError=False`；echo 携带 `structuredContent`；dict 返回的 pair 无 outputSchema/structuredContent（与 schema 声明相关，记录为行为差异） |
| 取消语义 | D5-01/02/03/04 | 在途请求收到 `notifications/cancelled` 后零服务端响应帧（客户端 read 超时）；未知/已完成/畸形取消通知均被忽略 |
| 旧握手兼容 | D6-02 | v2 server 同时接受 legacy initialize，协商 2025-06-18 |
| Streamable HTTP | D7-01/02/06 | stateless 请求 HTTP 200 且无 `MCP-Session-Id`；单请求选择 JSON 响应而非 SSE 帧；两次连续 stateless 请求均无会话头 |
| HTTP 未知方法 | D7-03 | **异常**：返回 HTTP 200 + JSON-RPC `-32601 Method not found` body（非 HTTP 404），记为 SDK 行为差异，需应用层/网关关注状态码语义 |

多轮往返（multi-round-trip）与 MRTR/elicitation：源码侧 `mcp.server.mcpserver.resolve.Elicit`、`Client(elicitation_callback=...)`、`mcp_types.InputRequiredResult` 均可导入；**端到端 elicitation wire 流程未执行（D4-01，Unverified）**，未伪造转录。官方亦声明 tasks 扩展 SEP-2663 未实现。

---

## 11. 新旧协议双向兼容实测（E 组，实时）

| 方向 | 用例 | 结果 |
|---|---|---|
| 旧客户端 → v2 server | E8-01 | legacy 客户端握手 v2.4.1 server，协商 2025-06-18，initialized/list/echo 调用成功，`isError=False`；stdio 无协议级 session id。**符合规范** |
| v2 Client（auto）→ v1 server | E9-02 | v2 高层 Client 先探测 `server/discover`（v1 回 `-32602`，见 E9-01），失败后自动回退 initialize；最终协商 2025-11-25，`discover_result=absent`、`initialize_result=present`，serverInfo `p4c-v1-test-server/1.30.0`，capabilities `tools.list_changed=false`，5 个工具，echo `isError=False`。**符合规范** |
| v1 server 对 discover | E9-01 | v1.30.0 对 `server/discover` 回 `-32602 Invalid request parameters`（B1 偏差在 v1 复现），印证 auto 回退的必要性 |

结论：同一套 v2 代码可同时对接 v1 与 v2 服务端；v1 server 无法识别新发现方法时的错误码不标准，但不影响 v2 Client 的自动回退。

---

## 12. 错误码与取消双版本矩阵（F 组，26 条，实时）

分层口径：transport（传输层）/ jsonrpc（JSON-RPC 协议层）/ tool-result（工具结果层，`isError`）/ cancellation-state（取消状态）。HTTP 用例另记状态码与响应头。

| 用例 | 场景 | v1.30.0 实测 | v2.4.1 实测 | 对照含义 |
|---|---|---|---|---|
| F01 | 畸形 JSON 体 | 无 JSON-RPC 错误帧，仅服务端异常日志（notification 形式） | 同左（SDK 差异） | 两版均未按 Parse Error 回错误帧，应用层不能依赖错误响应捕获解析失败 |
| F02 | 缺 jsonrpc 成员 | 无响应帧（SDK 差异） | **`-32600 Invalid request`**（符合） | v2 修复 |
| F03 | 未知方法 | **`-32602` Invalid request parameters**（B1 偏差） | **`-32601` Method not found**（符合） | v2 修复，根因是 v1 ClientRequest union 校验把未知方法归入参数错误 |
| F04 | 工具缺必填参数 | tool-result `isError=True`（校验文本） | tool-result `isError=True`（校验文本），无 `-32602` | 两版一致走工具层；是否应在协议层报错属规范解释问题，应用层需按 isError 处理 |
| F05 | 工具处理器抛异常 | tool-result `isError=True`，无 `-32603`（B5） | MCPServer 包装 RuntimeError，tool-result `isError=True`，无 `-32603` | 高层 MCPServer 行为一致；注意与迁移指南中“低阶 Server 异常转 JSON-RPC 错误”的路径不同（§16-T04），实测对象是高层 MCPServer |
| F06 | 工具执行错误 | tool-result `isError=True`（符合） | 同左（符合） | 一致 |
| F07 | 在途取消 | **`code:0 "Request cancelled"`** 且抑制重复响应（B6） | **无任何响应帧**，取消后 read 超时（符合新语义） | v2 修复；官方 release note：“cancelled requests are no longer answered” |
| F08 | 非法 `_meta`（非对象） | `-32602` Invalid request parameters | `-32602`（SDK 差异） | 两版均如此；`_meta` 类型错误被当作参数错误 |
| F09 | 现代请求不带 request 级 metadata | 正常 tools/list（符合） | 同左（符合） | 不强制 `_meta` |
| F10 | 重复 Request ID | 两次均应答（Unverified：规范未定义拒绝语义） | 同左（Unverified） | 不应假设服务端拒绝重复 ID |
| F11 | 未知通知 | 静默忽略（符合），服务端有校验日志 | 同左（符合） | 通知无响应符合 JSON-RPC |
| F12 | 调用不存在的工具（补 B4 缺口） | tool-result `isError=True`，文本 `Unknown tool: no_such_tool`（符合） | 同左（符合） | 未知工具不是 JSON-RPC 方法错误，而是工具结果层错误 |
| F13 | 服务端异常退出（crash 工具，exit 3） | 客户端 EndOfStream，退出码 3（符合 transport 层） | 同左（符合） | 传输层断连可被捕获 |

统计（51 条总记录）：**符合规范 33、SDK 实现差异 13、Unverified 5**；实时执行 46 条、runner 无未捕获异常、0 失败。5 条 Unverified 为：F10-v1/v2（规范未定义）、D4-01（MRTR 未 E2E）、D7-04（早期断开服务端命运不可观测）、D7-05（in-process 无法做进程级中止）。

> 转录与哈希：`protocol/tests/protocol/transcripts/`（48 份真实 JSONL），每条结果 JSON 内含 `sha256_of_transcript`、日志路径、HTTP 头与状态码。

---

## 13. 取消语义专项

- v1：取消请求得到非标准 `error.code=0, message="Request cancelled"`，且迟到的重复响应被抑制（F07-v1，日志 `Request 2 cancelled - duplicate response suppressed`）。
- v2：取消走 `notifications/cancelled`，dispatcher 处理且**不再产生响应**（F07-v2、D5-01）；未知/已完成/畸形取消通知均被忽略（D5-02/03/04）。
- 迁移影响：业务客户端不得再以“收到 code=0 错误信封”判断取消完成；应按“取消通知后无响应、以本地超时/状态收敛”实现，并对在途 future 做显式取消与资源释放。

---

## 14. 工具错误分层与边界场景专项

- **三层必须区分**（任务硬性要求）：
  1. transport 层：连接断开/进程退出（F13，EndOfStream/exit code）。
  2. jsonrpc 层：解析/请求/方法/参数/元数据错误（F01/F02/F03/F08）。
  3. tool-result 层：工具缺参、处理器异常、执行错误、未知工具（F04/F05/F06/F12），统一表现为 `result.isError=true`（v2 Python 字段 `is_error`，wire 仍为 camelCase `isError`）。
  4. cancellation-state：取消无响应（F07-v2）。
- 应用层若只捕获 JSON-RPC error 而不检查 `CallToolResult.isError`，会漏掉工具业务失败（v1/v2 均如此）。
- 未知工具在两版均为工具结果层 `Unknown tool: <name>`，而非 `-32601`；这与“未知方法”（F03）是两类不同错误，测试与告警需分别归类。

---

## 15. HTTP / StreamableHTTP 传输实测（D7 + E 组）

- stateless：首个请求 200 且无 `MCP-Session-Id`（D7-01）；单请求内容类型为 JSON 而非 SSE（D7-02）；连续两个 stateless 请求均无会话头（D7-06）。
- 未知方法：HTTP 状态为 **200**，错误在 JSON-RPC body（`-32601`），并非 HTTP 404（D7-03，SDK 差异，已记录）。应用/网关不能仅以 HTTP 状态码判断 MCP 调用成败，必须解析 body。
- 大请求体：E-G 验证 256 KiB 与 4 MiB 均接受并正确回显；官方说明超过 4 MiB 返回 HTTP 413（本轮未构造超限请求，属文档事实）。
- SSE 中途断开：E-C 服务端会话计数 1→0，无残留任务、无未处理异常日志。
- 未覆盖：长连接空闲超时（v1 #3426 为 30 分钟）在 v2 的具体行为、OAuth 握手、反向代理/多副本会话亲和性。

---

## 16. API 迁移差异（C 代理，16 主题 / 12 项破坏性变更）

证据：`evidence/C/api-migration-table.md`、`api-diff-summary.json`、`agent-c-summary.md/json`（重建版；file:line 证据保留，完整签名/行跨度字段因 venv 丢失置 null，需恢复 venv 后重跑 probe）。

破坏性变更（T01/T02/T04/T05/T08/T09/T10/T11/T12/T14/T15/T16）：

| 编号 | 主题 | v1 → v2 要点 |
|---|---|---|
| T01 | 低层 Server 注册方式 | `@server.list_tools()/@server.call_tool()` 装饰器 → 构造参数 `on_list_tools=/on_call_tool=`；泛型类型参数 2→1 |
| T02 | 高层类改名 | `mcp.server.fastmcp.FastMCP` → `mcp.server.mcpserver.MCPServer`；`mcp.server.fastmcp` 包已移除，残留 stub 导入即 ModuleNotFoundError |
| T04 | 工具结果字段与异常路径 | Python 字段 camelCase→snake_case（`isError`→`is_error`、`structuredContent`→`structured_content`，wire JSON 仍 camelCase）；低层自动包装返回值移除、处理器异常不再自动变 `isError=True`（实测高层 MCPServer 仍包装，见 §12-F05） |
| T05 | 传输参数位置 | 构造函数的 host/port/path 等移到 `run()` 重载或 `streamable_http_app()`；`mount_path` 移除 |
| T08 | HTTP 客户端栈 | `httpx`+`httpx-sse` → `httpx2`+`httpcore2`；旧 `streamablehttp_client` 别名移除；仍支持 `http_client` 注入 |
| T09 | WebSocket 传输 | v1 可选（缺 websockets 时不可用），v2 整体移除；需改用 stdio 或 Streamable HTTP |
| T10 | lifespan/stateless | `Server.run` 的 stateless 标志移除；stateless 仍可在 `StreamableHTTPSessionManager` 配置；lifespan 钩子保留 |
| T11 | 错误类改名 | `mcp.shared.exceptions.McpError` → `MCPError` |
| T12 | 取消语义 | 取消不再回 code=0 错误信封，由 dispatcher 处理 `notifications/cancelled`（与 §13 实测一致） |
| T14 | 类型模型 | Resource URI 由 `AnyUrl` 改为 `str`（校验移到应用层）；RootModel→union/TypeAdapter；同步处理器经 `anyio.to_thread.run_sync` 在线程池执行 |
| T15 | 会话架构 | 共享 `BaseSession` 移除，改为 Dispatcher/JSONRPCDispatcher 组合；自定义子类需迁移 |
| T16 | 实验性 Tasks | `mcp.client.experimental` 移除（ModuleNotFoundError）；相关 cursor 参数移除 |

非破坏性/布局变化：

- T03 新高层 `mcp.client.client.Client`（client.py:306），默认 `mode='auto'`（:383），先 `_probe.py:53 negotiate_auto` 探测 `server/discover` 再回退 initialize；`ClientSession` 保留但改挂 Dispatcher，超时改 float 秒。
- T06 类型拆分：独立发行 `mcp-types`（`import mcp_types`），`mcp/types/__init__.py` 为 `from mcp_types import *` 通配镜像；同名对象 `same_object=True`，`import mcp.types` 继续可用。
- T07 stdio 传输两版均保留。
- T13 Roots/Sampling/Logging 方法弃用（SEP-2577），运行时仅 DeprecationWarning，v3 前移除。

迁移指南（官方 `docs/migration.md`，194,390 字节，重启前归档于易失盘；关键条目已由 A 重建到 `evidence/A/spec/github/migration-breaking-changes.md`）。

---

## 17. 安全边界源码审查（C 代理，S1–S9 全部 support）

证据：`evidence/C/security-boundary-review.md`、`security-summary.json`。结论分布：support 9 / partial 0 / unsupported 0 / unverifiable 0（基于 v2 源码 file:line；重启后未重新核验行号）。

| 项 | 结论与关键数值 | 残留风险/建议 |
|---|---|---|
| S1 导入/构造期网络 | 无外联；httpx2 客户端懒创建；OTel 仅 api、无 Exporter/Provider/OTLP，不读 `OTEL_*`，未配置 provider 时 span no-op | 宿主后续配置全局 provider 后会自动记录 MCP span 并在 `_meta` 注入 traceparent；HttpResource/OAuth 按需联网 |
| S2 URL 校验 | Client 接受任意 URL，SDK 不做 scheme/host 校验，可注入自定义 Transport | 不可信目标须在构造前做 scheme/host 白名单，优先注入受限 Transport |
| S3 代理/trust_env | `create_mcp_http_client` 未覆盖 trust_env，httpx2 默认 `trust_env=True`，默认读代理环境变量 | 加固部署应显式 `trust_env=False` 与代理策略 |
| S4 TLS | `verify=True` 默认；truststore 0.10.5 经 httpcore2 接入系统信任库 | 不得传 `verify=False` |
| S5 重定向 | 默认 `follow_redirects=False`；启用后限同源，剥离 userinfo/query/fragment（v1 #3448 保留） | 不要在自定义 Transport 放开跨源重定向 |
| S6 超时 | connect/write/pool=30s，read=300s | 长读超时适合 SSE；非流式调用应覆盖更短 read 超时 |
| S7 连接池 | 默认 max_connections=100、keepalive=20、keepalive_expiry=5s | 多租户应显式注入 Limits 并在网关限流 |
| S8 头/凭证/日志 | 传输头仅 session id + protocol version；凭证走 httpx2.Auth；OTel 不记录请求头/体，异常日志避免打印 token | 应用层日志仍需脱敏 URL/头/体 |
| S9 强制边界 | **SDK 内置 httpx2 客户端只是传输实现细节，不等于 Personal Cloud 统一出站 SSRF 网关** | 未来业务出站必须经独立网关（白名单/DNS-IP 校验/代理/审计/凭证隔离），本轮不实现，另行授权 |

---

## 18. FastAPI / Starlette 运行时兼容（E 代理）

证据：`evidence/E/agent-e-summary.md/json`、`results/E-A.json…E-G.json`、`G3.json`、`requirements/v2-formalbase-*.json`（重建版；原始安装日志标 partial）。

- **共存判定：可以共存**。`pip check` exit 0（No broken requirements found）；同进程导入 fastapi 0.168.4 / starlette 1.11.2 / uvicorn 0.58.0 / anyio 4.16.0 / pydantic 2.14.4 / python-multipart 0.0.37 / sse-starlette 4.0.1 / mcp 2.4.1 / httpx2 2.18.2 全部成功。
- 约束核对（G3）：mcp 2.4.1 的 Requires-Dist（anyio、httpx2、jsonschema、mcp-types==2.4.1、opentelemetry-api、pydantic、pyjwt[crypto]、python-multipart、sse-starlette、starlette、typing-extensions、typing-inspection、uvicorn）全部被已装版本满足，无升级/降级/移除。
- 依赖差异：正式基线 21 包版本原样保留；E 环境共 36 包（21 + fastapi 及 7 个服务端 extras：annotated-doc、httptools、watchfiles、websockets、PyYAML、python-dotenv、uvloop + 15 个 MCP 侧包）。
- 运行时七例（loopback + 临时端口，真实 TCP/HTTP）：

| 用例 | 验证点 | 结果 |
|---|---|---|
| E-A | FastAPI lifespan 与 MCP session manager 协同进入/清理，/healthz 200 | 符合，无泄漏任务/异常 |
| E-B | tools/list、tools/call（3 工具 is_error=False）；HTTP 200/202（202 为 StreamableHTTP 正常 Accepted，响应走 SSE 回通道） | 符合 |
| E-C | SSE 中途断开，会话 1→0，无残留任务/未处理异常 | 符合 |
| E-D | 取消传播：slow 工具服务端记录 cancelled=1、finished=0，提前停止 | 符合 |
| E-E | 10 并发 tools/call：10/10 成功，平均 0.0647s、最大 0.074s，无串扰 | 符合 |
| E-F | stateless：manager.stateless=True，无持久会话 | 符合 |
| E-G | 大请求体：256 KiB、4 MiB 均接受且字节回显正确 | 符合 |

- 踩坑：httpx2 事件钩子必须是协程（同步钩子报 `TypeError: object NoneType can't be used in 'await' expression`）；结果字段 `is_error`；202 Accepted 属正常。
- 边界：仅验证“同进程共存与基本运行时”，未做长连接压测、OAuth/外部网关，不代表正式项目可上线。

---

## 19. 运行时版本与依赖共存汇总

| 组件 | 正式基线 | v2 评估环境 | E 共存环境 |
|---|---|---|---|
| Python | 3.12.11 | 3.12.11 | 3.12.11 |
| mcp | 无 | 2.4.1 | 2.4.1 |
| mcp-types | 无 | 2.4.1 | 2.4.1 |
| fastapi | 0.168.4 | 未装 | 0.168.4 |
| starlette | 1.11.2 | 1.11.2 | 1.11.2 |
| uvicorn | 0.58.0 | 0.58.0 | 0.58.0 |
| anyio | 4.16.0 | 4.16.0 | 4.16.0 |
| pydantic | 2.14.4 | 2.14.4 | 2.14.4 |
| httpx2/httpcore2 | 无 | 2.18.2/2.18.2 | 2.18.2/2.18.2 |
| 包总数 | 21 | 28 | 36 |

- 正式基线 21 包在所有实验中版本未变；实验均在独立 venv，未回写正式 venv。
- httpx2 与正式基线可能存在的 httpx 0.29.0 通过命名空间隔离（httpcore2 vs httpcore），无并存冲突；正式基线本身不含 httpx。

---

## 20. 已知限制、Unverified 清单与复现条件

| 项 | 状态 | 原因/复现条件 |
|---|---|---|
| 漏洞扫描（pip-audit/safety） | Unverified | 无扫描器且未扩大安装；下一阶段在隔离 venv 安装扫描器并带离线漏洞库复跑 |
| D4-01 MRTR/elicitation 端到端 | Unverified | 源码可导入但未实现 wire 流程；需独立 harness 验证 InputRequiredResult/elicitation_callback 全链路 |
| D7-04 客户端早期断开的服务端命运 | Unverified | in-process loopback 仅能观测客户端超时；需独立服务进程 + 服务端埋点 |
| D7-05 服务端进程级中止 | Unverified | in-process `os._exit` 会终止 runner；需独立服务进程生命周期 |
| F10 重复 Request ID | Unverified | JSON-RPC 规范未定义重复 ID 拒绝语义；两版均两次应答，需产品层定义幂等策略 |
| 长连接/空闲超时/OAuth/DPoP/工作负载身份 | 未覆盖 | 需独立阶段：v2 已知 DPoP SEP-1932、workload-identity jwt-bearer 未实现；OAuth issuer 校验等需真实 IdP |
| 迁移指南原文/原始 PyPI JSON/逐包 LICENSE | partial/reconstructed | 重启清空 /tmp；关键事实已重建，逐字节原件需重新下载归档 |
| C 代理完整函数签名/行跨度 | partial | probe JSON 随 venv 丢失；恢复 venv-v2 后可用 `scripts/api_probe.py` 重跑（110 条 file:line 结论保留） |
| 性能压测 | 未做 | E-E 仅 10 并发功能级验证，不构成容量结论 |

---

## 21. 选型建议与下一阶段条件（不自行授权）

### 21.1 建议

- **Conditional Candidate（条件候选）**：mcp 2.4.1 可作为 Personal Cloud 未来 MCP 接入的**候选实现**进入下一阶段隔离测试；v1.30.0 已确认的两个协议偏差（未知方法 -32602、取消 code=0）在 v2 已修正，且 v2 对旧客户端、旧 server 的双向兼容与 FastAPI 共存均有实时证据，绿地引入的技术风险主要在迁移改造、错误分层归一化与安全网关，而非协议不兼容。
- 不建议在未闭合下列条件前进入正式 venv 安装、正式服务启动或真实 Provider 连接。

### 21.2 进入下一阶段前建议补齐（需用户明确授权）

1. 在隔离 venv 完成漏洞扫描（pip-audit/safety + 离线库）并归档；评估 28 包（尤其 cryptography、PyJWT、httpx2、pydantic_core）已知公告。
2. 用独立进程 harness 闭环 MRTR/elicitation（D4-01）、HTTP 早期断开（D7-04）、进程级中止（D7-05）。
3. 应用层错误处理规范：区分 transport/jsonrpc/tool-result/cancellation 四层；对 F01（无解析错误帧）、F04/F05/F12（isError 工具层）、F08（-32602 元数据）、D7-03（HTTP 200+错误体）、F10（重复 ID）制定归一化与幂等策略。
4. 若未来承载业务出站：**另行授权**实现独立 SSRF/出站网关（S9），MCP SDK 置于网关之后；显式配置 trust_env/代理、超时、连接池、OTel 传播策略与凭证管理。
5. 若决定引入 v2：按 §16 迁移指南改造（MCPServer、snake_case 字段、on_* 构造参数、httpx2、MCPError、取消语义等），并在独立分支/隔离环境完成后再谈正式安装；若短期保留 v1，锁定 `mcp>=1.28,<2` 并知晓其仅安全修复。
6. 正式项目的任何写入、正式 venv 变更、服务启动、外网/Provider 连接、密钥使用，均需单独阶段授权。

---

## 22. 证据清单与复现指南

持久根：`/home/user/.doubao/agent_mode/workspace/p4c-stage1c/`

| 类别 | 路径 |
|---|---|
| 结束/重启保护核验 | `protection/end-protection.json`、`protection/post-reboot-check.json`、`scripts/protection_check.py` |
| v2 锁/哈希/wheelhouse | `evidence/A/requirements/v2-lock.txt`、`evidence/A/wheelhouse/v2/hash-verification.json`、`evidence/A/wheelhouse/v2/*.whl` |
| SBOM/许可证/发布事实 | `evidence/A/sbom/`、`evidence/A/licenses/v2-license-summary.md`、`evidence/A/spec/github/` |
| Stage1B 证据/正式扫描 | `evidence/B/stage1b-evidence-digest.md`、`evidence/B/agent-b-summary.json` |
| API 差异/安全审查 | `evidence/C/api-migration-table.md`、`evidence/C/security-boundary-review.md`、`evidence/C/*-summary.json` |
| FastAPI 兼容 | `evidence/E/agent-e-summary.md/json`、`evidence/E/results/*.json`、`evidence/E/requirements/` |
| 协议实测 | `protocol/tests/protocol/{results,transcripts,logs,scripts,servers}/`、`protocol/reports/agent-d-summary.md/json`、`combined-results.json` |
| v2 隔离 venv | `venv-v2/`（mcp 2.4.1 + mcp-types 2.4.1，28 包） |

复现要点：

1. v2 安装（离线 wheelhouse）：`venv-v2/bin/pip install --no-index --find-links evidence/A/wheelhouse/v2 -r evidence/A/requirements/v2-lock.txt`。
2. 协议用例：`protocol/tests/protocol/scripts/` 下 runner 面向对应 venv 解释器；stdio 用例为真实子进程，HTTP 用例为 loopback 临时端口。
3. 保护核验：`python3 scripts/protection_check.py <out.json> <label>`（只读，不打开 DB、不打印密钥）。
4. 原始 Stage1B 规范与 wheelhouse 位于重启前的 `/tmp/p4c-stage1b`（已随 /tmp 清空）；规范条款以文件名引用保留在 D 报告 §11，需要原件时应从官方 2026-07-28 规范重新获取并核对版本。

---

### 附：本轮统计口径

- 协议记录 51 条：符合规范 33、SDK 实现差异 13、Unverified 5；实时执行 46 条（v1 14、v2 32），无 runner 异常失败。
- v2 依赖 28 包、28/28 哈希匹配；v1 对照 29/29（重启前）。
- 正式项目 72/72、94/94 文件哈希前后一致；正式 venv 21 包 freeze 一致；正式端口全程未监听。
- 本报告所有关键数字均可回溯至上述 JSON/转录/哈希文件；标注 reconstructed/partial 的条目为重启恢复产物，未与实时证据混用。
