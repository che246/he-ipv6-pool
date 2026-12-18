# he-ipv6-pool 项目分析报告

> 分析日期：2026-12-18  
> 分析对象：`D:/AI/he-ipv6-pool`（分支 `main`，提交 `023ec5e`，工作区干净）  
> 验证环境：Windows amd64，Go 1.27.4

## 1. 结论摘要

`he-ipv6-pool` 是一个结构清晰、文档完备、测试全部通过的 Go 项目。项目把 Hurricane Electric（HE）的免费 6in4 IPv6 隧道转换为 IPv6 代理池：无需创建 sit/TUN 网卡、不修改路由表，整个 IPv6 协议栈在用户态运行（raw socket 收发 IPv4 协议 41 + gVisor netstack），可使用 HE 分配的 /64、/48 内任意地址作为出口。

本次验证结果：

- `go vet ./...`：通过，无告警
- `go test -count=1 ./...`：3 个包全部通过（根包 2.48s、`proxy` 0.55s、`tunnel` 2.70s）
- 代码遗留：仅 4 处 `ponytail` 有意的简化注释，无 TODO/FIXME
- Git 状态：`main` 与 `origin/main` 同步，无未完成提交

## 2. 项目定位与总体架构

```
客户端 ─SOCKS5/HTTP─→ proxy（认证 / 用户名后缀选源）─→ tunnel（raw socket + gVisor）─→ HE 隧道 ─→ IPv6 互联网
```

核心数据流：

1. 客户端通过同一 TCP 端口连接，`proxy` 读取首字节分流：`0x05` 走 SOCKS5，其余交给 HTTP 代理。
2. 认证成功后，根据用户名后缀解析出口选择器（随机 / 固定会话 / TTL / 子网轮换 / 指定地址），得到源 IPv6 地址。
3. `tunnel.Dial` 在 gVisor 协议栈中以该源地址发起连接，目标域名仅查询 AAAA 记录。
4. gVisor 生成的 IPv6 包经 channel endpoint 交给 raw socket，由内核封装为 IPv4 协议 41 发往 HE 服务器；回程包经来源过滤后注入协议栈。

## 3. 代码结构与规模

全项目约 3300 行 Go 代码（含约 1120 行测试），辅以部署与发布配置。

| 模块 | 文件 | 行数 | 职责 |
|---|---|---:|---|
| 入口与管理 | `main.go` | 262 | 配置加载、环境变量覆盖、日志初始化、启动检查、定时统计、优雅退出 |
| 入口与管理 | `mgmt.go` | 473 | `install` / `config` / `uninstall`：systemd 单元、系统用户、配置权限、iptables 规则、二进制升级 |
| 隧道层 | `tunnel/tunnel.go` | 395 | raw socket 收发协议 41、gVisor 协议栈管理、`Dial` / `ListenUDP` / `ListenTCP` / `Check` |
| 隧道层 | `tunnel/pool.go` | 104 | 地址池：随机、粘性哈希、`/cidr` 子网轮换算法 |
| 代理层 | `proxy/serve.go` | 97 | 单端口协议分流、`http.Server` 桥接、`peekConn` |
| 代理层 | `proxy/auth.go` | 183 | 认证、用户名后缀解析、源地址选择、双向转发 `relay` |
| 代理层 | `proxy/socks5.go` | 303 | SOCKS5 CONNECT 与 UDP ASSOCIATE、RFC 1929 认证 |
| 代理层 | `proxy/http.go` | 111 | HTTP CONNECT 隧道与 absolute-URI 请求转发 |
| 代理层 | `proxy/session.go` | 55 | 带 `-ttl-` / `-cidr-` 的会话表与惰性清理 |
| 代理层 | `proxy/stats.go` | 185 | 请求分类统计、debug 日志、字节计数 |
| 测试 | `mgmt_test.go`、`proxy/proxy_test.go`、`tunnel/pool_test.go`、`tunnel/tunnel_test.go` | 约 1120 | 配置管理、代理全流程、地址池算法、隧道回环（UDP 模拟） |
| 交付 | `Dockerfile`、`compose.yaml`、`.github/workflows/release.yml`、`scripts/check-prefix.sh` | — | 静态多架构镜像、GitHub Release + ghcr 推送、前缀可用性探测 |

## 4. 关键设计分析

### 4.1 用户态隧道（`tunnel`）

