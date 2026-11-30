VS Code 仓库中唯一的 Rust 代码位于 `cli/` 目录：一个名为 `code-cli` 的独立 crate，编译产出随产品分发的 `code` 二进制。它不是桌面编辑器的附属品，而是三个关键角色的统一载体——**桌面版启动器**（`code` 无子命令时拉起 Electron 主程序）、**远程隧道主机**（`code tunnel` 把本机 VS Code Server 暴露给 vscode.dev）、以及**独立 Web 服务器**（`code serve-web`）。本页剖析该 crate 的工程形态、命令面、隧道主链路、RPC 协议与 TS 主体的集成点。

Sources: [Cargo.toml](cli/Cargo.toml#L1-L97), [lib.rs](cli/src/lib.rs#L1-L28)

## 工程形态：crate 布局与构建配置

`code-cli` 采用单 lib + 单 bin 的扁平结构：库根 `src/lib.rs` 按职责划分模块——`commands`（子命令实现）、`tunnels`（隧道子系统）、`auth`/`update_service`/`self_update`（凭据与更新）、`rpc`/`json_rpc`/`msgpack_rpc`（RPC 框架）、`singleton`（进程单例）、`desktop`（桌面版本管理）。代码注释明确指出这是"随时间把导出面收拢进一个公共 CLI"的过渡形态。

Sources: [lib.rs](cli/src/lib.rs#L1-L28), [commands.rs](cli/src/commands.rs#L1-L25)

构建配置体现了"分发二进制"的严苛要求：release profile 使用 `opt-level = "z"`（按体积优化）、`strip = true`、`lto = "fat"`、`codegen-units = 1`，将二进制压到最小。`.cargo/config.toml` 为 Windows 目标追加 `+crt-static` 静态 CRT 与 `/CETCOMPAT`（Intel CET 影子栈强制）链接参数——x64 平台额外启用 CET 兼容，ARM64 因不支持而排除。

Sources: [Cargo.toml](cli/Cargo.toml#L83-L97), [config.toml](cli/.cargo/config.toml#L1-L7)

`build.rs` 在编译期完成三件事：检查所有源文件的 MIT 版权头、应用构建环境变量、注入 Windows 版本资源；还有一个针对性修复——Windows 主线程默认 1 MiB 栈，而 `#[tokio::main]` 在该线程上驱动整个异步运行时，debug 构建未折叠的嵌套 async 状态机会导致 `code tunnel` 启动即栈溢出，因此 debug 构建强制 `/STACK:8388608` 对齐 Unix 的 8 MiB 默认值。

Sources: [build.rs](cli/build.rs#L26-L48)

依赖选型上，异步运行时是全量 tokio（带 `process`、`signal`、`net` 等 feature），CLI 解析用 clap 4 derive，隧道能力来自微软官方 `dev-tunnels` crate（固定 git rev），凭据存储用 `keyring`（Windows 凭据管理器/macOS 钥匙串/Linux Secret Service 或内核 keyutils）。Rust 工具链要求见 `CONTRIBUTING.md`：生产构建用 MSFT 内部工具链 `ms-prod-1.97`，本地 OSS 构建用上游 `1.97.0`（`cargo +1.97.0 build --release --locked`）；Windows 需经 vcpkg 安装 OpenSSL（隧道密钥交换依赖，待 Basis 客户端全面支持 ED25519 后可移除）。

Sources: [Cargo.toml](cli/Cargo.toml#L10-L40), [CONTRIBUTING.md](cli/CONTRIBUTING.md#L9-L35)

## 常量注入：编译期产品信息管道

CLI 的产品身份（版本号、质量通道、更新服务地址、文档 URL、Windows 互斥锁名）全部通过 `option_env!` 在编译期注入，缺省回退到 OSS 值。这意味着 CI 打包 stable 版时由流水线设置 `VSCODE_CLI_VERSION`、`VSCODE_CLI_QUALITY` 等环境变量，同一份源码即可产出 Code-OSS / Insiders / Stable 不同的二进制。其中两个常量定义了隧道协议的核心契约：控制端口 `CONTROL_PORT = 31545` 与 agent host 端口 `AGENT_HOST_PORT = 31546`，以及 `PROTOCOL_VERSION = 6`——其注释完整记录了 v1 到 v6 的演进（v2 双向压缩、v3 连接令牌改为隧道 ID 的 SHA256、v4 取消长度前缀、v5 暴露 agent host 连接、v6 新增基于注册表的端点选择路由）。

Sources: [constants.rs](cli/src/constants.rs#L14-L44), [constants.rs](cli/src/constants.rs#L60-L120)

## 命令面：clap 派生的双形态入口

二进制入口 `bin/code/main.rs` 以 `#[tokio::main]` 启动，但把命令 future 装箱为 `LocalBoxFuture` 再轮询——这是配合 build.rs 栈修复的手法，让深调用链的 future 构造不占主帧。参数解析首先尝试旧版语法兼容（`try_parse_legacy`），随后依据 `is_integrated_cli()`（是否嵌入在产品内）选择 `IntegratedCli` 或 `StandaloneCli` 两种 clap 结构，二者共享 `CliCore`，仅 Standalone 额外提供 `update` 自更新子命令。

Sources: [main.rs](cli/src/bin/code/main.rs#L27-L59), [args.rs](cli/src/commands/args.rs#L90-L165)

子命令枚举揭示了 CLI 的完整职责清单：`Tunnel`（隧道）、`ext`（扩展管理）、`Status`（诊断）、`Version`（桌面版本切换）、`ServeWeb`（本地 Web 版）、`CommandShell`（隐藏命令，在进程 stdin/stdout 上跑控制服务器，供 SSH 场景复用）、`Agent`（agent host 会话管理）。每个变体在 `main.rs` 的 match 中映射到 `commands/` 下对应模块。

Sources: [args.rs](cli/src/commands/args.rs#L166-L198), [main.rs](cli/src/bin/code/main.rs#L68-L175)

`code` 不带子命令时走 `start_code` 路径：先由 `PreReqChecker` 校验平台，再经 `desktop::CodeVersionManager` 解析用户请求的版本（默认/commit/路径三种 `RequestedVersion`），定位可执行文件后以子进程方式启动桌面编辑器——若本地未安装则调用 `prompt_to_install` 引导下载。这就是 VS Code 官网安装的精简 `code` 命令与完整桌面版解耦的机制。

Sources: [main.rs](cli/src/bin/code/main.rs#L204-L238), [version_manager.rs](cli/src/desktop/version_manager.rs#L22-L60)

`Tunnel` 子命令自身的运维面也很完整：`prune`（清理未运行 server）、`kill`/`restart`/`status`（进程管理）、`rename`/`unregister`（隧道元数据）、`user`（登录/登出）、`service`（系统服务）、`forward`（端口转发内部命令）。

Sources: [args.rs](cli/src/commands/args.rs#L1080-L1120)

## 隧道主链路：`code tunnel` 的完整生命周期

整条链路可以概括为：**取单例锁 → 建/复用 Dev Tunnel → 在隧道上开控制端口 → 等 vscode.dev 客户端接入 → 按需下载并拉起 VS Code Server → 桥接数据流**。`commands/tunnels.rs::serve` 是编排入口：先按需创建 `SleepInhibitor`（防止系统休眠中断隧道），执行许可条款确认，把 CLI 参数转换为 `CodeServerArgs`，随后进入 `serve_with_csa`。

Sources: [tunnels.rs](cli/src/commands/tunnels.rs#L448-L465)

```mermaid
flowchart TD
    A["code tunnel serve"] --> B["legal::require_consent 许可确认"]
    B --> C["acquire_singleton<br/>FileLock + 本地套接字"]
    C -->|已有实例| D["singleton_client<br/>作为客户端转发请求"]
    C -->|获得锁| E["DevTunnels::start_new_launcher_tunnel<br/>创建/复用隧道, 同步协议标签"]
    E --> F["serve control_server<br/>tokio::select! 主循环"]
    F --> G["CONTROL_PORT 31545<br/>msgpack RPC 控制通道"]
    F --> H["AGENT_HOST_PORT 31546<br/>agent host 连接"]
    G -->|serve 方法| I["ServerBuilder<br/>下载/复用 VS Code Server"]
    I --> J["ServerBridge<br/>桥接 server 套接字与隧道"]
    F -->|Respawn| K["以相同参数重启自身<br/>(自更新后)"]
    F -->|Restart| E
    F -->|Exit / Ctrl+C| L["关闭隧道"]
```

`serve_with_csa` 的循环结构值得注意：它先通过 `acquire_singleton` 尝试成为单例，若已有隧道在跑则降级为客户端（并警告"命令行参数在现有隧道退出前不会生效"）；成为单例后进入 `loop`——每轮创建隧道、运行控制服务器，根据返回的 `ServerTermination.next` 决定继续（`Restart`，如隧道失联）、退出（`Exit`）或以相同参数重启自身进程（`Respawn`，自更新后二进制已换名）。

Sources: [tunnels.rs](cli/src/commands/tunnels.rs#L570-L705)

### 单例机制

`singleton.rs` 用文件锁实现进程互斥：锁文件内容记录监听套接字路径与持有者 PID。`acquire_singleton` 打开锁文件后尝试 `FileLock::acquire`——抢到锁的一方启动 `SingletonServer` 监听本地套接字；未抢到的一方从锁文件读出套接字路径，作为客户端连上现有实例。端口转发的内部命令复用同一机制但使用独立锁文件，保证单机上所有转发请求汇聚到一个宿主进程，否则请求可能被路由到未转发该端口的进程而失败。

Sources: [singleton.rs](cli/src/singleton.rs#L35-L70), [tunnels.rs](cli/src/commands/tunnels.rs#L476-L483)

### Dev Tunnels 集成

`dev_tunnels.rs` 封装了微软 Dev Tunnels REST 服务。`tunnel_management_client` 构造管理客户端时注入三个关联头：`x-tunnels-vscode-session-id`、`x-tunnels-vscode-client-operation-id`、`x-tunnels-vscode-client-request-id`——前两者优先读取桌面端透传的 `VSCODE_TUNNEL_SESSION_ID` / `VSCODE_TUNNEL_OPERATION_ID` 环境变量用于遥测串联，缺失时回退为进程内 UUID。这与 `CONTRIBUTING.md` 中的"隧道请求关联"规范一一对应。

Sources: [dev_tunnels.rs](cli/src/tunnels/dev_tunnels.rs#L43-L87), [CONTRIBUTING.md](cli/CONTRIBUTING.md#L93-L103)

`start_new_launcher_tunnel` 体现"幂等复用"策略：优先从持久化状态加载既有隧道（`PersistedState`），名字不匹配则重命名；没有则生成新名（可用 `--random-name`）创建。随后同步协议版本标签（`protocolv6`，客户端据此识别能力）、删除不在保留列表中的端口（默认只留 31545/31546）、清理残留 endpoints，最后以 `RelayTunnelHost` 身份连接隧道中继，返回可操作的 `ActiveTunnel`。

Sources: [dev_tunnels.rs](cli/src/tunnels/dev_tunnels.rs#L601-L677)

### 控制服务器主循环

`tunnels/control_server.rs::serve` 是隧道进程的心脏。它先在隧道上直接注册两个端口（`add_port_direct`），然后进入 `tokio::select!` 多路等待：关机信号（Ctrl-C、父进程退出、可执行文件被卸载）、Respawn 信号、端口转发请求、agent host 连接、以及控制端口上的客户端接入。每个新客户端连接被 spawn 成独立任务，走 `serve_stream` 处理。

Sources: [control_server.rs](cli/src/tunnels/control_server.rs#L196-L330)

### 连接令牌的派生

隧道建立后，CLI 不要求用户输入连接令牌，而是把隧道 ID 做 SHA-256 再 Base64URL 编码（前缀 `-` 时补 `a` 规避参数解析问题）作为 server 的 `--connection-token`。协议 v3 起客户端也用相同算法推导，双方无需额外分发。

Sources: [tunnels.rs](cli/src/commands/tunnels.rs#L533-L546), [constants.rs](cli/src/constants.rs#L24-L33)

## 控制服务器：msgpack RPC 方法面

客户端与 CLI 的控制通道是一条 msgpack-RPC 流。`make_socket_rpc` 基于通用 `RpcBuilder` 注册方法——该构建器是**传输无关**的，`Serialization` trait 抽象编解码（此处 `MsgPackSerializer` 基于 `rmp-serde`），方法分三类：`register_sync`（同步）、`register_async`（异步）、`register_duplex`（携带 N 条并行字节流的双方通信）。这个抽象同时服务于隧道协议、单例通信与 JSON-RPC 场景。

Sources: [control_server.rs](cli/src/tunnels/control_server.rs#L385-L404), [rpc.rs](cli/src/rpc.rs#L39-L56), [msgpack_rpc.rs](cli/src/msgpack_rpc.rs#L21-L46)

注册的方法面即"隧道上的远程管理 API"，除 `ping`/`gethostname` 外全部先过 `ensure_auth` 鉴权：

| 方法 | 类型 | 用途 |
|---|---|---|
| `serve` | async | 核心：按客户端要求的 commit/quality 启动或复用 VS Code Server |
| `update` | async | 通知自更新，返回新版本并请求 Respawn |
| `servermsg` | sync | 客户端→server 的消息转发入口 |
| `callserverhttp` | async | 经由已连接 server 代理 HTTP 请求 |
| `forward` / `unforward` | async | 动态增删隧道转发端口 |
| `spawn` / `spawn_cli` | duplex | 在远端以三条流（stdin/stdout/stderr）拉起进程或 CLI |
| `fs_stat`/`fs_read`/`fs_write`/`fs_rm`/`fs_mkdirp`/`fs_readdir`/`fs_rename`/`fs_connect` | sync/duplex | 远端文件系统原语（扩展安装、local download 等依赖） |
| `net_connect` | duplex | 打开到远端 host:port 的 TCP 流 |
| `get_env` / `sys_kill` | sync | 读取环境变量 / 结束进程 |
| `challenge_issue` / `challenge_verify` | sync | 鉴权握手 |
| `prune` / `acquire_cli` | sync/async | 清理旧 server / 下载 CLI 到缓存 |

Sources: [control_server.rs](cli/src/tunnels/control_server.rs#L403-L559)

### 鉴权：挑战-应答状态机

每个连接维护 `AuthState` 三态机：`WaitingForChallenge`（可选携带令牌）→ `ChallengeIssued` → `Authenticated`。服务端发起挑战，客户端须用 `vsda` 签名应答；OSS 构建无 `vsda` feature 时回退为"SHA-256(challenge) 的 Base64URL"对称验证——安全性依赖隧道本身的用户级访问控制而非算法强度，产品构建则以 `vsda` 做非对称签名。

Sources: [control_server.rs](cli/src/tunnels/control_server.rs#L99-L111), [challenge.rs](cli/src/tunnels/challenge.rs#L1-L43)

### 用户侧凭据：设备码 OAuth + 系统密钥环

隧道创建需要 GitHub 或 Microsoft 账号令牌。`auth.rs` 实现标准 **OAuth 设备码流**：向提供商的 device-code 端点注册，提示用户在浏览器输入 `user_code`，随后轮询令牌端点直至授权完成或过期。令牌刷新逻辑对两家提供商做了统一抽象（`AuthProvider` 枚举持有各自的 client_id、端点与默认 scope：GitHub 为 `read:user read:org`，Microsoft 为 Dev Tunnels 一方应用 ID 加 offline_access）。

Sources: [auth.rs](cli/src/auth.rs#L50-L95)

存储层用 `keyring` crate 写入操作系统密钥环（凭据分片存储，`keyring::Entry` 按 index 命名），并针对"Linux 上密钥环通信可能无限阻塞"的现实问题提供线程化变体 `ThreadKeyringStorage`；测试与 CI 可用 `VSCODE_CLI_USE_FILE_KEYCHAIN` 回退到文件存储。日志中仅打印"Found token in keyring"级别的踪迹，不落令牌明文。

Sources: [auth.rs](cli/src/auth.rs#L195-L345), [auth.rs](cli/src/auth.rs#L575-L630)

## VS Code Server 的下载与托管

控制服务器收到 `serve` 调用后的完整流程由 `handle_serve` 驱动：合并客户端指定的 `connection_token` 与扩展列表 → 确认 agent host 监理进程就绪（协议 v6 前的老 server 依赖桥接参数发现它，新 server 走共享注册表）→ `ServerParamsRaw::resolve` 确定目标 release（客户端可指定 commit 以匹配其版本，`use_local_download` 时下载流量经客户端代理）→ 获取或启动 server。

Sources: [control_server.rs](cli/src/tunnels/control_server.rs#L805-L908)

`ServerBuilder` 的复用逻辑是性能关键：`get_running` 先读 pidfile 并用 `sysinfo` 验证进程存在性（必要时回扫进程表回填 pid），再从 server 日志解析出其监听的套接字或端口——命中即直接复用已有 server 进程。未命中则 `setup` 全新安装：经 `UpdateService` 获取下载流 → 带进度条下载到临时目录 → `unzip_downloaded_release` 解压 → 运行 server 入口脚本 `--version` 做完整性检查 → 缓存入 `DownloadCache`（LRU 策略，目录名由 quality + commit 组成）。若启动因疑似损坏而异常退出，还会自动 `evict` 缓存后允许客户端重试。

Sources: [code_server.rs](cli/src/tunnels/code_server.rs#L397-L530), [paths.rs](cli/src/tunnels/paths.rs#L33-L50)

Server 进程通过 **Unix 域套接字 / Windows 命名管道**（`async_pipe` 模块抹平差异）监听，而非 TCP——这避免了端口冲突与未授权访问。`ServerBridge` 把套接字字节流与隧道连接桥接起来：上行方向解码客户端消息（可选 gzip 解压）写入 server，下行方向由后台任务把 server 输出经 `ServerMultiplexer`（按 `socket_id` 复用多条客户端连接）推回。协议 v2 的双向压缩、v4 的取消长度前缀都实现在这条桥上。

Sources: [server_bridge.rs](cli/src/tunnels/server_bridge.rs#L12-L64), [control_server.rs](cli/src/tunnels/control_server.rs#L908-L955)

### 磁盘布局

所有持久化状态收敛在 `LauncherPaths`：根目录默认 `~/.vscode-oss/cli`（产品构建由 `VSCODE_CLI_DATA_FOLDER_NAME` 覆盖为 `.vscode`），带从旧 `~/.vscode-cli` 的迁移逻辑与 `VSCODE_PORTABLE` 便携模式支持。其下有 `servers/`（下载的 server 缓存）、`cli/`（CLI 自身缓存）、隧道锁文件、服务日志等。远端机器上 server 的运行时数据则落在 `SERVER_DATA_PARENT_DIR`（`.vscode-server-oss`），该常量刻意与 SSH `command-shell` 入口使用的目录对齐，避免本地与远端进程竞态在不同目录。

Sources: [state.rs](cli/src/state.rs#L150-L230), [constants.rs](cli/src/constants.rs#L110-L120)

## 系统服务化与端口转发

`code tunnel service install` 把隧道注册为系统服务。`service.rs` 定义两个 trait 实现跨平台抽象：`ServiceContainer`（服务运行体）与 `ServiceManager`（register/unregister/run/show_logs/is_installed），并按 `cfg(target_os)` 导出对应实现——Windows 用 Windows 服务（`service_windows`）、Linux 用 systemd 单元（`service_linux`）、macOS 用 launchd（`service_macos`）。`log` 子命令通过 `tailf` 持续输出 `tunnel-service.log` 尾部。

Sources: [service.rs](cli/src/tunnels/service.rs#L17-L60)

端口转发是隧道的附加能力：`PortForwardingProcessor` 以 mpsc 队列接收 `forward`/`unforward` RPC 请求，主循环 `process` 后调用 `ActiveTunnel` 的端口操作落到 Dev Tunnels 服务；`forward` 内部命令则从 stdin 逐行读 JSON 端口请求，配合单例锁让多进程的转发意图汇聚到单一宿主隧道进程。

Sources: [port_forwarder.rs](cli/src/tunnels/port_forwarder.rs#L20-L55), [tunnels.rs](cli/src/commands/tunnels.rs#L476-L530)

## 与 TypeScript 主体的集成

桌面端与 CLI 的耦合点收敛在 `src/vs/platform/remoteTunnel/node/codeTunnelCliProcess.ts`。`resolveTunnelCommandLocation` 按平台推导安装目录下 `bin/code-tunnel(.exe)` 的绝对路径（Windows 因版本化更新布局不同而多回退两级目录）。开发模式下（`isBuilt === false`）直接 `cargo run` 于 `cli/` 目录并注入 `RUST_BACKTRACE=1`——Rust 源码改动无需重新打包即可被桌面端联调；进程停止采用"宽限 5 秒后升级 SIGKILL"的策略，防止不响应终止信号的 CLI 卡死调用方。

Sources: [codeTunnelCliProcess.ts](src/vs/platform/remoteTunnel/node/codeTunnelCliProcess.ts#L31-L120)

反向通道是 `machine_status`：CLI 把隧道连接状态以 JSON 打到 stdout，由 TS 侧 `tunnelProcessCoordinator` 消费并驱动 Remote Indicator UI；`serve_with_csa` 开头的 `machine_status::set_stdout_enabled(gateway_args.machine_status)` 即该能力的开关。换言之，CLI 与 TS 之间的契约由三部分构成：**stdout JSON 状态流 + 子进程生命周期 + 隧道上的 msgpack 协议**，全程无 Node API 依赖。

Sources: [tunnels.rs](cli/src/commands/tunnels.rs#L586-L589), [tunnelMachineStatus.ts](src/vs/platform/remoteTunnel/common/tunnelMachineStatus.ts#L1-L30)

## 实践指引：构建、测试与调试

```mermaid
flowchart LR
    A["rustup toolchain install 1.97.0"] --> B["Windows: vcpkg install<br/>openssl:x64-windows-static-md"]
    B --> C["cargo +1.97.0 build<br/>--release --locked"]
    C --> D["cargo +1.97.0 test --release --locked<br/>--test tunnel_service --test agent_tunnel"]
    D --> E["桌面联调: VS Code 非构建版<br/>自动 cargo run 拉起 CLI"]
```

日常验证三个层次：单元与集成测试位于 `cli/tests/`（`tunnel_service.rs` 是 Windows 专属的栈深度回归测试——它以 release profile 启动 `tunnel service internal-run`，把所有代理环境变量指向本地拒绝服务器，断言进程在认证请求发出前不因 1 MiB 栈溢出而崩溃）；CI 侧 `cli-compile.yml` 为每个目标三元组执行 sccache 缓存的 `cargo clippy` 与构建，Linux musl 目标走 vscode-sysroot 交叉工具链；端到端联调时用 `VSCODE_CLI_OVERRIDE_SERVER_PATH` 指向本地开发的 server 启动器，跳过下载环节。

Sources: [tunnel_service.rs](cli/tests/tunnel_service.rs#L1-L92), [cli-compile.yml](build/azure-pipelines/cli/cli-compile.yml#L1-L100), [CONTRIBUTING.md](cli/CONTRIBUTING.md#L86-L91)

CI 打包产物与 gulp 管道、多平台签名的关系属于构建发布范畴，详见 [CI/CD 与发布流水线：Azure Pipelines 与多平台打包签名](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)。

## 小结

`cli/` 目录是 VS Code "轻客户端 + 远端计算"战略的 Rust 落点：以单文件二进制承载启动器、隧道主机与 Web 服务器三重身份，用 tokio 驱动 `select!` 事件主循环，用传输无关的 RPC 框架对齐桌面协议，用 Dev Tunnels SDK 抹平 NAT 穿透，用跨平台 ServiceManager 抽象系统服务。它证明了 Rust 在 VS Code 工程中的定位不是性能热点优化，而是**边界进程的可靠性与可分发性**——无运行时依赖、静态链接、体积优化与 CET 加固共同构成了这个"部署到任意机器的遥控器"的工程底线。远端 server 侧的运行时细节可继续阅读 [远程开发架构：server 层与 remote 运行时](28-yuan-cheng-kai-fa-jia-gou-server-ceng-yu-remote-yun-xing-shi)，CLI 与编辑器多进程协作背景可参考 [进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-yu-gong-xiang-jin-cheng)。