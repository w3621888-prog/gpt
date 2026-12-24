# P4-C-2C 数据库 v2 隔离迁移演练验收报告

> 项目：Personal Cloud（P4-C 阶段 2）　任务编号：P4-C-2C　演练日期：2026-12-24
> 演练性质：完全隔离的测试数据库迁移演练；正式数据库全程未被连接写入。

## 1. 验收背景

P4-C 阶段 2 需要在不触碰正式系统的前提下，验证 v1 元数据骨架向 v2 MCP 工具治理模型（Server / Tool / Version / 细粒度授权 / 审批 / 调用记录 / 调用子步骤）的迁移可行性、事务边界、故障可恢复性、备份恢复路径与回滚边界。本演练对应任务书 C1–C7 七项交付，权威设计依据为：

- `reports/P4-C-architecture-design.md` §8.1–§8.4（实体、表设计、约束与衔接）
- `reports/P4-C-supplemental-review.md` §6（单向 FK、无循环依赖、历史表不级联删除、审批先导方向）
- `reports/P4-C-stage2-preflight-final-spec.md` §9–§11（表组、状态机、事务边界、审批/审计状态）

权威关系方向（supplemental-review §6.2.1）：`approval_requests`（1）───<（0..1）`tool_call_records`；`tool_call_records.approval_id` 为单向 FK；`approval_requests.call_id` 仅为普通元数据列，**不设反向外键**。

## 2. 实验环境

| 项 | 值 |
|---|---|
| Python | 3.12.11（`/opt/python3.12/bin/python3`） |
| SQLite 版本 | 3.49.1（标准库 sqlite3；本机无 sqlite3 CLI） |
| 日志模式 | wal（PRAGMA journal_mode=WAL） |
| 实验根目录 | `/tmp/p4c-stage2-acceptance/2c-database/` |
| 备份接口 | `Connection.backup()` SQLite Backup API（非主文件裸拷贝） |
| 并发前提 | MVP 单 Worker；仅有限多连接/多线程观察，不模拟多 Worker 部署 |

## 3. 隔离边界（证明未触碰正式库）

### 3.1 红线执行情况

- 正式库 `ai_center.db`、`file_service.db` 仅以 `file:<path>?mode=ro` 只读方式打开过，用于核对 v1 表结构；未复制文件、未建立写入连接。
- 全部虚构种子数据位于实验目录；未从正式库导出任何行。
- 故障注入、并发写入、备份恢复全部作用于 `databases/` 下的实验副本。
- 既有文件未删除；所有证据（库文件、备份、JSON、日志）保留在实验目录。

### 3.2 正式库基线哈希对比

| 文件 | 基线 SHA-256 | 当前 SHA-256 | 结论 |
|---|---|---|---|
| `ai_center.db` | `038a6bf1aca670f3…` | `038a6bf1aca670f3…` | 未变更 |
| `file_service.db` | `b784238d5de66008…` | `b784238d5de66008…` | 未变更 |
| `ai_center.db-wal` | `e3b0c44298fc1c14…` | `e3b0c44298fc1c14…` | 未变更 |
| `file_service.db-wal` | `e3b0c44298fc1c14…` | `e3b0c44298fc1c14…` | 未变更 |
| `ai_center.db-shm` | `fd4c9fda9cd3f9ae…` | `fd4c9fda9cd3f9ae…` | 未变更 |
| `file_service.db-shm` | `fd4c9fda9cd3f9ae…` | `fd4c9fda9cd3f9ae…` | 未变更 |

- `ai_center.db` schema_version = 1；`file_service.db` schema_version = 1，与基线一致。
- 行计数与基线元数据一致（ai_center 业务表 0 行；file_service audit_logs 18 行）。

## 4. v2 表结构与关系摘要

### 4.1 表组

