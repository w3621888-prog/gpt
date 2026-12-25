# Personal Cloud MVP1.3 Phase 0B-B 独立恢复测试报告

- 报告路径: `/home/user/personal-cloud/reports/MVP1.3-phase0b-restore-report.md`
- 备份目录（只读）: `/home/user/personal-cloud/backups/phase0a-20261225-190804`
- 恢复根目录（唯一写入目标）: `/home/user/personal-cloud/phase0b-test/01-restore`
- 证据目录: `/home/user/personal-cloud/phase0b-test/evidence/restore`
- 测试脚本: `/home/user/personal-cloud/phase0b-test/scripts/restore-phase0b.py`
- 恢复脚本证据时间范围（Asia/Shanghai）: 2026-12-25T19:30:18+0800 至 2026-12-25T19:31:23+0800（`command-log.json` 落盘时间）
- 报告文件落盘时间（Asia/Shanghai）: 2026-12-25T19:33:49+0800
- 时间戳说明: `restore-run-result.json` 内 `started_at`/`ended_at` 均自报为 2026-12-25T19:30:18+0800，但该文件与 `database-sidecar-restore.json` 的文件系统 mtime 为 19:30:43，`command-log.json` mtime 为 19:31:23；本报告以文件系统时间和命令日志作为实际落盘顺序证据。该时间字段差异不影响恢复副本哈希、SQLite 检查或正式路径未受影响的结论。
- 时区: Asia/Shanghai (UTC+08:00)

> 保密说明: 本报告不含明文 Token、密码、密钥；所有凭据相关字段均未读取或记录。

## 0. 测试范围与强制限制遵守情况

| 限制项 | 执行情况 | 证据 |
|---|---|---|
| 只能恢复到 `01-restore` 下，不得恢复到 `data` 或正式业务路径 | 已遵守：所有恢复副本位于 `01-restore/databases` 与 `01-restore/filesystem` | `restore-run-result.json` → `steps.databases / steps.archives` |
| 不得修改/覆盖/删除正式备份；不得用 SQLite 打开正式数据库 | 已遵守：正式数据库仅执行 `stat` 与字节级 `sha256sum`；SQLite 连接仅指向 `01-restore` 副本 | `formal-paths-pre-restore.json`、`formal-paths-post-restore.json`、`backup-metadata.json` |
| 不得修改正式数据库、源码、平台/系统配置；不得 sudo；不得安装软件 | 已遵守：无 sudo 调用，无包安装，未触碰 `apps/`、`config/`、`data/` 内容 | `command-log.json` |
| 不执行真实安装/构建/启动脚本；不启动服务；不使用 pkill/killall | 已遵守：无进程启动、无端口操作、无进程终止命令 | `command-log.json` |
| 报告不得包含明文 Token/密码/密钥 | 已遵守：未读取任何凭据文件，报告无密钥字段 | — |

## A. 备份真实性与清单核对

### A.1 MANIFEST.json 解析结果

- schema_version: `phase0a-1.0`
- backup_started_at: `2026-12-25T19:08:04+08:00`
- backup_completed_at: `2026-12-25T19:08:05+08:00`
- project_root: `/home/user/personal-cloud`
- 数据库条目数: 2; 文件归档条目数: 2
- MANIFEST 记录 `overall_status`: **`PARTIAL`**（本次为独立复核，未照抄该结论）
- MANIFEST `verification_summary`: `{"database_checks_passed": true, "archive_checks_passed": true, "original_business_content_unchanged": true, "strict_original_metadata_unchanged": false, "source_sqlite_sidecar_mtime_changed": true, "sha256sums_external_check": {"passed": true, "returncode": 0, "evidence": "/home/user/personal-cloud/backups/phase0a-20261225-190804/inventory/sha256sum-final-verification.json"}}`

### A.2 SHA256SUMS 校验

