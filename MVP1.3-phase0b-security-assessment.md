# Personal Cloud MVP1.3 Phase 0B-D 恢复与隔离综合风险评估

- 评估时间：2026-12-25T19:36:51+08:00（Asia/Shanghai）
- 评估范围：Phase 0B-A 环境安全调查、Phase 0B-B 备份恢复演练、Phase 0B-C 无害隔离验证
- 项目根目录：`/home/user/personal-cloud`
- 本轮性质：受控实施、恢复验证、安全隔离能力调查；未开发业务功能
- 证据报告：
  - `/home/user/personal-cloud/reports/MVP1.3-phase0b-environment-security-report.md`
  - `/home/user/personal-cloud/reports/MVP1.3-phase0b-restore-report.md`
  - `/home/user/personal-cloud/reports/MVP1.3-phase0b-isolation-test-report.md`
- 机器证据目录：
  - `/home/user/personal-cloud/phase0b-test/evidence/security/`
  - `/home/user/personal-cloud/phase0b-test/evidence/restore/`
  - `/home/user/personal-cloud/phase0b-test/evidence/isolation/`

> 本报告只基于本轮真实命令、恢复副本检查和无害隔离探测。理论能力不等同于当前可用能力；目录、cwd、`shell=False`、路径前缀检查、独立 Token/venv/数据库/端口均不构成操作系统级隔离。

---

## 1. 最终验收结论

### 1.1 恢复演练结论：`PARTIAL`

| 恢复对象 | 结论 | 已验证内容 | 未验证/限制 |
|---|---|---|---|
| `file_service.db` | **PASS** | 独立副本可打开；`integrity_check=ok`；外键违规 0；4 张表、记录数、SQLite 版本、大小、SHA256 与备份清单一致；WAL/SHM 侧车字节一致 | 无 |
| `ai_center.db` | **PASS** | 独立副本可打开；`integrity_check=ok`；外键违规 0；8 张表、记录数、SQLite 版本、大小、SHA256 与备份清单一致；WAL/SHM 侧车字节一致 | 无 |
| `uploads-files.tar` | **PASS（仅目录结构与元数据）** | 3 个目录成员、权限、属主、mtime、归档哈希和安全提取策略均通过 | 归档内 0 个普通文件，无法验证真实用户文件内容恢复 |
| `documents.tar` | **PASS（仅目录结构与元数据）** | 1 个目录成员、权限、属主、mtime、归档哈希和安全提取策略均通过 | 归档内 0 个普通文件，无法验证真实用户文件内容恢复 |
| 正式业务数据影响 | **PASS（未受影响）** | 12 个正式路径恢复前后大小、mtime、inode、权限、哈希一致；未用 SQLite 打开正式库，未写入正式路径 | 无 |

**判定理由：**两个数据库的独立恢复与完整性验证通过；两个归档的目录结构、元数据和归档完整性通过。但备份时刻源目录没有普通文件，文件内容级恢复没有可验证对象，因此按“全部验证通过才 PASS”的规则，总演练结论只能是 `PARTIAL`，不能写成完整文件内容恢复 PASS。

### 1.2 隔离能力结论：基础原语 `PARTIAL`；满足 Agent 开发任务的可靠 OS 隔离目标为 `BLOCKED`