| 表 | 职责 | 主键 | 关键外键方向 / 删除策略 |
|---|---|---|---|
| `mcp_servers` | Server 登记：传输、端点、风险基线、凭证引用 | `server_id` | 无上游业务 FK；下游工具 RESTRICT |
| `mcp_tools` | 工具主记录：名称、风险等级、状态 | `tool_id` | `server_id` → servers RESTRICT；`UNIQUE(server_id, tool_name)` |
| `mcp_tool_versions` | 不可变版本与 Schema 快照、`schema_hash` | `version_id` | `tool_id` → tools RESTRICT；`UNIQUE(tool_id, version_tag)` |
| `agent_tool_permissions` | Agent ↔ 版本细粒度授权（version + schema_hash 绑定） | `permission_id` | agent CASCADE；tool/version RESTRICT；`UNIQUE(agent_id, tool_id, version_id)` |
| `approval_requests` | 审批先导记录：指纹、参数快照、一次性消费标记 | `approval_id` | agent/tool/version RESTRICT；server SET NULL；**无指向调用记录的 FK**；`call_id` 普通元数据列 |
| `tool_call_records` | 调用执行主记录：上下文、授权快照、哈希、状态、计量 | `call_id` | `approval_id` → approvals SET NULL；run/step SET NULL；agent/tool RESTRICT |
| `tool_call_steps` | 调用内过程性子步骤 | `call_step_id` | `call_id` → records CASCADE（仅限过程步骤）；自引用 SET NULL |

### 4.2 关系与约束要点

- 单向 FK 消除循环：调用记录引用审批记录；审批行不反向约束调用行。
- 历史主表（审批、调用记录、审计）不物理删除、无级联删除；过程步骤可随主调用 CASCADE。
- 授权绑定 `tool_id + version_id + schema_hash`；Schema 哈希不一致时授权置 `stale`。
- 唯一约束：Server 名称唯一；工具 `(server_id, tool_name)`；版本 `(tool_id, version_tag)`；授权 `(agent_id, tool_id, version_id)`。

## 5. 迁移前检查结果（C2）

| 检查项 | 结果 |
|---|---|
| SQLite 版本 | 3.49.1 |
| 完整性检查 `integrity_check` | ok |
| 外键检查 `foreign_key_check` | 0 条违规 |
| 一致性检查 | 通过 |
| 表数量 | 15（含 schema_version） |
| 快照备份 | `pre-migration-snapshot.db`（311296 字节，SHA-256 `bab36264c9ab74c2…`） |

迁移前关键表行数：

| 表 | 行数 |
|---|---|
| `agent_permissions` | 3 |
| `agent_runs` | 3 |
| `agent_tool_permissions` | 4 |
| `agents` | 3 |
| `approval_requests` | 6 |
| `audit_logs` | 3 |
| `mcp_servers` | 3 |
| `mcp_tool_versions` | 5 |
| `mcp_tools` | 4 |
| `models` | 2 |
| `providers` | 2 |
| `run_steps` | 4 |
| `schema_version` | 1 |
| `tool_call_records` | 6 |
| `tool_call_steps` | 4 |

## 6. 正常迁移结果（C3）

### 6.1 校验结论

| 检查项 | 结果 |
|---|---|
| 迁移事务提交 | 通过 |
| 版本号由 1 升至 2 | 通过 |
| 外键检查通过 | 通过 |
| 完整性检查通过 | 通过 |
| 业务行数全部保留 | 通过 |
| 第二次执行幂等无副作用 | 通过 |
| v1 表全部存在 | 通过 |
| v2 表全部存在 | 通过 |

### 6.2 状态覆盖

调用记录状态：`denied`=1, `failed`=1, `outcome_uncertain`=1, `rate_limited`=1, `succeeded`=1, `waiting_approval`=1

审批状态：`approved`=1, `canceled`=1, `consumed`=1, `expired`=1, `rejected`=1, `requested`=1

调用记录覆盖 `succeeded`、`failed`、`outcome_uncertain`；审批覆盖 `consumed`、`expired`、`approved`、`rejected`（另含 `requested`、`canceled`）。

### 6.3 行数与哈希对比

行数变化的表：`schema_version`（仅 `schema_version` 由 1 行版本记录推进到版本 2；业务表行数与表哈希前后一致）。

## 7. 十类异常迁移故障注入结果（C4）

