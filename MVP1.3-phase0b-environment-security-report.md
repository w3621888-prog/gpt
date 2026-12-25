# Personal Cloud MVP1.3 Phase 0B-A — 只读安全环境调查报告

- 报告路径：`/home/user/personal-cloud/reports/MVP1.3-phase0b-environment-security-report.md`
- 证据目录：`/home/user/personal-cloud/phase0b-test/evidence/security/`（本包静态证据）；隔离包实测证据：`/home/user/personal-cloud/phase0b-test/evidence/isolation/`
- 采集脚本：`/home/user/personal-cloud/phase0b-test/scripts/security-collect.sh`
- 调查阶段：MVP1.3 Phase 0B（Phase 0B-A，环境与隔离能力只读调查）
- 调查模式：**只读（read-only）**；未使用 `sudo`；未安装软件；未启动/停止/重启任何服务；未修改项目源码、数据库、备份、平台配置、启动配置、sudoers 或系统用户。
- **交叉验证来源（并行隔离工作包，只读、未改规则）**：`/home/user/personal-cloud/phase0b-test/evidence/isolation/step-summary.json`、`tool-availability.txt`、`network-isolation-survey.json`、`landlock-and-maps-evidence.json`（采集时间 2026-12-25 19:27–19:31 +08:00）。本报告涉及 namespace / Landlock 的“实际测试”结论均引用该包结果；未在本包内重复运行隔离动作。

---

## 1. 执行摘要

### 1.1 总体状态：**PARTIAL（静态环境调查完成；部分隔离能力经并行包实测，其余 BLOCKED/NOT TESTED）**

本次调查在普通用户（uid/gid 1234）身份下完成了环境身份、文件权限、内核能力、命名空间、cgroup、安全模块、工具链与进程身份的只读采集，静态证据可复算。namespace 与 Landlock 的运行时行为由并行隔离工作包在同一沙箱临时探测并回填（§7.5）；未在本包内重复启动隔离动作。综合判断：**基础只读基线成立，但强隔离边界（独立用户、容器、Landlock 强制规则、独立资源子组）当前不可用或受限**。

### 1.2 结论计数（本包静态证据 + 并行隔离包实测）

| 类别 | 计数 | 说明 |
|---|---|---|
| PASS（只读命令成功、证据可读；或隔离探测退出码 0） | 静态 49 文件；隔离包 11 步 PASS | 身份、内核、cgroup、进程、文件元数据；隔离包验证 user namespace、user+net、user+pid、user+mnt、user+net+pid 组合均可 `unshare` 成功（§7.5） |
| FAIL（命令失败 / 状态不符合预期） | 0 | 无命令返回非 0 且构成业务失败；非 0 项均为“对象不存在 / 只读路径不可访问”，已记录为 BLOCKED 或 NOT TESTED |
| BLOCKED（需要 root/提权或对象不可访问，未执行） | 11 | 见 §10；含独立 mnt/pid/net namespace（裸 ns EPERM）、Landlock 规则落地、`/proc/1/exe`、shadow 内容、cgroup 子组写入、bwrap/容器运行时缺失等 |
| NOT TESTED（受约束未运行时验证） | 3 | seccomp 过滤器加载、容器运行时方案、对外端口暴露面 |

### 1.2.1 并行隔离包实测结果（直接回填，避免静态误判）

| 探测（隔离包 `step-summary.json`） | 状态 | 退出码 / 细节 |
|---|---|---|
| 身份采集、文件边界、子进程生命周期、正式服务影响 | PASS | 仅在 `phase0b-test` 下操作；未连接/重启/启动正式服务，未新增监听 |
| 单独 user namespace | PASS | `unshare` exit=0 |
| 单独 mount namespace | **BLOCKED** | exit=1，`Operation not permitted` |
| 单独 PID namespace | **BLOCKED** | exit=1，`Operation not permitted` |
| 单独 network namespace | **BLOCKED** | exit=1，`Operation not permitted` |
| user + network namespace | PASS | exit=0 |
| user + PID namespace | PASS | exit=0 |
| user + mount namespace | PASS | exit=0 |
| user + network + PID namespace | PASS | exit=0 |
| uid/gid 映射 | PASS | `uid_map`/`gid_map` 字节数为 0（命名空间内未映射到真实宿主 UID） |
| Landlock | **BLOCKED** | ruleset 句柄可创建（ABI 3，handled_access_fs=135）；`add_rule` 返回 EPERM，`restrict_self` 返回 EINVAL(22)；**无任何 Landlock 规则被强制执行** |
| seccomp 过滤器 | NOT TESTED | 仅记录当前 Seccomp=0、NoNewPrivs=0；未安装全局 filter |

> 关键区分：**user namespace 可创建**（PASS），但**裸 mnt/pid/net namespace 不可创建**（EPERM）；后三者必须依附 user namespace 才成功。Landlock 句柄可开但规则无法落地，不能视为文件访问隔离可用。

### 1.3 关键判断（一句话）

当前是一个 **Kata/容器化沙箱（overlay 根文件系统 + cgroup2 根组只读挂载）**，普通用户 uid 1234、**有效能力 CapEff=0、NoNewPrivs=0、Seccomp=0**；项目文件全部归 uid/gid 1234，敏感目录与数据库为 700/600；**无 Docker/Podman/containerd/runc**，**bwrap 缺失**；内核编译支持 Namespaces、Seccomp、Landlock；隔离包实测 user namespace 可创建、mnt/pid/net 须依附 user ns，Landlock 规则无法落地（§7.5）。

### 1.4 sudo 风险结论（重要）

- 本工作包**未运行任何 `sudo` 命令**（含未再次执行 `sudo -n -l`）。
- 编排者已于 **2026-12-25 19:25:09 +08:00（Asia/Shanghai）** 只读核实：`sudo -n true` 返回 0；`sudo -n -l` 显示 **`(ALL) NOPASSWD: ALL`**（出现两次）。该结论为引用编排者证据，非本报告重新执行。
- 风险判定：**高风险面存在**。当前普通用户在配置上具备免密全量 root 提权能力；一旦业务代码或被上传内容触发命令执行，可直接提升至 root，绕过本报告观测到的“CapEff=0”用户态限制。Phase 0B 后续硬化应优先收敛该 sudoers 规则（属系统配置变更，须在单独授权阶段执行，本报告不改动）。
- 证据：`runtime-versions.txt`（sudoers 元数据：`/etc/sudoers` 与 `/etc/sudoers.d/user` 均 root:root 440，内容未读取）。

### 1.5 最重要的 3 个阻塞项（详见 §10）

1. **无容器运行时且 bwrap 缺失**：docker/podman/ctr/runc/containerd/nerdctl 全部 NOT FOUND，bwrap NOT FOUND；方案 D（容器）当前不可用，方案 C（Bubblewrap）缺二进制，需安装系统依赖（受只读约束未安装）。
2. **cgroup2 根组只读挂载、无独立子组**：`/sys/fs/cgroup` 以 `ro,nosuid,nodev,noexec` 挂载；`/proc/self/cgroup` 为 `0::/`；当前用户无法在只读 cgroupfs 下为业务服务新建带 CPU/内存/PID 限额的子 cgroup，资源隔离只能依赖外层沙箱限额与 ulimit。
3. **sudo `(ALL) NOPASSWD: ALL` 与隔离目标冲突**：免密全量提权使“独立用户 / namespace / 受限执行器”的边界可被一键突破；在收敛 sudoers 之前，任何用户态隔离方案都不构成强安全边界。

---

## 2. 调查范围、时间与方法

### 2.1 执行时间（Asia/Shanghai, UTC+08:00）

- 采集开始：2026-12-25 19:27:53 +0800（证据文件 `executed_at` 字段）
- 采集结束：2026-12-25 19:29:17 +0800（端口复核与证据统计）
- 编排者 sudo 核实时间（引用）：2026-12-25 19:25:09 +0800

### 2.2 调查对象与边界

- 项目根：`/home/user/personal-cloud`
- 重点目录：`apps`、`backups`、`bootstrap`、`config`（含 `config/secrets`）、`data`（`sqlite`、`uploads`、`cache`、`documents`）、`logs`、`runtime`、`reports`、`preview`、`phase0b-test`。
- 系统只读对象：`/etc/passwd`、`/etc/group`、`/proc/self/*`、`/proc/1/status`、`/proc/filesystems`、`/sys/fs/cgroup`、`/sys/kernel/security`、`/proc/config.gz`、`/proc/sys/user/*`。
- **未读取**：任何 token/密码/密钥文件内容；`/etc/shadow`、`/etc/gshadow` 内容；进程完整 cmdline（仅截断 PID1 前 200 字符，避免泄露密钥）。

