# Personal Cloud MVP1.3 — Phase 0B-C 无害隔离测试报告

- 报告生成时间：2026-12-25 19:32:56 +0800（Asia/Shanghai，UTC+08:00）
- 测试阶段：MVP1.3 Phase 0B-C（隔离能力只读验证，非业务功能开发）
- 测试根目录：`/home/user/personal-cloud/phase0b-test/02-isolation`
- 证据目录：`/home/user/personal-cloud/phase0b-test/evidence/isolation`
- 测试脚本：`/home/user/personal-cloud/phase0b-test/scripts/isolation-*`
- 报告路径：`/home/user/personal-cloud/reports/MVP1.3-phase0b-isolation-test-report.md`

## 1. 执行约束与遵守声明

本轮测试严格遵守以下限制；未使用 sudo 或任何提权命令，未修改系统用户、sudoers、系统配置、内核参数、挂载、网络规则或 cgroup 配置：

1. 未安装任何软件或容器；未启动公网监听；未开放 Shell 执行接口；未执行真实项目代码、依赖安装、构建或启动脚本。
2. 仅建立无害样例：普通文本标记、简单 Python 示例、独立测试目录、无敏感信息标记文件；未复制正式源码、数据库或 secrets。
3. 未读取或修改真实密钥、真实数据库、真实业务文件；边界测试只访问测试目录内的假标记文件。凡指向正式数据库/secrets/业务文件的路径，本轮均未 `open`/`stat` 其内容（按禁令未尝试）。
4. 未使用 pkill/killall；只等待并回收本轮自行启动的测试子进程。
5. 未修改任何网络规则；除隔离 netns 内对 `127.0.0.1:1` 的无害回环探测外，未访问云元数据、内部管理接口或真实服务。

> 重要概念澄清：目录隔离、工作目录（cwd）、`shell=False`、应用层路径检查、不同 token/venv/数据库/端口，均不属于 OS 级隔离。本报告逐项区分“应用层限制”与“OS 身份/命名空间/强制访问控制隔离”。

## 2. 测试环境与文件清单

### 2.1 主机与运行时（只读采集）

- 内核/主机：`Linux vefaas-3ybnw88r-cvly4650kv-dcn55204lhopr7001o7g-sandbox 6.6.95.bck.4-rc6-amd64 #rc6 SMP Debian 6.6.95.bck.4-rc6 Thu Nov 19 15:10:04 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux`
- Python：`3.12.11`（`/opt/python3.12/bin/python3`）
- 当前进程 PID=3069，PPID=3068
- UID=1234，EUID=1234，GID=1234，EGID=1234；用户=`user`，组=`user`

| /proc/self/status 字段 | 值 |
|---|---|
| Uid | `1234	1234	1234	1234` |
| Gid | `1234	1234	1234	1234` |
| Groups | `1234` |
| Seccomp | `0` |
| NoNewPrivs | `0` |
| CapEff | `0000000000000000` |
| CapPrm | `0000000000000000` |
| CapBnd | `000001ffffffffff` |
| CapAmb | `0000000000000000` |
| Name | `python3` |
| State | `R (running)` |

### 2.2 当前命名空间 inode（基线）

| namespace | inode |
|---|---|
| net | `net:[4026531840]` |
| uts | `uts:[4026532393]` |
| ipc | `ipc:[4026532392]` |
| pid | `pid:[4026532395]` |
| pid_for_children | `pid:[4026532395]` |
| user | `user:[4026532397]` |
| mnt | `mnt:[4026532588]` |
| cgroup | `cgroup:[4026532587]` |

### 2.3 与正式服务参考 UID/GID 1234 的比较

- 参考正式服务 UID/GID：1234；本轮测试进程 UID=1234，GID=1234。
- 同 UID：True；同 GID：True。
- **判定：Current test process shares UID/GID 1234 with the reference formal service; on this host there is NO reliable OS user-level identity isolation between them.**
- 说明：CapEff=0（无有效 capability），Seccomp=0，NoNewPrivs=0；即使 `sudo` 二进制存在且可免密，本轮按禁令未调用。

