# MVP1.3 Phase 0A 备份完整性验证报告

- 最终复核时间：2026-12-25T19:10:50+08:00
- 备份目录：`/home/user/personal-cloud/backups/phase0a-20261225-190804`

## 1. 数据库验证

| 数据库 | integrity_check | foreign_key_check | 表数 | 记录数 | 结论 |
| --- | --- | --- | --- | --- | --- |
| `file_service.db` | ['ok'] | [] | 4 | {"audit_logs": 18, "files": 0, "folders": 0, "schema_version": 1} | PASS |
| `ai_center.db` | ['ok'] | [] | 8 | {"agent_permissions": 0, "agent_runs": 0, "agents": 0, "audit_logs": 0, "models": 0, "providers": 0, "run_steps": 0, "schema_version": 1} | PASS |

两份备份数据库均能以只读 URI 打开；`PRAGMA integrity_check` 均为 `ok`，`PRAGMA foreign_key_check` 均无违规。表结构、列、索引和记录数与备份前基线一致。

## 2. 文件归档验证

| 归档 | 可读取 | 成员 | 路径一致 | SHA256 一致 | 元数据一致 | 结论 |
| --- | --- | --- | --- | --- | --- | --- |
| uploads-files | True | 3 dirs / 0 files / 0 links | True | True | True | PASS |
| documents | True | 1 dirs / 0 files / 0 links | True | True | True | PASS |

说明：tar 目录条目的 `size` 按格式约定为 0，文件系统目录大小通常为 4096；二者不是同一语义，因此目录大小不纳入内容一致性比较。目录权限、修改时间、UID/GID、符号链接目标，以及普通文件大小和 SHA256 均已比较。

## 3. SHA256 校验

最终 `sha256sum -c SHA256SUMS` 结果：

```
returncode=0
../../reports/MVP1.3-phase0a-backup-report.md: OK
../../reports/MVP1.3-phase0a-baseline-diff-report.md: OK
../../reports/MVP1.3-phase0a-verification-report.md: OK
MANIFEST.json: OK
databases/ai_center.db: OK
databases/ai_center.db-shm: OK
databases/ai_center.db-wal: OK
databases/file_service.db: OK
databases/file_service.db-shm: OK
databases/file_service.db-wal: OK
files/documents.tar: OK
files/uploads-files.tar: OK
inventory/__pycache__/phase0a_backup_runner.cpython-312.pyc: OK
inventory/baseline-diff.json: OK
inventory/database-inventory.json: OK
inventory/filesystem-inventory.json: OK
inventory/independent-reverification.json: OK
inventory/initial-attempt-20261225-190804/MANIFEST.initial.json: OK
inventory/initial-attempt-20261225-190804/MVP1.3-phase0a-backup-report.md: OK
inventory/initial-attempt-20261225-190804/MVP1.3-phase0a-baseline-diff-report.md: OK
inventory/initial-attempt-20261225-190804/MVP1.3-phase0a-verification-report.md: OK
inventory/initial-attempt-20261225-190804/SHA256SUMS.initial: OK
inventory/phase0a_backup_runner.py: OK
inventory/phase0a_finalize_reverify.py: OK
inventory/verification-results.json: OK
```


`SHA256SUMS` 覆盖备份目录内正式数据库、归档、清单、证据文件，以及三份 Markdown 报告；不包含自身。所有哈希均由实际文件流式计算，未复制其他报告中的哈希值。

## 4. 完整性结论

- 数据库备份：PASS。
- 文件归档：PASS（按修正后的 tar 目录语义）。
- 原始业务数据内容：未发现变化。
- 严格基线元数据：存在两个源 SQLite `-shm` 时间戳刷新，详见基线差异报告；因此本轮总体结论为 PARTIAL，需验收方确认该只读访问副作用可接受。
