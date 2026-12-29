# PostgreSQL Proxy 内核详细设计

```mermaid
flowchart LR
    C["PG 客户端"] --> L["四层 ELB"] --> P["Proxy × N<br/>每节点 4 vCPU / 8 GiB · 单进程"]
    P -->|"查角色和路由"| S["SC"] --> D[("MetaDB")]
    P <-->|"取消映射、订阅"| R[("内部 Redis HA")]
    S -->|"发布失效事件"| R
    P -->|"普通"| A["实例 A · PG 5432"]
    P -->|"池化"| B["实例 A · PgBouncer 6432"] --> A
    P --> X["实例 B · PG / PgBouncer"]
    P -.->|"唤醒事件"| G["本机 Agent"] -.->|"单向上报"| M["管控"]
    G -->|"配置文件、信号"| P
```

## 内核功能清单与目录

基线为 Neon `fa504217c`。编号沿用[内核清单](2026-12-29-neon-proxy-roadmap.md)。本文新增命令、配置和接口均为目标契约。

| 模块 | P0 基础 | P1 增强 | P2 扩展 |
|---|---|---|---|
| [Proxy 元信息管理](#1-proxy-元信息管理) | [1.1 SC 元信息查询](#11-sc-元信息查询)、[1.2 认证与地址缓存](#12-认证与地址缓存)、[1.3 SC 异常处理](#13-sc-异常处理) | [1.4 缓存一致性](#14-缓存一致性) | — |
| [Proxy 服务化](#2-proxy-服务化) | [2.1 进程启动与停止](#21-启动停止与排空)、[2.2 启动参数管理](#22-启动参数与配置文件)、[2.4 进程凭据与证书加载](#24-凭据与证书)、[2.5 升级兼容](#25-参数兼容与版本升级) | [2.3 运行参数热更新](#23-热更新与参数查询) | — |
| [用户接入](#3-用户接入) | [3.1 PostgreSQL 协议与认证](#31-postgresql-协议与认证)、[3.2 网络与实例访问控制](#32-网络与实例访问控制)、[3.3 连接准入与认证保护](#33-连接准入与认证保护) | [3.4 多租户隔离与会话配额](#34-多租户隔离与会话配额) | [3.5 HTTP 与 WebSocket](#35-http-与-websocket-入口)、[3.6 OAuth 令牌认证](#36-oauth-令牌认证) |
| [运维](#4-运维) | [4.1 进程健康与就绪](#41-进程健康与就绪)、[4.2 监控指标与告警事件](#42-监控指标与告警事件)、[4.3 日志、审计与脱敏](#43-日志审计与脱敏)、[4.5 本机管理命令](#45-本机管理命令) | [4.4 租户资源观测](#44-租户资源观测) | — |
| [连接池](#5-连接池) | [5.1 池化入口识别](#51-池化入口识别)、[5.2 PgBouncer 选址与认证](#52-pgbouncer-选址与认证)、[5.3 池故障隔离与取消](#53-池故障隔离与取消)、[5.5 进程启动](#55-pgbouncer-进程启动)、[5.6 参数与配置管理](#56-参数与配置管理) | [5.4 只读池化路由](#54-只读池化路由) | — |
| [管控端到端交互](#6-管控端到端交互) | [6.1 实例开通与登录](#61-实例开通与登录)、[6.2 变更与恢复](#62-变更与恢复)、[6.3 联调验收](#63-联调验收) | — | — |
| [稳定性](#7-稳定性) | [7.1 资源预算与内存治理](#71-资源预算与内存治理)、[7.2 连接与流控](#72-连接与流控)、[7.3 故障恢复](#73-故障恢复) | [7.4 性能优化](#74-性能优化) | — |
| [安全设计](#8-安全设计) | [8.1 安全控制与验证](#81-安全控制与验证) | — | — |

[已具备的功能模块](#已具备的功能模块) · [接口总表](#接口总表) · [端口与协议](#端口与协议) · [开发验收](#9-开发验收)

## 已具备的功能模块

| 模块 | Neon 已具备 | 服务化对接范围 |
|---|---|---|
| 路由管理 | [解析 options 与 SNI](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/auth/credentials.rs#L89)，两者冲突时拒绝登录。[本地缓存与并发控制](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/control_plane/client/cplane_proxy_v1.rs#L409)减少重复取址。[建连失败时按错误类型刷新缓存并重试](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/proxy/connect_compute.rs#L135)。 | 1.1 对接 SC 取址，6.1 通过 Agent 上报唤醒。已断开的会话由客户端重连，Proxy 不重放事务。 |
| Redis 管理 | 内置 Redis 客户端，支持[取消映射注册、续期和查询](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/cancellation.rs#L362)及[失效通知订阅](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/redis/notifications.rs)。认证信息保存在 Proxy 本地，过期后按需回源。 | 1.4 定义 SC 事件，6.3 验证托管服务连接与权限。HA 切换时需额外核验取消目标。 |

只读组分流、共享硬配额、Redis 分片集群和无 Redis 模式不计入开源基线。

### 跨副本取消查询

R1 使用原后端地址和取消令牌，复核来源与目标。无法确认原节点时拒绝，绝不唤醒或转发到新主。

用户在 psql 按 Ctrl+C 或驱动主动取消时，客户端新建短连接。ELB 可以把它交给另一副本。数据库自身的 statement_timeout 不经过这条路径。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as Proxy A
    participant R as Redis
    participant B as Proxy B
    participant PG as 原 PG 或 PgBouncer
    A->>PG: 建立业务连接
    PG-->>A: 原始取消令牌
    A-->>C: 代理生成的 BackendKeyData
    A->>R: 异步登记原地址和令牌
    C->>A: 连接一执行 SQL
    A->>PG: 转发 SQL
    C->>B: 连接二经 ELB 发送 CancelRequest
    B->>R: 查询原连接映射
    R-->>B: 原目标和取消令牌
    B->>B: 复核来源、授权和目标
    B->>PG: 新建连接发送取消包
    PG-->>A: 若取消生效，返回查询取消错误
    A-->>C: 连接一收到 SQLSTATE 57014
```

取消连接不返回查询结果。映射尚未登记、查询已结束或来源校验失败时，取消可能不生效。原版可因访问策略未命中调用 N1，无需重新提交用户密码。

| 接口 | 请求示例 | 返回示例 |
|---|---|---|
| R1 注册 | `SET cancel:1a2b <序列化映射> EX 90` | OK |
| R1 续期 | `EXPIRE cancel:1a2b 630` | 1 成功，0 重新登记 |
| R1 查询 | `GET cancel:1a2b` | 原映射或 nil |

**服务化故障处理**。运行期注册异步执行。Redis 断线时，若本机授权与认证仍有效或 SC 可刷新，允许新登录，取消映射不可用时记录失败。严格配额例外见 3.4。恢复后分批补登存量映射。

漂移 VIP 只作登录地址。支持 HA 取消时 M1/M2 的 route 额外提供 cancel_host、cancel_port 和 backend_generation。cancel_host 必须在映射存活期内稳定指向原 PG 或池进程，不能用漂移 VIP 替代。注册时保存这三项，取消前核对当前代次和原目标，缺失、不一致或无法核实时跳过取消。静态地址示例见 M1/M2。

取消键示例已缩写，实际沿用原随机标识。首次 60 秒后续期，此后每 600 秒续期。

## 接口总表

| 编号 | 调用方向 | 接口 | 状态 |
|---|---|---|---|
| N1–N3 | 原版 Proxy → 控制面 | GET get_endpoint_access_control、wake_compute、endpoints/{endpoint}/jwks | 原版对照，见第 1 节 |
| M1、M2 | Proxy → SC | GET /v1/proxy/access、GET /v1/proxy/routes/{instance_id}/{node_key} | 本地新增 |
| C1 | Agent → Proxy | JSON 文件、SIGHUP、SIGTERM | 信号已有，文件与生产热加载新增 |
| C2、C3 | Agent → 本机 Proxy | GET /v1/config、GET /v1/connections | 新增，只读 |
| U1 | 客户端 → Proxy | PG StartupMessage、SCRAM、CancelRequest | 复用 |
| B1 | 管控 → compute_ctl | POST /configure，spec.pgbouncer_settings | 已有，异步生效 |
| B2 | Compute 本机 → PgBouncer | RELOAD、SHOW CONFIG、SHOW POOLS | 管理控制台已有，自动核验待接入 |
| W1 | Proxy → 本机 Agent | POST /v1/events/wake | 新增本地事件契约 |
| R1、R2 | Proxy → Redis | SET、EXPIRE、GET、SUBSCRIBE | 命令已有，适配 SC 事件 |
| H1–H3 | Agent → 本机 Proxy | GET /v1/status、GET /metrics、GET /v1/ready | 前两项已有，就绪新增 |
| A1 | 本机管理员 → Proxy | Unix Socket + PG 简单查询 | 新增，见 4.5 |
| D1、D2 | 管控 → 托管 Redis | 查询实例详情及 SSL 信息 | 按服务商 API 对接，见 6.3 |
| U2 | 客户端 → Proxy | POST /sql | 原版可选，见 3.5 |

## 端口与协议

以下为目标 Linux 部署。只开放实际启用的链路，状态防火墙允许已建立连接的返回流量。

| 方向与来源 | 目标与端口 | 协议 | 防火墙范围 |
|---|---|---|---|
| 用户 → ELB → Proxy | TCP 5432 → 5432 | PG v3、TLS 协商、CancelRequest | ELB 前端限授权网络，节点仅放行可信 ELB 路径。启用 PROXY v2 时健康检查也须兼容 |
| 用户 → ELB → Proxy，可选 | TCP 443 → 8443 | HTTPS /sql、WSS | 独立监听，TLS 透传。未启用 wss 时不开放 |
| Agent → Proxy | 127.0.0.1:7001 | HTTP 状态、指标、只读配置 | 仅回环，禁外部访问，生产禁用未鉴权 profiling |
| 原 console_redirect → Proxy | 127.0.0.1:7000 | PG 协议内 JSON 回调 | 原版默认绑定回环，SC 模式计划关闭，不对外放行 |
| 管理员 → Proxy、Proxy → Agent | 本机 Unix Socket | PG 管理协议、HTTP 事件 | 文件权限控制，无 TCP 规则 |
| Proxy → SC | TCP 443 | HTTPS | 仅 SC 服务地址 |
| Proxy → Compute | TCP 5432、6432 | PG TLS、取消请求 | 仅授权 PG 和 PgBouncer 地址，按 SC 实际端口及稳定取消目标调整 |
| Proxy、SC → 托管 Redis | TCP 实例返回端口 | Redis RESP over TLS | 仅内部读写域名对应网络，不能假定 SSL 端口固定 |
| 管控 → 托管 Redis API | TCP 443 | HTTPS | 管控网专用，Proxy 无需云 API 权限 |
| 节点 → 内部 DNS | UDP/TCP 53 | DNS | 仅指定解析器。Agent 上报使用已有管控通道，端口按环境确认 |

原版 PG 监听默认 127.0.0.1:4432。5432、8443 是本服务配置示例。管理接口若位于多用户主机，C2/C3 需校验 Agent 令牌或迁至受限 Unix Socket，不能以回环地址替代鉴权。

## 1. Proxy 元信息管理

### 1.1 SC 元信息查询

#### 原版 auth_endpoint 对照

`--auth-backend control-plane`（别名 `cplane-v1`）用 [reqwest HTTP 客户端](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/http/mod.rs#L27) 向 [auth_endpoint 基地址](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/proxy.rs#L815) 追加路径。协议由 URL 决定，原版允许 HTTP，生产要求 HTTPS。三个接口均为 GET，参数位于 URL，响应为 JSON。客户端连接池复用 HTTP 连接。

示例 `--auth-endpoint https://cp.example.internal/proxy`。三个请求均带 `Authorization: Bearer <服务令牌>` 和 `X-Request-ID: <session_id>`。令牌来自 control_plane_token 或环境变量 NEON_PROXY_TO_CONTROLPLANE_TOKEN。session_id 为本次会话 UUID，application_name 为应用名与协议拼接值。以下响应省略可选字段，敏感值已脱敏。

| 原版接口与触发点 | 请求参数 | 服务化对应 |
|---|---|---|
| [get_endpoint_access_control](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/control_plane/client/cplane_proxy_v1.rs#L130) 角色或访问策略未命中 | session_id、application_name、endpointish、role | M1 取角色和路由，本地快照校验来源。原版同一响应填充角色和访问缓存 |
| [wake_compute](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/control_plane/client/cplane_proxy_v1.rs#L272) 地址未命中且通过并发复查 | session_id、application_name、endpointish、可选 options[key] | M1/M2 取址，必要时 W1 上报。原版无需预查休眠状态，命中有效地址直接复用 |
| [endpoints/{endpoint}/jwks](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/control_plane/client/cplane_proxy_v1.rs#L217) JWT 认证规则查询 | 路径中的 endpoint、查询参数 session_id | 扩展认证另行适配。返回密钥集地址、受众及角色规则，密码登录不调用 |

**N1 访问控制**。role_secret 为 SCRAM verifier，空串表示无可用密钥。响应还可含账户、项目、网络阻断标志和分协议建连限速。前端口令不随请求提交。

```http
GET /proxy/get_endpoint_access_control?session_id=703b080a-2534-4c32-a5bf-db0b21bd3001&application_name=psql%2Ftcp&endpointish=cmp1-pooler&role=app_user HTTP/1.1
Host: cp.example.internal
Authorization: Bearer <redacted>
X-Request-ID: 703b080a-2534-4c32-a5bf-db0b21bd3001
```

```json
{
  "role_secret": "<SCRAM verifier>",
  "project_id": "pr1",
  "account_id": "org1",
  "allowed_ips": ["192.0.2.0/24"],
  "block_public_connections": false
}
```

**N2 后端取址**。以下请求复用上述公共头。endpointish 保留 -pooler 后缀，后端端口来自 address。原版 server_name 存在时要求 TLS，缺失时禁用后端 TLS，生产配置应拒绝意外降级。

```http
GET /proxy/wake_compute?session_id=703b080a-2534-4c32-a5bf-db0b21bd3001&application_name=psql%2Ftcp&endpointish=cmp1-pooler HTTP/1.1
Host: cp.example.internal
```

```json
{
  "address": "192.0.2.8:6432",
  "server_name": "cmp1.internal",
  "aux": {
    "endpoint_id": "cmp1",
    "project_id": "pr1",
    "branch_id": "br1",
    "compute_id": "c1",
    "cold_start_info": "warm"
  }
}
```

**N3 JWT 规则**。若启用外部 JWKS，另放行到受信 jwks_url 的 HTTPS 出站。

```http
GET /proxy/endpoints/cmp1/jwks?session_id=703b080a-2534-4c32-a5bf-db0b21bd3001 HTTP/1.1
Host: cp.example.internal
```

```json
{
  "jwks": [
    {
      "id": "rule1",
      "provider_name": "internal",
      "jwks_url": "https://id.example.internal/keys",
      "jwt_audience": "postgres",
      "role_names": ["app_user"]
    }
  ]
}
```

**模式边界**。仅配置 auth_endpoint 不会切换默认的 console-redirect 模式。该模式通过浏览器和 7000 回调取得后端信息。测试特性下 postgres 模式将其解释为 PostgreSQL URL。SC 的路径、响应及唤醒语义不同，不能直接替换原版 URL。

#### 服务化 SC 契约

M1 用于首次合查，M2 用于刷新地址。使用 HTTPS、服务令牌及 X-Request-ID。SC 校验服务身份和实例范围，Proxy 无 MetaDB 密码。

| 参数 | 类型与约束 | 用途 |
|---|---|---|
| instance_id | 小写字母数字，1–128 字符 | 全域唯一，禁止复用 |
| node_key / mode | primary 或 ro1–ro4，direct 或 pooled | 指定成员与入口 |
| role | URL 编码，按原始角色名匹配，仅 M1 | 业务登录角色 |
| route_state / route_version | 0 待恢复、2 可用、5 退役，版本递增 | 仅状态 2 且端口有效时建连 |
| auth | verifier、LOGIN、valid_until、role_version | 登录时复核，不记录 verifier |

**M1 登录合查**（省略认证头，返回 200）

```http
GET /v1/proxy/access?instance_id=cmp1&node_key=primary&mode=pooled&role=app_user HTTP/1.1
Host: sc.internal
X-Request-ID: req-81
```

```json
{
  "route": {
    "instance_id": "cmp1",
    "branch_id": "br1",
    "node_key": "primary",
    "mode": "pooled",
    "target_ip": "192.0.2.8",
    "tls_server_name": "cmp1.internal",
    "port": 6432,
    "route_state": 2,
    "route_version": 8
  },
  "auth": {
    "role_name": "app_user",
    "can_login": true,
    "scram_verifier": "<redacted>",
    "valid_until": null,
    "role_version": 4
  }
}
```

**M2 单独取址**（返回 200）

```http
GET /v1/proxy/routes/cmp1/primary?mode=direct HTTP/1.1
Host: sc.internal
```

```json
{
  "instance_id": "cmp1",
  "branch_id": "br1",
  "node_key": "primary",
  "mode": "direct",
  "target_ip": "192.0.2.8",
  "tls_server_name": "cmp1.internal",
  "port": 5432,
  "route_state": 2,
  "route_version": 8
}
```

#### M1 与 M2 选址

复用完整 Endpoint 作为缓存键的一部分。M1 合查角色与路由，M2 只刷新地址。按实例、节点和池化模式选择目标，主入口使用 VIP。

### 1.2 认证与地址缓存

认证键为实例和角色，路由键为实例、成员和模式。先检查授权再查缓存。同键限制回源并发，取锁后复查。

| 本地缓存 | 键 | 默认过期与回源 |
|---|---|---|
| 访问策略 | 规范化 endpoint | 写入后 4 分钟。原版未命中调 N1 |
| 角色认证 | 规范化 endpoint 与角色名 | 写入后 4 分钟。原版 N1 同时回填访问策略和认证信息 |
| 后端地址 | 完整 endpoint 和 Neon 选项 | 原版空闲 4 分钟。服务化另设绝对期限，未命中调 M1 或 M2 |

新登录需要已过期的凭据时，原版向 Control Plane 查询，服务化路径向 SC 查询。已有连接不重新认证。Redis 只传递失效事件，不存角色 verifier。优先按键合并查询，是否增设二级缓存取决于 SC 回源压测。

### 1.3 SC 异常处理

401/403 服务身份错误告警，业务拒绝返回统一认证失败。404 未登记不唤醒。429、5xx 和网络错误不负缓存，在登录时限内退避。认证过期且 SC 故障时拒绝新登录。

### 1.4 缓存一致性

提交后通知与硬 TTL 双重失效。每键保留最高版本，拒绝过期回填。批量版本校验另行扩展。

#### R2 失效事件契约

R2 收到角色事件清角色缓存，路由事件同时清普通和池化地址。SC 写成功后发布，通知丢失由 TTL 兜底。

R2 订阅示例为 `SUBSCRIBE proxy:px1:invalidate:v1`。事件中的版本按各自业务键递增。

```json
{
  "type": "role_changed",
  "instance_id": "cmp1",
  "role_name": "app_user",
  "role_version": 5
}
```

```json
{
  "type": "route_changed",
  "instance_id": "cmp1",
  "node_key": "primary",
  "route_version": 9
}
```

## 2. Proxy 服务化

### 2.1 启动、停止与排空

Linux 前台运行，Agent 持有子进程句柄。以下为同一 shell 下的演示，生产由 Agent 在 ELB 停止新连接后向指定进程发信号。

```bash
proxy --config /etc/neon/proxy.json &
pid=$!
kill -HUP "$pid"    # Agent 已替换配置文件
kill -TERM "$pid"   # 停止接入，等待存量连接结束
wait "$pid"
```

保留无文件时的原 CLI。文件模式只接受 --config 和路径，禁止混用业务参数。启动配置非法则监听前退出。SIGTERM 后不再接流，排空超时由 Agent 告警，默认不强断。已有 [SIGINT](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/signals.rs) 立即退出，仅用于紧急操作。

### 2.2 启动参数与配置文件

**C1 配置输入（全新一级 JSON）**。Agent 持久化完整 JSON，Proxy 只读。复用 [SIGHUP 处理](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/signals.rs) 和 [CLI 解析器](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/proxy.rs)。原生产入口尚无通用热加载，新增校验和运行时快照切换，不开放配置写 API。以下地址与密钥路径为部署占位值。

```json
{
  "proxy": "0.0.0.0:5432",
  "http": "127.0.0.1:7001",
  "auth_backend": "sc",
  "auth_endpoint": "https://sc.internal/v1/proxy/",
  "tls_cert": "/run/secrets/proxy.crt",
  "tls_key": "/run/secrets/proxy.key",
  "sc_token_file": "/run/secrets/sc.token",
  "redis_url_file": "/run/secrets/redis.url",
  "agent_socket": "/run/neon/agent.sock",
  "pool_id": "px1",
  "policy_file": "/run/neon/access.json",
  "proxy_protocol_v2": "required",
  "scram_thread_pool_size": 2,
  "wake_compute_cache": "size=4000,idle_ttl=4m,absolute_ttl=4m",
  "project_info_cache": "size=10000,ttl=4m,max_roles=10,gc_interval=60m",
  "cancellation_ch_size": 1024,
  "cancellation_batch_size": 8,
  "admin_user": "proxyAdmin",
  "admin_os_user": "proxyadmin",
  "admin_socket_dir": "/run/neon/admin",
  "max_connections": 6000,
  "max_pending": 256,
  "max_cancellations": 64,
  "handshake_timeout_ms": 10000,
  "login_timeout_ms": 30000,
  "rss_high_mib": 5120,
  "rss_low_mib": 4608
}
```

| 静态参数 | 示例及校验 | 作用 |
|---|---|---|
| proxy、http、mgmt | 按需分开监听，管理端口仅回环 | PG、监控、原管理回调（仅 console_redirect） |
| auth_backend、auth_endpoint | sc 为自研目标值，HTTPS | SC 客户端。当前 main 尚无 sc 后端 |
| tls_cert、tls_key、sc_token_file、redis_url_file | 绝对路径，凭据文件限服务身份读取 | 服务证书、密钥及连接凭据 |
| policy_file | 本机只读 JSON 文件 | Agent 下发的入口授权快照，缺失或过期拒绝新登录与取消 |
| admin_user、admin_os_user、admin_socket_dir | proxyAdmin、proxyadmin、绝对路径 | 本机管理角色、允许的操作系统身份及套接字目录 |
| agent_socket、pool_id | 本地 Unix socket、入口唯一标识 | 唤醒及 Redis 频道范围 |
| proxy_protocol_v2 | required 或 rejected | 仅受信 ELB 发送 v2 时设 required，网络层禁止绕过 ELB |
| scram_thread_pool_size | 2 个线程，建议 1–4 | 密码计算，避免占满 CPU |
| wake_compute_cache | 4,000 条，空闲与绝对期限均 4 分钟 | 原版只设 idle_ttl，新增绝对期限防止持续命中永久延长 |
| project_info_cache | 10,000 个目标，角色总容量按每目标 10 个折算，TTL 4 分钟 | 缓存条数不等于内存上限 |
| cancellation_ch_size、cancellation_batch_size | 1,024 和 8，批量不大于队列容量 | 批大小已有，队列上限需接入 |

动态参数及 4U8G 资源预算见第 7.1 节，连接统计接口 C3 见第 7.2 节。

### 2.3 热更新与参数查询

Agent 按任务顺序校验并原子替换同目录文件，发送 SIGHUP。Proxy 串行解析完整配置，动态字段一次生效，静态字段变更或校验失败保留旧快照。Agent 查询 C2，比对期望值并上报。失败恢复上份有效文件。版本顺序由 Agent 维护，Proxy 文件仅保留一级键。

**C2 生效参数**。无请求参数，返回 200。示例为 Agent 将连接上限调到 5000 后的结果。仅返回白名单字段。

```bash
curl -fsS http://127.0.0.1:7001/v1/config
```

```json
{
  "reload_count": 1,
  "last_reload": "applied",
  "max_connections": 5000,
  "max_pending": 256,
  "max_cancellations": 64,
  "handshake_timeout_ms": 10000,
  "login_timeout_ms": 30000,
  "rss_high_mib": 5120,
  "rss_low_mib": 4608
}
```

last_reload 为 initial、applied 或 rejected。拒绝时增加 error_code，例如 restart_required 或 invalid_value，reload_count 仅在成功热加载后递增。信号本身无响应。

### 2.4 凭据与证书

凭据只从受限文件读取。启动时校验证书与私钥配对，错误日志只记字段名和原因码。禁止返回连接串、令牌、verifier、私钥和取消密钥。管理 HTTP 仅向本机受信 Agent 开放。

### 2.5 参数兼容与版本升级

原版入口用 [Clap](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/proxy.rs#L80) 解析命令行，未知选项会导致启动失败。测试特性的 config_path 和 [local_proxy](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/local_proxy.rs#L78) 的文件用于各自认证后端。生产入口的通用 JSON、配置校验命令和热更新均需新增，复用已有类型、默认值和 [SIGHUP 信号](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/signals.rs#L26)。

| 场景 | 冷启动 | 热更新 |
|---|---|---|
| 已登记的废弃字段 | 映射旧名或告警忽略，记录字段名 | 同左，别名和新名冲突则拒绝 |
| 未知字段 | 默认拒绝。仅显式保留的 x_ 扩展字段告警忽略 | 同左，整份校验失败保留旧快照 |
| JSON 损坏、重复键、类型或范围错误、缺必填项 | 非零退出，日志不带值 | 拒绝并报告 invalid_value |
| 监听、认证、证书、凭据、缓存容量、线程数改变 | 按新值启动 | 整份拒绝，报告 restart_required |

**升级容错**。Agent 按目标二进制能力渲染文件，执行 `proxy --check-config /etc/neon/proxy.json`，退出码 0 表示静态校验通过。先灰度再滚动替换。回退时恢复旧二进制及其配套配置。禁止自动丢弃未知安全、身份和限额项。兼容原版无 --config 的节点时仍生成旧 CLI。

## 3. 用户接入

### 3.1 PostgreSQL 协议与认证

U1 解析用户、数据库和 endpoint，TLS 后执行 SCRAM，以业务角色连接后端。模拟失败路径验证 JDBC 兼容。

**U1 普通登录**。客户端信任 CA，ELB 透传 TLS，证书 SAN 包含入口 IP。示例请求和返回如下。

```bash
psql "host=192.0.2.10 port=5432 dbname=postgres user=app_user sslmode=verify-full sslrootcert=/etc/pg/ca.pem options='endpoint=cmp1'" -Atc 'select current_user'
```

```text
app_user
```

### 3.2 网络与实例访问控制

可信入口、来源网段和目标授权先于缓存命中。过期、撤权、NOLOGIN 或缺失凭据拒绝。

**访问策略**。沿用管控下发的授权快照。Agent 原子替换 policy_file 后发送 SIGHUP。策略与运行参数独立更新，策略使用 policy_version，同代不同内容拒绝。当前独享入口以本机 pool_id 匹配 proxy_id，来源取可信 ELB 透传地址。共享节点须另加可信入口标识。新登录及取消每次核验来源和目标，撤权后清缓存并拦截在途回填。旧会话按显式终止策略处理。

```json
{
  "proxy_id": "px1",
  "expires_at": "2030-01-01T00:00:00Z",
  "targets": [
    {
      "instance_id": "cmp1",
      "allowed_cidrs": [
        "192.0.2.0/24"
      ]
    }
  ],
  "policy_version": 7
}
```

### 3.3 连接准入与认证保护

先执行进程保护，再按来源和实例限流。仅口令失败计入认证退避，系统超时单独计数。

握手、业务连接和取消任务分别计数。认证失败对客户端统一返回错误，内部按失败阶段计数。连接预算见 7.2。

### 3.4 多租户隔离与会话配额

按可信入口与实例绑定租户，跨副本配额在认证后申请，失败或断链释放。

普通和池化会话合并计数。跨副本硬配额启用后，无法核实额度时拒绝新增。

#### 共享配额边界

多入口共用 Redis 前增加键前缀和频道 ACL。硬配额恢复核对完成前拒绝新增。

### 3.5 HTTP 与 WebSocket 入口

| 类型 | 实现与端口 | 请求链路 |
|---|---|---|
| 管理 HTTP | [http 监听](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/http/health_server.rs#L23)，默认 127.0.0.1:7001 | Hyper 路由状态、指标和诊断。新增只读管理 API 可挂此监听 |
| 业务 HTTPS 与 WSS | [wss 监听](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/proxy.rs#L410)，原版可选，示例 `--wss 0.0.0.0:8443` | [同端口分流](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/serverless/mod.rs#L418)。Upgrade 进入 PG over WebSocket，POST /sql 进入 SQL over HTTP，OPTIONS 处理预检 |

文件模式启用时增加一级字段 `"wss": "0.0.0.0:8443"`，重启生效。必须配置 TLS 证书。HTTP 请求从 [Neon-Connection-String](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/serverless/http_util.rs#L207) 的 URI 域名首段提取 endpoint，裸 IP 会被拒绝。外层地址可通过 ELB 访问，头内仍用逻辑域名，禁止记录该请求头。HTTP 连接复用池在 Proxy 内，和 Compute 侧 PgBouncer 分开核算。

**U2 查询示例**。使用密码角色，认证值仅示意。SC 客户端和授权适配完成后开放。

```http
POST /sql HTTP/1.1
Host: sql.example.com
Neon-Connection-String: postgresql://app_user:REDACTED@cmp1.db.example.com/postgres
Content-Type: application/json

{
  "query": "SELECT 1 AS n",
  "params": []
}
```

200 响应节选

```json
{
  "rows": [
    {
      "n": 1
    }
  ],
  "rowCount": 1
}
```

### 3.6 OAuth 令牌认证

按需启用。依据 N3 返回的受信规则校验令牌签名、受众、有效期与角色映射，再执行实例授权。禁止令牌校验失败后自动回退口令认证。HTTP 和 WebSocket 需独立设置并发上限。

## 4. 运维

### 4.1 进程健康与就绪

H1 仅检查管理 HTTP 存活。H3 在启动未完成、排空或持续内存压力时返回 503，可接流时返回 200。共享依赖故障单独告警，避免全池重启。

```bash
curl -s http://127.0.0.1:7001/v1/status
# ""
curl -s http://127.0.0.1:7001/v1/ready
```

```json
{
  "ready": false,
  "reason": "draining"
}
```

### 4.2 监控指标与告警事件

H2 返回 Prometheus 文本。监控建连与拒绝、SC 回源、唤醒超时、取消和池化失败。以下为目标指标示例。

```bash
curl -s http://127.0.0.1:7001/metrics
# proxy_admission_rejected_total{reason="connection_limit"} 9
```

### 4.3 日志、审计与脱敏

记录 request_id、阶段、错误码和热加载计数。配置拒绝、排空超时和管理操作进入审计日志，脱敏要求见第 8 章。

### 4.4 租户资源观测

按租户核对配额拒绝和资源用量。指标标签不放角色名、IP 或会话 ID，明细通过受控审计日志查询。

### 4.5 本机管理命令

以下四条命令为本项目自定义，参考 [PgBouncer 管理控制台](https://www.pgbouncer.org/usage.html) 的查询与重载方式，未见 [Neon](https://neon.com/docs/connect/connection-pooling)、[Lakebase](https://docs.databricks.com/aws/en/oltp/projects/connection-pooling) 或其他云厂商将这些具体语法列为标准或最佳实践。

新增本机 PG 协议管理监听，内置账号名由 admin_user 设置，示例为 `proxyAdmin`。其 super 权限仅覆盖 Proxy 管理命令。无需在 SC 或 Compute 建角色，不授予 PostgreSQL SUPERUSER，不转发 SQL，不修改业务角色权限。

| 项目 | 约定 |
|---|---|
| 监听 | 仅 Unix Socket `/run/neon/admin/.s.PGSQL.7002`，7002 是文件名后缀，不监听 TCP。目录 0750，Socket 0660，仅管理组可访问 |
| 身份 | Linux SO_PEERCRED 获取 UID，要求映射到 admin_os_user，PG 用户名精确匹配 admin_user，数据库固定 proxy_admin。任一不符均拒绝。参考 [PostgreSQL peer 认证](https://www.postgresql.org/docs/current/auth-peer.html) |
| 外部接入 | PG、HTTP、WebSocket 业务端拒绝保留的管理用户名。普通账号不能进入管理端。切换前核验保留名冲突 |
| 权限 | 仅支持下列管理语句，拒绝任意 SQL、密钥读取和身份切换。单独保留 4 个管理连接，记录 UID、操作和结果 |
| 旧管理口 | [mgmt](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/control_plane/mgmt.rs#L67) 用 Trust 处理 console_redirect 回调。禁止复用为管理员入口，SC 模式目标为关闭该监听 |

```bash
sudo -u proxyadmin psql -X -h /run/neon/admin -p 7002 -U proxyAdmin -d proxy_admin
```

| A1 请求示例 | 返回示例 | 行为 |
|---|---|---|
| `SHOW PROXY CONFIG;` | max_connections = 6000 | 显示脱敏生效值 |
| `SHOW PROXY CONNECTIONS;` | in_use = 3210 | 返回 C3 统计 |
| `RELOAD PROXY;` | applied 或 restart_required | 同步调用 C1 校验和切换，不写文件 |
| `DRAIN PROXY;` | draining | 停止接收业务连接并排空，等效 SIGTERM，恢复需重启 |

## 5. 连接池

新实例默认在 Compute 侧启动独立 PgBouncer。Proxy 仅选择入口，普通连接与池化连接并存。

| 能力 | 当前代码 | 服务化工作 |
|---|---|---|
| 进程启动与拉起 | [VM 启动项](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute/vm-image-spec-bookworm.yaml#L18)已配置 respawn。[镜像](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute/compute-node.Dockerfile#L2005)包含程序与模板 | 确认目标部署的进程管理者，增加池就绪检查和故障摘流 |
| 参数持久化与重载 | [启动](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute_tools/src/compute.rs#L913)和[重新配置](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute_tools/src/compute.rs#L2096)均可异步更新 INI 并执行 RELOAD | 增加参数校验、生效值核对、失败告警和回退 |
| 池化入口 | 已识别 [`-pooler`](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/types.rs#L66) | SC 发布独立端口，验证 TLS、角色登录与取消 |

### 5.1 池化入口识别

U1 中改为 `options='endpoint=cmp1-pooler'`，仍访问 ELB 5432。认证缓存共用，地址缓存独立。

### 5.2 PgBouncer 选址与认证

M1 或 M2 指定 pooled，使用返回的 TLS 名和端口连接 Compute 同机 PgBouncer，以业务角色访问 PG。

Compute 将 PG 实际 SCRAM verifier 同步到 SC，PgBouncer 从同一角色目录取值，三方盐值和迭代次数必须一致。Proxy 使用前端 SCRAM 获得的密钥材料以业务角色登录。后端认证失败时淘汰该角色缓存并要求重新登录，不保存明文口令。

### 5.3 池故障隔离与取消

池端口缺失时核验普通路由，单池故障不唤醒、不回退普通入口。取消发往原池，事务结束后验证下一客户复用安全。

### 5.4 只读池化路由

后续按成员选择已发布的只读池地址，成员升主后失效。

#### 只读目标约束

cmp1-ro1 选成员，只读组按连接分配。升主时停止新流并处置旧会话，禁止静默改投主库。

### 5.5 PgBouncer 进程启动

VM 由 init 以 postgres 用户执行下列命令，进程退出后自动拉起。已有托管进程时禁止重复启动。

```bash
/usr/local/bin/pgbouncer /etc/pgbouncer.ini
```

容器部署由同一 Pod 内的独立容器托管，使用共享卷里的配置文件。仓库提供路径约定，目标环境需确认容器启动项和重启策略。Proxy 和 compute_ctl 均无需再拉起一份。

```bash
/usr/local/bin/pgbouncer /var/db/postgres/pgbouncer/pgbouncer.ini
```

启动或唤醒后，等待 PG 就绪，核验池参数，再以业务角色通过 6432 执行 `BEGIN; SELECT 1; COMMIT;`。通过后发布池化入口。计划停池前先撤销池化入口并排空，由唯一托管方停止进程，避免自动拉起。

### 5.6 参数与配置管理

B1 复用 [ComputeSpec](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/libs/compute_api/src/spec.rs#L160) 的字符串键值表。下表为[镜像模板](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute/etc/pgbouncer.ini)的初值，生产值按 Compute 预算确定。

| 参数 | 模板值 | 管理要求 |
|---|---|---|
| listen_port | 6432 | 由部署模板固定，与本机管理连接、SC 一致 |
| pool_mode | transaction | 按事务归还后端，验证会话状态隔离 |
| max_client_conn | 10000 | 池前端连接上限，按文件描述符和内存校验 |
| default_pool_size | 64 | 每个数据库与角色组合的默认池大小，需核算所有活跃池 |
| max_prepared_statements | 0 | 默认不启用协议级预备语句跟踪，按驱动验证 |
| auth_type | scram-sha-256 | 由安全模板维护 |
| client_tls_sslmode | disable | 模板初值。生产须校验实际 TLS 策略，阻止明文入口发布 |

连接预算需扣除直连、运维和保留连接。仅设置单池大小无法限制所有池合计占用。

**B1 请求与响应节选**。实际 [POST /configure](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute_tools/src/http/routes/configure.rs) 需携带完整 spec 和 compute_ctl_config，以下仅展示关联字段。

```json
{
  "spec": {
    "pgbouncer_settings": {
      "pool_mode": "transaction",
      "max_client_conn": "2000",
      "default_pool_size": "32"
    }
  }
}
```

```json
{
  "status": "running",
  "error": null
}
```

**B2 生效核验**。[现有实现](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute_tools/src/pg_helpers.rs#L449)将传入键合并到已有文件的 `[pgbouncer]` 段，省略键不会恢复默认值。随后执行 RELOAD，失败只记录日志。B1 返回 running 仅确认 Compute 状态。

VM 本机以池进程所属用户核对，容器使用受控管理凭据。下列命令只读。

```bash
psql -X -h /tmp -p 6432 -U pgbouncer -d pgbouncer -c 'SHOW CONFIG;' -c 'SHOW POOLS;'
```

预期 `SHOW CONFIG` 返回 `default_pool_size = 32`，`SHOW POOLS` 可核对业务池和等待数。服务化需串行变更、校验白名单并保存上次有效配置。可重载项限时核对，需重启项先排空。失败时恢复旧文件并复验，持续不一致时告警并停止发布池化入口。

## 6. 管控端到端交互

### 6.1 实例开通与登录

管控下发配置、维护路由和执行唤醒。Proxy 仅访问 SC、内部 Redis、Compute 与本机 Agent。业务角色始终由 Compute 同步到 SC。

```mermaid
sequenceDiagram
    participant M as 管控
    participant G as Agent
    participant P as Proxy
    participant S as SC
    participant R as 托管 Redis
    participant C as Compute
    M->>R: D1/D2 查询实例与 TLS
    M->>S: 登记路由和实例授权
    M->>G: 下发配置、密钥引用和策略
    G->>P: 预检并启动
    P->>R: AUTH、PING、订阅 R2
    G->>P: H3 查询就绪
    G-->>M: 上报就绪，管控挂载 ELB
    P->>S: 用户登录触发 M1
    S-->>P: 角色、路由和版本
    opt 认证通过且需唤醒
        P->>G: W1 本机事件
        G-->>M: 单向上报
        M->>C: 恢复并补发 configure
        C->>S: Hook 同步角色
        M->>S: 更新就绪路由
        S->>R: 发布角色或路由失效
        R-->>P: R2 通知
        P->>S: M2 刷新地址，角色变化时重做认证
    end
    P->>C: 连接 PG 或 PgBouncer
    P->>R: R1 注册取消映射
```

#### W1 唤醒事件

认证通过且主路由待恢复，或主地址刷新后仍不可达，才提交 W1。同实例合并，100 ms 起指数退避加抖动，单次间隔上限 2 s，总计不超登录时限。

**W1 本机事件**。通过 agent_socket 发送。instance_id 为合并范围，request_id 为幂等键，reason 取 route_pending 或 connect_failed。202 仅表示 Agent 已收件，Proxy 仍通过 M2 检查恢复。Agent 不可用时有限重试并记录失败，禁止直连管控。

```http
POST /v1/events/wake HTTP/1.1
Host: localhost
Content-Type: application/json

{
  "instance_id": "cmp1",
  "request_id": "req-81",
  "reason": "route_pending"
}
```

```json
{
  "accepted": true,
  "request_id": "req-81"
}
```

### 6.2 变更与恢复

| 管控场景 | 任务与完成条件 |
|---|---|
| 实例开通 | 管控为每节点下发 task_id、proxy_id、node_id、目标二进制版本、配置摘要及密钥引用。Agent 持久化任务代次并去重。H3 可接流且测试目标连通后挂载 |
| 参数变更 | 管控生成目标版本支持的一级 JSON。Agent 预检、替换、HUP，轮询 C2 比对生效参数并上报。需重启的参数走滚动替换 |
| Redis 主备切换或凭据变化 | Agent 上报 KV 和订阅状态，必要时管控刷新域名和密钥。验证双副本取消及失效通知，不重启整个接入池 |
| 角色变更 | 网页任务下发 Compute，SQL 直接执行。两条路径经 Hook 更新 SC。SC 提交后通知所有关联入口。SC 成功但 PG 回滚时管控触发对账 |
| 缩容或升级 | 管控校验剩余容量、ELB 摘流，Agent 发 TERM，轮询 C3 等待归零并确认进程退出。超时暂停，按原二进制与配置回退 |

#### 切换与恢复

管控决定是否真正唤醒。切主后刷新地址，仅重试新连接。原会话断链由应用重连。

同一入口的所有副本连接同一内部 Redis。冷启动沿用 KV 失败退出策略。运行时断线保留已建连接，重新订阅后淘汰旧缓存。

### 6.3 联调验收

联调前确认 托管 Redis 实际版本、域名、ACL 与 CA，ELB 源地址传递，宿主机管理员 UID，Agent 事件协议及排空期限。

#### D1 与 D2 托管 Redis 联调

**按 托管 Redis 主备、单个读写域名设计。** Proxy 内嵌 Rust redis 0.29.2 客户端，无需安装或启动 redis-cli。[静态连接](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/redis/connection_with_credentials_provider.rs#L85) 使用普通 redis::Client，KV 走异步多路复用，Pub/Sub 独立长连接。原版 [plain](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/proxy.rs#L932) 指静态凭据，传输是否加密由 URI 决定。另一种 irsa 适配 AWS，不用于 托管 Redis。

| 环节 | 接口与参数 | 使用方 |
|---|---|---|
| D1 查询实例 | 按云项目和缓存实例 ID 查询 | 管控核对状态、网络、读写域名及端口，避开只读地址 |
| D2 查询 TLS | 查询证书状态、域名和端口 | 管控确认已开启加密且证书有效 |
| 数据访问 | `rediss://:ENCODED_PASSWORD@redis.example.internal:6379/0`，ACL 模式按服务支持增加用户名 | Agent 从密钥服务取凭据，URI 密码百分号编码。Proxy 从 redis_url_file 读取，SC 使用独立发布身份 |
| 最小命令集 | AUTH、PING、SET EX、EXPIRE、GET、旧格式 HGET、SUBSCRIBE，SC 使用 PUBLISH | 按目标引擎版本实测，限制键和频道范围 |

**兼容边界**。原版可用 `--redis-auth-type plain --redis-plain <URI>` 验证标准单端点协议。生产需新增文件加载、证书信任链验证及凭据更新后重建两类连接，避免口令出现在命令行。原版[订阅](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/redis/notifications.rs#L15)固定频道 neondb-proxy-ws-updates，仅在 ProxyV1 分支启动，需接入 SC 及 R2 消息格式。Redis Cluster 原生分片需另适配。内部服务若采用私有 API、定制 CA 或特殊鉴权，按实际接口核对。当前未连接目标实例。

## 7. 稳定性

### 7.1 资源预算与内存治理

| 动态参数 | 4U8G 初值 | 动态调整规则 |
|---|---:|---|
| max_connections | 6000 | 单进程 PG TCP 普通与池化合计，1–6000。下调后仅阻止新增，不踢已有连接 |
| max_pending | 256 | 1–512，限制尚未读完 Startup 或 Cancel 的 TCP 连接 |
| max_cancellations | 64 | 1–128，限制在途取消任务，独立于业务槽位 |
| handshake_timeout_ms | 10000 | 100–60000，覆盖 PROXY 头、TLS 及首包 |
| login_timeout_ms | 30000 | 1000–120000，自 accept 起计至后端就绪，必须大于握手超时 |
| rss_high_mib / rss_low_mib | 5120 / 4608 | 0 < low < high < 6144。每秒采样 RSS，到高水位暂停新业务，回落至低水位恢复 |

**资源预算**（设计初值，未经压测）

| 项目 | 上限或预算 | 控制方式 |
|---|---:|---|
| 系统、Agent 与其他预留 | 2 GiB | 节点独占 4 vCPU、8 GiB |
| Proxy cgroup | 6 GiB | 部署层 memory.max，非 Proxy CLI 参数。硬限可能触发 OOM |
| 基础、缓存、分配器 | 1 GiB | 实测热缓存基线，监控 RSS 与 cgroup memory.current |
| 会话及待处理连接 | 3.25 GiB | 暂按每会话 512 KiB、每握手和取消任务 128 KiB 估算 |
| 突发、套接字及安全余量 | 1.75 GiB | cgroup 计费含内核开销，RSS 不能代表全部用量 |
| 进程文件描述符 | 32768 | 启动前设置 nofile，预留 2048 给监听、SC、Redis 等 |

按最大并发计算，6000 × 512 KiB + (512 + 128) × 128 KiB = 3080 MiB。单节点 FD 估算按每业务连接两个、每握手或取消任务两个。上限估算为 2 × (6000 + 512 + 128) + 2048 = 15,328。压测分别测空闲 TLS、短连接、长查询、池化和取消风暴，以实测内存增量、CPU、FD 和登录 p99 中最先达限者下调规格。PgBouncer 在 Compute，万级池客户端目标不等于单个 Proxy 容量。

**组件内存限制与主要占用**

以下为开源默认值的静态分析。条目数、批大小和线程数不能换算为 RSS 硬上限。

| 组件与源码 | 当前限制 | 风险与拟改动 |
|---|---|---|
| [PG 转发](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/pglb/copy_bidirectional.rs#L79) | 两个方向各 1 KiB，6000 条合计约 11.7 MiB | 仅含拷贝缓冲。每连接另有 Tokio 任务、前后端 TLS、协议状态和内核 socket。增加业务与握手计数 |
| [认证缓存](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/cache/project_info.rs#L105) | endpoint 最多约 1 万条，角色缓存全局容量 1 万 × 10 | 不保证每实例只存 10 个角色。策略列表、角色和反向索引大小须实测 |
| [地址缓存](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/config.rs#L119) | 默认 4000 条，空闲 4 分钟，支持绝对 TTL | 热点会持续刷新空闲时间，配置中同时指定绝对 TTL |
| [标识字符串驻留](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/intern.rs#L84) | 静态字符串表，MemoryLimits 为 usize::MAX | 高基数 endpoint、role 等可长期累积。缓存过期不释放驻留项，优先限制未校验标识进入全局表，增加容量监控和可失败插入 |
| [SCRAM](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/scram/cache.rs#L45) | PBKDF2 缓存 100 条，原版哈希线程默认 4 | 线程数不限制排队任务总量，按来源并发及认证时限保护 |
| [取消批队列](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/batch.rs#L164) | BTreeMap 无显式总量上限，[批量默认 8](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/proxy.rs#L170)。cancellation_ch_size 声明为 1024，未接入此队列 | Redis 变慢时积压。新增入队上限、超时与拒绝计数，覆盖注册、续期和查询 |
| [请求日志](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/context/parquet.rs#L177) | 启用 Parquet 上传时使用无界通道 | 上传阻塞会积压，默认不启用。开启前改为有界队列并监控丢弃 |
| [SQL over HTTP](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/binary/proxy.rs#L272) | 请求和结果各 10 MiB，池每目标 20、全局 20000，空闲 5 分钟。[10000 是触发取消的阈值](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/serverless/mod.rs#L143) | 可选入口，默认关闭。开启前增加请求并发和总字节预算，池容量不等于并发上限 |

**实测方法**。分别采集启动、热缓存、空闲 TLS、活跃查询、Redis 延迟和高基数登录后的 RSS、jemalloc allocated/resident、cgroup memory.current 与 memory.stat 的 sock。按 500、2000、4000、6000 会话阶梯加压，以相邻阶梯内存差除以会话增量估算单连接成本。释放连接后复测驻留量。原 512 KiB 是预算占位值，尚无数据支持把某个组件定为最大占用者。

### 7.2 连接与流控

连接计数在进程内原子执行。accept 后先占 pending，首包解析后转入业务或取消槽位。业务槽位在认证前获取，贯穿后端建连与数据转发。拒绝时返回 SQLSTATE 53300 并关闭，首包未解析时直接断开。任务超时、异常和正常结束均由 RAII 释放。取消不占业务额度，但仍受首包限额和独立取消上限保护。老连接保留超时快照。RSS 采样失败时保留上次状态并告警。

**C3 进程资源**。无请求参数，返回 200。in_use 包含认证中及已建立会话，pending 和 cancelling 独立计数。rejected_total 为进程启动后累计值。

```bash
curl -fsS http://127.0.0.1:7001/v1/connections
```

```json
{
  "max_connections": 5000,
  "in_use": 3210,
  "pending": 18,
  "cancelling": 2,
  "rss_mib": 2416,
  "memory_pressure": false,
  "draining": false,
  "rejected_total": 9,
  "reload_count": 1
}
```

### 7.3 故障恢复

按故障域验证退避、限流、恢复和存量连接保护。以下为验收目标，尚无实测结论。

| 优先级 | 场景与指标 | 优化及验收 |
|---|---|---|
| P0 内存 | 分别测试空闲 TLS、转发、短连接、高基数角色。观察 RSS、堆、socket、驻留表和 FD | 限制未验证标识驻留，取消和日志队列设上限。循环加压与释放后检查常驻内存是否持续增长 |
| P0 连接保护 | 测试首包超时、认证失败、满连接和断链，统计各阶段槽位、拒绝、等待时长 | 分开限制握手、业务和取消，所有退出路径归还额度。满业务槽位时已建立会话可继续执行和取消 |
| P0 流控 | 分来源、实例测登录突发及同一目标并发唤醒，记录请求量、SC 实际调用量、排队长度 | 本地限流、同键合并、总并发上限和有限退避。SC 故障不计口令失败，恢复后不集中全量刷新 |
| P0 故障恢复 | 注入 SC 超时、Redis 断线、VIP 倒换、节点排空，观察错误率、恢复时间与队列峰值 | 限制在途请求和重试总时长，隔离依赖故障。校验无串租、无错误取消及无事务重放 |

### 7.4 性能优化

| 优先级 | 场景与指标 | 优化及验收 |
|---|---|---|
| P1 登录性能 | 对比直连、Proxy 冷缓存与热缓存、池化连接，分段测 TLS、SCRAM、SC、后端握手 p50/p95/p99 | 先定位 CPU 热点、锁等待和回源次数，再比较 TLS 恢复、线程数与缓存容量。认证通过后才能唤醒 |
| P1 转发性能 | 固定 SQL、数据量、并发及 TLS 设置，对比吞吐、CPU、上下文切换和尾延迟 | 单变量调整双向缓冲区和批大小。收益与每连接内存同步评估，HTTP 单独限并发和总字节 |

每轮记录构建版本、配置、节点规格、负载和稳态时长。以同机同负载基线对比，至少重复三轮。发布前确定可接受的延迟、拒绝率和恢复目标，不以 6000 连接估算代替验收结果。

## 8. 安全设计

### 8.1 安全控制与验证


| 工作项 | 开发要求 | 验收 |
|---|---|---|
| 端口与信任边界 | 按端口表默认拒绝非必要入站。7000 仅原回调，7001 仅本机，禁外部 profiling。PROXY v2 仅信任指定 ELB | 普通用户不能访问管理命令。未授权来源、缺少可信入口或失效策略均拒绝 |
| 认证与抗滥用 | 密码入口使用 [SCRAM-SHA-256](https://www.postgresql.org/docs/current/auth-password.html)，拒绝 MD5 与明文回退。模拟失败路径对齐 4096 次迭代，真实角色遵循 verifier 参数。分阶段超时、报文限长、限流和统一错误 | JDBC、psql 覆盖正确与错误口令、不存在角色、过期、NOLOGIN、改密及撤权。HTTP 密码仅允许经 TLS 传输 |
| 链路加密 | PG 前端强制 TLS，后端、SC 与 Redis 校验证书链和服务名。TLS 私钥只读，禁用生产 TLS 密钥日志 | 业务登录拒绝明文，错误 CA、证书过期或主机名不符均失败，不降级重试 |
| Redis 与 SC 凭据 | 管控仅存密钥引用，优先使用工作负载身份取密。Agent 写入受限 tmpfs，目录 0700、文件 0600，属主为 Proxy 运行用户。JSON 仅存路径，进程内构造连接 | 密码、令牌、完整 URI 不进入 argv、普通配置、日志、指标或 API。Proxy 仅有取消键和订阅权限，SC 单独持有发布身份。禁用生产 core dump |
| 密钥变更 | Agent 原子替换文件，滚动重建 KV、订阅和 SC 客户端。验证新连接后撤销旧凭据，失败时恢复仍有效的前一版本 | 新旧凭据切换后验证跨副本取消与失效通知。禁止凭据失效后无限重试 |
| 日志与审计 | 改造[原错误体日志](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/proxy/src/control_plane/client/cplane_proxy_v1.rs#L511)，仅记录状态码、阶段和请求 ID。清理 [PgBouncer 管理连接串日志](https://github.com/neondatabase/neon/blob/fa504217c61bbcaf5c512d75830564541f917f8f/compute_tools/src/pg_helpers.rs#L472)。屏蔽 Authorization、Neon-Connection-String、verifier 及取消令牌 | 使用测试标记值触发错误，检查日志、管理查询、诊断输出和任务回执均无泄漏 |
| 共享租户与取消 | 对登录、缓存命中、取消和策略变更复核可信入口与实例归属。未经认证不触发唤醒 | 两个租户同名库和角色互换 endpoint、撤权或切主后均不得越权 |

## 9. 开发验收

首个开发单元使用现有 control-plane 后端验证文件启动、热调连接上限、连接计数及 C2/C3。随后接入内存保护、超时和 SC 客户端。SC 目标配置须在相应后端完成后使用。

| 范围 | 必测场景 |
|---|---|
| 管理 | 合法本机 UID 登录，普通账号和远程同名账号拒绝，明文凭据不出现在日志与查询结果 |
| 托管 Redis | 验证 TLS、ACL、写入续期、跨副本订阅与主备切换。模拟 Redis 超时验证队列上限 |
| 配置 | 原 CLI 回归，文件启动，未知字段与越界拒绝，静态字段变更拒绝，兼容字段告警、错误字段拒绝，动态变更无断链 |
| 资源 | 并发争用最后一个槽位，下调不踢连接，满载仍可取消，认证失败及中断无计数泄漏，RSS 高低水位恢复 |
| 连接池 | 冷启动、进程退出拉起、重载失败、重启后参数持久化、回退及仅池端口异常 |
| 集成 | 同名角色跨实例隔离、撤权、唤醒超时、VIP 切换、跨副本取消、Redis 断线、池化事务隔离及排空 |