### 2.3 方法与约束遵守

| 约束 | 执行情况 | 证据 |
|---|---|---|
| 只读，不改 P1–P5 源码/数据库/备份/平台配置/启动配置/sudoers/系统用户 | 遵守；仅 `ls/stat/cat/ps/ss/ip/df/id/ulimit` 等只读命令 | 全部 `evidence/security/*.txt` |
| 不使用 sudo 提权 | 遵守；本包零 `sudo` 调用 | 脚本 `security-collect.sh` 无 sudo |
| 不安装软件、不装容器运行时、不启动公网监听、不开 Shell、不跑安装/构建/启动脚本、不用 pkill/killall | 遵守；工具仅做 `command -v` 与 `--help`/`-V` 探测 | `tool-*.txt`、`container-runtime-presence.txt` |
| 只写报告、`evidence/security/`、`scripts/security-*` | 遵守；新增文件均位于上述三处 | `find phase0b-test` 清单 |
| 不修改 18082–18086 端口配置；仅只读查看监听 | 遵守；`ss -tulpn` 只读；复核无 18082–18086 监听 | `ports-18082-18086.txt`、`listening-sockets-ss.txt` |

### 2.4 证据等级约定（贯穿全报告）

- **内核支持**：由 `/proc/config.gz`、`/proc/filesystems`、`/proc/self/ns` 等静态证据判断。
- **用户权限**：由 `id`、`/proc/self/status` Cap/NoNewPrivs/Seccomp、文件 mode/owner 判断。
- **容器/沙箱允许**：由挂载表、cgroup、命名空间符号链接判断。
- **实际测试通过**：必须有本工作包内成功运行的隔离动作证据；本报告中此类项一律标 **NOT TESTED（待并行隔离包交叉验证）**，不降级表述。

---

## 3. 命令证据表（节选；完整命令、退出码、输出见证据文件）

| # | 调查项 | 命令（只读） | 退出码 | 证据文件 | 关键结果 |
|---|---|---|---|---|---|
| 1 | 当前身份 | `id` | 0 | `identity-id.txt` | `uid=1234(user) gid=1234(user) groups=1234(user)` |
| 2 | 附加组 | `groups` | 0 | `identity-groups.txt` | `user`（仅主组，无 sudo/dialout 等附加组） |
| 3 | 当前目录 | `pwd` | 0 | `identity-pwd.txt` | 执行 shell 起始目录为会话目录；项目根由参数指定 |
| 4 | ulimit | `ulimit -a` | 0 | `limits-ulimit.txt` | nofiles=20480；stack=8192；core=0；其余 unlimited |
| 5 | OS 发行版 | `cat /etc/os-release` | 0 | `os-release.txt` | Ubuntu 22.04.5 LTS (jammy) |
| 6 | 内核 | `uname -a` | 0 | `kernel-uname.txt` | `6.6.95.bck.4-rc6-amd64` x86_64（定制内核，非 stock Ubuntu HWE） |
| 7 | 内核版本串 | `cat /proc/version` | 0 | `kernel-version.txt` | STE-Kernel@ByteDance，gcc 12.2.0 |
| 8 | CPU | `cat /proc/cpuinfo` | 0 | `cpu-info.txt` | 4 个 processor（Xeon 6986P-C @3.2GHz）；Cpus_allowed 0-3 |
| 9 | 内存 | `cat /proc/meminfo` | 0 | `mem-info.txt` | MemTotal 8,323,736 kB（≈8 GiB）；SwapTotal 0 |
| 10 | 磁盘 | `df -hT` | 0 | `disk-usage.txt` | 根 overlay 9.8G 用 80M；`/home/user` hpvs_fs 10T 用 833M |
| 11 | inode | `df -i` | 0 | `disk-inode.txt` | `/home/user` inode 充足；根 overlay inode 655360 |
| 12 | 负载 | `cat /proc/loadavg` | 0 | `loadavg.txt` | 0.14 0.07 0.02；1/294 |
| 13 | 自身状态 | `cat /proc/self/status` | 0 | `proc-self-status.txt` | CapEff=0；NoNewPrivs=0；Seccomp=0；Groups 1234 |
| 14 | 自身 cgroup | `cat /proc/self/cgroup` | 0 | `proc-self-cgroup.txt` | `0::/`（根组，无子组路径） |
| 15 | 命名空间 | `ls -la /proc/self/ns` | 0 | `proc-self-namespace.txt` | cgroup/ipc/mnt/net/pid/pid_for_children/user/uts 均存在符号链接 |
| 16 | 文件系统 | `cat /proc/filesystems` | 0 | `proc-filesystems.txt` | 含 cgroup、cgroup2、proc、sysfs、overlay、virtiofs、fuseblk/fuse 等 |
| 17 | PID1 身份 | `grep ... /proc/1/status` | 0 | `proc-1-status-head.txt` | Name=dumb-init；Uid/Gid=0；CapEff=0xa80c25fb；Seccomp=0 |
| 18 | PID1 cmdline（截断） | `tr '\0' ' ' < /proc/1/cmdline \| cut -c1-200` | 0 | `proc-cmdline-truncated.txt` | `/usr/local/bin/dumb-init -c -- /bin/bash -c ulimit ... exec runtime-agent ...`（截断，未取后续参数） |
| 19 | 进程按用户汇总 | `ps -eo user= \| sort \| uniq -c` | 0 | `processes-count-by-user.txt` | user 33、root 11、nobody 1 |
| 20 | 进程身份明细 | `ps -eo user,pid,ppid,comm,group` | 0 | `processes-user-summary.txt` | 见 §6；未打印完整 cmdline |
| 21 | 监听套接字 | `ss -tulpn` | 0 | `listening-sockets-ss.txt` | 见 §6.3；多数绑定 127.0.0.1；caddy 监听 `*:8080` |
| 22 | 端口 18082–18086 | `ss -H -tulpn` + grep | 0 | `ports-18082-18086.txt` | **无** 18082/18083/18084/18085/18086 监听 |
| 23 | cgroup 控制器 | `cat cgroup.controllers / cgroup.subtree_control` | 0 | `cgroup-controllers.txt` | `cpuset cpu io memory hugetlb pids`；subtree_control 为空（根组未下放控制器） |
| 24 | cgroup 限额 | `cat pids.max/memory.max/cpu.max ...` | 0 | `cgroup-limits.txt` | pids.max=max；memory.max=8,589,934,592（8 GiB）；cpu.max=`400000 100000`（4 CPU 份额） |
| 25 | 内核配置（proc） | `zcat /proc/config.gz \| grep ...` | 0 | `proc-config-gz.txt` | NAMESPACES=y；SECCOMP=y/FILTER=y；LANDLOCK=y；APPARMOR 未设置；YAMA 未设置 |
| 26 | boot config | `grep ... /boot/config-$(uname -r)` | 1（文件不存在） | `landlock-config.txt` | `/boot/config-6.6.95.bck.4-rc6-amd64` 不存在；改由 `/proc/config.gz` 取证 |
| 27 | securityfs | `ls -la /sys/kernel/security` | 0 | `securityfs.txt` | 目录空（root 所有，普通用户列目录可读但无条目） |
| 28 | AppArmor | `aa-status` | 0（二进制在） | `apparmor-status-bin.txt` | `apparmor not present`；配置 `CONFIG_SECURITY_APPARMOR is not set` |
| 29 | 工具存在性 | `command -v <tool>` | 0/NOT FOUND | `tool-*.txt` | 见 §7.1 |
| 30 | 本地用户 | `cat /etc/passwd` | 0 | `etc-passwd.txt` | 24 个账户；可登录 shell 仅 root 与 user(1234)；其余 nologin |
| 31 | 本地组 | `cat /etc/group` | 0 | `etc-group.txt` | 存在 `sudo`(27)、`shadow`(42) 等系统组；user 不在其中（§3.2 附加组证据） |
| 32 | UID 0 账户 | `awk -F: '$3==0' /etc/passwd` | 0 | `uid0-accounts.txt` | 仅 `root` |
| 33 | shadow 元数据 | `ls -l /etc/shadow /etc/gshadow` | 0 | `shadow-metadata.txt` | root:shadow 640；**内容未读取** |
| 34 | 运行时版本 | `python3/node/npm/go --version` | 0 | `runtime-versions.txt` | Python 3.12.11；Node v22.24.0；npm 10.9.9；Go 1.23.0 |

