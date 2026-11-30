editor 层（`src/vs/editor`）是 VS Code 中最特殊的层次：它既是整个产品的**编辑内核**，又通过一套精心设计的构建管线被打包为独立的 `monaco-editor-core` npm 包对外发布。这意味着 editor 层的每一行代码都同时服务两个"宿主"——VS Code 工作台与任意浏览器环境中的第三方页面。本文从目录版图、内核执行模型、独立入口设计、声明文件生成、发行版构建管线与边界守护六个维度，剖析这一"一码两用"的架构实践。

## 一、目录版图：内核、渲染、贡献点与独立层

editor 层在仓库分层中位于 base、platform 之上，workbench 之下——它复用 base 的工具与 platform 的服务接口，但绝不感知 workbench 的存在。目录按职责划分为四个子空间：`common`（跨环境的内核逻辑）、`browser`（DOM 渲染与视图实现）、`contrib`（功能贡献点集合）、`standalone`（独立发行版专属的入口与服务装配）。

```mermaid
graph TB
    subgraph src/vs/editor
        A["common<br/>模型 · 光标 · 视图模型 · 语言服务契约"]
        B["browser<br/>视图渲染 · codeEditorWidget · controller"]
        C["contrib/*<br/>60+ 功能贡献点"]
        D["standalone<br/>独立发行版服务装配"]
        E["editor.all.ts<br/>贡献点清单"]
        F["editor.api.ts<br/>公开 API 面"]
        G["editor.main.ts<br/>独立版总入口"]
        H["editor.worker.start.ts<br/>Worker RPC 启动"]
    end
    E --> B
    E --> C
    G --> E
    G --> D
    G --> F
```

`common` 是内核的心脏：`model/pieceTreeTextBuffer` 实现基于 piece tree 的文本缓冲，`cursor/` 承载光标与编辑操作，`viewModel/` 负责折行与屏幕坐标投影，`viewLayout/` 计算行高与视口数据；`languages/` 与 `services/` 则定义语言特性注册与服务契约。`browser` 目录中的 `view.ts` 汇集了数十个 `viewParts/*` 渲染部件（行号、选区、小地图、概览标尺等），并支持 GPU 加速渲染路径（`viewLinesGpu`、`viewGpuContext`）。

