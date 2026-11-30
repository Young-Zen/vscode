VS Code 的每一个可见功能——资源管理器、搜索视图、调试面板、合并编辑器——都不是硬编码在某个巨型入口文件里的，而是以"贡献"（contribution）为单位，通过一组极简的全局注册表在启动期组装进工作台。本页剖析这套模型的两大支柱：`workbench/contrib` 的功能模块组织方式，以及 `Registry` 注册表驱动的进程内扩展点体系，并解释 `IWorkbenchContribution` 如何配合生命周期阶段完成启动调度。理解本页内容的前提是已了解 [分层架构总览](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions) 与 [依赖注入体系](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce)。

Sources: [source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L35-L47)

## 全局注册表：一个精心克制的 Map

整个贡献模型的地基只有 64 行代码。`IRegistry` 接口仅暴露三个方法：`add` 写入、`knows` 查询、`as` 按类型取出，其实现 `RegistryImpl` 内部就是一个 `Map<string, any>`。`add` 时会断言 id 是字符串、数据是对象、且 id 未被占用（重复注册直接抛错），这保证了每个扩展点键在全进程内唯一。

Sources: [platform.ts](src/vs/platform/registry/common/platform.ts#L9-L30)

注册表本身是模块级单例：`export const Registry: IRegistry = new RegistryImpl()`。各子系统在文件被 import 时向它写入自己命名的键，例如视图系统写入 `workbench.registry.view.containers`，工作台贡献系统写入 `workbench.contributions.kind`（该键已标记 deprecated，推荐改用 `registerWorkbenchContribution2` 函数）。消费方通过 `Registry.as<T>(id)` 把 `any` 断言回具体接口类型——这是整个"扩展点"模式的核心契约：**键的名字即扩展点，接口类型即扩展点的形状**。

Sources: [platform.ts](src/vs/platform/registry/common/platform.ts#L32-L63) [views.ts](src/vs/workbench/common/views.ts#L34-L37) [contributions.ts](src/vs/workbench/common/contributions.ts#L24-L29)

## workbench/contrib：按功能纵切的模块组织

`src/vs/workbench/contrib` 下有 100 余个目录，每个目录对应一个独立功能（`search`、`chat`、`debug`、`mergeEditor`……）。仓库规范明确要求：外部代码不得依赖 `contrib/` 内部；每个贡献有且只有一个 `.contribution.ts` 入口文件；贡献对外暴露的内部 API 只能收敛到一个 `common` 文件；跨贡献依赖必须走该公共 API，不得伸进内部实现。这三条规则让功能之间保持松耦合，删除或重构单个功能时影响面可控。

Sources: [source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L42-L47)

每个贡献目录内部再按目标运行环境切分：`common/`（纯 JS 逻辑与类型契约）、`browser/`（Web/DOM 实现）、`electron-browser/`（浏览器 + Electron IPC）。以 `contrib/files`（资源管理器）为例，`common/files.ts` 定义对外契约，`browser/` 包含资源管理器视图与动作，`electron-browser/` 提供仅桌面可用的命令子集。这套环境目录约定与 [目标运行环境划分](6-mu-biao-yun-xing-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding) 页描述的分层规则完全一致。

Sources: [files 目录](src/vs/workbench/contrib/files/browser/files.contribution.ts#L1-L10)

```mermaid
flowchart TB
    subgraph RegistryKeys["全局注册表 Registry 的若干键"]
        R1["workbench.contributions.kind<br/>(WorkbenchContributionsRegistry)"]
        R2["workbench.registry.view.containers<br/>(ViewContainersRegistryImpl)"]
        R3["workbench.registry.view<br/>(ViewsRegistry)"]
        R4["ExtensionsRegistry<br/>(扩展点声明表)"]
    end
    subgraph Contribs["src/vs/workbench/contrib — 100 余个功能模块"]
        C1["mergeEditor/<br/>mergeEditor.contribution.ts"]
        C2["search/ · chat/ · debug/ · files/ …"]
    end
    subgraph ExtPoint["面向扩展的 JSON 扩展点"]
        E1["viewsContainers"]
        E2["views"]
    end
    C1 -- "Registry.as(...).registerEditorPane / registerConfiguration / registerAction2" --> R1
    C1 -- "注册视图容器与视图" --> R2
    C2 -- "registerWorkbenchContribution2" --> R1
    E1 -- "setHandler 桥接" --> R2
    E2 -- "setHandler 桥接" --> R3
    R4 --> E1
    R4 --> E2
```

Sources: [mergeEditor.contribution.ts](src/vs/workbench/contrib/mergeEditor/browser/mergeEditor.contribution.ts#L29-L107)

## IWorkbenchContribution：功能装配的最小单元

`IWorkbenchContribution` 是一个标记接口——没有任何成员。它约定的不是"能做什么"，而是"如何被创建"：实现类的构造函数通过装饰器声明所需服务（如 `@IInstantiationService`、`@ILogService`），注册表会在合适的时机用实例化服务创建它，并在工作台关闭时统一释放。贡献因此成为把"功能初始化代码"从启动主流程中剥离出来的标准载体。

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L17-L22) [viewsExtensionPoint.ts](src/vs/workbench/api/browser/viewsExtensionPoint.ts#L277-L292)

注册接口 `IWorkbenchContributionsRegistry` 除注册方法外还暴露三样有用的东西：`start(accessor)` 由工作台启动时调用以注入五个基础服务；`whenRestored` 承诺 `Restored` 阶段前的贡献全部就绪；`timings` 记录每个贡献在所属阶段的创建耗时，用于启动性能诊断。

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L111-L134) [contributions.ts](src/vs/workbench/common/contributions.ts#L143-L165)

注册方式有三种实例化形态。其一是按生命周期阶段（`WorkbenchPhase` 四个值，分别对应 `LifecyclePhase` 的 Starting=1、Ready=2、Restored=3、Eventually=4）；其二是 `ILazyWorkbenchContributionInstantiation`（`{ lazy: true }`），只有其他代码显式调用 `getWorkbenchContribution(id)` 时才创建实例；其三是 `IOnEditorWorkbenchContributionInstantiation`，绑定到某个编辑器类型的 `editorTypeId`，仅当该编辑器面板首次被创建时才实例化。注册时若 id 已存在会直接报错，防止同一功能被重复装配。

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L31-L85) [contributions.ts](src/vs/workbench/common/contributions.ts#L167-L208) [lifecycle.ts](src/vs/workbench/services/lifecycle/common/lifecycle.ts#L188-L217)

### 实例化形态对比

| 形态 | 取值 | 创建时机 | 典型用途 |
|------|------|----------|----------|
| 阻塞阶段 | `BlockStartup`（=Starting） | 同步阻塞，编辑器无法显示 | 必须最先就绪的解析器/处理器 |
| 阻塞阶段 | `BlockRestore`（=Ready） | 同步阻塞，UI 状态恢复前 | 服务就绪后立即需要的功能 |
| 非阻塞阶段 | `AfterRestored`（=Restored） | 空闲分片创建 | 视图、面板等常规功能 |
| 非阻塞阶段 | `Eventually` | 待 Restored 完成后再空闲创建 | 纯后台任务 |
| 懒创建 | `{ lazy: true }` | 首次 `getWorkbenchContribution(id)` | 低频访问的功能 |
| 按编辑器 | `{ editorTypeId }` | 对应编辑器面板首次创建 | 编辑器专属逻辑 |

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L31-L83)

## 启动调度：从同步阻塞到空闲分片

`start()` 是整个调度的心脏。它在工作台启动时被调用，先订阅 `onDidShutdown`（关闭时清空所有贡献实例的 disposable），随后按 Starting → Ready → Restored → Eventually 的顺序向生命周期服务订阅四个阶段，最后补处理"按编辑器"形态——已经实例化过的编辑器类型立即创建对应贡献，未实例化的则监听 `onWillInstantiateEditorPane` 事件。

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L246-L270)

不同阶段的调度语义差异是理解启动性能的关键。**Starting 与 Ready 阶段同步阻塞执行**：全部贡献按注册顺序逐个 `createInstance`，前后打上 `code/willCreateWorkbenchContributions/{phase}` 性能标记——代价是拖慢编辑器首屏。而 **Restored 与 Eventually 阶段改为空闲分片**：借助 `runWhenGlobalIdle` 在浏览器空闲窗口里逐个创建，每个贡献创建完检查 `idle.timeRemaining() < 1` 则重新排队；Eventually 阶段还会先 `await whenRestored`，确保严格的阶段先后关系。

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L296-L367)

注册表还内置了性能守卫：阻塞阶段的单个贡献创建超过 20ms、非阻塞阶段超过 100ms，会通过日志服务发出警告；带 id 的贡献的创建耗时全部计入 `timings` 表。配合懒创建与按编辑器创建，这套机制把"功能多少"与"启动快慢"解耦——新增功能若选对实例化形态，理论上不会拖慢首屏。

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L143-L146) [contributions.ts](src/vs/workbench/common/contributions.ts#L397-L412)

```mermaid
sequenceDiagram
    participant WB as Workbench 启动流程
    participant REG as WorkbenchContributionsRegistry
    participant LC as LifecycleService
    WB->>REG: start(accessor) 注入五个服务
    REG->>LC: 订阅 Starting/Ready/Restored/Eventually
    LC-->>REG: 阶段 Starting 到达
    Note over REG: 同步阻塞逐个 createInstance（>20ms 告警）
    LC-->>REG: 阶段 Ready 到达
    Note over REG: 同步阻塞逐个 createInstance
    LC-->>REG: 阶段 Restored 到达
    Note over REG: runWhenGlobalIdle 空闲分片<br/>完成后 complete whenRestored
    LC-->>REG: 阶段 Eventually 到达
    Note over REG: 先 await whenRestored<br/>再以 3000ms 超时空闲分片
```

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L283-L367)

