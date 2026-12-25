# 附件 A · P5 第一阶段交付文件完整性核验报告（只读调查）

- **核验时间**：2026-12-25（Asia/Shanghai，UTC+8）
- **执行模式**：只读调查（只读枚举 git 裸克隆、只读读取本地报告/归档；未修改、删除、移动任何项目文件；未安装依赖；未启停服务；未写数据库）
- **任务编号**：Personal Cloud 项目 P5 收尾专项核验 · 任务 A（P5 交付文件完整性核验）
- **证据截止**：本地磁盘 `/home/user/personal-cloud/reports/p5-phase1/`、`/home/user/p5-cleanup-archive/`；GitHub 裸克隆 `/home/user/.doubao/agent_mode/workspace/p5verify-scratch/gpt.git`（HEAD = `98cb7d4f49121e1655e6562361978c8a03194b64`，分支 `main`）。本轮未调用 GitHub 已认证 API；环境变量 `GITHUB_TOKEN` 为空/未设置，未输出任何凭据。
- **仓库地址**：https://github.com/w3621888-prog/gpt （remote `origin.url=https://github.com/w3621888-prog/gpt.git`）

## 状态图例

| 状态词 | 含义（本轮只允许使用以下状态） |
|---|---|
| 已验证 | 命令/哈希/行号/提交号等证据齐备，结论可复核 |
| 部分验证 | 部分子项有证据，其余缺证据 |
| 未验证 | 未取得可复核证据，不下结论 |
| 仅设计 | 报告/规格草案，无运行实现或本轮未实施 |
| 不具备实施条件 | 环境/凭据/网络等条件不足，本轮无法执行 |

> 口径说明：git blob 的 SHA-1（`ls-tree` 输出第 3 列）是 git 对象哈希，**不等于**文件内容 SHA-256；本报告所有“仓库 SHA-256”均经 `git --git-dir=<裸库> cat-file -p <blob> | sha256sum` 管道不落盘计算。本地文件直接 `sha256sum`。

---

## 一、结论摘要

### 1.1 总体结论

- **6 项任务书期望交付物：4 项在仓库中字节一致存在；1 项台账以“文件名被污染”的 CSV 形式存在但内容与本地一致；1 项规范命名文件 `MANIFEST.csv` 在仓库中确实缺失；另发现 2 个被报告引用的 JSON 附属清单未同步到仓库。**
- 仓库 P5 主体文档（总报告 + A/B/C/D 四份 Markdown）与本地对应文件 **字节一致（SHA-256 全匹配）**，状态：**已验证**。
- `MANIFEST.csv`：本地归档存在且可读；报告多处引用；**仓库中不存在规范命名 `MANIFEST.csv`**；唯一同名内容的 CSV 文件名被污染（`f81fb22f35914bedbf8fbe48d573f216.csv_tplv-a9rns2rl98-image.csv`），但其内容 SHA-256 与本地 `MANIFEST.csv` **完全一致**，即“内容已同步、文件名未规范化”。
- 数量一致性：本地台账 **38 条数据行**（1 表头 + 38 行，物理 39 行），动作计数 **deleted=33、moved=3、commented=1、skipped=1**；仓库 CSV 解析结果相同，状态：**已验证**。
- 主要缺陷（详见第八节）：
  1. 仓库根目录台账 CSV 文件名被污染，缺少规范名 `MANIFEST.csv`；
  2. 两个 JSON 附属清单 `A-file-manifest.json`、`B-data-baseline.json` 被报告引用，但未同步到 GitHub；
  3. 报告引用的归档文件（`.orig`、`.meta`、日志、DB 备份、`SOURCE-BACKUP-NOTE.md`）均为**本机绝对路径**，不在仓库树内；仓库读者无法从仓库直接取得这些归档证据；
  4. `github-push-record.md` 属于 P4-C 阶段记录，且其本身记载上一轮推送因无凭据失败；不能作为 P5 文件已推送成功的证据。

### 1.2 交付物核验一览（先给答案）

| # | 任务书期望名（中文） | 仓库是否存在对应内容 | 字节一致性 | 状态 |
|---|---|---|---|---|
| 1 | P5 第一阶段综合总报告（报告 A–E）.md | 存在：`P5-phase1-final-report.md` | 一致 | 已验证 |
| 2 | 附件 A-P1P2 盘点.md | 存在：`A-p1-p2-inventory.md` | 一致 | 已验证 |
| 3 | 附件 B-P3 盘点与数据基线.md | 报告存在：`B-p3-inventory.md`；基线 JSON `B-data-baseline.json` **仓库缺失** | MD 一致；JSON 未同步 | 部分验证 |
| 4 | 附件 C-AI-Center 清理记录.md | 存在：`C-ai-center-cleanup.md` | 一致 | 已验证 |
| 5 | 附件 D-MCP 研究与网络安全调查.md | 存在：`D-mcp-network-security.md` | 一致 | 已验证 |
| 6 | MANIFEST.csv | **规范名缺失**；仅污染名 CSV，内容一致 | 内容一致；文件名不一致 | 部分验证 |

---

## 二、GitHub 实际文件树与期望交付物映射总表

### 2.1 仓库树枚举命令与结果

命令（只读，未 checkout）：

