# Personal Cloud MVP1.3 · Phase 0C 总报告：恢复补证、Runner 选型与快速落地决策

- 报告时间：2026-12-25（Asia/Shanghai, UTC+8）
- 项目根目录：`/home/user/personal-cloud`
- 本轮唯一总报告：`reports/MVP1.3-phase0c-final-report.md`
- 证据根目录：`phase0b-test/evidence/phase0c-*`；测试产物：`phase0b-test/03-content-restore/`
- 状态口径：**PASS** 实际完成并验证；**PARTIAL** 部分完成；**BLOCKED** 受环境/权限限制；**NOT TESTED** 未执行；**RECOMMENDED** 建议方案（未实施）。
- 保密说明：本轮未读取任何 `config/secrets/` 文件内容，未在报告中记录明文 Token/密码/密钥。

---

## 1. 执行摘要与最终结论

本轮目标是“减少一个实际阻塞、让项目更接近外部 Agent 可连接开发的状态”，不扩大安全调查面。三件事均有明确结论：

| 事项 | 结论 | 状态 |
|---|---|---|
| A. 真实文件内容恢复补证 | 合成文本/中文文件名/二进制/多级目录在独立测试目录完成归档→恢复，**字节数、SHA-256、权限、mtime 全部一致**；5 类归档安全拒绝全部通过 | **PASS** |
| B. Agent Runner 选型 | 首选**独立 Runner 主机/VM（方案 B）**；备选**托管临时沙箱（方案 C）**；同机执行（方案 A）当前不成立、不建议承载不可信 Agent 任务 | **RECOMMENDED**（环境变更 **有条件**） |
| C. 下一阶段产品落地 | 可立即先做 **Agent 身份 + 独立 Token + 项目授权 + 受限只读文件 API + 审计 + 面板连接信息** 的控制面闭环；执行面（Shell/依赖/构建/启动/写正式目录/出站网络）必须等 Runner | **RECOMMENDED**（本轮未实施） |

**一句话结论：** 文件内容级备份恢复能力已用合成数据补证通过；当前主机不具备、且无法在本轮自助获得可靠的 Agent 执行隔离，执行面应放到独立 Runner；但“外部 Agent 能真正连上、列出授权项目、读取说明与受限文件、操作可审计”的控制面产品可以立即开工，不必继续等待 Runner。

**是否需要更换服务器环境：有条件。** 若平台/服务商能在实例或镜像层授予独立低权用户、可写 cgroup、网络策略与可用沙箱运行时并收敛免密 sudo，本机可承载受控执行面；仅凭当前观测（只读 cgroup、无容器/bwrap、无第二 UID、`(ALL) NOPASSWD: ALL`），不建议在本机开放任意命令执行。否则应采用独立执行平面（B/C）。

**需要用户/平台决定的事项（本轮均未擅自实施）：**

1. 是否授权一个单独维护窗口，由平台/服务商收敛 sudoers、创建独立 Agent 用户、补齐隔离原语（对应 D1）。
2. 是否选择独立 Runner（B）并 provision 一台独立主机/VM，或接受第三方托管沙箱（C）的合规前提（对应 D2）。
3. 是否批准进入 MVP1.4 控制面开发（本报告第 8 节为实施范围，本轮按要求停在决策，未改源码/数据库）。
4. Phase 0B 遗留：文件名含 `key` 的日志是否授权只读审计与密钥轮换（D4，本轮未读取其内容）。

---

## 2. 本轮实际完成的工作

| 工作包 | 实际动作 | 边界遵守 |
|---|---|---|
| A 恢复补证 | 在 `phase0b-test/03-content-restore/` 构造 5 个普通文件 + 3 个目录；PAX 归档；独立恢复；逐文件哈希/元数据核对；构造 5 类恶意归档验证拒绝与覆盖保护 | 写入仅限测试目录与 `evidence/phase0c-restore/`；未触碰正式数据 |
| B Runner 调查 | 只读复核 sudo、账号、隔离工具、cgroup/网络/属主；复用 Phase 0B 证据，不重复全量扫描；形成三方案比较与来源判定 | 仅 `sudo -n -l` 只读列举；无提权、无改 sudoers、无建删用户、无装软件、无联网到元数据 |
| C 产品决策 | 只读分析 `apps/` 与前端 `preview/admin-panel-mvp1/` 源码、库表结构（依据 prior 验收记录，未打开正式库）；形成能力矩阵与 MVP1.4 范围 | 未改源码/数据库/配置；未读 secrets 内容；未启动服务 |
| 完整性核对 | 对 `apps/config/data/bootstrap/runtime/preview` 共 **7370** 个文件做前后 stat+SHA-256 快照比对 | 前后文件数一致，**changed=0 / added=0 / removed=0** |

