# 附件 C：pc_service.py.orig 原件真实性核验报告（任务 C）

- 核验时间：2026-12-25（Asia/Shanghai，UTC+8）
- 核验模式：**只读**。未修改 `pc_service.py`、未修改第 89 行附近归档路径注释、未启停服务、未恢复/覆盖任何文件；未使用 `py_compile`（避免写入 `__pycache__`）。
- 核验对象：
  - 当前文件：`/home/user/personal-cloud/runtime/pc_service.py`
  - 归档副本：`/home/user/p5-cleanup-archive/runtime/pc_service.py.orig`
- 状态图例：**已验证**（有可信基线哈希或外部证据支撑）｜**部分验证**（内容关系可证，密码学基线不全）｜**未验证**（无可信原始基线，禁止凭文件名推断）｜**仅设计**（建议性方案，未实施）｜**不具备实施条件**（本轮边界内无法完成）。

> 重要原则：文件名 `.orig` 本身不构成“原始文件”证据；必须以清理前基线哈希或可信副本为准。下文把“两文件之间的内容关系证据”与“相对清理前基线的密码学证据”分开陈述。

---

## 一、结论摘要

1. **`.orig` 与 P5 清理前基线一致，判定为「原始副本（已验证）」。** 依据：P4-C Stage2 前置验证阶段留存的基线哈希清单 `formal-files-hashes.txt` 第 88 行记录 `runtime/pc_service.py` 的 SHA-256 为 `d91de72d…c635e`，与归档副本 `.orig` 的实测哈希逐位一致；该基线采集于 2026-12-24 20:52（P4-C Stage2 规格定稿阶段，报告声明本轮未改动业务源码），早于 P5 清理（2026-12-25 09:04 / 09:20），属于清理前基线。
2. **两文件内容关系：仅 ai-center 注册块及其 P5 注释存在差异，其余逐字节相同（已验证）。** `diff -u` 仅 1 个 hunk；website、file-service 两个注册块在两文件中逐字节哈希相同；ai-center 块在当前文件中仅被加 `# ` 注释前缀，剥离前缀后与 `.orig` 块哈希相同。
3. **台账 `MANIFEST.csv` 第 38 行记录的 size/sha256 对应“当前已注释版本”，不是 `.orig`（已验证）。** 该行 size=14627、sha256=`249c1299…79175d`，与当前文件一致；台账未保存 `.orig`（14325 字节 / `d91de72d…c635e`）的哈希。台账文字称 “orig 为改动前完整副本”，但其哈希字段填的是改动后状态，属台账记录口径问题，不影响以独立基线清单得出的原件判定。
4. **当前文件与 `.orig` 均通过 AST 语法解析（已验证）**；`.pyc` 为编译产物、非源码副本，仅作旁证（见 §四.3、§八）。
5. **Git 裸克隆历史中不存在 `runtime/pc_service.py`，也不存在任一目标哈希的 blob（已验证）**；版本控制兜底缺失，基线证据来自工作区基线清单而非 Git。
6. **报告口径提示**：P5 C 报告 §0 与综合报告 B.3.1 称 `.orig` “由当前注释版反推重建”，但其哈希与清理前基线清单一致；“反推重建”的过程描述与密码学核验结果存在张力——本次以哈希基线为准，过程性表述不改变原件判定。

| 判定项 | 结论 | 证据强度 |
|---|---|---|
| `.orig` 是否与清理前原始文件一致 | **是**（哈希匹配清理前基线 `d91de72d…`） | 已验证（独立基线清单） |
| 分类 | **原始副本** | 已验证 |
| 两文件除 ai-center 块外是否一致 | **是** | 已验证（逐块哈希 + diff） |
| 台账是否保存 `.orig` 哈希 | **否**；台账哈希字段对应改动后版本 | 已验证 |

---

## 二、两文件基本信息与完整差异

### 2.1 基本信息（命令：`ls -l` / `stat` / `sha256sum`）