- 清单条目数: 26；匹配: 26；不一致: 0
- 校验命令（脚本内逐文件字节哈希比对，等价于 `sha256sum -c SHA256SUMS`）；退出码: 0
- 证据: `sha256sums-verification.json`

全部 26 条备份文件哈希与 `SHA256SUMS` 记录一致，**无哈希不一致**。

### A.3 备份文件大小 / 权限 / 属主 / mtime / 哈希

| 对象 | 大小(bytes) | 权限 | uid/gid | mtime | 备份 SHA256（前 16 位） |
|---|---:|---|---|---|---|
- `file_service.db` | 32768 | 0o600 | 1234/1234 | 2026-12-25T19:08:05+0800 | `6d5acbc7eb3f735b`
  - sidecar `file_service.db-wal` | 0 | 0o600 | 1234/1234 | 2026-12-25T19:08:05+0800 | `e3b0c44298fc1c14`
  - sidecar `file_service.db-shm` | 32768 | 0o600 | 1234/1234 | 2026-12-25T19:10:50+0800 | `fd4c9fda9cd3f9ae`
- `ai_center.db` | 159744 | 0o600 | 1234/1234 | 2026-12-25T19:08:05+0800 | `40dd53cf54db1e5b`
  - sidecar `ai_center.db-wal` | 0 | 0o600 | 1234/1234 | 2026-12-25T19:08:05+0800 | `e3b0c44298fc1c14`
  - sidecar `ai_center.db-shm` | 32768 | 0o600 | 1234/1234 | 2026-12-25T19:10:50+0800 | `fd4c9fda9cd3f9ae`
- 归档 `uploads-files` | 10240 | 0o600 | 1234/1234 | 2026-12-25T19:08:05+0800 | `0285553cc9b48f6f`
- 归档 `documents` | 10240 | 0o600 | 1234/1234 | 2026-12-25T19:08:05+0800 | `98266bf4eeb493fb`

- 证据: `backup-metadata.json`、`database-sidecar-restore.json`

## B. 数据库恢复（仅针对 `01-restore` 副本）

### B.1 恢复方式

- 主库与同目录 `-wal` / `-shm` 侧车文件按备份原样字节复制到 `01-restore/databases/`（`shutil.copy2` 保留权限与 mtime）。
- SQLite 连接 URI 仅指向恢复副本；执行 `PRAGMA query_only=ON`；未在备份目录执行任何 SQLite 写操作。
- 恢复前先记录主库字节哈希（pre-open）；SQLite 打开并完成检查后再记录一次（post-open），以区分“备份主文件字节哈希”与“打开/检查后的文件哈希”。

### B.2 file_service.db — 状态: **PASS**

**恢复副本元数据**

- 目标: `/home/user/personal-cloud/phase0b-test/01-restore/databases/file_service.db`
- 大小: 32768 bytes；权限: 0o600；uid/gid: 1234/1234；inode: 650207196204153625；mtime: 2026-12-25T19:08:05+0800
- 恢复副本 pre-open SHA256: `6d5acbc7eb3f735baac3c2b6c08eb77c2b328583eafc645318488323a16c6ff6`
- 恢复副本 post-open SHA256: `6d5acbc7eb3f735baac3c2b6c08eb77c2b328583eafc645318488323a16c6ff6`；打开后哈希变化: **False**

**SQLite 检查（副本）**

| 检查项 | 结果 |
|---|---|
| 能否打开 | True |
| `sqlite_version()` | `3.49.1` |
| `journal_mode` | `wal` |
| `PRAGMA integrity_check` | `['ok']` |
| `PRAGMA foreign_key_check` 违规数 | 0 |
| 用户表数量（不含内部 `sqlite_sequence`） | 4 |
| 各表记录数 | `{"audit_logs": 18, "files": 0, "folders": 0, "schema_version": 1}` |

**与 MANIFEST 逐项比对**

