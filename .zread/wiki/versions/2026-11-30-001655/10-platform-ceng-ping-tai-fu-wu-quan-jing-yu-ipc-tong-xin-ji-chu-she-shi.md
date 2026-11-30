platform 层是 VS Code 的"服务中枢"：它向上层（editor、workbench、code、server）提供可注入的平台服务——文件系统、配置、日志、窗口、更新、密钥存储等，同时定义了让这些服务跨进程协作的 IPC 通信基础设施。本页将从分层的职责边界出发，逐一拆解服务契约的组织方式、`src/vs/base/parts/ipc` 的通道协议栈、四种传输实现，并以 `IUpdateService` 为端到端案例展示一条通道从主进程到渲染进程的完整旅程。依赖注入的底层机制（InstantiationService 实例化细节）与进程模型的完整拓扑分别在 [依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce) 与 [进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng) 中展开。

## 分层坐标：platform 的职责边界

`src/vs/` 核心被划分为七个有序层级，每一层只允许导入位于其下方的层级。platform 处于第 2 层，官方定义是"服务注入支持与跨层共享的基础服务"——这意味着它必须对上层完全透明：`editor`、`workbench` 等任何上层都可以自由消费 platform 服务，而 platform 自身绝不允许反向依赖它们。这一约束不是口头约定，而是由自定义 ESLint 规则 `code-layering` 在构建期静态强制的：规则从文件路径中提取所属层级，比对导入语句的目标层级，违规即报错。