## 启动装配点：workbench.*.main.ts 的三份清单

注册表键是"懒"的——只有 import 了注册文件并执行了 `Registry.add`/`registerXxx` 调用，扩展点才真正生效。因此每个贡献必须在入口文件中被 import 一次。共享入口 `workbench.common.main.ts` 按区域组织：核心与编辑器、工作台动作、**API 扩展点**（`menusExtensionPoint`、`configurationExtensionPoint`、`viewsExtensionPoint`）、工作台部件、服务单例、最后是几十行 `contrib/` 贡献导入清单（遥测、首选项、搜索、合并编辑器……）。

Sources: [workbench.common.main.ts](src/vs/workbench/workbench.common.main.ts#L6-L43) [workbench.common.main.ts](src/vs/workbench/workbench.common.main.ts#L202-L349)

环境入口在此基础上叠加差异：`workbench.desktop.main.ts` 先 import common 清单，再引入桌面专属的 `desktop.main`、`desktop.contribution` 与大量 `electron-browser` 服务实现；`workbench.web.main.ts` 走对应的 web 版本。官方规范把三个入口称为"唯一被加载的代码"——未被任何入口引用的贡献文件物理上不会进入产物，这是最彻底的树摇。

Sources: [workbench.desktop.main.ts](src/vs/workbench/workbench.desktop.main.ts#L13-L120) [source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L49-L56)

`registerSingleton` 是入口文件里的另一类注册。它把接口标识符与实现类（包成 `SyncDescriptor`）压入模块级数组 `_registry`，等待实例化服务在首次消费时解析。`InstantiationType.Eager` 表示"有消费者依赖就立即创建"，`Delayed` 则"首次真正使用才创建"——入口文件清一色选用 `Delayed`，与贡献的空闲分片策略共同压低启动成本。

Sources: [extensions.ts](src/vs/platform/instantiation/common/extensions.ts#L9-L37) [workbench.common.main.ts](src/vs/workbench/workbench.common.main.ts#L149-L197)

### 两类"注册"的职责边界

| 维度 | `registerSingleton` | `registerWorkbenchContribution2` |
|------|--------------------|----------------------------------|
| 注册物 | 服务接口 → 实现类的映射 | 贡献类本身 |
| 创建者 | InstantiationService（按需） | WorkbenchContributionsRegistry（按阶段） |
| 生命周期 | 与消费它的对象共存亡 | 工作台关闭时统一 dispose |
| 适用内容 | 可复用的能力（查询、存储、主题） | 有副作用的装配逻辑（注册视图、订阅事件） |

Sources: [extensions.ts](src/vs/platform/instantiation/common/extensions.ts#L11-L33) [contributions.ts](src/vs/workbench/common/contributions.ts#L141-L165)

## 进程内扩展点：以视图注册表为例

`Extensions.ViewContainersRegistry`（键名 `workbench.registry.view.containers`）演示了一个典型进程内扩展点的完整形状：接口 `IViewContainersRegistry` 声明 `registerViewContainer`/`deregisterViewContainer`/`get`/`getViewContainers` 等方法与 `onDidRegister` 事件；实现类维护 `Map<ViewContainerLocation, ViewContainer[]>` 与默认容器列表，重复 id 的注册是幂等的空操作（直接返回已有容器），每次成功注册都会触发事件供布局系统响应。

Sources: [views.ts](src/vs/workbench/common/views.ts#L149-L246)

文件末尾的 `Registry.add(Extensions.ViewContainersRegistry, new ViewContainersRegistryImpl())` 完成挂载——注意这与 `WorkbenchContributionsRegistry` 的挂载方式一字不差：**每个扩展点 = 一个接口 + 一个实现类 + 一行 `Registry.add`**。任何模块在任意 import 时机都可以 `Registry.as<IViewContainersRegistry>(...)` 取出它并登记内容，注册表把"谁先谁后 import"的不确定性变成了确定性的事件驱动。

Sources: [views.ts](src/vs/workbench/common/views.ts#L280) [contributions.ts](src/vs/workbench/common/contributions.ts#L434)

## 面向扩展的 JSON 扩展点：从 package.json 到注册表

进程内扩展点只服务 VS Code 自身代码。第三方扩展的 `package.json` 贡献（`contributes.*`）走的是另一条链路：`ExtensionsRegistry.registerExtensionPoint`。它做三件事——为扩展点名建 `ExtensionPoint` 对象、把 JSON Schema 注入 `contributes` 属性并注册到 JSON 校验服务、可选地注册 `activationEventsGenerator` 用来自动推导激活事件。

Sources: [extensionsRegistry.ts](src/vs/workbench/services/extensions/common/extensionsRegistry.ts#L663-L694)

`ExtensionPoint` 是生产者-消费者解耦的缓冲区。扩展宿主扫描完所有清单后调用 `acceptUsers(users)`，扩展点内部与上一次的用户列表做差集得到 `{added, removed}` 增量；核心侧则通过 `setHandler(handler)` 消费——每个扩展点只允许一个 handler（重复设置抛错），且 handler 与数据都就绪后才会真正执行，任何异常被捕获上报而不是打断启动。

Sources: [extensionsRegistry.ts](src/vs/workbench/services/extensions/common/extensionsRegistry.ts#L109-L158)

桥接发生在 `viewsExtensionPoint.ts`：它声明 `viewsContainers` 与 `views` 两个扩展点（后者通过 `deps` 声明依赖前者，并用 `activationEventsGenerator` 为每个视图 id 生成 `onView:${id}` 激活事件），然后把消费逻辑封装成 `ViewsExtensionHandler` 这个**工作台贡献**——以 `WorkbenchPhase.BlockStartup` 注册。该 handler 的 `setHandler` 回调把扩展声明的容器校验、排序后写入 `ViewContainersRegistry`，把视图写入 `ViewsRegistry`，从而让第三方扩展与内置功能汇入同一条注册表河流。

Sources: [viewsExtensionPoint.ts](src/vs/workbench/api/browser/viewsExtensionPoint.ts#L252-L303) [viewsExtensionPoint.ts](src/vs/workbench/api/browser/viewsExtensionPoint.ts#L742-L760)

```mermaid
flowchart LR
    M["扩展 package.json<br/>contributes.viewsContainers"] --> V["扩展宿主扫描清单"]
    V --> S["ExtensionsRegistry<br/>JSON Schema 校验"]
    S --> P["ExtensionPoint.acceptUsers<br/>计算 added / removed 增量"]
    P --> H["ViewsExtensionHandler<br/>BlockStartup 贡献中的 setHandler 回调"]
    H --> R1["ViewContainersRegistry<br/>registerViewContainer"]
    H --> R2["ViewsRegistry<br/>registerViews"]
    R1 --> UI["活动栏 / 侧边栏 / 面板渲染"]
    R2 --> UI
```

Sources: [viewsExtensionPoint.ts](src/vs/workbench/api/browser/viewsExtensionPoint.ts#L294-L344)

值得注意的是进程内注册表与 JSON 扩展点并非竞争关系而是分层关系：内置功能直接调用 `Registry.as(...).registerXxx()`（如资源管理器注册 `explorer` 容器），扩展声明则经由 handler 翻译成对同一批注册表的调用。两条路最终都收敛到 `ViewContainersRegistryImpl` 的数据结构中，UI 层（详见 [workbench UI 框架](12-workbench-ui-kuang-jia-bu-ju-ti-xi-bu-jian-yu-shi-tu-zu-jian)）只面向注册表编程，完全不关心条目来自内核还是扩展。扩展侧 API 的契约面（哪些贡献键可用、需要哪些提案 API）则是另一套话题，参见 [扩展 API 契约：vscode.d.ts 稳定 API 与提案机制](14-kuo-zhan-api-qi-yue-vscode-d-ts-wen-ding-api-yu-ti-an-ji-zhi) 与 [扩展宿主架构](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi)。

Sources: [viewsExtensionPoint.ts](src/vs/workbench/api/browser/viewsExtensionPoint.ts#L305-L329) [views.ts](src/vs/workbench/common/views.ts#L216-L246)

## 样本解剖：mergeEditor.contribution.ts

把前述机制浓缩到一个文件里看。`contrib/mergeEditor/browser/mergeEditor.contribution.ts` 共 108 行，按序完成了六类注册：向编辑器面板注册表注册 `MergeEditor` 面板及其输入描述符；向编辑器工厂注册表注册序列化器（决定窗口重载后如何恢复合并编辑器）；向配置注册表注册 `mergeEditor.*` 设置项；连续 20 余次 `registerAction2` 登记全部命令；用旧式 API 注册一个 `Restored` 阶段的贡献、用新式 API 以 `BlockStartup` 注册编辑器解析贡献；最后向无障碍视图注册表登记辅助说明。

Sources: [mergeEditor.contribution.ts](src/vs/workbench/contrib/mergeEditor/browser/mergeEditor.contribution.ts#L29-L107)

这个样本揭示了贡献文件的统一心智模型：**一个 `.contribution.ts` 文件 = 对若干扩展点的声明式登记清单**，文件自身几乎没有运行逻辑，全部副作用就是把类、描述符、配置对象写入各注册表。真正有行为的地方在它 import 的类里——例如 `MergeEditorResolverContribution` 以 `ID` 静态属性 + 构造注入的组合满足 `registerWorkbenchContribution2` 的签名要求。

Sources: [mergeEditor.contribution.ts](src/vs/workbench/contrib/mergeEditor/browser/mergeEditor.contribution.ts#L101-L107) [viewsExtensionPoint.ts](src/vs/workbench/api/browser/viewsExtensionPoint.ts#L277-L292)

另一种常见形态是"配置贡献"：`browser/workbench.contribution.ts` 通过 `Registry.as<IConfigurationRegistry>(ConfigurationExtensions.Configuration)` 集中登记 `workbench.*` 全家桶设置，并在同一文件里注册配置迁移贡献（`Eventually` 阶段）与动态安全配置贡献（`AfterRestored` 阶段）——设置声明与迁移逻辑同置一处，符合"单一入口"规范。

Sources: [workbench.contribution.ts](src/vs/workbench/browser/workbench.contribution.ts#L22-L34)

## 选择注册 API 的决策表

| 需求 | 应使用的 API | 注册位置 |
|------|-------------|----------|
| 提供可复用服务 | `registerSingleton` + `InstantiationType.Delayed` | 贡献文件或入口文件 |
| 启动期装配逻辑 | `registerWorkbenchContribution2(id, ctor, phase)` | `.contribution.ts` 末尾 |
| 低频功能延迟创建 | `registerWorkbenchContribution2(id, ctor, { lazy: true })` | 同上 |
| 编辑器专属逻辑 | `registerWorkbenchContribution2(id, ctor, { editorTypeId })` | 同上 |
| 新增一种可登记的内容类型 | 新接口 + 实现类 + `Registry.add` | 新建 `xxxRegistry.ts` |
| 允许扩展通过 package.json 贡献 | `ExtensionsRegistry.registerExtensionPoint` + handler 贡献 | `api/` 目录下 |

Sources: [extensions.ts](src/vs/platform/instantiation/common/extensions.ts#L25-L33) [contributions.ts](src/vs/workbench/common/contributions.ts#L167-L171) [extensionsRegistry.ts](src/vs/workbench/services/extensions/common/extensionsRegistry.ts#L680-L694)

## 实践清单：新增一个贡献模块

完整落地一个新功能的步骤高度模式化。第一步，在 `src/vs/workbench/contrib/<feature>` 下建立 `common/` 与 `browser/`（必要时 `electron-browser/`），公共契约放 `common/<feature>.ts`。第二步，编写各实现类，构造函数用装饰器声明服务依赖。第三步，创建唯一的 `<feature>.contribution.ts`，按需调用 `registerConfiguration`、`registerAction2`、`registerWorkbenchContribution2` 等注册 API——实例化形态默认选 `AfterRestored` 或 `Eventually`，除非有硬性的启动顺序依赖。第四步，在 `workbench.common.main.ts`（或对应环境入口）的贡献区添加一行 import。第五步，若功能需要暴露给扩展，再回到 `api/` 目录定义扩展点并编写桥接贡献。

Sources: [source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L42-L56) [contributions.ts](src/vs/workbench/common/contributions.ts#L31-L62)

两条工程纪律值得强调：贡献的构造函数应保持轻量，重活放到事件回调或 `Eventually` 阶段，否则会被注册表的 20ms/100ms 告警点名；跨贡献引用必须走对方 `common` 文件暴露的 API，防止形成内部实现耦合——分层检查器与 ESLint 规则会在构建期强制这两类约束，详见 [代码质量守护](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)。

Sources: [contributions.ts](src/vs/workbench/common/contributions.ts#L143-L146) [source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L42-L47)

## 延伸阅读

贡献模型是理解 VS Code 代码组织的枢纽：向下依赖 [依赖注入体系](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce) 提供的实例化服务与单例注册；向上支撑了 [workbench UI 框架](12-workbench-ui-kuang-jia-bu-ju-ti-xi-bu-jian-yu-shi-tu-zu-jian) 的部件与视图组装。对扩展侧机制感兴趣的读者，建议按 [扩展 API 契约：vscode.d.ts 稳定 API 与提案机制](14-kuo-zhan-api-qi-yue-vscode-d-ts-wen-ding-api-yu-ti-an-ji-zhi) → [扩展宿主架构：mainThread 与 extHost 的 RPC 通道模式](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi) 的顺序继续深入；若关注启动性能与注册表调度在全流程中的位置，可结合 [构建系统解析](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng) 与 [测试体系全景](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi) 观察这套装配逻辑如何被构建与测试所覆盖。