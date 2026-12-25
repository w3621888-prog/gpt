# 附件D：sudo 权限与任务执行安全边界调查报告

- 调查时间：2026-12-25（Asia/Shanghai, UTC+8）
- 调查身份：`uid=1234(user) gid=1234(user) groups=1234(user)`
- 调查模式：只读调查与设计；未创建执行器、未创建账号、未修改权限、未修改 sudoers、未启停服务、未安装软件。
- 唯一允许写入文件：`/home/user/personal-cloud/reports/p5-closeout-20261225/附件D-sudo权限与执行隔离调查.md`
- 项目根：`/home/user/personal-cloud`
- 对照报告：`/home/user/personal-cloud/reports/p5-phase1/P5-phase1-final-report.md`；其中 D.8（约 472 行起）为既有设计草案，不作为已实施能力。

## 状态图例

| 状态词 | 含义 |
|---|---|
| 已验证 | 本报告通过只读命令、路径、UID、权限位或代码行号取得直接证据。 |
| 部分验证 | 事实主体已验证，但适用范围、运行态或子项存在未验证部分。 |
| 未验证 | 证据不足、文件不可读、命令缺失或未在本机完成核验。 |
| 仅设计 | 来自既有报告或本次建议的设计路线；未实施。 |
| 不具备实施条件 | 现状不足以开放对应执行能力，不能进入实施阶段。 |

# 一、结论摘要

## 1.1 八问速答表

| 编号 | 问题 | 结论 | 核心证据 |
|---:|---|---|---|
| 1 | 当前 UID=1234 的服务是否具有 sudo 权限？ | **是（部分验证）** | `id` 为 `1234/1234/1234`；`sudo -n -l` 出现两次 `(ALL) NOPASSWD: ALL`；`sudo -n id` 返回 `uid=0(root)`。sudoers 正文不可读，规则精确来源仅部分验证。 |
| 2 | 若 Agent 能执行项目构建脚本，这些脚本能否继承当前用户权限（含 sudo）？ | **是（部分验证）** | `pc_service.py:302` 使用 `env=os.environ.copy()`、`:303 shell=False`；子进程继承父进程 UID/GID 与环境。`shell=False` 只避免 shell 拼接，不撤销 sudo、不降级权限、不裁剪能力。脚本运行在同一 UID 1234，可通过 sudo 获得 root。 |
| 3 | 新建专用执行账号是否可行（技术前提与障碍，不执行）？ | **部分/有条件可行** | `useradd`、`groupadd`、`usermod` 存在；`/etc/login.defs` 普通 UID/GID 范围为 1000–60000。障碍：当前 `setfacl/getfacl`、`quota/quotacheck` 缺失；`/home/user` 文件系统为 `hpvs_fs`；独立账号需要系统授权、目录属主迁移、服务降级启动与审计方案。 |
| 4 | 专用账号是否可以完全避免 sudo 权限？ | **是（仅设计；前提满足后成立）** | 避免 sudo 的必要条件：执行器进程不以 root 运行、sudoers 中无该账号 NOPASSWD 规则、不调用 `sudo`。注意：“不使用 sudo”不等于“不能获得 root”；账号隔离、cwd、Token、路径校验都不是 OS 级隔离，仍需能力裁剪、namespace/容器或沙箱兜底。 |
| 5 | 执行器能否通过受限 IPC 接收任务？ | **部分验证（现有机制可参考；新执行器 IPC 仅设计）** | 现有 API/file-service 使用 `127.0.0.1` HTTP + Bearer Token（`apps/api/app/config.py:26-27`、`apps/file-service/app/config.py:19-20`、`apps/*/app/security.py`）；`pc_service.py` 仅管理 uvicorn 子进程，未见独立任务队列或 Unix socket 执行器。现有 HTTP 鉴权不等于进程隔离。 |
| 6 | 执行器是否能访问主服务 secrets、SQLite 数据库和其他项目？ | **是（现状下同 UID 可访问项目内文件；其他目录取决于权限）** | `config/secrets` 与 `data/sqlite` 均为 `user:user`、目录 `0700`、文件 `0600`；当前进程就是 owner `user`，因此可读取项目 secrets 与 SQLite。`apps/` 为 `0755 user:user`；`/home/user` 下其他目录也多为 `user:user`。同 UID 普通文件权限不能隔离主服务与工具子进程。 |
| 7 | 是否可以通过独立账号 + 目录 ACL 实现第一层 OS 级隔离？ | **部分（可做第一层账号/文件边界；不是完整 OS 沙箱）** | 独立账号可把“同 UID 文件访问”降为跨 UID 访问；目录权限/ACL 可限制文件系统范围。不能隔离同机 root/sudo、内核漏洞、共享内核、进程提权漏洞、共享网络出站、未隔离 namespace 内的资源。ACL 工具当前缺失，需另行评估文件系统支持。 |
| 8 | 还缺少哪些容器/namespace/seccomp/网络隔离/资源限制能力？ | **缺失多项；仅部分内核原语可见** | 缺失：docker/podman/nerdctl/ctr/crictl、bwrap/bubblewrap、firejail、ACL 工具、磁盘配额工具、独立网络 namespace 清单、完整 seccomp/能力裁剪策略。内核可见 `CONFIG_USER_NS=y`、`CONFIG_SECCOMP=y`、`CONFIG_SECCOMP_FILTER=y`；`unshare`/`nsenter` 存在；cgroup v2 控制器列出 `cpuset cpu io memory hugetlb pids`，但当前 subtree 控制为空，未见已落地执行器限额。 |

## 1.2 总体结论