| # | 场景 | 注入方式 / 中断点 | 最终版本 | 数据完整 | 可重跑 | 需备份恢复 | 结论 |
|---|---|---|---|---|---|---|---|
| 01 | 迁移前备份失败 | Pre-migration snapshot backup step, before any migration DDL. | v1 | 是 | 是 | 否 | Guard blocks migration on backup failure; original fixture remains intact; re-run after fixing backup target. |
| 02 | 迁移开始前进程退出 | Before transaction begin. | v1 | 是 | 是 | 否 | No transaction began; no DDL committed; version stays 1; re-apply migration directly. |
| 03 | 创建部分表后进程退出 | Mid-DDL, after first table batch. | v1 | 是 | 是 | 否 | Transaction rolled back on failure; partial DDL did not persist; re-apply migration; backup not required. |
| 04 | 数据写入过程中异常 | Data mapping write phase. | v1 | 是 | 是 | 否 | Data-write failure rolls back the whole migration transaction; rows unchanged; re-apply after fixing writer. |
| 05 | 索引创建失败 | Index creation phase. | v1 | 是 | 是 | 否 | Index creation failure aborts transaction; rolled back; indexes/tables return to pre-migration state; re-apply. |
| 06 | 外键约束失败 | Data mapping FK enforcement. | v1 | 是 | 是 | 否 | FK constraint rejects orphan row; transaction rolls back; enforcement proven; fix mapping before re-apply. |
| 07 | 磁盘空间不足模拟 | Transaction commit. | v1 | 是 | 是 | 否 | Commit fails as disk-full; uncommitted transaction rolls back; free space then re-apply; no backup restore needed for data. |
| 08 | 数据库锁定 | Migration transaction acquisition under busy_timeout. | v1 | 是 | 是 | 否 | Lock held by another connection blocks migration; busy_timeout expires and transaction aborts; release lock then re-apply. |
| 09 | 重复执行迁移（幂等性） | Second execution entry, version guard. | v2 | 是 | 是 | 否 | Second run detects version 2 and performs a safe no-op; no duplicate objects; idempotency confirmed. |
| 10 | 迁移完成但版本号更新失败 | Schema version bump, final statement of transaction. | v1 | 是 | 是 | 否 | Version row update fails after schema/data work; whole transaction rolls back so no partial v2 schema remains; re-apply. |

全部 10 个案例在故障后完整性检查为 `ok`、外键检查无违规；事务内失败均由 ROLLBACK 撤销，无需备份恢复即可重新执行迁移。

## 8. 备份与恢复结果（C5）

| 检查项 | 结果 |
|---|---|
| 备份文件可正常打开（完整性 + FK 干净） | 通过 |
| 恢复后行数匹配 | 通过 |
| 恢复后表哈希匹配 | 通过 |
| 恢复后版本号匹配 | 通过 |
| 重复恢复未损坏数据 | 通过 |

- 备份与恢复均使用 `Connection.backup()`；WAL 模式源库在备份前已落盘一致状态。
- 主文件裸拷贝仅作为对照记录（`backups/raw-copy-contrast.db`），不作为批准的备份方式；WAL 一致性必须依赖 Backup API。

## 9. 回滚边界分析（C6）

### 9.1 边界陈述

> SQLite transaction ROLLBACK reverses only statements not yet COMMITted. After COMMIT, recovery relies on the pre-migration backup snapshot restored through the Backup API. This drill does not claim every SQLite migration can be downgraded unconditionally.

### 9.2 可由事务自动回滚的操作

- **Uncommitted CREATE TABLE / CREATE INDEX inside migration transaction**：SQLite ROLLBACK on exception; DDL in SQLite participates in the transaction.
  - 证据：Fault cases 03, 05: after failure, version remains 1 and pre-migration row counts/hashes match.
- **Uncommitted INSERT/UPDATE reconciliation rows**：Transaction ROLLBACK discards uncommitted writes.
  - 证据：Fault cases 04, 07: data-write failures leave fixture rows intact.
- **Orphan row rejected by foreign key constraint**：Constraint failure aborts statement; surrounding transaction rolls back.
  - 证据：Fault case 06: IntegrityError FOREIGN KEY constraint failed; FK check clean after rollback.
- **Lock timeout / process exit before COMMIT**：Connection close or process termination leaves no committed transaction; WAL retains only prior committed state.
  - 证据：Fault cases 02, 08: version 1, data complete, integrity ok.

### 9.3 必须依靠备份恢复的操作

- **schema_version row committed (v1 -> v2)**：Once COMMIT succeeds, the version row is durable; SQLite does not provide automatic schema downgrade.
  - 恢复方式：Restore pre-migration snapshot database from backups/pre-migration-snapshot.db via Backup API.
  - 证据：Normal migration committed version 2; row counts preserved; downgrade would require restoring the v1 snapshot.
- **Committed v2 metadata/business rows in production-like flow**：Persisted rows survive connection close; no in-transaction undo after COMMIT.
  - 恢复方式：Point application at restored backup; reconcile any post-backup audit records out of band.
  - 证据：C5 restore demonstrates Backup API restores matching counts, hashes and version.