本轮未执行：sudo 提权、安装系统软件/容器运行时、创建/删除系统用户、修改任何 P1–P5 正式源码/数据库/secrets/平台配置、启动公网服务、开放 Shell、真实构建或依赖安装、`pkill/killall`。

---

## 3. 合成文件备份恢复测试结果（任务 A）

### 3.1 测试数据与归档

- 源根：`phase0b-test/03-content-restore/source/`；归档：`archive/content.tar`（20480 字节，PAX_FORMAT，8 个成员 = 5 普通文件 + 3 目录）。
- 归档 SHA-256：`57de3ccca4659e210f69087a048baef2c386ee261b898315f4fe11320087d124`。
- 覆盖：普通 UTF-8 文本（含中文内容）、中文文件名 `中文说明.txt`、含 `0x00/0xFF/随机字节` 的 4KB 二进制 `binary.bin`、多级目录 `proj/src/deep/`、三种权限（0o600/0o644/0o755）与不同 mtime。
- 备份/恢复机制：与 Phase 0A 一致的 tarfile PAX 归档；恢复沿用 Phase 0B 安全提取思路（提取前预扫描 + `tarfile.extractall(filter="data")` 二层防护 + 非空目标拒绝覆盖）。脚本：`content_backup.py`、`content_restore.py`、`security_tests.py`。

### 3.2 逐文件核对（source vs restore，全部 PASS）

| 判定 | 相对路径 | 类型 | 字节 | 权限 | SHA-256 前 16 | mtime |
|---|---|---|---:|---|---|---|
| PASS | `readme.txt` | regular | 188 | 0o644 | `62fad54a958a8f1f` | 精确一致 |
| PASS | `中文说明.txt` | regular | 192 | 0o600 | `1ef627ff7d39914a` | 精确一致 |
| PASS | `proj/config.json` | regular | 80 | 0o644 | `b68c8d3f6b1d68dd` | 精确一致 |
| PASS | `proj/src/deep/notes.md` | regular | 158 | 0o600 | `1746cb707da4b6fa` | 精确一致 |
| PASS | `proj/src/deep/binary.bin` | regular | 4096 | 0o755 | `bcc925fe2ee0b2fa` | 精确一致 |
| PASS | `proj` / `proj/src` / `proj/src/deep` | directory | 4096 | 0o755 | — | 精确一致 |

核对字段：类型、字节数、mode 位、uid/gid（均 1234/1234）、`mtime_ns` 与秒级 mtime；普通文件另核 SHA-256。无多余路径，目录层级、UTF-8 中文文件名与内容、二进制头尾 `00ff…00ff` 往返一致。

> 说明：mtime 刻意设为整秒以消除 tar 亚秒精度歧义，本轮为 `mtime_ns` 精确匹配；校验器保留秒级降级规则。非 root 运行时 tarfile 不执行 chown，因备份/恢复为同一身份，uid/gid 自然一致。亚秒 mtime 未纳入本合成集（超出本轮范围）。

### 3.3 必要安全检查（全部 PASS）

| 场景 | 预期 | 实际 |
|---|---|---|
| 路径穿越 `../evil-traversal.txt` | 预扫描拒绝、无文件逃逸 | blocked，目标列表为空，WORK 根前后均无该文件 |
| 绝对路径 `/tmp/phase0c-abs-evil.txt` | 拒绝、`/tmp` 不留文件 | blocked，目标列表为空，目标外路径不存在 |
| 符号链接 `secret-link -> secret.txt` | 拒绝、不落地不跟随 | blocked，无链接生成 |
| 硬链接 `alias.txt -> original.txt` | 拒绝 | blocked |
| 非空目标覆盖保护 | 二次恢复被拒、原文件不变 | blocked；恢复前后 hash/size/mode/uid/gid/mtime_ns 完全相同 |