**当前不具备开放项目脚本执行条件。** 现状同时存在高风险因素：当前用户可无密码 sudo 到 root；项目服务、脚本和可能的工具子进程共享 UID/GID 1234；缺少容器、沙箱包装、能力裁剪、seccomp 规则、独立账号、独立网络 namespace 与资源限额验证。现有 `shell=False`、路径校验、Bearer Token、cwd 限制和固定函数白名单都不能替代 OS 级隔离。

# 二、sudo 与身份现状（脱敏证据）

## 2.1 当前身份

证据命令：`id`、`whoami`、`/proc/self/status`。

| 项目 | 实测值 | 状态 |
|---|---|---|
| 登录用户 | `user` | 已验证 |
| UID | `1234` | 已验证 |
| GID | `1234` | 已验证 |
| 附加组 | 仅 `1234(user)` | 已验证 |
| `/proc/self/status` Uid | `1234 1234 1234 1234` | 已验证 |
| `/proc/self/status` Gid | `1234 1234 1234 1234` | 已验证 |

## 2.2 sudo 规则结果（脱敏）

### 2.2.1 `sudo -n -l` 记录

只读命令：`sudo -n -l`。记录规则类型、次数与 Defaults；不粘贴 sudoers 正文，不记录任何凭证。

- Matching Defaults：`env_reset`、`mail_badpass`、`secure_path=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin`、`use_pty`。
- 用户规则匹配行：出现 **2 次** `(ALL) NOPASSWD: ALL`。
- 状态：规则存在性与效果已验证；两条规则分别来自哪个 sudoers 文件，未读取正文，属部分验证。

### 2.2.2 sudoers 文件存在性、权限与解析状态

证据命令：`ls -l /etc/sudoers /etc/sudoers.d/`、`sudo -n visudo -c`。

| 路径 | 权限 | 属主 | 大小/备注 | 解析结果 |
|---|---:|---|---|---|
| `/etc/sudoers` | `0440` | `root:root` | 1671 字节；当前用户不可读 | parsed OK |
| `/etc/sudoers.d/README` | `0440` | `root:root` | 1096 字节；当前用户不可读 | parsed OK |
| `/etc/sudoers.d/user` | `0440` | `root:root` | 56 字节；当前用户不可读 | parsed OK |

说明：本报告未查看 sudoers 文件内容；仅确认存在性、权限、属主与解析状态。`/etc/sudoers` 与 `/etc/sudoers.d/user` 对当前用户均不可读。

### 2.2.3 sudo 实际效果验证

证据命令：`sudo -n id`（只读身份查询）。

- 返回：`uid=0(root) gid=0(root) groups=0(root)`。
- 结论：UID 1234 当前可无密码获得 root 级 shell/命令执行身份。
- 覆盖范围判断：sudo 规则绑定到用户 `user`；该用户启动的进程在未降级、未切换账号、未清除 sudo 能力的前提下，可继承该用户上下文并调用 sudo。项目服务若以后由 `user` 启动，其子进程同样处于该用户上下文；但当前项目服务进程未运行（见第三节）。

## 2.3 sudo 与项目权限的风险含义

1. 当前用户不是“受限普通用户”：`sudo -n id` 已证明可到 root。
2. 同 UID 1234 的项目文件 owner 权限对当前进程开放；即使文件为 `0600`，owner 仍可读。
3. 若开放任意脚本、任意可执行文件或第三方常驻子进程，脚本可继承当前用户环境，并可能调用 sudo 提升至 root。
4. `env_reset` 会在 sudo 命令环境中重置部分变量，但不撤销命令执行能力，也不改变父进程已经拥有的文件访问权。

# 三、进程能力与服务运行身份

## 3.1 当前进程 Linux 能力与安全标志

证据：`/proc/self/status`；`capsh --decode=000001ffffffffff`。

| 字段 | 实测值 | 解读 |
|---|---|---|
| `NoNewPrivs` | `0` | 未设置 NoNewPrivs；进程后续可通过 setuid/文件能力等机制获得新权限。 |
| `Seccomp` | `0` | 当前进程未挂载 seccomp 过滤器。 |
| `CapInh` | `0000000000000000` | 无可继承能力。 |
| `CapPrm` | `0000000000000000` | 许可能力集为空。 |
| `CapEff` | `0000000000000000` | 有效能力集为空。 |
| `CapBnd` | `000001ffffffffff` | 边界能力集很宽；`capsh` 解码包含 `cap_sys_admin`、`cap_sys_ptrace`、`cap_net_admin`、`cap_net_raw`、`cap_bpf` 等。注意：边界集不等于当前有效能力。 |
| `CapAmb` | `0000000000000000` |  ambient 能力为空。 |

解读：普通进程有效能力为空，但 `NoNewPrivs=0`、Seccomp=0、边界能力宽，不能作为执行器安全边界。sudo 规则提供的 root 路径优先于普通文件权限与能力限制。

## 3.2 项目服务运行状态

### 3.2.1 当前匹配进程

证据命令：`ps -eo user,pid,ppid,cmd | grep -E 'pc_service|uvicorn|file-service|website' | grep -v grep`；`pgrep -f ...`；`/proc/<pid>` 检查。

- 当前未发现项目 `pc_service.py`、uvicorn、file-service 或 website 活动进程。
- 项目端口 `18082/18083/18084/18085` 在 `ss -lntp` 中未监听。
- 状态：已验证当前项目服务未运行。

### 3.2.2 PID 文件与快照（陈旧残留）

