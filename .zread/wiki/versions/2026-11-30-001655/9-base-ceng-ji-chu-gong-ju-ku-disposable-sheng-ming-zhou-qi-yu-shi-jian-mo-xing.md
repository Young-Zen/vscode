`src/vs/base` 是整个 Visual Studio Code 代码库的最底层，向上支撑 platform、editor、workbench 等所有层级。本页聚焦它的三大支柱：**纯 TypeScript 基础工具库**、以 `IDisposable` 为核心的**资源生命周期体系**，以及 `Event<T>`/`Emitter` 构成的**事件模型**。这三者并非孤立存在——事件订阅返回 Disposable、取消令牌构建在事件之上、observable 与事件可双向转换——理解它们的协同方式，是读懂上层一切代码的前提。本页属于核心模块剖析系列，分层全局视角请参阅 [分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)。

Sources: [eslint.config.js](eslint.config.js#L27-L35)

## base 层的定位：唯一被所有层依赖的地基

分层规则由自定义 ESLint 规则强制执行：每个目录层只允许导入自身及规则中列出的下层。在 [eslint.config.js](eslint.config.js#L27-L35) 的 `codeLayers` 定义中，`common` 的允许列表为空数组——它不能依赖 `node`、`browser`、`electron-*` 中的任何代码；而 `electron-main` 则可以向下依赖 `common`、`node`、`electron-utility`。这条单向依赖边被一个约 100 行的 lint 规则每日守护，违反即报 "Bad layering" 错误。

```mermaid
flowchart TD
    EM["electron-main<br/>(主进程)"] --> EU["electron-utility"]
    EM --> N["node"]
    EU --> N
    EB["electron-browser<br/>(渲染进程+Node)"] --> B["browser"]
    EB --> C["common"]
    N --> C
    B --> C
    C["common<br/>纯 TS 工具/lifecycle/event<br/>✅ 可被所有层依赖"]
    style C fill:#e6f3e6,stroke:#2d7a2d,stroke-width:2px
```

这解释了 base 内部的目录划分：`common/` 存放无任何宿主 API 依赖的纯 TypeScript（130+ 个文件），`browser/` 依赖 DOM，`node/` 依赖 Node.js API，`parts/` 存放可复用的 IPC/沙箱/请求等基础构件。任何模块只要想同时在浏览器、桌面端、远程服务器三种形态中运行，就必须把自己的依赖限制在 `common/` 之内。目标运行环境的完整划分约定详见 [目标运行环境划分：common、browser、node 与 electron-\* 目录约定](6-mu-biao-yun-xing-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding)。

Sources: [eslint.config.js](eslint.config.js#L27-L35), [code-layering.ts](.eslint-plugin-local/code-layering.ts#L24-L44)

## 基础工具库：common 目录的构成

`common/` 目录是 VS Code 自己的"标准库"，覆盖了从字符串处理到流解析的方方面面。它的特点是零第三方依赖、全部为纯函数或纯数据结构，因此能被任何目标环境直接复用。下表按职责归类列出代表性模块：

| 类别 | 代表模块 | 说明 |
|---|---|---|
| 数据结构 | `arrays.ts`、`map.ts`、`linkedList.ts`、`ternarySearchTree.ts` | 补齐 JS 标准库的高性能变体 |
| 字符串/路径 | `strings.ts`、`path.ts`、`extpath.ts`、`glob.ts` | 跨平台路径与模式匹配 |
| 异步控制 | `async.ts`、`cancellation.ts` | 可取消 Promise、超时竞速等 |
| 生命周期/事件 | `lifecycle.ts`、`event.ts` | 本页主角 |
| 领域类型 | `uri.ts`、`keyCodes.ts`、`color.ts`、`severity.ts` | 全库通用的值对象 |
| 响应式 | `observable.ts`、`observableInternal/` | observable 系统的唯一入口 |
| 错误处理 | `errors.ts` | `onUnexpectedError` 等全局错误通道 |

其中最具代表性的领域类型是 `URI`。它不是一个简单的字符串包装，而是按 RFC 3986 将 URI 拆解为 `scheme`、`authority`、`path`、`query`、`fragment` 五个不可变组件的结构化类型，并额外提供 `fsPath` 用于本地文件系统路径转换。VS Code 中所有文件资源引用（从编辑器打开的文档到远程隧道里的文件）都以 `URI` 流转，它是 base 层"值对象不可变"设计的范本。

Sources: [uri.ts](src/vs/base/common/uri.ts#L102-L146), [observable.ts](src/vs/base/common/observable.ts#L1-L9)

`async.ts` 则展示了 base 层工具库的另一个取向：把异步编程中反复出现的痛点提炼为一等公民工具。`createCancelablePromise` 让 Promise 可以通过 `CancellationToken` 中途取消；`raceCancellation`/`raceTimeout` 提供与取消令牌或超时竞速的语义；`disposableTimeout` 把 `setTimeout` 的句柄直接变成 `IDisposable`，可与后续介绍的容器无缝组合。这些工具全都围绕同一个主题：**让异步资源的生命周期可以被显式管理**——这正是 Disposable 体系的伏笔。

Sources: [async.ts](src/vs/base/common/async.ts#L34-L38), [async.ts](src/vs/base/common/async.ts#L156-L169), [async.ts](src/vs/base/common/async.ts#L616-L632)

## Disposable：用接口约定资源生命周期

VS Code 不使用析构函数或垃圾回收钩子管理资源，而是采用显式的 `dispose()` 协议。整个体系的地基只有一个接口：

```typescript
export interface IDisposable {
    dispose(): void;
}
```

事件监听器的注销、文件系统 watcher 的关闭、provider 注册的撤销，全部统一为这一个方法调用。`dispose()` 的注释明确列举了这三种典型场景，[官方编码守则](.github/instructions/disposable.instructions.md)进一步把它列为四大核心符号之首。

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L303-L314), [disposable.instructions.md](.github/instructions/disposable.instructions.md#L1-L21)

围绕这个接口，`lifecycle.ts`（975 行）构建了一个完整的家族。基础层的两个工具是函数适配器：`toDisposable(fn)` 把任意清理函数包装成 `IDisposable`（内部通过 `FunctionDisposable` 保证 fn 只执行一次，并校验必须使用箭头函数以保留 `this` 绑定）；`combinedDisposable(...)` 把多个 Disposable 合并为一个，按顺序逐个 dispose。

```mermaid
classDiagram
    class IDisposable {
        <<interface>>
        +dispose() void
    }
    class DisposableStore {
        -_toDispose: Set
        +add(o) T
        +clear() void
        +dispose() void
        +deleteAndLeak(o) void
    }
    class Disposable {
        <<abstract>>
        #_store: DisposableStore
        #_register(o) T
    }
    class MutableDisposable {
        +value: T
        +clear() void
        +clearAndLeak() T
    }
    class DisposableMap {
        +set(key, value) void
        +deleteAndDispose(key) void
        +deleteAndLeak(key) V
    }
    class DisposableSet {
        +add(value) void
        +deleteAndDispose(value) void
    }
    IDisposable <|.. DisposableStore
    IDisposable <|.. Disposable
    IDisposable <|.. MutableDisposable
    IDisposable <|.. DisposableMap
    IDisposable <|.. DisposableSet
    Disposable o-- DisposableStore : _store
```

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L368-L407), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L377-L398)

容器层的五种类型覆盖了不同的所有权形态，选型时可以按"管理多少个、是否可替换、键值结构"三个维度判断：

| 容器 | 所有权模型 | 典型场景 |
|---|---|---|
| `DisposableStore` | 集合，只增可清 | 函数/对象内聚合任意数量的订阅 |
| `Disposable`（基类） | 继承式聚合 | 类持有子资源，子类用 `_register()` 挂载 |
| `MutableDisposable` | 单槽可替换 | 当前激活的 watcher/会话，换新自动释放旧值 |
| `DisposableMap` | 键值对，覆盖即释放 | 按资源 URI/ID 管理对应处理器 |
| `DisposableSet` | 去重集合 | 同类资源的多实例聚合 |

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L416-L519), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L526-L557), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L565-L630), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L757-L850), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L855-L936)