```bash
G=/home/user/.doubao/agent_mode/workspace/p5verify-scratch/gpt.git
git --git-dir=$G rev-parse HEAD
git --git-dir=$G show-ref
git --git-dir=$G tag -l
git --git-dir=$G branch -a
git --git-dir=$G ls-tree -r -l HEAD
```

关键枚举结果：

- HEAD：`98cb7d4f49121e1655e6562361978c8a03194b64`；`symbolic-ref HEAD = refs/heads/main`。
- `show-ref`：仅 `refs/heads/main` 指向上述提交；**无 tag、无 stash、无其他分支**（`tag -l` 空、`branch -a` 仅 `* main`）。
- HEAD 树共 **29 个文件，全部位于仓库根目录**（`ls-tree -r HEAD --name-only | grep '/'` 无结果）。
- 仓库 remote：`origin.url=https://github.com/w3621888-prog/gpt.git`。

### 2.2 期望交付物 ↔ 仓库实际文件 ↔ blob 大小映射表

| # | 期望中文名（任务书） | 仓库实际文件名 | blob SHA-1（git 对象哈希，仅供定位） | 仓库 blob 大小（字节） | 映射判定 |
|---|---|---|---|---|---|
| 1 | P5 第一阶段综合总报告（报告 A–E）.md | `P5-phase1-final-report.md` | `0d0469824d773e2e5555d9287eb5ecc1b39a9917` | 94,303 | 文件名不同（英文），内容对应；已同步 |
| 2 | 附件 A-P1P2 盘点.md | `A-p1-p2-inventory.md` | `3f4edc0144174231a817fd6fba7a561a464844a1` | 29,629 | 文件名不同（英文），内容对应；已同步 |
| 3 | 附件 B-P3 盘点与数据基线.md | `B-p3-inventory.md` | `5cf009af127a2514b126345ce3bce161567ca4dd` | 19,426 | MD 部分文件名不同（英文），内容对应；配套 `B-data-baseline.json` **仓库缺失** |
| 3a | （B 的数据基线附属 JSON） | `B-data-baseline.json` | —（仓库无此 blob） | — | **确实缺失**（本地存在，3,483 字节） |
| 4 | 附件 C-AI-Center 清理记录.md | `C-ai-center-cleanup.md` | `e49a250c0543e36feb485efd9e1d59ccf1011024` | 18,267 | 文件名不同（英文），内容对应；已同步 |
| 5 | 附件 D-MCP 研究与网络安全调查.md | `D-mcp-network-security.md` | `8780df09f35a564ee23ba8463f614854ca940ed8` | 45,669 | 文件名不同（英文），内容对应；已同步 |
| 6 | MANIFEST.csv | `f81fb22f35914bedbf8fbe48d573f216.csv_tplv-a9rns2rl98-image.csv` | `af0803eb04366a3bcf2cba65d4a1703e37f96369` | 13,951 | **规范名 `MANIFEST.csv` 确实缺失**；污染名文件内容与本地台账一致（见第三节、第五节） |
| — | （A 的文件清单附属 JSON） | `A-file-manifest.json` | —（仓库无此 blob） | — | **确实缺失**（本地存在，5,729 字节） |

补充：仓库中与 P5 无关、易被误认的文件：`artifact-manifest.json`（9,140 B）、`evidence-manifest.json`（25,694 B）、`formal-protection-check.json`（9,392 B）、`github-push-record.md`（2,314 B）；归属判定见第六、七节。

### 2.3 命名一致性观察

- 报告正文（总报告第 1 行标题、各附件第 1 行标题）使用中文标题，但落盘文件名与仓库文件名均为英文；**报告内引用的文件名也是英文**（总报告第 7 行），未发现“正文引用中文 `.md` 附件名而仓库为英文文件名”的错配。
- 未在任何 P5 Markdown 中检索到形如“`附件 A-P1P2 盘点.md`”的中文文件名引用（`grep -nE '附件 [A-E]|盘点\.md|基线\.md|清理记录\.md|网络安全调查\.md'` 仅命中标题文字，未命中文件名 token）。

---

## 三、字节级一致性核验表（仓库 vs 本地，含 SHA-256）

### 3.1 计算方法（可复核）

仓库侧（不落盘）：

```bash
git --git-dir=$G cat-file -p <blob-sha1> | sha256sum
git --git-dir=$G cat-file -p <blob-sha1> | wc -c
```

本地侧：

```bash
sha256sum /home/user/personal-cloud/reports/p5-phase1/<file>
stat -c%s /home/user/personal-cloud/reports/p5-phase1/<file>
sha256sum /home/user/p5-cleanup-archive/MANIFEST.csv
```

### 3.2 P5 报告文档比对