| 服务 | PID 文件 | 记录 PID | `/proc/<pid>` | 快照 CWD | 快照命令行（脱敏） |
|---|---|---:|---|---|---|
| API | `runtime/pid/api.pid` | 1093 | 不存在；陈旧 | 未提供快照 | 未提供快照 |
| Website | `runtime/pid/website.pid` | 1103 | 不存在；陈旧 | `apps/website` | venv Python `-m uvicorn app.main:app --host 127.0.0.1 --port 18083 --no-access-log` |
| File-service | `runtime/pid/file-service.pid` | 1272 | 不存在；陈旧 | `apps/file-service` | venv Python `-m uvicorn app.main:app --host 127.0.0.1 --port 18084 --no-access-log` |

证据路径：

- `runtime/pid/website.snapshot.json`
- `runtime/pid/file-service.snapshot.json`
- `runtime/pc_service.py:64-85`（website 与 file-service 注册项）
- `runtime/pc_service.py:295-303`（`subprocess.Popen`、`cwd`、`env`、`shell=False`）

## 3.3 控制器子进程模型

证据：`runtime/pc_service.py`。

| 行号 | 代码事实 | 安全解读 |
|---|---|---|
| `:27` | `PC_BASE = Path("/home/user/personal-cloud")` | 项目根固定。 |
| `:67`、`:79` | website/file-service `work_dir` 分别为 `apps/website`、`apps/file-service` | cwd 限制只影响进程初始工作目录，不形成文件系统隔离。 |
| `:295` | `subprocess.Popen(...)` | 子进程由控制器启动。 |
| `:297` | `cwd=service.work_dir` | 限定工作目录；不是 chroot、mount namespace 或容器根。 |
| `:300` | `stdin=subprocess.DEVNULL` | 关闭标准输入；不是任务边界。 |
| `:302` | `env=os.environ.copy()` | 子进程继承当前环境变量；敏感变量可能带入子进程。 |
| `:303` | `shell=False` | 避免 shell 元字符拼接；不降级 UID、不裁剪能力、不隔离文件/网络。 |

既有 P5 报告 D.8.1（`P5-phase1-final-report.md:476-478`）同样记录：同 UID 不构成进程隔离；cwd、路径前缀、Bearer Token 不等于 OS 级隔离；无容器/沙箱包装。

## 3.4 当前同 UID 的平台进程观察

证据命令：`ps -eo user,pid,ppid,uid,gid,stat,cmd` 筛选 `user/1234`。

- 多个平台浏览器、MCP server、代理、窗口与 shell 进程以 UID/GID 1234 运行。
- 这些进程说明：1234 上下文并不只包含 Personal Cloud 项目；未来执行器若也以 1234 运行，将与这些平台进程共享同一普通用户身份。
- 平台进程命令行中未记录凭证；本报告不对平台内部实现做权限结论。

# 四、账号、组、ACL 与配额可行性

## 4.1 现有用户与组

### 4.1.1 关键账号

证据命令：`getent passwd`、`getent group`。

| 账号/组 | UID/GID | 家目录 | Shell | 备注 |
|---|---:|---|---|---|
| `root` | 0/0 | `/root` | `/bin/bash` | 系统 root。 |
| `www-data` | 33/33 | `/var/www` | `/usr/sbin/nologin` | 存在；通常供 Web 服务使用，未验证是否适合本项目复用。 |
| `user` | 1234/1234 | `/home/user` | `/bin/bash` | 当前项目 owner 与运行身份。 |
| `nobody` | 65534/65534 | `/nonexistent` | `/usr/sbin/nologin` | 系统匿名账号；未验证适合项目服务。 |

### 4.1.2 组状态

- `sudo` 组存在（GID 27），成员列表为空；当前 `id` 未显示附加 sudo 组成员身份。
- `docker` 组不存在；无 `/var/run/docker.sock`。
- `www-data` 组存在（GID 33）。

## 4.2 新建专用执行账号的技术前提（只调查，不创建）

### 4.2.1 系统账号范围与工具

证据：`/etc/login.defs`；`which useradd/usermod/groupadd`。

| 项目 | 实测 | 状态 |
|---|---|---|
| `UID_MIN` | 1000 | 已验证 |
| `UID_MAX` | 60000 | 已验证 |
| `GID_MIN` | 1000 | 已验证 |
| `GID_MAX` | 60000 | 已验证 |
| `useradd` | `/usr/sbin/useradd` | 已验证存在；未执行创建。 |
| `usermod` | `/usr/sbin/usermod` | 已验证存在；未执行修改。 |
| `groupadd` | `/usr/sbin/groupadd` | 已验证存在；未执行创建。 |

可行性判断：

- 从工具与 UID/GID 范围看，存在新建普通服务账号的系统前提。
- 但创建账号、修改目录属主、分配 sudo 或撤销 sudo 都属于变更动作；本轮未执行。
- 风险障碍：专用账号需要独立 home、独立 umask、最小服务 shell、不加入 sudo 组、不在 sudoers 中获得 NOPASSWD 规则；项目数据目录需按“主服务读写、执行器只读/受限”或反向需求重新划分。

## 4.3 ACL 可行性

| 检查项 | 实测 | 状态 |
|---|---|---|
| `setfacl` | missing | 已验证缺失 |
| `getfacl` | missing | 已验证缺失 |
| `/home/user` 文件系统 | `hpvs_fs`；挂载选项含 `default_permissions`、`allow_other`、`delete_stale` | 已验证；ACL 支持未验证。 |
| `/etc/fstab` ACL 挂载项 | 未读取；当前工具缺失，无法做 `getfacl` 核验 | 未验证 |