| 比对项 | MANIFEST | 恢复副本 | 一致 |
|---|---|---|---|
| 备份大小 | 32768 | 32768 | True |
| 备份 SHA256 | `6d5acbc7eb3f735b…` | `6d5acbc7eb3f735b…`（备份文件实测） | True |
| 恢复副本与备份主文件字节一致 | — | pre-open match = True | True |
| sqlite_version | `3.49.1` | `3.49.1` | True |
| 表数量 | 4 | 4 | True |
| 记录数 | `{"audit_logs": 18, "files": 0, "folders": 0, "schema_version": 1}` | `{"audit_logs": 18, "files": 0, "folders": 0, "schema_version": 1}` | True |
| journal_mode（备份记录 `source_journal_mode`） | `wal` | `wal` | 观察一致 |

**WAL 侧车文件恢复情况**

| 侧车 | 备份大小 | 恢复存在 | 字节一致 | 备份 SHA256（前 16） |
|---|---:|---|---|---|
| `file_service.db-wal` | 0 | True | True | `e3b0c44298fc1c14` |
| `file_service.db-shm` | 32768 | True | True | `fd4c9fda9cd3f9ae` |

**哈希说明**

- 备份主文件字节哈希（MANIFEST `backup_sha256`）与本次实测备份文件哈希一致；恢复副本在 SQLite 打开前字节即与备份一致。
- 本次副本以只读方式打开，主库文件在打开/检查前后哈希未发生变化；`-shm`/`-wal` 侧车另行列明。空 WAL（0 字节，哈希为空串 SHA256 `e3b0c442…`）表示备份时刻无未提交 WAL 帧。

### B.2 ai_center.db — 状态: **PASS**

**恢复副本元数据**

- 目标: `/home/user/personal-cloud/phase0b-test/01-restore/databases/ai_center.db`
- 大小: 159744 bytes；权限: 0o600；uid/gid: 1234/1234；inode: 650207196204153628；mtime: 2026-12-25T19:08:05+0800
- 恢复副本 pre-open SHA256: `40dd53cf54db1e5b68620fcc366677716f14a6927f05e91f7dd8629a454a4fef`
- 恢复副本 post-open SHA256: `40dd53cf54db1e5b68620fcc366677716f14a6927f05e91f7dd8629a454a4fef`；打开后哈希变化: **False**

**SQLite 检查（副本）**

| 检查项 | 结果 |
|---|---|
| 能否打开 | True |
| `sqlite_version()` | `3.49.1` |
| `journal_mode` | `wal` |
| `PRAGMA integrity_check` | `['ok']` |
| `PRAGMA foreign_key_check` 违规数 | 0 |
| 用户表数量（不含内部 `sqlite_sequence`） | 8 |
| 各表记录数 | `{"agent_permissions": 0, "agent_runs": 0, "agents": 0, "audit_logs": 0, "models": 0, "providers": 0, "run_steps": 0, "schema_version": 1}` |

**与 MANIFEST 逐项比对**

| 比对项 | MANIFEST | 恢复副本 | 一致 |
|---|---|---|---|
| 备份大小 | 159744 | 159744 | True |
| 备份 SHA256 | `40dd53cf54db1e5b…` | `40dd53cf54db1e5b…`（备份文件实测） | True |
| 恢复副本与备份主文件字节一致 | — | pre-open match = True | True |
| sqlite_version | `3.49.1` | `3.49.1` | True |
| 表数量 | 8 | 8 | True |
| 记录数 | `{"agent_permissions": 0, "agent_runs": 0, "agents": 0, "audit_logs": 0, "models": 0, "providers": 0, "run_steps": 0, "schema_version": 1}` | `{"agent_permissions": 0, "agent_runs": 0, "agents": 0, "audit_logs": 0, "models": 0, "providers": 0, "run_steps": 0, "schema_version": 1}` | True |
| journal_mode（备份记录 `source_journal_mode`） | `wal` | `wal` | 观察一致 |

**WAL 侧车文件恢复情况**