> 退出码说明：证据文件中 `exit_code: 1` 仅出现在 `proc-sys-cgroup.txt`（`/proc/sys/cgroup` 不存在，内核未启用该 ABI 节点）；`exit_code: 2` 出现在 `init-1.txt`（`/proc/1/exe` 符号链接读取被权限拒绝，`ls` 返回 2）。二者均为“对象不存在 / 权限受限”，已归入 BLOCKED/NOT APPLICABLE，不视为业务命令失败。

---

## 4. 系统与身份

### 4.1 操作系统与硬件资源（证据：`os-release.txt`、`kernel-uname.txt`、`cpu-info.txt`、`mem-info.txt`、`disk-usage.txt`、`cgroup-limits.txt`）

| 项目 | 实测值 | 备注 |
|---|---|---|
| 发行版 | Ubuntu 22.04.5 LTS (jammy) | 与历史调查一致（已复核） |
| 内核 | `6.6.95.bck.4-rc6-amd64`（定制，Debian 打包，2026-11-19） | 历史称 “Kernel 6.6.95”，小版本后缀为本轮新核实 |
| 架构 | x86_64 | — |
| CPU | 4 vCPU（processor 0–3，Xeon 6986P-C @3.2 GHz） | 与历史 “4 CPU” 一致；cgroup `cpu.max 400000 100000` |
| 内存 | MemTotal ≈ 8.0 GiB（8,323,736 kB）；**无 swap** | 与历史 “8 GiB RAM” 一致；cgroup memory.max = 8,589,934,592 B |
| 根文件系统 | overlay（Kata 容器镜像层 + upperdir） | `proc-self-mounts.txt` / `proc-self-mountinfo.txt` |
| 用户持久盘 | `/home/user` hpvs_fs（10T 总量，已用 833M） | 项目代码与数据位于该持久盘 |
| Swap | SwapTotal 0 kB | 内存耗尽时无交换缓冲，OOM 风险需在资源限额设计中考虑 |

### 4.2 当前进程身份（证据：`identity-id.txt`、`proc-self-status.txt`、`proc-self-capabilities.txt`、`acl-capabilities.txt`）

| 属性 | 值 | 安全含义 |
|---|---|---|
| UID / EUID / SUID / FSUID | 1234 / 1234 / 1234 / 1234 | 普通非 root 用户 |
| GID / EGID / SGID / FSGID | 1234 / 1234 / 1234 / 1234 | 与 UID 同号 |
| 附加组 (Groups) | `1234` | **不在 sudo、shadow、disk、dialout、video 等特权组** |
| CapInh / CapPrm / CapEff / CapAmb | 全 0 | 当前进程**无有效 Linux capability** |
| CapBnd | `000001ffffffffff` | 边界集覆盖常规能力，但当前 Permitted/Effective 为空；提权后才可启用 |
| NoNewPrivs | 0 | **未设置**；进程可通过 setuid/文件能力获得新权限（配合 sudo 规则风险升高） |
| Seccomp | 0；Seccomp_filters 0 | **未加载任何 seccomp 过滤器**（当前业务进程无系统调用白名单/黑名单约束） |
| Umask | 0022 | 新建文件默认 644、目录 755（敏感目录已单独收紧到 700/600，见 §5） |
| Securebits | 全部解锁（capsh 输出） | 未锁定 capability 提升路径 |

### 4.3 PID1 与 init 体系（证据：`proc-1-status-head.txt`、`proc-cmdline-truncated.txt`、`init-1.txt`、`systemctl-presence.txt`、`supervisor-presence.txt`、`cron-presence.txt`、`web-servers-presence.txt`、`container-runtime-presence.txt`）

| 项目 | 实测 | 说明 |
|---|---|---|
| PID1 | `dumb-init`（root，PPid 0） | 与历史 “PID1=dumb-init” 一致；**非 systemd PID1** |
| `/sbin/init` | 符号链接 → `/lib/systemd/systemd`（存在但未作为 PID1 运行） | `init-1.txt`；容器内由 dumb-init 接管 |
| systemctl | 二进制 present（`/usr/bin/systemctl`） | 在容器/沙箱内通常无法管理真正的 systemd 服务；**未执行任何 systemctl 操作** |
| supervisord / supervisorctl | present（root 运行 supervisord；`/usr/local/bin/supervisorctl`） | 平台与部分业务进程由 supervisor 拉起（`processes-user-summary.txt`） |
| cron / crond | `cron` 二进制 present；`crond` ABSENT；`/etc/crontab`、`/etc/cron.d` 等系统骨架存在 | 历史称 “无 cron”；本轮核实：二进制在，但采集快照中**未见 cron 守护进程**（进程列表无 cron/crond）；判定为“未运行 cron 调度”，NOT TESTED 是否被平台按需拉起 |
| Caddy | present `/usr/local/bin/caddy`；进程 PID 53 以 user 身份运行 | 业务反向代理之一 |
| Nginx | present `/usr/sbin/nginx`；master PID 366 root，worker PID 898 nobody | 平台级 Web；业务进程不直接拥有 nginx master |
| 容器运行时 | docker / podman / ctr / runc / containerd / nerdctl **全部 ABSENT**；无 `/var/run/docker.sock` | 与历史 “无 Docker” 一致，并扩展核实了其余运行时 |

### 4.4 网络与命名空间快照（证据：`proc-self-namespace.txt`、`network-and-perms.txt`、`listening-sockets-ss.txt`）

- 网络接口：`lo`（127.0.0.1/8, ::1/128）、`eth0`（169.254.114.8/20，link-local，MTU 1380）。
- 命名空间符号链接均存在（user/pid/mnt/net/ipc/uts/cgroup）；隔离包实测 user ns 可创建，mnt/pid/net 须依附 user ns（§7.5）。
- `/var/run/netns` 不存在；当前未挂载持久化的命名空间命名文件。

---

## 5. 文件权限与项目目录元数据（只看元数据，不读敏感内容）

### 5.1 项目顶层目录（证据：`project-root-meta.txt`、`project-*-meta.txt`、`secret-paths-meta.txt`）

| 路径 | 属主:属组 | mode | 类型 | 可访问性（对 uid 1234） |
|---|---|---|---|---|
| `/home/user/personal-cloud` | user:user 1234:1234 | 755 | dir | 可读/可遍历；可写（同属主） |
| `apps/` | user:user | 755 | dir | 业务源码树 |
| `backups/` | user:user | 755（子备份目录 700） | dir | Phase 0A 备份；`databases/`、`files/`、`inventory/` 为 700 |
| `bootstrap/` | user:user | 755 | dir | 引导脚本 |
| `config/` | user:user | 755 | dir | 应用配置 |
| `config/secrets/` | user:user | **700** | dir | 仅属主可进入；内容未读取 |
| `data/` | user:user | 755 | dir | 业务数据根 |
| `data/sqlite/` | user:user | **700** | dir | SQLite 数据库目录 |
| `data/uploads/` | user:user | **700** | dir | 用户上传目录 |
| `data/cache/`、`data/documents/` | user:user | 755 | dir | 当前为空 |
| `logs/` | user:user | 755 | dir | 业务日志（644） |
| `runtime/` | user:user | 755 | dir | venv、pid、supervisor 示例配置、`pc_service.py` |
| `reports/` | user:user | 755 | dir | 历史报告 |
| `preview/` | user:user | 755 | dir | 前端预览构建物（含 node_modules，体积大） |
| `phase0b-test/` | user:user | **700** | dir | 本轮测试、证据、脚本 |

### 5.2 敏感文件（仅元数据；**报告不含任何明文 Token/密钥**）（证据：`secret-paths-meta.txt`、`project-config-meta.txt`、`data-sqlite-meta.txt`、`data-uploads-meta.txt`）