结论：目录 ACL 方案在当前环境缺少用户态工具；文件系统是否支持 ACL 属未验证。第一阶段若不能使用 ACL，只能依赖 Unix owner/group/other 权限位；跨账号共享必须显式授权，不能依赖默认 ACL。

## 4.4 磁盘配额可行性

| 检查项 | 实测 | 状态 |
|---|---|---|
| `quota` | missing | 已验证缺失 |
| `quotacheck` | missing | 已验证缺失 |
| `/etc/quota*` | 不存在 | 已验证 |
| `/home/user` 挂载选项 | 未见 `usrquota`/`grpquota` 选项 | 已验证部分；配额启用状态未验证。 |

结论：OS 磁盘配额当前不具备直接实施条件。业务层配额可继续作为应用内限制；应用配额不能替代文件系统或容器限额。

## 4.5 项目目录与敏感文件权限

证据命令：`find`、`ls -l`、`stat`。

### 4.5.1 敏感目录与数据库

| 路径 | 权限 | 属主 | 状态/解读 |
|---|---:|---|---|
| `config/secrets` | `0700` | `user:user` | owner 可访问；其他普通用户不可访问。当前进程是 owner。 |
| `config/secrets/api_token.txt` | `0600` | `user:user` | owner 可读；本报告不记录明文。 |
| `config/secrets/file_service_token.txt` | `0600` | `user:user` | owner 可读；本报告不记录明文。 |
| `data/sqlite` | `0700` | `user:user` | owner 可访问；其他普通用户不可访问。 |
| `data/sqlite/ai_center.db*` | `0600` | `user:user` | owner 可读；归档保留。 |
| `data/sqlite/file_service.db*` | `0600` | `user:user` | owner 可读；file-service 业务库。 |
| `data/uploads` | `0700` | `user:user` | 上传根目录。 |

### 4.5.2 应用目录与其他项目痕迹

| 路径 | 权限 | 属主 | 解读 |
|---|---:|---|---|
| `apps/` | `0755` | `user:user` | 目录可被其他普通用户遍历；文件读写仍受文件位限制。 |
| `apps/agent` | `0755` | `user:user` | 当前为空目录。 |
| `apps/mcp` | `0755` | `user:user` | 当前为空目录。 |
| `apps/api`、`apps/file-service`、`apps/website` | `0755` | `user:user` | 源码目录；当前 owner 可读写。 |
| `/home/user/p5-cleanup-archive` | `0755` | `user:user` | 清理归档；目录可遍历，具体文件权限需在授权后按访问需求复核。 |
| `/home/user/Doubao`、`/home/user/Downloads`、`/home/user/vm` | `0755` 或文件 `0644` | `user:user` | 同在 home 下；同 UID 进程可按文件位访问。 |

# 五、隔离原语与内核能力清单

## 5.1 容器与沙箱工具

| 工具/运行时 | 路径 | 状态 | 证据 |
|---|---|---|---|
| `docker` | missing | 缺失 | `command -v docker` 无结果；无 docker 组；无 docker.sock。 |
| `podman` | missing | 缺失 | `command -v podman` 无结果；无 podman.sock。 |
| `nerdctl` | missing | 缺失 | `command -v nerdctl` 无结果。 |
| `ctr` | missing | 缺失 | `command -v ctr` 无结果。 |
| `crictl` | missing | 缺失 | `command -v crictl` 无结果。 |
| `bwrap` / `bubblewrap` | missing | 缺失 | `command -v` 无结果。 |
| `firejail` | missing | 缺失 | `command -v` 无结果。 |
| `unshare` | `/usr/bin/unshare` | 存在；仅命名空间工具，非完整沙箱 | `unshare --help` 可见 mount/UTS/IPC/net/pid/user/cgroup/time 选项。 |
| `nsenter` | `/usr/bin/nsenter` | 存在；进入已有 namespace 工具 | 未用于创建隔离环境。 |

容器 socket 检查：

- `/var/run/docker.sock`：不存在。
- `/run/containerd/containerd.sock`：不存在。
- `/run/podman/podman.sock`：不存在。

## 5.2 内核与用户命名空间

证据：`uname -a`；`/proc/config.gz`；`sysctl kernel.unprivileged_userns_clone`；`unshare --help`。

| 项目 | 实测 | 状态 |
|---|---|---|
| 内核 | Linux `6.6.95.bck.4-rc6-amd64`；x86_64；hostname 含 `sandbox` | 已验证 |
| `CONFIG_USER_NS` | `y` | 已验证 |
| `/proc/sys/kernel/unprivileged_userns_clone` | 文件不存在；sysctl 查询失败 | 未验证该 Debian 系开关；用户命名空间能力仍需实测边界测试。 |
| `unshare` | 支持 `--user`、`--mount`、`--net`、`--pid`、`--cgroup` 等 | 工具存在；未执行隔离启动。 |

说明：用户命名空间可用不等于安全容器。缺少文件系统只读根、能力裁剪、seccomp、网络默认拒绝、挂载白名单与进程策略时，`unshare` 不能承诺完整隔离。

## 5.3 cgroup 与资源限制

证据：`/sys/fs/cgroup`、`/proc/self/cgroup`、`/sys/fs/cgroup/cgroup.controllers`、`cgroup.subtree_control`。

| 项目 | 实测 | 状态 |
|---|---|---|
| cgroup 版本 | v2；`/proc/self/cgroup` 为 `0::/` | 已验证 |
| `cgroup.type` | `domain` | 已验证 |
| 可用控制器 | `cpuset cpu io memory hugetlb pids` | 已验证列出 |
| `cgroup.subtree_control` | 空 | 已验证当前未启用子组控制器；未见执行器 CPU/内存/pids 限额落地。 |
| 内存/CPU/pids 限制文件 | v2 文件存在于 `/sys/fs/cgroup` | 已验证文件可见；当前项目未使用。 |

