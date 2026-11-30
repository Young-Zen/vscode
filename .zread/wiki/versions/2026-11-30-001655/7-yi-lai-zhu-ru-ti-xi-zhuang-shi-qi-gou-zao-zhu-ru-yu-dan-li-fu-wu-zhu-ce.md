VS Code 的核心代码库没有引入任何第三方依赖注入框架，而是在 `src/vs/platform/instantiation` 目录下用约 800 行 TypeScript 自建了一套依赖注入（DI）体系。它由三个原语构成：`createDecorator` 生成类型安全的服务标识符并充当参数装饰器、`SyncDescriptor` 包装延迟构造的服务描述、`InstantiationService` 在运行时完成构造注入与单例缓存。本页面向中级开发者，逐一剖析这套机制的实现原理、注册模型与工程约束。

## 设计动机：让"接口"成为服务标识符

这套体系要解决的核心问题是：在拥有数百个跨进程服务的代码库中，如何做到"声明依赖时不 import 实现、解析依赖时自动构造单例"。VS Code 的答案是**用服务接口本身充当标识符**——每个服务接口（如 `ILogService`）在模块加载时通过 `createDecorator` 创建一个同名的全局标识符，它既是接口的类型来源，也是运行时查找服务实例的键。整个机制只依赖 `Function` 对象上的属性附加与 `Reflect.construct`，没有 Reflect.metadata、没有 emitDecoratorMetadata 这类编译期魔法，因此可以脱离特定 TS 编译选项在 browser、node、electron-main 等任意目标环境中运行。