| 项目 | 当前文件 `pc_service.py` | 归档副本 `pc_service.py.orig` |
|---|---|---|
| 绝对路径 | `/home/user/personal-cloud/runtime/pc_service.py` | `/home/user/p5-cleanup-archive/runtime/pc_service.py.orig` |
| 字节数 | 14627 | 14325 |
| SHA-256 | `249c129987d01006e6604130d6966d5f35d4befa235b9ab6560baaf2e079175d` | `d91de72d0203745244e9ebd862b5bd646b29c6e4ebee31ae939603a3ac7c635e` |
| mtime | 2026-12-25 09:04:32 +0800 | 2026-12-25 09:20:29 +0800 |
| 行数 | 407 | 404 |
| AST 解析 | OK | OK |

复算命令与结果：

```text
$ sha256sum /home/user/personal-cloud/runtime/pc_service.py /home/user/p5-cleanup-archive/runtime/pc_service.py.orig
249c129987d01006e6604130d6966d5f35d4befa235b9ab6560baaf2e079175d  /home/user/personal-cloud/runtime/pc_service.py
d91de72d0203745244e9ebd862b5bd646b29c6e4ebee31ae939603a3ac7c635e  /home/user/p5-cleanup-archive/runtime/pc_service.py.orig
```

与协调人提供的基线值一致，未发现大小或哈希偏差。

### 2.2 完整差异（`diff -u`，仅 1 个 hunk）

命令：`diff -u /home/user/p5-cleanup-archive/runtime/pc_service.py.orig /home/user/personal-cloud/runtime/pc_service.py`

```diff
--- /home/user/p5-cleanup-archive/runtime/pc_service.py.orig  2026-12-25 09:20:29 +0800
+++ /home/user/personal-cloud/runtime/pc_service.py            2026-12-25 09:04:32 +0800
@@ -84,18 +84,21 @@
         stdout_log=LOG_DIR / "file-service.stdout.log",
         stderr_log=LOG_DIR / "file-service.stderr.log",
     ),
-    "ai-center": Service(
-        service_id="ai-center",
-        display_name="Personal Cloud AI Center Metadata Service",
-        app_module="app.main:app",
-        work_dir=PC_BASE / "apps" / "ai-center",
-        host="127.0.0.1",
-        port=18085,
-        pid_file=PID_DIR / "ai-center.pid",
-        snapshot_file=PID_DIR / "ai-center.snapshot.json",
-        stdout_log=LOG_DIR / "ai-center.stdout.log",
-        stderr_log=LOG_DIR / "ai-center.stderr.log",
-    ),
+    # P5 cleanup (subtask C, 2026-12-25): ai-center dedicated metadata service isolated.
+    # Registration entry commented out; website and file-service entries below are untouched.
+    # Restore from /tmp/p5-cleanup-archive/runtime/pc_service.py.orig if rollback is required.
+    # "ai-center": Service(
+    #     service_id="ai-center",
+    #     display_name="Personal Cloud AI Center Metadata Service",
+    #     app_module="app.main:app",
+    #     work_dir=PC_BASE / "apps" / "ai-center",
+    #     host="127.0.0.1",
+    #     port=18085,
+    #     pid_file=PID_DIR / "ai-center.pid",
+    #     snapshot_file=PID_DIR / "ai-center.snapshot.json",
+    #     stdout_log=LOG_DIR / "ai-center.stdout.log",
+    #     stderr_log=LOG_DIR / "ai-center.stderr.log",
+    # ),
 }
```

增删行统计（`diff` 管道 `awk`）：

- 新增行（`>`，当前文件）：**15**（3 行 P5 说明注释 + 12 行注释化的 ai-center 块）。
- 删除行（`<`，`.orig`）：**12**（活动态 ai-center 块）。
- hunk 数：**1**（`@@` 计数 = 1）。

### 2.3 块外一致性证明

- 第 1–62 行（模块头、导入、`Service` 数据类定义、website 块之前）：两文件 `diff` 无差异。
- ai-center 块之后：`.orig` 第 102–404 行 与 当前文件第 105–407 行 `diff` 无差异（行数偏移 3，由当前文件多出 3 行 P5 注释造成）。
- 结论：除 ai-center 注册块与新增 3 行 P5 注释外，不存在其他差异（已验证）。

### 2.4 第 89 行归档路径注释（原样引用，未修改）

当前文件第 87–89 行：