从全景看，`src/vs/platform` 下包含约 112 个服务目录，每个目录通常是一个自治的服务单元：`files`（文件系统提供者）、`configuration`（配置模型）、`log`（日志）、`telemetry`（遥测）、`windows`（窗口管理）、`update`（更新）、`secrets`（密钥）、`extensionManagement`（扩展管理）等。这些服务的共同特征是：接口定义在 `common` 中（纯 TypeScript，可在任何进程运行），实现则按目标环境拆分到不同子目录。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L10-L21), [.eslint-plugin-local/code-layering.ts](.eslint-plugin-local/code-layering.ts#L23-L38)

## 目录组织：服务 × 运行环境

platform 内部的目录组织遵循"服务 × 运行环境"的二维网格。以 `platform/update` 为例，其结构是理解所有 platform 服务的最佳模板：`common/` 放服务接口与 IPC 通道定义，`electron-main/` 放主进程实现（按操作系统进一步拆分为 `updateService.win32.ts`、`updateService.darwin.ts` 等），`test/` 放对应测试。环境子目录名是全仓库统一的语法，`eslint.config.js` 中的 `codeLayers` 映射明确声明了每个环境文件夹允许导入的环境范围。

| 环境文件夹 | 可用 API | 允许导入的环境 |
|---|---|---|
| `common` | 仅基础 JavaScript | — |
| `browser` | Web/DOM API | `common` |
| `node` | Node.js API | `common` |
| `electron-browser` | 浏览器 + 受限 Electron IPC | `common`、`browser` |
| `electron-utility` | Electron 实用进程 | `common`、`node` |
| `electron-main` | Electron 主进程 | `common`、`node`、`electron-utility` |

环境细分带来的一个精妙模式是**服务标识符的按环境精化**：`IEnvironmentService` 在 `common` 中定义最小接口，注释里明确告诫"保持此接口尽可能小"，非 Web 属性归入 `INativeEnvironmentService`，主进程专属属性归入 `IEnvironmentMainService`。`refineServiceDecorator` 让子环境的服务标识符复用父标识符的类型兼容性，使同一个装饰器在不同进程中解析到不同精化程度的实现。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L22-L34), [eslint.config.js](eslint.config.js#L27-L35), [src/vs/platform/environment/common/environment.ts](src/vs/platform/environment/common/environment.ts#L35-L48)

## 服务契约：createDecorator 与 registerSingleton

每个 platform 服务的起点是一个**品牌化服务标识符**。`createDecorator('updateService')` 这样的调用返回一个既是函数又是 `ServiceIdentifier<T>` 的对象：作为函数时它是参数装饰器，在构造函数参数上标记依赖；作为标识符时它携带类型信息供容器解析。装饰器调用会在目标构造函数上记录依赖清单（`$di$dependencies`），这就是 InstantiationService 能在运行时自动装配构造参数的依据。完整的服务消费写法是构造函数注入 `constructor(@IUpdateService service: IUpdateService)`，其内部机制详见 [依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce)。

服务提供则通过 `registerSingleton` 完成，其第二个参数 `InstantiationType` 决定了实例化时机，这是 platform 服务设计中少有的需要开发者显式权衡的性能决策点：

| InstantiationType | 语义 | 适用场景 |
|---|---|---|
| `Eager`（0） | 一旦有消费者依赖它就立即实例化 | 少数启动关键路径服务；代价是可能执行用不上的前置工作 |
| `Delayed`（1） | 第一次被实际使用时才实例化 | 官方推荐的默认选择；配合 `supportsDelayedInstantiation` 还能容忍延迟初始化 |

`registerSingleton` 将 `(id, SyncDescriptor)` 对推入模块级注册表 `_registry`，各入口文件（如 `workbench.common.main.ts`）在启动时批量收集这些描述符构建服务集合。在更新服务案例中我们还会看到另一种注册路径——`registerMainProcessRemoteService`，它把"单例注册"与"IPC 通道绑定"合二为一。

Sources: [src/vs/platform/instantiation/common/instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L106-L126), [src/vs/platform/instantiation/common/extensions.ts](src/vs/platform/instantiation/common/extensions.ts#L11-L33)

## IPC 基础设施：从传输到通道的四层抽象

VS Code 的 IPC 设计采用严格的分层抽象，核心实现在 `src/vs/base/parts/ipc/common/ipc.ts` 中（约 1360 行，属于 base 层，因此能被所有进程类型复用）。其分层自下而上为：**传输协议**（`IMessagePassingProtocol`，只要求 `send(VSBuffer)` 与 `onMessage` 两个成员）→ **通道编解码**（`ChannelServer`/`ChannelClient`，负责请求复用、序列化与响应分发）→ **连接枢纽**（`IPCServer`/`IPCClient`，管理多客户端连接与通道注册表）→ **服务桥接**（`ProxyChannel` 与手写 Channel 类，把通道翻译成服务接口）。上层永远只面对 `IChannel` 这一最小抽象。

```mermaid
flowchart TD
    subgraph 服务层["服务桥接层"]
        PC["ProxyChannel.fromService / toService"]
        HC["手写 Channel 类<br/>如 UpdateChannel"]
    end
    subgraph 枢纽层["连接枢纽层"]
        SRV["IPCServer<br/>多客户端 / 通道注册表"]
        CLI["IPCClient<br/>既是客户端也是服务端"]
    end
    subgraph 编解码层["通道编解码层"]
        CS["ChannelServer<br/>请求分派 / 响应序列化"]
        CC["ChannelClient<br/>请求 id 复用 / 取消传播"]
    end
    subgraph 传输层["传输协议层 IMessagePassingProtocol"]
        T1["Electron IPC<br/>ipcMain/ipcRenderer"]
        T2["MessagePort<br/>postMessage"]
        T3["Node child_process<br/>process.send"]
        T4["net / WebSocket<br/>NodeSocket + 帧协议"]
    end
    PC --> SRV
    HC --> SRV
    SRV --> CS
    CLI --> CS
    CLI --> CC
    SRV --> CC
    CS --> T1 & T2 & T3 & T4
    CC --> T1 & T2 & T3 & T4
```

**通道协议语义**刻意做得极小：`IChannel.call(command, arg, cancellationToken)` 返回一个 Promise，`IChannel.listen(event, arg)` 返回一个事件流。服务端的 `IServerChannel` 只是增加了 `ctx` 上下文参数以区分多个客户端。所有方法调用与事件订阅在 wire 上被编码为四种请求类型（`req`/`cancel`/`subscribe`/`unsubscribe`，编号 100–103）和五种响应类型（`init`/`reply`/`replyErr`/`replyErrObj`/`event`，编号 200–204），每条消息携带自增的请求 `id` 以支持复用与取消。

Sources: [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L25-L38), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L40-L106)

### 线格式：VQL 序列化

消息体的序列化是一套自研的二进制格式：`serialize` 按值类型写入一个字节的类型标记（Undefined=0、String=1、Buffer=2、VSBuffer=3、Array=4、Object=5、Int=6），字符串与 Buffer 前置**变长数量编码**（Variable-length Quantity，每 7 位一节、最高位表示续传）表达长度，普通对象则降级为 `JSON.stringify`。这解释了一个重要约束：跨通道传递的对象必须是可 JSON 序列化的，`URI`、`RegExp` 等富类型需要靠 `revive` 在接收端"复活"。

```mermaid
flowchart LR
    A["调用 call('checkForUpdates', true)"] --> B["BufferWriter<br/>header=[100, id, 'update', 'checkForUpdates']"]
    B --> C["serialize: 类型标记 + VQL 长度 + 数据体"]
    C --> D["IMessagePassingProtocol.send(VSBuffer)"]
    D --> E["对端 deserialize → onRawMessage 分派"]
    E --> F["ChannelServer 调用 IServerChannel.call"]
    F --> G["sendResponse: [201, id, result]"]
```

Sources: [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L160-L209), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L268-L325)