| 路径 | mode | 属主 | 大小(B) | mtime（+08:00） | 备注 |
|---|---|---|---|---|---|
| `config/secrets/api_token.txt` | 600 | user:user | 44 | 2026-12-24 11:30:43 | 内容未打开 |
| `config/secrets/file_service_token.txt` | 600 | user:user | 44 | 2026-12-24 12:58:50 | 内容未打开 |
| `config/secrets/management_token.txt` | 600 | user:user | 44 | 2026-12-25 12:47:24 | 内容未打开 |
| `config/secrets/system_monitor_token.txt` | 600 | user:user | 44 | 2026-12-25 12:08:05 | 内容未打开 |
| `data/sqlite/ai_center.db`（+ `-shm`/`-wal`） | 600 | user:user | 159,744（db） | 2026-12-24 16:06 | 未打开数据库 |
| `data/sqlite/file_service.db`（+ `-shm`/`-wal`） | 600 | user:user | 32,768（db） | 2026-12-25 19:08 | 未打开数据库 |
| `data/uploads/files/2026-12/`、`.../tmp/` | 700 | user:user | — | 2026-12-25 14:26 | 上传落地目录 |

补充发现（元数据层面）：`preview/admin-panel-mvp1/logs/public-tunnel-lhr-key-test.log` 文件名含 key，但 mode 644、属主 user:user；本轮**未读取其内容**，建议后续授权阶段核查该日志是否记录了隧道密钥（风险提示，不在本包处理）。

### 5.3 权限薄弱面扫描（证据：`network-and-perms.txt`、`platform-config-metadata.txt`）

- 项目树内（maxdepth 4）**未发现 777 目录或其他用户可写（o+w）文件**。
- 项目文件全部归 uid/gid 1234；`find ! -uid 1234` 在项目树内无结果。
- 符号链接仅存在于 venv 内部（`python → python3`、`python3 → /opt/python3.12/bin/python3`、`lib64 → lib`），无指向项目外敏感路径的业务软链。
- 平台配置目录（root:root）：`/etc/supervisord.conf`、部分 nginx module conf 为 777（证据 `platform-config-metadata.txt`）；本轮未读取、未修改；这些属平台镜像状态，业务用户不可通过常规文件属主关系直接改写（具体 ACL 因 `getfacl` 缺失无法核验，见 §7.1）。

### 5.4 其他本地用户与可登录账户（证据：`etc-passwd.txt`、`etc-group.txt`、`uid0-accounts.txt`、`login-shells.txt`、`shadow-metadata.txt`）

- UID 0：仅 `root`。
- 登录 shell（非 nologin）：`root`（/bin/bash，但容器内通常不直接登录）、`user`（uid 1234，/bin/bash）。
- 系统服务账户：daemon/bin/sys/sync/games/man/lp/mail/news/uucp/proxy/www-data/backup/list/irc/gnats/nobody/_apt/systemd-network/systemd-resolve/messagebus/dnsmasq，全部 nologin。
- 组：存在 `sudo(27)`、`shadow(42)`、`adm(4)`、`disk(6)`、`tty(5)` 等；**user(1234) 的附加组仅 1234**（§4.2）。
- `/etc/shadow`、`/etc/gshadow`：root:shadow 640；内容按约束未读取，口令哈希状态 NOT TESTED。

---

## 6. 进程身份与正式服务隔离（不打印含密钥的 cmdline）

### 6.1 进程用户分布（证据：`processes-count-by-user.txt`、`processes-user-summary.txt`）

| 运行用户 | 进程数 | 代表进程（comm） |
|---|---|---|
| user (1234) | 33 | caddy、mcp_vm_server、python3、gost、websocat、chrome 系列、python-server、Xvnc、openbox、fcitx5、tmux、bash 等 |
| root | 11 | dumb-init、runtime-agent、vm_runtime_hook、supervisord、gem.sh、python3、lark_hijack_pro、nginx(master)、supervisord |
| nobody | 1 | nginx worker（PID 898，组 root） |

### 6.2 隔离观察

- **同一 uid 1234 下混合运行**：业务 Python 进程、浏览器(Chrome)、桌面组件(Xvnc/openbox)、代理(gost)、websocat 等均以 user 身份运行；当前**未见为不同业务服务分配独立 Linux 用户**。历史调查提到“多个服务使用 UID/GID 1234”，本轮复核：项目文件属主统一 1234，进程身份层面业务子进程也均为 user；独立服务账户方案（方案 A）在当前环境尚未落地。
- root 进程集中于平台/监督层（agent、supervisor、nginx master）；业务代码进程未以 root 运行（快照内未发现业务 python/node 进程属 root，除平台注入的 PID 107 python3、PID 140 lark_hijack_pro）。
- 命令行采集受限：为避免泄露 Token，`ps` 仅取 `user,pid,ppid,comm,group`，未展开 `args`；命令行中是否内嵌密钥 NOT TESTED（建议在授权的安全审计阶段以受控方式检查）。

### 6.3 监听端口快照（证据：`listening-sockets-ss.txt`、`listening-sockets-netstat.txt`、`ports-18082-18086.txt`）

| 本地地址:端口 | 进程(可识别) | 绑定范围 |
|---|---|---|
| 127.0.0.1:8091 | python-server PID 604 | loopback |
| 127.0.0.1:8081 | 未识别 | loopback |
| 127.0.0.1:8079 / [::1]:8079 | 未识别 | loopback |
| 127.0.0.1:8118 | gost PID 368 | loopback（代理） |
| 127.0.0.1:18080 | 未识别 | loopback |
| 127.0.0.1:18081 | gost PID 368 | loopback |
| 127.0.0.1:6080 | 未识别 | loopback |
| 127.0.0.2:80 / 127.0.0.2:443 | 未识别（nginx 相关） | loopback 别名 |
| 127.0.0.1:10000 | mcp_vm_server PID 54 | loopback |
| 127.0.0.1:62987 | 未识别 | loopback |
| 127.0.0.1:5900 / [::1]:5900 | Xvnc PID 370 | loopback（VNC） |
| 127.0.0.1:9222 | chrome PID 388 | loopback（调试端口） |
| 127.0.0.1:10080 | 未识别 | loopback |
| **\*:8080** | **caddy PID 53** | **所有接口（0.0.0.0/::）** |
| \*:10900 / \*:10901 | 未识别 | 所有接口 |
| UDP 127.0.0.1:323 / [::1]:323 | 未识别（时间同步） | loopback |

- **18082、18083、18084、18085、18086：无监听**（`ports-18082-18086.txt` + 复核 grep 为空）。本轮未改动任何端口配置。
- 注意：`*:8080` 与 `*:10900/10901` 为非 loopback 绑定；是否对公网暴露由平台网络/反向代理决定，本轮未做连通性测试（NOT TESTED）。

---

## 7. 内核、命名空间与安全模块现状

### 7.1 隔离 / 审计工具存在性（证据：`tool-*.txt`、`container-runtime-presence.txt`、`acl-capabilities.txt`）

| 工具 | 路径 / 状态 | 用途 | 本轮是否运行隔离动作 |
|---|---|---|---|
| `unshare` | `/usr/bin/unshare` present（util-linux 2.37.2，支持 -m/-u/-i/-n/-p/-U/-C/-T、`--map-root-user`） | 创建命名空间 | 本包仅查看 help；隔离包已临时 `unshare` 探测（§7.5），未在本包内重复 |
| `setpriv` | `/usr/bin/setpriv` present（支持 `--nnp`、caps、ruid/rgid、`--clear-groups`） | 进程权限/降权 | 否 |
| `runuser` | `/usr/sbin/runuser` present（通常需 root 切换目标用户） | 以指定用户运行命令 | 否；当前 uid 1234 无法用它切换到其他业务用户 |
| `chroot` | `/usr/sbin/chroot` present（通常需 root/CAP_SYS_CHROOT） | 根目录隔离 | 否 |
| `bwrap`（Bubblewrap） | **NOT FOUND** | 用户态沙箱挂载/命名空间隔离 | 不可用；缺二进制 |
| `getfacl` / `setfacl` | **NOT FOUND** | 文件 ACL 查看/设置 | 无法核验 POSIX ACL；项目目录默认 ACL 状态 NOT TESTED |
| `aa-status` | `/usr/sbin/aa-status` present，但报告 `apparmor not present` | AppArmor 策略状态 | AppArmor 未启用 |
| `sysctl` | `/usr/sbin/sysctl` present（procps-ng 3.3.17） | 内核参数只读查看 | 仅只读；未写入任何 sysctl |
| `ip` | `/usr/sbin/ip` present（iproute2 5.15.0） | 网络/命名空间查看 | 仅 `ip addr` 只读 |
| `ss` / `netstat` | present（iproute2 5.15.0 / netstat） | 套接字只读 | 已用 |
| `ps` | present（procps-ng 3.3.17） | 进程只读 | 已用 |
| `capsh` | `/usr/sbin/capsh` present | capability 状态 | 已只读 `--print` |
| `docker`/`podman`/`ctr`/`runc`/`containerd`/`nerdctl` | **全部 NOT FOUND**；无 docker.sock | 容器运行时 | 不可用 |
| `lxc-run` | NOT FOUND | LXC 容器 | 不可用 |
| `systemctl` | present（容器内服务管理能力受限，未操作） | 系统服务 | 未执行变更 |