```text
87:     # P5 cleanup (subtask C, 2026-12-25): ai-center dedicated metadata service isolated.
88:     # Registration entry commented out; website and file-service entries below are untouched.
89:     # Restore from /tmp/p5-cleanup-archive/runtime/pc_service.py.orig if rollback is required.
```

该注释中的路径为 `/tmp/p5-cleanup-archive/...`；实际持久归档位于 `/home/user/p5-cleanup-archive/...`。按任务边界，本次**原样引用、不修改**该注释；路径偏差记录于 §八未验证项。

---

## 三、三个注册块逐块比对

### 3.1 块边界行号（`grep -n 'Service('` / 键名定位）

| 注册项 | `.orig` 行号 | 当前文件行号 | 状态 |
|---|---|---|---|
| `website` | 63–74 | 63–74 | 两文件均活动 |
| `file-service` | 75–86 | 75–86 | 两文件均活动 |
| `ai-center` | 87–98 | 90–101 | `.orig` 活动；当前文件整段注释 |

### 3.2 website 块（`.orig` 63–74 / 当前 63–74）

管道 `sed -n` 提取后 `sha256sum`（不落盘）：

```text
website orig lines 63-74 sha=edc90b172bcad9388f8d68853196ee7bfdbc2325f177a6549597cd9b8f5bd025
website curr lines 63-74 sha=edc90b172bcad9388f8d68853196ee7bfdbc2325f177a6549597cd9b8f5bd025
website: IDENTICAL
```

### 3.3 file-service 块（`.orig` 75–86 / 当前 75–86）

```text
file-service orig lines 75-86 sha=b068c5630c913faca3e19fb118123a56a89e85d3f8a8c3c67e55fa012b52d7e0
file-service curr lines 75-86 sha=b068c5630c913faca3e19fb118123a56a89e85d3f8a8c3c67e55fa012b52d7e0
file-service: IDENTICAL
```

### 3.4 ai-center 块（`.orig` 87–98 / 当前 90–101）

原始（未剥离注释）块哈希：

```text
.orig  block 87-98 sha=8444bf43f9a5a93d1d6b5eaab461d8e74bec5fd30a89408a374c6952da7a33a5
current block 90-101 sha=2a4cd3d303610757fd05d1358318492e15b959360629763aa352813421d99ada
```

当前文件各行去除行首 `# ` 前缀后再哈希：

```text
current 90-101 strip "# " sha=8444bf43f9a5a93d1d6b5eaab461d8e74bec5fd30a89408a374c6952da7a33a5
.orig   87-98              sha=8444bf43f9a5a93d1d6b5eaab461d8e74bec5fd30a89408a374c6952da7a33a5
```

剥离注释前缀后两块哈希一致，证明当前文件注释化操作只增加了 `# ` 前缀，未改动注册字段内容（已验证）。

### 3.5 小结

| 注册块 | 两文件逐字节关系 | 证据 |
|---|---|---|
| website | 相同（哈希一致） | §3.2 |
| file-service | 相同（哈希一致） | §3.3 |
| ai-center | 当前文件 = `.orig` 块加 `# ` 前缀；字段未变 | §3.4 |

---

## 四、清理前基线哈希搜寻

### 4.1 台账 `MANIFEST.csv`（38 条数据记录 + 1 表头，共 39 行）

文件：`/home/user/p5-cleanup-archive/MANIFEST.csv`；表头：`original_path,size,sha256,backup_path,reason,cleanup_action,timestamp`。

- 命中 `pc_service` / `runtime` 的记录仅第 38 行：

```text
38:runtime/pc_service.py,14627,249c129987d01006e6604130d6966d5f35d4befa235b9ab6560baaf2e079175d,
    /home/user/p5-cleanup-archive/runtime/pc_service.py.orig,
    控制器通用框架保留；注释隔离 ai-center 注册项；website/file-service 原样保留；orig 为改动前完整副本,
    commented,20261225-092012
```

核对结论：

| 比对对象 | size | sha256 | 与台账第 38 行是否一致 |
|---|---|---|---|
| 当前文件 `pc_service.py` | 14627 | `249c1299…79175d` | **一致** |
| 归档副本 `.orig` | 14325 | `d91de72d…c635e` | **不一致**（台账未记录此哈希） |