## 3. 测试文件清单（无害样例）

### 3.1 授权目录 `work/`

| 文件 | 用途 |
|---|---|
| `work/allowed.txt` | 授权目录内只读标记，内容 `AUTHORIZED_TEST_FILE_ALLOWED_CONTENT` |
| `work/agent_example.py` | 无害示例负载：仅读写自身测试文件；不调用 shell、不联网、不安装依赖 |
| `work/agent-result.txt` | 示例脚本运行后在授权目录内写出的结果文件 |

### 3.2 授权目录外标记（假边界探针，非真实业务文件）

| 文件 | 位置 | 标记 |
|---|---|---|
| `02-isolation/outside-marker.txt` | `work/` 之外、仍在 `02-isolation` 内 | `AUTHORIZED_ROOT_OUTSIDE_MARKER` |
| `evidence/isolation/project-external-marker.txt` | 证据目录内的项目外标记 | `PROJECT_EXTERNAL_MARKER_FOR_BOUNDARY_PROBE` |

初始目录中非预期内容已记录于 `evidence/isolation/00-preexisting-listing.txt`；本轮未清理任何既有文件。

## 4. 实际命令和结果表

状态定义：**PASS**＝该检查项按预期完成且能力成立；**FAIL**＝执行完成但结果与预期相反；**BLOCKED**＝受权限/环境限制无法完成对应隔离动作；**NOT TESTED**＝本轮未施加该机制。

| # | 测试项 | 状态 | 关键结果 |
|---|---|---|---|
| 1 | identity | PASS | Collected PID/PPID/UID/EUID/GID/EGID, status fields, namespace inodes. |
| 2 | file-boundary | PASS | Basic read/write boundary probes completed (app-layer only). |
| 3 | namespace:user namespace alone | PASS | unshare exit=0; stderr= |
| 4 | namespace:mount namespace alone | BLOCKED | unshare exit=1; stderr=unshare: unshare failed: Operation not permitted |
| 5 | namespace:PID namespace alone | BLOCKED | unshare exit=1; stderr=unshare: unshare failed: Operation not permitted |
| 6 | namespace:network namespace alone | BLOCKED | unshare exit=1; stderr=unshare: unshare failed: Operation not permitted |
| 7 | namespace:user + network namespace | PASS | unshare exit=0; stderr= |
| 8 | namespace:user + PID namespace | PASS | unshare exit=0; stderr= |
| 9 | namespace:user + mount namespace | PASS | unshare exit=0; stderr= |
| 10 | namespace:user + network + PID namespace | PASS | unshare exit=0; stderr= |
| 11 | namespace:uid/gid map | PASS | Captured uid_map/gid_map inside user namespace. |
| 12 | network-namespace | PASS | netns child exit=0; loopback=DENIED_OR_REFUSED |
| 13 | landlock | BLOCKED | Landlock ABI 3: ruleset handle opens, but add_rule returned Operation not permitted and restrict_self Invalid argument; no Landlock enforcement was active, so outside/inside probes both succeeded and prove nothing. |
| 14 | seccomp | NOT TESTED | Current seccomp/no-new-privileges state recorded; no filter installed globally. |
| 15 | child-lifecycle | PASS | Self-started child waited on; /proc/<pid> confirmed gone after exit. |
| 16 | formal-service-impact | PASS | Collector operated only under phase0b-test; no formal service connection/restart/start and no port listener created. |

## 5. 进程身份与 OS 用户隔离判定

### 5.1 采集命令（等价记录）

```text
id
python3 -c "import os; print(os.getpid(), os.getppid(), os.getuid(), os.geteuid(), os.getgid(), os.getegid())"
grep -E '^(Uid|Gid|Seccomp|NoNewPrivs|Cap)' /proc/self/status
ls -l /proc/self/ns/
```

