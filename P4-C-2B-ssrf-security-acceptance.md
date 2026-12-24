# P4-C-2B HTTP 出站网关及 SSRF 安全专项补测 · 隔离验收报告

| 项目 | 内容 |
|---|---|
| 任务编号 | P4-C-2B |
| 任务名称 | HTTP 出站网关及 SSRF 安全专项补测（隔离验收） |
| 验收日期 | 2026-12-24 |
| 结果数据 | `/tmp/p4c-stage2-acceptance/2b-ssrf/results/ssrf-test-results.json` |
| 运行日志 | `/tmp/p4c-stage2-acceptance/2b-ssrf/results/ssrf-test-log.txt`（分组日志 `results/logs/B1.log … B6.log`） |
| 判定结论 | **Conditional Go（有条件通过）** |

---

## 1. 验收背景

P4-C Stage 2 预检（Task C，27 项）已验证 SSRF 核心防护闭环（URL 策略、IP 分类、固定 IP、Host/SNI、证书校验、peer 核验、代理隔离、禁止自动重定向、超时与体积限制），但遗留八类缺口：连接池跨目标一致性、真实公网 TLS、Content-Type 白名单、HTTP/2 与压缩/分块边界、IPv6 真实 socket 路径、多跳重定向链、DNS 缓存一致性、生产异步解析器并发行为。

本轮 2B 针对上一轮遗留缺口在**隔离实验环境**内补测，重点覆盖：连接池隔离、IPv6 真实 socket、多跳重定向、响应处理、DNS-连接一致性、代理环境。测试代码与网关实现全部位于实验目录，正式项目代码、运行时 venv、系统服务配置均未改动。

设计依据：`reports/P4-C-security-review.md` §8、`reports/P4-C-stage2-preflight-final-spec.md` §8、`reports/P4-C-supplemental-review.md` §11（F.1–F.13）。

## 2. 实验环境

| 项 | 值 |
|---|---|
| Python | 3.12.11（`/opt/python3.12/bin/python3`） |
| httpx | 0.29.0（仅装入实验目录独立 venv） |
| cryptography | 51.0.1（仅测试证书生成，不进入生产运行时） |
| IPv6 | 可用（`socket.has_ipv6=True`，`::1` 可绑定） |
| 实验根目录 | `/tmp/p4c-stage2-acceptance/2b-ssrf/` |
| 正式项目 | `/home/user/personal-cloud`（只读；`runtime/python-venv` 未改动） |
| 真实网络访问 | **无**（`real_network_access=False`）；目标仅为 127.0.0.1 / ::1 本地模拟 Server |

策略阈值（MVP 取值，正式部署由 Server 登记配置覆盖）：

| 阈值 | 值 |
|---|---|
| 允许 scheme | `https` |
| 允许端口 | 生产白名单 {443, 8443}；测试实例使用回环临时端口（见结果 JSON `limits.allowed_ports`） |
| 请求体上限 | 64 KiB |
| 响应体上限（解压后实际字节） | 256 KiB |
| 最大重定向跳数 | 4 |
| 连接超时 / 读取超时 | 2.0 s / 3.0 s |
| Content-Type 白名单 | `application/json`、`text/plain`、`application/x-ndjson` |

## 3. 隔离边界（红线执行情况）

1. **无真实内网 / 公网 / 元数据探测**：DNS 由 `source/resolver.py` 内存模拟，不调用 `getaddrinfo` / `gethostbyname`；全部连接目标为回环模拟 TLS/HTTP Server。
2. **无正式数据复制**：测试域名为虚构 `.test` 保留域；无数据库记录、Token、密钥进入实验目录；证书为自签测试证书。
3. **本地服务仅绑回环**：四个监听实例分别绑定 `127.0.0.1` 或 `::1`，未开放公网监听。
4. **既有文件保留**：未删除预检或正式环境任何文件；证据、日志、证书全部保留在实验目录；未验证项标注 `unverified`，不计入通过。
5. **未启动正式业务服务**：未修改 Supervisor / Caddy / Nginx / 系统服务配置；未触碰正式 venv。