| 侧车 | 备份大小 | 恢复存在 | 字节一致 | 备份 SHA256（前 16） |
|---|---:|---|---|---|
| `ai_center.db-wal` | 0 | True | True | `e3b0c44298fc1c14` |
| `ai_center.db-shm` | 32768 | True | True | `fd4c9fda9cd3f9ae` |

**哈希说明**

- 备份主文件字节哈希（MANIFEST `backup_sha256`）与本次实测备份文件哈希一致；恢复副本在 SQLite 打开前字节即与备份一致。
- 本次副本以只读方式打开，主库文件在打开/检查前后哈希未发生变化；`-shm`/`-wal` 侧车另行列明。空 WAL（0 字节，哈希为空串 SHA256 `e3b0c442…`）表示备份时刻无未提交 WAL 帧。

### B.3 数据库恢复小结

| 数据库 | 打开 | integrity | FK 违规 | 表数一致 | 记录数一致 | 备份哈希一致 | 判定 |
|---|---|---|---:|---|---|---|---|
| `file_service.db` | True | True | 0 | True | True | True | **PASS** |
| `ai_center.db` | True | True | 0 | True | True | True | **PASS** |

- 证据: `database-restore-results.json`、`database-sidecar-restore.json`、`restore-run-result.json`

## C. 文件归档恢复

### C.1 安全提取逻辑

- 提取前预扫描全部 tar 成员：拒绝绝对路径、`..` 路径穿越、符号链接、硬链接、设备文件、FIFO 及其他非普通文件/目录成员；不跟随符号链接。
- 解析目标绝对路径并校验其必须落在目标根目录之内；目标目录若非空则停止，不覆盖已有文件。
- 保留原始相对目录结构、权限、属主与 mtime；普通文件按字节记录 SHA256。
- Python 3.12 `tarfile` 使用 `filter="data"`（受支持时），拒绝危险成员。

### C.2 uploads-files — 状态: **PASS**

- 提取目标: `/home/user/personal-cloud/phase0b-test/01-restore/filesystem/uploads-files`
- 归档备份 SHA256: `0285553cc9b48f6f0cf1f26e3a43f0ff87ed68d8bea72664d22dbfe75735e6cf`（与 MANIFEST 一致: True）

**提取前后统计**

| 指标 | MANIFEST | 恢复后实测 | 一致 |
|---|---:|---:|---|
| 成员总数 | 3 | 3 | True |
| 普通文件成员 | 0 | 0 | True |
| 目录成员 | 3 | 3 | True |
| 成员路径集合 | 3 | 3 | True |
| 恢复后磁盘目录数（含归档顶层前缀目录） | — | 5 | 说明见 C.4 |
| 恢复后普通文件总字节 | 0 | 0 | — |
| 符号链接成员 | 0 | 0 | — |

**归档成员与清单元数据核对**

| 归档成员 | 类型 | 模式 | uid/gid | mtime 一致 | 清单命中 |
|---|---|---|---|---|---|
| `data/uploads/files` | directory | 0o700 | 1234/1234 | True | True |
| `data/uploads/files/2026-12` | directory | 0o700 | 1234/1234 | True | True |
| `data/uploads/files/tmp` | directory | 0o700 | 1234/1234 | True | True |

### C.2 documents — 状态: **PASS**

- 提取目标: `/home/user/personal-cloud/phase0b-test/01-restore/filesystem/documents`
- 归档备份 SHA256: `98266bf4eeb493fb7015b35caee48378b4e1264e3ef0f6c6365ac9d9f1c37687`（与 MANIFEST 一致: True）

**提取前后统计**

| 指标 | MANIFEST | 恢复后实测 | 一致 |
|---|---:|---:|---|
| 成员总数 | 1 | 1 | True |
| 普通文件成员 | 0 | 0 | True |
| 目录成员 | 1 | 1 | True |
| 成员路径集合 | 1 | 1 | True |
| 恢复后磁盘目录数（含归档顶层前缀目录） | — | 2 | 说明见 C.4 |
| 恢复后普通文件总字节 | 0 | 0 | — |
| 符号链接成员 | 0 | 0 | — |