## 5.4 seccomp 与强制访问控制

| 项目 | 实测 | 状态 |
|---|---|---|
| `CONFIG_SECCOMP` | `y` | 已验证 |
| `CONFIG_SECCOMP_FILTER` | `y` | 已验证 |
| 当前进程 `Seccomp` | `0` | 已验证当前进程未使用过滤器。 |
| AppArmor | `aa-status` 返回 `apparmor not present.` | 已验证未见 AppArmor 保护活动。 |
| SELinux | `getenforce` missing | 未验证；本机未见 SELinux 工具。 |
| 能力裁剪 | 当前 `CapEff=0`、`CapPrm=0`；未见执行器专用能力集 drop 策略 | 部分验证；专用执行器策略未设计落地。 |

## 5.5 网络隔离线索

| 项目 | 实测 | 状态 |
|---|---|---|
| `ip netns list` | 无输出 | 已验证当前无额外网络 namespace 记录。 |
| `iptables` | `/usr/sbin/iptables` 存在；未导出规则内容 | 命令存在；规则与项目策略未验证。 |
| `nft` | missing | 已验证缺失。 |
| 现有服务配置 | API `127.0.0.1:18082`；Website `127.0.0.1:18083`；File-service `127.0.0.1:18084` | 源码已验证；当前未监听。 |
| 出站控制 | 当前 shell 环境存在代理变量名称；本报告不记录值。项目执行器出站网关属后续设计。 | 部分验证；项目级出站策略未验证。 |

## 5.6 隔离原语状态矩阵

| 隔离维度 | 已具备 | 缺失/未验证 | 当前能否承诺隔离 |
|---|---|---|---|
| 独立 Linux 账号 | 工具存在；`user` 与 `www-data` 等账号存在 | 专用执行账号未创建；目录属主未划分；ACL 工具缺失 | 否 |
| 文件系统隔离 | 项目目录 owner/权限位可见；secrets/db `0700/0600` | 无 chroot/容器根/mount namespace 落地；ACL 未验证 | 否 |
| 进程隔离 | `pc_service.py` 使用独立 uvicorn 子进程与 PID 快照 | 同 UID；无独立 PID namespace；无容器进程树 | 否 |
| 网络隔离 | 服务源码绑定 loopback | 无独立 netns；默认出站策略未落地；第三方进程网络边界未验证 | 否 |
| 资源限制 | cgroup v2 控制器可见；ulimit 可读 | subtree 控制为空；执行器 CPU/内存/pids/磁盘限额未落地；配额工具缺失 | 否 |
| 系统调用限制 | 内核 seccomp 配置可见 | 当前进程 Seccomp=0；无规则集、无白名单系统调用策略 | 否 |
| 能力裁剪 | 当前有效能力为空 | 无专用 drop-cap 策略；边界能力宽；NoNewPrivs=0 | 否 |
| 容器运行时 | `unshare`/`nsenter` 存在 | 无 OCI 运行时、无镜像供应链策略、只读根与挂载白名单未实施 | 否 |

# 六、八个问题逐项回答

## 6.1 问题 1：当前 UID=1234 的服务是否具有 sudo 权限？

**结论：是（部分验证）。**

证据：

1. `id`：`uid=1234(user) gid=1234(user) groups=1234(user)`。
2. `sudo -n -l`：两条 `(ALL) NOPASSWD: ALL`。
3. `sudo -n id`：`uid=0(root) gid=0(root) groups=0(root)`。
4. `/etc/sudoers`、`/etc/sudoers.d/user` 均为 `0440 root:root`；`visudo -c` 三者 parsed OK。

限制说明：当前项目服务进程未运行；“服务具有 sudo 权限”的准确表述是：服务若由当前 `user` 上下文启动，将处于可调用 sudo 的用户上下文。规则正文来源拆分未读取，属部分验证。

## 6.2 问题 2：若 Agent 能执行项目构建脚本，这些脚本能否继承当前用户权限（含 sudo）？

**结论：是（部分验证）。**

证据与推理：

- `pc_service.py:302`：`env=os.environ.copy()`；`:303`：`shell=False`。
- `shell=False` 只表示命令以 argv 数组启动，不经过 `/bin/sh -c`；它不会切换 UID、不会删除 sudo 规则、不会清空环境、不会设置 NoNewPrivs、不会裁剪能力。
- 子进程默认继承父进程 UID/GID；项目脚本若由当前 shell 或控制器启动，运行身份仍为 1234，并可按用户上下文调用 sudo。
- 当前 `/proc/self/status`：`NoNewPrivs=0`、`Seccomp=0`、`CapEff=0` 但 `CapBnd` 宽。

禁止误判：不能因为 `shell=False` 或脚本是 Python 文件，就认为脚本被 OS 隔离。

## 6.3 问题 3：新建专用执行账号是否可行（技术前提与障碍，不执行）？

**结论：部分/有条件可行。**

已验证前提：

- `useradd`、`groupadd`、`usermod` 存在。
- `/etc/login.defs` 普通 UID/GID 范围：1000–60000。
- 现有 `www-data` 账号存在，但 shell 为 nologin，是否复用需单独评审。

障碍与未验证项：

