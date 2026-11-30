本页深入剖析 VS Code 工作台的 UI 框架三要素：**布局体系**（以 `SerializableGrid` 为核心的网格编排）、**部件**（Part——占据窗口固定区域的顶层容器）与**视图组件**（Composite / ViewPane——部件内可切换、可扩展的内容单元）。理解这三层结构是读懂任何 `workbench/contrib` 功能界面代码的前提：所有用户可见的界面，最终都落在"布局网格 → 部件 → 复合组件 → 视图窗格"这条渲染链上。本页聚焦浏览器端（`src/vs/workbench/browser/`）的实现，编辑器内核与扩展贡献机制分别由独立页面展开。

## 设计总纲：一条渲染链，两种内容形态

Workbench 的 UI 架构可以浓缩为一句话：**`Layout` 用一棵序列化网格树分割窗口，每个叶子节点是一个 `Part`；`Part` 内部按需装载两种内容形态——可切换的 `Composite`（侧边栏/面板/辅助栏）或自组织的编辑器组网格（`EditorPart`）**。前者的内容单元由扩展注册表驱动，后者的内容单元是编辑器分组。这种"框架管分割、部件管内容、注册表管供给"的分工，使得界面骨架与功能贡献完全解耦。

```mermaid
graph TD
    L["Workbench / Layout<br/>IWorkbenchLayoutService"] --> G["workbenchGrid<br/>SerializableGrid&lt;ISerializableView&gt;"]
    G --> P1["TitleBarPart"] & P2["ActivitybarPart"] & P3["SidebarPart"] & P4["EditorPart"] & P5["PanelPart"] & P6["AuxiliaryBarPart"] & P7["StatusBarPart"]
    P3 & P5 & P6 --> PC["AbstractPaneCompositePart<br/>（复合组件宿主 + 切换条）"]
    PC --> C["PaneComposite<br/>（视图容器复合组件）"]
    C --> VPC["ViewPaneContainer"]
    VPC --> VP1["ViewPane"] & VP2["ViewPane"]
    P4 --> EG["EditorPart 自持网格<br/>SerializableGrid&lt;IEditorGroupView&gt;"]
```

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L1778-L1857), [editorPart.ts](src/vs/workbench/browser/parts/editor/editorPart.ts#L196-L200)

## 类层次：Component 之下的双支线

整个 workbench UI 框架建立在一条共同的基类链上：`Themable → Component`。`Component` 提供三件基础设施——按 id 派生的 `Memento` 状态持久化、主题服务监听（`onWillSaveState` 时自动落盘），以及通过 `getId()` 的统一标识。这是所有界面组件"可记忆、可换肤"的物理基础。

```mermaid
classDiagram
    Themable <|-- Component
    Component <|-- Composite
    Component <|-- Part
    Composite <|-- PaneComposite
    Part <|-- CompositePart
    Part <|-- EditorPart
    CompositePart <|-- AbstractPaneCompositePart
    AbstractPaneCompositePart <|-- SidebarPart
    AbstractPaneCompositePart <|-- PanelPart
    AbstractPaneCompositePart <|-- AuxiliaryBarPart
    Pane <|-- ViewPane
    Component <|-- ViewPaneContainer
```

| 类 | 基类 | 位置 | 职责 |
|---|---|---|---|
| `Component` | `Themable` | workbench/common/component.ts | Memento 状态 + 主题集成 |
| `Part` | `Component`，实现 `ISerializableView` | browser/part.ts | 布局网格叶子节点：标题区/内容区骨架 |
| `Composite` | `Component` | browser/composite.ts | 部件内可切换内容单元的抽象（生命周期契约） |
| `PaneComposite` | `Composite` | browser/panecomposite.ts | 将内容委托给 `ViewPaneContainer` 的视图容器 |
| `CompositePart` | `Part` | browser/parts/compositePart.ts | 承载多个 `Composite` 并负责切换/工具栏/进度条 |
| `AbstractPaneCompositePart` | `CompositePart` | browser/parts/paneCompositePart.ts | 增加复合切换条、拖放、视图子菜单 |
| `EditorPart` | `Part` | browser/parts/editor/editorPart.ts | 编辑器分组网格 + 居中布局 |
| `ViewPane` | `Pane`（base 层），实现 `IView` | browser/parts/views/viewPane.ts | 视图窗格：标题栏动作、作用域上下文键 |
| `ViewPaneContainer` | `Component` | browser/parts/views/viewPaneContainer.ts | 以 `PaneView` 布局托管一组 `ViewPane` |

Sources: [component.ts](src/vs/workbench/common/component.ts#L12-L33), [part.ts](src/vs/workbench/browser/part.ts#L195-L227), [composite.ts](src/vs/workbench/browser/composite.ts#L22-L48)

`Part` 与 `Composite` 的关键差异在于它们与布局系统的契约。`Part` 实现 `ISerializableView` 接口——暴露 `element`、`minimumWidth/Height`、`maximumWidth/Height`、`layout()`、`setVisible()`、`toJSON()`，因此能被网格引擎直接驱动；而 `Composite` 定义的是内容生命周期契约：`create()` → `setVisible(true|false)` → `layout()` → `focus()` → `dispose()`，注释明确指出复合组件"创建一次、显示隐藏多次"的语义，用于侧边栏与面板中同时只显示一个的内容单元。

Sources: [part.ts](src/vs/workbench/browser/part.ts#L357-L381), [composite.ts](src/vs/workbench/browser/composite.ts#L29-L48), [composite.ts](src/vs/workbench/browser/composite.ts#L110-L155)

## Workbench 启动序列与 DOM 骨架

`Workbench` 类直接继承自 `Layout`——布局编排器不是外部服务，而是工作台本体的一部分。其 `startup()` 按严格顺序执行：初始化服务集合 → 注册 `IWorkbenchLayoutService` 为自身 → 渲染 DOM → 创建网格布局 → 首次 `layout()` → 异步 `restore()`（恢复各部件状态）。这个顺序决定了任何部件在其 `create()` 被调用前都不可见 DOM，也解释了为什么部件代码中大量存在"延迟到 restore 阶段再操作 DOM"的防御性写法。

```mermaid
sequenceDiagram
    participant M as desktop.main / web.main
    participant W as Workbench (extends Layout)
    participant L as Layout.initLayout
    participant P as 各 Part
    M->>W: new Workbench(parent) + startup()
    W->>W: initServices（注册自身为 IWorkbenchLayoutService）
    W->>L: initLayout(accessor)
    L->>L: initLayoutState（读取持久化布局状态）
    W->>W: renderWorkbench（创建 .part DOM 容器）
    W->>P: part.create(partContainer)
    W->>L: createWorkbenchLayout（构建 workbenchGrid）
    W->>L: layout()（测量容器 → 网格布局）
    W->>P: restoreParts()（异步恢复视图容器与编辑器）
```

Sources: [workbench.ts](src/vs/workbench/browser/workbench.ts#L66-L86), [workbench.ts](src/vs/workbench/browser/workbench.ts#L111-L162)

`renderWorkbench()` 生成 `.monaco-workbench` 根容器，并叠加平台类（windows/linux/mac）、浏览器类、以及来自 `getLayoutClasses()` 的状态类。随后按固定顺序创建九类部件的 DOM 宿主：每类部件对应一个带 `part` CSS 类的 `div`（状态栏特例使用 `<footer>` 元素），`id` 属性直接写入 `Parts` 枚举值。Editor 部件被赋予 `role="main"`，状态栏被赋予 `role="status"`——ARIA 语义在骨架创建时即已固化。

Sources: [workbench.ts](src/vs/workbench/browser/workbench.ts#L300-L350), [workbench.ts](src/vs/workbench/browser/workbench.ts#L325-L343), [workbench.ts](src/vs/workbench/browser/workbench.ts#L352-L362)

| Parts 常量 | DOM id（`workbench.parts.*`） | CSS 类 | 语义角色 |
|---|---|---|---|
| `TITLEBAR_PART` | titlebar | `.part.titlebar` | 无 |
| `BANNER_PART` | banner | `.part.banner` | banner |
| `ACTIVITYBAR_PART` | activitybar | `.part.activitybar`（left/right） | 无 |
| `SIDEBAR_PART` | sidebar | `.part.sidebar`（left/right） | 无 |
| `CHAT_PART` | chat | `.part.chat`（可选，仅启动时注册才存在） | 无 |
| `EDITOR_PART` | editor | `.part.editor` | **main** |
| `PANEL_PART` | panel | `.part.panel.basepanel`（bottom/left/…） | 无 |
| `AUXILIARYBAR_PART` | auxiliarybar | `.part.auxiliarybar.basepanel` | 无 |
| `STATUSBAR_PART` | statusbar | `.part.statusbar` | **status**（footer 元素） |

Sources: [layoutService.ts](src/vs/workbench/services/layout/browser/layoutService.ts#L21-L33), [workbench.ts](src/vs/workbench/browser/workbench.ts#L326-L337)

值得注意的两个设计细节：其一，`CHAT_PART` 只有在窗口启动时有功能注册了聊天部件才会进入网格（`registerPart` 必须在布局创建前完成，否则抛出显式错误），这让聊天面板成为"可选网格成员"而非硬编码区域；其二，`Parts` 枚举中还包含 `SESSIONS_PART` 等供独立工作台（Agent 会话窗口）使用的条目，它们不属于主窗口网格，属于 sessions 层的扩展形态。

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L1374-L1377), [layout.ts](src/vs/workbench/browser/layout.ts#L1798-L1802)

## 布局核心：createGridDescriptor 与序列化网格

`Layout` 将整窗布局表达为一棵 `SerializableGrid` 树：根节点是**垂直分支**，从上到下依次为"标题栏 + 横幅"分支、**中间区水平分支**、状态栏叶子。中间分支的子节点排序由 `arrangeMiddleSectionNodes()` 计算，是整个布局体系中最核心的编排函数——它依据面板位置（`Position.BOTTOM/TOP` 时面板水平、反之垂直）、侧边栏位置与面板对齐方式（`PanelAlignment`），把活动栏、主侧边栏、编辑器（含可选聊天部件）、面板、辅助侧边栏六个视图装配成正确的兄弟序列。

```mermaid
graph TD
    ROOT["根分支 · Orientation.VERTICAL"] --> TOP["分支: TitleBarPart → BannerPart"]
    ROOT --> MID["中间分支 · Orientation.HORIZONTAL"]
    MID --> AC["ActivitybarPart"]
    MID --> SB["SidebarPart"]
    MID --> ED["EditorPart（+ 可选 ChatPart 停靠）"]
    MID --> PB["PanelPart（垂直停靠时为直接兄弟）"]
    MID --> AB["AuxiliaryBarPart"]
    ROOT --> ST["StatusBarPart"]
```

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L3734-L3862), [layout.ts](src/vs/workbench/browser/layout.ts#L3642-L3732)

当面板水平停靠（底部/顶部）时，编排算法不是简单平铺，而是构造**嵌套分支**：编辑器区与相邻侧边栏组成一个子分支（决定哪些侧边栏"贴着"编辑器，取决于面板对齐方式），该子分支再与面板垂直堆叠。编辑器的尺寸在两种模式下都采用"剩余空间"策略——先扣除各部件的最小/缓存尺寸，余量全部分配给 `editorNode`。理解这一点非常重要：**编辑器区域是布局的弹性缓冲区**，所有部件的显示、隐藏、最大化本质上都是在重新瓜分编辑器让出的空间。

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L3652-L3706), [layout.ts](src/vs/workbench/browser/layout.ts#L3691-L3698)

网格的构建入口 `createWorkbenchGrid()` 将 `Parts` 枚举值映射为部件实例，调用 `SerializableGrid.deserialize()` 从 `createGridDescriptor()` 产出的描述符还原网格（`proportionalLayout: false` 保证部件按像素而非比例分配）。窗口启动、以及应用整体布局状态（`applyPartsLayoutState`）时都走"重建网格"路径——相比逐个 show/hide/move，重建保证不经过中间排列状态、不迁移焦点。

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L1862-L1885), [layout.ts](src/vs/workbench/browser/layout.ts#L1958-L1968)

运行期布局刷新由 `layout()` 驱动：测量窗口客户区（全屏时改测 `document.body`），设定根容器尺寸，然后 `workbenchGrid.layout(width, height)` 让网格引擎自顶向下递归调用每个 `Part.layout()`。之后所有部件的可见性切换（`setViewVisible`）、尺寸调整（`resizeView`）、位置迁移（`moveView`/`moveViewTo`）都直接操作这棵网格，例如活动栏位置的左/右切换就是一次网格内 `moveViewTo`。

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L2218-L2237), [layout.ts](src/vs/workbench/browser/layout.ts#L2556-L2579)

## 布局状态：CSS 类、状态键与持久化

布局体系的状态管理有三条并行的通道，各司其职。**第一通道是 CSS 类**：`LayoutClasses` 枚举将 `nosidebar`、`nopanel`、`noauxiliarybar`、`nostatusbar`、`fullscreen`、`maximized`、`modern-ui` 等状态类写入根容器，所有视觉联动（阴影、浮动卡片边距、sash 端点对齐）都由样式系统响应这些类，而非 JS 内联计算。

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L104-L128)

**第二通道是运行时状态键**：`LayoutStateModel` 维护诸如 `SIDEBAR_HIDDEN`、`SIDEBAR_SIZE`、`PANEL_POSITION`、`PANEL_ALIGNMENT`、`EDITOR_HIDDEN` 等键，向外界暴露统一的 `getPartsLayoutState()` 快照——其中侧边栏、面板、辅助栏各自携带 `visible/size/viewContainerId/maximized`。这个快照是窗口间同步与命令面板"重置视图位置"等功能的数据源。

| 结构/设置 | 作用 | 来源 |
|---|---|---|
| `IPartsLayoutState` | 三大浮动部件的整体排列快照 | layoutService.ts |
| `Position`（LEFT/RIGHT/BOTTOM/TOP） | 侧边栏与面板的停靠方位 | layoutService.ts |
| `PanelAlignment`（left/center/right/justify） | 水平面板的对齐 | layoutService.ts |
| `LayoutSettings.ACTIVITY_BAR_LOCATION` | 活动栏 default/top/bottom/hidden | layoutService.ts |
| `ZenModeSettings.*` | 禅模式各开关 | layoutService.ts |

Sources: [layoutService.ts](src/vs/workbench/services/layout/browser/layoutService.ts#L139-L168), [layoutService.ts](src/vs/workbench/services/layout/browser/layoutService.ts#L35-L61)

**第三通道是存储持久化**：`onWillSaveState` 时布局从网格读取三大部件的当前尺寸（隐藏部件使用 `getViewCachedVisibleSize` 读取"隐藏前尺寸"）写入初始化值，下次启动 `createGridDescriptor()` 直接以这些值为叶子尺寸，实现布局的像素级还原。聊天部件则使用独立版本化的存储键（含 `version` 字段的 `IChatPartLayout`），避免结构演化时的脏数据。

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L1827-L1850), [layout.ts](src/vs/workbench/browser/layout.ts#L167-L186)

## 部件内幕：Part 骨架、PartLayout 与复合切换

`Part` 基类的 DOM 骨架由 `create()` 建立：子类覆写 `createTitleArea()` 与 `createContentArea()` 提供各自的标题与内容区，`PartLayout` 则负责在给定宽高内做四段切分——标题区、可选头部区、可选底部区、内容区，各区域高度常量默认 35px（Modern UI 下 32px），内容区高度等于总高减去其余三段。头部/底部的动态增删（如面板内的进度头部）通过 `setHeaderArea()/removeHeaderArea()` 配合 `relayout()` 完成。这种"骨架 + 内部布局器"的分离让每个具体部件只需关心内容区里放什么。

Sources: [part.ts](src/vs/workbench/browser/part.ts#L243-L251), [part.ts](src/vs/workbench/browser/part.ts#L383-L451), [part.ts](src/vs/workbench/browser/part.ts#L274-L328)

侧边栏、面板、辅助栏三个部件共享同一条精化链：`Part → CompositePart → AbstractPaneCompositePart`。`CompositePart` 持有一个 `CompositeRegistry`，负责复合组件的懒实例化（`createComposite`）、激活切换（`openComposite`，用令牌机制防止长任务竞态）、标题更新与进度指示器管理。`AbstractPaneCompositePart` 在此之上引入 `PaneCompositeBar`（复合切换条，即活动栏图标或面板顶部标签）、拖放支持、空面板提示等能力，并声明 `IPaneCompositePart` 的完整 API 面（`openPaneComposite/getActivePaneComposite/getPaneComposites` 等）。

Sources: [compositePart.ts](src/vs/workbench/browser/parts/compositePart.ts#L64-L131), [paneCompositePart.ts](src/vs/workbench/browser/parts/paneCompositePart.ts#L51-L118)

三个具体部件只是参数化配置的差异：`SidebarPart` 声明 `minimumWidth: 170`、绑定 `Extensions.Viewlets` 注册表与 `ViewContainerLocation.Sidebar`；`PanelPart` 与 `AuxiliaryBarPart` 分别绑定 Panels 与 Auxiliary 注册表和对应位置。服务层则由单例 `PaneCompositePartService` 收口——它内部实例化三个部件并以 `ViewContainerLocation` 为键建表，将 `openPaneComposite` 等调用按位置路由到正确部件，并聚合三个部件的开/关事件。这体现了本仓库"功能服务屏蔽部件拓扑"的一贯风格：调用方永远面对 `ViewContainerLocation` 枚举，不接触具体 Part 类。

| ViewContainerLocation | 部件 | 注册表标识 | 典型内容 |
|---|---|---|---|
| `Sidebar` | `SidebarPart` | `Extensions.Viewlets` | 资源管理器、搜索、源代码管理 |
| `Panel` | `PanelPart` | `Extensions.Panels` | 终端、问题、输出、调试控制台 |
| `AuxiliaryBar` | `AuxiliaryBarPart` | `Extensions.Auxiliary` | 聊天/Copilot 面板 |

Sources: [sidebarPart.ts](src/vs/workbench/browser/parts/sidebar/sidebarPart.ts#L42-L118), [paneCompositePartService.ts](src/vs/workbench/browser/parts/paneCompositePartService.ts#L22-L49), [paneCompositePartService.ts](src/vs/workbench/browser/parts/paneCompositePartService.ts#L105)

另一条值得留意的支线是 `MultiWindowParts<T>`：辅助窗口（浮动编辑器窗口）普及后，标题栏、状态栏、编辑器部件等服务都以"mainPart + 按窗口注册的 parts 集合"建模，`getPartByDocument()` 按 DOM 归属解析当前窗口的部件实例。部件与多窗口的关系是理解 `IEditorPartsView`、辅助窗口布局的前提。

Sources: [part.ts](src/vs/workbench/browser/part.ts#L453-L493)

## 视图体系：注册表驱动的 ViewPane 树

侧边栏/面板/辅助栏的内容由一套纯注册表机制供给。`common/views.ts` 定义了两个注册表——`ViewContainersRegistry`（视图容器）与 `ViewsRegistry`（视图描述符），以及三个存放位置 `ViewContainerLocation`。`IViewsRegistry` 接口提供 `registerViews/deregisterViews/moveViews` 与配套事件（`onViewsRegistered/onViewsDeregistered/onDidChangeContainer`），`IViewContainerModel` 则是容器的动态视图集合模型（`allViewDescriptors/activeViewDescriptors/visibleViewDescriptors` 及可见性/折叠/尺寸/移动操作）——注册表是静态供给，模型是运行时投影。

Sources: [views.ts](src/vs/workbench/common/views.ts#L34-L43), [views.ts](src/vs/workbench/common/views.ts#L408-L434), [views.ts](src/vs/workbench/common/views.ts#L356-L386)

视图容器与视图的典型注册发生在各 contrib 模块的贡献阶段：以 Search 为例，容器描述符（含 `ctorDescriptor: SyncDescriptor(ViewPaneContainer, [...])`、图标、排序、`hideIfEmpty`）注册到 `ViewContainerLocation.Sidebar`；随后一条 `IViewDescriptor`（含 `ctorDescriptor: SyncDescriptor(SearchView)`、`canMoveView`、打开命令与快捷键）通过 `ViewsRegistry.registerViews` 挂入该容器。`SyncDescriptor` 保证视图类只在真正显示时才被依赖注入实例化——这正是惰性 UI 的实现机制，也与依赖注入体系页所述的子容器注入一脉相承。

Sources: [search.contribution.ts](src/vs/workbench/contrib/search/browser/search.contribution.ts#L55-L82)

```mermaid
flowchart LR
    A["contrib 模块<br/>registerViewContainer / registerViews"] --> B["ViewContainersRegistry<br/>ViewsRegistry（静态供给）"]
    B --> C["ViewContainerModel<br/>活动/可见视图描述符投影"]
    C -->|openPaneComposite| D["ViewPaneContainer<br/>PaneView 分栏布局"]
    D --> E["ViewPane 实例<br/>SyncDescriptor 延迟实例化"]
    PC["AbstractPaneCompositePart<br/>Sidebar/Panel/AuxiliaryBar"] --> C
```

Sources: [views.ts](src/vs/workbench/common/views.ts#L408-L434), [panecomposite.ts](src/vs/workbench/browser/panecomposite.ts#L44-L74)

视图组件的渲染栈自底向上是：base 层的 `Pane`（可折叠分栏，管理 header 尺寸与 body 最小/最大尺寸约束，挂入 `PaneView` 分栏容器）→ workbench 层的 `ViewPane`。`ViewPane` 在 base 能力之上叠加了工作台语义：每个视图拥有独立的**作用域上下文键服务**（`view` 与 `viewLocation` 键自动可用）、`ViewMenuActions`（标题菜单）、欢迎内容控制器（`ViewWelcomeController`），并且构造时依据视图所在位置自动选择分栏方向——位于 Panel 的视图为水平分栏，其余为垂直分栏。

Sources: [paneview.ts](src/vs/base/browser/ui/splitview/paneview.ts#L111-L164), [viewPane.ts](src/vs/workbench/browser/parts/views/viewPane.ts#L312-L326), [viewPane.ts](src/vs/workbench/browser/parts/views/viewPane.ts#L409-L438)

`ViewPaneContainer` 是容器描述符的默认宿主实现：它持有 `viewContainerModel`，监听模型变化增删 `ViewPane`，并把所有窗格排布在一个 `PaneView`（分栏容器）中，支持视图折叠、拖拽重排与"单视图与容器合并"（`mergeViewWithContainerWhenSingleView`，此时容器标题栏直接展示唯一视图的动作）。`PaneComposite` 作为复合组件层，把 `create/setVisible/layout` 全部转发给其 `ViewPaneContainer`，并将标题动作聚合（容器动作 + 合并视图动作）向上呈递给部件的标题区——这是"容器标题栏其实由 CompositePart 渲染"这一容易误解的细节的实现处。

Sources: [viewPaneContainer.ts](src/vs/workbench/browser/parts/views/viewPaneContainer.ts#L291-L360), [panecomposite.ts](src/vs/workbench/browser/panecomposite.ts#L44-L108)

## 编辑器区域：网格中的自组织网格

`EditorPart` 是布局树中唯一"自带网格"的部件。它继承 `Part` 但内容区不是复合切换器，而是自己的 `SerializableGrid<IEditorGroupView>`（外加 `CenteredViewLayout` 支持居中布局模式）。也就是说，workbench 布局树在编辑器叶子处嵌套了第二棵网格树——编辑器分组的拆分、移动、最大化都在这棵子网格内消化，不会扰动外层部件布局。编辑器分组的生命周期、编辑器输入模型与标签页行为属于 editor 层专题，此处仅确认其在 UI 框架中的挂载点。

Sources: [editorPart.ts](src/vs/workbench/browser/parts/editor/editorPart.ts#L129-L200)

```mermaid
graph LR
    subgraph 外层["workbenchGrid（布局体系）"]
        ED["EditorPart 叶子"]
    end
    subgraph 内层["gridWidget（EditorPart 自持）"]
        G1["EditorGroupView 1"] --- G2["EditorGroupView 2"]
        G2 --- G3["EditorGroupView 3"]
    end
    ED --- 内层
```

Sources: [editorPart.ts](src/vs/workbench/browser/parts/editor/editorPart.ts#L188-L200)

## 自省与操作：IWorkbenchLayoutService 的 API 面

布局体系对功能代码暴露的统一入口是 `IWorkbenchLayoutService`（由 `Layout` 类实现、`Workbench` 单例提供）。其 API 可归为四类：**查询**（`isVisible(part)`、`getDimension`、`getSideBarPosition/getPanelPosition`、`isPanelMaximized`）、**操作**（`toggleSideBarVisibility/togglePanelVisibility/toggleMaximizedPanel`、`setPartHidden`、`setPanelPosition`）、**注册**（`registerPart`，部件创建时自注册进 parts 映射）与**事件**（`onDidChangePartVisibility`、`onDidLayoutContainer`、`onDidChangePanelPosition`、`onDidChangeZenMode` 等十余个 Emitter）。 contrib 功能绝大多数通过查询与事件接入布局，直接操作网格的只有布局命令（`workbench.action.togglePanel` 等）所在的 `layoutActions` 与布局自身。

Sources: [layout.ts](src/vs/workbench/browser/layout.ts#L188-L241), [layout.ts](src/vs/workbench/browser/layout.ts#L320-L323)

## 小结与阅读路径

本页确立的核心心智模型：**布局是一棵可序列化网格树，部件是树的叶子并自注册进布局服务，复合组件是三个浮动部件的内容切换器，视图是注册表供给、ViewPaneContainer 托管、ViewPane 呈现的最小功能单元**。掌握了这条链，任何 contrib 界面代码都能立即归位到框架的对应层次。建议按以下顺序继续深入：

- 理解部件为何能"注册即被发现"——参见 [依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce) 与 [功能贡献模型：workbench/contrib 与注册表扩展点](8-gong-neng-gong-xian-mo-xing-workbench-contrib-yu-zhu-ce-biao-kuo-zhan-dian)
- 深挖本页大量引用的 `Emitter/Disposable` 基础设施——参见 [base 层：基础工具库、Disposable 生命周期与事件模型](9-base-ceng-ji-chu-gong-ju-ku-disposable-sheng-ming-zhou-qi-yu-shi-jian-mo-xing)
- 进入编辑器子网格的内部——参见 [editor 层：Monaco 编辑器内核与独立发行版构建](11-editor-ceng-monaco-bian-ji-qi-nei-he-yu-du-li-fa-xing-ban-gou-jian)
- 了解 `SESSIONS_PART` 所在的独立工作台形态——参见 [sessions 层：Agent 会话窗口与移动端代码边界](13-sessions-ceng-agent-hui-hua-chuang-kou-yu-yi-dong-duan-dai-ma-bian-jie)
- 从分层视角回看 workbench 在整体架构中的位置——参见 [分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)