**归档成员与清单元数据核对**

| 归档成员 | 类型 | 模式 | uid/gid | mtime 一致 | 清单命中 |
|---|---|---|---|---|---|
| `data/documents` | directory | 0o755 | 1234/1234 | True | True |

### C.3 空归档内容声明（重要）

- `uploads-files.tar`: 归档内**无普通文件**（0 个 regular file，0 字节），仅含 3 个目录成员。
- `documents.tar`: 归档内**无普通文件**（0 个 regular file，0 字节），仅含 1 个目录成员。

**结论：这两个归档只能验证目录结构与元数据的恢复，不能声称用户文件内容已恢复。** 当前备份时刻源目录 `data/uploads/files`、`data/documents` 本身即无普通文件（见 `filesystem-inventory.json` → `pre_backup`：`regular_file_count=0`、`regular_file_total_bytes=0`），因此“空”是源数据现状的如实反映，并非归档损坏或提取丢文件。

### C.4 目录数量口径说明

- tar 成员中的目录（3 / 1）对应业务子目录；解压到目标根后，磁盘上还会生成归档顶层前缀目录 `data` 及其中间层级（如 `data/uploads`），故磁盘目录数为 5 / 2，与成员目录数 3 / 1 的差异属于前缀目录展开，不影响成员级路径与元数据核对结果。

- 证据: `archive-restore-results.json`、`restore-run-result.json`（`steps.archives`）、`inventory/filesystem-inventory.json`

## D. 正式业务影响证明（恢复前 / 恢复后）

仅对正式数据库、正式归档与正式源目录执行 `stat`（大小、mtime、inode、权限）与只读字节哈希；未用 SQLite 打开正式库，未启动/重启服务，未修改端口。

| 正式路径 | mtime 一致 | 哈希一致 | 判定 |
|---|---|---|---|
| `$PROJECT/data/sqlite/file_service.db` | True | True | 未受影响 |
| `$PROJECT/data/sqlite/file_service.db-wal` | True | True | 未受影响 |
| `$PROJECT/data/sqlite/file_service.db-shm` | True | True | 未受影响 |
| `$PROJECT/data/sqlite/ai_center.db` | True | True | 未受影响 |
| `$PROJECT/data/sqlite/ai_center.db-wal` | True | True | 未受影响 |
| `$PROJECT/data/sqlite/ai_center.db-shm` | True | True | 未受影响 |
| `$PROJECT/data/uploads/files` | True | True | 未受影响 |
| `$PROJECT/data/documents` | True | True | 未受影响 |
| `$PROJECT/backups/phase0a-20261225-190804/databases/file_service.db` | True | True | 未受影响 |
| `$PROJECT/backups/phase0a-20261225-190804/databases/ai_center.db` | True | True | 未受影响 |
| `$PROJECT/backups/phase0a-20261225-190804/files/uploads-files.tar` | True | True | 未受影响 |
| `$PROJECT/backups/phase0a-20261225-190804/files/documents.tar` | True | True | 未受影响 |

- 证据: `formal-paths-pre-restore.json`、`formal-paths-post-restore.json`、`formal-paths-diff.json`
- 12 个受监控正式路径在恢复前后大小、mtime_ns、inode、权限、（普通文件）哈希全部一致。

## E. 结论与分级判定

### E.1 分项判定