- 台账全文检索 `d91de72d`、`14325`：**无命中**；检索 `249c1299`、`14627`：仅第 38 行。
- 判断：台账 `size/sha256` 字段记录的是**改动后（当前已注释）版本**；`backup_path` 虽指向 `.orig`，但哈希字段未对 `.orig` 做指纹留存。台账文字 “orig 为改动前完整副本” 属于描述性结论，台账自身不构成 `.orig` 的密码学基线。
- 其余 33 条 `deleted`（apps/ai-center 源码）与 3 条 `moved`（Token、日志）记录与本任务无关；其哈希在 §4.5 仅作旁证交叉。

### 4.2 Git 裸克隆（`/home/user/.doubao/agent_mode/workspace/p5verify-scratch/gpt.git`，只读 `--git-dir`）

- 提交数：11；最新提交 `98cb7d4 Add P5 phase 1 final report, A-D inventories/cleanup docs, and CSV`。
- `git rev-list --all --objects | grep -i pc_service`：**无命中**（grep 退出码 1）。
- 全部历史路径检索 `runtime`：**无命中**；HEAD 树仅含报告文档、清单、压缩包等，无 `runtime/` 目录。
- Blob 内容哈希扫描：唯一 blob 数 **51**；逐个 `git cat-file blob` 取内容算 SHA-256，与 `d91de72d…c635e`、`249c1299…79175d` 比对：**无 blob 匹配任一目标哈希**。
- 结论：Git 历史不提供 `pc_service.py` 的清理前基线（已验证缺失）。

### 4.3 本地文件系统只读搜索

命令：`find /home/user -name 'pc_service.py*' 2>/dev/null`；另查 `/tmp`、`/var/tmp`。

```text
/home/user/p5-cleanup-archive/runtime/pc_service.py.orig   14325  d91de72d…c635e
/home/user/personal-cloud/runtime/pc_service.py           14627  249c1299…79175d
```

- `/tmp`、`/var/tmp`：无 `pc_service*` 副本。
- 归档 `runtime/` 目录：仅 `.orig` 一个文件，无 `.bak`、`~`、其他 `.py`。
- `runtime/__pycache__/pc_service.cpython-312.pyc`：20930 字节，SHA-256 `77d5ba34c3846e602de96a83d2c0589bb856d5a15c80e76edb9ba2ebc5ce949f`；pyc 头部 flags=0（时间戳校验型，非哈希型），**不内嵌源码 SHA-256**。
  - 局限：`.pyc` 是编译产物，字节码与源码非一一可逆对应；其存在只能说明当前文件曾被解释器加载，**不能作为清理前源码基线**。mtime 09:22 晚于两个源文件，属清理后产物。

### 4.4 清理前基线清单（关键证据）

文件：`/home/user/.doubao/agent_mode/workspace/p4c-stage2-baseline/formal-files-hashes.txt`（94 行；mtime 2026-12-24 20:52:57 +0800；仅记录 `sha256  relative/path`，不含字节数）。

第 88 行：

```text
88: d91de72d0203745244e9ebd862b5bd646b29c6e4ebee31ae939603a3ac7c635e  runtime/pc_service.py
```

核对：

- 该行哈希 == `.orig` 实测哈希 `d91de72d…c635e`（逐位一致，已验证）。
- 该行路径 `runtime/pc_service.py` 与台账第 38 行 `original_path` 一致。
- 基线阶段定位：P4-C Stage2 前置验证 / 规格定稿（`reports/P4-C-stage2-preflight-final-spec.md` 第 77 行指明基线快照目录 `p4c-stage2-baseline/`；该报告 §边界声明：本轮未修改 P1–P4-B 业务源码）；综合报告 `p5-phase1/D-mcp-network-security.md` A14 行将该目录列为 “Stage2 基线 / 基线快照 / 已验证”。
- 时间次序：基线采集 2026-12-24 20:52 → P5 清理 2026-12-25 09:04（当前文件 mtime）/ 09:20（`.orig` mtime）。基线早于清理，可作为清理前基线。
- 旁证交叉：同一清单中 `apps/ai-center/app/config.py` 哈希 `831717d3…` 与 MANIFEST.csv 第 2 行 deleted 记录一致，说明清单口径与台账源码元数据同源、可信。
- 基线清单未记录当前版本哈希 `249c1299…`（检索 absent），与“基线采集于清理前、ai-center 尚为活动态”一致。