| 仓库文件 | 仓库字节 | 仓库内容 SHA-256 | 本地文件 | 本地字节 | 本地 SHA-256 | 是否字节一致 | 状态 |
|---|---:|---|---|---:|---|---|---|
| `P5-phase1-final-report.md` | 94,303 | `b2301f2e95b3fc97daa04573caa7ddb2b22daeccfbabd5911e0b80db13cfa7bc` | `reports/p5-phase1/P5-phase1-final-report.md` | 94,303 | `b2301f2e95b3fc97daa04573caa7ddb2b22daeccfbabd5911e0b80db13cfa7bc` | 是 | 已验证 |
| `A-p1-p2-inventory.md` | 29,629 | `fe091566509dc09fbfffba5e0add9f7960cf499b39822b56bae41e14d7a464ca` | `reports/p5-phase1/A-p1-p2-inventory.md` | 29,629 | `fe091566509dc09fbfffba5e0add9f7960cf499b39822b56bae41e14d7a464ca` | 是 | 已验证 |
| `B-p3-inventory.md` | 19,426 | `82af6214e2107c37c4437f4616f77f960f830e843a5a4bc36f9f113fc905531a` | `reports/p5-phase1/B-p3-inventory.md` | 19,426 | `82af6214e2107c37c4437f4616f77f960f830e843a5a4bc36f9f113fc905531a` | 是 | 已验证 |
| `C-ai-center-cleanup.md` | 18,267 | `2438900261a7c6b0460d293225c5da1a2f1977e6858c780301b19acc93d734d8` | `reports/p5-phase1/C-ai-center-cleanup.md` | 18,267 | `2438900261a7c6b0460d293225c5da1a2f1977e6858c780301b19acc93d734d8` | 是 | 已验证 |
| `D-mcp-network-security.md` | 45,669 | `26253cf13da57846c2547908e378a4faa2ca83d7c46e05848509e5efa5137fa6` | `reports/p5-phase1/D-mcp-network-security.md` | 45,669 | `26253cf13da57846c2547908e378a4faa2ca83d7c46e05848509e5efa5137fa6` | 是 | 已验证 |

### 3.3 台账 CSV 比对

| 仓库文件 | 仓库字节 | 仓库内容 SHA-256 | 本地文件 | 本地字节 | 本地 SHA-256 | 是否字节一致 | 状态 |
|---|---:|---|---|---:|---|---|---|
| `f81fb22f35914bedbf8fbe48d573f216.csv_tplv-a9rns2rl98-image.csv` | 13,951 | `c4f7b61575cfec15122212af98a2d3a6c9ef792b71efd9cb128e685aed18a44e` | `/home/user/p5-cleanup-archive/MANIFEST.csv` | 13,951 | `c4f7b61575cfec15122212af98a2d3a6c9ef792b71efd9cb128e685aed18a44e` | **内容是；文件名否** | 部分验证 |

### 3.4 未同步到仓库的本地附属 JSON（仓库无 blob，无法做哈希比对）

| 本地文件 | 本地字节 | 本地 SHA-256 | 仓库状态 | 状态 |
|---|---:|---|---|---|
| `reports/p5-phase1/A-file-manifest.json` | 5,729 | `6b94180e225889b85de1c09c0dc4e7ae2e31fdf1979f8cbc62dbb23d51da72e0` | 仓库树无此文件（`ls-tree` 检索 `A-file-manifest` 为空） | 未验证（仓库侧缺失，非不一致） |
| `reports/p5-phase1/B-data-baseline.json` | 3,483 | `159ad5300fb8281381a7334344eab771903f266224a24272f8eb5ef1c9557868` | 仓库树无此文件（`ls-tree` 检索 `B-data-baseline` 为空） | 未验证（仓库侧缺失，非不一致） |

### 3.5 本地报告行数（辅助口径，非哈希证据）

| 文件 | 行数 |
|---|---:|
| `P5-phase1-final-report.md` | 738 |
| `A-p1-p2-inventory.md` | 222 |
| `B-p3-inventory.md` | 240 |
| `C-ai-center-cleanup.md` | 229 |
| `D-mcp-network-security.md` | 240 |
| `A-file-manifest.json` | 139 |
| `B-data-baseline.json` | 90 |

> 总报告 738 行与任务书背景口径一致；仓库 blob 字节数与本地一致，行数在字节一致前提下可视为一致。

---

## 四、报告引用路径核验表

### 4.1 核验口径

- “仓库相对路径”：仓库根目录裸文件名（29 个文件全部在根目录，无子目录）。
- “本机绝对路径”：`/home/user/...`，仅存在于本机磁盘，不在 GitHub 仓库树内。
- 存在性判断：仓库侧用 `git --git-dir=$G ls-tree -r HEAD --name-only`；本地侧用 `[ -e <path> ]`。
- 报告引用提取自：`P5-phase1-final-report.md`（738 行）、`A-p1-p2-inventory.md`、`B-p3-inventory.md`、`C-ai-center-cleanup.md`、`D-mcp-network-security.md`。

### 4.2 报告内部相互引用（Markdown / JSON / CSV 文件名）