### ChannelServer 与 ChannelClient：协议的两端

`ChannelServer` 持有通道注册表 `Map<string, IServerChannel>`，收到消息后按类型分派：Promise 请求转发给对应通道的 `call`，事件订阅转发给 `listen`，取消与退订则释放活跃请求。一个值得注意的健壮性设计是**待处理请求缓冲**：客户端可能在服务端注册通道之前就发起请求（渲染进程启动早于主进程注册完成），`ChannelServer` 会把这些请求挂起，超过 `timeoutDelay`（默认 1000 毫秒）才报错，通道注册后立即冲洗缓冲。这消除了进程间启动时序的整类竞态问题。

客户端一侧，`ChannelClient.getChannel(name)` 返回的是一个惰性闭包对象——`call` 触发 `requestPromise`（分配自增 id、注册响应 handler、支持 CancellationToken 取消传播），`listen` 触发 `requestEvent`。请求方永远不阻塞等待连接建立：`IPCServer.getChannel` 在连接尚未就绪时通过 `getDelayedChannel` 把通道包装为"连接就绪后自动转发"的占位实现，`listen` 用 `Relay` 事件在通道就绪后重放接线。此外 `IPCServer.getMulticastEvent` 实现了多客户端事件聚合：第一个监听者出现时通过 `EventMultiplexer` 接入所有匹配连接，最后一个监听者移除时自动断开——这是 lazy 事件模型在分布式语境下的延伸。

Sources: [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L332-L352), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L560-L578), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1047-L1060), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L931-L983)

`IPCServer` 是面向"一个服务端多客户端"场景的门面：构造时接收 `ClientConnectionEvent`（每当新客户端接入就触发 `{protocol, onDidClientDisconnect}`），为每个客户端创建独立的 `ChannelServer`/`ChannelClient` 对，并把已有通道批量注册给新连接。`IPCClient` 则是单连接两端的合体——构造时先序列化发送自己的 `ctx` 标识，然后同时持有 `ChannelClient`（发起调用）与 `ChannelServer`（承接调用），因此任意两个进程间的连接本质上都是双向对等的。当同一通道由多个客户端提供（例如多个窗口各自提供 `urlHandler`）时，`StaticRouter` 或自定义过滤函数配合路由选择目标客户端。

Sources: [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L828-L879), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1008-L1045), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1095-L1117)

## 四种传输实现：同一个协议，四种载体

`IMessagePassingProtocol` 的全部实现只有两个方法，这使得通道层对底层载体完全无感。仓库中存在四种传输实现，分别对应不同的进程对：

| 传输 | 实现文件 | 承载的进程对 | 关键特性 |
|---|---|---|---|
| Electron IPC | `ipc.electron.ts`（common 协议 / electron-main 服务端 / electron-browser 客户端） | 主进程 ↔ 渲染进程 | 复用 `ipcMain`/`ipcRenderer` 的 `vscode:message`/`vscode:hello`/`vscode:disconnect` 频道名 |
| MessagePort | `ipc.mp.ts` | 主进程 ↔ 共享进程、主进程 ↔ 实用进程、渲染进程 ↔ 共享进程 | `postMessage` 风格；空帧过滤防止反序列化崩溃 |
| child_process | `ipc.cp.ts`（node） | 父进程 ↔ fork 出的 Node 子进程 | 经 `process.send` 传输但需 base64 编码，注释自评性能不佳，推荐迁移到具名管道 |
| net / WebSocket | `ipc.net.ts`（common + node） | 主进程 ↔ CLI（具名管道）、浏览器客户端 ↔ 服务器（WebSocket）、远程开发 | 13 字节帧头 + ack/keepalive 的 `PersistentProtocol` |