这个家族有一些值得注意的防御性细节。`DisposableStore.add()` 在向已 dispose 的 store 添加项时会打印包含完整堆栈的警告并拒绝收纳，因为那意味着该项必然泄漏；`DisposableMap.set()` 默认先 dispose 被覆盖的旧值，可用 `skipDisposeOnOverwrite` 参数跳过；而 `deleteAndLeak()`/`clearAndLeak()` 系列则提供"断开所有权"的逃生舱——把子资源从容器中摘除并交给调用者，父子关系同时从追踪器中解除。

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L467-L485), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L805-L816), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L505-L512)

还有一个容易被忽略的细节：全局 `dispose()` 函数对集合的释放是**错误聚合**的。它逐个调用 `dispose()` 并捕获所有异常，最后以单个错误或 `AggregateError` 抛出——保证一个子资源的清理失败不会阻断其余资源的释放。

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L327-L357)

## 泄漏追踪：让"忘记 dispose"变得可诊断

显式的 dispose 协议依赖人的自律，因此 base 层内置了一套可插拔的追踪机制。`IDisposableTracker` 接口定义了四个钩子：对象创建时（`trackDisposable`）、挂载到父容器时（`setParent`）、释放后（`markAsDisposed`）、被标记为单例时（`markAsSingleton`）。所有核心类型（`DisposableStore`、`Disposable`、`MutableDisposable`、`DisposableMap`……）的构造函数都会调用 `trackDisposable(this)` 上报自身。

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L26-L47), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L271-L299)