| 验证域 | 判定 | 依据 |
|---|---|---|
| 数据库恢复 — `file_service.db` | **PASS** | 打开成功、integrity `ok`、FK 0 违规、表数/记录数/版本/大小/哈希与 MANIFEST 一致；侧车字节一致 |
| 数据库恢复 — `ai_center.db` | **PASS** | 同上：8 表、记录数一致、integrity `ok`、FK 0 违规、备份哈希一致 |
| 文件归档恢复 — `uploads-files.tar` | **PASS**（仅目录结构/元数据层面） | 3 目录成员路径、权限、属主、mtime 与清单一致；归档哈希一致；无异常成员；归档内 0 普通文件 |
| 文件归档恢复 — `documents.tar` | **PASS**（仅目录结构/元数据层面） | 1 目录成员路径、权限、属主、mtime 与清单一致；归档哈希一致；无异常成员；归档内 0 普通文件 |
| 内容一致性 — 数据库 | **PASS** | 表结构、记录数、主库字节哈希与备份一致 |
| 内容一致性 — 用户文件内容 | **NOT TESTED（无源文件可比对）** | 归档内无普通文件；无法对用户文件内容做字节级恢复验证（非失败，是备份时刻源目录为空） |
| 不可恢复文件 | **无** | 无缺失成员、无解压失败、无被拒危险成员 |
| 权限 / 元数据差异 | **无内容级差异** | 目录模式、uid/gid、mtime 与清单一致；目录条目在 tar 内记录大小为 0 属 tar 惯例，不构成内容差异（与 Phase 0A 报告 `corrections` 一致） |
| 正式数据是否受影响 | **PASS（未受影响）** | 12 个正式路径 pre/post 元数据与哈希全部一致；无写入正式路径 |

### E.2 最终恢复演练总判定

**总判定: `PARTIAL`**

理由:
- 两个数据库均可独立恢复并通过完整性、外键、结构与记录数核对（DB 域 PASS）。
- 两个归档的目录结构与元数据可恢复、归档哈希校验通过，但归档内不含任何普通用户文件；用户文件内容恢复能力在本次备份上**无可验证对象**，按规则不计为“文件内容完整恢复”。
- 正式业务数据与备份在恢复演练过程中未被写入或修改。
- 因“文件内容恢复”一项为 NOT TESTED（无源文件），未达到“全部验证通过”的 PASS 门槛；同时不存在 FAIL / BLOCKED 的损坏项，故不判 FAIL。

### E.3 单项状态一览（供编排者回执）

| 对象 | 状态 |
|---|---|
| `file_service.db` | PASS |
| `ai_center.db` | PASS |
| `uploads-files.tar` | PASS（仅目录/元数据；0 普通文件） |
| `documents.tar` | PASS（仅目录/元数据；0 普通文件） |

- 不可恢复 / 差异项: 无缺失成员；无哈希不一致；无元数据内容级差异；唯一限制为归档内无普通用户文件可供内容恢复验证。

## F. 证据文件清单

- `/home/user/personal-cloud/phase0b-test/evidence/restore/archive-restore-results.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/backup-metadata.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/command-log.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/database-restore-results.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/database-sidecar-restore.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/formal-paths-diff.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/formal-paths-post-restore.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/formal-paths-pre-restore.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/report-data.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/restore-run-result.json`
- `/home/user/personal-cloud/phase0b-test/evidence/restore/sha256sums-verification.json`

## G. 命令与退出码摘要

- `python3 /home/user/personal-cloud/phase0b-test/scripts/restore-phase0b.py` — exit code **0**；All checks performed against restored copies; formal backup and formal data opened read-only (stat/sha256sum only; SQLite never opened on formal DBs).
- `sha256sum -c SHA256SUMS (implemented in-script; see sha256sums-verification.json)` — exit code **0**；
- `sqlite3 PRAGMA integrity_check / foreign_key_check (only on 01-restore copies)` — exit code **0**；

## H. 风险提示

- “备份可恢复” **不等于** “可开放 Agent Shell”。本次演练仅证明在隔离目录中可还原数据库与归档目录结构；Agent Shell 开放涉及运行时权限、网络、凭据、服务隔离等独立安全评审，不在本报告覆盖范围内。
- 后续若源目录产生真实用户文件，应重新执行 Phase 0A 备份并重复本次 0B-B 流程，以取得文件内容级字节哈希恢复证据。

---
报告文件落盘时间: 2026-12-25T19:33:49+0800（Asia/Shanghai）；恢复证据采集与命令日志时间范围见文首。