前三种实现都很薄——`ipc.mp.ts` 的 `Protocol` 只是把 `MessagePort` 的 `onmessage` 适配为 `Event<VSBuffer>` 并在发送端 `postMessage`；`ipc.cp.ts` 的 `Server` 复用 `IPCServer` 但把收发降级为 base64 字符串。真正的重量级实现是 `ipc.net.ts`：`NodeSocket` 封装原生 TCP/管道 socket，`WebSocketNodeSocket` 在其上叠加 RFC 6455 帧编码与 permessage-deflate 压缩，`Protocol` 再叠加自研帧协议——每帧 13 字节头（1 字节类型 + 4 字节 id + 4 字节 ack + 4 字节长度），消息类型涵盖 Regular、Control、Ack、Disconnect、ReplayRequest、Pause/Resume（写入端流控）与 KeepAlive。

```mermaid
sequenceDiagram
    participant A as 写入端 ProtocolWriter
    participant N as NodeSocket/WebSocket
    participant R as 读取端 ProtocolReader
    A->>N: 帧 [type=Regular, id, ack, data]
    Note over A,R: 13 字节帧头 + 载荷
    N->>R: socket data → 帧解析
    R-->>A: ack 累进（最迟 2 秒）
    A->>N: 20 秒未收到 ack 且无入站数据 → 判定超时重连
    Note over A,R: 断线后 3 小时宽限期内<br/>ReplayRequest 重发未确认消息
```

`PersistentProtocol` 的确认机制使这套 IPC 具备了面向不可靠网络的弹性：发送的消息在收到 ack 前驻留队列，超时触发重连后通过 `ReplayRequest` 重放未确认消息；keepalive 每 5 秒发送以防止 OS 掐断空闲连接；`Pause`/`Resume` 消息实现接收方对发送方的背压控制。这些常量（2 秒 ack 延迟、20 秒超时、3 小时重连宽限、5 秒 keepalive）集中定义在 `ProtocolConstants` 中。

Sources: [src/vs/base/parts/ipc/common/ipc.mp.ts](src/vs/base/parts/ipc/common/ipc.mp.ts#L42-L66), [src/vs/base/parts/ipc/node/ipc.cp.ts](src/vs/base/parts/ipc/node/ipc.cp.ts#L19-L37), [src/vs/base/parts/ipc/common/ipc.net.ts](src/vs/base/parts/ipc/common/ipc.net.ts#L263-L313), [src/vs/base/parts/ipc/node/ipc.net.ts](src/vs/base/parts/ipc/node/ipc.net.ts#L814-L874)

## ProxyChannel：服务与通道的自动桥接

有了通道层，还差最后一步：把"服务接口"翻译成"通道调用"。仓库提供两条路线，`ProxyChannel` 是其中的自动化路线。`ProxyChannel.fromService(service)` 在服务端把任意服务对象反向包装为 `IServerChannel`：遍历属性找到所有 `onXxx` 命名的事件并预缓冲（`Event.buffer`），`call` 调用按属性名动态分发到方法。`ProxyChannel.toService(channel)` 在客户端用 ES `Proxy` 正向生成服务桩：方法访问返回一个转发到 `channel.call` 的 async 函数，`onXxx` 事件访问返回 `channel.listen`，并在返回值上自动执行 `revive` 恢复富类型。

官方注释明确了这套自动桥接的约束：marshalling 只自动转换 `URI` 与 `RegExp`；事件必须遵循 `onUpperCase` 命名约定；`CancellationToken` 暂不支持。`app.ts` 中的通道注册代码展示了真实用法的混合形态——简单服务直接 `ProxyChannel.fromService(accessor.get(IEncryptionMainService))`，需要精细控制的（如 `unbufferedEvents: ['onDidCreateBrowserView']` 避免事件重放）传入选项。

| 维度 | 手写 Channel + ChannelClient | ProxyChannel 自动桥接 |
|---|---|---|
| 类型安全 | 客户端类显式实现服务接口，编译期保证契约 | `Proxy` 动态分发，契约靠约定与测试保障 |
| 初始状态同步 | 可实现 `_getInitialState` 之类的握手命令（见 UpdateChannelClient） | 无内建机制，需调用方自行处理 |
| 特殊事件控制 | 完全自由 | 通过 `unbufferedEvents` 选项做有限定制 |
| 维护成本 | 每个方法/事件两处样板代码 | 接近零样板，接口变更即生效 |
| 典型用户 | `update`、`logger` 等有状态机语义的服务 | `userDataProfiles`、`encryption`、`process` 等方法型服务 |

Sources: [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1119-L1170), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L1235-L1289)