安全闸门：提取前预扫描（绝对路径 / `..` 组件 / 符号链接 / 硬链接 / 特殊设备 FIFO / 根逃逸）+ `filter="data"` 二层 + 非空目标拒绝。

### 3.4 判定

- **文件内容级恢复：PASS。** 普通文本、中文文件名、二进制、多级目录的字节与元数据恢复均在独立测试目录验证通过，补齐了 Phase 0B “归档内 0 普通文件、内容恢复 NOT TESTED” 的缺口。
- 边界：本轮证明的是“合成数据 + 现有等效归档/安全提取机制”的往返能力；正式 `data/uploads/files`、`data/documents` 仍为空，待未来产生真实用户文件后，应重新备份并重复本演练取得真实数据证据。
- 证据：`evidence/phase0c-restore/{source-manifest,archive-metadata,restore-verification,security-checks}.json`、`summary.md`、`scripts/`；恶意归档样本 `03-content-restore/security/{traversal,absolute,symlink,hardlink}/evil.tar`。

---

## 4. Agent Runner 三种方案比较（任务 B）

### 4.1 关键现状（只读复核 + 复用 Phase 0B 证据）

- 身份：仅 `user(1234)` 一个可交互账号；`/etc/passwd`、`/etc/group` 不可写；`useradd/groupadd` 二进制存在但无 root 无法执行；uid=0 仅 root。
- 隔离原语：`unshare/chroot/gosu/setpriv/runuser/su` 存在，但 **bwrap/newuidmap/newgidmap/containerd/runc/docker/podman 全部缺失**；Phase 0B 已实测裸 namespace 调用 EPERM、cgroupfs 只读且进程在根组 `0::/`、Landlock 未生效、Seccomp=0、NoNewPrivs=0、无 `CAP_NET_ADMIN`。
- 文件属主：`config/`、`data/`、`apps/`、`backups/` 均为 `1234:1234`；`config/secrets/*.txt` 为 `0600 1234:1234`。**任何以 1234 运行的 Agent 进程都能读取正式 secrets、数据库与备份**，同 UID 不构成边界。
- 平台管控：PID1 为 `runtime-agent /opt/bytefaas/run.sh`（root），存在 `/runtime/mcp_vm_server/`、`BYTEFAAS_FUNC_ULIMIT` 等平台注入；supervisord/nginx/caddy 由平台侧 root 进程管理。
- 网络：当前 shell 无活动 `http_proxy/HTTPS_PROXY`；`no_proxy` 含一长串平台预置域名（含 npm/pypi/github 等），但这只是环境变量线索，**不是强制出站策略**，不能作为网络隔离证据。
- 磁盘：根 overlay 9.8G（仅用 80M），另有大容量共享挂载；磁盘容量不是主要约束，隔离与身份才是。

### 4.2 三方案对比

| 维度 | A 同机独立环境 | B 独立 Runner 主机/VM（首选） | C 第三方托管执行 |
|---|---|---|---|
| 隔离强度 | **弱/不成立**：同 UID 1234，无容器/bwrap/可用 namespace，Seccomp=0，cgroup 只读 | 强（取决于 Runner 侧自建：独立低权用户 + 容器/microVM + 限额 + 出站白名单） | 由服务商运行时保证（容器/microVM）；代码与凭证经过第三方平面 |
| 资源成本 | 与现有服务争用 4c8g，无独立限额 | 另起主机，参考 2c4g 起步（规格/价格**未核实**） | 按任务计费或托管额度（价格/可用性**未核实**） |
| 部署复杂度 | 低，但隔离目标 **BLOCKED**，无法落地 | 中：API 调度契约、短期凭证、只读快照、产物回传、Runner 硬化 | 低-中：接入托管沙箱/ephemeral runner；需合规评估 |
| 对 P1–P3 影响 | 高：混跑、端口/依赖/进程冲突，无隔离兜底 | 无直接影响；控制面（服务/DB/secrets/备份）留本机 | 无本机进程影响；风险在源码/产物/凭证出境 |
| 主要阻塞 | 无第二 UID、同 UID 可读 secrets/DB/备份、无强制隔离、免密 sudo 面 | Runner 硬化责任转移到项目侧；跨机连通、凭证轮换、任务回收 | 数据/源码/日志隐私与供应链合规；正式 secrets 不可下发 |

### 4.3 结论