- 当前未创建账号；未验证平台策略是否允许新建服务账号。
- `setfacl/getfacl` 缺失；`hpvs_fs` ACL 支持未验证。
- `quota/quotacheck` 缺失；OS 磁盘配额不可直接落地。
- 需要重新划分 secrets、数据库、源码、上传目录的 owner/group 与只读边界。
- 需要保证专用账号无 sudo、无 NOPASSWD 规则、无 root shell；这涉及 sudoers 变更评审，本轮未执行。

## 6.4 问题 4：专用账号是否可以完全避免 sudo 权限？

**结论：是（仅设计；前提满足后成立）。**

必要条件：

1. 执行器进程以专用非 root UID/GID 运行。
2. 专用账号不在 sudoers 中获得 `NOPASSWD` 或任何免密规则。
3. 执行器代码、脚本和包装器不调用 `sudo`、`su`、`pkexec` 或其他提权接口。
4. 执行器不依赖 setuid 程序、文件能力或宽松 capability。

边界澄清：

- “避免 sudo”与“获得 root”是两件事。即使不调用 sudo，漏洞利用、setuid 程序、内核漏洞、能力误用或共享内核下的提权仍可能发生。
- 独立账号只完成第一层身份/文件边界；完整隔离还需要 namespace、seccomp、能力裁剪、资源限额、网络策略或容器沙箱。

## 6.5 问题 5：执行器能否通过受限 IPC 接收任务？

**结论：部分验证；现有 HTTP 机制可参考，新执行器 IPC 属仅设计。**

现有事实：

- API 配置：`apps/api/app/config.py:26-27`，`HOST = "127.0.0.1"`、`PORT = 18082`。
- File-service 配置：`apps/file-service/app/config.py:19-20`，`HOST = "127.0.0.1"`、`PORT = 18084`。
- 鉴权：`apps/api/app/security.py:48-57`、`apps/file-service/app/security.py:40-47` 使用 Bearer Token 与常量时间比较。
- 控制器：`pc_service.py` 启动 uvicorn；未见项目任务队列、Unix socket 执行器或子进程任务协议。

设计约束（仅设计）：

- 任务接口应只暴露白名单函数、参数 Schema、项目上下文与结果回收；不开放任意命令、任意路径、任意可执行文件。
- IPC 可选择 loopback HTTP、Unix domain socket 或受控队列；无论哪种，鉴权、授权、审计、超时、并发与结果体积限制都必须在核心服务完成。
- IPC 鉴权不能替代进程隔离；任务执行进程仍需按阶段隔离方案限制。

## 6.6 问题 6：执行器是否能访问主服务 secrets、SQLite 数据库和其他项目？

**结论：现状下同 UID 执行器可以访问项目内 secrets 与 SQLite；其他目录按 Unix 权限判断。**

证据：

- `config/secrets`：`0700 user:user`；token 文件 `0600 user:user`。
- `data/sqlite`：`0700 user:user`；数据库与 WAL/SHM 文件 `0600 user:user`。
- 当前进程 UID/GID 为 1234，即上述 owner；因此当前上下文可读项目 secrets 与数据库。
- `apps/` 与 `/home/user` 下多个目录为 `user:user`；同 UID 进程可访问未被更严格权限保护的文件。

不能推出的结论：

- 同 UID 不等于网络隔离；这里判断的是本地文件系统访问。
- 其他系统目录、平台私有目录或 root 所有文件的访问能力，未在本轮逐项枚举。

## 6.7 问题 7：是否可以通过独立账号 + 目录 ACL 实现第一层 OS 级隔离？

**结论：部分成立；是第一层身份与文件边界，不是完整 OS 沙箱。**

能隔离的内容（前提：账号、目录权限、IPC 授权落地）：

- 主服务账号与执行器账号分离；跨账号文件访问必须经过显式 group/other/ACL 授权。
- 执行器不能直接读取主服务 secrets 目录、专用数据库目录或不共享的项目源码目录。
- 审计可记录执行者 UID/GID、任务 ID、调用接口与结果状态。

不能隔离的内容：

- 同机 root 或 sudo 提权后的访问。
- 内核漏洞、共享内核中的系统调用缺陷、进程提权漏洞。
- 未隔离 namespace 下的进程观察、进程间通信、共享内存或设备访问。
- 出站网络地址、协议与数据内容；除非网络 namespace、防火墙或出站网关落地。
- 资源耗尽；除非 cgroup/容器限额与磁盘配额落地。

## 6.8 问题 8：还缺少哪些容器/namespace/seccomp/网络隔离/资源限制能力？

**结论：多项缺失；当前不能宣称 OS 级隔离已达标。**

| 能力 | 状态 | 缺口 |
|---|---|---|
| 容器运行时 | 缺失 | docker/podman/nerdctl/ctr/crictl 均无；无镜像、SBOM、漏洞扫描与只读根策略。 |
| 用户/挂载/PID/网络 namespace | 工具部分存在 | `unshare` 存在，但未创建隔离执行环境；无挂载白名单、只读根、独立 netns 与 PID namespace 验证。 |
| seccomp | 内核支持，运行态未使用 | 当前进程 `Seccomp=0`；缺系统调用白名单/规则集与逃逸回归测试。 |
| 能力裁剪 | 不完整 | 无专用 drop-cap；`NoNewPrivs=0`；宽能力边界集需在执行器启动时显式收敛。 |
| 网络隔离 | 缺失 | 无独立 netns 清单；项目出站网关未落地；第三方常驻子进程网络边界未验证。 |
| 资源限制 | 未落地 | cgroup v2 控制器可见，但 subtree 控制为空；CPU/内存/pids 限额未配置；磁盘配额工具缺失。 |
| 文件系统隔离 | 缺失 | 无 chroot/容器根/mount namespace；源码、venv、日志、数据与上传目录仍在同一 home 文件系统。 |