仓库提供了两种追踪器实现，分别服务于不同场景：

| 实现 | 机制 | 适用场景 |
|---|---|---|
| `DisposableTracker` | 维护存活对象 Map，`computeLeakingDisposables()` 生成带创建堆栈的泄漏报告 | 单元测试中精确断言零泄漏 |
| `GCBasedDisposableTracker` | 基于 `FinalizationRegistry`，对象被 GC 回收时仍未释放则告警 | 开发期低开销的被动监测 |

判定规则是：一个 Disposable 既未被 dispose、也未被注册为任何父容器的子项，即视为泄漏；而被 `markAsSingleton` 标记的对象（如全局单例服务）会被豁免。泄漏报告会还原创建时的调用堆栈，并对共享同一堆栈前缀的多个泄漏做聚合归并，指出"另外 N 个泄漏的堆栈从此处继续"。测试体系如何利用这套机制防止泄漏，将在 [编写单元测试：mocha 用例组织与 Disposable 泄漏防护](24-bian-xie-dan-yuan-ce-shi-mocha-yong-li-zu-zhi-yu-disposable-xie-lou-fang-hu) 中展开。

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L49-L75), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L86-L139), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L141-L227), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L293-L299)

## Event\<T\> 与 Emitter：发布与订阅的双向分离

base 层的事件模型由 `event.ts`（近 2000 行）承载，它的第一个设计决策是：**事件本身就是一个函数**。

```typescript
export interface Event<T> {
    (listener: (e: T) => unknown, thisArgs?: any,
     disposables?: IDisposable[] | DisposableStore): IDisposable;
}
```

订阅事件就是调用这个函数，传入监听器，得到一个用于退订的 `IDisposable`。这个签名里有一个关键细节：第三个参数 `disposables` 允许订阅时直接挂上一个 `DisposableStore`，退订句柄会被自动收纳——事件模型与 Disposable 体系在接口层面就完成了闭环。`Event.None` 则是一个永不触发、退订无操作的全局空实现，常用作默认值。