| 维度 | 状态 | 实际证据 |
|---|---|---|
| OS 用户身份隔离 | **FAIL / 不可用** | 测试进程与参考正式服务同为 UID/GID `1234`；无第二隔离用户；同 UID 进程可访问该用户权限范围内的文件 |
| User Namespace | **PASS（有限）** | `unshare -U` 退出码 0；user+net、user+pid、user+mount、user+net+pid 组合可创建 |
| 裸 Mount/PID/Network Namespace | **BLOCKED** | 单独 `unshare -m/-p/-n` 均为 `Operation not permitted`；必须依附 user namespace |
| UID/GID 映射 | **PASS 采集，但无宿主身份映射** | user namespace 内 `uid_map/gid_map` 字节长度为 0；`newuidmap/newgidmap` 不存在 |
| Network Namespace | **PARTIAL** | `unshare -Urn` 可创建一次性 netns；内部无接口/路由，`127.0.0.1:1` 返回 Network unreachable。该结果只证明 netns 视图可创建，不证明出站网络被限制 |
| Landlock 强制文件访问控制 | **BLOCKED** | ABI 3、ruleset 句柄可创建；`add_rule` 返回 EPERM，`restrict_self` 返回 EINVAL；规则未生效，不能作为拒绝证据 |
| Seccomp | **NOT TESTED / 当前无过滤** | 当前 `Seccomp=0`、`NoNewPrivs=0`；本轮未安装私有过滤器，也未修改全局策略 |
| cgroup 资源隔离 | **BLOCKED** | `/sys/fs/cgroup` 只读挂载，进程位于根组 `0::/`；普通用户不能创建业务子组；`pids.max=max`，无独立 CPU/内存/PID 限额 |
| 容器/Bubblewrap | **BLOCKED / 缺失** | `docker/podman/ctr/runc/containerd/nerdctl/lxc-run` 均不存在；`bwrap`、`firejail`、`newuidmap/newgidmap` 不存在；本轮禁止安装 |
| 子进程回收与正式服务影响 | **PASS** | 自启子进程退出码 0，`/proc/<pid>` 消失；仅操作 `phase0b-test`，未连接/重启正式服务，未新建监听端口 |

**判定说明：**如果验收口径是“是否存在部分可复用的 namespace 原语”，结论为 `PARTIAL`；如果验收口径是“是否已经具备承载外部 Agent 构建、安装、启动任务的可靠 OS 级隔离”，当前结论是 **`BLOCKED`**。原因是身份边界、强制文件边界、网络出站策略、资源限额和系统调用过滤均未形成可验证的完整闭环。

### 1.3 外部 Agent 开发准备度：`BLOCKED`（针对完整开发执行面）

当前**不具备**允许外部 AI Coding Agent 在服务器上执行构建命令、安装依赖、启动项目服务或获得任意 Shell 的安全条件。

- 可以在明确用户批准、无命令执行、无依赖安装、无服务启动、无网络访问、无 secrets 读取的前提下，继续设计或实施**极窄的只读/受控文件 API 原型**；但这只能作为下一阶段受控实验，不等于 Agent 执行环境就绪。
- 目录隔离、cwd、`shell=False`、路径前缀校验、独立 venv/Token/数据库/端口，均不能替代 OS 用户、容器/沙箱、网络和资源隔离。
- Phase 0A 备份通过、Phase 0B 数据库恢复通过，均不代表可以开放 Agent Shell。

---

## 2. 十项安全问题评估