- **首选：方案 B（独立 Runner 主机/VM）。** Personal Cloud 控制面留本机，仅经 HTTP API 调度；Runner 只接收任务所需的**只读项目快照/受限文件**，不直接挂载正式数据库、secrets、备份或宿主配置；使用短期、最小权限、可过期可撤销凭证；日志与产物经受控 API 回传，产物入正式项目前做路径/大小/类型/审计检查。
- **备选：方案 C（托管临时沙箱 / ephemeral runner）。** 仅适合可接受第三方执行面的低敏感任务；“自带 Docker 的独立云主机”本质是 B 的云主机变体。本轮未做具体厂商/价格比价，标注为**未核实**，需要时再单独评估。
- **方案 A 不建议**承载外部不可信 Agent 任务。它不是“配置一下目录权限”就能成立：当前缺少独立 UID、强制隔离、网络策略与资源限额，且 Agent 与正式服务同 UID。
- **是否换环境：有条件（RECOMMENDED）。** 仅当平台/服务商在镜像或实例层提供：独立低权 Agent 用户、可写 cgroup 子组、可用容器/microVM 或等价强沙箱、网络默认拒绝/白名单、并收敛 `(ALL) NOPASSWD: ALL`，本机才可承载受控执行面；否则应迁移到独立执行平面。当前观测下不建议在本机开放任意命令执行。

---

## 5. sudo 风险及处理建议（任务 B）

### 5.1 现状（已证实）

- `sudo -n -l` 仍列出**两条** `(ALL) NOPASSWD: ALL`（配置层面存在免密全量提权面）。本轮未用 sudo 执行任何命令，未做提权测试。
- `/etc/sudoers`：`0440 root:root`，mtime 2022-08-03（基础镜像自带），当前用户不可读内容。
- `/etc/sudoers.d/user`：`0440 root:root`，56 字节，**Birth/mtime = 本次实例启动时刻 2026-12-25 19:55:57**，内容不可读；与 PID1 `runtime-agent /opt/bytefaas/run.sh`、`/runtime/mcp_vm_server/`、`BYTEFAAS_FUNC_ULIMIT` 等平台注入痕迹一致。
- 两条规则分别来自上述两处为**推测**（与 `-l` 列两次一致；行内容因权限不足未读取）。

### 5.2 来源与处置

- 判定：该免密规则**高度可能由平台在实例启动时通过 `/etc/sudoers.d/user` 下发**（厂商具体身份未访问元数据、未证实；线索与 veFaaS/ByteFaaS 类托管沙箱一致）。
- **必须由服务商/平台管理员处理：是。** 收敛 sudoers、新建独立低权用户、可写 cgroup、网络策略、安装/启用沙箱运行时都需要 root 且涉及 `/etc`、`/sys/fs/cgroup`、内核能力与平台管控进程；`user(1234)` 对这些路径不可写，也没有自助获得隔离原语的闭环。该判断基于文件属主/权限与缺失原语，而非提权演练。
- 建议（RECOMMENDED，需单独授权维护窗口，先备份、可回滚）：
  1. 将 `(ALL) NOPASSWD: ALL` 收敛为最小命令白名单，或改为需审批/密码；确认是否被平台启动流程重新生成，避免改后被覆盖。
  2. 创建独立 `pc-agent` 低权用户/组（必要时拆分 file-service、ai-center、management-api 服务账户）。
  3. 调整工作区、数据库、secrets、备份、日志属主/权限，使 Agent 用户无法读取正式 secrets/数据库/备份。
  4. 由平台提供真实执行边界（容器/microVM、可写 cgroup、网络策略、进程回收），未就绪前不开放执行面。
- 在上述窗口完成前，**保持现状、不开放任何 Agent 命令执行接口**；本轮不尝试绕过或修改。

---

## 6. 下一阶段产品功能决策（任务 C）

> 本节为基于现有源码的**决策建议（RECOMMENDED）**，本轮按要求未实施任何代码/数据库变更。详细 file:line 证据见 `evidence/phase0c-product-decision.md`。

### 6.1 能否先做 Agent HTTP API 与连接管理？

**可以，且应先做，但限定在控制面（身份、Token、项目授权、只读文件、审计、展示），不含执行面。**

可复用基础（源码确认）：

