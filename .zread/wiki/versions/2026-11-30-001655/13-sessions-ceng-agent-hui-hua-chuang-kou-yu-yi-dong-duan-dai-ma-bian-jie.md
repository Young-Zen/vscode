`src/vs/sessions` 是 VS Code 源码树中最"年轻"的一层：它以 **Agents Window**（Agent 会话窗口）这一独立顶层窗口为产品形态，站在 `vs/workbench` 之上构建完整的会话管理 UI，同时通过**严格的单向依赖规则**和**独立的移动端打包边界**，把"桌面编辑器窗口"与"手机上的 Agent 会话窗口"彻底解耦。本页剖析该层的分层宪法、提供商隔离模型、provider 中立的会话领域契约，以及移动端从入口点、构建策略到运行时表现的三重代码边界。

## 第七层从何而来：单向依赖不变式

官方源码组织规范将 `src/vs/` 划分为七个有序层级：`base` → `platform` → `editor` → `workbench` → `code` → `server` → `sessions`，其中 `sessions` 被明确定义为"Agent Sessions 窗口，可导入 `workbench` 及以下所有层，但 `workbench` 永远不得导入 `sessions`"。这条不对称规则是整层存在的根基：Agents Window 可以复用整个 workbench 框架（部件、服务、DI 体系），而编辑器主窗口对它的存在完全无感知。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L10-L21)

仓库内的规范索引文档 `src/vs/sessions/README.md` 进一步固化了这一契约："vs/sessions 将 Agents Window 实现为位于 vs/workbench 之上的顶层……本目录同时包含实现与描述其边界的持久化设计规范"。该文件还规定了"结构性边界"：核心代码位于 `browser/` 与 `common/`，共享服务位于 `services/`，特性位于 `contrib/<feature>/`，提供商位于 `contrib/providers/<provider>/`，且所有贡献必须经由 `sessions.*.main.ts` 入口导入才会加载。