Sources: [src/vs/editor 目录结构](src/vs/editor), [view.ts](src/vs/editor/browser/view.ts#L36-L80)

**分层约束**同样是目录版图的一部分：仓库通过自定义 ESLint 规则强制"其他层不得反向依赖编辑器的独立入口"——除 `vs/editor` 目录自身外，任何文件导入 `vs/editor/standalone`、`editor.api`、`editor.main` 或 `editor.worker.start` 都会被 `code-no-standalone-editor` 规则拒绝，这保证了独立编辑器入口只在发行版构建中被引用，而 VS Code 产品代码走 workbench 自己的编辑器装配路径。

Sources: [code-no-standalone-editor.ts](.eslint-plugin-local/code-no-standalone-editor.ts#L19-L57)

## 二、内核执行模型：TextModel → ViewModel → View

理解独立发行版为何可行，先要看清内核的数据流。编辑器内部维持一条单向的数据管线：**TextModel**（`common/model/textModel.ts`，底层是 piece tree 文本缓冲，负责文本存储、token 存储与撤销栈）→ **ViewModel**（`common/viewModel/viewModelImpl.ts`，将模型坐标投影为屏幕坐标，处理软换行、装饰与可见区域）→ **View**（`browser/view.ts`，将视口数据分发到各 `ViewPart` 完成 DOM/Canvas 绘制）。事件沿管线逆向传播：View 捕获输入经 `controller/` 转换为命令，命令修改 TextModel，模型事件再驱动 ViewModel 与 View 局部重绘。

```mermaid
graph LR
    Input["输入事件<br/>browser/controller"] --> Commands["命令执行<br/>common/commands · contrib"]
    Commands --> TM["TextModel<br/>piece tree 缓冲"]
    TM -->|onDidChangeContent| VM["ViewModel<br/>折行 · 坐标投影"]
    VM -->|viewEvents| View["View<br/>viewParts 渲染"]
    View --> DOM["DOM / GPU"]
```

这套结构的关键特征是：**内核逻辑几乎全部沉淀在 `common`**，对 DOM 的依赖被压缩到 `browser` 一侧。正因为这条清晰的分界线，独立发行版的 tree shaking 才能从 `editor.main` 出发，把整个内核连同必要的 platform 浏览器侧服务一起"抖"出来，而不拖入任何 workbench 代码。

Sources: [src/vs/editor/common 目录结构](src/vs/editor/common), [view.ts](src/vs/editor/browser/view.ts#L36-L80)

## 三、贡献点机制：contrib 目录与五档实例化策略

编辑器的功能（查找、折叠、建议、悬浮提示等）并不内嵌在 `CodeEditorWidget` 中，而是以**编辑器贡献点**（editor contribution）的形式组织在 `contrib/` 下的 60 余个目录里。每个贡献点实现 `IEditorContribution` 接口，通过 `registerEditorContribution` 注册到全局注册表，由编辑器实例化时按声明的时机创建。这一模型与 workbench 层的 `contrib` 注册表扩展点（见 [功能贡献模型](8-gong-neng-gong-xian-mo-xing-workbench-contrib-yu-zhu-ce-biao-kuo-zhan-dian)）同构，是仓库"注册表模式"在编辑器内的投影。

`EditorContributionInstantiation` 枚举定义了五档创建时机，这是编辑器启动性能调控的核心杠杆：

| 实例化策略 | 创建时机 | 典型用途 |
|---|---|---|
| `Eager` | 编辑器构造时立即创建 | 需要参与视图状态保存/恢复的贡献点 |
| `AfterFirstRender` | 挂载模型后首次渲染起最多 50ms 内 | 一般功能性 UI |
| `BeforeFirstInteraction` | 首次用户交互事件前 | 需要即时响应输入的功能 |
| `Eventually` | 有空闲时间时，最迟创建后 5 秒 | 重型低频功能 |
| `Lazy` | 仅当 `getContribution` 显式请求时 | 极少用到的功能 |

Sources: [editorExtensions.ts](src/vs/editor/browser/editorExtensions.ts#L31-L72)

除贡献点外，还有一类更轻量的**编辑器特性**（editor feature）：`registerEditorFeature` 登记的类会在首个编辑器创建时被 `StandaloneServices.initialize` 统一实例化一次，并在系统关闭时释放，适合仅需挂接服务的全局功能。贡献点清单本身由 `editor.all.ts` 以纯副作用 import 的方式声明——这份清单正是独立发行版"全功能内核"的物料单。

Sources: [editorFeatures.ts](src/vs/editor/common/editorFeatures.ts#L16-L30), [editor.all.ts](src/vs/editor/editor.all.ts#L6-L75)

## 四、独立发行版的四个入口：api / all / main / worker

editor 层根目录下的四个入口文件构成独立发行版的完整组装面，各自职责正交：

| 入口文件 | 职责 | 被谁消费 |
|---|---|---|
| `editor.api.ts` | 定义公开 API 面：导出 `editor`、`languages` 命名空间与 `Position`、`Range` 等枚举类 | `editor.main` 转出口；`monaco.d.ts` 的类型基准 |
| `editor.all.ts` | 逐行 import 全部内核贡献点（副作用注册） | `editor.main` |
| `editor.main.ts` | 独立版总入口：all + standalone 组件 + 转出 api | 发行版 `module` 字段指向的文件 |
| `editor.worker.start.ts` | Worker 侧 RPC 启动器，供 `monaco-editor` 语言 worker 复用 | 语言 worker 入口 |

`editor.api.ts` 在模块加载期做三件关键事：改写若干编辑器默认值使其适配独立场景（如关闭 glyph margin、`wrappingIndent` 置 None）；注册一个"选第一个可用格式化器"的冲突选择器（弥补独立版无格式化编排服务）；组装并导出 API 对象，随后依据 `MonacoEnvironment.globalAPI` 或 AMD 环境判断是否把 `monaco` 挂到全局。

Sources: [editor.api.ts](src/vs/editor/editor.api.ts#L13-L55), [editor.main.ts](src/vs/editor/editor.main.ts#L6-L17)

`editor.main.ts` 的组合关系体现了"**内核 + 装配**"的分层思想：

```mermaid
graph TD
    MAIN["editor.main.ts"] --> ALL["editor.all.ts<br/>内核贡献点副作用导入"]
    MAIN --> STANDALONE["standalone/browser/*<br/>quickAccess · inspectTokens<br/>toggleHighContrast 等"]
    MAIN --> API["export * from editor.api.js"]
    API --> GLOBAL["检测 AMD / globalAPI<br/>挂载 window.monaco"]
```

Sources: [editor.main.ts](src/vs/editor/editor.main.ts#L6-L17), [editor.api.ts](src/vs/editor/editor.api.ts#L51-L73)

Worker 侧则由 `editor.worker.start.ts` 提供 `start()` 函数：它接入 base 层的 worker RPC 引导，为调用方传入的 client 工厂构造含 `host` 代理与 `getMirrorModels` 的上下文。`monaco-editor` 生态中的各类语言 worker（CSS、TS、JSON 等）正是通过这个入口挂接编辑器的镜像模型服务。

Sources: [editor.worker.start.ts](src/vs/editor/editor.worker.start.ts#L13-L49)

## 五、standalone 子层：在无 workbench 的世界里重建服务集

独立编辑器离开 workbench 后，意味着失去配置服务、撤销服务、主题服务、通知服务等数十个 platform 单例。`standalone/browser/standaloneServices.ts` 的解法是**在编辑器层内自建一套默认服务集**：文件顶部集中 import 各平台服务的浏览器/通用实现（无遥测、无文件系统的轻量版本），`StandaloneServices` 命名空间在模块加载时即从 `getSingletonServiceDescriptors()` 收集全部已注册单例构建 `ServiceCollection`，并预热一个 `InstantiationService`。

`StandaloneServices.get()` 支持在未初始化时隐式触发 `initialize({})`；`initialize(overrides)` 则允许调用方传入 `IEditorOverrideServices`，按服务名覆盖默认描述符——这正是 VS Code 内核可以**反向作为宿主**给独立编辑器注入服务的机制：workbench 用 override 替换默认实现，独立场景则全用 standalone 默认值。`initialize` 末尾还会实例化所有 `registerEditorFeature` 登记的特性。`standaloneEditor.ts` 的 `create()`/`createDiffEditor()` 均以 `StandaloneServices.initialize(override)` 开场，再经依赖注入创建 `StandaloneEditor` 实例。

Sources: [standaloneServices.ts](src/vs/editor/standalone/browser/standaloneServices.ts#L1184-L1240), [standaloneEditor.ts](src/vs/editor/standalone/browser/standaloneEditor.ts#L44-L48)

standalone 子层还携带独立场景的功能补全：基于 Monarch 词法（`standalone/common/monarch/`）的 tokenization 支持、独立主题服务、quick input、以及 `standaloneStrings.ts` 这类绕开 `vs/nls` 的独立字符串管理——后者的存在本身就被一条 Lint 规则强制执行（见第八节）。

Sources: [src/vs/editor/standalone 目录结构](src/vs/editor/standalone)

## 六、monaco.d.ts：配方式的声明生成

独立发行版的类型契约 `src/vs/monaco.d.ts`（约 8854 行）并非手写，而是由 **`build/monaco/monaco.d.ts.recipe`** 这份"配方"驱动生成。配方使用两类指令：`#include(模块): 类型A, 类型B` 只抽取指定顶层声明；`#includeAll(模块;重命名规则):` 则导入模块全部顶层声明（可排除指定类型），分号后的 `X=>Y` 片段执行命名空间级重命名以避免冲突。所有声明被逐个按 TypeScript 语言服务"按摩"——剥离 `@internal` 标记的成员、`const enum` 降级为普通 `enum`（独立版 ESM 不支持跨文件 const enum 内联）、统一 `URI`→`Uri`、`Event<`→`IEvent<` 等替换。

```mermaid
graph LR
    R["monaco.d.ts.recipe<br/>#include / #includeAll 指令"] --> G["generateDeclarationFile<br/>声明抽取 · 重命名 · @internal 剥离"]
    SRC["源码 .ts"] -->|"DeclarationResolver<br/>emit 声明 + mtime 缓存"| G
    G --> D1["src/vs/monaco.d.ts<br/>公开类型契约"]
    G --> D2["usageContent<br/>API 使用面 → tree-shaking 根"]
    G --> D3["standaloneEnums.ts<br/>生成的独立枚举"]
```

Sources: [monaco.d.ts.recipe](build/monaco/monaco.d.ts.recipe#L11-L58), [monaco-api.ts](build/lib/monaco-api.ts#L145-L207)

配方机制有一个精妙的双产物设计：抽取声明时同步生成一份 **usageContent**——对每个公开类型的每个公开成员生成一条"使用语句"（如 `a = m.editor.EditorOption.fontSize;`）。这份代码稍后作为 tree shaking 的内联入口点（inline entry points），确保"出现在公开 API 中"的类、枚举与成员必然被摇进发行版——类型契约与运行时代码由此获得一致的存活判定。

Sources: [monaco-api.ts](build/lib/monaco-api.ts#L400-L433), [monaco.d.ts.recipe](build/monaco/monaco.d.ts.recipe#L46-L101)

生成的声明写入 `src/vs/monaco.d.ts`，枚举写入生成文件 `src/vs/editor/common/standalone/standaloneEnums.ts`（编辑器运行时代码引用的 `EditorOption`、`KeyCode` 等独立枚举即来源于此）。配方末尾的 `//dtsv=3` 标记声明格式版本，与生成器内置版本不匹配时强制失败，防止旧 watch 进程用过期规则覆盖产物。`gulp monacodts` 执行生成，`monacodts-check` 在 CI 中比对现有文件，不一致即报错并提示重新生成提交。

Sources: [gulpfile.editor.ts](build/gulpfile.editor.ts#L232-L246), [standaloneEnums.ts](src/vs/editor/common/standalone/standaloneEnums.ts#L5-L10), [monaco-api.ts](build/lib/monaco-api.ts#L617-L697)

## 七、#if MONACO：源码级条件编译

内核代码偶尔需要在"VS Code 场景"与"Monaco 场景"间切换实现（例如独立版使用 `@vscode/diff` 包的 diff 计算器，VS Code 则使用内置实现）。仓库不引入构建期字符串替换宏，而是设计了 **`// #if MONACO` 注释翻转**协议：源码中 Monaco 分支保持注释状态（VS Code 正常编译、Lint、运行另一分支），`extract-editor-src` 阶段的 `applyMonacoConditionals` 把 Monaco 分支取消注释、同时注释掉 VS Code 分支。由于逐行翻转且行数严格保持不变，sourcemap 行号与仓库源码始终对齐。

```mermaid
graph TD
    SRC["源文件<br/>// #if MONACO<br/>// import { ... } from '@vscode/diff/core'<br/>// #else<br/>import { ... } from 'amdX.js'<br/>// #endif"]
    SRC -->|"VS Code 编译/Lint"| B1["走 #else 分支<br/>Monaco 分支保持注释"]
    SRC -->|"extract-editor-src<br/>applyMonacoConditionals"| B2["翻转注释<br/>启用 Monaco 分支"]
```

Sources: [monacoConditionals.ts](build/lib/monacoConditionals.ts#L9-L30), [monacoConditionals.ts](build/lib/monacoConditionals.ts#L36-L77)

规则解析器实现了完整的嵌套/缺失检测（`#if MONACO` 不可嵌套、`#else`/`#endif` 必须配对、Monaco 分支每一行非空代码必须以 `//` 注释），违规即抛出带文件名与行号的错误，保证该协议不会被静默破坏。`final-editor-resources` 阶段注入的 `@vscode/diff` 依赖也由此而来——它是 Monaco 分支代码的运行时前提。

Sources: [monacoConditionals.ts](build/lib/monacoConditionals.ts#L36-L77), [gulpfile.editor.ts](build/gulpfile.editor.ts#L180-L185)

## 八、editor-distro：四阶段发行版构建管线

`gulp editor-distro` 是独立发行版的总任务，以严格的串行序列执行三个子任务（前置双 rimraf 清场）：**extract-editor-src → compile-editor-esm → final-editor-resources**。

```mermaid
graph LR
    A["src/ 全仓源码<br/>+ tsconfig.monaco.json"] -->|"extract-editor-src<br/>tree shaking (Level 2)"| B["out-editor-src<br/>裁剪后的源码"]
    B -->|"compile-editor-esm<br/>tsc 编译 + nls 处理"| C["out-monaco-editor-core/esm<br/>ESM 产物"]
    D["src/vs/monaco.d.ts"] -->|"toExternalDTS 转换"| C
    E["build/monaco/*<br/>package.json · LICENSE · README"] -->|"final-editor-resources"| F["out-monaco-editor-core<br/>可发布 npm 包"]
```

Sources: [gulpfile.editor.ts](build/gulpfile.editor.ts#L220-L230)

**第一阶段 extract-editor-src** 是管线的灵魂。它先执行 `monacoapi.execute()` 拿到 usageContent，连同手工维护的 `monaco.usage.recipe` 一起作为内联入口，与三个真实入口（`editor.main.ts`、`editor.worker.start.ts`、`editorWebWorkerMain.ts`）合并后交给自研 tree shaker（`build/lib/treeshaking.ts`）。抖动等级设为 **Level 2（ClassMembers）**——不仅按文件、按文件内成员过滤，还会深入到类成员级别：只有被入口可达链引用的类成员才保留，这解释了为何 monaco-editor-core 能把 VS Code 数千文件的内核压缩为紧凑的发行包。阶段内还同步完成三件事：`#if MONACO` 注释翻转、CSS 依赖的搬运与 base64 内联重写、以及把裁剪后源码对应的 `tsconfig.json` 一并写出供第二阶段使用。

Sources: [gulpfile.editor.ts](build/gulpfile.editor.ts#L40-L73), [standalone.ts](build/lib/standalone.ts#L30-L57), [treeshaking.ts](build/lib/treeshaking.ts#L12-L16)

**第二阶段 compile-editor-esm** 用与主构建相同的编译管道把 `out-editor-src` 编译为 `out-monaco-editor-core/esm`，期间 `i18n.processNlsFiles` 依据全部默认与扩展语言生成各语言的 nls 元数据（机制详见 [国际化与本地化](26-guo-ji-hua-yu-ben-di-hua-nls-ji-zhi-yu-yu-yan-bao-ti-xi)），并过滤掉内联入口残留。**第三阶段 final-editor-resources** 完成包面组装：`toExternalDTS` 把 `monaco.d.ts` 中 `declare namespace monaco` 的内部式声明改写为 `export namespace` 的模块式声明（`MonacoEnvironment` 换为 `declare global`），产物落为 `esm/vs/editor/editor.api.d.ts`——正是 `build/monaco/package.json` 中 `typings` 字段指向的文件；`module` 字段指向 `esm/vs/editor/editor.main.js`。该阶段还从两份 `cgmanifest.json` 读取版本号，向包的 `dependencies` 注入 `marked`、`dompurify` 与 `@vscode/diff`，并生成含 HEAD SHA 的 `version.txt` 与 README。

Sources: [gulpfile.editor.ts](build/gulpfile.editor.ts#L75-L94), [gulpfile.editor.ts](build/gulpfile.editor.ts#L96-L133), [gulpfile.editor.ts](build/gulpfile.editor.ts#L135-L211), [package.json](build/monaco/package.json#L1-L18)

发布流程在 `build/monaco/README.md` 中只有四步：watch 进程自动维护 `monaco.d.ts`、提升 `build/monaco/package.json` 版本、提交推送后运行 `gulp editor-distro`、进入 `out-monaco-editor-core` 执行 `npm publish`。需要强调的是，这个包定位为**积木而非成品**——README-npm.md 明确指出绝大多数消费者应使用在其上叠加语言支持的 `monaco-editor` 包，`monaco-editor-core` 面向的是独立发行编辑器语言的特殊场景。

Sources: [README.md](build/monaco/README.md#L1-L21), [README-npm.md](build/monaco/README-npm.md#L1-L15)

## 九、边界守护：三道防线的验证体系

"一码两用"的正确性由三道相互独立的防线守护。第一道是**类型防线**：`src/tsconfig.monaco.json` 圈定独立编辑器的合法编译面——`vs/editor/*`、`vs/base/common|browser/*` 与 `vs/platform/*/common|browser/*`，并显式排除 telemetry、terminal 等 electron 侧平台模块；`pnpm run monaco-compile-check` 以此配置做 `--noEmit` 全量检查，任何独立发行版场景下无法编译的代码立即暴露。同时 `gulp compile` 主任务将 `monacoTypecheckTask` 与常规编译并行执行，使 monaco 编译面在开发期持续受检。

Sources: [tsconfig.monaco.json](src/tsconfig.monaco.json#L9-L34), [package.json](package.json#L80), [gulpfile.ts](build/gulpfile.ts#L12-L49)

第二道是 **Lint 防线**，两条自定义规则共同锁定独立层边界：`code-no-nls-in-standalone-editor` 禁止 standalone 目录及四个入口文件导入 `vs/nls`（独立版没有本地化服务，字符串必须走 `standaloneStrings.ts`），避免发行包拖入 nls 运行时；`code-no-standalone-editor` 则禁止 `vs/editor` 之外的任何代码导入独立入口，防止产品代码与发行版入口产生纠缠。

Sources: [code-no-nls-in-standalone-editor.ts](.eslint-plugin-local/code-no-nls-in-standalone-editor.ts#L15-L43), [code-no-standalone-editor.ts](.eslint-plugin-local/code-no-standalone-editor.ts#L19-L57)

第三道是**运行时防线**：`test/monaco/` 目录对发行产物做端到端冒烟——`pnpm run bundle` 用 webpack 将 `out-monaco-editor-core` 打包（`warnings-to-errors` 插件把任何打包警告升级为错误），随后 Playwright 在 Chromium/Firefox/WebKit 三引擎中加载 `core.html` 并收集页面错误，`esm-check` 另行验证 ESM 消费形态。这套验证保证了每次发布前，发行包在真实浏览器环境中可加载、可创建编辑器、无运行时异常。

Sources: [webpack.config.js](test/monaco/webpack.config.js#L1-L63), [monaco.test.ts](test/monaco/monaco.test.ts#L1-L35), [README.md](test/monaco/README.md#L1-L14)

## 十、小结与延伸阅读

editor 层的架构可以浓缩为一句话：**内核与装配分离，类型与代码同步，产品与发行同源**。`common/browser` 的严格分界让内核可独立存活；`standalone` 子层以默认服务集重建运行环境；配方驱动的 `monaco.d.ts` 让类型契约与 tree shaking 共用同一份存活判定；`#if MONACO` 条件编译以行数不变的注释翻转维持双场景共存；而三道验证防线确保这一切在每次提交与每次发布中都得到机械性确认。

建议按以下路径继续深入：

- 纵观 editor 层在整体分层中的位置：[分层架构总览](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)
- 理解 editor 层复用的基础设施：[base 层：基础工具库、Disposable 生命周期与事件模型](9-base-ceng-ji-chu-gong-ju-ku-disposable-sheng-ming-zhou-qi-yu-shi-jian-mo-xing) 与 [依赖注入体系](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce)
- 深挖本页涉及的构建工具：[构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng) 与 [代码质量守护：自定义 ESLint 规则与分层依赖检查器](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)
- 了解独立版跳过的上层能力：[workbench UI 框架](12-workbench-ui-kuang-jia-bu-ju-ti-xi-bu-jian-yu-shi-tu-zu-jian) 与 [国际化与本地化](26-guo-ji-hua-yu-ben-di-hua-nls-ji-zhi-yu-yu-yan-bao-ti-xi)