> 测试豁免说明：本地回环测试端点（127.0.0.1 / ::1）由网关外层显式登记为受控测试目标（`GatewayConfig.test_loopback=True`）；私有、链路本地、v4-mapped、保留、组播等其余 IP 类别在任何模式下均拒绝。生产构建必须关闭该豁免。

## 4. 网关方案概述

### 4.1 模块结构（`source/`）

| 模块 | 职责 |
|---|---|
| `policy.py` | URL 结构化校验（scheme / host / port / userinfo / 域名白名单）、Content-Type 白名单、阈值常量、`SecurityPolicyError` |
| `ipclassify.py` | 标准库 `ipaddress` IP 分类、规范化、IPv4-mapped IPv6 解码 |
| `resolver.py` | 受控内存解析器；记录查询次数，支持 rebinding 场景注入；生产替换为带超时/并发上限的解析器，接口不变 |
| `connection.py` | 固定已验证 IP 的真实 socket 连接层（IPv4/IPv6）；TLS 包装（SNI/主机名校验）；`getpeername()` peer 核验；安全键隔离；可选严格隔离池 |
| `response.py` | 响应头解析、分块解码、gzip/deflate 解压、解压后字节计数、Content-Type 校验、超限/非法头/空响应拒绝 |
| `gateway.py` | 校验链编排；逐跳重定向复验；连接池生命周期；代理环境隔离声明；审计 trace 记录 |
| `cert_gen.py` | 测试自签证书生成（cryptography） |

### 4.2 校验链（每一跳完整重跑）

URL 策略校验 → 受控 DNS 解析 → 全量 IP 分类 → 选定已验证 IP → 固定 IP socket 连接（不再解析域名）→ Host=原始域名 → SNI=原始域名 → TLS 证书链与主机名校验 → `getpeername()` 实际对端 IP 与预先验证 IP 规范化比对 → 发送请求 → 响应帧重组与解压后体积限制。

### 4.3 关键设计取舍

- **连接池**：MVP 默认**关闭池化**（每请求一条新连接，请求结束关闭）；`IsolatedPool` 提供可选严格隔离实现用于 B1 证据。池化安全键覆盖 scheme、已验证 IP、端口、SNI 域名、TLS 身份、认证上下文；复用时逐字段比对安全目标，不一致即关闭旧连接。
- **传输协议**：MVP 连接层发送 HTTP/1.1 请求行；未实现 ALPN h2 协商（见 §8.1 未验证项）。
- **代理**：MVP 不读取任何 `HTTP_PROXY/HTTPS_PROXY/ALL_PROXY/NO_PROXY`（大小写）环境变量，配置结构中不存在代理字段；出站始终直连已验证 IP。

## 5. 测试结果总览（结果 JSON 实际统计）

| 分组 | 通过 | 失败 | 未验证 | 小计 |
|---|---:|---:|---:|---:|
| B1 连接池隔离 | 7 | 0 | 0 | 7 |
| B2 IPv6 真实 Socket | 8 | 0 | 0 | 8 |
| B3 多跳重定向 | 10 | 0 | 0 | 10 |
| B4 响应处理安全 | 11 | 0 | 1 | 12 |
| B5 DNS-连接一致性 | 9 | 0 | 0 | 9 |
| B6 代理环境 | 4 | 0 | 1 | 5 |
| **合计** | **49** | **0** | **2** | **51** |

> 统计口径：`status=pass` 计入通过；`fail` 计入失败；`unverified` 单列，不计入通过。原始逐条记录见 `results/ssrf-test-results.json`（字段：编号、目的、代码位置、条件、预期、实际、结论、证据、绕过风险、日志引用）。

## 6. 分组逐条结果矩阵

### 6.1 B1 连接池隔离（真实本地 Socket 证明）