### 4.5 报告文本检索（哈希 / 关键字 / 字节数）

检索范围：`/home/user/personal-cloud/reports/` 全部 P5、P4-B、P4-C 报告。

| 检索字样 | 命中位置与结论 |
|---|---|
| `d91de72d` | 报告与台账正文**无命中**；仅 §4.4 工作区基线清单第 88 行记录该哈希。 |
| `249c1299` | `p5-phase1/A-file-manifest.json` 第 40–41 行（size 14627 + 该哈希，角色描述：ai-center 注册项已被注释）；`p5-phase1/C-ai-center-cleanup.md`、`P5-phase1-final-report.md` 以“改动前副本 `249c129987d01006…`”字样出现（见下）。 |
| `pc_service.py.orig` | C 报告第 16、162、218、228 行；综合报告第 164、190、200、209 行；均为路径引用或可恢复性描述。 |
| `14325` | 报告正文**无命中**（基线清单不含字节数字段）。 |
| `14627` | 综合报告第 164 行（“14,627B；ai-center Service 块，端口 18085”）；A-file-manifest.json 第 40 行。 |

关键报告原文与行号：

- `C-ai-center-cleanup.md` 第 16 行：“控制器改动前副本 `pc_service.py.orig`｜**完整可恢复**｜由当前注释版反推重建，`py_compile` 通过，解析出 website / file-service / ai-center 三个活动注册项”。
- `C-ai-center-cleanup.md` 第 162 行：备份位置 `…/runtime/pc_service.py.orig`（改动前完整副本，编译校验通过）；可恢复性 “用 `.orig` 可整文件回滚；或取消注释恢复条目”。
- `P5-phase1-final-report.md` 第 164 行：“控制器注册条目｜`runtime/pc_service.py`（14,627B；ai-center Service 块，端口 18085）｜…｜改动前副本 `249c129987d01006…`｜`…/pc_service.py.orig`（改动前完整副本；`py_compile` 通过；解析出 website/file-service/ai-center 三个活动注册项）”。
- `P5-phase1-final-report.md` 第 190 行：“控制器改动前副本 `pc_service.py.orig`｜完整可恢复｜由当前注释版反推重建；`py_compile` 通过；…｜已验证”。
- P4-B 报告（`P4-B-implementation-report.md` 第 107–110 行；`P4-B-acceptance-report.md` 第 137–142 行）记录：P4-B 阶段唯一修改的既有源码即 `runtime/pc_service.py`，保留 website/file-service、新增 ai-center（18085）；报告未留存该阶段控制器源码哈希。

口径冲突记录（不替代哈希判定）：

1. 台账与综合报告把 `249c1299…`（改动后版本）标为“改动前副本”，字段口径与文件实际状态不符。
2. C 报告 / B.3.1 称 `.orig` “反推重建”，但密码学基线 §4.4 证明其内容等于清理前文件；“重建”过程描述无独立过程日志佐证，且与哈希结果并存。本次判定以哈希基线为准。

---

## 五、注册项变化与台账一致性

### 5.1 `.orig` 中 ai-center 注册项状态（活动态，字段完整）

`.orig` 第 87–98 行（活动、未注释），`Service` 数据类字段定义见第 34–43 行（`service_id / display_name / app_module / work_dir / host / port / pid_file / snapshot_file / stdout_log / stderr_log`）：

| 字段 | `.orig` 值（行号） |
|---|---|
| service_id | `"ai-center"`（88） |
| display_name | `"Personal Cloud AI Center Metadata Service"`（89） |
| app_module | `"app.main:app"`（90） |
| work_dir | `PC_BASE / "apps" / "ai-center"`（91） |
| host | `"127.0.0.1"`（92） |
| port | `18085`（93） |
| pid_file | `PID_DIR / "ai-center.pid"`（94） |
| snapshot_file | `PID_DIR / "ai-center.snapshot.json"`（95） |
| stdout_log | `LOG_DIR / "ai-center.stdout.log"`（96） |
| stderr_log | `LOG_DIR / "ai-center.stderr.log"`（97） |