| # | 问题 | 当前判断 | 风险等级 | 实际证据与解释 |
|---:|---|---|---|---|
| 1 | 能否安全建立独立项目工作空间？ | **当前不能作为不可信 Agent 的安全边界** | 高 | 项目目录可创建，但项目文件统一归 UID/GID `1234`，Agent 与正式服务共享身份；目录独立不构成 OS 隔离。未来可在独立用户/沙箱中建立工作空间，但当前未落地。 |
| 2 | 能否安全允许 Agent 读取项目文件？ | **无限制读取不可行；窄范围受控读取可作为条件性实验** | 高 | 同 UID 下 Agent 可访问该用户有权读取的数据库、配置和 secrets；`config/secrets` 与 `data/sqlite` 虽为 700/600，但对同一 UID 不构成边界。若只开放经评审的项目根白名单、禁止符号链接/绝对路径、只返回文件内容且不提供执行能力，可降低风险，但仍不是 OS 隔离。 |
| 3 | 能否安全允许 Agent 修改项目文件？ | **当前不能向外部 Agent 开放广泛写入** | 高 | 写入进程与正式服务同 UID/GID；一旦写入路径校验或 Agent 行为被绕过，可影响同属主的源码、配置、数据库和备份。需要独立工作区、原子写、备份/回滚、审计、配额和沙箱约束。 |
| 4 | 能否安全允许 Agent 执行构建命令？ | **不能** | 严重 | 构建命令可读取环境变量/密钥、访问网络、执行依赖脚本并产生子进程；当前无独立 UID、无可用容器/bwrap、无 Landlock 强制规则、无 Seccomp 过滤、无业务 cgroup 限额。 |
| 5 | 能否安全允许 Agent 安装依赖？ | **不能** | 严重 | 依赖安装会触发网络访问、包脚本和潜在任意代码执行；默认网络未证明受限，且当前身份具备免密 sudo 配置风险。依赖源白名单、代理、签名/锁定文件和沙箱均未验证。 |
| 6 | 能否安全允许 Agent 启动项目服务？ | **不能** | 严重 | 启动服务会占用端口、读取配置/密钥、访问数据库并可能形成持久进程；当前无进程/网络/资源隔离，也未验证服务端口与现有 Caddy/Nginx/Supervisor 的冲突边界。 |
| 7 | 是否需要独立 Linux 用户？ | **是，必要但不充分** | 高 | 独立低权 Agent 用户和服务账户是 Unix DAC 边界的基础；但仅创建用户仍缺少网络、进程、资源和系统调用约束。本轮禁止 sudo，未创建用户，也未验证 root 变更是否可在单独授权窗口执行。 |
| 8 | 是否需要容器或其他 OS 级隔离？ | **对构建/安装/启动类任务是必需** | 高 | 当前无容器运行时和 bwrap；user namespace 仅部分可用，Landlock 未强制，cgroup 只读。至少需要容器/强沙箱运行时，或由平台放行并验证 namespace、Seccomp、Landlock、cgroup、网络策略的组合方案。 |
| 9 | 是否需要更换服务器运行环境？ | **取决于平台能否完成硬化；不可行时应使用外部执行平面** | 中高 | 当前环境本身是容器化沙箱，cgroupfs 只读、无容器运行时、无 bwrap。若平台不能授予独立用户、可写 cgroup、网络策略和沙箱运行时，应把 Agent 任务放到独立 VM/容器/Runner，Personal Cloud 只保留控制面、文件存储和审计。 |
| 10 | 当前平台是否存在无法绕过的权限限制？ | **存在本轮已观测限制；但不能把“本轮禁止 sudo”误写成“技术上永远无法变更”** | 高 | 已观测：cgroupfs 只读、裸 namespace EPERM、Landlock 规则 EPERM/EINVAL、无容器/bwrap/newuidmap、无 CAP_NET_ADMIN、无 ACL 工具。另一方面，`sudo -n -l` 显示 `(ALL) NOPASSWD: ALL`，说明配置层面存在全量提权面；本轮按禁令未使用 sudo，因此未验证用户创建、sudoers 修改或平台配置变更的实际结果。该差异必须由用户/平台管理员在单独授权窗口确认。 |

---

## 3. 关键风险链

### 3.1 免密全量 sudo 是最高优先级风险

2026-12-25T19:25:09+08:00 的只读检查显示：

```text
sudo -n true
rc=0

sudo -n -l
Matching Defaults entries ...
User user may run the following commands ...
    (ALL) NOPASSWD: ALL
    (ALL) NOPASSWD: ALL
```

当前普通进程同时具有：

- `Uid/Gid=1234`；
- `CapEff=0`、`CapPrm=0`；
- `NoNewPrivs=0`；
- `Seccomp=0`；
- 宽泛的 `CapBnd=000001ffffffffff`。

这意味着当前有效能力虽然为 0，但一旦业务代码或 Agent 任务获得命令执行点，就可能通过已配置的免密 sudo 直接获得 root，从而绕过用户态 namespace、文件权限或应用层路径检查。**在 sudoers 最小化和 Agent 执行面隔离完成前，不应开放任意命令执行。**

本轮没有修改 sudoers，也没有使用 sudo 执行任何操作。

### 3.2 同一 UID/GID 使“多服务隔离”不成立

项目源码、数据库、备份、secrets 元数据和多个业务进程均归 UID/GID `1234`。文件权限 700/600 只能阻止其他本地用户，不能阻止同一 UID 下被攻陷的 Agent 进程读取或修改。

因此，以下措施不能作为安全边界：

- 不同项目目录；
- 不同 `cwd`；
- `shell=False`；
- 应用层路径前缀检查；
- 不同 API Token；
- 不同 Python 虚拟环境；
- 不同 SQLite 数据库；
- 不同端口。

### 3.3 网络与依赖执行没有形成可验证策略

隔离 netns 中的回环测试只能证明一次性网络命名空间可创建，不能证明默认网络出口被限制。本轮没有修改防火墙、路由、代理或网络策略，也没有探测云元数据、内部管理接口或其他内部服务。