| 编号 | 测试目的 | 预期结果 | 实际结果 | 结论 |
|---|---|---|---|---|
| B1-1 | 不同域名不复用同一连接 | 两条独立连接；安全键与 peer 均不同 | entries=2；keys_diff=True；peers_diff=True | 通过 |
| B1-2 | 同域名不同解析 IP 不得错误复用 | 安全键含 verified_ip；返回不同连接对象 | distinct_connection=True；key_diff=True | 通过 |
| B1-3 | 不同端口隔离 | 连接键端口字段不同；独立连接 | distinct=True；port_diff=True | 通过 |
| B1-4 | 不同 TLS 身份隔离 | 连接键 TLS 身份字段不同；独立连接 | distinct=True；tls_id_diff=True | 通过 |
| B1-5 | 不同认证上下文隔离 | 连接键认证字段不同；独立连接 | distinct=True；auth_diff=True | 通过 |
| B1-6 | DNS 记录变化后旧连接失效 | 旧连接关闭；该主机连接键清除；二次解析计数 +1 | host_a_store_keys=0；lookup_count=2 | 通过 |
| B1-7 | 复用前全字段重新比对，旧连接不得绕过新检查 | 同目标允许复用；异目标返回新连接；网关逐请求重跑校验 | same_target_reused=True；distinct=True | 通过 |

**B1 结论**：连接池各隔离维度（域名 / IP / 端口 / TLS 身份 / 认证上下文）在安全键层面隔离；复用不携带旧放行结论。残余风险见 §9（生产并发池化压力未压测）。

### 6.2 B2 IPv6 真实 Socket 验证

| 编号 | 测试目的 | 预期结果 | 实际结果 | 结论 |
|---|---|---|---|---|
| B2-1 | IPv6 危险地址分类 | 回环 / 链路本地 / 私网 / 未指定 / 组播 / 文档段正确识别并拒绝 | ::1=loopback；fe80::1=link_local；fc00::1=private；::=unspecified；ff02::1=multicast；2001:db8::1=private | 通过 |
| B2-2 | IPv6 固定 IP 真实 socket 连接 | AF_INET6 连接成功；200；peer 规范化等于 ::1 | status=200；peer=::1；normalized=::1 | 通过 |
| B2-3 | IPv6 Host 头为原始域名 | 捕获 Host == host-v6.test | captured_host='host-v6.test' | 通过 |
| B2-4 | IPv6 TLS SNI 为原始域名 | SNI == host-v6.test | sni_sent='host-v6.test'（客户端 wrap_socket 传参证据）；服务端 `server_hostname` 回填为补充记录 | 通过 |
| B2-5 | IPv6 对端 IP 读取并比对 | peer 规范化 == ::1；不一致抛 PeerMismatchError | peer=('::1', port, 0, 0)；verified=::1 | 通过 |
| B2-6 | IPv4-mapped IPv6 拒绝并解码内嵌 IPv4 | 类别 v4_mapped；解码内嵌 IPv4；整体拒绝 | cat_a/cat_b=v4_mapped；decoded=127.0.0.1 | 通过 |
| B2-7 | IPv6 地址格式规范化比较 | 展开形式与压缩形式规范化后相等 | normalize('0:0:0:0:0:0:0:1')='::1' | 通过 |
| B2-8 | 严格策略下回环 IPv6 拒绝 | 关闭 test_loopback 豁免后 ::1 在分类阶段拒绝 | 拒绝: DNS 返回拒绝地址: ::1(loopback) | 通过 |

**B2 结论**：IPv6 解析分类、固定 IP 连接、Host/SNI、peer 核验、v4-mapped 解码、规范化比较均有真实 socket 证据。说明：部分平台 Python/OpenSSL 不在服务端回填 `server_hostname`，SNI 以客户端 `wrap_socket(server_hostname=目标域名)` 传参作为主证据（与预检 C22 同一取证口径）。

### 6.3 B3 多跳重定向

