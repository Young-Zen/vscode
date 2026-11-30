VS Code 的扩展运行在一个与窗口（渲染进程）相互隔离的独立进程中，两者之间的一切交互都通过一条精心设计的 RPC 通道完成。本页深入剖析这条通道的完整实现：从类型化的 `ProxyIdentifier` 寻址、单一契约文件 `extHost.protocol.ts` 的双向注册表、`RPCProtocol` 的二进制线格式与消息分发，到进程启动时的握手流程与两侧参与者的装配机制。阅读本页要求已了解[分层架构总览](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)中 workbench 层的位置，以及[依赖注入体系](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce)中装饰器注入的语义。

Sources: [extHost.protocol.ts](src/vs/workbench/api/common/extHost.protocol.ts#L140-L160)

## 进程拓扑：一契约、两进程、多传输

扩展宿主架构的核心是一条不变式：**扩展代码永远不直接触碰工作台内部 API**，它对编辑器、终端、文件系统的所有操作都被转换为跨进程消息。渲染进程一侧是 `mainThread*.ts` 系列类（例如 `MainThreadCommands`、`MainThreadWorkspace`），它们持有工作台真实服务；扩展宿主进程一侧是 `extHost*.ts` 系列类（例如 `ExtHostCommands`），它们实现 `vscode` API 的宿主侧逻辑。两个进程之间只有一条 `IMessagePassingProtocol` 消息流，两端各挂一个 `RPCProtocol` 实例负责消息的编解码与分发。

Sources: [extensionHostManager.ts](src/vs/workbench/services/extensions/common/extensionHostManager.ts#L249-L258)

```mermaid
flowchart LR
    subgraph Renderer["渲染进程（mainThread 侧）"]
        EHM["ExtensionHostManager<br/>_createExtensionHostCustomers"]
        RP1["RPCProtocol（渲染端）"]
        MT["MainThread* 参与者<br/>@extHostNamedCustomer"]
    end
    subgraph ExHost["扩展宿主进程（独立 Node 进程）"]
        EHP["extensionHostProcess.ts"]
        RP2["RPCProtocol（宿主端）"]
        EH["ExtHost* 服务<br/>（ExtHostCommands 等）"]
        API["vscode API 工厂"]
    end
    MP["MessagePort / Socket / 管道<br/>（VSBuffer 二进制帧）"]
    EHM --> RP1
    RP1 --> MT
    EHP --> RP2
    RP2 --> EH
    EH --> API
    RP1 <--> MP
    MP <--> RP2
```

理解上图需要先明确传输层的可替换性。桌面场景下，渲染进程通过 `ExtensionHostStarter` 创建宿主进程，再经由共享进程工作者转交一条 Electron `MessagePort`，渲染侧将其包装为 `onMessage`/`send` 二元组（本地进程宿主）；而 `extensionHostProcess.ts` 的同一入口还支持 Socket（带重连宽限期）与命名管道两种连接方式，服务远程与简单调试场景。无论哪种传输，上层 `RPCProtocol` 与业务参与者完全无感——装配逻辑（`extensionHostManager.ts` 位于 `common/`）对本地进程、Web Worker 与远程宿主是同一份代码。

Sources: [localProcessExtensionHost.ts](src/vs/workbench/services/extensions/electron-browser/localProcessExtensionHost.ts#L410-L450)
Sources: [extensionHostProcess.ts](src/vs/workbench/api/node/extensionHostProcess.ts#L180-L291)

## ProxyIdentifier：通道的类型化寻址

RPC 体系的基石是一个 86 行的小文件。`IRPCProtocol` 接口只暴露五个方法：`getProxy`（获取对端代理）、`set`（注册本端可被对端调用的实例）、`assertRegistered`、`drain` 与 `dispose`。`ProxyIdentifier<T>` 为每个通道生成两个身份：`sid`（字符串名，用于日志与调试）和 `nid`（自增数字，**线上传输用的真实地址**）。关键约束在于 `nid` 由模块加载时 `createProxyIdentifier` 的调用顺序决定（`++ProxyIdentifier.count`），而两个进程打包的是同一份 `extHost.protocol.ts`，因此数字编号在两侧必然一致——这是无需握手协商的隐式协议。

Sources: [proxyIdentifier.ts](src/vs/workbench/services/extensions/common/proxyIdentifier.ts#L13-L53)

类型层面由两个映射类型保证调用安全。`Proxied<T>` 把形状接口中的每个方法改写为返回 `Promise<Dto<...>>` 的签名——这意味着**所有跨进程调用天然异步**，任何同步假设都会在编译期被拒绝；`Dto<T>` 则递归地将带 `toJSON` 的对象替换为其序列化形态、把函数类型抹为 `never`（函数无法跨 JSON 边界传递），同时放行 `VSBuffer` 与 `CancellationToken` 这两个被 RPC 逻辑特殊理解的类型。当你看到形状接口参数里出现 `UriComponents` 而不是 `URI` 时，正是 `Dto` 映射在起作用。

Sources: [proxyIdentifier.ts](src/vs/workbench/services/extensions/common/proxyIdentifier.ts#L59-L74)

此外还有一个显式优化通道：`SerializableObjectWithBuffers<T>` 包装器把大块二进制从 JSON 字符串中拆出，以长度前缀的原始字节段附在消息尾部传输，避免 base64 膨胀与反复编解码。

Sources: [proxyIdentifier.ts](src/vs/workbench/services/extensions/common/proxyIdentifier.ts#L80-L86)

## extHost.protocol.ts：单一契约文件

`extHost.protocol.ts` 长达 4478 行，是两侧共享的**唯一契约**。文件主体是形状接口（Shape）的海洋：每个接口以 `$` 前缀方法声明一组的可远程调用能力，例如 `MainThreadCommandsShape` 定义了 `$registerCommand`、`$executeCommand` 等五个方法。`$` 前缀不只是命名习惯——`RPCProtocol` 创建代理时只拦截以 `$` 开头的属性访问并将其转化为远程调用，其余属性访问直接透传，这是代理层的硬性分界线。

Sources: [extHost.protocol.ts](src/vs/workbench/api/common/extHost.protocol.ts#L154-L160)
Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L269-L283)

文件尾部是两个方向相反的注册表。`MainContext`（约 90 个标识符）指向**渲染侧实现**的通道，供宿主进程调用工作台能力；`ExtHostContext`（约 80 个标识符）指向**宿主侧实现**的通道，供渲染进程回调宿主（激活事件、命令贡献、诊断推送等）。注意每个标识符的类型参数与字符串名可以不同（如 `MainThreadLanguageModelTools` 的字符串名是 `'MainThreadChatSkills'`），真正上线的只有数字 `nid`，字符串仅用于日志可读性。

| 注册表 | 实现所在进程 | 文件命名模式 | 典型调用方 |
| --- | --- | --- | --- |
| `MainContext`（MainThread*Shape） | 渲染进程 | `api/browser/mainThread*.ts` | ExtHost 服务（`getProxy(MainContext.…)`） |
| `ExtHostContext`（ExtHost*Shape） | 扩展宿主进程 | `api/common/extHost*.ts` | MainThread 参与者（`getProxy(ExtHostContext.…)`） |

Sources: [extHost.protocol.ts](src/vs/workbench/api/common/extHost.protocol.ts#L4299-L4477)
Sources: [extHostCustomers.ts](src/vs/workbench/services/extensions/common/extHostCustomers.ts#L17-L22)

新增一条通道的标准流程因此完全对称：在契约文件里定义形状接口（参数与返回值必须可序列化）→ 在对应方向的注册表里 `createProxyIdentifier` → 在实现侧写实现类并注册 → 在调用侧 `getProxy` 拿代理。这套纪律是 VS Code 能够维持上百条通道而不错线的关键。

Sources: [extHost.protocol.ts](src/vs/workbench/api/common/extHost.protocol.ts#L4289-L4297)

## RPCProtocol：线格式、分发与可靠性机制

`RPCProtocol` 构造函数只做一件结构性的事：把传输层 `onMessage` 事件接到自己的 `_receiveOneMessage` 上，其余都是无状态编解码。线格式是手工布局的二进制帧：1 字节消息类型 + 4 字节请求号 `req` 起头，其后按类型携带载荷——请求帧中 `rpcId` 占 1 字节、方法名是 1 字节长度前缀的短字符串、参数是 4 字节长度前缀的 JSON 字符串。`req` 由 `_remoteCall` 的 `++this._lastMessageId` 分配，是响应与请求配对的唯一凭据。

Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L127-L163)
Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L516-L523)

全部 12 种消息类型构成一个精简但完备的会话协议：

| 类型 | 值 | 方向语义 | 说明 |
| --- | --- | --- | --- |
| `RequestJSONArgs` / `RequestJSONArgsWithCancellation` | 1/2 | 调用 | 参数整体 JSON 序列化 |
| `RequestMixedArgs` / `...WithCancellation` | 3/4 | 调用 | 逐参数标记 `ArgType`，支持二进制 |
| `Acknowledged` | 5 | 反向 | 收到请求即回执，用于活性检测 |
| `Cancel` | 6 | 调用侧 | 取消对端正在执行的请求 |
| `ReplyOKEmpty` / `ReplyOKVSBuffer` / `ReplyOKJSON` / `ReplyOKJSONWithBuffers` | 7-10 | 响应 | 按 result 形态选择最省的编码 |
| `ReplyErrError` / `ReplyErrEmpty` | 11/12 | 响应 | 错误经 `transformErrorForSerialization` 后回传 |

Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L918-L969)

**参数序列化有两条路径**。默认走整体 `JSON.stringify`；一旦参数数组中出现 `VSBuffer`、`SerializableObjectWithBuffers` 或 `undefined`，就切换为 Mixed 模式——每个参数前加 1 字节 `ArgType` 标记，字符串参数仍走 JSON、缓冲区走长度前缀原字节、含缓冲区对象则以 `$$ref$$` 占位符引用外部缓冲区列表。响应侧同理：`serializeReplyOK` 按 `undefined`/`VSBuffer`/`SerializableObjectWithBuffers`/普通对象四分支选择帧类型。这种"按需降级"的设计让绝大多数小参数调用保持单段 JSON 的简单性，只为大负载付出额外布局成本。

Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L699-L770)
Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L826-L837)

**取消与活性检测**是两个容易被忽略但极重要的机制。调用侧 `_remoteCall` 会检测参数末尾是否为 `CancellationToken`，若是则注册取消监听、在取消时发送 `Cancel` 帧；接收侧 `_receiveRequest` 为带取消的请求创建 `CancellationTokenSource` 并把 token 追加到参数末尾，取消帧到达时直接 `token.cancel()`。活性方面，每个发出的请求都会得到对端的 `Acknowledged` 回执，`RPCProtocol` 据此维护 3 秒无回执即判定 `Unresponsive` 的状态机，并通过 `onDidChangeResponsiveState` 向上告警——这正是"扩展宿主无响应"提示与窗口行为切换的数据来源。

Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L461-L496)
Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L351-L380)
Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L195-L236)

**远程场景的 URI 变换**同样内建在协议层：`RPCProtocol` 可携带一个 `IURITransformer`，出站序列化时经 replacer 改写 `$mid === MarshalledId.Uri` 的对象，入站分发前对参数做 `transformIncomingURIs`。宿主端构造时传入由远程 authority 生成的变换器，渲染端（本地方向）传 `null`——因此本地场景零开销，远程场景 URI 在两个命名空间间自动映射。

Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L93-L121)
Sources: [extensionHostMain.ts](src/vs/workbench/api/common/extensionHostMain.ts#L168-L181)

## 握手与装配：两侧如何达成一致

通道的建立是一个严格的三步握手。渲染进程先准备端口监听，再启动宿主进程；宿主进程完成自身引导后发送 `Ready`；渲染进程收到后回传 `IExtensionHostInitData`（扩展清单、工作区、环境等）；宿主校验 commit 版本一致性、发送 `Initialized`，握手完成，此后帧流上跑的就是上节的 RPC 协议。注意 `Ready`/`Initialized`/`Terminate` 是与 RPC 帧复用同一信道的另一套简单消息类型（定义于 `extensionHostProtocol.ts`），宿主侧还有一层包装在 `Terminate` 到达时直接终止进程而非让其进入 RPC 分发。

Sources: [localProcessExtensionHost.ts](src/vs/workbench/services/extensions/electron-browser/localProcessExtensionHost.ts#L376-L377)
Sources: [localProcessExtensionHost.ts](src/vs/workbench/services/extensions/electron-browser/localProcessExtensionHost.ts#L465-L520)

```mermaid
sequenceDiagram
    participant R as 渲染进程 localProcessExtensionHost
    participant S as ExtensionHostStarter
    participant E as extensionHostProcess
    R->>S: createExtensionHost()
    R->>R: acquirePort('vscode:startExtensionHostMessagePortResult')
    R->>E: 启动进程（env: VSCODE_ESM_ENTRYPOINT=extensionHostProcess）
    S-->>R: 转交 MessagePort
    E->>R: 帧 Ready
    R->>E: IExtensionHostInitData（JSON）
    E->>E: 校验 commit、启动看门狗
    E->>R: 帧 Initialized
    Note over R,E: RPC 通道就绪，两侧开始装配参与者
```

Sources: [extensionHostProcess.ts](src/vs/workbench/api/node/extensionHostProcess.ts#L321-L371)

**渲染侧装配**发生在 `ExtensionHostManager._createExtensionHostCustomers`：先创建 `RPCProtocol`（可注入 RPC 日志器用于开发诊断），然后手工构造 `IInternalExtHostContext` 对象——它就是 `IRPCProtocol` 加上运行位置元数据的组合。接着遍历 `ExtHostCustomersRegistry` 中登记的全部参与者类，逐一通过 DI 容器实例化，并把命名参与者的实例写入 `rpcProtocol.set(id, instance)`，使渲染侧成为这些通道的可寻址端点。最后 `assertRegistered` 一次性校验所有主线程标识符都有实现，任何缺失在启动期即报错而非静默死通道。

Sources: [extensionHostManager.ts](src/vs/workbench/services/extensions/common/extensionHostManager.ts#L283-L315)

**宿主侧装配**分两步。`ExtensionHostMain` 构造函数创建自己的 `RPCProtocol`（携带 URI 变换器），把 `ExtHostRpcService` 作为 DI 服务注册——这个服务只是把 `getProxy`/`set` 等五个方法绑定转发给底层协议，从而让宿主侧参与者能以标准的构造注入方式拿到 RPC 能力（对比渲染侧直接操作 context 对象）。第二步在扩展首次激活时：`createApiFactoryAndRegisterActors` 从服务集合解析全部 ExtHost 实例，然后用连续的 `rpcProtocol.set(ExtHostContext.…, instance)` 把它们登记为可寻址端点——文件里的注释直白地写着 "register addressable instances"。

Sources: [extensionHostMain.ts](src/vs/workbench/api/common/extensionHostMain.ts#L168-L181)
Sources: [extHostRpcService.ts](src/vs/workbench/services/extensions/common/extHostRpcService.ts#L10-L32)
Sources: [extHost.api.impl.ts](src/vs/workbench/api/common/extHost.api.impl.ts#L185-L274)

两侧装配完成后还有一个闭环：`MainThreadExtensionService` 在构造时把 `getProxy(ExtHostContext.ExtHostExtensionService)` 包装成 `IExtensionHostProxy` 回填给 `ExtensionHostManager`（渲染进程由此获得调用宿主的句柄），同时把 `MainContext` 全部标识符列表上报，供 `assertRegistered` 校验。这是理解启动时序的关键一环：**代理的获取可以早于对端实例的注册**，`Proxy` 对象只是惰性分发器，首个真正调用发生时对端早已就绪。

Sources: [mainThreadExtensionService.ts](src/vs/workbench/api/browser/mainThreadExtensionService.ts#L33-L59)

## 参与者的声明：装饰器与副作用导入

渲染侧参与者的注册方式极具特色：`MainThreadCommands` 等类通过 `@extHostNamedCustomer(MainContext.MainThreadCommands)` 装饰器在**类定义求值时**把自己登记进全局注册表，而让这些模块被求值的手段是 `extensionHost.contribution.ts` 中一长串无引用的副作用导入（`import './mainThreadCommands.js'` 等）。这解释了为什么该文件看起来"什么都没做"却至关重要——删掉一行导入，对应通道就会在 `assertRegistered` 处炸掉。带标识符的命名参与者会被 `set` 到协议上；不带标识符的 `@extHostCustomer` 参与者（如需要 context 但不需要被对端直接调用的类）只实例化不注册。

Sources: [mainThreadCommands.ts](src/vs/workbench/api/browser/mainThreadCommands.ts#L26-L37)
Sources: [extensionHost.contribution.ts](src/vs/workbench/api/browser/extensionHost.contribution.ts#L31-L122)
Sources: [extHostCustomers.ts](src/vs/workbench/services/extensions/common/extHostCustomers.ts#L39-L78)

宿主侧则完全复用 DI 体系的单例机制：`extHost.common.services.ts` 用 `registerSingleton` 声明各 ExtHost 服务（宿主运行在不同目标环境时由 `extHost.node.services.ts` / worker 版本覆盖实现），`ExtensionHostMain` 通过 `getSingletonServiceDescriptors` 拉取全部描述符构建 `ServiceCollection`。两侧风格不同但对称：渲染侧"装饰器 + 副作用导入 + 手工循环实例化"，宿主侧"单例注册 + 惰性解析 + API 工厂时批量 set"。

Sources: [extHost.common.services.ts](src/vs/workbench/api/common/extHost.common.services.ts#L37-L75)
Sources: [extensionHostMain.ts](src/vs/workbench/api/common/extensionHostMain.ts#L172-L181)

## 一次调用的完整旅程：扩展执行一条命令

命令系统最能体现双向通道的协作方式。扩展调用 `vscode.commands.executeCommand` 时，`ExtHostCommands`（其构造函数中 `this.#proxy = extHostRpc.getProxy(MainContext.MainThreadCommands)`）把调用序列化为请求帧发往渲染侧；`MainThreadCommands.$executeCommand` 交给工作台的 `ICommandService` 分发。若该命令由某扩展注册——即宿主侧曾调用 `$registerCommand` 在渲染侧的 `CommandsRegistry` 里留下一个存根——存根回调会**再次跨过通道**调用 `this._proxy.$executeContributedCommand`，把执行权交回宿主侧真正的处理函数。一条"扩展命令"的执行因此往返穿境两次，这正是把注册表放在渲染侧、执行体放在宿主侧的代价与收益：统一命令面板与快捷键体系无需感知进程边界，代价是跨进程往返延迟。

Sources: [extHostCommands.ts](src/vs/workbench/api/common/extHostCommands.ts#L52-L67)
Sources: [mainThreadCommands.ts](src/vs/workbench/api/browser/mainThreadCommands.ts#L64-L72)

```mermaid
sequenceDiagram
    participant X as 扩展代码（宿主进程）
    participant E as ExtHostCommands
    participant M as MainThreadCommands（渲染进程）
    participant C as ICommandService / CommandsRegistry
    X->>E: vscode.commands.executeCommand('ext.cmd')
    E->>M: RPC 帧：$executeCommand
    M->>C: commandService.executeCommand
    C->>M: 命中扩展注册的存根
    M->>E: RPC 帧：$executeContributedCommand
    E->>X: 调用扩展回调，resolve 结果
    Note over E,M: 结果沿原请求帧的 ReplyOK 返回
```

Sources: [mainThreadCommands.ts](src/vs/workbench/api/browser/mainThreadCommands.ts#L26-L72)

错误与结果的回传同样体现协议设计：宿主侧抛出的异常经 `transformErrorForSerialization` 降级为可 JSON 化的 `{ $isError, name, message, stack }`，渲染侧接收时重构为 `Error` 对象并注入 `name/stack`，调用方拿到的就是一个"像本地异常"的对象。`PendingRPCReply` 用 `LazyPromise` 包装结果——promise 在被 await 之前不分配回调链，这对高频小调用（如遥测转发）有可观的分配开销节省。

Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L416-L439)
Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L461-L514)

## 设计权衡与工程启示

| 维度 | 设计选择 | 收益 | 代价 |
| --- | --- | --- | --- |
| 契约组织 | 单文件双向注册表 | 契约可整体评审、编号天然对齐 | 文件巨大，冲突高发区 |
| 调用模型 | 一切方法返回 Promise | 无阻塞、天然支持取消 | 无法同步跨进程，API 全异步 |
| 序列化 | JSON 为主、缓冲区按需旁路 | 简单路径零心智负担 | 对象无身份、Map/Set 需 DTO 化 |
| 错误处理 | 结构化降级传输 | 异常跨进程保真 | 原型链与自定义字段丢失 |
| 启动校验 | `assertRegistered` 全量断言 | 断线在启动期暴露 | 新通道必须双侧同步落地 |

Sources: [rpcProtocol.ts](src/vs/workbench/services/extensions/common/rpcProtocol.ts#L290-L296)

对贡献者的实践启示有三。其一，形状接口的参数类型必须过 `Dto` 滤镜——`URI` 写成 `UriComponents`、类实例写成纯数据 DTO，函数参数一律禁止；需要传大块二进制时显式使用 `SerializableObjectWithBuffers`。其二，`nid` 的隐式对齐依赖两侧加载同一契约模块，因此**契约文件不允许环境分支代码**（它的导入区出现 `IURITransformer`、`VSBuffer` 等 common 类型正是这个原因）。其三，调试通道问题可直接启用 RPC 日志器（`extensionHostManager` 中按环境开关注入的 `IRPCProtocolLogger`），每条出入站帧都会记录方向、请求号、目标通道与方法名，是排查激活风暴与卡顿的第一工具。

Sources: [extensionHostManager.ts](src/vs/workbench/services/extensions/common/extensionHostManager.ts#L251-L258)
Sources: [extHost.protocol.ts](src/vs/workbench/api/common/extHost.protocol.ts#L102)

最后值得强调这套模式与[平台层 IPC 基础设施](10-platform-ceng-ping-tai-fu-wu-quan-jing-yu-ipc-tong-xin-ji-chu-she-shi)中通用 `IPC` 通道的分野：后者面向进程间事件与请求（`IMessagePassingProtocol` 也在那里定义），而扩展宿主的 `RPCProtocol` 在其上叠加了**面向对象的代理语义**——开发者写 `proxy.$method(args)`，框架负责寻址、编解码、取消与错误重构。理解这一层封装边界，是继续阅读[进程模型与 IPC](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng)与[远程开发架构](28-yuan-cheng-kai-fa-jia-gou-server-ceng-yu-remote-yun-xing-shi)中 URI 变换与多宿主管理的前提。

Sources: [proxyIdentifier.ts](src/vs/workbench/services/extensions/common/proxyIdentifier.ts#L13-L34)

## 延伸阅读

- 想了解扩展如何拿到 `vscode` 命名空间本身，以及提案 API 如何在契约之上再包一层门禁，请阅读 [扩展 API 契约：vscode.d.ts 稳定 API 与提案机制](14-kuo-zhan-api-qi-yue-vscode-d-ts-wen-ding-api-yu-ti-an-ji-zhi) 与 [提案 API 开发实战：从提案文件声明到实现与 API 测试](17-ti-an-api-kai-fa-shi-zhan-cong-ti-an-wen-jian-sheng-ming-dao-shi-xian-yu-api-ce-shi)。
- 想理解本文反复出现的装饰器注入与 `registerSingleton` 的底层机制，请阅读 [依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce)。
- 想深入传输层（`MessagePort`、`PersistentProtocol`、Socket 重连）与 Electron 进程族谱，请阅读 [进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng)。