# MVP1.3 Phase 0A 正式数据备份报告

- 备份执行时间：2026-12-25T19:08:04+08:00 至 2026-12-25T19:08:05+08:00
- 最终复核时间：2026-12-25T19:10:50+08:00
- 项目根目录：`/home/user/personal-cloud`
- 实际正式备份目录：`/home/user/personal-cloud/backups/phase0a-20261225-190804`
- 备份方式：Python `sqlite3.Connection.backup()` 在线备份；Python `tarfile` PAX 归档。
- Python 版本：3.12.11；SQLite 版本：3.49.1

## 1. 数据库备份

| 数据库 | 原始路径 | 备份路径 | 原始大小 | 原始 SHA256 | 备份大小 | 备份 SHA256 | 表数 | 复核 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `file_service.db` | `/home/user/personal-cloud/data/sqlite/file_service.db` | `/home/user/personal-cloud/backups/phase0a-20261225-190804/databases/file_service.db` | 32.00 KiB | `b784238d5de6600895ba3e1800c4a37adde817543a62b650b6499362a23794fc` | 32.00 KiB | `6d5acbc7eb3f735baac3c2b6c08eb77c2b328583eafc645318488323a16c6ff6` | 4 | PASS |
| `ai_center.db` | `/home/user/personal-cloud/data/sqlite/ai_center.db` | `/home/user/personal-cloud/backups/phase0a-20261225-190804/databases/ai_center.db` | 156.00 KiB | `038a6bf1aca670f3af8609c58b38e07a98b9e10ee5c09b5b0ab7e62ce14cddc9` | 156.00 KiB | `40dd53cf54db1e5b68620fcc366677716f14a6927f05e91f7dd8629a454a4fef` | 8 | PASS |

两个数据库均通过只读源连接的 Online Backup API 生成；未执行 WAL checkpoint，未修改 `journal_mode`，未写入原始数据库。

## 2. 用户文件归档

| 归档 | 来源目录 | 归档路径 | 原始条目 | 原始文件总大小 | 归档大小 | 归档 SHA256 | 归档成员 | 复核 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| uploads-files | `/home/user/personal-cloud/data/uploads/files` | `/home/user/personal-cloud/backups/phase0a-20261225-190804/files/uploads-files.tar` | 0 files / 3 dirs | 0 B | 10.00 KiB | `0285553cc9b48f6f0cf1f26e3a43f0ff87ed68d8bea72664d22dbfe75735e6cf` | 3 members | PASS |
| documents | `/home/user/personal-cloud/data/documents` | `/home/user/personal-cloud/backups/phase0a-20261225-190804/files/documents.tar` | 0 files / 1 dirs | 0 B | 10.00 KiB | `98266bf4eeb493fb7015b35caee48378b4e1264e3ef0f6c6365ac9d9f1c37687` | 1 members | PASS |

归档保留相对目录结构、权限、UID/GID 和时间戳；未跟随符号链接。本轮来源目录没有普通业务文件，只有空目录，因此归档内容为目录条目。

## 3. 备份文件数量与大小

- 核心备份文件：4 个（2 个数据库 `.db` + 2 个 `.tar`）。
- 核心备份文件总大小：212,992 bytes（约 208.00 KiB）。
- 备份目录另含 SQLite 备份侧车、清单、机器可读证据和执行脚本；完整清单见 `MANIFEST.json` 与 `SHA256SUMS`。

## 4. 执行问题与修正

1. 首次校验把 tar 目录条目大小（0）与文件系统目录大小（通常 4096）直接比较，产生 4 条目录大小误报；已在独立复核中按 tar 语义修正。目录路径、类型、权限、时间戳、UID/GID 均一致，普通文件数量、大小和 SHA256 无差异。
2. 首次 `SHA256SUMS` 中报告文件使用了错误的相对路径；最终清单已改为从备份目录指向 `../../reports/...` 的正确路径。
3. 只读打开原始 SQLite 数据库采集基线时，两个源 `-shm` 文件的时间戳被刷新；其内容 SHA256 未变，主数据库和 WAL 的哈希、结构、记录数未变。该副作用在基线差异报告中如实记录。
4. 因脚本时间戳在启动时生成、目录预创建时间不同，存在一个仅含执行脚本的预创建目录：`/home/user/personal-cloud/backups/phase0a-20261225-190452`。它不是正式备份目录；正式产物均在 `/home/user/personal-cloud/backups/phase0a-20261225-190804`。首次执行证据保留在 `inventory/initial-attempt-20261225-190804/`。

## 5. 停止边界

本轮未启动/停止服务、未执行迁移或恢复演练、未安装依赖、未修改 P1–P5 源码或服务配置，也未进入 Phase 0B。