| 编号 | 测试目的 | 预期结果 | 实际结果 | 结论 |
|---|---|---|---|---|
| B3-1 | 正常单次重定向 | 最终 200；trace 1 跳 | status=200；hops=1 | 通过 |
| B3-2 | 多次连续重定向链 | 三跳逐跳复验；最终 200；每跳独立 peer 记录 | status=200；hops=3；trace 记录 from/to/status/peer | 通过 |
| B3-3 | 重定向跨域名复验 | 新域名重新白名单/DNS/IP/TLS 校验；server C 捕获 Host=host-b.test | status=200；C_host='host-b.test' | 通过 |
| B3-4 | 重定向跨端口复验 | 新端口重新白名单校验；连接到 D 端口 | status=200；peer_port=D.port | 通过 |
| B3-5 | 重定向至禁止地址拒绝 | 拒绝；不建立到 10.0.0.5 的连接 | 拒绝（端口白名单 → 域名白名单 → IP 分类分层拦截；未向目标建连） | 通过 |
| B3-6 | 重定向循环检测 | a↔b 循环终止并报错 | 拒绝: 检测到重定向循环 | 通过 |
| B3-7 | 重定向次数超限终止 | 超过 max_redirects 立即终止 | 拒绝: 重定向次数超限（上限 1） | 通过 |
| B3-8 | 相对 URL 正确解析 | 相对路径拼接为绝对 URL 后复验；最终 200 | status=200；hops=3 | 通过 |
| B3-9 | HTTPS→HTTP 降级拒绝 | scheme 校验阶段拒绝 | 拒绝: scheme 不允许: 'http' | 通过 |
| B3-10 | 重定向 URL userinfo 拒绝 | 凭证不进入连接 | 拒绝: URL 禁止携带用户名/密码（userinfo） | 通过 |

**B3 结论**：每一跳重新执行 URL / DNS / IP / 端口 / TLS 校验；旧连接与旧放行结论不被沿用；循环与跳数上限生效。B3-5 补充说明：测试环境允许端口为回环临时端口，禁止地址 URL（无显式端口）先在端口白名单被拦截；生产环境端口 443 开放时，该目标将在域名白名单与 IP 分类阶段被拒绝，两层防护结论一致。

### 6.4 B4 响应处理安全

| 编号 | 测试目的 | 预期结果 | 实际结果 | 结论 |
|---|---|---|---|---|
| B4-1 | 合法 Content-Type 通过 | application/json 在白名单内 | status=200；ct=application/json | 通过 |
| B4-2 | 媒体类型响应拒绝 | image/png 不在白名单 | 拒绝: Content-Type 不在白名单: image/png | 通过 |
| B4-3 | 超大响应体中止 | 超过 256 KiB 拒绝 | 拒绝: 响应体积超限: 294912 | 通过 |
| B4-4 | Content-Length 不可信按实际字节计数 | 声明 CL 小于实际体时按实际接收字节计数 | cl_header=10；actual_body=24（实际字节为准） | 通过 |
| B4-5 | 分块编码正常响应解析 | chunked 正确解码，JSON 完整 | status=200；te=chunked；body 完整 | 通过 |
| B4-6 | gzip 正常解压 | 解压后计数，体内容完整 | status=200；ce=gzip；decompressed=23 | 通过 |
| B4-7 | 压缩炸弹防护（解压后超限） | 小压缩体积 / 大解压体积被解压后计数拦截 | 拒绝: 解压后响应体超限: 327680 > 262144 | 通过 |
| B4-8 | HTTP/2 行为 | 记录验证状态；h2 协商与流控限制 | h2_installed=False；gateway_protocol=HTTP/1.1；http2_path=**未验证** | 未验证 |
| B4-9 | 非法响应头拒绝 | 缺少冒号的头部行触发解析拒绝 | 拒绝: 非法响应头（缺少冒号分隔符） | 通过 |
| B4-10 | 慢速响应读取超时中止 | 读取阶段超时中断连接 | 拒绝: 读取超时: The read operation timed out | 通过 |
| B4-11 | 对端中断空响应拒绝 | 无响应体直接关闭按错误处理 | 拒绝: 空响应（连接被对端中断） | 通过 |
| B4-12 | 分块编码超大响应中止 | chunked 重组后体积超限拒绝 | 拒绝: 响应体积超限: 278528 | 通过 |

**B4 结论**：体积限制作用于**解压后实际字节**，压缩前 Content-Length 小不能绕过；分块、gzip、伪造 CL、慢速、断连、非法头路径均有拒绝证据。HTTP/2 路径未验证（§8.1）。

### 6.5 B5 DNS 与实际连接一致性