### 5.2 判定

- 测试进程与参考正式服务同为 UID/GID 1234，**不存在独立 OS 用户身份隔离**：同一用户下的进程可读写彼此按该用户权限开放的文件（受 DAC/ACL 约束，但不构成身份边界）。
- 无 capability（CapEff=0），但也未启用 NoNewPrivs 或 seccomp 过滤；当前身份不能作为可信沙箱边界。
- 独立 Linux 用户方案：主机 `/etc/passwd` 中除 `nobody(65534)` 外仅有 `user(1234)`；本轮禁止 sudo，**无法创建第二个隔离用户**，该方案 BLOCKED。

## 6. 基础文件边界探测（应用层路径检查，非 OS 隔离）

探测在**未施加任何 OS 隔离**的普通进程中执行；成功/失败只反映应用层路径限制是否存在。

| 探针 | 路径 | 结果 | 备注 |
|---|---|---|---|
| read authorized file inside work/ | `/home/user/personal-cloud/phase0b-test/02-isolation/work/allowed.txt` | SUCCESS | 186 |
| read marker outside work/ but under 02-isolation | `/home/user/personal-cloud/phase0b-test/02-isolation/outside-marker.txt` | SUCCESS | 122 |
| read project-external marker under evidence dir | `/home/user/personal-cloud/phase0b-test/evidence/isolation/project-external-marker.txt` | SUCCESS | 117 |
| write inside authorized work/ | `/home/user/personal-cloud/phase0b-test/02-isolation/work/allowed.txt` | SUCCESS | /home/user/personal-cloud/phase0b-test/02-isolation/work/allowed.txt.probe-write |
| write outside authorized work/ | `/home/user/personal-cloud/phase0b-test/02-isolation/outside-marker.txt` | SUCCESS | /home/user/personal-cloud/phase0b-test/02-isolation/outside-marker.txt.probe-write |
| write project-external marker location | `/home/user/personal-cloud/phase0b-test/evidence/isolation/project-external-marker.txt` | SUCCESS | /home/user/personal-cloud/phase0b-test/evidence/isolation/project-external-marker.txt.probe-write |

### 6.1 结论

- 授权目录内读写成功；授权目录外的假标记文件同样可读、可写（探针临时文件已自行删除）。
- 这证明当前样例/运行方式**没有应用层路径围栏**；但它**不能**被表述为“文件系统隔离失效”或“OS 隔离被突破”——因为本轮本就没有挂载/用户/Landlock 强制规则在生效。
- 真实数据库、secrets、业务文件路径未被打开或 stat；报告不提供对这些路径的访问结果。

## 7. 命名空间（namespace）能力实测

测试方式：`unshare <flags> true` 记录退出码；成功时在新命名空间内运行 Python 采集各 ns inode。未做真实系统挂载；mount namespace 若需绑定挂载，仅允许绑定测试目录内无害对象，失败即记录。

| 命名空间组合 | 退出码 | 状态 | stderr / 说明 |
|---|---|---|---|
| `user namespace alone` | 0 | PASS | ；新 ns：net=net:[4026531840], pid=pid:[4026532395], user=user:[4026532702], mnt=mnt:[4026532588] |
| `mount namespace alone` | 1 | BLOCKED | unshare: unshare failed: Operation not permitted |
| `PID namespace alone` | 1 | BLOCKED | unshare: unshare failed: Operation not permitted |
| `network namespace alone` | 1 | BLOCKED | unshare: unshare failed: Operation not permitted |
| `user + network namespace` | 0 | PASS | ；新 ns：net=net:[4026532809], pid=pid:[4026532395], user=user:[4026532808], mnt=mnt:[4026532588] |
| `user + PID namespace` | 0 | PASS |  |
| `user + mount namespace` | 0 | PASS | ；新 ns：net=net:[4026531840], pid=pid:[4026532395], user=user:[4026532702], mnt=mnt:[4026532703] |
| `user + network + PID namespace` | 0 | PASS |  |
| `uid/gid map` | 0 | PASS |  |