| 原语 | 文件 | 职责 |
|------|------|------|
| `createDecorator` / `ServiceIdentifier` | [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L109-L126) | 创建服务标识符，兼任参数装饰器，记录依赖元数据 |
| `SyncDescriptor` | [descriptors.ts](src/vs/platform/instantiation/common/descriptors.ts#L6-L17) | 包装"构造函数 + 静态参数 + 是否延迟实例化"的服务描述 |
| `ServiceCollection` | [serviceCollection.ts](src/vs/platform/instantiation/common/serviceCollection.ts#L9-L41) | 维护"标识符 → 实例或描述符"的映射 |
| `InstantiationService` | [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L28-L48) | 执行构造注入、缓存单例、支持子服务与循环依赖检测 |
| `registerSingleton` | [extensions.ts](src/vs/platform/instantiation/common/extensions.ts#L25-L33) | 在模块加载期向全局注册表登记单例服务 |

Sources: [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L1-L131) [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L28-L48)

```mermaid
graph TB
    subgraph 声明期["声明期（模块加载）"]
        ID["createDecorator&lt;T&gt;('xxx')"] -->|"缓存于 serviceIds Map"| SID["ServiceIdentifier&lt;T&gt;<br/>既是标识符也是参数装饰器"]
        SID -->|"@ID service: T"| META["构造函数元数据<br/>$di$dependencies: [{id, index}]"]
        RS["registerSingleton(id, ctor, type)"] --> REG["_registry: [id, SyncDescriptor][]"]
    end
    subgraph 解析期["解析期（运行时）"]
        SC["ServiceCollection<br/>id → 实例或 SyncDescriptor"] --> IS["InstantiationService"]
        META -->|"读取依赖"| IS
        REG -.->|"装配进集合"| SC
        IS -->|"缓存单例"| SC
    end
```

## 服务标识符：createDecorator 的双重身份

`createDecorator` 被官方注释明确称为"创建 ServiceIdentifier 的**唯一**合法途径"（the *only* valid way）。它首先按字符串名查 `_util.serviceIds` 缓存，同名标识符全局只会创建一次，这保证了"同一接口在任何模块中 import 得到的都是同一个对象"，运行时查找才会成立。返回的 `id` 是一个函数对象：当它被当作参数装饰器使用时，执行 `storeServiceDependency` 把 `{ id, index }`（依赖标识符与参数位置）追加到目标构造函数的 `$di$dependencies` 数组上；若参数个数不是 3（即没有被用作参数装饰器），则直接抛出错误，防止误用。此外它重写了 `toString` 返回服务名，便于日志与错误信息阅读。

Sources: [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L109-L126) [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L97-L104)

```ts
// 标准声明范式（摘自官方单测）
const IService1 = createDecorator<IService1>('service1');

interface IService1 {
    readonly _serviceBrand: undefined;      // 接口侧的品牌声明
    c: number;
}

class Service1 implements IService1 {
    declare readonly _serviceBrand: undefined;  // 实现侧用 declare 声明
    c = 1;
}

class DependentService implements IDependentService {
    constructor(@IService1 service: IService1) { /* ... */ }  // 参数装饰器注入
}
```

Sources: [instantiationService.test.ts](src/vs/platform/instantiation/test/common/instantiationService.test.ts#L16-L66)

`_serviceBrand` 是这套类型系统的"隐形护栏"：它让接口与标识符产生排他关联——只有携带 `BrandedService`（`{ _serviceBrand: undefined }`）类型的服务才能出现在 `IConstructorSignature` 的服务参数区中。仓库通过自定义 ESLint/OxLint 规则 `code-declare-service-brand` 强制该属性**不能有值**，否则自动修复为 `declare _serviceBrand: undefined;`——用 `declare` 让 TypeScript 只做类型检查、运行时不生成任何字段，避免每个服务实例白白占用一个属性。同类约束还有 `GetLeadingNonServiceArgs` 条件类型，它从构造函数参数元组中递归剥离尾部的服务参数，使 `createInstance` 的调用方能只传"业务参数"而获得正确的类型提示。

Sources: [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L31-L50) [.eslint-plugin-local/code-declare-service-brand.ts](.eslint-plugin-local/code-declare-service-brand.ts#L15-L28)

## 构造注入的运行时：InstantiationService

`InstantiationService` 构造函数接收 `ServiceCollection`、`_strict` 开关、可选的 `_parent` 父服务与追踪开关，并立刻把自身注册进集合：`this._services.set(IInstantiationService, this)`。这是一个典型的"自举"细节——`IInstantiationService` 本身就是用 `createDecorator` 创建的标识符，服务消费方通过 `@IInstantiationService service: IInstantiationService` 注入它，与其他服务没有任何特殊性。`_strict` 模式用于开发与测试环境：当解析到未注册的服务时不再返回 `undefined`，而是直接抛错，把装配错误提前暴露。

Sources: [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L39-L48) [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L41-L41)

`createInstance` 的注入流程清晰地体现在私有方法 `_createInstance` 中：

```ts
private _createInstance<T>(ctor: any, args: unknown[] = [], _trace: Trace): T {
    // 1. 读取构造函数上的服务依赖，按参数位置排序
    const serviceDependencies = _util.getServiceDependencies(ctor).sort((a, b) => a.index - b.index);
    const serviceArgs: unknown[] = [];
    for (const dependency of serviceDependencies) {
        const service = this._getOrCreateServiceInstance(dependency.id, _trace);
        // 2. 严格模式下未注册即抛错
        if (!service) { this._throwIfStrict(`... UNKNOWN service ...`, false); }
        serviceArgs.push(service);
    }
    // 3. 计算首个服务参数的位置，校验/补齐静态参数
    const firstServiceArgPos = serviceDependencies.length > 0 ? serviceDependencies[0].index : args.length;
    if (args.length !== firstServiceArgPos) {
        console.trace(`... conflicts with ${args.length} static arguments`);
        const delta = firstServiceArgPos - args.length;
        args = delta > 0 ? args.concat(new Array(delta)) : args.slice(0, firstServiceArgPos);
    }
    // 4. 业务参数在前，服务参数在后，统一构造
    return Reflect.construct<any, T>(ctor, args.concat(serviceArgs));
}
```

Sources: [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L134-L163)

```mermaid
flowchart TD
    A["createInstance(Ctor, ...args)"] --> B["getServiceDependencies(ctor)<br/>按 index 排序"]
    B --> C["逐个 _getOrCreateServiceInstance"]
    C --> D{"集合中是实例还是 SyncDescriptor?"}
    D -->|"实例"| E["直接复用（单例保证）"]
    D -->|"描述符"| F["_safeCreateAndCacheServiceInstance"]
    F --> G["构造依赖图 + 拓扑序创建"]
    G --> H["实例写回集合，覆盖描述符"]
    E & H --> I["计算 firstServiceArgPos"]
    I --> J{"静态参数数量匹配?"}
    J -->|"不匹配"| K["console.trace 警告<br/>补齐 undefined 或截断"]
    J -->|"匹配"| L["Reflect.construct(Ctor, 业务参数 + 服务参数)"]
```

除了 `createInstance`，`invokeFunction` 提供了第二种轻量消费方式：传入一个以 `ServicesAccessor` 为首参的函数，在其中通过 `accessor.get(id)` 拉取服务。运行时会用 `_done` 标志严格限制 accessor 只在调用期间有效，函数返回后再访问会抛出 `service accessor is only valid during the invocation of its target method`，防止把 accessor 存起来变成"服务定位器"式的外泄。Electron 主进程入口正是组合使用两者：启动期在 `invokeFunction` 中取出 `ILogService`、`ILifecycleMainService` 等核心服务完成初始化，再用 `createInstance(CodeApplication, ...)` 构造应用对象。

Sources: [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L89-L114) [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L37-L39) [main.ts](src/vs/code/electron-main/main.ts#L98-L150)

## 单例注册：registerSingleton 与 InstantiationType

服务实现文件在模块加载期调用 `registerSingleton(id, ctor, InstantiationType.Delayed)`，把"标识符 → SyncDescriptor"对推入模块级 `_registry` 数组；`getSingletonServiceDescriptors()` 将这份注册表暴露给消费方查询。`registerSingleton` 有两个重载：传类时自动包装成 `new SyncDescriptor(ctor, [], Boolean(supportsDelayedInstantiation))`，传现成的 `SyncDescriptor` 则直接入表。由于注册发生在**模块加载**（副作用导入）阶段，"哪些服务可用"由启动入口 import 了哪些服务模块决定——这是理解 VS Code 服务可见性的关键。

`InstantiationType` 是注册时的关键决策点：

| 类型 | 值 | 语义 | 适用场景 |
|------|-----|------|---------|
| `InstantiationType.Eager` | `0` | 一旦有消费者依赖它就立即实例化 | 必须尽早生效的服务；代价是可能做"并不需要的前置工作" |
| `InstantiationType.Delayed` | `1` | 消费者**首次真正使用**时才实例化 | 官方注释明确写着 "This is the *better* way of registering a service"，是推荐默认值 |

Sources: [extensions.ts](src/vs/platform/instantiation/common/extensions.ts#L9-L23) [extensions.ts](src/vs/platform/instantiation/common/extensions.ts#L25-L37)

## 惰性实例化与循环依赖：图形化解析与代理拦截

当 `_getOrCreateServiceInstance` 发现集合中存的是 `SyncDescriptor` 而非实例时，进入 `_safeCreateAndCacheServiceInstance`。这里有两道防线：其一是 `_activeInstantiations` 集合做**递归实例化哨兵**，同一标识符在构造过程中再次请求会抛出 `illegal state - RECURSIVELY instantiating service`；其二是 `_createAndCacheServiceInstance` 用 `Graph` 构建待创建服务的依赖图，迭代弹出"根节点"按拓扑序创建，若没有根节点但图非空则抛出 `CyclicDependencyError`（借助 `findCycleSlow` 定位环），另有一个超过 1000 步的启发式计数兜底。创建成功后通过 `_setCreatedServiceInstance` 把实例写回集合、覆盖原来的描述符，之后的所有请求都命中缓存——这就是单例语义的实现位置。

Sources: [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L184-L210) [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L212-L280) [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L21-L26)

`InstantiationType.Delayed` 对应的 `supportsDelayedInstantiation` 分支则是这套体系里最精巧的部分：服务不再立即构造，而是返回一个由 `Proxy` 包装的"占位单例"，真正的构造被推迟到 `GlobalIdleValue`（空闲时或首次访问时）。代理的 `get` 拦截器做了三件事——对尚未初始化时访问的 `onDid*`/`onWill*` 命名属性，先返回"空事件"并暂存监听器（early listeners），待真实服务构造完成后再把这些监听器转挂到真实事件上；普通方法则在首次访问时绑定到真实实例并缓存；`getPrototypeOf` 恒返回真实构造函数的 `prototype`，保证 `instanceof` 语义不变。这解决了"注入重服务却拖慢启动"与"监听器注册早于服务就绪"两个启动性能与正确性问题的交集。

Sources: [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L292-L385)

```mermaid
sequenceDiagram
    participant C as 消费者
    participant IS as InstantiationService
    participant P as Proxy（延迟占位）
    participant Idle as GlobalIdleValue
    participant Real as 真实服务实例
    C->>IS: 访问服务属性/方法
    IS->>P: 返回占位单例（未构造）
    alt 访问 onDid* / onWill* 事件
        P-->>C: 返回空事件，暂存监听器
    else 首次访问普通成员
        P->>Idle: 触发 value 惰性求值
        Idle->>Real: 构造真实服务
        Real-->>Idle: 转挂所有暂存监听器
        Idle-->>P: 缓存绑定后的方法
        P-->>C: 返回结果
    end
```

## 服务集合、子服务与所有权：生命周期边界

`ServiceCollection` 本质是一个 `Map<ServiceIdentifier, T | SyncDescriptor>`，`set` 返回旧值、`clone` 浅拷贝全部条目。集合的文档注释点出了它的使用契约：实例化服务会把自身注册进它所持有的集合，因此"由同一组服务派生的多个实例化服务各自需要一份独立的集合"。查找遵循**父链回溯**：`_getServiceInstanceOrDescriptor` 在当前集合未命中时向上层 `_parent` 递归查找，使子服务天然继承父服务的全部可用服务；而"所有权"判定则相反——`_createServiceInstanceWithOwner` 只允许持有该描述符的层级创建实例，从而决定哪个层级负责其销毁。

Sources: [serviceCollection.ts](src/vs/platform/instantiation/common/serviceCollection.ts#L19-L41) [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L165-L182) [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L282-L290)

`createChild(services, store?)` 创建继承当前服务的子实例化服务（保留 strict 与追踪配置），是作用域隔离的标准手段——例如为单个编辑器或测试场景派生一套带本地覆盖的服务。`IInstantiationService` 的 `dispose` 语义在接口注释中写得非常明确，可归纳为下表：

| 对象 | 会被父级 `dispose()` 处理吗 | 依据 |
|------|:---:|------|
| 子实例化服务 | ✅ 全部递归销毁 | [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L50-L65) |
| 由本服务创建的服务实例 | ✅ 进入 `_servicesToMaybeDispose` 并逐一 dispose | 同上 |
| 通过集合传入的**现成**实例 | ❌ "Will NOT dispose services-instances that this service has been created with" | [instantiation.ts](src/vs/platform/instantiation/common/instantiation.ts#L76-L84) |
| 通过 `createInstance` 创建的普通消费者对象 | ❌ "Will NOT dispose consumer-instances" | 同上 |

`_strict` 的另一半保障来自 `StrictServiceCollection`：它继承 `ServiceCollection`，在 `set` 阶段就校验描述符的静态参数数量必须恰好等于首个服务依赖的参数位置，把 `_createInstance` 中"补齐/截断 + console.trace 警告"这类宽容修复在装配期直接变成硬错误。作为对照，Electron 主进程入口 `main.ts` 的 `createServices()` 展示了标准的装配写法——核心服务以现成实例 `services.set(IFileService, fileService)` 注入，重服务以 `services.set(ILifecycleMainService, new SyncDescriptor(LifecycleMainService, undefined, false))` 或 `new SyncDescriptor(RequestService, undefined, true)`（显式开启延迟实例化）注入，最终 `return [new InstantiationService(services, true), ...]` 以严格模式交付。

Sources: [strictServiceCollection.ts](src/vs/platform/instantiation/common/strictServiceCollection.ts#L22-L33) [main.ts](src/vs/code/electron-main/main.ts#L150-L290)

## 工程约束与验证

这套 DI 体系的可用性依赖一系列被工具链强制的约定：服务接口必须含 `_serviceBrand: undefined`、实现侧必须用 `declare readonly _serviceBrand: undefined`（由 `code-declare-service-brand` 规则自动修复）、`createDecorator` 产物只能用作参数装饰器（运行时抛错兜底）。`instantiationService.ts` 中还内置了一个默认关闭的追踪开关（`_enableAllTracing`，注释标注 DO NOT CHECK IN），开启后会构建 `_globalGraph` 记录服务间依赖边，配合 `Trace` 类输出每次创建/调用的耗时，用于服务级性能剖析。测试侧则有官方单测覆盖注入、静态参数、依赖服务等行为，另有 `instantiationServiceMock.ts` 提供的 `TestInstantiationService` 供各处单测替换服务实现。

| 约定 | 强制方式 | 说明 |
|------|---------|------|
| 接口声明 `readonly _serviceBrand: undefined` | 类型系统（`BrandedService`） | 服务参数类型必须携带品牌 |
| 实现 `declare readonly _serviceBrand: undefined` | ESLint/OxLint 规则 `code-declare-service-brand` | 检测到带值写法自动替换为 `declare` 形式 |
| 服务参数必须位于构造函数尾部 | 运行时 + `GetLeadingNonServiceArgs` | 静态业务参数在前，服务参数在后 |
| 同名服务标识符全局唯一 | `createDecorator` 内部缓存 | 重复创建返回同一对象 |

Sources: [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L16-L19) [instantiationService.ts](src/vs/platform/instantiation/common/instantiationService.ts#L32) [instantiationService.test.ts](src/vs/platform/instantiation/test/common/instantiationService.test.ts#L76-L115) [.eslint-plugin-local/code-declare-service-brand.ts](.eslint-plugin-local/code-declare-service-brand.ts#L17-L24)

理解了这套注入体系后，你可以进一步观察它在全局中的位置：`workbench/contrib` 中的功能单元如何借助注入的 `IInstantiationService` 组装视图与控制器，见 [功能贡献模型：workbench/contrib 与注册表扩展点](8-gong-neng-gong-xian-mo-xing-workbench-contrib-yu-zhu-ce-biao-kuo-zhan-dian)；服务实例所继承的 `Disposable` 生命周期基础，见 [base 层：基础工具库、Disposable 生命周期与事件模型](9-base-ceng-ji-chu-gong-ju-ku-disposable-sheng-ming-zhou-qi-yu-shi-jian-mo-xing)；而服务如何通过 `SyncDescriptor` 的 IPC 形态跨进程代理，见 [进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng)。