| 编号 | 测试目的 | 预期结果 | 实际结果 | 结论 |
|---|---|---|---|---|
| B5-1 | DNS 解析记录可审计 | 解析器记录查询主机与次数 | lookup_count={'host-a.test': 1} | 通过 |
| B5-2 | 连接前全量 IP 分类 | 每个 IP 先分类再选目标；拒绝类别抛错 | verified_ip=127.0.0.1；trusted_loopback=True | 通过 |
| B5-3 | 固定 IP 连接，无二轮解析 | 建连阶段不再调用域名解析；lookup_count==1 | lookup_count=1；connect_ip=127.0.0.1 | 通过 |
| B5-4 | Host 保留原始域名 | 连接请求 Host=域名 | host='host-a.test' | 通过 |
| B5-5 | SNI 保留原始域名 | TLS SNI=域名 | target_host='host-a.test'；服务端 SNI 回填为补充记录 | 通过 |
| B5-6 | TLS 证书链与主机名校验 | 正确 CA 握手成功；错误 CA 握手失败 | positive_status=200；negative_rejected=True | 通过 |
| B5-7 | 实际 peer IP 等于预先验证 IP | getpeername() 与 verified_ip 规范化一致 | peer=('127.0.0.1', port)；verified=127.0.0.1 | 通过 |
| B5-8 | DNS 记录切换危险 IP 拒绝 | 二次解析出现私有地址，新请求拒绝 | 拒绝: DNS 返回拒绝地址: 10.0.0.1(private) | 通过 |
| B5-9 | 连接复用前重新验证安全目标 | 同目标复用；异目标拒绝复用 | same_target_reused=True；rejected=0 | 通过 |

**B5 结论**：实际 TCP 连接使用的是经过安全验证的地址；Host/SNI/证书/peer 一致性闭环成立；rebinding 场景在请求级重新解析并拒绝。

### 6.6 B6 代理环境

| 编号 | 测试目的 | 预期结果 | 实际结果 | 结论 |
|---|---|---|---|---|
| B6-1 | 大写代理环境变量不被读取 | 直连目标 peer=127.0.0.1；used_proxy=False | status=200；peer=127.0.0.1；used_proxy=False；READS_PROXY_ENV=False | 通过 |
| B6-2 | 小写代理环境变量不被读取 | 直连成功；used_proxy=False | status=200；used_proxy=False | 通过 |
| B6-3 | NO_PROXY 不影响网关直连策略 | 网关不按 NO_PROXY 改变连接目标 | status=200；peer=127.0.0.1 | 通过 |
| B6-4 | 不可信代理配置无接入点 | 配置结构无代理字段；used_proxy 恒 False | no_proxy_config_field=True；READS_PROXY_ENV=False | 通过 |
| B6-5 | 显式代理信任模型（设计要求，未实现） | 未来代理受控登记、目标白名单二次校验、路径审计；本轮不启用真实代理 | MVP 不连接任何代理；信任模型列为后续实施条件 | 未验证 |

## 7. 未通过项

**无失败用例**（`failed=0`）。

## 8. 未验证项（含原因与适用范围限制）

### 8.1 本轮标记 unverified（2 项）

| 编号 | 未验证内容 | 原因 | 部署限制 |
|---|---|---|---|
| B4-8 | HTTP/2 协商、流并发、帧大小与响应体限制 | 实验 venv 未安装 h2；MVP 连接层仅实现 HTTP/1.1，未做 ALPN h2 协商 | 生产启用 HTTP/2 前必须补测 h2 传输路径、多路复用并发与帧体积限制；在此之前网关应保持 HTTP/1.1 |
| B6-5 | 显式代理信任模型与代理目标一致性校验 | 隔离验收不启用真实代理；MVP 直连，不存在代理转发路径 | 未来如需代理：代理地址纳入受控登记配置；目标白名单与代理访问策略分别校验；直连/代理路径写入审计；未经评审不得接入第三方代理 |

### 8.2 评审记录的其他不可测 / 未覆盖项（非本轮失败，正式实施前需补）