Sources: [event.ts](src/vs/base/common/event.ts#L43-L51), [lifecycle.ts](src/vs/base/common/lifecycle.ts#L5)

`Emitter<T>` 是 `Event<T>` 的生产侧对应物，持有 `fire()` 的能力。两者的分离构成了 VS Code 贯穿始终的封装惯例：类内部持有私有 `_onDidChange = new Emitter<T>()`，对外只暴露 `this._onDidChange.event` 这个只读事件，调用方永远拿不到 `fire` 的权力。

```mermaid
sequenceDiagram
    participant Sub as 订阅方
    participant Ev as event getter
    participant Em as Emitter 内部
    participant L as 监听器

    Sub->>Ev: onDidChange(listener, thisArgs, store)
    Ev->>Em: 检查泄漏阈值/已 dispose？
    Em->>Em: 包装为 UniqueContainer<br/>加入 _listeners
    Em-->>Sub: 退订用 IDisposable<br/>(自动加入 disposables)
    Note over Em: fire(value)
    Em->>L: 逐个投递<br/>try/catch 隔离异常
    L-->>Em: 抛错则交给 onUnexpectedError
```

Sources: [event.ts](src/vs/base/common/event.ts#L1149-L1169)

订阅路径（`event` getter）中有几道防线值得逐一拆解。第一道是**泄漏拒绝**：当监听器数量远超阈值（`size > threshold²`）时，emitter 会拒绝新订阅并抛出 `ListenerRefusalError`，错误信息里带有一个 HINT，指向出现频率最高的订阅堆栈——帮开发者一眼定位是谁在循环里反复订阅。第二道是**已释放保护**：向已 dispose 的 emitter 订阅会得到 `Disposable.None`，静默不触发。第三道是**错误隔离**：`_deliver` 用 try/catch 包裹每次监听器调用，异常交给 `onListenerError`（默认为全局的 `onUnexpectedError`），保证一个坏监听器不会中断其余监听器的投递。

Sources: [event.ts](src/vs/base/common/event.ts#L1259-L1332), [event.ts](src/vs/base/common/event.ts#L1379-L1395), [event.ts](src/vs/base/common/event.ts#L1116-L1123)

## Emitter 的内部机制：单监听器优化与投递队列

`Emitter.fire()` 的实现展示了典型的高频路径优化。`_listeners` 字段有两种形态：只有一个监听器时直接存 `UniqueContainer`（跳过数组分配，注释明确说明这是参照 Node.js 的做法，且绝大多数 emitter 的监听器数不超过 1）；超过一个后升级为**稀疏数组**——移除监听器时只把槽位置为 `undefined`，当空洞比例超过 1/2（`compactionThreshold`）才做一次压缩整理，摊薄增删成本。

Sources: [event.ts](src/vs/base/common/event.ts#L1181-L1206), [event.ts](src/vs/base/common/event.ts#L1126-L1134), [event.ts](src/vs/base/common/event.ts#L1334-L1377)

多监听器场景下，`fire()` 并不直接遍历数组，而是把 `(emitter, value, end)` 压入一个共享的 `EventDeliveryQueue` 再逐个投递。这个间接层解决的是**重入问题**：如果监听器 A 在处理事件时订阅或退订了同一个事件，直接遍历会漏掉新监听器或跳过已移除的槽位；投递队列以快照长度为准（`end`），并在下一次 `fire()` 前先冲刷残留队列，保证时序确定。同一个队列实例还可以通过 `EmitterOptions.deliveryQueue` 传给多个 emitter，强制它们跨实例按序投递。

Sources: [event.ts](src/vs/base/common/event.ts#L1411-L1430), [event.ts](src/vs/base/common/event.ts#L1437-L1477), [event.ts](src/vs/base/common/event.ts#L939-L943)

温和级别的泄漏防护则由 `LeakageMonitor` 承担：监听器数量达到 `leakWarningThreshold` 时记录订阅堆栈，计数首次超限及之后每超出 50% 时通过 `ListenerLeakError` 告警（错误对象上带 `kind` 字段，区分单一来源反复订阅的 `dominated` 与多来源堆积的 `popular`）。阈值可以由 `setGlobalLeakWarningThreshold` 全局调整（测试环境常调低以放大信号），也可在每个 emitter 上用 `leakWarningName` 命名以便遥测归组。

Sources: [event.ts](src/vs/base/common/event.ts#L1002-L1072), [event.ts](src/vs/base/common/event.ts#L1089-L1114), [event.ts](src/vs/base/common/event.ts#L985-L994)

`EmitterOptions` 还暴露了一组精确的生命周期钩子——`onWillAddFirstListener`、`onDidAddFirstListener`、`onDidAddListener`、`onWillRemoveListener`、`onDidRemoveLastListener`。它们不只是观测点，更是**惰性连接**的实现基础：后文 Relay 类就用首/末监听器钩子实现了"有订阅者才连接上游、无订阅者即断开"的行为。附带一提，`_profName` 选项可挂载 `EventProfiling` 计时器，记录每次派发的监听器数与耗时，属于仅开发期启用的诊断通道。

Sources: [event.ts](src/vs/base/common/event.ts#L901-L947), [event.ts](src/vs/base/common/event.ts#L950-L983)

## Emitter 家族与事件组合器

在 `Emitter` 之上，event.ts 派生出一个面向特定调度策略的家族：

| 类 | 调度行为 | 实现要点 |
|---|---|---|
| `PauseableEmitter` | pause/resume 期间排队，恢复时重放 | 队列存 `LinkedList`，支持 `merge` 函数把积压事件合并成一条 |
| `DebounceEmitter` | 防抖：延迟窗口内的 fire 合并 | 继承 PauseableEmitter，用 setTimeout 实现 pause→merge→resume |
| `MicrotaskEmitter` | 推迟到微任务批量派发 | `queueMicrotask` 排空积压，天然合并同一轮循环的多次 fire |
| `AsyncEmitter` | 监听器可返回 Promise，`fireAsync` 等待全部完成 | 事件携带 `waitUntil`，见 `IWaitUntil` 契约 |
| `EventMultiplexer` | N 个上游事件聚合为 1 个下游事件 | 动态 `add(event)`，上游注销时自动清理 |
| `EventBufferer` | 缓冲期内暂存事件，`wrapBuffer` 退出后重放 | 用于避免"处理事件过程中又收到事件" |
| `Relay` | 可动态换源的转发器 | 用首/末监听器钩子实现无订阅者时的零开销直通 |

Sources: [event.ts](src/vs/base/common/event.ts#L1544-L1593), [event.ts](src/vs/base/common/event.ts#L1595-L1615), [event.ts](src/vs/base/common/event.ts#L1617-L1647), [event.ts](src/vs/base/common/event.ts#L1479-L1486), [event.ts](src/vs/base/common/event.ts#L1672-L1673), [event.ts](src/vs/base/common/event.ts#L1802), [event.ts](src/vs/base/common/event.ts#L1878-L1910)

与类家族互补的是 `Event` 命名空间下的函数式组合器——把事件当作可变换的数据流，用高阶函数派生新事件：

| 组合器 | 语义 |
|---|---|
| `once` / `onceIf` | 只触发一次；后者附加条件过滤 |
| `map` / `forEach` / `filter` / `signal` | 映射、旁路、过滤、丢弃载荷 |
| `any` / `split` / `reduce` / `latch` | 合并多源、按谓词分流、累积归约、值不变则抑制 |
| `debounce` / `throttle` / `accumulate` / `defer` | 防抖、节流、窗口聚合、推迟到宏任务 |
| `fromNodeEventEmitter` / `fromDOMEventEmitter` | 把 Node `EventEmitter` / DOM 事件桥接为 `Event<T>` |
| `toPromise` / `runAndSubscribe` / `forward` / `chain` | 等首个事件、先执行一次再订阅、转发、链式变换 |

所有组合器共享同一个约定（在 `map`、`defer` 等函数的文档注释中反复强调）：派生事件若会暴露给"第三方"（例如作为公共属性），**必须**传入 `DisposableStore` 收纳，否则派生层持有的对上游的监听器将随之泄漏。这是事件组合模式中唯一需要使用者主动遵守的纪律。

Sources: [event.ts](src/vs/base/common/event.ts#L87-L89), [event.ts](src/vs/base/common/event.ts#L96-L128), [event.ts](src/vs/base/common/event.ts#L142-L144), [event.ts](src/vs/base/common/event.ts#L173-L192), [event.ts](src/vs/base/common/event.ts#L267-L269), [event.ts](src/vs/base/common/event.ts#L373-L375), [event.ts](src/vs/base/common/event.ts#L458-L463), [event.ts](src/vs/base/common/event.ts#L709-L744), [event.ts](src/vs/base/common/event.ts#L787-L791), [event.ts](src/vs/base/common/event.ts#L131-L136)

## 与 observable 的互通、取消令牌：模型的边界之外

base 层的响应式系统 `observable.ts` 是一个纯转发门面（"Only import from here!"），实现细节隐藏在 `observableInternal/` 中。事件与 observable 两个世界通过 `Event.fromObservable` 双向衔接：observable 值的每次变更会被转成事件派发；反向转换则由 observable 侧的 `observableFromEvent` 完成。本页只需知道边界位置即可，observable 推导图的拉取/推送机制属于独立专题，可先通过 [observables 官方守则](.github/instructions/observables.instructions.md) 建立概念。

Sources: [event.ts](src/vs/base/common/event.ts#L853-L861), [observable.ts](src/vs/base/common/observable.ts#L1-L9)

`CancellationToken` 是检验这套模型表达力的最佳案例：它**完全由既有原语组合而成**，没有引入任何新机制。接口只有两个成员——`isCancellationRequested` 标志位和 `onCancellationRequested` 事件；`None`（永不取消）把事件直接指向 `Event.None`，`Cancelled`（已取消）则指向一个把回调推迟到 `setTimeout(0)` 的快捷事件——因为取消只能发生一次，已取消令牌的订阅者应在下一个事件循环收到通知。`createCancelablePromise`、`raceCancellation` 等异步工具全部构建在这个接口上，而 platform 层的服务又把它们用于跨进程 RPC——一个 base 层的微小接口，就这样层层支撑起整个产品的取消语义。

Sources: [cancellation.ts](src/vs/base/common/cancellation.ts#L10-L26), [cancellation.ts](src/vs/base/common/cancellation.ts#L50-L58), [async.ts](src/vs/base/common/async.ts#L34-L38), [async.ts](src/vs/base/common/async.ts#L87-L107)

## 小结

base 层的设计哲学可以浓缩为三个词：**纯度**（common 层零宿主依赖，被分层规则强制守护）、**显式生命周期**（一切资源归一为 `dispose()`，容器化所有权让释放路径可预测）、**函数式事件**（事件即函数，订阅即 Disposable，组合器派生新流）。三者互为支撑——事件订阅句柄进 `DisposableStore`、取消令牌建在事件上、泄漏追踪同时覆盖两类对象——使得上层代码无论多庞大，都运行在同一套可推理的资源规则之上。

建议的下一步阅读：向上看这些原语如何被服务化，请继续 [platform 层：平台服务全景与 IPC 通信基础设施](10-platform-ceng-ping-tai-fu-wu-quan-jing-yu-ipc-tong-xin-ji-chu-she-shi)；想动手验证 Disposable 泄漏防护，请直接跳转 [编写单元测试：mocha 用例组织与 Disposable 泄漏防护](24-bian-xie-dan-yuan-ce-shi-mocha-yong-li-zu-zhi-yu-disposable-xie-lou-fang-hu)；若想了解 base 之上如何消费这些工具组织出 UI 框架，[workbench UI 框架：布局体系、部件与视图组件](12-workbench-ui-kuang-jia-bu-ju-ti-xi-bu-jian-yu-shi-tu-zu-jian) 提供了完整图景。