### 7.2 内核编译配置（证据：`proc-config-gz.txt`、`proc-filesystems.txt`、`sysctl-user.txt`）

| 内核特性 | 配置/证据 | 结论（静态） |
|---|---|---|
| Namespaces | `CONFIG_NAMESPACES=y`；`/proc/self/ns/*` 符号链接存在；`/proc/filesystems` 含相关节点 | 内核支持；**当前用户能否创建新 ns 未实测** |
| Seccomp | `CONFIG_SECCOMP=y`、`CONFIG_SECCOMP_FILTER=y` | 内核支持过滤；当前进程 `Seccomp=0`，未加载过滤器 |
| Landlock | `CONFIG_SECURITY_LANDLOCK=y` | 内核支持；**规则是否可由 uid 1234 落地未实测**（无 Landlock 状态字段可在 status 中直接判读） |
| AppArmor | `CONFIG_SECURITY_APPARMOR is not set`；`aa-status` 报 not present | **内核未启用 AppArmor** |
| Yama ptrace 限制 | `CONFIG_SECURITY_YAMA is not set` | 未启用 Yama；ptrace 策略不额外收敛 |
| cgroup2 | `/proc/filesystems` 含 cgroup2；挂载为 cgroup2（§7.3） | 已使用 cgroup v2 |
| user namespace 限额 | `/proc/sys/user/max_user_namespaces = 2147483647`；其余 max_*_namespaces 同为上限 | 节点未被系统级压低；隔离包实测 user ns 可创建（§7.5）；其余 ns 类型受 seccomp/挂载策略约束 |

### 7.3 cgroup v2 现状（证据：`cgroup-fs-top.txt`、`cgroup-controllers.txt`、`cgroup-limits.txt`、`proc-self-cgroup.txt`、`proc-self-mounts.txt`）

- 挂载：`cgroup2 /sys/fs/cgroup cgroup2 ro,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot` —— **只读**。
- 进程归属：`0::/`（根 cgroup；无独立业务子组路径）。
- 已挂载控制器：`cpuset cpu io memory hugetlb pids`；`cgroup.subtree_control` 为空（根组未向子组下放控制器）。
- 根组限额（外层沙箱施加，非业务可配）：
  - `memory.max = 8,589,934,592`（8 GiB）；`memory.current ≈ 607–630 MB`。
  - `cpu.max = 400000 100000`（4 倍 CPU 配额，周期 100000µs）；`cpu.weight = 157`。
  - `pids.max = max`（未限制进程数）；`pids.current ≈ 183`。
- **业务侧限制**：因 cgroupfs 只读且无子组，普通用户无法为各业务服务单独建立 CPU/内存/PID 子 cgroup；应用级资源限制只能依赖 ulimit（§4.2）、应用自身逻辑，或等待平台授予可写 cgroup 层级。

### 7.4 Seccomp / AppArmor / Landlock / ACL / 独立用户 / 资源限制 现状汇总

| 机制 | 当前状态（证据） | 能否在本环境由业务直接使用 |
|---|---|---|
| Seccomp 过滤器 | 当前进程 Seccomp=0，无 filter（`proc-self-status.txt`） | 内核支持；加载过滤器通常需进程自行 prctl(PR_SET_SECCOMP)，**未实测**；无系统级默认 profile |
| AppArmor | 未编译进内核；securityfs 空（`apparmor-status-bin.txt`、`securityfs.txt`） | 不可用 |
| Landlock | 内核 y；隔离包实测 ruleset 句柄可建，但 add_rule EPERM、restrict_self EINVAL，**规则未强制执行**（`landlock-and-maps-evidence.json`） | 当前 BLOCKED；需平台策略放行后复测 |
| 文件 POSIX ACL | `getfacl/setfacl` 缺失（`tool-getfacl.txt`、`tool-setfacl.txt`） | 无法查看/设置扩展 ACL；依赖 Unix 属主/组/other 权限 |
| 独立 Linux 用户 | 未落地；业务进程与文件同为 uid 1234（§5.3、§6.1） | 新建系统用户通常需 root（`useradd`/`groupadd`）；当前无提权执行，BLOCKED |
| CPU 限制 | 外层 cgroup cpu.max 4 CPU；无业务子组（§7.3） | 业务无法自建子 cgroup；ulimit 不提供 CPU 份额隔离 |
| 内存限制 | 外层 memory.max 8 GiB；无 swap；无业务子组 | 同上；应用可自行软限额 |
| 磁盘限制 | 项目位于 hpvs_fs 持久盘（10T 配额由平台管理）；无业务级 quota 工具证据 | 未见 `quota`/`xfs_quota` 探测；NOT TESTED |
| PID/进程数限制 | cgroup pids.max=max；ulimit process=unlimited | 无强制进程数隔离 |

### 7.5 命名空间与 Landlock 实测回填（证据：`evidence/isolation/step-summary.json`、`landlock-and-maps-evidence.json`、`network-isolation-survey.json`、`tool-availability.txt`）

> 以下为并行隔离工作包在同一沙箱内的只读临时探测结果（子进程启动后即退出，未常驻、未改规则、未建监听）。本包未重复执行。

**命名空间（`unshare`，util-linux 2.37.2）**

| 组合 | 结果 | 含义 |
|---|---|---|
| `--user`（单独） | PASS exit=0 | 当前 uid 1234 可创建 user namespace |
| `--mount`（单独） | BLOCKED EPERM | 无 user ns 依附时，mnt ns 创建被拒 |
| `--pid`（单独） | BLOCKED EPERM | 同上 |
| `--net`（单独） | BLOCKED EPERM | 同上；当前 CapEff=0，无 CAP_NET_ADMIN |
| `--user --net` | PASS exit=0 | user ns 内可附带 net ns；隔离包探测子 ns 内 loopback 连接被拒/拒绝（`loopback=DENIED_OR_REFUSED`） |
| `--user --pid` | PASS exit=0 | user ns 内可附带 PID ns |
| `--user --mount` | PASS exit=0 | user ns 内可附带 mnt ns；可绑定/挂载范围受 userns 限制，未做持久挂载 |
| `--user --net --pid` | PASS exit=0 | 组合可用 |
| UID/GID 映射 | 映射字节数 0 | user ns 内未建立到宿主真实 UID/GID 的映射；内部“root”不对应宿主 root，提权价值有限 |

**Landlock（`landlock-and-maps-evidence.json`）**

- `create_ruleset(version=3)` 返回句柄 5，`handled_access_fs=135`；内核 ABI 可打开。
- `add_rule` 返回 EPERM；`restrict_self` 返回 -1 / errno 22 (EINVAL)。
- 结论：**Landlock 强制执行在当前进程/沙箱中未生效**；外部/内部探针均成功，不能据此证明路径隔离。方案 E 的 Landlock 子项当前 BLOCKED。

**网络隔离（`network-isolation-survey.json`）**

- 未修改任何防火墙、路由、代理、netns 或应用策略；默认 netns 出口开放。
- 裸 netns 创建 BLOCKED；仅 `unshare -Urn` 类组合成功。
- 出站全阻断、依赖源白名单、管理面阻断三类方案均为理论调研，`actually_verified: false`；CapEff=0，无 CAP_NET_ADMIN，未探测 iptables/nftables。

**工具补充（隔离包 `tool-availability.txt`，与本包 §7.1 互证）**：`newuidmap`、`newgidmap`、`firejail` NOT FOUND；`apparmor_parser` 二进制存在但 AppArmor 未启用（§7.2）；无 containerd 套接字。

### 7.6 挂载与 proc 可见性（证据：`proc-self-mountinfo.txt`、`proc-self-mounts.txt`）

- 根 overlay：lowerdir 来自 nydus 镜像层，upperdir/wordir 在 Kata 快照块设备；`redirect_dir=on, metacopy=on`。
- `/proc/sys` 以 **ro** 挂载；`/proc/bus|fs|irq` 等 ro；`/proc/keys`、`/proc/timer_list` 被 tmpfs 遮蔽（容器常见硬化）。
- `/sys` 整体 ro,nosuid,nodev,noexec；`/sys/fs/cgroup` 为其中只读子挂载。
- 持久数据通过 virtiofs/hpvs_fs 透传：`/home/user`、`/sandboxdata/*`、浏览器 cookie 目录；挂载选项含 `default_permissions, allow_other`（证据 mountinfo），跨文件系统权限语义以属主与 mode 为准。