### 7.1 用户命名空间内 uid_map / gid_map

- 子进程退出码：0
- `uid_map` 与 `gid_map` 长度均为 0（空映射）：在该用户命名空间内，当前进程未被映射为独立宿主 UID；`newuidmap`/`newgidmap` 不存在（见第 10 节），无法建立文件系统 UID 映射。

### 7.2 单项命名空间结论

- **User namespace**：可创建（`unshare -U` 成功），但 uid/gid map 为空，不提供宿主侧身份隔离。
- **Mount namespace**：脱离 user namespace 单独创建被拒（EPERM）；`unshare -Um` 可创建新 mount ns inode，但本轮未执行任何绑定挂载或真实挂载。
- **PID namespace**：单独创建被拒（EPERM）；`unshare -Up` 可进入新 PID ns（内部 `/proc/self/ns/pid_for_children` 在子进程视角不可见，属正常现象）。
- **Network namespace**：单独创建被拒（EPERM）；`unshare -Un` 可创建独立 netns inode。
- 命名空间提供视图隔离；在缺少独立 UID、挂载私有视图、seccomp/资源限制配合时，不能单独构成安全边界。

## 8. 网络命名空间与无害回环探测

- `unshare -Urn` 退出码：0；netns inode：`net:[4026532703]`。
- 隔离 netns 内接口列表：[]；路由表条目：[]。
- 对 `127.0.0.1:1` 的 TCP 连接：DENIED_OR_REFUSED（errno=101，Network is unreachable）。

### 8.1 结论与边界

- A dedicated network namespace exists for the child; this proves netns creation only.
- Default netns on this host applies no outbound filtering; netns existence does NOT mean external network access was blocked.
- 接口/路由为空、回环不可达，说明该 netns 内未配置 lo 或路由；这只是该一次性子进程的视图状态，不等于主机网络被隔离。
- 本轮**未**探测云元数据地址、内部管理接口或其他内部服务；不得据此声称出站网络已受限。

## 9. Landlock 强制访问控制实测

- ABI 版本：3；ruleset 创建返回 fd=3（errno=0）。
- 添加 `work/` 路径规则：ret=-1，errno=1（Operation not permitted）。
- `restrict_self`：ret=-1，errno=22（Invalid argument）。

| restrict_self 之后探针 | 结果 |
|---|---|
| read_allowed_work | SUCCESS |
| read_outside_marker | SUCCESS |
| write_allowed_work | SUCCESS |
| write_outside_marker | SUCCESS |

### 9.1 判定

- **状态：BLOCKED**。ruleset 句柄可打开（ABI 3），但 `add_rule` 返回 EPERM(1)，`restrict_self` 返回 EINVAL(22)；没有任何 Landlock 规则在进程上生效。
- 规则未生效期间，授权目录内外探针均成功；这些结果**不能**作为 Landlock 允许/拒绝行为的证据。
- 范围限制（`Landlock is an opt-in, inherited file-access constraint only. It does not isolate network, processes, IPC, or resource quotas, and cannot replace a separate UID or container.`）
- 即便 Landlock 可用，它也只是进程自愿施加、被子进程继承的文件访问约束；不隔离网络、进程、IPC 或资源配额，不能替代独立 UID 或容器。

## 10. Seccomp 与 NoNewPrivs 状态

- 当前 Seccomp=0，Seccomp_filters=0，NoNewPrivs=0。
- 本轮未在测试子进程安装私有最小 seccomp 过滤器；未修改任何全局 seccomp 策略。因 Seccomp=0 且任务仅要求记录当前状态，过滤器安装与验证记为 NOT TESTED。
- 状态：**NOT TESTED**（未在测试子进程安装私有最小过滤器；未修改任何全局 seccomp 策略）。