## 端到端案例：IUpdateService 的通道之旅

`platform/update` 是手写通道路线的完整标本，五个文件串起一条清晰的链路。第一环是接口定义：`common/update.ts` 声明 `IUpdateService` 与全部状态机类型（`StateType` 从 Uninitialized 到 Ready 的 12 个状态），这一文件被主进程实现与渲染进程客户端共同依赖，构成两端共享的契约。第二环是通道编码：`common/updateIpc.ts` 中 `UpdateChannel implements IServerChannel` 用 switch 语句把字符串命令映射到服务方法，`UpdateChannelClient implements IUpdateService` 做反向封装——构造时订阅 `onStateChange` 事件并调用 `_getInitialState` 命令同步初始状态，每个方法转发为 `channel.call`。

```mermaid
sequenceDiagram
    participant W as 渲染进程代码
    participant C as UpdateChannelClient<br/>(渲染进程单例)
    participant P as Electron IPC 传输
    participant S as ChannelServer<br/>(主进程)
    participant U as UpdateChannel →<br/>updateService 实例
    W->>C: checkForUpdates(true)
    C->>P: channel.call('checkForUpdates', true)
    P->>S: 帧 [100, id, 'update', 'checkForUpdates']
    S->>U: updateService.checkForUpdates(true)
    U-->>S: Promise<void> 完成
    S-->>P: 帧 [201, id, undefined]
    P-->>C: Promise resolve
    Note over U,C: 状态迁移通过 listen('onStateChange')<br/>以 [204, id, state] 帧异步推送
```

第三环是主进程注册：`code/electron-main/app.ts` 的 `initChannels` 方法里，`accessor.get(IUpdateService)` 取出主进程实现，包上 `new UpdateChannel(updateService)` 后注册到 `mainProcessElectronServer` 的 `'update'` 通道名下。第四环是渲染进程装配：`workbench/services/update/electron-browser/updateService.ts` 全文只有一行有效代码——`registerMainProcessRemoteService(IUpdateService, 'update', { channelClientCtor: UpdateChannelClient })`。第五环是装配胶水：`platform/ipc/electron-browser/services.ts` 中的 `registerMainProcessRemoteService` 把这行调用翻译为 `registerSingleton(IUpdateService, new SyncDescriptor(MainProcessRemoteServiceStub, [...], true))`，Stub 实例化时注入 `IMainProcessService`，取到 `'update'` 通道后按选项分流：给了 `channelClientCtor` 就 `createInstance` 出 `UpdateChannelClient`，否则退化为 `ProxyChannel.toService` 动态桩。

这条链路揭示了一个设计原则：**上层代码只依赖 `IUpdateService` 接口，完全不感知背后是本地对象还是远程代理**。切换服务的宿主进程（例如把更新逻辑从主进程搬到共享进程）只需替换注册调用，消费方零改动。