# 七、三阶段设计建议（仅设计，不实施）

> 顺序为设计意见，不是执行授权。每个阶段进入下一阶段前，必须完成验收测试与失败回滚演练；未通过前不得开放任意 Shell、任意可执行文件、项目自定义构建/测试脚本、依赖安装脚本、第三方 STDIO MCP 常驻子进程、自由文件访问工具或绕过统一网关的出站网络。

## 7.0 通用禁令与概念澄清

1. `subprocess shell=False` 不是沙箱。
2. 参数校验、路径校验、Bearer Token、cwd 限制、固定函数白名单都不是 OS 级隔离。
3. 固定函数白名单只限制“可调用的业务函数”，不代表底层程序、依赖库或子进程已被 OS 隔离。
4. 在 OS 级隔离验收前，禁止：
   - 任意 Shell 命令；
   - 任意可执行文件路径；
   - 项目自定义构建脚本、测试脚本、依赖安装脚本；
   - 第三方 STDIO MCP Server 常驻子进程；
   - 自由文件读取/写入工具；
   - 绕过统一网关的进程级出站网络。

## 7.1 第一阶段：固定函数白名单执行器

| 要素 | 设计内容（仅设计） |
|---|---|
| 安全边界 | 执行器只能调用核心服务登记的固定函数/受控适配器；参数由 Schema 校验；不接收 shell 命令、不接收可执行文件路径、不接收任意物理路径；单次任务超时、并发上限、结果体积上限；调用与结果进入审计；敏感环境变量不下发子进程。 |
| 前置条件 | 核心鉴权、项目授权、任务状态机、审计日志、白名单清单与风险分级评审完成；函数输入/输出 Schema、错误分类与脱敏规则定稿；现有 loopback API 与 Token 模型可作为入口参考。 |
| 实施风险 | 白名单函数内部依赖存在漏洞；参数对象逃逸；子进程继承环境或文件访问权；任务卡死、资源耗尽；审计可被绕过；第三方适配器间接访问文件或网络。 |
| 验收测试 | 白名单外工具/任意命令/任意路径调用被拒绝；注入参数用例被 Schema 拒绝；超时、并发、结果体积限制生效；敏感环境变量不出现在子进程环境；审计记录完整且不可被执行器自行篡改；错误响应不泄露 secrets、路径栈或内部标识。 |
| 失败回滚方案 | 停用任务执行入口；核心 HTTP/文件服务保持运行；回退白名单适配器版本；清理任务临时目录与临时结果；保留失败任务日志供复盘；不恢复任意命令执行入口。 |

阶段定位：业务权限与功能边界；**不承诺 OS 沙箱**。

## 7.2 第二阶段：独立 Linux 用户/组、目录权限与资源限制

| 要素 | 设计内容（仅设计） |
|---|---|
| 安全边界 | 主服务与执行器使用独立 UID/GID；执行器独立 home、最小 umask、受限 shell；目录按主服务读写、执行器只读或独立工作区划分；执行器只经受限 IPC 接收任务；文件访问不允许越出授权目录；账号级审计记录执行者身份。 |
| 前置条件 | 第一阶段白名单执行器稳定运行；平台允许新建服务账号；目录 owner/group、共享目录、日志目录、临时目录方案评审通过；确认无 sudo/NOPASSWD 规则；补齐或确认 ACL/配额替代手段；服务降级启动方式与 PID/身份快照方案定稿。 |
| 实施风险 | 目录属主迁移破坏现有服务运行；专用账号误获 sudo 或 root shell；共享 venv/日志/临时目录造成隐蔽通道；ACL 或配额在 `hpvs_fs` 上不可用；账号隔离被误宣传为完整容器隔离；回滚时残留错误属主。 |
| 验收测试 | 跨账号读取 secrets/数据库/源码目录被拒绝；执行器进程 UID/GID 与审计一致；IPC 未授权调用被拒绝；白名单任务在授权目录内可执行；环境变量与临时目录不泄露主服务 secrets；资源限制（应用层或 cgroup）按设计生效；失败账号/目录方案可回退。 |
| 失败回滚方案 | 停止执行器账号任务入口；将服务目录属主恢复到授权前基线；移除专用账号临时目录与任务产物；保留主服务数据与审计；如账号创建/属主变更失败，不进入第三阶段；回滚后复核所有文件 owner 与权限位。 |

阶段定位：第一层 OS 身份与文件边界；仍需说明其不能隔离 root、内核漏洞、共享内核与未限制网络。

## 7.3 第三阶段：容器或其他经核验沙箱

| 要素 | 设计内容（仅设计） |
|---|---|
| 安全边界 | 每个工具或工具组在独立容器/沙箱中运行：独立文件系统视图、进程树、网络 namespace、CPU/内存/pids 限额、只读根、最小挂载白名单、能力裁剪、NoNewPrivs、seccomp 规则；主服务通过受限接口提交任务并回收结果；默认拒绝出站，白名单经统一网关放行；退出后清理临时文件与运行态。 |
| 前置条件 | 第二阶段账号与文件边界落地；容器运行时或替代沙箱工具经授权安装并评审；离线镜像制品、依赖 SBOM、哈希/签名、漏洞扫描与许可证复核完成；网络策略、资源限额、seccomp/能力集规则与逃逸测试用例定稿；平台持久卷与备份边界明确。 |
| 实施风险 | 容器运行时漏洞；镜像供应链投毒；挂载过宽泄露宿主文件；网络策略默认放行；seccomp/能力裁剪不足；资源限额缺失导致 DoS；日志与审计在容器外完整保留不足；沙箱逃逸后仍接触宿主高权限服务。 |
| 验收测试 | 跨容器/跨账号文件访问被拒绝；子进程出站默认拒绝，白名单外地址不可达；环境变量、挂载目录、进程列表与宿主主服务隔离；只读根与最小挂载复核；CPU/内存/pids 压测触发限制；seccomp 违规被拦截；能力集不包含非必要特权；任务退出后无残留可写层与敏感数据。 |
| 失败回滚方案 | 停用容器执行器并回退到第二阶段账号隔离或第一阶段白名单模式；销毁临时容器、镜像层缓存与任务临时卷；保留审计与任务结果；未完成沙箱边界测试前不得重新开放脚本或第三方常驻子进程；宿主服务与数据不回滚到不安全配置。 |