---

## 8. 隔离方案比较（A–E）

> 评级维度：实现条件 / 权限要求 / 是否需要 root / 是否需安装系统依赖 / 文件系统隔离 / 进程隔离 / 网络隔离 / CPU-内存-磁盘限制 / 个人服务器适配度 / 当前平台兼容性 / **当前是否可实际使用**。
> 严格区分：内核支持 ≠ 用户可创建 ≠ 沙箱允许 ≠ 已测试通过。当前可用性列只反映本轮只读快照下的事实。

### 8.1 方案 A：独立 Linux 用户 + 文件权限

| 维度 | 评估 |
|---|---|
| 实现条件 | 为每类业务服务创建专用系统用户/组；目录与数据库按属主/组 700/600 划分；服务以对应用户运行；sudoers 仅按需最小授权 |
| 权限要求 | 创建用户/组、chown 服务目录、配置 supervisor 以指定用户运行，均需 root 或等价能力 |
| 是否需要 root | **是**（`useradd/groupadd`、`chown`、修改服务启动用户） |
| 是否需安装系统依赖 | 一般不需要额外包；取决于现有 supervisor 是否支持 `user=`（present，配置层面支持，未改配置） |
| 文件系统隔离 | **强（Unix DAC 层）**：不同用户互不读写私有目录；可叠加最小化 group；无 ACL 工具辅助时细粒度共享较弱 |
| 进程隔离 | 中：UID 不同，进程间默认不可 ptrace/发信号；但同一机器、同一内核、同一文件系统视图，不提供命名空间级隔离 |
| 网络隔离 | **无**：所有用户共享同一网络命名空间与监听栈，靠绑定地址/防火墙区分 |
| CPU/内存/磁盘限制 | 无内建；需配合 cgroup 子组（当前只读，BLOCKED）或 ulimit/应用限额；磁盘靠目录配额（工具未探测） |
| 个人服务器适配度 | 高：概念简单、可审计、符合最小权限；适合长期常驻的几个服务 |
| 当前平台兼容性 | 中：文件属主与 mode 现状良好（§5），但用户级隔离未建立；root 服务层由平台 supervisor 管理 |
| **当前是否可实际使用** | **否（BLOCKED 在 root）**：本轮无提权；新建用户/改属主/改服务用户属系统配置变更，须单独授权阶段执行。静态文件权限基础已具备 |

### 8.2 方案 B：独立 Linux 用户 + Namespace（unshare：mnt/pid/net/uts/ipc/user）

| 维度 | 评估 |
|---|---|
| 实现条件 | 在服务启动封装中 `unshare --mount --pid --net --ipc --uts [--user --map-root-user]` 拉起子进程；配合独立用户；私有挂载视图、独立 PID 栈、可选独立网卡/lo |
| 权限要求 | 创建 user namespace 通常允许非 root（取决于内核 `userns` 策略与沙箱 seccomp）；创建非 user namespace（如独立 net ns）在许多容器中需对应能力；挂载私有 tmpfs/bind mount 在 userns 内受限 |
| 是否需要 root | **视子类型而定**：纯 user+mount+pid namespace 在宽松策略下可非 root；独立 network namespace、新挂载点、`--map-root-user` 到真实 root 之外的映射常需 CAP_SYS_ADMIN/对应能力；当前 CapEff=0 |
| 是否需安装系统依赖 | `unshare` present（§7.1）；无需新包；网络隔离若需 veth/网桥通常需 root 与平台网络配合 |
| 文件系统隔离 | 中–强（mnt namespace + bind mount 私有视图）；但非 root 时绑定/挂载能力受 userns 与挂载传播限制；根文件系统仍共享镜像层 |
| 进程隔离 | 强（独立 PID namespace，子进程在父视角可见、子内部 PID 从 1 起） |
| 网络隔离 | **受限（隔离包实测）**：裸 net ns EPERM；`unshare -U -n` 成功，子 ns 内 loopback 被拒；无 CAP_NET_ADMIN，无法配置 veth/路由，子 ns 通常仅 lo、无出站保证（§7.5） |
| CPU/内存/磁盘限制 | namespace 本身不提供限额；仍需 cgroup 子组（当前只读） |
| 个人服务器适配度 | 中：比单用户隔离强，运维复杂度上升；适合把不可信插件/任务与常驻服务分开 |
| 当前平台兼容性 | **隔离包已实测部分组合**：user ns 与 user+net/pid/mnt 组合 exit=0；裸 mnt/pid/net EPERM（§7.5）；映射为空，无宿主 root 映射 |
| **当前是否可实际使用** | **部分可用（隔离包实测）**：user namespace 可创建；mnt/pid/net 必须依附 user ns 才成功（裸 ns EPERM）；user+net/pid/mnt 组合 exit=0。映射为空、无 root 映射；独立网络出口与持久挂载能力仍受限。详见 §7.5 |

### 8.3 方案 C：Bubblewrap 等用户态隔离（bwrap / 同类沙箱封装）

| 维度 | 评估 |
|---|---|
| 实现条件 | bwrap 以非 root 方式组合 user/mnt/pid namespace、只读绑定根、私有 /tmp、--unshare-net 等运行命令；适合单命令/单次任务沙箱 |
| 权限要求 | 设计目标为非 root；依赖内核 userns 支持与允许的挂载行为 |
| 是否需要 root | 通常否（前提：内核允许 userns、无强制 seccomp 拦截） |
| 是否需安装系统依赖 | **是：`bwrap` NOT FOUND**（`tool-bwrap.txt`）；需安装 bubblewrap 包；本轮按约束未安装。同类替代如 `firejail` 未探测、亦非预装 |
| 文件系统隔离 | 强（按需只读绑定、私有 tmpfs、屏蔽宿主目录） |
| 进程隔离 | 中–强（内部 PID namespace） |
| 网络隔离 | `--unshare-net` 依赖底层 net ns；隔离包证实 user+net 组合 exit=0，但无 veth/路由能力（§7.5）；bwrap 本体缺失，封装行为未测 |
| CPU/内存/磁盘限制 | bwrap 本身不做资源限额；需外层 cgroup |
| 个人服务器适配度 | 中：适合不可信上传内容/临时任务的一次性执行；不适合作为常驻多服务的唯一边界 |
| 当前平台兼容性 | 工具缺失；底层 namespace 允许性同样待实测 |
| **当前是否可实际使用** | **否（二进制缺失）**；底层 userns 已由隔离包证实可创建（§7.5），但 mnt/net 依附行为与 bwrap 封装仍需在安装后复测；`newuidmap/newgidmap` 亦缺失 |

### 8.4 方案 D：容器方案（Docker / Podman / containerd / runc / LXC）

| 维度 | 评估 |
|---|---|
| 实现条件 | 容器运行时 + 镜像分层 + 镜像内独立用户 + 只读根 + 资源 limits；由运行时管理 namespace 与 cgroup |
| 权限要求 | 守护进程或 rootful/rootless 运行；镜像拉取、端口映射、cgroup 写入通常需相应权限 |
| 是否需要 root | 通常需要（rootful）；rootless podman 可降低权限，但仍依赖内核/userns 与运行时安装 |
| 是否需安装系统依赖 | **是且当前全部缺失**：docker/podman/ctr/runc/containerd/nerdctl/lxc-run 均 NOT FOUND；无 docker.sock（`container-runtime-presence.txt`） |
| 文件系统隔离 | 强（镜像层 + 可写层 + 卷挂载） |
| 进程隔离 | 强（PID/mnt/ipc/uts namespace，默认独立进程视图） |
| 网络隔离 | 强（独立 bridge/容器网络；当前平台网络是否允许新建网桥 NOT TESTED） |
| CPU/内存/磁盘限制 | 运行时原生支持 limits（映射到 cgroup）；但当前 cgroupfs 只读、无子组，业务无法自行落地子 cgroup，限额能力可能受限 |
| 个人服务器适配度 | 高（标准化、可复现），但对小规模个人服务有运维与资源开销 |
| 当前平台兼容性 | 运行时缺席；沙箱本身已是 Kata 容器，再嵌套容器（Docker-in-Docker / 嵌套 runc）常受嵌套隔离与设备 cgroup 限制 |
| **当前是否可实际使用** | **否（BLOCKED：无运行时、无套接字；安装与嵌套可行性 NOT TESTED）**；不建议在 Phase 0B 只读阶段引入 |