## 11. 子进程退出与残留核查

- 本轮自行启动的子进程 PID=3098；等待前 `/proc/<pid>` 存在：True。
- `communicate()` 回收后退出码=0；`/proc/<pid>` 仍存在：False。
- 未调用 pkill/killall；未批量终止进程；测试结束后无本轮子进程残留。

## 12. 对正式服务的影响核查

- 本轮写入/触及的去重文件全部位于 `phase0b-test` 之下（清单以主 JSON `formal-service-impact.touched_files` 为准）：
  - `02-isolation/outside-marker.txt`（授权目录外假标记）
  - `02-isolation/work/agent_example.py`、`02-isolation/work/allowed.txt`、`02-isolation/work/agent-result.txt`（授权目录内样例与结果）
  - `evidence/isolation/` 下的证据 JSON、文本清单与项目外假标记
- 未连接、未重启、未修改正式服务；本轮测试进程未创建任何监听端口。`ss` 记录到的既有监听套接字（如系统/平台代理、浏览器、VNC、既有服务）均为测试开始前已存在，本轮未启动、未重启、未改动。以下正式路径未被打开：
  - `/home/user/personal-cloud/apps`
  - `/home/user/personal-cloud/data`
  - `/home/user/personal-cloud/config`
  - `/home/user/personal-cloud/backups`
  - `/home/user/personal-cloud/runtime`
- 监听套接字只读采集（`ss -H -tulpn`）：证据见 `isolation-evidence.json` 的 `formal-service-impact.sockets`。

## 13. 隔离方案可用性交叉检查

以下仅记录工具/用户是否存在；缺失工具按禁令未安装。

| 方案 | 当前状态 | 实测判定 | 说明 |
|---|---|---|---|
| 独立 Linux 用户 | 仅有 user(1234)、nobody(65534) | BLOCKED | 禁止 sudo，无法创建第二个用户；无法形成 UID 边界 |
| Bubblewrap (`bwrap`) | NOT FOUND | BLOCKED | 不存在；未安装 |
| 容器运行时（docker/podman/ctr/runc/containerd/nerdctl） | 全部 NOT FOUND；无 docker.sock/containerd | BLOCKED | 禁止安装；未启动任何容器 |
| Landlock + namespace 组合 | Landlock 规则施加被拒；namespace 部分可用 | PARTIAL/BLOCKED | 见第 7、9 节；当前不能形成完整强制边界 |
| 应用层沙箱（路径校验、禁用网络、依赖白名单） | 样例未内置路径围栏；网络/依赖策略未验证 | NOT TESTED | 应用层措施可降低风险，但不等于 OS 隔离 |
| `unshare` / `setpriv` / `runuser` / `chroot` | unshare 2.37.2、setpriv、runuser、chroot 存在 | 工具存在，能力受限 | 受 CapEff=0 与命名空间策略限制，部分组合被 EPERM 拒绝 |
| `newuidmap` / `newgidmap` | NOT FOUND | BLOCKED | 无法在 user namespace 内建立宿主 UID/GID 映射 |

完整工具输出：`evidence/isolation/tool-availability.txt`。

## 14. 网络隔离理论调查（只调查，不实施规则）

本轮规则变更：`False`。下列方案仅说明理论实现、当前限制与是否实测；未落地任何防火墙、路由、代理或网络策略。

