VS Code 远程开发的核心命题是**将 UI 与计算分离**：本地进程只负责渲染界面与用户交互，而文件系统访问、终端、扩展执行、代码搜索等计算密集型工作全部移交至远程机器上的 Node.js server 进程。本文剖析这一架构在代码仓库中的落点——`src/vs/server/` 的服务端实现、`src/vs/platform/remote/` 与 `src/vs/workbench/services/remote/` 的客户端连接层、以及 `remote/` 目录下的独立运行时工作区，并厘清三者之间通过 WebSocket 握手、三类专用连接与 URI 变换机制建立的协作契约。

## 进程拓扑：一台远程机器上的进程树

远程会话建立后，远程机器上会形成一棵以 server 进程为根的进程树。理解这棵树是理解 server 层所有代码组织的前提：

```mermaid
graph TB
    subgraph 本地机器
        UI["Electron Renderer / 浏览器<br/>Workbench UI"]
        CLI["code CLI<br/>(Rust 隧道, 见第 22 篇)"]
    end
    subgraph 远程机器
        SRV["server 进程<br/>node out/server-main.js<br/>RemoteExtensionHostAgentServer"]
        EXTHOST["远程扩展宿主进程<br/>bootstrap-fork --type=extensionHost<br/>vs/workbench/api/node/extensionHostProcess"]
        PTY["ptyHost 进程<br/>终端伪终端管理"]
        AGH["Agent Host<br/>(懒启动, 可共享)"]
    end
    UI -- "Management 连接<br/>(RPC 管理通道)" --> SRV
    UI -- "ExtensionHost 连接<br/>(扩展 RPC 数据通道)" --> EXTHOST
    UI -- "Tunnel 连接<br/>(端口转发原始字节)" --> SRV
    SRV -- fork + socket 传递 --> EXTHOST
    SRV -- 启动/管理 --> PTY
    SRV -- 按需孵化 --> AGH
    CLI -- 隧道流量 --> SRV
```

server 进程不是 Electron，而是纯净的 Node.js——这正是 `remote/` 独立工作区存在的根本原因：server 的原生依赖（node-pty、sqlite3、ripgrep 等）必须针对 Node ABI 编译，而主产品的原生模块针对 Electron ABI 编译，两者不可混用。`remote/package.json` 中的 `nativeBuild.runtime` 明确声明了 `"runtime": "node"` 与目标版本 `"target": "24.22.3"`。