### 8.5 方案 E：当前平台限制下的组合方案（Landlock 规则 + 受限任务执行器 + 网络 namespace 尝试 + ulimit/应用级资源限制）

| 维度 | 评估 |
|---|---|
| 实现条件 | ① 应用内 Landlock 规则限定可读写路径；② 受限执行器：短生命周期子进程，降权运行、清理临时目录、不继承密钥环境；③ 按需尝试 net namespace（仅在隔离包证实允许后）；④ ulimit（nofiles/stack/进程数/核心转储关闭）+ 应用自管内存/超时/磁盘配额 |
| 权限要求 | Landlock 对非 root 进程可用（内核 y）；受限执行器用 `setpriv --nnp --clear-groups` 降权（present）；不要求 root 即可在本进程内收敛能力与权限 |
| 是否需要 root | **否（在单进程/任务边界内）**；不新建系统用户、不改系统配置；跨用户隔离仍弱于方案 A |
| 是否需安装系统依赖 | 无需新包（`setpriv` present；Landlock 由应用系统库调用）；`getfacl` 缺失不影响本方案 |
| 文件系统隔离 | 中：Landlock 路径白名单 + 私有临时目录；属 DAC 之上的内核访问控制，不提供独立挂载视图 |
| 进程隔离 | 弱–中：同 UID 同 ns；靠执行器生命周期、降权、不暴露特权环境变量；非强边界 |
| 网络隔离 | 受限：隔离包证实 user+net 组合 exit=0，但无 CAP_NET_ADMIN、无 veth/路由；未证实独立出口前，任务与常驻服务共享网络栈（§7.5） |
| CPU/内存/磁盘限制 | ulimit 可限文件句柄/栈/核心转储；内存/CPU 份额依赖外层沙箱 cgroup；磁盘靠临时目录大小约束与应用校验 |
| 个人服务器适配度 | **当前阶段最可行的务实路线**：不触碰系统配置，先收敛单任务执行面，再随平台授权逐步叠加 A/B/C/D |
| 当前平台兼容性 | 高：全部基于现有二进制与内核能力；无安装动作 |
| **当前是否可实际使用** | **部分可行（隔离包实测回填）**：user+net/pid/mnt 组合可 `unshare` 成功；**Landlock 规则落地 BLOCKED**（add_rule EPERM、restrict_self EINVAL，无强制规则）；seccomp filter NOT TESTED。可先落地 ulimit + 执行器降权 + 路径白名单；Landlock 与独立 net 出口待平台条件改善后再评估 |

### 8.6 方案对比总表

| 方案 | 需 root | 需安装依赖 | FS 隔离 | 进程隔离 | 网络隔离 | 资源限额 | 当前可用 | 主要阻塞 |
|---|---|---|---|---|---|---|---|---|
| A 独立用户 + 文件权限 | 是 | 否 | 强(DAC) | 中 | 无 | 弱（依赖 cgroup/配额） | **否（BLOCKED root）** | 无系统用户创建权限 |
| B 用户 + Namespace | 部分/常需 | 否（unshare 在） | 中–强 | 强 | 受限（user+net 成功，无 veth） | 无内建 | **部分可用（隔离包实测）** | 裸 mnt/pid/net EPERM；映射为空；独立出口未证 |
| C Bubblewrap | 通常否 | **是（bwrap 缺）** | 强 | 中–强 | 可选（未证实） | 无内建 | **否** | 二进制缺失 + ns 未实测 |
| D 容器 | 通常是 | **是（运行时全缺）** | 强 | 强 | 强（待平台网络证实） | 运行时原生，受只读 cgroup 约束 | **否（BLOCKED）** | 无运行时/套接字；嵌套可行性未知 |
| E Landlock + 受限执行器 + ulimit 组合 | 否 | 否 | 中(Landlock) | 弱–中 | 未证实 | ulimit + 应用限额 | **部分可行；运行时行为待验证** | Landlock/net ns 未实测；跨用户隔离弱 |

---

## 9. 风险与限制

### 9.1 已观测风险（有证据）

1. **免密全量 sudo（高）**：编排者证据 `(ALL) NOPASSWD: ALL`；叠加 `NoNewPrivs=0`、空 securebits、当前进程虽 CapEff=0 但 CapBnd 宽泛。业务代码一旦获得命令执行点，可提权 root，突破用户态隔离观测。证据：§1.4、§4.2、`runtime-versions.txt`。
2. **无 Seccomp 默认 Profile（中）**：所有业务进程 Seccomp=0；系统调用面未被白名单收敛。证据 `proc-self-status.txt`。
3. **同一 UID 混合多类进程（中）**：浏览器、桌面、代理、业务服务同为 uid 1234；任一进程被攻陷可访问同属主私有目录（含 600 token 文件与数据库）。证据 §6.1、§5.2。
4. **非 loopback 监听（中，待外部暴露性确认）**：caddy `*:8080`、`*:10900/10901`；本轮未测试公网可达性。证据 §6.3。
5. **无 swap（中）**：内存峰值叠加无交换，OOM 可能直接终止进程；缺少业务内存子限额。证据 `mem-info.txt`、`cgroup-limits.txt`。
6. **平台镜像部分 root 配置文件为 777（低–中，元数据层面）**：nginx module conf、supervisord.conf 权限宽松；本轮未读未改；建议平台镜像硬化时复核。证据 `platform-config-metadata.txt`。
7. **预览日志文件名含 key（低，内容未核查）**：`preview/.../public-tunnel-lhr-key-test.log` 644；需授权阶段确认是否泄露隧道密钥。证据 `secret-paths-meta.txt`。

### 9.2 调查方法限制（不构成环境结论）

- `getfacl/setfacl` 缺失：无法核验扩展 ACL；§5 的隔离判断基于 Unix mode/owner。
- 未读取 shadow、token、数据库与日志内容：口令强度、密钥轮换、日志敏感信息 NOT TESTED。
- 未执行 `unshare`/bwrap/容器任何启动动作：§8 的 B/C/D 可用性不得据静态证据视为通过。
- 未进行端口连通性、TLS 配置、反向代理链路审计；网络暴露面 NOT TESTED。
- 容器内 `systemctl` 服务状态未查询；cron 是否被平台拉起未在长时间窗口观测。
- 历史调查中“多个服务使用 UID/GID 1234”在文件属主层面复核为一致；进程级服务账户拆分情况见 §6.1。

---

## 10. 阻塞项（BLOCKED）与未验证项（NOT TESTED）

### 10.1 BLOCKED（受权限/对象缺失约束，本轮未执行）

| # | 阻塞项 | 原因（证据） | 需要的前置条件 |
|---|---|---|---|
| B1 | 新建独立系统用户/组并切换服务运行身份（方案 A） | 创建用户、chown、修改服务启动用户需 root；本轮禁止 sudo | 单独授权的系统配置阶段；平台 supervisor 配置变更窗口 |
| B2 | 为业务服务建立独立 cgroup 子组并设置 CPU/内存/PID 限额 | `/sys/fs/cgroup` 只读；进程在根组 `0::/`；无写权限（`proc-self-mounts.txt`、`cgroup-limits.txt`） | 平台授予可写 cgroup 层级或由 root 守护进程代为创建 |
| B2b | 裸 mount / PID / network namespace 创建 | 隔离包 `unshare` 单独 `-m/-p/-n` 均 exit=1 EPERM；仅依附 `--user` 后成功（`step-summary.json`） | 平台放宽对应 namespace 能力，或在 user namespace 封装内使用 |
| B2c | Landlock 规则强制执行 | ruleset 句柄可建，但 `add_rule` EPERM、`restrict_self` EINVAL；无规则生效（`landlock-and-maps-evidence.json`） | 平台/seccomp 策略放行 Landlock 系统调用与规则安装；复测后再纳入方案 E |
| B3 | 安装并使用 Bubblewrap（方案 C） | `bwrap` NOT FOUND；约束禁止安装软件（`tool-bwrap.txt`） | 授权安装系统依赖；随后隔离包验证 userns/mnt/net |
| B4 | 容器方案落地（方案 D） | docker/podman/ctr/runc/containerd/nerdctl/lxc-run 全部缺失，无 docker.sock（`container-runtime-presence.txt`） | 平台允许安装运行时；确认嵌套容器设备/cgroup 可行性 |
| B5 | 读取 `/proc/1/exe` 真实二进制路径 | 符号链接读取 Permission denied（`init-1.txt`，rc=2）；非 root 不可见 root 进程 exe | root 上下文审计（单独授权） |
| B6 | 核验文件 POSIX ACL | `getfacl/setfacl` NOT FOUND（`tool-getfacl.txt`、`tool-setfacl.txt`） | 安装 ACL 工具或由 root 审计；本轮不安装 |
| B7 | 读取 shadow/gshadow 口令哈希状态 | 约束禁止读取；文件 root:shadow 640（`shadow-metadata.txt`） | 授权的凭据审计阶段 |
| B8 | 收敛 sudo `(ALL) NOPASSWD: ALL` | 修改 sudoers 属系统配置变更；本轮禁止改动，也未用 sudo | 单独授权的硬化阶段；先建立替代提权通道再收敛规则 |