Sources: [src/vs/platform/update/common/update.ts](src/vs/platform/update/common/update.ts#L20-L90), [src/vs/platform/update/common/updateIpc.ts](src/vs/platform/update/common/updateIpc.ts#L11-L58), [src/vs/code/electron-main/app.ts](src/vs/code/electron-main/app.ts#L1432-L1435), [src/vs/workbench/services/update/electron-browser/updateService.ts](src/vs/workbench/services/update/electron-browser/updateService.ts#L6-L10), [src/vs/platform/ipc/electron-browser/services.ts](src/vs/platform/ipc/electron-browser/services.ts#L17-L58)

## 进程拓扑：通道注册的枢纽

通道必须附着在具体的进程对上。`platform/ipc` 目录本身定义了枢纽抽象：`common/services.ts` 的 `IRemoteService` 接口（`getChannel`/`registerChannel`）是一切"通往远端进程的通道集合"的契约，`common/mainProcessService.ts` 用 `IPCServer + StaticRouter` 实现了进程内版本，`electron-browser/mainProcessService.ts` 则实现了基于 Electron `ipcRenderer` 的渲染进程版本——`new IPCElectronClient('window:${windowId}')` 以窗口 id 作为自己的 ctx 标识接入主进程。

```mermaid
flowchart TB
    subgraph Renderer["渲染进程"]
        MPS["ElectronIPCMainProcessService<br/>(IMainProcessService)"]
        SPS["SharedProcessService"]
    end
    subgraph Main["Electron 主进程"]
        EIPC["ElectronIPCServer<br/>(vscode:hello/message)"]
        NP["NodeIPCServer<br/>(具名管道 mainIPCHandle)"]
        HUB["initChannels 通道枢纽<br/>update/policy/storage/logger/<br/>nativeHost/webview/menubar/..."]
        MP["MessageChannelMain<br/>port1/port2"]
    end
    subgraph Shared["共享进程"]
        SC["通道服务端"]
    end
    subgraph Utility["实用进程"]
        UC["扩展宿主等"]
    end
    CLI["CLI / 第二实例"] 
    WEB["浏览器客户端"]
    SRV["server 进程"]
    MPS -->|"Electron IPC"| EIPC
    EIPC --> HUB
    SPS -->|"acquirePort(nonce)"| MP
    MP --> SC
    EIPC -->|"MessagePortMain 转交"| SC
    EIPC -->|"MessagePortMain 转交"| UC
    CLI -->|"connect(named pipe)"| NP
    WEB -->|"WebSocket"| SRV
    SRV -->|"nodeipc"| NP
```

主进程是整个通道拓扑的注册中心。`app.ts` 中 `const mainProcessElectronServer = new ElectronIPCServer()` 创建基于 `ipcMain` 的服务端，随后的 `initChannels` 集中注册了三十余个通道——`update`、`policy`、`storage`、`logger`、`nativeHost`、`webview`、`menubar`、`url`、`encryption`、扩展宿主启动器等。渲染进程侧的装配则发生在 `workbench/electron-browser/desktop.main.ts`：第 196 行创建 `ElectronIPCMainProcessService` 并塞入 `serviceCollection`，紧随其后第 209 行就直接用它取 `'logger'` 通道构造 `LoggerChannelClient`——注意这是在 `registerSingleton` 收集机制之外的手工早期装配，因为日志服务必须在任何其他服务之前就绪。

Sources: [src/vs/platform/ipc/common/services.ts](src/vs/platform/ipc/common/services.ts#L8-L14), [src/vs/platform/ipc/electron-browser/mainProcessService.ts](src/vs/platform/ipc/electron-browser/mainProcessService.ts#L14-L35), [src/vs/code/electron-main/app.ts](src/vs/code/electron-main/app.ts#L734-L734), [src/vs/code/electron-main/app.ts](src/vs/code/electron-main/app.ts#L1394-L1550), [src/vs/workbench/electron-browser/desktop.main.ts](src/vs/workbench/electron-browser/desktop.main.ts#L196-L214)

### MessagePort 中转：渲染进程如何连到共享进程

渲染进程与共享进程之间的连接展示了 Electron MessagePort 的标准中转手法：MessagePort 无法凭空出现，必须由主进程创建 `MessageChannelMain` 并把两端分发给通信双方。渲染进程的 `SharedProcessService.connect` 实现了完整的握手协议——先等待窗口 `Restored` 生命周期阶段（避免拖慢启动，同时设 2 秒超时防死锁），然后调用 `acquirePort(SharedProcessChannelConnection.request, SharedProcessChannelConnection.response)`。`acquirePort` 的 nonce 机制值得细读：渲染进程先用 `ipcRenderer.send` 向主进程索要端口，同时凭 nonce 监听 `window` 的 `message` 事件过滤出属于自己的应答，主进程侧把 `MessagePortMain` 的对应端通过 webContents `postMessage` 转交，拿到 `MessagePort` 后包成 `ipc.mp.ts` 的 `MessagePortClient`。

同样的中转手法也用于实用进程：`platform/utilityProcess/electron-main/utilityProcess.ts` 的 `connect` 方法每次调用都 `new MessageChannelMain()`，把 `port2` 随 payload 发给实用进程，把 `port1` 返回给调用方（通常是渲染进程经 `ipcRenderer.postMessage` 中转），扩展宿主与主进程的通道即由此建立。`ISharedProcessService.createRawConnection` 还暴露了绕过通道层、直接使用 MessagePort 原始字节流的逃生舱——适用于 TypedArray 等通道序列化格式不友好的场景。

Sources: [src/vs/workbench/services/sharedProcess/electron-browser/sharedProcessService.ts](src/vs/workbench/services/sharedProcess/electron-browser/sharedProcessService.ts#L33-L53), [src/vs/base/parts/ipc/electron-browser/ipc.mp.ts](src/vs/base/parts/ipc/electron-browser/ipc.mp.ts#L37-L72), [src/vs/platform/utilityProcess/electron-main/utilityProcess.ts](src/vs/platform/utilityProcess/electron-main/utilityProcess.ts#L398-L403), [src/vs/platform/sharedProcess/common/sharedProcess.ts](src/vs/platform/sharedProcess/common/sharedProcess.ts#L6-L20)

### 具名管道的单实例裁决

net 传输在桌面应用中还有一个职责之外的角色：单实例裁决。`code/electron-main/main.ts` 的 `claimInstance` 尝试在 `mainIPCHandle` 上 `nodeIPCServe`——成功即为首个实例；捕获到 `EADDRINUSE` 则说明已有实例运行，转为 `nodeIPCConnect` 把命令行参数转交给既有实例后退出。这是 IPC 基础设施直接支撑产品行为（"二次启动唤起已有窗口"）的典型案例。

Sources: [src/vs/code/electron-main/main.ts](src/vs/code/electron-main/main.ts#L352-L375)

## 设计纪律与工程约束

回望这套基础设施，有几条贯穿性的工程纪律值得提炼。其一是**层级纯净性由工具链强制**：`code-layering` 规则使 platform 永远无法"顺手"引用 workbench，任何越界导入在 lint 阶段即失败，这是十几个团队并行开发下架构不腐烂的根本保障。其二是**通道协议的最小面**：`IChannel` 只有 `call` 与 `listen` 两个成员，任何新传输（浏览器版、移动端）只需实现 `IMessagePassingProtocol` 的两个成员即可复用全部上层逻辑——`build/next` 中的移动端打包正是受益于此。其三是**启动时序防御**：ChannelServer 的待处理请求缓冲、`getDelayedChannel` 的连接占位、`SharedProcessService` 的 Barrier 等待，三层防御共同消除了多进程启动竞态这一分布式系统的经典难题。其四是**事件生命周期与通道同寿**：`ProxyChannel.fromService` 用传入的 `DisposableStore` 缓冲事件，`UpdateChannelClient` 持有自有 `DisposableStore` 并在 dispose 时释放订阅，跨进程事件泄漏会在对端进程退出时随连接一起回收。

安全方面，主进程侧的 Electron 传输并非直接使用 `electron.ipcMain`，而是经过 `ValidatedIpcMain` 包装——每个入站事件都经过 `validateEvent` 校验发送方，杜绝非预期 source 的消息注入。这与通道层"先收第一条消息确定 ctx 再建立连接"的设计（`IPCServer` 构造函数中 `Event.once(protocol.onMessage)`）配合，构成进程边界的双重防线。

Sources: [.eslint-plugin-local/code-layering.ts](.eslint-plugin-local/code-layering.ts#L23-L38), [src/vs/base/parts/ipc/electron-main/ipcMain.ts](src/vs/base/parts/ipc/electron-main/ipcMain.ts#L13-L39), [src/vs/base/parts/ipc/common/ipc.ts](src/vs/base/parts/ipc/common/ipc.ts#L847-L878)

## 延伸阅读

理解了 platform 层的服务契约与通道协议栈之后，推荐按以下顺序继续深入：[目标运行环境划分：common、browser、node 与 electron-* 目录约定](6-mu-biao-yun-xing-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding) 系统讲解环境子目录的编译与检查机制；[依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce) 剖析 InstantiationService 的实例化引擎；[进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng) 从进程视角补全本页的通道拓扑；[扩展宿主架构：mainThread 与 extHost 的 RPC 通道模式](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-xing) 展示了这套通道基础设施最大规模的应用——扩展 API 的 RPC 化；[远程开发架构：server 层与 remote 运行时](28-yuan-cheng-kai-fa-jia-gou-server-ceng-yu-remote-yun-xing-shi) 则演示 `ipc.net.ts` 的 WebSocket 协议如何在跨网络的远程开发场景中承载同一套通道抽象。