Sources: [remote/package.json](remote/package.json#L1-L13)

## 入口链路：三层渐进引导

server 的启动采用**渐进加载**策略，避免在仅需 CLI 功能（如 `--list-extensions`）时加载整个服务端：

第一层是 `src/server-main.ts`。它先用 minimist 做一次轻量参数解析，判断是启动 server 还是 spawn CLI，然后启动一个原生 `http.createServer`，把请求与 upgrade 事件委托给稍后才加载的核心模块。关键设计是**延迟加载**：`getRemoteExtensionHostAgentServer()` 用单例 Promise 缓存 `loadCode()` 的结果，首次 HTTP 请求到达时才真正 import `vs/server/node/server.main.js`，并把 `handleRequest`/`handleUpgrade` 转发进去。监听成功后输出固定格式日志行 `Extension host agent listening on ...`——注释明确警告"不要改动这一行，VS Code 客户端靠它解析端口"。

Sources: [server-main.ts](src/server-main.ts#L23-L44), [server-main.ts](src/server-main.ts#L96-L156), [server-main.ts](src/server-main.ts#L359-L388)

第二层是 `src/vs/server/node/server.main.ts`。它在完整参数解析后布局远程数据目录：`REMOTE_DATA_FOLDER` 优先取 `--server-data-dir`，其次 `VSCODE_AGENT_FOLDER` 环境变量，默认回落到 `~/.vscode-remote`；其下派生 `data/User`（用户设置）、`globalStorage`、`History`、`Machine` 等目录并以 `0o700` 权限创建。该模块导出两个被 `server-main.js` 调用的函数：`spawnCli()` 与 `createServer()`。

Sources: [server.main.ts](src/vs/server/node/server.main.ts#L41-L59), [server.main.ts](src/vs/server/node/server.main.ts#L61-L73)

第三层即核心实现 `remoteExtensionHostAgentServer.ts`。独立的 `src/server-cli.ts` 是纯 CLI 入口，同样走 `bootstrap-server.js` 引导，并注入 `remote/node_modules` 作为模块查找路径。

Sources: [server-cli.ts](src/server-cli.ts#L17-L30), [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L612-L653)

## HTTP 面：server 进程同时是一个静态资源服务器

`RemoteExtensionHostAgentServer.handleRequest` 只接受 GET 请求，按路径前缀分发：

| 路由 | 职责 | 缓存策略 |
|---|---|---|
| `/version` | 返回 product commit，供客户端兼容性检查 | 无 |
| `/delay-shutdown` | 触发 `ServerLifetimeService.delay()`，配合升级编排 | 无 |
| `/vscode-remote-resource` | 为富客户端渲染远程图片/字体等资源；内置扩展与用户扩展目录下的资源附带一年期缓存 | ETAG + max-age=31536000 |
| 其余路径 | 委托给 `WebClientServer`（浏览器版工作台） | 见下文 |

所有路由在进入业务逻辑前都要通过 `httpRequestHasValidConnectionToken` 校验连接令牌，无效请求直接 403。`/vscode-remote-resource` 的安全性依赖 `WebEndpointOriginChecker` 校验请求 `Origin` 头，防止跨站资源读取。

Sources: [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L115-L199), [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L144-L188)

## WebSocket 握手：一条连接上的三步状态机

`handleUpgrade` 为每条 WebSocket 分配或接受一个 `reconnectionToken`，随后进入 `_handleWebSocketConnection` 的显式状态机。协议定义在 `platform/remote/common/remoteAgentConnection.ts` 中，消息类型包括 `AuthRequest`、`SignRequest`、`ConnectionTypeRequest`、`ErrorMessage`、`OKMessage`：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as server (PersistentProtocol 控制消息)
    Note over C,S: 状态 WaitingForAuth
    C->>S: { type: "auth", auth: connectionToken }
    S->>S: Mandatory 令牌校验失败 → 拒绝
    Note over C,S: 状态 WaitingForConnectionType
    S->>C: { type: "sign", data, signedData } (vsda 签名质询)
    C->>S: { type: "connectionType", commit, signedData, desiredConnectionType }
    S->>S: commit 版本比对 (构建版不一致 → 拒绝)
    S->>S: vsda validator 校验 signedData
    Note over C,S: 状态 Done → _handleConnectionType 分流
```

三个安全检查值得注意：其一，`Mandatory` 令牌模式下 auth 消息必须精确匹配；其二，构建版本中客户端与服务端的 commit 必须一致，否则拒绝——这是防止新旧版本协议混连的硬闸门；其三，任一新连接的建立都会触发既有失联连接的 `shortenReconnectionGraceTimeIfNecessary()`，缩短重连宽限窗口以尽快回收僵尸进程。代码注释特别指出该方法**刻意避免 await**：`await` 引入的 `process.nextTick` 可能导致控制消息在监听器注册前被触发。

Sources: [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L201-L237), [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L274-L398), [remoteAgentConnection.ts](src/vs/platform/remote/common/remoteAgentConnection.ts#L43-L72), [serverConnectionToken.ts](src/vs/server/node/serverConnectionToken.ts#L17-L42)

连接令牌有 `None`/`Mandatory` 两种形态（`Optional` 已标记废弃），由 `--without-connection-token` 与 `--connection-token`/`--connection-token-file` 参数决定，互斥组合会返回解析错误。

Sources: [serverConnectionToken.ts](src/vs/server/node/serverConnectionToken.ts#L50-L60)

## 三类连接：一条握手协议上的多路复用

握手成功后，`desiredConnectionType` 决定这条 WebSocket 的最终身份。这是整个远程架构最重要的抽象——三类连接各自有独立的生命周期与重连语义：

| 连接类型 | 枚举值 | 承载内容 | 重连语义 |
|---|---|---|---|
| `Management` | 1 | renderer 与 server 的通用 RPC：文件系统、扩展管理、遥测、终端等所有注册通道 | 以 reconnectionToken 恢复，`acceptReconnection` 无缝换 socket |
| `ExtensionHost` | 2 | renderer 与远程扩展宿主进程之间的扩展 API RPC 流 | 同上；宽限期内 ext host 进程保持存活 |
| `Tunnel` | 3 | 端口转发的**原始 TCP 字节流**，握手后协议层直接退化为管道 | 无状态，断开即断 |

Management 与 ExtensionHost 连接分别由 `ManagementConnection` 与 `ExtensionHostConnection` 类管理，二者都实现"宽限期 + 重连换 socket"模型；而 Tunnel 连接最简单也最彻底——`_createTunnel` 在 server 上发起一条到目标 `host:port` 的本地 TCP 连接后，直接把 `localSocket.pipe(remoteSocket)` 双向对接，协议帧完全透传。

Sources: [remoteAgentConnection.ts](src/vs/platform/remote/common/remoteAgentConnection.ts#L24-L41), [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L400-L518), [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L520-L558)

## 服务端服务组装：一个进程内的完整 workbench 后端

`setupServerServices` 是 server 的"服务注册总表"。它复用了与桌面版相同的 DI 基础设施（`ServiceCollection` + `InstantiationService`），注册了 Configuration、Files、Telemetry、UserDataProfiles、ExtensionsScanner 等数十个服务，并启动 `PtyHostService`（终端）与 `ServerLifetimeService`（自动关机策略）。

随后通过 `SocketServer.registerChannel` 把服务暴露给远程客户端。通道注册表如下：

| 通道名 | 服务端实现 | 客户端消费方 |
|---|---|---|
| `remoteextensionsenvironment` | `RemoteAgentEnvironmentChannel` | 远程环境元数据（路径、OS、架构、性能标记） |
| `telemetry` | `ServerTelemetryChannel` | 客户端遥测转发至远程 |
| `remoteagent` 终端通道 | `RemoteTerminalChannel` | 集成终端 |
| `RemoteExtensionsScanner` | `RemoteExtensionsScannerChannel` | 远程扩展扫描 |
| `remoteFilesystem` | `RemoteAgentFileSystemProviderChannel` | vscode-remote 文件系统提供程序 |
| `request` | `RequestChannel` | 远程侧 HTTP 请求代理 |
| `extensions` | `ExtensionManagementChannel` | 远程扩展安装/卸载 |
| `mcpManagement` 等 | `McpManagementChannel` | MCP 服务器管理 |
| Agent Host 远程代理 | `AgentHostChannel` | 懒启动或共享的 Agent Host 端点发现 |

一个精巧的细节是**反向通道**：server 并非只提供服务，它还通过 `DownloadServiceChannelClient` 从 `socketServer.getChannel('download', router)` 获取**客户端**的 download 通道——server 端的某些下载操作实际借道客户端网络栈完成。所有通道创建时都传入 `(ctx) => getUriTransformer(ctx.remoteAuthority)` 作为 URI 变换工厂，按连接缓存变换器。

Sources: [serverServices.ts](src/vs/server/node/serverServices.ts#L117-L255), [serverServices.ts](src/vs/server/node/serverServices.ts#L376-L428), [serverServices.ts](src/vs/server/node/serverServices.ts#L222-L227), [serverServices.ts](src/vs/server/node/serverServices.ts#L430-L443)

## 扩展宿主的远程孵化：socket 属于进程，而非 server

`ExtensionHostConnection.start` 揭示了远程扩展宿主与桌面版的关键差异——**socket 传递模型**。server 不代理扩展流量，而是把客户端 WebSocket 剥离协议帧后**整个交给**扩展宿主进程：

1. 以 `cp.fork(bootstrap-fork, ['--type=extensionHost', '--transformURIs'])` 孵化子进程；
2. 构造环境变量：`VSCODE_ESM_ENTRYPOINT` 指向 `vs/workbench/api/node/extensionHostProcess`，注入远程 NLS 配置、重连宽限期，并把 `remote-cli` 目录前置到 `PATH`（使远程终端里输入 `code` 命令能回连本 server）；
3. 等待子进程发出 `VSCODE_EXTHOST_IPC_READY` 消息后，调用 `extensionHostProcess.send(msg, socket)` 把原始 socket **句柄**交给子进程——此后客户端与扩展宿主的字节流不再经过 server。

重连时，`acceptReconnection` 把新 socket 连同已缓冲的初始数据块重新交给同一个存活进程，扩展状态因此跨网络断连保持。宽限期的双向协商由 `VSCODE_RECONNECTION_GRACE_TIME` 环境变量（server→ext host）与 `VSCODE_EXTHOST_IPC_REDUCE_GRACE_TIME` 消息（server→ext host 缩短窗口）完成。

Sources: [extensionHostConnection.ts](src/vs/server/node/extensionHostConnection.ts#L247-L336), [extensionHostConnection.ts](src/vs/server/node/extensionHostConnection.ts#L26-L69), [extensionHostConnection.ts](src/vs/server/node/extensionHostConnection.ts#L190-L228)

## URI 变换：两个视角之间的语义翻译

远程架构中最容易被忽视却无处不在的机制是 URI 变换。同一文件在两端有不同的表示：

```mermaid
graph LR
    subgraph UI 侧["UI 侧（renderer）"]
        A["vscode-remote://ssh-remote+host/home/user/a.ts"]
        B["file:///c:/local.txt → vscode-local"]
    end
    subgraph Agent 侧["Agent 侧（server/ext host）"]
        C["file:///home/user/a.ts"]
        D["vscode-local:///c:/local.txt"]
    end
    A -- transformIncoming --> C
    C -- transformOutgoing --> A
    B -- transformIncoming --> D
```

`createURITransformer(remoteAuthority)` 生成的变换器保证：server 上看到的远程文件是普通 `file://` URI（因此所有复用 `platform` 层 node 服务，如 `DiskFileSystemProvider`）；客户端看到的则是带 authority 的 `vscode-remote://` URI（因此 FileService 能把它路由到远程文件系统提供程序）。客户端侧的挂接点在 `RemoteFileSystemProviderClient.register`：获取远程环境后立即把 `RemoteFileSystemProviderClient` 注册为 `Schemas.vscodeRemote` scheme 的提供程序，其底层通道名正是服务端注册的 `remoteFilesystem`。

Sources: [uriTransformer.ts](src/vs/base/common/uriTransformer.ts#L8-L51), [network.ts](src/vs/base/common/network.ts#L56-L62), [remoteFileSystemProviderClient.ts](src/vs/workbench/services/remote/common/remoteFileSystemProviderClient.ts#L16-L55)

## remote/ 目录：两个并列的 pnpm 工作区

`remote/` 是 server 运行时的依赖源头，包含两个独立 package：

| 维度 | `remote/package.json`（vscode-reh） | `remote/web/package.json`（vscode-web） |
|---|---|---|
| 消费方 | server 进程与远程扩展宿主 | 纯浏览器版工作台 |
| 依赖特征 | node-pty、sqlite3、spdlog、ripgrep、ssh2、kerberos 等**原生模块** | xterm 全家桶、vscode-textmate、oniguruma 等纯 JS/WASM |
| ABI 目标 | Node.js 24（`nativeBuild.target`） | 浏览器 |
| 安装位置 | `remote/node_modules` | web 构建产物 |

`remote/pnpm-workspace.yaml` 将 `web` 声明为唯一子包，并配置了独立于主仓库的 `allowBuilds` 白名单——server 原生依赖的编译脚本（node-pty、sqlite3 等）在此显式放行。开发模式下，`VSCODE_DEV_INJECT_NODE_MODULE_LOOKUP_PATH` 把 `remote/node_modules` 注入 server 的模块解析路径，使源码树运行的 server 能使用针对 Node 编译的依赖。

Sources: [remote/package.json](remote/package.json#L1-L13), [remote/web/package.json](remote/web/package.json#L1-L28), [remote/pnpm-workspace.yaml](remote/pnpm-workspace.yaml#L1-L45), [server-main.ts](src/server-main.ts#L374-L381)

## 构建目标：reh 与 reh-web

`build/gulpfile.reh.ts` 定义了 server 的两套发布产物：`reh`（Remote Extension Host，无 web 资源）与 `reh-web`（附带浏览器版工作台）。构建流水线的关键步骤：

- **Node 二进制供给**：为 8 个平台目标（win32/darwin/linux 的 x64+arm64、alpine）分别下载独立 Node 二进制，OSS 构建从 nodejs.org 拉取并校验 SHA256（清单在 `build/checksums/nodejs.txt`），产品构建改从内部 Azure Artifacts feed 获取；linux-x64 还会执行 `patchElfLoadAlign` 修补 ELF 段对齐以兼容 WSL1。
- **扩展裁剪**：`packageTask` 中 `isUIExtension` 判定逻辑决定了 reh 与 reh-web 最本质的区别——`reh` 会**剔除** `extensionKind: 'ui'` 或无 main 字段的纯 UI 扩展（客户端本地已有，随包分发只增加下载体积），而 `reh-web` 目前分发全部扩展。
- **清单改写**：`remote/package.json` 经 jsonEditor 改写为最终版式的 `package.json`（注入名称、版本、module 类型）。

Sources: [gulpfile.reh.ts](build/gulpfile.reh.ts#L44-L59), [gulpfile.reh.ts](build/gulpfile.reh.ts#L162-L252), [gulpfile.reh.ts](build/gulpfile.reh.ts#L254-L305), [gulpfile.reh.ts](build/gulpfile.reh.ts#L317-L319), [gulpfile.reh.ts](build/gulpfile.reh.ts#L531-L574)

## Web 客户端服务：server 兼任浏览器入口

当构建产物包含 web 资源时（`hasWebClient` 检测 `workbench.html` 是否存在），`WebClientServer` 承担四类浏览器请求：`/static/*` 静态资源（构建版使用一年期不可变缓存）、`/` 根路径渲染注入了产品配置与连接令牌的 workbench HTML 模板、`/callback` OAuth 回调、`/web-extension-resource` web 扩展资源代理。安全基线是每次请求生成随机 script nonce 并组装严格 CSP，同时 `renderWorkbenchTemplate` 保证模板占位符只以 HTML 属性编码形式替换。

Sources: [remoteExtensionHostAgentServer.ts](src/vs/server/node/remoteExtensionHostAgentServer.ts#L728-L736), [webClientServer.ts](src/vs/server/node/webClientServer.ts#L165-L255), [webClientServer.ts](src/vs/server/node/webClientServer.ts#L113-L159)

## 客户端连接层：镜像的另一半

客户端侧的对应物分布在两个目录。`src/vs/platform/remote/common/` 提供与宿主环境无关的连接原语：`RemoteAuthorityResolverService` 将 `authority` 字符串解析为 `ResolvedAuthority`——其 `connectTo` 字段是 `WebSocketRemoteConnection`（直连 host:port）或 `ManagedRemoteConnection`（经 CLI 隧道管理）二者之一，这个判别联合正是"直连 SSH"与"Dev Tunnels"两种形态在类型系统中的投影。`src/vs/workbench/services/remote/common/` 则是面向 workbench 的门面：`IRemoteAgentService` 暴露 `getConnection()`/`getEnvironment()`/`getRoundTripTime()`，`RemoteExtensionEnvironmentChannelClient` 通过 `remoteextensionsenvironment` 通道取得远程环境 DTO（含 `reconnectionGraceTime`，客户端据此与服务端对齐宽限参数）。

Sources: [remoteAuthorityResolver.ts](src/vs/platform/remote/common/remoteAuthorityResolver.ts#L13-L84), [remoteAgentService.ts](src/vs/workbench/services/remote/common/remoteAgentService.ts#L15-L71), [remoteAgentEnvironmentChannel.ts](src/vs/workbench/services/remote/common/remoteAgentEnvironmentChannel.ts#L28-L80)

## 本地开发与验证

在源码树中启动远程 server 无需任何打包：`scripts/code-server.js` 直接 spawn `out/server-main.js`（watch 构建产物），固定使用端口 9888，并在 stdout 中匹配 `Web UI available at` 行后可选打开浏览器。远程集成测试由 `scripts/test-remote-integration.sh` 编排；server 进程退出诊断通过 `VSCODE_SERVER_EXIT_DIAGNOSTICS` 环境变量开启，以同步文件写入规避进程销毁时 async stdio 丢失的问题——这些注释本身就是理解 server 可观测性设计的教材。

Sources: [code-server.js](scripts/code-server.js#L13-L72), [server-main.ts](src/server-main.ts#L173-L291)

## 小结与延伸阅读

server 层的本质可以浓缩为三句话：**一个进程扮演三种角色**（HTTP 静态服务器、连接多路复用器、服务端 DI 容器）；**三类连接各司其职**（Management 复用通道、ExtensionHost 直通扩展进程、Tunnel 纯字节管道）；**remote/ 是独立 ABI 世界**（Node 而非 Electron，因此依赖与构建目标完全隔离）。这一架构与扩展宿主的 mainThread/extHost RPC 模式、平台 IPC 基础设施和 Rust CLI 隧道深度咬合，建议按以下顺序继续阅读：

- [进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng)——客户端侧进程拓扑的对称剖析
- [扩展宿主架构：mainThread 与 extHost 的 RPC 通道模式](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi)——本文 socket 传递终点的扩展 RPC 细节
- [Rust 组件解析：VS Code CLI 与远程隧道实现](22-rust-zu-jian-jie-xi-vs-code-cli-yu-yuan-cheng-sui-dao-shi-xian)——ManagedRemoteConnection 背后的隧道实现
- [分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)——server 层在整体分层中的位置
- [测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi)——test-remote-integration 的位置