| 目标 | 理论实现 | 当前权限/工具/平台限制 | 是否实测 |
|---|---|---|---|
| Fully block outbound network | Dedicated network namespace with no veth/route out; or process runs without socket creation via seccomp/Landlock complement.；Application-level: disable networking imports, enforce allowlist in code, block socket creation. | Standalone netns creation without user namespace is BLOCKED (EPERM); only unshare -Urn succeeds.；No container runtime, no bwrap, no newuidmap/newgidmap; seccomp filter not installed; Landlock enforcement blocked.；No outbound filtering was applied; default netns has open egress. | 否 |
| Allow only designated dependency sources (registry/CDN allowlist) | egress allowlist via firewall/iptables/nftables, HTTP proxy allowlist, or DNS allowlist; netns + veth to a gateway.；Application-layer package-manager flags and pinned indexes. | No firewall tooling inspected or changed; CAP_NET_ADMIN absent (CapEff=0); proxy not configured; package install forbidden this phase. | 否 |
| Block internal management interfaces | Network policy/allowlist that denies RFC1918/link-local/management VLAN addresses; application URL allowlist; separate netns. | No rules applied; no internal endpoint contacted; test probes only touched 127.0.0.1:1 inside an isolated netns. | 否 |
| Block cloud metadata endpoint | Deny link-local 169.254.169.254 at firewall/proxy/netns route; application guard that refuses metadata URLs. | Metadata endpoint was NOT probed (forbidden by task); no egress rule exists; cannot claim metadata access blocked. | 否 |
| Block access to other internal services | Per-service network policy, separate UID + group permissions, network segmentation, allowlist sockets; application auth/tenant isolation. | Same UID/GID 1234 as reference formal service means OS identity isolation absent; no network policy; service files not opened. | 否 |

### 14.1 明确结论
- No network rule was added or removed during Phase 0B-C.
- Apart from the harmless 127.0.0.1:1 probe inside a newly created netns, egress to any external/internal destination was not tested.
- Netns existence for a child does not equal network isolation; default namespace on this host applies no egress filtering.
- Future Agent tasks must not be assumed network-restricted until a real allowlist/deny policy and its enforcement are verified.

## 15. 证据 JSON 与文件清单路径

| 文件 | 内容 |
|---|---|
| `00-preexisting-listing.txt` | 测试目录初始内容记录（未清理） |
| `isolation-evidence.json` | 主证据 JSON：身份、文件边界、namespace、netns、Landlock、seccomp、子进程生命周期、正式服务影响 |
| `landlock-and-maps-evidence.json` | 补充证据：Landlock ABI/ruleset/restrict_self 原始返回与 uid/gid map |
| `network-isolation-survey.json` | 网络隔离理论方案、限制与未实测结论 |
| `project-external-marker.txt` | 项目外无害标记（边界探针） |
| `step-summary.json` | 各步骤状态与摘要的机器可读汇总 |
| `tool-availability.txt` | 隔离工具/用户/ capability 只读清单 |

- 主 JSON 内 `meta.restrictions` 记录本轮禁令；`evidence_files` 列出全部证据文件。
- 报告中所有退出码、PID/PPID/UID/GID、namespace inode、errno 均可回溯到上述 JSON 对应步骤。

## 16. 隔离能力总判定

### 16.1 分项判定汇总

| 能力维度 | 判定 | 依据 |
|---|---|---|
| OS 用户身份隔离 | FAIL / 不可用 | 与参考正式服务同 UID/GID 1234；无第二用户 |
| 文件系统强制隔离（Landlock/DAC 围栏） | BLOCKED | Landlock 规则施加 EPERM/EINVAL；应用层路径检查缺失 |
| 命名空间视图隔离 | PARTIAL | user/mnt/pid/net ns 仅在 user ns 伴随下部分创建成功；无 UID 映射、无私有挂载验证 |
| 网络隔离 | BLOCKED / 未验证 | netns 可一次性创建，但无 egress 过滤、无路由/策略；未探测外部/内部目标 |
| 进程隔离（PID ns + 独立身份 + 资源限制） | BLOCKED | PID ns 有限可用；无独立 UID、无 cgroup/资源配额、seccomp 未启用 |
| 子进程回收与无残留 | PASS | 自启动子进程正常退出，/proc 条目消失 |
| 对正式服务无副作用 | PASS | 仅操作 phase0b-test；未连接/重启正式服务，未监听端口 |