- Bearer + 常量时间比较骨架：`apps/api/app/security.py:48-58`、`apps/management-api/app/security.py:56-65`、`apps/file-service/app/security.py:40-48`。
- 回环绑定、只读白名单路径解析：`management-api/app/security.py:73-117`（`commonpath` 包含校验 + realpath 符号链接校验）、敏感路径拦截 `:120-136`。
- 文件服务事务/配额/审计写入模式：`file-service/storage.py:64-121`、`database.py:105-119`。
- 前端真实只读取数 Hook 与 Agent 页面骨架：`preview/admin-panel-mvp1/src/hooks/useMgmtResource.ts:101-145`、`src/pages/Agents.tsx`。

必须新建：每 Agent Token 存表与校验、项目注册表与授权关系、面向 Agent 的只读路由、审计的 actor/project/request_id 维度、面板连接信息区。这些是数据模型与路由增量，**不依赖进程隔离**。

### 6.2 现状能力矩阵（摘要）

| 能力 | 状态 | 关键缺口 |
|---|---|---|
| Agent 身份登记 | 部分 | `agents` 表与只读映射已有（0 行），无服务端创建/停用写路由；`apps/` 内无 ai_center 写入层（P5 已清理，实施前需以只读 `PRAGMA table_info` 复核列名） |
| 独立 Token | **缺失** | 现为四个服务各自的静态共享磁盘 Token；无 token 哈希/签发/撤销/过期/scope 列 |
| 项目注册/授权 | **缺失/部分** | 无 `projects` 表，项目靠目录扫描；`agent_permissions` 的 `resource_type` 枚举无 `project`；Agent 视角列表不按调用者过滤 |
| 可访问项目列表 | **缺失** | 现有 `collect_projects` 返回全部扫描项目，无身份过滤 |
| 说明/指令读取 | 部分 | 管理面有 README 摘要/预览，非 Agent API；需包装为授权项目内的只读端点 |
| 受限只读文件 | 部分 | 列表/元信息/下载已有；路径安全覆盖白名单根/穿越/绝对路径/符号链接，**未见硬链接检查**；文件库未与项目绑定 |
| 文件操作审计 | 部分 | file-service 审计字段偏简，无 actor/project/request_id/IP；ai_center 审计表结构更完整但 `apps/` 无写入服务；401/403 拒绝未落审计；面板无审计页 |
| 面板连接信息 | **缺失/部分** | Agents 页接真实只读后端，但授权项目/级别固定渲染 `—`，无 Base URL/Token/授权项目；部分卡片仍用 `mock.ts` 演示数据 |
| MCP / Agent 运行时 | **缺失** | `apps/mcp`、`apps/agent` 均为空目录；无传输层、工具注册表、任务队列或 Runner |

### 6.3 不依赖执行隔离、可安全先做的功能（本期可做）

1. Agent 身份管理（创建、启用/停用；停用即令其 Token 失效）。
2. 独立 Token：一次性明文签发、库内仅存哈希、可撤销/可过期、常量时间校验。
3. 项目注册（仅登记白名单受控根内目录）与项目授权（先只授 `read`）。
4. Agent 可访问项目列表（按 Token 反查授权集合过滤）。
5. HTTP API 连接入口（绑回环，只读 + 元数据）。
6. 项目说明/开发指令读取（授权项目内受限只读）。
7. 受限项目文件读取/列表（项目根白名单 + 路径规范化 + 拒绝符号/硬链接/绝对路径/穿越 + 大小/类型/分页/速率上限）。
8. 文件操作审计，含鉴权失败与越权拒绝（success/denied/failed）。
9. 管理面板展示真实 Base URL、Token 状态（掩码/首次明文）、授权项目与审计记录。

### 6.4 必须等待 Runner、本期明确不做

任意 Shell/命令字符串与子进程派生；依赖安装/包管理/网络拉取；构建/编译/测试执行；进程启停/端口/监督操作；Agent 侧任意写正式目录（本期连项目内写也先不开放，受控原子写另评）；网络出站工具与内网/元数据访问；MCP 业务工具、Agent 会话/任务队列/运行循环；跨项目访问与读取 secrets/正式数据库/备份/宿主配置。

### 6.5 最小交付如何“真正可用”而非演示数据

闭环：管理端创建 Agent 并签发独立 Token → 注册白名单内项目目录并授予 `read` → Agent 持 Bearer Token 经 HTTP 列出授权项目、读取 README/指令与受限只读文件 → 成功与拒绝全程落审计 → 面板展示真实 Base URL、Token 状态、授权项目与审计。

