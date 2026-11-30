VS Code 的桌面形态并不是一个"单进程应用"，而是一支由 Chromium/Node.js 混合进程组成的舰队：Electron 主进程负责窗口与应用生命周期，每个工作台窗口运行在独立的渲染进程中，扩展宿主、终端 PTY 宿主、文件监视器等重负载则被隔离到一组**实用进程（Utility Process）**中，而跨窗口共享的 extension 管理、设置同步等公共服务集中在**共享进程（Shared Process）**里。支撑这一切的，是一套与底层传输无关的**通道协议（Channel Protocol）**抽象。本文剖析该进程拓扑的组装方式、四类 IPC 传输实现的分工，以及共享进程"延迟启动 + 端口转发"的经典设计。内容适用于 Advanced 开发者，聚焦 `src/vs/code`、`src/vs/platform` 与 `src/vs/base/parts/ipc` 三个区域的协作关系。

Sources: [main.ts](src/main.ts#L8-L10)

## 进程拓扑总览

先看启动链条：Electron 加载的真正入口是 `src/main.ts`，它只做一件事——启用 Node 编译缓存后动态导入 `mainImpl.ts`；`mainImpl.ts` 完成沙箱开关、用户数据目录、崩溃报告器等 Electron 级配置后，在第 247 行动态导入 `vs/code/electron-main/main.js`，进入仓库代码世界；`CodeMain.startup()` 创建主进程服务集合并最终实例化 `CodeApplication`。这条三级跳的设计把"平台无关的引导逻辑"（main/mainImpl）与"产品级主进程逻辑"（code/electron-main）解耦。

Sources: [main.ts](src/main.ts#L8-L10) [mainImpl.ts](src/mainImpl.ts#L245-L247) [main.ts](src/vs/code/electron-main/main.ts#L84-L101)

下表汇总了桌面形态下的进程清单及其入口点。注意"入口点"均为 `VSCODE_ESM_ENTRYPOINT` 环境变量指定的 ESM 模块路径，由统一的 `bootstrap-fork.js` 加载：

| 进程 | 角色 | 入口点 | 启动者 |
| --- | --- | --- | --- |
| 主进程 | 应用生命周期、窗口管理、服务注册表 | `vs/code/electron-main/main` | Electron 运行时 |
| 渲染进程（每窗口） | Workbench UI | `vs/code/electron-browser/workbench/workbench` | 主进程 `WindowsMainService` |
| 共享进程 | 跨窗口公共服务（延迟启动） | `vs/code/electron-utility/sharedProcess/sharedProcessMain` | 主进程 `SharedProcess` |
| PTY 宿主 | 终端后端 | `vs/platform/terminal/node/ptyHostMain` | 主进程 `ElectronPtyHostStarter` |
| 扩展宿主（每窗口） | 扩展执行 | `vs/workbench/api/node/extensionHostProcess` | 主进程 `ExtensionHostStarter` |
| 实用进程 Worker | 搜索、输出通道等窗口附属任务 | 各模块 `entryPoint` | 主进程 `UtilityProcessWorkerMainService` |
| 文件监视器 | 文件系统变更监听 | `vs/platform/files/node/watcher/watcherMain` | watcher 客户端 fork |

Sources: [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L171-L178) [extensionHostStarter.ts](src/vs/platform/extensions/electron-main/extensionHostStarter.ts#L114-L126) [electronPtyHostStarter.ts](src/vs/platform/terminal/electron-main/electronPtyHostStarter.ts#L59-L66) [watcherClient.ts](src/vs/platform/files/node/watcher/watcherClient.ts#L29-L40)

下图描述了桌面形态的进程拓扑与主要 IPC 链路（实线为 MessagePort 直连，虚线为 Electron ipcMain/ipcRenderer 中转）：

```mermaid
graph TB
    subgraph ElectronApp["Electron 应用"]
        M["主进程<br/>code/electron-main/main.ts"]
        subgraph R1["渲染进程（窗口 1）"]
            W1["Workbench<br/>+ MainProcessService<br/>+ SharedProcessService"]
        end
        subgraph R2["渲染进程（窗口 2）"]
            W2["Workbench"]
        end
        SP["共享进程<br/>sharedProcessMain.ts<br/>(Utility Process)"]
        PTY["PTY 宿主<br/>ptyHostMain"]
        EH["扩展宿主<br/>extensionHostProcess"]
        FW["文件监视器<br/>watcherMain"]
    end
    W1 -- "vscode:message / ipcRenderer" --> M
    W2 -- "vscode:message / ipcRenderer" --> M
    M -- "MessagePortMain 转发" --> SP
    W1 -. "请求端口 → 主进程中转" .-> SP
    W2 -. "请求端口 → 主进程中转" .-> SP
    M -- "MessagePortMain" --> PTY
    M -- "MessagePortMain" --> EH
    FW -- "child_process / Utility Process" --> M
```

Sources: [app.ts](src/vs/code/electron-main/app.ts#L733-L744) [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L53-L56)

## Electron 主进程：从 Bootstrap 到进程编排

`CodeMain` 类的文档注释点明了它的双重身份：这个类可能被实例化多次（例如第二个实例从命令行启动时），它总是会尝试与已运行实例通信，避免同时运行两个 VS Code 实例。`startup()` 的核心步骤是创建服务集合（`createServices()`）、初始化服务，然后通过 `claimInstance()` 尝试创建主 IPC 服务器——如果该端口已被占用，说明已有实例在运行，当前进程将把参数转发给既有实例后退出。这就是"单实例模式"的实现根基：**谁抢到 IPC 端点，谁就是主进程**。

Sources: [main.ts](src/vs/code/electron-main/main.ts#L84-L158)

单实例判定使用的是 `base/parts/ipc/node/ipc.net.ts` 提供的 Node.js 套接字 IPC（Windows 命名管道 / Unix 域套接字），而非 Electron IPC——因为此时还没有任何窗口，必须用纯 Node 通信完成进程间握手。`src/vs/code/node/cliProcessMain.ts` 中的 CLI 逻辑（`--status`、`--install-extension` 等命令）也正是通过 `connect()` 连接到这个端点，把命令行请求转交给运行中的主进程处理。

Sources: [main.ts](src/vs/code/electron-main/main.ts#L25-L27) [ipc.net.ts](src/vs/base/parts/ipc/node/ipc.net.ts#L814-L857) [cliProcessMain.ts](src/vs/code/node/cliProcessMain.ts#L1-L40)

进入 `CodeApplication.startup()` 后，主进程创建两个关键设施：其一是 `mainProcessElectronServer = new ElectronIPCServer()`——基于 Electron `ipcMain` 的 IPC 服务器，接收所有渲染进程的通道连接；其二是通过 `setupSharedProcess()` 完成的共享进程编排。随后 `initChannels()` 在该服务器上注册数十个通道：`policy`、`storage`、`nativeHost`、`workspaces`、`logger`、扩展宿主启动器（`extensionhoststarter`）、实用进程 Worker（`utilityProcessWorker`）等，构成渲染进程可见的"主进程服务面"。

Sources: [app.ts](src/vs/code/electron-main/app.ts#L733-L756) [app.ts](src/vs/code/electron-main/app.ts#L1394-L1550)

值得注意的安全细节：直接监听 `ipcMain` 是危险的，因为任何渲染帧（包括被入侵的 iframe）都可以发送消息。VS Code 用 `validatedIpcMain` 包装了原生 `ipcMain`，`validateEvent()` 强制校验三件事——通道名必须以 `vscode:` 前缀开头、发送方 URL 的 host 必须等于 `VSCODE_AUTHORITY`（开发模式下允许 localhost）、发送方必须是主帧而非子帧。任何校验失败都会记录错误并拒绝处理。代码注释明确标注：**直接使用 Electron IPC 不受鼓励**，应改用 `ProxyChannel` 等上层设施。

Sources: [ipcMain.ts](src/vs/base/parts/ipc/electron-main/ipcMain.ts#L106-L148) [ipcMain.ts](src/vs/base/parts/ipc/electron-main/ipcMain.ts#L151-L158)

## 通道协议：与传输无关的 IPC 抽象

整个 IPC 体系的根基是 `base/parts/ipc/common/ipc.ts`。`IChannel` 是"一组命令的抽象"：每次 `call` 接受最多一个参数、返回最多一个值的 Promise；`listen` 则订阅远端事件。服务端对应物 `IServerChannel` 的方法签名多了 `ctx` 上下文参数，用于区分连接进来的不同客户端（通常是 `window:${id}` 这类客户端 ID）。这套接口刻意设计得极窄，使得同一份业务通道代码可以跑在任何传输之上。

Sources: [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L25-L38) [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L117-L127)

传输抽象是 `IMessagePassingProtocol`：只需实现 `send(VSBuffer)` 与 `onMessage` 事件即可接入协议层。在其上，协议层定义了私有线路格式：请求类型枚举 `Promise=100`、`PromiseCancel=101`、`EventListen=102`、`EventDispose=103`，响应类型 `Initialize=200` 到 `EventFire=204`，配合 `BufferReader/BufferWriter` 序列化。`IPCServer` 通过构造函数接收 `onDidClientConnect` 事件——每当新客户端到达，它会等待首条消息反序列化出客户端上下文 `ctx`，然后为该连接装配一对 `ChannelServer`（收注册通道）与 `ChannelClient`（发起调用），并把所有已注册通道自动复制到新连接上。

Sources: [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L99-L106) [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L40-L93) [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L828-L879)

`IPCClient` 是单连接对端：构造时立即发送携带自身 `ctx` 的初始化消息，同时持有 `ChannelClient` 与 `ChannelServer`，因此每个进程既是通道消费者也是通道提供者。两个常用的上层封装值得记住：`ProxyChannel` 能把任意服务对象自动包装为通道（或反向，把通道自动代理为服务对象），约束是事件命名必须遵循 `onXxx` 约定；`StaticRouter` 则用于服务端多客户端场景下的定向路由，例如"只调用 ctx 为 `main` 的那个连接"。

Sources: [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1015-L1045) [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1119-L1132) [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1095-L1117)

一次典型的通道调用往返如下（以渲染进程调用主进程通道为例）：

```mermaid
sequenceDiagram
    participant RW as 渲染进程 ChannelClient
    participant MW as 主进程 ChannelServer
    participant SVC as 主进程服务实现

    RW->>MW: RequestPromise{ id, channelName, command, arg }
    MW->>SVC: channel.call(ctx, command, arg, ct)
    SVC-->>MW: Promise resolve/reject
    MW-->>RW: PromiseSuccess / PromiseError{ id, data }
    Note over RW,SVC: 事件订阅为 EventListen/EventDispose，<br/>服务端触发时以 EventFire{ id, data } 推送
```

Sources: [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L40-L93)

## 四种传输实现对比

`base/parts/ipc` 目录按目标运行环境划分为四个传输实现，它们共享同一套通道协议，仅替换 `IMessagePassingProtocol` 的载体：

| 实现 | 目录 | 载体 | 典型使用者 | 关键特征 |
| --- | --- | --- | --- | --- |
| `ipc.electron` | `common/` + `electron-main/` + `electron-browser/` | Electron `ipcRenderer`/`ipcMain` | 渲染进程 ↔ 主进程 | 固定通道 `vscode:message`，握手通道 `vscode:hello` |
| `ipc.mp` | `common/` + `node/` + `electron-browser/` | `MessagePortMain` / DOM `MessagePort` | 主进程 ↔ 实用进程（共享进程、PTY 宿主、扩展宿主） | 端口可跨进程转移，天然多路复用 |
| `ipc.net` | `common/` + `node/` | TCP / 命名管道 / Unix 域套接字 | 单实例握手、CLI、远程开发 | 可跨机器，支持 WebSocket 分帧 |
| `ipc.cp` | `node/` | `child_process.fork()` 消息通道 | 文件监视器（非 Utility 形态） | Base64 编码缓冲区，注释自承"性能不佳"的遗留实现 |

Sources: [ipc.electron.ts](src/vs/base/parts/ipc/common/ipc.electron.ts#L14-L34) [ipc.mp.ts](src/vs/base/parts/ipc/node/ipc.mp.ts#L12-L38) [ipc.net.ts](src/vs/base/parts/ipc/node/ipc.net.ts#L737-L743) [ipc.cp.ts](src/vs/base/parts/ipc/node/ipc.cp.ts#L19-L23)

`ipc.electron` 的握手机制值得细看：渲染进程侧 `Client` 构造时立即通过 `ipcRenderer.send('vscode:hello')` 自报家门；主进程侧 `Server` 监听 `vscode:hello`，以 `event.sender.id`（WebContents ID）为键建立连接，并在同一客户端重连时先释放旧连接，防止僵尸通道堆积。协议数据全部走 `vscode:message` 通道，断连检测则依赖 `vscode:disconnect`。

Sources: [ipc.electron.ts](src/vs/base/parts/ipc/electron-browser/ipc.electron.ts#L13-L39) [ipc.electron.ts](src/vs/base/parts/ipc/electron-main/ipc.electron.ts#L26-L66)

`ipc.mp` 是现代化主力。其 `Server` 类要求运行环境必须是 Electron Utility Process（`isUtilityProcess(process)` 断言），通过 `process.parentPort` 接收主进程转移来的 `MessagePortMain`，每个端口封装为一个 `Protocol`——注意 `port.start()` 的调用注释：必须显式启动消息流。由于 MessagePort 是**可转移对象**，主进程可以为"同一个实用进程"向不同窗口分发不同的端口对，实现每窗口独立的逻辑连接。文件监视器入口 `watcherMain.ts` 则展示了形态自适应的写法：检测到自身运行于 Utility Process 中就用 `UtilityProcessServer`，否则退回 `ChildProcessServer`（ipc.cp），同一份服务代码兼容两种宿主环境。

Sources: [ipc.mp.ts](src/vs/base/parts/ipc/node/ipc.mp.ts#L53-L93) [watcherMain.ts](src/vs/platform/files/node/watcher/watcherMain.ts#L13-L22)

## 共享进程：延迟启动与端口转发

共享进程是这套架构中最精巧的部分。`SharedProcess` 类（主进程侧编排者）的核心策略是**惰性启动**：构造时仅仅注册监听器，并不创建进程。真正的启动时机是 `whenIpcReady`——它首先等待 `firstWindowConnectionBarrier`，即"第一个工作台窗口请求连接共享进程"这一事件。也就是说，如果用户启动 VS Code 后立即关闭，共享进程可能从未被创建过。这个设计直接服务于启动性能：`SharedProcessService` 的注释指出，性能测试显示共享进程连接对窗口启动时间有显著开销。

Sources: [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L24-L60) [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L124-L145) [sharedProcessService.ts](src/vs/workbench/services/sharedProcess/electron-browser/sharedProcessService.ts#L36-L41)

`createUtilityProcess()` 将启动参数组装为标准的 `UtilityProcess` 配置：`type: 'shared-process'`、`entryPoint: 'vs/code/electron-utility/sharedProcess/sharedProcessMain'`，并把一份完整的 `ISharedProcessConfiguration`（machineId、代码缓存路径、所有用户配置档案、命令行参数、日志级别、策略数据）作为 `payload` 随首个消息传入。启动后主进程并不立即认为就绪，而是等待两阶段握手：先收到 `ipcReady`（IPC 端口开始接受连接），再收到 `initDone`（进程内所有服务创建完毕），`whenReady()` 才兑现。

Sources: [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L147-L198) [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L101-L122) [sharedProcess.ts](src/vs/platform/sharedProcess/common/sharedProcess.ts#L6-L10)

窗口到共享进程的连接采用"三段式端口接力"，这也是理解 MessagePort 转移语义的最佳范例：

```mermaid
sequenceDiagram
    participant RN as 渲染进程
    participant MP as 主进程 SharedProcess
    participant SP as 共享进程

    RN->>MP: ipcRenderer.send(createSharedProcessChannelConnection, nonce)
    MP->>SP: utilityProcess.connect(payload) → MessageChannelMain 生成 port1/port2
    Note over SP: port2 已转移给共享进程
    MP->>RN: e.sender.postMessage(responseChannel, nonce, [port1])
    Note over RN: acquirePort 按 nonce 过滤后取得 port1
    RN->>SP: MessagePortClient(port1) 直连通道协议
```

渲染侧 `acquirePort()` 先在 `mainWindow` 上按随机 `nonce` 挂好监听，再发送请求，主进程 `onWindowConnection` 回调中把 `connect()` 返回的端口原样 `postMessage` 回去；若期间窗口已销毁则直接 `port.close()` 收尾——这段代码对"共享进程延迟启动导致窗口先行关闭"的竞态做了显式防御。除通道连接外，还有一条 `SharedProcessRawConnection` 裸端口通道：共享进程侧的 `handledClientConnection()` 会把这类连接从 IPC 协议中过滤出来，交给需要原始 `postMessage` 能力（如 TypedArray 传输）的消费者。

Sources: [ipc.mp.ts](src/vs/base/parts/ipc/electron-browser/ipc.mp.ts#L37-L72) [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L62-L92) [sharedProcessMain.ts](src/vs/code/electron-utility/sharedProcess/sharedProcessMain.ts#L608-L628)

共享进程内部的装配与任何 Node 服务进程无异：`SharedProcessMain` 持有一个 `UtilityProcessMessagePortServer`，`initServices()` 中以 `new MainProcessService(this.server, new StaticRouter(ctx => ctx === 'main'))` 建立回连主进程的客户端——`StaticRouter` 确保调用总是路由到 ctx 为 `'main'` 的那个连接（这正是 `app.ts` 里 `MessagePortClient(port, 'main')` 注册的标识）。服务注册完成后 `initChannels()` 把服务批量暴露为通道：extension 管理、设置同步全家桶、telemetry appender、共享隧道、本地 Git、各类 Agent Host 通道（SSH/DevContainer/WSL/Tunnel）等。

Sources: [sharedProcessMain.ts](src/vs/code/electron-utility/sharedProcess/sharedProcessMain.ts#L159-L171) [sharedProcessMain.ts](src/vs/code/electron-utility/sharedProcess/sharedProcessMain.ts#L227-L263) [sharedProcessMain.ts](src/vs/code/electron-utility/sharedProcess/sharedProcessMain.ts#L480-L550) [app.ts](src/vs/code/electron-main/app.ts#L1218-L1226)

生命周期收尾同样通过握手完成：主进程 `onWillShutdown` 时向共享进程发送 `SharedProcessLifecycle.exit` 消息而非直接 kill，共享进程侧监听该消息后先触发自身的 `fireOnWillShutdown()`（给服务机会做持久化）再 dispose。进程入口 `main()` 还有一条 30 秒的 `setTimeout` 哨兵：若配置消息迟迟未到（`payload` 转移失败等），会向主进程回发警告——主进程侧恰好有对应的 `onMessage` 日志监听器捕获它。

Sources: [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L94-L99) [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L150-L158) [sharedProcessMain.ts](src/vs/code/electron-utility/sharedProcess/sharedProcessMain.ts#L173-L187) [sharedProcessMain.ts](src/vs/code/electron-utility/sharedProcess/sharedProcessMain.ts#L630-L657)

## 实用进程：UtilityProcess 封装与窗口生命周期绑定

`UtilityProcess` 类是主进程侧对所有实用进程的统一封装，核心是 `doStart()`：以 `FileAccess.asFileUri('bootstrap-fork.js')` 为模块路径调用 Electron 的 `utilityProcess.fork()`。`bootstrap-fork.ts` 读取环境变量 `VSCODE_ESM_ENTRYPOINT` 并动态导入对应模块——这是所有实用进程共享的加载约定。`createEnv()` 在继承主进程环境的基础上注入若干变量：入口点、可选的 `VSCODE_PARENT_PID`（父进程死后自杀）、崩溃报告器进程类型、Windows UNC 主机白名单，最后调用 `removeDangerousEnvVariables()` 清洗危险变量。

Sources: [utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L238-L274) [utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L276-L303) [bootstrap-fork.ts](src/bootstrap-fork.ts#L13-L17)

进程监控覆盖了三种失效模式：`exit` 事件报告正常退出；Electron 的 `app.child-process-gone` 事件捕获崩溃——当 `details.type === 'Utility'` 且名称匹配时上报 `utilityprocesscrash` 遥测（携带 `clean-exit`、`crashed`、`oom`、`launch-failed` 等原因枚举）并触发 `onCrash` 事件；stdout/stderr 以 `stdio: 'pipe'` 形态回收，供父级透传日志。`connect()` 方法则实现了端口接力：`new MessageChannelMain()` 创建端口对，`port2` 通过 `postMessage` 转移给实用进程，`port1` 留在主进程侧供进一步分发。

Sources: [utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L305-L375) [utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L398-L403)

`WindowUtilityProcess` 子类增加了与 BrowserWindow 的生命周期耦合：配置中的 `responseWindowId` 指定连接回哪个窗口，`start()` 完成两件事——把 `connect()` 得到的端口经 `webContents.postMessage(responseChannel, nonce, [port])` 发回渲染进程（正是共享进程连接流程的通用化），以及可选的窗口绑定：当 `windowLifecycleBound` 为真时，窗口关闭或重载会触发终止。扩展宿主在这里利用了**宽限期机制**：`windowLifecycleGraceTime` 允许进程在窗口关闭后继续存活一段时间（扩展需要时间执行 `deactivate`），`waitForExit()` 内部以 `Promise.race([退出事件, 超时])` 实现"等不成就强杀"。

Sources: [utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L466-L517) [utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L451-L463)

三个典型消费者展示了该封装的用法谱系：

| 消费者 | 进程策略 | 连接方式 |
| --- | --- | --- |
| `ExtensionHostStarter` | `WindowUtilityProcess`，窗口绑定 + 6 秒宽限 | 主进程经 `extensionhoststarter` 通道远程调用，端口发回请求窗口 |
| `ElectronPtyHostStarter` | 普通 `UtilityProcess`，全局单例，支持 `--inspect` 调试端口 | 主进程自持 `MessagePortClient`，并响应 `vscode:createPtyHostMessageChannel` 为新窗口建立直连 |
| `UtilityProcessWorkerMainService` | 按配置哈希去重的临时 Worker（搜索等） | `createWorker()` 返回终止原因 Promise，Worker 生命周期完全由主进程管理 |

Sources: [extensionHostStarter.ts](src/vs/platform/extensions/electron-main/extensionHostStarter.ts#L105-L129) [electronPtyHostStarter.ts](src/vs/platform/terminal/electron-main/electronPtyHostStarter.ts#L44-L69) [utilityProcessWorkerMainService.ts](src/vs/platform/utilityProcess/electron-main/utilityProcessWorkerMainService.ts#L40-L78)

`ExtensionHostStarter.start()` 的配置极具代表性：`entryPoint: 'vs/workbench/api/node/extensionHostProcess'`、`allowLoadingUnsignedLibraries: true`（扩展可能加载原生模块）、`correlationId` 用于日志关联。该服务本身作为 `extensionhoststarter` 通道的服务端运行在主进程，渲染进程（`localProcessExtensionHost`）通过通道远程驱动它，这意味着扩展宿主的 fork、kill、inspect 端口启用全部由主进程代理执行——渲染进程永远不直接接触进程原语。

Sources: [extensionHostStarter.ts](src/vs/platform/extensions/electron-main/extensionHostStarter.ts#L114-L126) [extensionHostStarter.ts](src/vs/platform/extensions/electron-main/extensionHostStarter.ts#L18-L41)

## 渲染进程视角：MainProcessService 与 SharedProcessService

在 Workbench 内部，进程边界被封装成两个 DI 服务，业务代码据此完全无感于传输细节。`IMainProcessService` 的渲染侧实现 `ElectronIPCMainProcessService` 仅仅是 `new Client('window:${windowId}')` 的薄包装——底层即前述 `ipcRenderer` 协议与 `vscode:hello` 握手。主进程与共享进程各自也都持有 `MainProcessService`（common 版），只是其构造参数换成了 `IPCServer` + `StaticRouter` 的组合，用于从进程内部向外路由。

Sources: [mainProcessService.ts](src/vs/platform/ipc/electron-browser/mainProcessService.ts#L14-L35) [mainProcessService.ts](src/vs/platform/ipc/common/mainProcessService.ts#L10-L33)

`ISharedProcessService` 则体现了连接时机的工程权衡。`connect()` 中先 `Promise.race([restoredBarrier.wait(), timeout(2000)])`——窗口必须先进入 `Restored` 阶段（由 `notifyRestored()` 打开屏障）才发起连接，两秒超时防止死锁；取得端口后包成 `MessagePortClient`。`getChannel()` 返回 `getDelayedChannel(connection Promise)`，这是一个"延迟通道"：调用方可以立即拿到 `IChannel` 接口，实际调用会被挂起直到连接建立。配合 `registerSharedProcessRemoteService(id, channelName)`，任何服务只需一行注册即可把单例解析推迟到共享进程通道之上——这就是设置同步、扩展管理等"看似本地"的服务实际运行在共享进程的机制。

Sources: [sharedProcessService.ts](src/vs/workbench/services/sharedProcess/electron-browser/sharedProcessService.ts#L33-L67) [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1047-L1063) [services.ts](src/vs/platform/ipc/electron-browser/services.ts#L62-L94)

## 小结：进程模型的分层原则

回望整套设计，可以提炼出四条贯穿性原则。**协议与传输正交**：`IChannel`/`IMessagePassingProtocol` 让同一份服务代码在 Electron IPC、MessagePort、TCP 套接字、child_process 四种载体间自由迁移；**进程惰性化**：共享进程等待首个窗口连接、PTY 宿主按需启动，把冷启动成本压到最低；**端口即权能**：主进程是唯一的端口分发者，每个连接的 `ctx`（`main`、`window:${id}`）配合 `StaticRouter` 构成最简路由体系；**生命周期显式握手**：从 `ipcReady`/`initDone` 到 `windowLifecycleGraceTime`，进程间的就绪与退出从不依赖隐式时序，而由可观测的消息序列保证。理解了这四条原则，再阅读 `src/vs/code` 下任何进程入口或 `platform` 下任何 `*Ipc.ts` 文件，结构都会变得一目了然。

Sources: [ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L828-L879) [sharedProcess.ts](src/vs/platform/sharedProcess/electron-main/sharedProcess.ts#L124-L145) [utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L466-L517)

## 延伸阅读

- [platform 层：平台服务全景与 IPC 通信基础设施](10-platform-ceng-ping-tai-fu-wu-quan-jing-yu-ipc-tong-xin-ji-chu-she-shi)：通道协议在 platform 层的服务化封装全景。
- [扩展宿主架构：mainThread 与 extHost 的 RPC 通道模式](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi)：本页的 UtilityProcess 与通道协议在扩展系统中的具体应用。
- [分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)：进程模型所处的宏观分层语境。
- [远程开发架构：server 层与 remote 运行时](28-yuan-cheng-kai-fa-jia-gou-server-ceng-yu-remote-yun-xing-shi)：`ipc.net` 与 server 进程模型在远程场景的延伸。