| 引用位置（文件:行号） | 引用对象（文件名） | 引用类型 | 仓库是否存在 | 本地是否存在 | 判定 |
|---|---|---|---|---|---|
| 总报告:7 | `A-p1-p2-inventory.md` | 仓库根文件名（相对） | 是 | 是 | 已验证：双向一致 |
| 总报告:7 | `B-p3-inventory.md` | 仓库根文件名（相对） | 是 | 是 | 已验证：双向一致 |
| 总报告:7 | `B-data-baseline.json` | 仓库根文件名（相对） | **否** | 是（`reports/p5-phase1/B-data-baseline.json`） | **引用了但仓库未同步**；部分验证 |
| 总报告:7 | `C-ai-center-cleanup.md` | 仓库根文件名（相对） | 是 | 是 | 已验证：双向一致 |
| 总报告:7 | `D-mcp-network-security.md` | 仓库根文件名（相对） | 是 | 是 | 已验证：双向一致 |
| A 报告:45、199、221 | `A-file-manifest.json` | 仓库根文件名（相对）；199 行为绝对路径 | **否** | 是（`reports/p5-phase1/A-file-manifest.json`） | **引用了但仓库未同步**；部分验证 |
| B 报告:203、240 | `B-data-baseline.json`（写作 `reports/p5-phase1/B-data-baseline.json`） | 本机项目内相对路径 | **否** | 是 | **引用了但仓库未同步**；部分验证 |
| 总报告:156、160、193、197、675、722；C 报告:5、34、145、154、210、216、225；D 报告:39、103 | `MANIFEST.csv` | 台账文件名（裸名）；多处同时给绝对路径 | **规范名否**；仅污染名 CSV，内容一致 | 是（`/home/user/p5-cleanup-archive/MANIFEST.csv`） | 部分验证：内容在仓库，文件名未规范化 |

### 4.3 本机绝对路径引用（归档证据，不在仓库树内）

| 引用位置（文件:行号） | 引用绝对路径 | 路径性质 | 本地是否存在 | 仓库是否存在 | 判定 |
|---|---|---|---|---|---|
| 总报告:7；C 报告:145、216 | `/home/user/p5-cleanup-archive/MANIFEST.csv` | 本机绝对路径（台账） | 是（13,951 B，哈希见 3.3） | 规范名否；内容见污染名 CSV | 部分验证 |
| 总报告:160；C 报告:158、217 | `/home/user/p5-cleanup-archive/apps/ai-center/SOURCE-BACKUP-NOTE.md` | 本机绝对路径（归档说明） | 是（1,005 B） | 否 | 仅本机归档；仓库未同步 |
| 总报告:161；C 报告:219 | `/home/user/p5-cleanup-archive/config/secrets/ai_center_token.txt.meta` | 本机绝对路径（Token 哈希元数据） | 是（496 B） | 否 | 仅本机归档；仓库未同步 |
| 总报告:162 | `/home/user/p5-cleanup-archive/logs/ai-center.stdout.log` | 本机绝对路径（归档日志） | 是（0 B，空文件） | 否 | 仅本机归档；仓库未同步 |
| 总报告:163；C 报告:220；总报告:208 | `/home/user/p5-cleanup-archive/logs/ai-center.stderr.log`；目录 `/home/user/p5-cleanup-archive/logs/` | 本机绝对路径（归档日志/目录） | 是（stderr 1,392 B；目录存在） | 否 | 仅本机归档；仓库未同步 |
| 总报告:164；C 报告:218 | `/home/user/p5-cleanup-archive/runtime/pc_service.py.orig` | 本机绝对路径（改动前副本） | 是（14,325 B，SHA-256 `d91de72d0203745244e9ebd862b5bd646b29c6e4ebee31ae939603a3ac7c635e`） | 否 | 仅本机归档；仓库未同步 |
| 总报告:165；C 报告:168、221 | `/home/user/p5-cleanup-archive/db/ai_center.db.backup-20261225-092012` | 本机绝对路径（DB 在线备份） | 是（159,744 B，SHA-256 `40dd53cf54db1e5b68620fcc366677716f14a6927f05e91f7dd8629a454a4fef`） | 否 | 仅本机归档；仓库未同步 |
| 总报告:197；C 报告:225 | `/home/user/personal-cloud/apps/ai-center/` | 恢复目标源码目录（恢复路径，非交付文件） | 项目内路径；当前 `apps/ai-center/` 已移除（报告 B.1 现状） | 否（仓库不含项目源码树） | 属恢复指引（仅设计/待授权），不作为交付物核验 |
| A 报告:198 | `/home/user/personal-cloud/reports/p5-phase1/A-p1-p2-inventory.md` | 本机绝对路径（自引用） | 是 | 仓库以根文件名存在（绝对路径前缀不反映在仓库结构中） | 已验证（文件名一致） |
| C 报告:215 | `/home/user/personal-cloud/reports/p5-phase1/C-ai-center-cleanup.md` | 本机绝对路径（自引用） | 是 | 仓库以根文件名存在 | 已验证（文件名一致） |

### 4.4 报告中出现的 `/tmp` 历史路径（临时层事件记录，非当前交付路径）

| 引用位置 | 路径 | 性质 | 核验说明 |
|---|---|---|---|
| D 报告:7 | `/tmp/p5-phase1/D-mcp-network-security.md` | 首轮临时层输出路径；持久盘副本即仓库 `D-mcp-network-security.md` | `/tmp` 为根 overlay 临时层，本轮不核验 `/tmp` 现存内容；持久盘副本哈希已匹配（3.2） |
| D 报告:39、103；总报告:185；C 报告:11 | `/tmp/p5-cleanup-archive/`、`/tmp/p5-phase1/` | 首轮归档/报告临时层，后因 `/tmp` 清空丢失并在持久盘重建 | 属事件经过披露；当前持久盘归档路径为 `/home/user/p5-cleanup-archive/` |
| D 报告:14、41；总报告:112 | `/home/user/.doubao/agent_mode/workspace/p4c-stage1c/` | P4-C MCP 实验资产目录（本机持久盘） | 目录在本机存在；不在 GitHub 仓库树内（实验资产，非 P5 交付文档） |