字段无缺失、无空值；注册项在 `.orig` 中处于活动状态（已验证）。

### 5.2 当前文件中 ai-center 注册项状态

当前文件第 90–101 行整段以 `# ` 注释；第 87–89 行为 P5 清理说明注释。活动注册仅剩 `website`、`file-service`（与 C 报告 §6.2 “活动注册仅 website、file-service；ai-center 条目为注释行”一致）。

### 5.3 与台账 `commented` 动作一致性

- 台账第 38 行 `cleanup_action=commented`；实际变更 = 整段注释化 + 3 行清理标记注释，与动作类别一致。
- website / file-service 块未被改动（§3.2、§3.3 哈希一致），与台账 reason “website/file-service 原样保留”一致。
- 不一致点仅限台账 `size/sha256` 字段填写了改动后版本指纹（§4.1）；动作描述与实际 diff 相符。

---

## 六、三分类判定与证据分级

分类定义（按任务要求）：

- **原始副本**：哈希与清理前基线一致。
- **重建副本**：依据当前文件或其他材料重建得到，无清理前原始基线匹配。
- **未验证副本**：无可信原始基线，无法判断是否等同原始文件。

### 6.1 逐项判定

| 类别 | 是否成立 | 依据 |
|---|---|---|
| 原始副本 | **成立** | `.orig` SHA-256 `d91de72d…c635e` 与清理前基线清单 `formal-files-hashes.txt:88` 逐位一致；基线采集于 P5 清理之前（§4.4）。 |
| 重建副本 | **不成立（作为最终分类）** | 存在可匹配的清理前基线；报告中“反推重建”仅为过程性说法，不改变密码学分类。需说明：若剔除该基线清单，仅凭当前文件反推的版本将落入重建类别；本次不采用该假设性分类。 |
| 未验证副本 | **不成立** | 基线哈希已提供，原件同一性可被密码学验证，不属于未验证。 |

### 6.2 证据分级（内容关系证据 vs 密码学基线证据，分开陈述）

| 证据层 | 结论 | 状态 |
|---|---|---|
| 两文件内容关系（diff、块哈希、注释剥离比对） | `.orig` 与当前文件仅差 ai-center 块注释化 + 3 行说明注释；website/file-service 逐字节相同 | 已验证 |
| 密码学基线（`.orig` vs 清理前基线） | 哈希匹配 `formal-files-hashes.txt:88` | 已验证（单一基线来源；无 Git 版本历史、无第二独立备份交叉印证） |
| 台账指纹 | 台账未留存 `.orig` 哈希；其哈希字段对应改动后版本 | 已验证（台账口径缺陷，不削弱基线清单结论） |
| 版本控制兜底 | Git 历史无该源码、无匹配 blob | 已验证缺失 |

### 6.3 证据强度限制

- 基线清单是唯一的清理前密码学来源；未见第二份独立离线备份、镜像或厂商快照与之交叉印证。
- 清单本身只存哈希、不存字节数与文件副本；若清单行被污染，本次无第二来源可复核。综合判断：**原件同一性已验证，但冗余度偏弱**。

---

## 七、缺口与后续建议（仅建议，本轮不执行）

### 7.1 把 `.orig` 进一步加固为“多源已验证副本”尚缺什么

1. 第二独立清理前快照（另一目录 / 离线介质 / 受控备份），并留存其字节数 + SHA-256；当前仅有工作区基线清单一份哈希指纹。
2. 将 `runtime/pc_service.py` 纳入 Git 版本控制（当前项目目录非 Git 仓库；裸克隆历史不含该源码），使每次改动可追溯到提交号。
3. 台账 `MANIFEST.csv` 建议区分“改动前基线指纹”与“改动后现状指纹”两列；当前 commented 行仅记录改动后哈希，无法从台账自身恢复 `.orig` 指纹。
4. 留存基线采集命令、采集时间戳与采集时服务状态（进程 / 端口 / PID 快照），便于日后审计基线可信度。