消除 mock 的三个硬指标：**真实 Token**（库内哈希、可撤销/过期，替代共享静态文件 Token）、**真实项目文件**（来自注册目录磁盘文件树，替代 `mock.ts` 的 `grantedProjects/permissionLevel`）、**真实审计落库**（替代演示审计条目）。验收用 `phase0b-test` 合成数据走通全链路与越权拒绝，不碰正式库与正式目录。

### 6.6 只读文件 API 的安全前提（缺一不可）

项目根白名单（不接受自由根参数）；`resolve/realpath` + `commonpath` 包含校验；拒绝绝对路径/`..`/符号链接逃逸，**补硬链接检查**；本期只读，未来受控写须临时文件+事务+回滚+配额+版本/软删除；大小/类型/分页/速率上限；Token 最小权限、按项目裁剪、可撤销、不明文入库/入日志/长期存前端；secrets/正式库/备份/`.git`/缓存/密钥后缀不可被项目根解析覆盖。

> 边界声明：**同一 UID 下的目录划分不是 OS 级隔离。** 目录前缀、cwd、`shell=False`、独立 Token/端口/数据库只能降低耦合，不能充当 Agent 安全执行边界。

---

## 7. 未解决问题及风险

| 编号 | 问题/风险 | 状态 | 建议处置 |
|---|---|---|---|
| O1 | 免密 `(ALL) NOPASSWD: ALL` 与平台下发的 `/etc/sudoers.d/user` | BLOCKED（需服务商/平台管理员） | 单独维护窗口收敛并确认是否被启动流程重写；本轮不尝试绕过 |
| O2 | 无独立 UID、无容器/bwrap、cgroup 只读、namespace/Landlock/Seccomp 不满足执行隔离 | BLOCKED | 执行面走独立 Runner（B），或由平台补齐原语后再评估本机（A） |
| O3 | 正式 secrets/数据库/备份与服务同 UID 1234，Agent 进程可读 | 未消除 | 执行面隔离 + 控制面只读最小权限；Runner 不挂载正式 secrets/库/备份 |
| O4 | ai_center 写入层在 P5 被清理，`apps/` 无对应 DDL/迁移/访问层；`agents/permissions/audit_logs` 列结构来自 prior 验收记录 | PARTIAL | MVP1.4 实施前以只读 `PRAGMA table_info` 复核；迁移走单独评审与备份，不手工改正式库 |
| O5 | 现有路径安全缺硬链接检查；文件库未与项目绑定；审计缺 actor/project/request_id/IP，拒绝动作不落审计 | 已定位缺口 | 纳入 MVP1.4 后端与审计改造 |
| O6 | 文件名含 `key` 的日志（`preview/admin-panel-mvp1/logs/public-tunnel-lhr-key-test.log`）是否含真实密钥未读取（Phase 0B D4 遗留） | NOT TESTED | 单独授权只读审计，确认后轮换并清理 |
| O7 | 正式目录当前无真实用户文件，内容级恢复仅以合成数据证明 | PARTIAL | 产生真实文件后重新备份并重复恢复演练 |
| O8 | 第三方托管 Runner（C）的数据出境/供应链合规、具体价格与可用性未核实 | NOT TESTED | 选定前做合规与成本评估；正式 secrets 不下发第三方 |
| O9 | 网络出站仅有 `no_proxy` 环境变量线索，无强制默认拒绝/白名单 | 未消除 | 执行面在 Runner 侧做默认拒绝 + 依赖源白名单 + 元数据/内网阻断实测 |

---

## 8. 下一阶段最小实施计划（MVP1.4 候选，RECOMMENDED，本轮不实施）

目标：少量迭代内交付“外部 Agent 可真实连接、列项目、读说明与受限文件、操作可审计”的控制面；不触碰执行面。

1. **数据模型（ai_center 增量，迁移单独评审）**
   - Agent Token：`token_id, agent_id, token_hash, token_prefix, issued_at, expires_at, revoked_at, last_used_at`；`token_hash`、`agent_id` 索引；一个 Agent 同时仅一个有效 Token。
   - 项目登记：`project_id, name, root_rel_path, manifest, enabled, created_at, updated_at`；根路径必须在白名单受控根内。
   - 项目授权：`agent_id, project_id, permission_mode(read/write), constraints(JSON), created_at, updated_at`，唯一 `(agent_id, project_id)`；或演进 `agent_permissions` 增加 `resource_type='project'`，**二选一，避免两套权限语义并存**。
   - 审计对齐 ai_center `audit_logs`（actor_type=agent、actor_id、resource、result、detail_summary 脱敏、ip_or_host、request_id、时间）。