### 10.2 NOT TESTED（静态证据存在，但运行时行为未在本包验证）

| # | 未验证项 | 关联方案/章节 | 建议验证方式（后续隔离工作包，只读/临时退出） |
|---|---|---|---|
| N1 | ~~user namespace 创建~~ **已由隔离包 PASS**（§7.5）；`--map-root-user` 到宿主 root 的映射效果仍需复测 | B、C、D、E | 隔离包已证 user ns exit=0；映射字节为 0，未映射宿主 UID |
| N2 | ~~mount namespace~~ **裸 mnt ns BLOCKED；user+mount PASS**（§7.5）；私有绑定目录范围与挂载传播尚未细测 | B、C | 在 `unshare -U -m` 内临时挂载 tmpfs/绑定并退出清理；记录挂载传播标志 |
| N3 | ~~PID namespace~~ **裸 pid ns BLOCKED；user+pid PASS**（§7.5）；子内部 PID 视图与僵尸回收未细测 | B、C | `unshare -U -p -f` 运行 `ps` 观察 PID 视图与子进程回收 |
| N4 | ~~network namespace~~ **裸 net ns BLOCKED；user+net PASS**（§7.5）；子 ns 内出口联网能力、veth/路由未测 | B、C、E | 隔离包已见子 ns loopback 被拒；进一步测出站连通性（不配置持久网桥） |
| N5 | ~~Landlock 规则落地~~ **BLOCKED**（§7.5）；待平台放行后复测 add_rule/restrict_self | E | 平台策略放宽后，最小程序加载规则并访问白名单外路径，观察 EPERM |
| N6 | Seccomp 过滤器能否在业务进程中自行加载（prctl） | E、整体硬化 | 最小测试进程加载白名单 filter，验证系统调用拦截与退出码 |
| N7 | 容器嵌套运行时可行性（即使后续安装） | D | 平台沙箱是否透传所需设备、cgroup 与 userns；单独评估 |
| N8 | 端口 8080/10900/10901 对外暴露范围、TLS 与反向代理链路 | §6.3 | 授权的网络审计；只读探测本地配置，不发起对外攻击扫描 |
| N9 | cron 守护是否运行、是否存在计划任务落地 | §4.3 | 更长窗口进程快照；检查用户 crontab（约束范围内只读） |
| N10 | 项目进程命令行是否内嵌 Token/密钥 | §6.2 | 受控审计环境下查看受保护进程 cmdline；避免在普通日志泄露 |

---

## 11. 未决项与后续建议（不构成执行授权）

1. **优先级 P0：sudo 规则收敛评估**。在进入服务拆分前，先确认 `(ALL) NOPASSWD: ALL` 是否为平台临时调试规则；最小化为仅必要命令、必要用户。
2. **优先级 P0：隔离能力后续复测**。隔离包已回填 N1–N5 的 namespace/Landlock 结果（§7.5、§10.2）；剩余 N6（seccomp filter）、N7（容器嵌套）、N8（对外暴露面）待授权阶段验证。
3. **优先级 P1：受限任务执行器基线（方案 E 先落地部分）**。短生命周期子进程 `setpriv --nnp --clear-groups`、不继承密钥环境、私有临时目录、ulimit 收敛（nofiles/stack/core）、超时与内存软限额。
4. **优先级 P1：业务服务账户拆分（方案 A 条件成熟后）**。配合只读 cgroup 现状，先完成用户/组与目录属主设计，再等待平台 cgroup 写权限或 root 守护进程配合。
5. **优先级 P2：敏感日志与密钥治理复核**。核查 `preview` 下文件名含 key 的日志；确认 token 文件权限轮换流程；数据库备份访问权限（备份目录已 700，符合基线）。
6. **记录归档**：本报告与 `evidence/security/`、`scripts/security-collect.sh` 共同构成 Phase 0B-A 证据包；后续报告应引用本报告证据文件名而非复述原始输出。

---

## 附录 A：证据文件索引（`/home/user/personal-cloud/phase0b-test/evidence/security/`）

- 身份与资源：`identity-id.txt`、`identity-groups.txt`、`identity-whoami.txt`、`identity-pwd.txt`、`identity-env-shell.txt`、`limits-ulimit.txt`、`cpu-info.txt`、`mem-info.txt`、`disk-usage.txt`、`disk-inode.txt`、`uptime.txt`、`loadavg.txt`、`runtime-versions.txt`
- 系统与内核：`os-release.txt`、`kernel-uname.txt`、`kernel-version.txt`、`uptime-proc.txt`、`proc-config-gz.txt`、`landlock-config.txt`、`sysctl-kernel.txt`、`sysctl-user.txt`、`proc-sys-cgroup.txt`、`securityfs.txt`
- 进程与能力：`proc-self-status.txt`、`proc-self-capabilities.txt`、`proc-self-cgroup.txt`、`proc-self-mounts.txt`、`proc-self-mountinfo.txt`、`proc-self-namespace.txt`、`proc-filesystems.txt`、`proc-1-status-head.txt`、`proc-cmdline-truncated.txt`、`processes-user-summary.txt`、`processes-count-by-user.txt`、`acl-capabilities.txt`
- 网络：`listening-sockets-ss.txt`、`listening-sockets-netstat.txt`、`ports-18082-18086.txt`、`network-and-perms.txt`
- cgroup：`cgroup-fs-top.txt`、`cgroup-controllers.txt`、`cgroup-self.txt`、`cgroup-limits.txt`
- 用户与组：`etc-passwd.txt`、`etc-group.txt`、`uid0-accounts.txt`、`login-shells.txt`、`shadow-metadata.txt`
- 项目元数据：`project-root-meta.txt`、`project-apps-meta.txt`、`project-backups-meta.txt`、`project-bootstrap-meta.txt`、`project-config-meta.txt`、`project-data-meta.txt`、`data-sqlite-meta.txt`、`data-uploads-meta.txt`、`project-logs-meta.txt`、`project-runtime-meta.txt`、`project-preview-meta.txt`、`project-reports-meta.txt`、`project-phase0b-test-meta.txt`、`secret-paths-meta.txt`、`platform-config-metadata.txt`
- 工具存在性：`tool-unshare.txt`、`tool-bwrap.txt`、`tool-setpriv.txt`、`tool-runuser.txt`、`tool-chroot.txt`、`tool-getfacl.txt`、`tool-setfacl.txt`、`tool-aa-status.txt`、`tool-sysctl.txt`、`tool-ip.txt`、`tool-ss.txt`、`tool-netstat.txt`、`tool-ps.txt`、`tool-capsh.txt`、`tool-docker.txt`、`tool-podman.txt`、`tool-ctr.txt`、`tool-runc.txt`、`tool-lxc-run.txt`、`tool-caddy.txt`、`tool-nginx.txt`、`tool-supervisorctl.txt`、`tool-systemctl.txt`、`tool-id.txt`、`tool-lsstat.txt`
- 平台运行时：`init-1.txt`、`systemctl-presence.txt`、`supervisor-presence.txt`、`cron-presence.txt`、`web-servers-presence.txt`、`container-runtime-presence.txt`

## 附录 B：合规声明

- 本报告未包含任何明文 Token、密码、私钥或密钥内容；secrets 目录与数据库仅记录路径、属主、权限、大小与时间戳。
- 本轮未调用 `sudo`，未安装软件包，未启动/停止/重启服务，未修改项目源码、正式数据库、备份、平台配置、启动配置、sudoers 或系统用户。
- 所有“当前可用”结论以 2026-12-25 19:27–19:29 (+08:00) 只读快照为准；环境变更后须重新采集证据。