- **无网卡接入**：`net.ListenPacket("ip4:41", local)` 创建 raw socket，`outbound` 协程将 gVisor 输出的 IPv6 包直接写入 socket（内核补 IPv4 头）；`inbound` 协程读取回包，校验来源等于 HE 服务器、IPv6 版本、长度和目的地址属于地址池后注入协议栈。
- **任意源地址**：开启 `SetSpoofing` 与 `SetPromiscuousMode`，允许绑定和发送池内任意源地址，并接收发往任意池内地址的包。
- **GRO 超大包处理**：`rxCapEndpoint` 包装 `channel.Endpoint`，对超过隧道 MTU 的包临时上报 `CapabilityRXChecksumOffload`，避免 gVisor 对 GRO 合并包的旧校验和误判。该实现依赖 gVisor 内部行为，已由 `TestOversizedPacketSkipsChecksum` 回归保护。
- **测试友好**：`NewWithConn` 允许在任意 `net.PacketConn` 上运行隧道，测试使用 UDP 模拟 6in4 链路。

### 4.2 地址池算法（`tunnel/pool.go`）

| 模式 | 方法 | 特性 |
|---|---|---|
| 随机 | `random` | 前缀等概率选择，主机位随机 |
| 粘性固定 | `sticky(key)` | SHA-256 哈希映射到固定地址，无状态，重启后不变（前提是前缀数量与顺序不变） |
| 子网轮换 | `spread(cidr, i)` | 将池拆分为 `/cidr` 子网并编号，第 `i` 次取编号 `i*m mod n` 的子网，`m` 与 `n` 互质且取黄金比例常数：用遍所有子网前不重复，相邻两次落在相距较远的子网 |

`subnets` 对单个前缀的子网数上限为 2^40，HE 最大分配 /48（按 /64 仅 2^16 个），不会触及上限。

### 4.3 用户名后缀与认证（`proxy/auth.go`）

- 出口由用户名后缀决定，密码不变，支持 `-session-<id>`、`-ttl-<时长>`、`-cidr-<位数>`、`-ip-<地址>`，除 `-ip-` 外可任意组合、顺序任意。
- 解析器先定位所有后缀边界，第一个后缀之前为基础用户名，每个后缀的值延续到下一个后缀为止。
- 先校验密码再报告后缀错误，密码使用 `subtle.ConstantTimeCompare` 常数时间比较，避免通过错误差异探测用户名。
- 会话标识固定为 `<基础用户名>-session-<id>`：仅带 `-session-` 时走无状态哈希；带 `-ttl-` 或 `-cidr-` 时进入内存会话表，TTL 从首次使用计时，纯 `-cidr-` 会话闲置 24 小时后过期。

### 4.4 代理协议实现（`proxy`）

- **单端口双协议**：`dispatch` 读取首字节，`0x05` 走 SOCKS5，其余包装为 `peekConn` 交给 `http.Server`；`chanListener` 用 channel 把分流后的连接喂给标准库。
- **SOCKS5**：支持 CONNECT 与 UDP ASSOCIATE，不支持 BIND；UDP 只接受控制连接所属客户端 IP 的包、不支持分片，回复的 `BND.ADDR` 为控制连接本地地址。
- **HTTP**：CONNECT 建立隧道并处理客户端提前发送的缓冲数据；普通请求用 `httputil.ReverseProxy` 转发，禁用 keep-alive 防止复用以其他源地址建立的连接，不添加 `X-Forwarded-For`。
- **转发与半关闭**：`relay` 在单个方向 EOF 时对另一端执行 `CloseWrite`，保留另一方向传输；出错时关闭两端解除阻塞。

### 4.5 运维与管理（`mgmt.go`、`main.go`）

- **安装**：`install` 创建 `hepool` 系统用户、安装二进制到 `/opt/he-ipv6-pool`、写入 systemd 单元、配置权限 `root:hepool 0640`、同步 iptables 规则并持久化、重启并确认服务存活。重复执行即升级，保留原配置。
- **沙箱**：systemd 仅授予 `CAP_NET_RAW`，启用 `NoNewPrivileges`、`ProtectSystem=strict`、`ProtectHome`、`PrivateTmp`、`ProtectKernel*`、`RestrictAddressFamilies` 等选项，`LimitNOFILE=65536`。
- **配置来源**：配置文件 + 环境变量（环境变量优先，支持无配置文件启动，适合容器）；`install`/`config` 仅修改显式给出的选项。
- **启动检查**：后台从每个前缀取随机地址并发连接 Cloudflare/Google 的 IPv6 DNS 地址，结果只写日志，不退出、不剔除前缀，避免固定会话 IP 变化。
- **统计与日志**：每 10 分钟输出一次请求统计；`-v` 或 `LOG_LEVEL=debug` 时每请求一行，不记录密码。