2. **后端 API**
   - 管理写路由（受管理 Token 保护，与现有只读监控分离）：创建/停用 Agent、签发/撤销 Token、项目登记与授权、查询连接信息。
   - Agent 认证依赖：哈希反查 + 启用/过期/撤销校验，常量时间比较，401/403 落审计。
   - Agent 只读路由：`GET /agent/projects`、`GET /agent/projects/{id}`（README/元信息）、`GET /agent/projects/{id}/files`、`GET /agent/projects/{id}/files/download`；复用路径安全并补硬链接拒绝；回环绑定；Agent 凭据不开放任何写方法。
3. **前端（`preview/admin-panel-mvp1`，不改 `apps/website` 静态站）**
   - Agents 页：新建表单、Token 一次性展示与掩码、停用/撤销、连接信息区（Base URL、Token 状态、授权项目）。
   - Projects 页：项目登记与 Agent 授权分配（只读级别起步）。
   - 审计视图：按 Agent/项目/结果/时间过滤的真实记录；移除 Agent 卡片的 mock 分支。
4. **审计**：覆盖认证成功、授权项目读取、文件列表/下载、各类拒绝；敏感参数哈希与摘要脱敏；管理端只读审计查询。
5. **测试/验收（合成数据放 `phase0b-test`，不碰正式库/目录）**
   - 凭据：明文仅一次、库内无明文、撤销/停用/过期即时失效、错误比较不泄露 Agent 存在性。
   - 授权：只能列/读被授权项目，越权返回 403/404 且审计 denied。
   - 路径安全：绝对路径/`..`/符号链接/硬链接/敏感后缀/secrets/`.git` 全拒绝；合法文件可读。
   - 审计可回查、request_id 可串联；路由清单评审确认不存在命令/进程/网络/写文件端点。
   - 回归：management-api 只读行为与 file-service 上传库行为不被破坏；数据库仍由既有迁移/服务管理。
6. **明确不做（MVP1.4 排除）**：Shell/命令、依赖安装、构建、进程启停、Agent 侧写/删/改、出站网络、MCP 与任务运行循环、跨项目与 secrets/库/备份访问、本机隔离改造（属平台维护窗口）。

> 进入执行面（Phase 1B/1C）的前置门槛不变：独立 UID、可验证文件系统边界、真实沙箱/容器执行器、网络默认拒绝与白名单、资源限额与进程回收、全量审计与可恢复。未满足前不开放。

---

## 9. 文件修改清单

**正式路径（`apps/`、`data/`、`config/`、`bootstrap/`、`runtime/`、`preview/`）：0 修改。**
前后快照比对：7370 个文件，`changed=0 / added=0 / removed=0`（含大小、权限、mtime_ns、inode、SHA-256）。证据：`evidence/phase0c-integrity/formal-baseline-pre.json`、`formal-baseline-post.json`。

本轮新增（全部位于 `phase0b-test/`，共 35 个文件）：

- 测试产物 `03-content-restore/`：`content_backup.py`、`content_restore.py`、`security_tests.py`、`package_evidence.py`、`source-manifest.json`、`archive-metadata.json`、`restore-verification.json`、`security-checks.json`、`archive/content.tar`、`source/`（5 文件 + 3 目录）、`restore/`（恢复副本）、`security/{traversal,absolute,symlink,hardlink}/evil.tar`。
- 证据 `evidence/phase0c-restore/`：4 个 JSON + `summary.md` + `scripts/`（3 脚本副本）。
- 证据 `evidence/phase0c-runner/`：11 个只读调查文本（sudo、sudoers 来源、平台进程、元数据线索、隔离工具/配额、网络、属主/secrets 元数据、账号、现有服务、复用 Phase 0B 证据、调查笔记）。
- 证据 `evidence/phase0c-product-decision.md`：产品能力矩阵与 MVP1.4 分析。
- 证据 `evidence/phase0c-integrity/`：正式路径前后基线。
- 报告：`reports/MVP1.3-phase0c-final-report.md`（本轮唯一报告）。