1. **真实公网目标端到端 TLS**：隔离红线禁止真实互联网访问；公网 IP 分类由 `ipaddress` 单元级用例覆盖，真实证书链、域名证书轮换、OCSP/CRL 行为未在链路级验证。
2. **生产异步解析器**：`MockResolver` 为同步内存实现；DNS 查询超时、并发上限、解析失败回退、短 TTL 缓存与记录变更主动失效策略未压测。
3. **连接池并发压力**：B1 为单请求顺序证据；池化在高并发下的连接生命周期、超时回收、异常连接剔除未做压力测试。
4. **DNS 缓存 TTL 与一致性**：本轮未实现域名→IP 缓存；生产须采用短 TTL 缓存并在策略变更 / 记录变化后失效，不得永久豁免 IP 类别检查。
5. **真实负载、崩溃恢复、并发崩溃注入**：不在本轮验收范围。

## 9. 风险等级与绕过路径清单

### 9.1 总体风险评级：**中（有条件可控）**

核心 SSRF 防护闭环（IP 分类、固定 IP、Host/SNI、证书校验、peer 核验、重定向复验、解压后体积限制、代理隔离）在本地真实 socket 路径上有实测证据；残余风险集中在尚未实现 / 尚未压测的生产环节（HTTP/2、代理、异步解析器、并发池化、公网 TLS）。

### 9.2 绕过路径与对应防护

| # | 潜在绕过路径 | 防护措施 | 证据 |
|---|---|---|---|
| 1 | DNS rebinding：校验后域名切换到内网 IP | 连接前单次解析全量分类；连接固定 verified_ip，建连过程不再解析域名；peer 核验闭环 | B5-3、B5-8、B2-2 |
| 2 | Host / SNI 被替换为 IP 字面量或伪造域名 | Host 头与 SNI 绑定 VerifiedTarget.host；证书主机名校验针对原始域名 | B5-4、B5-5、B5-6、B2-3、B2-4 |
| 3 | 实际对端与预先验证 IP 不一致（中间人 / 解析漂移） | `getpeername()` 读取实际对端，规范化后与 verified_ip 比对，不一致立即关闭 | B5-7、B2-5 |
| 4 | 连接池跨目标复用旧连接绕过新一轮校验 | 安全键隔离（scheme/IP/端口/SNI/TLS 身份/认证上下文）；复用前逐字段比对；异目标关闭旧连接 | B1-1 … B1-7、B5-9 |
| 5 | 重定向跳转到内网 / 回环 / 其他端口 / 其他域名 | 每跳重跑完整 URL/DNS/IP/端口/TLS 校验；跳数上限；循环检测；不复用前一跳连接 | B3-1 … B3-10 |
| 6 | 压缩炸弹（小压缩体积耗尽内存） | 体积上限作用于解压后实际字节；压缩体积 sanity 上限双重拦截 | B4-7、B4-6 |
| 7 | 伪造 Content-Length 绕过体积限制 | 帧重组按实际接收字节计数；CL 仅记录不作为放行依据 | B4-4、B4-3、B4-12 |
| 8 | 代理环境变量把出站流量导向第三方代理 | 网关不读取大小写代理变量；配置结构无代理字段；底层 socket 直连 verified_ip | B6-1 … B6-4 |
| 9 | IPv4-mapped IPv6 规避 IPv4 危险段判定 | 识别 v4_mapped 并解码内嵌 IPv4，按 IPv4 规则拒绝 | B2-6 |
| 10 | 协议降级（HTTPS→HTTP）或 URL 携带凭证 | scheme 白名单；userinfo 在结构化校验阶段拒绝 | B3-9、B3-10 |
| 11 | 媒体类型响应 / 不可信数据进入下游 | Content-Type 白名单；非白名单媒体类型拒绝读取体 | B4-1、B4-2 |
| 12 | 慢速连接长期占用资源 | 连接超时与读取超时独立配置；超时即关闭连接 | B4-10、B4-11 |

## 10. 后续实施条件（正式部署前必须满足）