### 4.6 交付与发布

- `Dockerfile` 多阶段构建，`--platform=$BUILDPLATFORM` 交叉编译，运行镜像为 `scratch`，静态二进制。
- `compose.yaml` 强制 `network_mode: host`、`cap_drop: ALL` + `cap_add: NET_RAW`、`read_only: true`，并通过 `${VAR:?}` 在必填项缺失时报错。
- `release.yml` 先校验版本号，再运行 `go vet` 与 `go test -race`，交叉编译 7 个平台并生成 `SHA256SUMS`，随后发布 Release 并推送多架构镜像；预发布版本不打 `latest`。

## 5. 质量验证

| 检查项 | 结果 |
|---|---|
| `go vet ./...` | 通过，无输出 |
| `go test -count=1 ./...` | 全部通过：根包 ok 2.482s、`proxy` ok 0.553s、`tunnel` ok 2.696s |
| 文档一致性 | README、`docs/reference.md` 与实现基本一致，未发现矛盾 |
| 遗留标记 | 4 处 `ponytail` 简化说明，无 TODO/FIXME |

## 6. 发现的问题与改进建议

| 编号 | 级别 | 位置 | 问题描述 | 建议 |
|---|---|---|---|---|
| 1 | 中 | `main.go:run` / `mgmt.go:applyEnv` | 环境变量路径未做用户名后缀冲突校验。`mgmt.go` 的 `validate()` 会拒绝含 `-session-`、`-ip-`、`-ttl-`、`-cidr-` 的用户名，但 `run()` 经 `applyEnv` 后只检查非空。若 `PROXY_USER=alice-session-x`，认证时基础用户名会被拆成 `alice`，配置与预期不一致。 | 在 `run()` 中补一次用户名合法性校验（可复用 `validate()` 的规则），并补充测试。 |
| 2 | 低 | `proxy/stats.go:classify`、`tunnel/tunnel.go:probe` | 通过 `strings.Contains(err.Error(), "refused")` 判断连接被拒绝，依赖 gVisor 错误文本；升级 gVisor 后文本变化会影响 SOCKS5 应答码与统计分类。 | 关注 gVisor 版本变更，升级时运行测试；条件允许时改为匹配稳定的错误类型。 |
| 3 | 低 | `proxy/socks5.go:socksAssociate` | 域名目标每个 UDP 包都调用 `tunnel.Resolve` 解析一次，高包率场景存在重复 DNS 开销。 | 增加带 TTL 的解析缓存。 |
| 4 | 低 | `mgmt.go:firewallRules` | `ip := net.ParseIP(host); err == nil && (ip == nil || !ip.IsLoopback())`：host 为域名（如 `localhost`）时 `ip == nil` 成立，会添加端口放行规则。行为偏保守，可接受但可读性一般。 | 显式区分 IP、域名与空主机名三种情况。 |
| 5 | 提示 | `proxy/serve.go` | Accept 失败时固定退避 100ms，非指数退避。 | 当前规模足够；高并发文件描述符耗尽场景可考虑指数退避。 |

## 7. 限制与使用注意

- 仅出 IPv6：目标只有 IPv4 时直接拒绝，不回退直连。
- 不支持 SOCKS5 BIND 与 UDP 分片；UDP 关联使用服务器随机端口，仅适合本机或同一内网。
- 不自动更新 HE 隧道的动态 IPv4 端点。
- 管理命令仅支持 Linux + systemd，不支持 Windows。
- 不要与内核 HE 隧道同时启用，也不要同时运行 Docker 版与 systemd 版实例。
- Docker 部署必须使用 host 网络，bridge 网络下协议 41 会因 conntrack 冲突丢包。

## 8. 后续可执行项

1. 修复问题 1：在 `main.go` 的 `run()` 中校验用户名合法性并补充测试（建议优先）。
2. 视需要将本报告纳入文档索引或 README 的开发者章节。
3. 其余低级别问题可在对应功能迭代时顺带处理。