阶段定位：完整 OS 级隔离候选；上线前必须有隔离边界测试证据，而不是依赖工具名称或 `unshare` 名义。

# 八、当前禁令与解锁条件

## 8.1 当前是否具备开放项目脚本执行条件

**结论：不具备实施条件。**

直接依据：

1. 当前用户可 `sudo -n` 到 root。
2. 项目服务、脚本与未来工具子进程若以 1234 启动，共享同一普通用户身份；普通文件权限不能隔离。
3. 当前项目进程未运行，但 PID 快照显示控制器原本以 `env=os.environ.copy()`、`shell=False` 启动 uvicorn；该模型未做权限降级或沙箱包装。
4. 无容器运行时、无 bubblewrap/firejail；缺独立账号、ACL 工具、配额工具、网络 namespace、seccomp 规则与已落地资源限额。
5. P5 报告 D.8 为设计路线；当前不应把白名单计划、账号计划或容器计划视为已实施。

## 8.2 解锁条件清单（按顺序评审；非本轮执行授权）

### A. 权限收敛前提

- 为未来执行器建立非 root 专用账号；确认该账号无 sudo、无 NOPASSWD、无提权包装器。
- 移除或隔离当前开放给执行上下文的不必要权限；执行器启动时设置 `NoNewPrivs`、丢弃非必要 capabilities。
- 复核 sudo 规则与项目运行身份；任何 sudoers 变更须独立授权、备份、评审与回滚方案。

### B. 应用层白名单与审计

- 固定函数白名单、参数 Schema、项目授权、任务状态机、审计日志、超时/并发/结果体积限制落地并通过测试。
- 禁止脚本入口、任意可执行文件、任意路径参数与第三方常驻 STDIO 子进程。

### C. 文件与账号边界

- 独立账号/组、目录属主与共享目录方案落地；secrets、数据库、源码、venv、日志、临时目录边界经跨账号访问测试。
- 验证文件系统 ACL 支持或确认仅使用 Unix 权限位；补齐磁盘限制的替代方案。

### D. OS 隔离与资源限制

- 选定容器运行时或经验证的沙箱；提供只读根、最小挂载、独立 namespace、能力裁剪、seccomp、网络默认拒绝、CPU/内存/pids 限额。
- 完成跨账号/跨容器文件访问、进程观察、环境变量、出站网络、资源耗尽与沙箱逃逸回归测试。

### E. 网络与供应链

- 出站统一网关与白名单策略；第三方依赖独立 venv/镜像、SBOM、哈希签名、漏洞扫描与许可证复核。
- 所有长期后台子进程在隔离边界、资源限制与审计验证后再评估。

# 九、未验证 / 阻塞项清单

1. **sudo 两条规则的精确文件来源**：`/etc/sudoers` 与 `/etc/sudoers.d/user` 均不可读；本报告只验证规则效果与文件解析状态。
2. **当前项目服务运行身份的运行态证据**：API/website/file-service 进程均已退出；运行身份来自既有快照、源码配置与当前 UID 上下文推断，未取得活动进程 `/proc/<pid>/status`。
3. **`hpvs_fs` ACL 支持**：`setfacl/getfacl` 缺失；未读取 `/etc/fstab`；无法确认 ACL 是否可用于第二阶段。
4. **磁盘配额启用状态**：配额工具缺失；挂载选项未见 quota；未验证内核或文件系统配额策略。
5. **用户命名空间实际隔离边界**：`CONFIG_USER_NS=y` 与 `unshare` 存在，但未执行 namespace 启动测试；非特权用户映射、挂载隔离与网络隔离细节未验证。
6. **SELinux 状态**：`getenforce` 缺失；未确认是否由其他机制提供强制访问控制。
7. **iptables 规则内容**：仅确认命令存在；未导出规则，未评估项目链路被哪些规则约束。
8. **平台私有目录与进程的完整权限矩阵**：本轮聚焦 Personal Cloud 项目；平台目录、浏览器 profile、MCP 配置与代理进程未做逐文件权限审计。
9. **未来执行器 IPC 协议**：现有 HTTP API 鉴权与 loopback 配置已验证；独立任务队列、Unix socket、消息队列等执行器协议仅为设计方向。
10. **容器镜像供应链与漏洞扫描能力**：当前无容器运行时；离线制品、SBOM、签名与扫描策略尚未形成实施基线。

## 附：本轮只读命令范围说明

- 使用过的只读类别：身份查询、sudoers 列表/解析、进程与 `/proc` 状态读取、目录/文件权限读取、源码行号检索、工具存在性检查、内核配置读取、cgroup/namespace/网络只读线索检查。
- 未执行：`useradd`、`usermod`、`groupadd`、`chmod`、`chown`、sudoers 编辑、服务启动/停止、软件安装、防火墙规则变更、容器创建、目录删除或文件移动。