### 4.5 中文附件名 vs 实际英文文件名错配检查

- 检索结论：**未发现报告正文把附件写成中文 `.md` 文件名**；总报告第 7 行引用的 5 个子报告/清单均为英文文件名，与仓库实际英文文件名一致。
- 任务书侧的中文名是交付命名要求；仓库落地为英文文件名，属于“命名口径差异”，不是正文引用错配。

---

## 五、MANIFEST.csv 同步状态三态区分与数量复算

### 5.1 三态证据（a / b / c 分别给出）

#### a) 本地归档目录与台账是否存在

| 证据项 | 值 |
|---|---|
| 归档根目录 | `/home/user/p5-cleanup-archive/`（存在；含 `apps/ config/ db/ logs/ runtime/` 子目录及 `MANIFEST.csv`、`TIMESTAMP.txt`） |
| 台账文件 | `/home/user/p5-cleanup-archive/MANIFEST.csv` |
| 字节数 | 13,951 |
| 内容 SHA-256 | `c4f7b61575cfec15122212af98a2d3a6c9ef792b71efd9cb128e685aed18a44e` |
| 物理行数 | 39（`wc -l`；末尾含换行） |
| `TIMESTAMP.txt` | `TS=20261225-092012`（19 字节） |
| 状态 | **已验证**：本地台账存在、可读、可哈希 |

#### b) 是否仅被报告引用（引用位置行号）

`MANIFEST.csv` / `/home/user/p5-cleanup-archive/MANIFEST.csv` 出现位置（仓库 blob 与本地文本一致，行号以本地文件为准）：

| 文件 | 行号 | 引用形态 |
|---|---|---|
| `P5-phase1-final-report.md` | 7 | 绝对路径台账 + “38 条记录” |
| `P5-phase1-final-report.md` | 156 | 小节标题“台账 `MANIFEST.csv`” |
| `P5-phase1-final-report.md` | 160 | “逐文件路径/行数/字节/完整 sha256 见 MANIFEST.csv” |
| `P5-phase1-final-report.md` | 193 | “MANIFEST.csv 保留原始路径……” |
| `P5-phase1-final-report.md` | 197 | 恢复路径“用 MANIFEST.csv 中的 sha256 校验” |
| `P5-phase1-final-report.md` | 675 | 验收对照“MANIFEST.csv 38 条” |
| `P5-phase1-final-report.md` | 722 | 收尾清单“元数据/哈希留存 MANIFEST.csv” |
| `C-ai-center-cleanup.md` | 5 | 归档根说明“台账 `MANIFEST.csv`” |
| `C-ai-center-cleanup.md` | 34 | “完整 sha256 见 MANIFEST.csv” |
| `C-ai-center-cleanup.md` | 145 | 绝对路径台账“38 条记录” |
| `C-ai-center-cleanup.md` | 154 | “备份路径见 MANIFEST.csv” |
| `C-ai-center-cleanup.md` | 210 | “`MANIFEST.csv` 存在，38 条记录……” |
| `C-ai-center-cleanup.md` | 216 | 绝对路径台账 |
| `C-ai-center-cleanup.md` | 225 | 恢复指引“用 MANIFEST.csv 中的 sha256” |
| `D-mcp-network-security.md` | 39 | 历史 `/tmp` 归档说明中的“台账 `MANIFEST.csv`” |
| `D-mcp-network-security.md` | 103 | 归档清单“MANIFEST.csv” |

结论：报告确实引用台账；**同时**台账内容已以污染名 CSV 进入仓库（见 c），并非“仅被引用、仓库完全无副本”。

#### c) 是否真实同步到 GitHub

| 检查项 | 命令 / 结果 | 状态 |
|---|---|---|
| 仓库是否存在规范命名 `MANIFEST.csv` | `git --git-dir=$G ls-tree -r HEAD --name-only | grep -i '^MANIFEST'` → 无输出；根树 29 文件列表中无 `MANIFEST.csv` | **规范名缺失，已验证** |
| 仓库是否存在同名内容 CSV | `f81fb22f35914bedbf8fbe48d573f216.csv_tplv-a9rns2rl98-image.csv`（13,951 B） | 已验证存在 |
| 污染名 CSV 内容是否本地同一文件 | 管道计算仓库 blob SHA-256 `c4f7b615…aed18a44e` = 本地 `MANIFEST.csv` SHA-256（3.3） | **内容同一文件，已验证** |
| 污染来源（文件名后缀 `.csv_tplv-a9rns2rl98-image.csv`） | 文件名形态疑似图像/模板资源命名污染；本轮无凭据、无上传记录可追溯原始命名动作，**污染成因标未验证** | 未验证 |

### 5.2 数量一致性独立复算（Python csv 解析）

本地脚本口径（只读解析，不写文件）：

```python
import csv
from collections import Counter
rows = list(csv.DictReader(open('/home/user/p5-cleanup-archive/MANIFEST.csv', encoding='utf-8')))
Counter(r['cleanup_action'] for r in rows)
```

