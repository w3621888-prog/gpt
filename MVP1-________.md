# Personal Cloud 管理面板 MVP1 文件保护核验报告

- 核验日期：2026-12-25
- 核验目标：确认 MVP1 开发与启动过程未修改 P1–P5 正式源码、数据库、配置、启动脚本及系统服务配置。

## 1. 核验方法

开发前先生成受保护文件基线（只读计算 SHA-256，不读取/打印密钥内容）：

```bash
cd /home/user/personal-cloud
find apps runtime/pc_service.py runtime/supervisor bootstrap config -type f \
  ! -path '*/__pycache__/*' ! -name '*.pyc' -print0 \
  | sort -z | xargs -0 sha256sum \
  > preview/admin-panel-mvp1/reports/protected-baseline.sha256
```

开发与启动完成后，以相同范围、相同排序重新计算，生成 `reports/protected-current.sha256`，并与基线逐行比对。

## 2. 哈希比对结果

| 项目 | 结果 |
|---|---|
| 基线文件数 | 39 |
| 复核文件数 | 39 |
| `diff` 结果 | **无差异（PROTECTED_UNCHANGED）** |
| 结论 | 受保护文件内容字节级未发生变化 |

覆盖范围：

- `apps/`（agent、api、file-service、mcp、website 全部源码与 requirements）
- `runtime/pc_service.py`（明确禁止修改）
- `runtime/supervisor/`（服务配置）
- `bootstrap/`（common.sh、start.sh、stop.sh、healthcheck.sh、各服务脚本）
- `config/`（含 `config/app` 与 `config/secrets`；仅计算哈希，未读取或输出密钥明文）

已排除 `__pycache__/`、`*.pyc` 等运行期生成物。

## 3. P1–P5 服务与端口复核

| 检查项 | 开发前 | 验收时 |
|---|---|---|
| 18082 | free | free |
| 18083 | free | free |
| 18084 | free | free |
| 18085 | free | free |
| 18086 | free | free |
| `pc_service` 进程 | 无 | 无 |

- 本轮未启动、停止或重启 P1–P5；它们在验收前后均处于未运行状态，端口无监听。
- 预览服务仅监听 `127.0.0.1:18091`（PID 8969），与 P1–P5 端口不冲突，也未占用其端口。

## 4. 操作边界自查

- 所有写入均限定在 `/home/user/personal-cloud/preview/admin-panel-mvp1/` 内（源码、配置、`node_modules`、`dist`、`logs`、报告与截图）。
- 未使用 `sudo`，未修改用户、ACL、sudoers 或系统权限。
- 未修改 Caddy、Nginx、Supervisor 等系统/平台配置。
- 未使用 `pkill`、`killall`；`stop.sh` 仅对自身 `logs/preview.pid` 记录的 PID 发 TERM/KILL。
- 未创建真实 Agent Token，未开放公网端口或做内网穿透。
- 未执行任何 shell 命令或项目脚本执行类功能；面板内删除/启停均为前端本地状态演示。

## 5. 基线文件完整性

- `reports/protected-baseline.sha256`、`reports/env-baseline.txt` 在开发过程中未被删除或改写（子任务被明确禁止改动这两个文件）。
- 新增的 `reports/protected-current.sha256` 为验收复核产物。

## 6. 结论

**通过：** MVP1 全流程未改动任何受保护的正式文件、数据库、配置与启动脚本；P1–P5 服务状态与端口在开发前后一致；预览服务独立运行于本机回环地址，未对正式环境造成影响。