未修改：P1–P5 正式源码、正式数据库、secrets、平台服务配置、Caddy/Nginx/Supervisor/启动脚本、sudoers；未创建/删除系统用户；未安装软件；未启动公网服务。

---

## 10. 测试结果与必要证据

| 域 | 结果 | 关键证据 |
|---|---|---|
| 合成文件字节级恢复 | **PASS**（5 文件 + 3 目录，哈希/权限/mtime 全一致） | `evidence/phase0c-restore/restore-verification.json`、`summary.md` |
| 归档安全拒绝 | **PASS**（穿越/绝对路径/符号/硬链接/覆盖保护 5 项） | `evidence/phase0c-restore/security-checks.json` |
| 归档元数据 | PAX，20480B，SHA `57de3ccc…` | `evidence/phase0c-restore/archive-metadata.json` |
| sudo 现状 | 两条 `(ALL) NOPASSWD: ALL` 仍存在；来源高度疑似平台启动下发 | `evidence/phase0c-runner/sudo-availability.txt`、`sudoers-source.txt`、`platform-provisioning-and-processes.txt` |
| 同机隔离可行性 | **BLOCKED**（无第二 UID、无容器/bwrap、cgroup 只读、namespace/Landlock/Seccomp 不满足） | `evidence/phase0c-runner/isolation-tool-and-quotas.txt`、`reused-phase0b-isolation-evidence.txt` |
| 独立 Runner 选型 | **RECOMMENDED** 首选 B、备选 C、A 不建议 | 本报告第 4 节；`evidence/phase0c-runner/runner-investigation-notes.txt` |
| 产品控制面可行性 | **RECOMMENDED** 可先做；执行面等待 Runner | `evidence/phase0c-product-decision.md` |
| 正式数据完整性 | **PASS**（7370 文件前后零变更） | `evidence/phase0c-integrity/formal-baseline-{pre,post}.json` |
| 数据库恢复 | 本轮未重复测试（Phase 0B 已 PASS） | `reports/MVP1.3-phase0b-restore-report.md` |
| 真实用户文件恢复 | **NOT TESTED**（正式目录仍为空，待真实文件） | Phase 0B 恢复报告 §C.3、本报告 §3.4 |

### 证据索引

- 恢复补证：`phase0b-test/evidence/phase0c-restore/`；可复跑脚本：`phase0b-test/03-content-restore/{content_backup,content_restore,security_tests}.py`。
- Runner/sudo：`phase0b-test/evidence/phase0c-runner/`。
- 产品决策：`phase0b-test/evidence/phase0c-product-decision.md`。
- 完整性：`phase0b-test/evidence/phase0c-integrity/`。
- 历史依据（不重复执行）：`reports/MVP1.3-phase0b-{restore,environment-security,isolation-test,security-assessment,next-stage-plan}*.md`。

---

## 附：最终交付摘要（供快速决策）

- **本轮总体结论：** 恢复补证通过；Runner 首选独立主机/VM（B），备选托管沙箱（C），同机（A）当前不成立；产品控制面可立即开工，执行面等待 Runner。
- **恢复补证是否通过：** 是，**PASS**（合成普通/中文/二进制/多级目录字节级与元数据一致，5 类安全拒绝全部通过）。
- **首选 Runner：** 方案 B 独立 Runner 主机/VM，Personal Cloud 仅经 HTTP API 调度，不挂载正式 secrets/库/备份。
- **是否需要更换服务器环境：** 有条件。平台补齐独立用户/可写 cgroup/网络策略/沙箱运行时并收敛 sudo 前，不建议本机开放执行；否则采用独立执行平面。
- **下一阶段最小可交付：** Agent 身份与独立 Token、项目注册与 `read` 授权、Agent 列出授权项目与受限只读文件、全程审计、面板连接信息；不含 Shell/依赖/构建/启动/写/出站网络。
- **唯一总报告：** `reports/MVP1.3-phase0c-final-report.md`。
- **待用户决定：** ①是否授权平台维护窗口收敛 sudo/建独立用户/补隔离；②Runner 选 B 还是 C、是否 provision 独立主机；③是否批准 MVP1.4 控制面开发；④是否授权遗留密钥日志只读审计与轮换。