因此，未来 Agent 任务在默认网络下应按“可访问当前用户可访问的网络资源”对待，不能假设其只能访问依赖源。

### 3.4 资源限制不足会放大构建/安装风险

- 外层 cgroup 内存上限约 8 GiB，无 swap；
- CPU 配额为 4 核；
- `pids.max=max`，未限制进程数；
- 普通用户无法在只读 cgroupfs 中创建业务子组；
- `ulimit` 仅见 `nofiles=20480`、`stack=8192`、core 关闭，进程数等未形成任务级限制。

构建或依赖安装可能产生大量子进程、磁盘写入和内存峰值；当前缺少任务级强制配额和 OOM 防护。

---

## 4. 已具备的有利基础

尽管执行面隔离不足，以下基础事实有利于后续受控建设：

1. **数据库备份可在独立目录恢复**：两个 SQLite 数据库均通过完整性、外键、结构、记录数和哈希核对。
2. **归档安全提取策略可工作**：危险路径、符号链接、硬链接、设备文件和目录穿越均被策略覆盖；本轮未发生越界写入。
3. **正式业务数据未被恢复过程修改**：恢复只写入 `phase0b-test/01-restore`，正式路径前后元数据和哈希一致。
4. **项目敏感目录已有基础 DAC 权限**：`config/secrets`、`data/sqlite`、上传目录为 700，敏感文件为 600；但这不是同 UID 内隔离。
5. **user namespace 及部分组合 namespace 可创建**：为后续用户态沙箱或受限执行器保留了一定技术空间，但必须补齐身份映射、挂载、网络、Seccomp 和资源限制。
6. **测试过程未影响正式服务**：未启动/停止服务、未修改端口、未使用批量终止命令。

---

## 5. 恢复能力的后续补证要求

当前归档内没有普通文件，因此还不能声称“真实用户文件内容级恢复”已通过。下一阶段应在**不触碰正式数据**的前提下完成以下补证：

1. 在 `phase0b-test` 下构造含普通文件、子目录、中文文件名、二进制文件和权限/时间戳差异的合成归档；
2. 执行与本轮相同的安全提取、哈希、权限、mtime 和路径穿越检查；
3. 验证损坏归档、异常路径、符号链接、硬链接、绝对路径和覆盖已有文件时均被拒绝；
4. 若未来正式源目录产生真实文件，重新执行 Phase 0A 备份并重复 Phase 0B-B 恢复演练；
5. 对 SQLite 备份增加恢复后的业务查询冒烟测试和迁移前副本验证，而不仅是 `integrity_check`。

---

## 6. 总体风险等级

| 领域 | 等级 | 结论 |
|---|---|---|
| 正式备份可恢复性 | 中低风险（当前备份对象范围内） | 数据库恢复 PASS；归档结构/元数据 PASS；真实文件内容恢复待补证 |
| 正式数据被恢复过程影响 | 低风险 | 本轮未影响正式数据 |
| 同 UID/GID 横向访问 | **高风险** | 不构成服务间或 Agent 间 OS 身份隔离 |
| 免密 sudo 提权 | **严重风险** | 任何命令执行点都可能升级为 root，必须优先收敛 |
| Agent 构建/安装/启动执行面 | **严重风险 / 当前 BLOCKED** | 不具备安全执行条件 |
| 网络出站与依赖源控制 | **高风险 / 未验证** | 无默认拒绝或白名单证据 |
| CPU/内存/进程/磁盘配额 | **中高风险** | 业务 cgroup 子组不可写，任务级限额不足 |
| 外部 Agent 开发准备度 | **BLOCKED** | 完整开发执行面不得开放；窄只读 API 只能作为批准后的受控实验 |

---

## 7. 结论边界

- 本报告没有把“内核支持某项技术”写成“当前用户可使用”，也没有把一次性 namespace 探测写成完整容器隔离。
- 本报告没有把目录独立、cwd、`shell=False`、路径检查、独立 Token/venv/数据库/端口认定为 OS 隔离。
- 本轮未使用 sudo，因此未验证创建用户、修改 sudoers、安装软件或修改系统配置的实际结果；这些事项必须在单独授权窗口执行。
- 恢复演练通过只证明备份副本可还原，不代表可以开放 Agent Shell、文件写入 API、依赖安装或服务启动能力。