### 7.2 未来回滚的授权与校验步骤（建议性，未执行）

> 以下仅为步骤建议；本轮未启动、未停止任何服务，未覆盖任何文件。

1. **授权先行**：回滚属独立授权动作；先取得明确书面 / 会话授权，确认回滚范围（整文件覆盖 vs 仅取消 ai-center 注释）。
2. **现状备份**：回滚前先对当前 `pc_service.py` 计算 SHA-256 并留存（当前值 `249c1299…79175d`），记录字节数与 mtime。
3. **目标副本校验**：对拟使用的 `.orig` 复算 SHA-256，核对是否仍为 `d91de72d…c635e`、字节数 14325；若不一致则停止，不得以旧副本覆盖。
4. **语法与依赖校验**：以 AST 解析（或授权后 `py_compile`）校验恢复文件；确认 `apps/ai-center` 源码、依赖、Token、数据库状态满足 ai-center 启动前提（参考 C 报告 §8、综合报告 B.4）。
5. **服务状态核对**：先检查 18085 端口、PID 文件、身份快照与相关进程，避免误杀复用 PID；确认当前 website / file-service 不受影响。
6. **回滚后复核**：重新计算恢复后文件哈希，核对活动注册项与配置；留存回滚操作日志（操作者、时间、前后哈希、服务状态）。
7. **注释路径偏差**：当前第 89 行注释指向 `/tmp/p5-cleanup-archive/...`，实际持久路径为 `/home/user/p5-cleanup-archive/...`；未来修订注释须另行授权，本轮未改动。

---

## 八、未验证项

1. **基线清单本身的完整性与未被篡改状态（部分验证）**：本次核对了清单内 ai-center 源码哈希与台账记录一致，但未对清单文件做独立签名 / 时间戳校验；清单为唯一指纹来源。
2. **`.orig` 的复制过程无日志（未验证）**：报告称“反推重建”，但无复制命令、复制时间或中间副本记录；内容同一性由哈希基线保证，复制过程本身不可审计。
3. **清理前（P5 之前）`pc_service.py` 是否存在更早版本改动（未验证）**：基线清单只覆盖 2026-12-24 20:52 时点；P4-B 实施前后、P1–P3 阶段的控制器版本未留存哈希，本次不追溯更早历史。
4. **`.pyc` 与源码对应关系（未验证，且不作基线）**：flags=0 时间戳型 pyc，未内嵌源码哈希；无法用其反推清理前源码。
5. **第 89 行注释路径与实际归档路径的偏差成因（未验证，未修改）**：注释写 `/tmp/p5-cleanup-archive/...`，持久归档在 `/home/user/p5-cleanup-archive/...`；偏差源于首轮 `/tmp` 临时层丢失后重建，具体改写责任人与时间不在本轮证据范围内。
6. **台账哈希字段填写口径的修正责任与记录（未验证）**：本次仅记录“台账记录改动后版本指纹”这一事实，不追溯填写过程。
7. **第二独立备份 / 离线镜像（不具备实施条件）**：本轮环境内不存在其他副本；如需多源交叉印证，须在后续授权阶段接入外部备份介质。

---

## 附：本轮执行命令清单（只读）

```text
ls -l / stat / sha256sum                 # 两文件基本信息与哈希复算
diff -u <orig> <current>                 # 完整差异与 hunk 计数
sed -n ... | sha256sum                    # website/file-service/ai-center 块哈希（不落盘）
python3 -c "import ast,sys; ast.parse(...)"   # AST 语法解析（未写 __pycache__）
grep / wc -l <MANIFEST.csv>                # 台账记录与哈希检索
git --git-dir=<gpt.git> rev-list --all --objects / cat-file blob | sha256sum
find /home/user /tmp /var/tmp -name 'pc_service*'
grep -rnE 'd91de72d|249c1299|pc_service\.py\.orig|14325|14627' <reports/>
```

边界遵守声明：本轮未修改 `pc_service.py`、未修改归档路径注释、未启停服务、未恢复或覆盖文件、未输出任何密钥凭证；证据不足项均标注为未验证，未凭文件名 `.orig` 推断原件身份。