| 指标 | 本地台账复算值 | 任务书/协调人口径 | 是否一致 |
|---|---:|---:|---|
| 表头列 | `original_path, size, sha256, backup_path, reason, cleanup_action, timestamp`（7 列） | — | 结构已验证 |
| 数据行数 | 38 | 38 | 是 |
| 物理行数（含表头） | 39 | 39（1 表头 + 38 数据行） | 是 |
| `deleted` | 33 | 33 | 是 |
| `moved` | 3 | 3 | 是 |
| `commented` | 1 | 1 | 是 |
| `skipped` | 1 | 1 | 是 |
| 合计动作计数 | 33+3+1+1 = 38 | 38 | 是 |

仓库 CSV 同口径解析（管道喂给 Python，不落盘）：

```bash
git --git-dir=$G cat-file -p af0803eb04366a3bcf2cba65d4a1703e37f96369 \
  | python3 -c "import csv,sys;from collections import Counter;rows=list(csv.DictReader(sys.stdin));print(len(rows),Counter(r['cleanup_action'] for r in rows))"
```

结果：`data rows 38 Counter({'deleted': 33, 'moved': 3, 'commented': 1, 'skipped': 1})`，与本地完全一致。状态：**已验证**。

### 5.3 台账末两条记录（动作样本，供复核）

| original_path | cleanup_action | backup_path |
|---|---|---|
| `runtime/pc_service.py` | `commented` | `/home/user/p5-cleanup-archive/runtime/pc_service.py.orig` |
| `data/sqlite/ai_center.db` | `skipped` | `/home/user/p5-cleanup-archive/db/ai_center.db.backup-20261225-092012` |

---

## 六、易混淆台账排除说明（artifact / evidence manifest）

### 6.1 结论先行

仓库中的 `artifact-manifest.json`、`evidence-manifest.json` 是 **P4-C 阶段产物**，分别记录 P4-C Stage1 依赖协议基线报告与补充修正证据文件；**不是 P5 清理台账**，不得当作 P5 `MANIFEST.csv` 使用。

### 6.2 证据表

| 仓库文件 | 字节 | 仓库内容 SHA-256 | 提交归属（`git log -- <file>`） | 结构 / 关键字段（只读开头） | 记录对象 | 排除理由 |
|---|---:|---|---|---|---|---|
| `artifact-manifest.json` | 9,140 | `da5e09fac80e253712c84960c9dc27ec969c716807a7cff032bba6c18ce6f39c` | `ecf7cf7` “Add P4-C stage 1 dependency protocol baseline and artifact manifest” | `manifest_version=1.0`；`baseline_root=/tmp/p4c-stage1-baseline`；`generated_by=scripts/build_artifact_manifest.py`；`entries[]` 含 `role/absolute_path/relative_path/purpose/size_bytes/sha256` | P4-C Stage1 报告与关键证据文件清单（报告 + protection 原始结果 + 环境检查元数据） | 无 `cleanup_action`、无删除/移动/注释/跳过处置列；路径指向 P4-C `/tmp/p4c-stage1-baseline`；与 AI Center 清理台账无关 |
| `evidence-manifest.json` | 25,694 | `fa623708e658516accd5fab35e05564a31a1e7622997319a8315cbbe4da3834f` | `5cc8f87` “Add P4-C 2A/2B supplemental correction, push record, evidence manifest, formal protection check” | `manifest_name=P4-C-supplemental-evidence`；`generated_at=2026-12-24T22:21:24+08:00`；`files[]` 含 `path/size_bytes/sha256/origin/redacted/notes`；含 `secret_scan`、`missing_prior_materials` | P4-C 2A/2B 补充修正轮次的测试脚本/证据文件清单（隔离实验再生、脱敏标记） | 同样无清理动作列；服务于 P4-C 证据留存与密钥扫描结论；非 P5 AI Center 清理记录 |
| `formal-protection-check.json` | 9,392 | 未单独要求比对 | `5cc8f87` | `checked_at=2026-12-24T22:08:37+08:00`；`formal_source.changed/missing/added`；`formal_database.files.ai_center.db.baseline` | P4-C 只读保护基线哈希检查结果 | 保护检查结果快照，不是清理台账 |

### 6.3 与 P5 台账的字段差异（防止混淆）

| 维度 | P5 `MANIFEST.csv` | `artifact-manifest.json` | `evidence-manifest.json` |
|---|---|---|---|
| 格式 | CSV，7 列 | JSON，`entries[]` | JSON，`files[]` |
| 处置动作字段 | `cleanup_action`（deleted/moved/commented/skipped） | 无 | 无（`origin/redacted` 为证据再生标记） |
| 阶段归属 | P5 第一阶段 AI Center 受控清理 | P4-C Stage1 基线 | P4-C 2A/2B 补充修正 |
| 路径根 | `/home/user/p5-cleanup-archive/...` | `/tmp/p4c-stage1-baseline/...` | `/tmp/p4c-supplemental-correction/...` |
| 行数/条目 | 38 数据行 | 报告 + 证据条目（P4-C） | P4-C 补充证据条目 |

---

## 七、仓库提交历史与推送记录核对

### 7.1 提交历史枚举

命令：`git --git-dir=$G log --oneline --stat`；`rev-list --count HEAD` = **11 个提交**。

P5 相关提交（最顶部）：