- **Irreversible schema evolution (new NOT NULL columns, type narrowing, table removal)**：SQLite ALTER TABLE cannot express arbitrary downgrades; old application code may not read new schema.
  - 恢复方式：Pre-migration backup snapshot; versioned migration scripts retained for audit; forward-fix migration preferred over downgrade.
  - 证据：Preflight §9.5: rollback depends on backup restore; no unconditional downgrade claim.
- **Data written after the backup snapshot**：Not present in snapshot; restore loses these rows unless captured in a later backup.
  - 恢复方式：Backup cadence, WAL archive, audit-log based reconciliation; drill does not simulate production backup cadence.
  - 证据：Marked unverified for production cadence; MVP single-worker scope.

### 9.4 演练结论

- 正常迁移已提交版本 2；提交后的回退只能通过预迁移快照备份恢复。
- 10 个故障案例均属未提交阶段失败，事务 ROLLBACK 即可恢复，未要求备份恢复。
- 报告不宣称所有 SQLite 迁移均可无条件降级；不可逆 Schema 演进需保留备份与版本化脚本。

## 10. 容量与并发观察（C7）

| 观察项 | 结果 |
|---|---|
| 并发线程 / 每线程写入 | 4 / 25（共 100 行） |
| 并发写入耗时 | 0.0838 秒 |
| 锁等待（显持锁竞争者） | 1.5031 秒；错误：OperationalError: database is locked |
| 长事务持有时长 | 0.3026 秒，已提交 |
| 备份期间写入 | 备份耗时 0.0068 秒；备份后写入提交成功 |
| 最终完整性 / FK | ok / 0 条违规 |

WAL 文件体积变化（初始 → 并发写入后 → 最终）：

- `initial`：主文件 311296 字节，WAL 0 字节，SHM 32768 字节
- `after_concurrent_writes`：主文件 335872 字节，WAL 0 字节，SHM 0 字节
- `final`：主文件 335872 字节，WAL 49472 字节，SHM 32768 字节

观察说明：有限并发写入在 busy_timeout 内完成，无未解决锁错误；显式持写锁时竞争者在 busy_timeout（1.5 s）后收到 `database is locked`；磁盘不足场景由故障案例 07 覆盖，写入失败中止操作、未提交事务回滚，不删除历史数据释放空间。

## 11. 未通过项与未验证项

### 11.1 未通过项

- 无。本轮全部测试项通过（见第 13 节统计）。

### 11.2 未验证项（如实标注）

- 未模拟多 Worker / 多进程部署下的写锁竞争与分布式协调（MVP 单 Worker 前提）。
- 未压测生产规模数据量下的查询性能、索引选择性与归档策略；容量结论基于小规模虚构数据集。
- 未验证生产备份节奏、WAL 归档周期与备份保留期；备份恢复仅验证单次 Backup API 链路。
- 未执行真实磁盘满（文件系统配额）场景；SQLITE_FULL 为事务内模拟抛出。
- v2 表在真实应用网关下的状态机守卫（非法状态跳转拒绝）属后续实现测试范围，本演练聚焦数据库结构、约束、迁移与恢复。

## 12. 风险等级、后续实施条件与判定

### 12.1 风险等级

| 风险面 | 等级 | 说明 |
|---|---|---|
| 迁移事务完整性 | 低 | DDL 与版本号同事务提交；故障案例均回滚干净 |
| 约束与关系正确性 | 低 | FK、唯一约束、单向方向在隔离库验证通过，无循环依赖 |
| 备份恢复可靠性 | 低-中 | Backup API 链路验证通过；生产备份节奏与保留期待运维落实 |
| 并发与容量 | 中 | 单 Worker 下锁行为可观察；规模数据量与多 Worker 未验证 |
| 不可逆 Schema 演进 | 中 | 提交后只能备份恢复；需版本化迁移脚本与上线前快照 |

### 12.2 后续实施条件

1. 上线迁移前必须通过 Backup API 完成只读快照并校验可读、完整性与 FK 干净。
2. 迁移脚本保持单版本事务、版本号幂等守卫；重复执行不得创建重复对象。
3. 生产变更窗口内确认无其他连接持写锁；配置合理 busy_timeout 与重试策略。
4. 保留预迁移备份与全部迁移脚本；提交后的问题恢复以备份恢复为准，不依赖自动降级。
5. 多 Worker 部署、规模压测、WAL 归档与备份保留期在后续阶段补充验证。