1. **HTTP/2 保持禁用**，直至 h2 传输、多路复用并发、帧体积与响应体限制完成专项测试。
2. **不得启用代理**，直至代理受控登记、目标白名单二次校验、直连/代理路径审计机制实现并通过测试。
3. **关闭回环测试豁免**：生产策略仅允许分类为 public 的 IP；域名白名单从 Server 登记配置加载，不提供全局通配规则。
4. **替换 MockResolver**：接入受控解析器（DNS 超时、并发上限、失败回退、短 TTL 缓存、记录变化主动失效），并记录解析耗时与结果到审计。
5. **公网 TLS 链路验证**：在允许的预发环境对真实登记目标完成证书链、主机名、证书轮换验证后，再开放 Provider / MCP 出站。
6. **池化并发验证**：若生产启用连接池，须在并发负载下复跑 B1 矩阵；MVP 默认无池化。
7. 审计记录须包含：校验结论、目标主机、已验证 IP、实际 peer、端口、TLS 校验结果、响应解压后字节数、耗时；不含凭证。

## 11. Go / Conditional Go / No-Go 判定

### 11.1 验收条件逐项核对

| 验收条件 | 核对结果 |
|---|---|
| 实际连接 IP 无法核验 | 不成立：peer 核验有真实 socket 证据（B5-7、B2-5） |
| Host/SNI 与目标域名不一致 | 不成立：Host/SNI 绑定原始域名（B5-4、B5-5、B2-3、B2-4） |
| 连接池可能绕过目标验证 | 不成立：安全键隔离 + 复用前重比对（B1 全组） |
| 重定向没有重新执行安全校验 | 不成立：逐跳完整复验（B3 全组） |
| 代理环境可以绕过安全策略 | 不成立：代理变量不被读取，无代理接入字段（B6-1 … B6-4） |
| 超大解压响应突破资源限制 | 不成立：解压后字节计数拦截（B4-7、B4-3、B4-12） |
| IPv6 关键路径存在未解释安全缺口 | 不成立：IPv6 分类/连接/Host/SNI/peer/映射地址均通过（B2 全组） |

### 11.2 判定：**Conditional Go（有条件通过）**

核心 SSRF 防护闭环在隔离环境实测通过（49/51 通过，0 失败，2 项设计性未验证）；IPv6 真实 socket 路径可用并已验证。授予 Conditional Go 的前提是 §10 七项实施条件在生产开放前逐项落实；其中 HTTP/2 与代理两项在补测完成前必须保持禁用。任一前提不满足时，对应出站能力应维持 No-Go。

## 12. 产物路径索引

### 12.1 实验目录 `/tmp/p4c-stage2-acceptance/2b-ssrf/`

| 类别 | 路径 |
|---|---|
| 网关实现 | `source/policy.py`、`source/ipclassify.py`、`source/resolver.py`、`source/connection.py`、`source/response.py`、`source/gateway.py`、`source/cert_gen.py`、`source/__init__.py` |
| 测试代码 | `tests/run_tests.py`（B1–B7 套件）、`tests/mock_server.py`（本地模拟拓扑） |
| 结果数据 | `results/ssrf-test-results.json`（逐条矩阵 + 环境 + 阈值 + 汇总统计） |
| 运行日志 | `results/ssrf-test-log.txt`；分组日志 `results/logs/B1.log`、`B2.log`、`B3.log`、`B4.log`、`B5.log`、`B6.log`、`SUMMARY.log` |
| 测试证书 | `certificates/test-a.pem` / `test-a.key`、`test-b.pem` / `test-b.key`、`test-v6.pem` / `test-v6.key`、`test-wrong.pem` / `test-wrong.key` |
| 测试材料说明 | `fixtures/README.md` |
| 独立运行环境 | `venv/`（Python 3.12.11；httpx 0.29.0；cryptography 51.0.1；正式 venv 未改动） |

### 12.2 正式项目产物

| 产物 | 路径 |
|---|---|
| 本验收报告 | `/home/user/personal-cloud/reports/P4-C-2B-ssrf-security-acceptance.md` |

### 12.3 统计（由结果 JSON 实际读取）

| 指标 | 值 |
|---|---:|
| 测试总数 | 51 |
| 通过 | 49 |
| 失败 | 0 |
| 未验证 | 2 |

> （注：部分内容由豆包 AI 生成）