| 提交哈希 | 提交信息 | 纳入文件（`git show --name-only`） |
|---|---|---|
| `98cb7d4f49121e1655e6562361978c8a03194b64` | Add P5 phase 1 final report, A-D inventories/cleanup docs, and CSV | `A-p1-p2-inventory.md`、`B-p3-inventory.md`、`C-ai-center-cleanup.md`、`D-mcp-network-security.md`、`P5-phase1-final-report.md`、`f81fb22f35914bedbf8fbe48d573f216.csv_tplv-a9rns2rl98-image.csv` |

`git show --stat 98cb7d4`：6 文件变更，1,708 行新增（A 222、B 240、C 229、D 240、总报告 738、CSV 39 行）。

### 7.2 提交文件与 HEAD 树一致性

- P5 五份 Markdown + 污染名 CSV 均在 HEAD 树中（第二节 2.1、第三节 3.2/3.3）。
- 提交 `98cb7d4` 未纳入 `A-file-manifest.json`、`B-data-baseline.json`；这两个文件也不在 HEAD 树——提交记录与当前树对“缺失”状态一致，不存在“已提交但树丢失”的情况。
- 其余 HEAD 文件（18 份 P4-C 文档、`LICENSE`、P4-C JSON/tar.gz/txt 等）归属更早提交，不属于本轮 P5 核验范围。

### 7.3 分支 / 标签 / stash 复查

| 检查 | 命令 | 结果 |
|---|---|---|
| 本地分支 | `git --git-dir=$G branch -a` | 仅 `* main` |
| 标签 | `git --git-dir=$G tag -l` | 空 |
| 打包引用 | `cat packed-refs` | 仅 `98cb7d4… refs/heads/main` |
| 其他 refs | `show-ref` | 仅 main；无 stash 引用 |

结论：**不存在其他分支或标签携带规范命名 `MANIFEST.csv` 或未同步 JSON 的副本**（在本裸克隆可见 refs 范围内；远端其他隐藏 ref 本轮无凭据枚举，标未验证）。

### 7.4 `github-push-record.md` 声称清单与实际仓库树核对

- 该记录位于仓库根，blob `8dcacf40809cd40687176c65dd780399dc371748`，2,314 B；其标题为“GitHub 提交记录（P4-C-2A-2B-Supplemental-Correction）”。
- 记录关键自述（只读摘录，不含凭据）：
  - 仓库：`https://github.com/w3621888-prog/gpt`，分支 `main`；
  - “推送结果：失败（无凭据，未绕过权限）”；推送命令 `git push origin main`，退出码 **128**；错误 `fatal: could not read Username … terminal prompts disabled`；
  - `GITHUB_TOKEN` 环境变量存在但值为空（长度 1，仅换行符）；未配置 `credential.helper`；匿名 HTTPS 只读克隆；无 SSH key。
- 记录中提到的本地证据路径在 `/tmp/p4c-supplemental-correction/...`，属 P4-C 轮次；**该记录不包含 P5 文件清单，也不能证明 P5 六个文件已由一次成功推送上传**。
- 实际可见结果：HEAD `main` 已包含 P5 五份 MD 与污染名 CSV（7.1）；两个 JSON 附属清单不在树中。
- 注意：记录所述上一轮 P4-C 推送失败，而当前 HEAD 树存在 P4-C 各文件与 P5 文件；其后续上传通道/凭据动作本轮无日志可追溯，**“P5 如何进入远程 main”的推送过程标未验证**；本轮只核验仓库当前树内容。

---

## 八、问题清单与修订建议（仅建议，未改动原报告或仓库）

> 以下为差异草案：建议修改位置 + 原文摘录 + 建议改法。本轮未执行任何修改。

### 8.1 缺陷清单

| 编号 | 严重度 | 问题 | 证据 | 状态 |
|---|---|---|---|---|
| P-1 | 中 | 仓库台账 CSV 文件名被污染，缺规范名 `MANIFEST.csv`；报告与恢复指引均按裸名 `MANIFEST.csv` 引用 | 仓库文件 `f81fb22…csv_tplv-…-image.csv`；规范名检索为空（5.1c） | 已验证（缺失命名）；污染成因未验证 |
| P-2 | 中 | `B-data-baseline.json` 被总报告:7、B 报告:203/240 引用，但未同步仓库 | 仓库树无该 blob；本地 3,483 B，哈希 3.4 | 已验证（仓库缺失） |
| P-3 | 中 | `A-file-manifest.json` 被 A 报告:45/199/221 引用，但未同步仓库 | 仓库树无该 blob；本地 5,729 B，哈希 3.4 | 已验证（仓库缺失） |
| P-4 | 低–中 | 归档证据（`.orig`、`.meta`、两份日志、DB 备份、`SOURCE-BACKUP-NOTE.md`）仅存本机绝对路径，仓库读者无法从仓库取得 | 第四节 4.3 表；仓库树无子目录归档 | 已验证（仓库未含） |
| P-5 | 低 | 报告落地文件名与任务书中文交付名不一致（英文文件名）；内容对应、哈希一致 | 第二节 2.2 | 已验证（命名口径差异，非内容缺陷） |
| P-6 | 低 | `github-push-record.md` 为 P4-C 失败推送记录，易被误读为 P5 推送凭证 | 第七节 7.4；记录退出码 128 | 已验证 |
| P-7 | 提示 | D 报告:7 仍写首轮 `/tmp/p5-phase1/...` 输出路径；持久盘副本已在仓库，但路径说明易误导 | 第四节 4.4 | 已验证（文本历史路径） |