### 12.3 Go / Conditional Go / No-Go 判定

**判定：Conditional Go（有条件通过）。**

依据：正常迁移成功、迁移后数据完整、外键与完整性检查通过、重复迁移安全、异常迁移可恢复、备份恢复成功、回滚边界明确、正式数据库无任何变化；但规模容量、多 Worker 并发与生产备份节奏尚未验证，故不给予无条件 Go。满足第 12.2 节实施条件后可进入生产迁移实施。

## 13. 测试统计与结论

- 测试总数：**43**
- 通过：**43**
- 失败：**0**

### 13.1 迁移前后完整性 / 外键结论

- 迁移前：integrity_check = `ok`；foreign_key_check = 0 条违规。
- 迁移后：integrity_check = `ok`；foreign_key_check = 0 条违规。

### 13.2 备份恢复结论

- Backup API 备份可干净打开；恢复后行数、表哈希、schema_version 与源库一致；重复恢复未损坏数据。

## 14. 全部产物路径索引

### 14.1 脚本（source/ 与 migrations/）
- `/tmp/p4c-stage2-acceptance/2c-database/source/common.py`
- `/tmp/p4c-stage2-acceptance/2c-database/source/v1_schema.py`
- `/tmp/p4c-stage2-acceptance/2c-database/source/pre_migration_check.py`
- `/tmp/p4c-stage2-acceptance/2c-database/source/run_normal_migration.py`
- `/tmp/p4c-stage2-acceptance/2c-database/source/run_fault_injection.py`
- `/tmp/p4c-stage2-acceptance/2c-database/source/run_backup_restore.py`
- `/tmp/p4c-stage2-acceptance/2c-database/source/rollback_analysis.py`
- `/tmp/p4c-stage2-acceptance/2c-database/source/run_capacity_concurrency.py`
- `/tmp/p4c-stage2-acceptance/2c-database/migrations/migrate_v1_to_v2.py`

### 14.2 种子数据（fixtures/）
- `/tmp/p4c-stage2-acceptance/2c-database/fixtures/generate_fixture.py`
- `/tmp/p4c-stage2-acceptance/2c-database/fixtures/fixture-summary.json`

### 14.3 实验数据库（databases/）
- `/tmp/p4c-stage2-acceptance/2c-database/databases/capacity-concurrency.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-01_pre_migration_backup_failure.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-02_exit_before_transaction.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-03_exit_after_partial_ddl.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-04_failure_during_data_write.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-05_index_create_failure.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-06_foreign_key_constraint_failure.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-07_disk_space_shortage.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-08_database_locked.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-09_repeated_migration_idempotent.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/fault-10_version_update_failure.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/idempotency-check.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/post-migration.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/pre-migration.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/restored-1.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/restored-2.db`
- `/tmp/p4c-stage2-acceptance/2c-database/databases/v1-fixture.db`

### 14.4 备份（backups/）
- `/tmp/p4c-stage2-acceptance/2c-database/backups/backup-during-write.db`
- `/tmp/p4c-stage2-acceptance/2c-database/backups/pre-migration-snapshot.db`
- `/tmp/p4c-stage2-acceptance/2c-database/backups/raw-copy-contrast.db`
- `/tmp/p4c-stage2-acceptance/2c-database/backups/restore-source-backup.db`

### 14.5 结果 JSON（results/）
- `/tmp/p4c-stage2-acceptance/2c-database/results/backup-restore-results.json`
- `/tmp/p4c-stage2-acceptance/2c-database/results/capacity-concurrency-results.json`
- `/tmp/p4c-stage2-acceptance/2c-database/results/fault-injection-results.json`
- `/tmp/p4c-stage2-acceptance/2c-database/results/normal-migration-results.json`
- `/tmp/p4c-stage2-acceptance/2c-database/results/pre-migration-check.json`
- `/tmp/p4c-stage2-acceptance/2c-database/results/production-unchanged-evidence.json`
- `/tmp/p4c-stage2-acceptance/2c-database/results/rollback-analysis.json`
- `/tmp/p4c-stage2-acceptance/2c-database/results/test-summary.json`

### 14.6 报告
- 本报告：`/home/user/personal-cloud/reports/P4-C-2C-database-migration-acceptance.md`


> （注：部分内容由豆包 AI 生成）