Sources: [README.md](src/vs/sessions/README.md#L8-L37)

```mermaid
flowchart TD
    subgraph entries["入口点层"]
        CM["sessions.common.main.ts"]
        CD["sessions.desktop.main.ts<br/>(Electron 桌面)"]
        CW["sessions.web.main.ts<br/>(Web 桌面)"]
        MB["agents.web.mobile.main.ts<br/>(手机 allow-list)"]
    end
    subgraph features["特性与提供商"]
        C["contrib/*<br/>chat · sessions · changes · terminal …"]
        P["contrib/providers/*<br/>agentHost · copilotChatSessions · remoteAgentHost"]
    end
    S["services/*<br/>共享 Sessions 服务"]
    CORE["sessions 核心<br/>browser/ · common/ · electron-browser/"]
    WB["vs/workbench<br/>(含 contrib/sessions 共享会话代码)"]
    LOWER["vs/editor · vs/platform · vs/base"]

    entries --> C
    entries --> P
    C --> S
    P --> C
    S --> CORE
    C --> CORE
    CORE --> WB
    WB --> LOWER
    WB -. "禁止导入" .-> entries
```

## 目录宪法：LAYERS.md 与入口点矩阵

`LAYERS.md` 是该层的导入规则权威文档，由 ESLint 的 `local/code-import-patterns` 规则机械执行。它把 `src/vs/sessions/` 内部再分为四个微层级：`sessions/~` 核心（可导入 services，禁止导入任何 contrib）、`sessions/services/*/~`（可导入兄弟服务，禁止 contrib）、`sessions/contrib/*/~`（可导入兄弟贡献，禁止 providers）、`sessions/contrib/providers/*/~`（最宽层级，可反向导入非提供商贡献与兄弟提供商）。这种"越上越宽"的倒置结构保证计算后端（providers）可以感知 UI，而 UI 永远不感知具体后端。

Sources: [LAYERS.md](src/vs/sessions/LAYERS.md#L32-L110)

入口点矩阵同样被 `eslint.config.js` 逐文件锁定。桌面入口 `sessions.desktop.main.ts` 被声明为 `electron-browser` 层，Web 入口为 `browser` 层；桌面引导脚本 `sessions.ts`（加载器）还有一条更严苛的独立规则——只允许导入 base/platform 与 `sessions.desktop.main.js`，使其成为纯粹的启动壳而不携带业务逻辑。

Sources: [eslint.config.js](eslint.config.js#L2103-L2145), [eslint.config.js](eslint.config.js#L1957-L1964)

| 入口文件 | 运行层 | 角色 | 关键约束 |
|---|---|---|---|
| `sessions.core.main.ts` / `sessions.common.main.ts` | browser | 全平台共享的核心与公共贡献 | 可导入全部 sessions 子层 |
| `sessions.desktop.main.ts` | electron-browser | 桌面 Agents Window | 额外导入 `sessions.common.main.js` |
| `sessions.web.main.ts` + `sessions.web.main.internal.ts` | browser | Web Agents Window（含嵌入器 `create` 导出） | 只能导入 `sessions.web.main.js` |
| `agents.web.mobile.main.ts` + `agents.web.mobile.main.internal.ts` | browser | 手机入口（白名单） | 禁止导入 `sessions.common.main.js` / `sessions.web.main.js` |

Sources: [eslint.config.js](eslint.config.js#L2146-L2228), [sessions.web.main.internal.ts](src/vs/sessions/sessions.web.main.internal.ts#L5-L25)

桌面进程侧的装配路径是：Electron 渲染进程引导脚本计算 `vs/sessions/sessions.desktop.main.js` 的 URL 并动态 `import()`，由此拉起整棵桌面贡献树——与主编辑器窗口加载 `workbench.desktop.main.js` 的机制完全同构。

Sources: [sessions.ts](src/vs/sessions/electron-browser/sessions.ts#L128-L140)

## 提供商隔离：单向墙与 workbench 中的共享锚点

该层最重要的一条结构性约束被 LAYERS.md 浓缩为一行：`contrib/* ──✕──▶ contrib/providers/*`。非提供商贡献禁止导入提供商实现；若提供商暴露了通用代码需要的符号，必须先下沉到 `vs/sessions/services/`、`vs/sessions/common/` 或共享 contrib 模块。反向则完全放行——providers 可以导入非提供商贡献与兄弟提供商。

Sources: [LAYERS.md](src/vs/sessions/LAYERS.md#L134-L143)

有意思的是，会话的"共享模型"并不住在 `vs/sessions` 里，而是反向锚定在 `vs/workbench` 的四个目录中：`services/sessions/`（provider 中立的模型与主机路由）、`browser/parts/sessions/`（Sessions 部件框架与网格组件）、`contrib/sessions/`（管理与提供商契约、UI）、`contrib/sessionChanges/`（Changes 编辑器）。这些模块遵循 workbench 自身的导入规则、永不反向导入 `vs/sessions`，也不在模块顶层注册任何东西——它们的注册全部由 `vs/sessions` 的入口完成。这样设计的目的写在规范里："共享会话代码住在 vs/workbench，是为了让其他 workbench 窗口也能承载它"。

Sources: [LAYERS.md](src/vs/sessions/LAYERS.md#L120-L132)

ESLint 配置用两条相邻的 target 把这一拓扑写成了可执行的断言：`vs/workbench/contrib/sessions/~` 的限制列表里没有 `vs/sessions`（注释明确写着"Agents window 构建在它们之上，反向绝不"）；而全仓库唯一允许从 `vs/workbench` 导入 `vs/sessions` 的例外，是测试专用的 `componentFixtures`（用于给 Agents 窗口 UI 截图的组件夹具）。此外还有一条"方向性"规则：`contrib/chat` 不得导入 `contrib/sessions`——Sessions 依赖 chat，而非相反。

Sources: [eslint.config.js](eslint.config.js#L1853-L1868), [eslint.config.js](eslint.config.js#L1752-L1775), [eslint.config.js](eslint.config.js#L2502-L2520)

提供商内部隔离还有一例provider 特化的封锁：`IAgentSessionsService` 与 Agent 会话模型是 Copilot 的 provider 内部实现，配置声明"只有 `copilotChatSessions` 提供商可以导入它，Agents 窗口的其余部分必须保持 provider 无关"，违规导入会直接得到错误信息并指向 `src/vs/sessions/SESSIONS.md`。

Sources: [eslint.config.js](eslint.config.js#L2468-L2494)

## 会话领域模型：provider 中立的三层服务栈

`SESSIONS.md` 定义了 Agents Window 的领域契约。服务栈自顶向下依次为：`ISessionsService`（视图服务，拥有主窗口网格、可见/活跃会话与前进后退导航）→ `ISessionsManagementService`（模型编排，聚合会话、解析工作区、把操作路由给所属提供商）→ `ISessionsProvidersService`（提供商注册表），注册表之下挂接三类 `ISessionsProvider`：Copilot Chat、Agent Host、Remote Agent Host。规范同时强调"共享服务与贡献不得依赖提供商内部实现；提供商可以消费共享契约"。

Sources: [SESSIONS.md](src/vs/sessions/SESSIONS.md#L11-L41)

```mermaid
flowchart LR
    UI["Sessions UI 与贡献"] --> A
    A["ISessionsService<br/>网格 · 可见性 · 导航"] --> B
    B["ISessionsManagementService<br/>模型编排 · 操作路由"] --> C
    C["ISessionsProvidersService<br/>提供商注册表"]
    C --> P1["ISessionsProvider<br/>Copilot Chat"]
    C --> P2["ISessionsProvider<br/>Agent Host"]
    C --> P3["ISessionsProvider<br/>Remote Agent Host"]
    M["领域模型 ISession / IChat<br/>vs/workbench/services/sessions/common/session.ts"] -. 被全部三层消费 .-> A
```

领域模型本身（`ISession` / `IChat`）以 provider 中立接口的形式定义在 `vs/workbench/services/sessions/common/session.ts`。会话拥有提供商所有的资源 URI、提供商标识与全局唯一 ID；可变状态（标题、工作区、变更、能力等）通过 `IObservable` 暴露；"能力"（capabilities）契约描述后端支持的操作，共享 UI 依据能力门控功能，而不是嗅探提供商 ID。

Sources: [SESSIONS.md](src/vs/sessions/SESSIONS.md#L63-L104), [LAYERS.md](src/vs/sessions/LAYERS.md#L124-L126)

在窗口与进程的接缝处，Agents Window 通过 `openAgentsWindow` 贡献暴露命令：命令处理器把打开请求连同来源（命令面板等）转交给原生宿主服务的 `openAgentsWindow`，由 Electron 主进程决定创建哪种窗口。桌面还提供标题栏提示等配套贡献。

Sources: [openAgentsWindowCommand.ts](src/vs/sessions/contrib/openAgentsWindow/electron-browser/openAgentsWindowCommand.ts#L14-L20)

## 移动端边界之一：入口点即产品

移动端的第一重边界不在运行时判断，而在**入口点组成**上。`agents.web.mobile.main.ts` 的头部注释宣称"这个 bundle 是一份 ALLOW-LIST（白名单）"：它加载与桌面共享的服务，然后只装配手机管理会话所需的贡献——会话列表、聊天、新会话编辑器、变更/diff 审阅、账号与远程主机连接；并明确禁止导入 `sessions.common.main.js` 或 `sessions.web.main.js`，"手机上缺什么特性，就显式添加它的贡献并给它一个手机表现"。

Sources: [agents.web.mobile.main.ts](src/vs/sessions/agents.web.mobile.main.ts#L7-L21)

白名单内部按依赖性质分成三个区域。其一是**共享核心**：仅导入 `sessions.core.main.js` 与 `sessions.core.web.main.js`；其二是**"无 UI 也必须注册"的服务**——注释直言这些是共享组件构造函数要求、但手机永远不显示对应 UI 的耦合点（如 Notebook 服务仅为让聊天编辑服务区分 notebook URI，Output 服务仅为让遥测贡献打开日志通道不报错），"每一条都是日后要用接缝切断的债务，列在这里让债务可见"；其三是**扩展宿主 API 表面强制的服务**：扩展宿主会实例化并断言所有 `MainThread*` 客户端存在，缺失任何一个服务就会连带摧毁扩展宿主以及 GitHub 认证与全部扩展型提供商，因此手机必须注册这些仅服务实现的空壳。

Sources: [agents.web.mobile.main.ts](src/vs/sessions/agents.web.mobile.main.ts#L23-L85)

装配顺序也经过精确设计：文件的最后一段区域注释着 "Must stay last"——服务集合对同一 id 保留最后一次注册，因此 `contrib/mobile/browser/mobile.contribution.js` 必须最后导入，用它注册的手机表现覆盖前面所有默认实现（仓库 picker、列表表现、聊天视图工厂、编辑表现等）。这种"后注册覆盖"机制让手机入口无需修改任何共享代码即可完成整体替换。

Sources: [agents.web.mobile.main.ts](src/vs/sessions/agents.web.mobile.main.ts#L321-L336)

内嵌器入口 `agents.web.mobile.main.internal.ts` 把白名单与移动 workbench 工厂缝合起来：它的 `create` 函数调用共享的 web 工厂，但传入 `createMobileSessionsWorkbench` 作为 workbench 构造器。本地验证走源码启动器 `scripts/code-sessions-web.js --mobile`，启动器据此选择 `agents.web.mobile.main.internal` 模块、注入 `viewport-fit=cover` 等移动 meta，并以 "Agents" 作为产品名。

Sources: [agents.web.mobile.main.internal.ts](src/vs/sessions/agents.web.mobile.main.internal.ts#L11-L34), [code-sessions-web.js](scripts/code-sessions-web.js#L80-L116)

## 移动端边界之二：构建期策略与体积预算

第二重边界在构建系统。`build/next/mobile.ts` 提供 `checkMobileBoundary`，命令行包装 `checkMobileBoundary.ts` 的语义是"当变更把未审查的贡献或被禁模块带进移动 web 包时直接失败，让作者在合并前而非产品构建中看到问题"；检查的是**传递性 bundle 输入**，而不只是入口的直接导入。

Sources: [checkMobileBoundary.ts](build/next/checkMobileBoundary.ts#L5-L20)

策略数据在 `mobilePolicy.json` 中，包含四类清单：`budgets`（gzip 体积预算）、`extensions`（允许打包的扩展：GitHub 认证加语言/主题基础）、`forbiddenModules`（禁入模块——包括桌面聊天贡献、固定画布、桌面版仓库 picker/列表表现/聊天视图工厂、worktree 建议服务、截图工具、完整 search 贡献等）、`contributions`（逐文件审查过的贡献白名单）。未知贡献或未打包依赖会独立于体积检查直接使构建失败。

Sources: [mobilePolicy.json](build/next/mobilePolicy.json#L10-L120)

| 预算项 | 上限（gzip 字节） | 含义 |
|---|---|---|
| `workbenchJavaScriptGzipBytes` | 6,400,000 | 主 JavaScript |
| `workbenchCssGzipBytes` | 275,000 | 样式表 |
| `initialGzipBytes` | 7,000,000 | 初始包（主 JS + CSS + 语言包） |
| `runtimeGzipBytes` | 16,500,000 | 运行时（含 worker，不含扩展） |
| `extensionsGzipBytes` | 800,000 | 扩展 |

规范特别强调：这些是"临时回归防护栏"，不是移动性能目标；放宽基线前必须先审查真实依赖增长，"不得仅为让构建通过而扩大贡献清单或删除体积检查"。

Sources: [MOBILE.md](build/next/MOBILE.md#L57-L67), [mobilePolicy.json](build/next/mobilePolicy.json#L2-L9)

产物形态同样被严格圈定：`pnpm run bundle-mobile` 输出到独立的 `out-mobile/`（含移动入口、独立本地化表、worker、GitHub 认证与选定语言/主题扩展、描述提交与资产哈希的 `mobile.json`），不混入普通编辑器、Agents、桌面或 server 产物。发布侧走既有产品流水线，用 `🎯 Mobile` 复选框选中独立可选的 `web-mobile` 平台作业——它被刻意设计为 best-effort：移动阶段失败不阻塞普通发布，但只有完全验证并归档的包才可发布，失败的 CDN 上传不会注册残缺构建。

Sources: [MOBILE.md](build/next/MOBILE.md#L1-L38), [MOBILE.md](build/next/MOBILE.md#L97-L113)

## 移动端边界之三：表现适配器与部件子类模式

第三重边界是运行时的**架构契约**。`src/vs/sessions/MOBILE.md` 开宗明义："手机布局让 Agents Window 适配窄屏、触控优先的视口，而不创建单独的会话、提供商或命令模型"，核心原则是"移动组件是共享 Sessions 服务之上的表现适配器——可以替换桌面部件、picker 或编辑器表现，但必须保持 provider 中立的会话身份、作用域上下文与命令语义"。规范还规定共享契约不得导入自己的默认实现或选择移动回退：具体替换与其样式属于选择它们的入口。

Sources: [MOBILE.md](src/vs/sessions/MOBILE.md#L5-L17)

这条契约在代码中的第一个落点是 `MobileWorkbench`：它由移动入口在启动时选择，"绝非通过测量窗口或嗅探 UA 在运行时决定"，并把视口类固定为 `phone`——这使得所有下游消费者（部件工厂、布局控制器、picker、`IsPhoneLayoutContext`）从首次布局起就达成一致，并关闭共享 workbench 的"桌面↔手机变形"逻辑。移动专属样式挂在 `.mobile-workbench` 类上，采用叠加而非覆盖桌面的 CSS 策略。

Sources: [mobileWorkbench.ts](src/vs/sessions/browser/mobile/mobileWorkbench.ts#L26-L52)

第二个落点是**部件子类模式**：`MobileSessionsPart` 继承 workbench 共享的 `SessionsPart`，在手机视口下清除卡片边距让会话区铺满网格，一旦视口跨出手机断点（如设备旋转）就委托回桌面实现。MOBILE.md 将其规则化为四条：复用共享服务与贡献契约、只改变组合/交互/表现、按当前视口门控移动行为而不重建部件、为命令与菜单保留作用域会话上下文；且"桌面专属行为必须在表现前门控，而不是实例化后用 CSS 隐藏"。

Sources: [mobileSessionsPart.ts](src/vs/sessions/browser/parts/mobile/mobileSessionsPart.ts#L12-L57), [MOBILE.md](src/vs/sessions/MOBILE.md#L71-L80)

第三个落点是布局与上下文键的职责切分。`IsPhoneLayoutContext` 定义在 workbench 层（`sessionsIsPhoneLayout`），是菜单、视图注册与表现选择的**声明式输入**而非模型真相；移动入口专用布局贡献 `sessions.mobile.layout.contribution.ts` 不做任何运行时平台或视口检查、无条件安装 `MobileLayoutController`——因为"手机表现由入口点声明"。`MobileLayoutController` 继承共享基类但刻意不覆盖辅助栏状态管理（规则 M2），避免窄视口上干扰性的自动展开。组合上，手机布局只有一个主表面：移动标题栏 → 活跃会话或自定义视图 → 移动导航与瞬态浮层，桌面侧栏不再作为常驻列存在。

Sources: [contextkeys.ts](src/vs/workbench/common/contextkeys.ts#L41), [sessions.mobile.layout.contribution.ts](src/vs/sessions/contrib/layout/browser/sessions.mobile.layout.contribution.ts#L14-L34), [mobileSessionLayoutController.ts](src/vs/sessions/contrib/layout/browser/mobileSessionLayoutController.ts#L5-L24), [MOBILE.md](src/vs/sessions/MOBILE.md#L49-L69)

| 维度 | 桌面/Web 入口 | 移动入口 |
|---|---|---|
| 贡献装配 | `sessions.common.main`（全量公共贡献） | 显式白名单逐项导入 |
| workbench 工厂 | 默认桌面工厂 | `createMobileSessionsWorkbench` |
| 视口判定 | 共享 workbench 可跨断点变形 | 启动期固定 `phone`，禁用变形 |
| 布局控制器 | `sessions.layout.contribution`（运行时二选一） | `sessions.mobile.layout.contribution`（无条件移动版） |
| 缺失特性 | 随公共贡献进入 bundle | 无控制器、无监听、无 UI |
| 构建产物 | 常规编辑器/Agents 输出 | 独立 `out-mobile/` + 策略门禁 + 体积预算 |

## 延伸阅读

理解 sessions 层的最好顺序是：先回到全仓七层架构的坐标系（[分层架构总览](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)），再对照运行环境目录约定理解 `browser`/`electron-browser` 入口声明（[目标运行环境划分](6-mu-biao-yun-xing-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding)）。若要深挖本文涉及的执行机制，[扩展宿主架构](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi)解释了移动入口为何必须注册全部 `MainThread*` 服务；[新一代构建](19-xin-dai-gou-jian-build-fast-rspack-vite-yu-yi-dong-duan-da-bao)覆盖 `bundle-mobile` 与传递性依赖检查的构建细节；[代码质量守护](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)则剖析执行 `LAYERS.md` 契约的 `code-import-patterns` 规则本体。