### 8.2 建议修订草案（供授权后由负责人决定是否落地）

**建议 1（对应 P-1）：在仓库根目录以规范名补入台账副本**

- 位置：仓库根目录（当前污染名 CSV 旁）。
- 现状：`f81fb22f35914bedbf8fbe48d573f216.csv_tplv-a9rns2rl98-image.csv`（内容 SHA-256 `c4f7b615…aed18a44e`）。
- 建议改法：在具备写凭据后，将同一内容以 `MANIFEST.csv` 提交（保持 13,951 B、SHA-256 不变）；是否保留污染名副本由负责人决定。本轮未执行。

**建议 2（对应 P-2 / P-3）：补同步两份 JSON 附属清单**

- 位置：仓库根目录或约定 `reports/p5-phase1/` 子目录（当前仓库全部文件在根目录，二选一须统一口径）。
- 待补文件与本地哈希：
  - `B-data-baseline.json`（3,483 B，`159ad530…1c9557868`）；
  - `A-file-manifest.json`（5,729 B，`6b94180e…d51da72e0`）。
- 建议改法：同步后复核仓库 blob 管道 SHA-256 与本地一致；报告第 7 行清单即可在仓库内闭环。

**建议 3（对应 P-4）：归档证据的交付口径说明**

- 位置：总报告 B.1/B.3、C 报告附录（4.3 所列路径段）。
- 原文摘录（总报告:164）：“`/home/user/p5-cleanup-archive/runtime/pc_service.py.orig`（改动前完整副本……）”。
- 建议改法：在交付说明中明确“归档文件位于本机持久盘 `/home/user/p5-cleanup-archive/`，不在 GitHub 仓库树；校验以本机路径与台账哈希为准”，避免仓库读者按仓库相对路径寻找归档。

**建议 4（对应 P-5）：交付清单命名对齐**

- 位置：交付验收清单（任务书中文命名 ↔ 仓库英文文件名映射表，即本报告第二节 2.2）。
- 建议改法：验收材料中固定登记英文落地文件名与中文标题对应关系；不必改写报告正文（正文引用文件名已自洽）。

**建议 5（对应 P-7）：D 报告临时路径表述补充**

- 位置：`D-mcp-network-security.md:7`。
- 原文摘录：“报告输出：`/tmp/p5-phase1/D-mcp-network-security.md`（注意：`/tmp` 位于根 overlay 临时层……）”。
- 建议改法：补充“持久盘最终副本为仓库根目录 `D-mcp-network-security.md`”一句，使首轮 `/tmp` 路径与最终交付路径对应清楚。

---

## 九、未验证 / 阻塞项

| 编号 | 事项 | 状态 | 原因 / 边界 |
|---|---|---|---|
| U-1 | 污染名 CSV 的原始上传/命名成因（`…csv_tplv-a9rns2rl98-image.csv` 后缀来源） | 未验证 | 本轮无写操作日志、无上传记录；环境无 GitHub 凭据，未调用已认证 API |
| U-2 | 远端是否存在本裸克隆 refs 之外的隐藏分支、标签或未抓取对象 | 未验证 | 匿名只读克隆仅含 `main`；无凭据枚举远端全量 refs |
| U-3 | P5 文件进入远程 `main` 的实际推送通道、提交者与时间 | 未验证 | `github-push-record.md` 记载的是 P4-C 失败推送；无 P5 推送记录文件可复核 |
| U-4 | 两份未同步 JSON 在历史其他提交中是否曾出现后被移除 | 未验证 | 本轮核验 HEAD 树与 `98cb7d4` 提交文件清单；未对全部 11 个提交做路径考古（任务范围为交付文件完整性，非历史考古） |
| U-5 | `/tmp/p5-phase1/`、`/tmp/p5-cleanup-archive/` 当前现存内容 | 未验证 | `/tmp` 为 overlay 临时层；报告已披露其首轮丢失并在持久盘重建；本轮按约束不依赖 `/tmp` 现存副本 |
| U-6 | 归档 `.orig`、`.meta`、日志、DB 备份在真实恢复场景下的可恢复性 | 未验证 | 属 P5 报告自身保留项（备份恢复未演练）；本轮仅核验存在性、大小与哈希，不执行恢复 |
| U-7 | GitHub raw 文件页面可访问性与网页渲染 | 不具备实施条件 | 无认证 token；未反复请求受限 API；仓库 blob 内容已由本地裸克隆完整读取并哈希 |

### 附：本轮只读边界遵守说明

- 未修改/删除/移动 `/home/user/personal-cloud` 与归档目录任何既有文件；唯一新建文件为本报告（路径见下）。
- 未安装依赖、未启停业务服务、未执行数据库迁移、未修改平台托管配置。
- 哈希一律经 git 管道计算，未 checkout 仓库工作副本到磁盘。
- 报告与输出中未出现 token、密码、密钥或凭证明文（现存 token 仅以报告既有哈希前缀出现，未读取明文）。