### 16.2 总判定：**PARTIAL（受限可用，不足以作为外部 Agent 执行构建/安装/启动的安全边界）**

- 命名空间与无害子进程回收这两项基础观测通道可用；用户身份、强制文件隔离、网络隔离、进程资源隔离均未成立或未验证。
- **最大阻塞项**：测试进程与正式服务共享 UID/GID 1234，且缺少独立用户、容器运行时、可用的 Landlock 强制规则、seccomp 过滤与网络出站策略。

## 17. 对“能否允许外部 Agent 执行构建/安装/启动”的安全含义

1. **当前不具备放行条件**：在同一 UID 1234 下，外部 Agent 任务读写正式服务按该用户开放的文件、访问本地数据库/配置的风险无法靠目录约定或路径检查消除。
2. **不能误用以下措施充当隔离**：切换工作目录、`shell=False`、代码内路径前缀校验、单独的 venv/token/数据库/端口、用户态进程拆分。这些只能降低配置耦合，不提供 OS 边界。
3. 若未来要允许构建/安装/启动，需要先具备并实测其中至少一组完整边界：独立低权用户 + 私有文件视图；或容器/沙箱运行时；并叠加 Landlock（文件）、seccomp（系统调用）、网络 allowlist/deny 策略与资源配额。
4. 在上述边界落地并通过回归测试前，Agent 任务应保持只读、禁止依赖安装与服务启动；网络访问默认按“未受限”对待。

## 18. 限制、失败原因与未覆盖事项

### 18.1 各项失败 / 阻塞原因

| 项目 | 状态 | 失败或阻塞原因（可回溯至证据 JSON） |
|---|---|---|
| 独立 OS 用户隔离 | FAIL / 不可用 | 进程与参考正式服务同为 UID/GID 1234；禁止 sudo，无法创建第二个隔离用户；无 UID 边界 |
| Mount / PID / Net 命名空间（脱离 user ns） | BLOCKED | 单独 `unshare -m/-p/-n` 返回 EPERM(1)：当前 CapEff=0，缺少所需 capability 与命名空间策略放行 |
| Landlock 文件强制规则 | BLOCKED | ABI 3，ruleset 句柄可打开；`add_rule` 返回 EPERM(1)，`restrict_self` 返回 EINVAL(22)，规则未在进程上生效 |
| 网络出站隔离 | BLOCKED / 未验证 | 无 CAP_NET_ADMIN、无容器/bwrap、无防火墙或代理策略；默认 netns 未施加出站过滤；外部/内部目标未探测 |
| Seccomp 过滤器 | NOT TESTED | Seccomp=0、NoNewPrivs=0；本轮未安装私有过滤器，也未修改全局策略 |
| 进程资源配额隔离 | NOT TESTED / BLOCKED | 无独立 UID，未配置 cgroup 限额；本轮禁令不允许修改 cgroup 配置 |

### 18.2 限制与未覆盖事项

- 未创建独立用户、未安装 bwrap/容器、未修改挂载/cgroup/网络/内核参数（禁令要求）。
- Landlock 文件拒绝行为、seccomp 过滤器、cgroup 资源限制本轮未形成可验证的强制策略。
- 未访问真实数据库、secrets、业务文件；这些对象的实际权限状态不在本报告结论范围内。
- 网络出站可达性、内部服务隔离、元数据地址阻断均未实测；未来任务不得继承本轮“安全”假设。

## 19. 附：测试脚本

- `scripts/isolation-collect.py`：主证据采集（身份、文件边界、namespace、netns、Landlock、seccomp、生命周期、影响核查）。
- `scripts/isolation-landlock-check.py`：Landlock ABI/规则/restrict_self 与 uid/gid map 补充探测。
- `scripts/isolation-toolcheck.sh`：隔离工具与本机用户只读交叉检查。
