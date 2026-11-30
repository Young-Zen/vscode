在 [构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng) 所描述的传统 gulp-tsb 管线之外，仓库正在经历一次以 esbuild 为核心的构建体系迁移。本章聚焦三个新增维度：`build/next` 目录下的 `build-fast` 增量开发构建与 `transpile`/`bundle` 双阶段命令、`build/rspack` 与 `build/vite` 两套面向开发体验与组件实验的工具链，以及 `bundle-mobile` 产出的隔离移动端 Web 包。三者共享同一组入口定义与打包选项，构成一条从日常开发到产品发布、再到移动端分发的完整构建光谱。

## build/next 全景：命令入口与双阶段管线

`build/next/index.ts` 是新一代构建的编排中枢。它作为可执行脚本直接运行，暴露四个命令：`build-fast`（增量开发构建）、`transpile`（TS→JS 单文件转译）、`bundle`（入口打包）与 `bundle-mobile`（移动端包），并通过 `--minify`、`--nls`、`--mangle-privates`、`--target`、`--source-map-base-url` 等选项控制行为。这套 CLI 帮助文本本身就是理解构建矩阵的最准确索引。

```mermaid
flowchart LR
    subgraph 开发回路
        A[build-fast<br/>Git 增量] --> B[out/（转译 JS）]
        T[transpile --watch<br/>监视模式] --> B
    end
    subgraph 生产回路
        C[bundle --minify --nls<br/>--target desktop/server/<br/>server-web/web] --> D[out-vscode*/]
        M[bundle-mobile<br/>固定参数] --> E[out-mobile/]
    end
    B -.同源入口定义.-> C
    C --> P[gulp 打包任务<br/>vscode-*/vscode-reh-*]
    E --> CI[Azure Pipelines Mobile 作业]
```

`bundle` 命令对移动端目标有硬性约束：必须同时开启压缩与 NLS、不允许外部 source map URL，否则直接抛错并提示使用 `pnpm run bundle-mobile`；而 `bundle-mobile` 主命令本身则使用固定的构建设置与输出目录，不接受任何命令行选项，以此保证移动包的产出形态唯一且可审计。这种“一个编排器、多种构建形态”的设计，让 gulp 打包任务（详见 [CI/CD 与发布流水线](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)）与本地开发脚本可以复用同一份入口清单，而不必在打包 gulpfile 中重复维护入口列表。

Sources: [index.ts](build/next/index.ts#L888-L926), [index.ts](build/next/index.ts#L36-L69), [index.ts](build/next/index.ts#L476-L491), [index.ts](build/next/index.ts#L929-L939)

## transpile：单文件高速转译与监视开发

`transpile` 命令的定位是“尽可能快地把 `src/` 下的 TypeScript 变成可运行的 ESM JavaScript”。实现上它不走 esbuild 的打包通道，而是对每个文件调用 `esbuild.transform()`：目标为 `es2024`、格式为 ESM、内联 source map 且不嵌入源内容，同时通过 `tsconfigRaw` 固定 `experimentalDecorators: true` 与 `useDefineForClassFields: false`（与仓库的遗留装饰器语义保持一致）。文件级并发由自研的 `mapWithConcurrency` 控制，上限 256——注释明确指出这是为了保持在 Windows CRT 8192 文件句柄限制之下。

开发路径的资源复制策略刻意与生产路径不同：`transpile` 与监视模式使用 `copyAllNonTsFiles()` 全量复制所有非 TS 文件，对齐旧 gulp 构建 `gulp.src('src/**')` 的完备性语义；生产打包则使用 `resources.ts` 中精选的按目标资源清单。仓库的工程笔记将这一差异总结为一条明确的设计教训：“开发构建应复制一切（完备性优先），生产构建应有所取舍（体积优先），不要混合两种策略”。

监视模式（`transpile --watch`，即 `pnpm run watch-client-transpile`）复用 gulp 的 watch 流监听 `src/**`，对变更文件做 200ms 去抖后增量转译或复制，并顺带产出 `agentHostCrypto` 独立包。与之配套的 `applyIncrementalClientChanges()` 是 `build-fast` 增量通道的底层：给定一组变更路径，它将 `.ts` 映射为输出 `.js`、将非 TS 资源映射为复制目标，对已删除的源清理输出，并在目标位置意外变成目录时递归移除——这些细节保证了增量结果与全量转译逐文件等价。

Sources: [transpile.ts](build/next/transpile.ts#L12-L38), [transpile.ts](build/next/transpile.ts#L40-L51), [transpile.ts](build/next/transpile.ts#L53-L81), [transpile.ts](build/next/transpile.ts#L83-L142), [index.ts](build/next/index.ts#L451-L470), [index.ts](build/next/index.ts#L782-L881), [buildNext.instructions.md](.github/instructions/buildNext.instructions.md#L120-L134)

## bundle：多目标生产打包管线

`bundle` 命令直接从 TypeScript 源码打包（不经过 `out/` 的中间转译产物），共享选项由 `getBundleOptions()` 定义：ESM 格式、`es2024` 目标、`packages: 'external'`（node_modules 保持外部引用）、链接式 source map 并嵌入 `sourcesContent`、开启 tree shaking，且版权 banner 仅含许可文本——注释特别说明 esbuild 会为每个输入“发射并作用域化”所需的运行时 helper，因此不能把可执行代码放进 banner（无法被摇树、压缩或重命名）。

构建目标通过 `BuildTarget` 类型枚举：`desktop`、`server`、`server-web`、`web`、`mobile`。`getEntryPointsForTarget()` 为每个目标组合出精确的入口集——desktop 聚合 worker、桌面 workbench（含 `vs/sessions/sessions.desktop.main`）与 code 进程入口；server 仅含 REH 所需的扩展宿主、watcher、ptyHost 等；server-web 额外打包浏览器外壳 `vs/code/browser/workbench/workbench`；web 则输出 `vs/workbench/workbench.web.main.internal` 与 sessions web 入口；mobile 以 `vs/sessions/agents.web.mobile.main.internal` 为核心。配套的 `getCssBundleEntryPointsForTarget()` 声明哪些入口需要将 CSS 一并打进包（如 desktop 四个 workbench 主入口），server 目标则为空集（无 UI）。工程笔记中还记录了一条重要教训：桌面目标的键盘布局贡献点是打包依赖而非独立入口，只有 server-web 与 web 才将其列为单独 entry point。

```mermaid
flowchart TD
    S[TS 源码] --> N[nls-plugin onLoad<br/>占位符替换 + 内联源映射]
    N --> F[fileContentMapperPlugin<br/>注入 product 配置与内置扩展]
    F --> E[esbuild.build<br/>按目标入口打包]
    E --> P1[mangle-privates<br/>#private → 常规属性<br/>扩展宿主除外]
    P1 --> P2[postProcessNLS<br/>替换占位符为索引]
    P2 --> SM[rewriteSourceMappingURL<br/>本地或 CDN URL]
    SM --> ADJ[adjustSourceMap<br/>链式修正 .map]
    ADJ --> SVG[optimizeSvgFiles<br/>--minify 时]
    SVG --> OUT[out-vscode*/]
```

两个运行期占位符的注入机制值得特别关注：esbuild 会在打包时剥离注释，因此 `/*BUILD->INSERT_PRODUCT_CONFIGURATION*/` 与 `/*BUILD->INSERT_BUILTIN_EXTENSIONS*/` 必须通过 `onLoad` 插件在源码进入 esbuild **之前**替换。工程笔记记录了由此引发的真实事故链路：占位符被剥离 → 浏览器端 product 配置为空 → `SignService.vsda()` 缺少 `serverLicense` 密钥 → 签名校验失败 → 服务器以 "Unauthorized client refused" 拒绝连接。此外，打包后处理采用“先 mangle、后 NLS、最后重写 sourceMappingURL”的固定顺序，所有文本编辑都会通过 `adjustSourceMap()` 链式回写 source map；`.map` 文件被刻意延迟到所有 `.js` 处理完毕后再写，因为 esbuild 可能将同一 bundle 的代码与映射分散在不同构建结果中。

最后一道质量闸门是 `assertOneByteStartupBundle()`：压缩后的桌面 workbench 启动包中若出现任何解码值高于 U+00FF 的字符（哪怕藏在注释或未用正则里），Blink 会扩宽并重新哈希启动脚本，构建随即失败，并借助 source map 反查到原始 TypeScript 的精确行列，提示开发者改用 `\uXXXX` 转义。工程笔记同时诚实地记录了已知边界：NLS/源映射的组合修复在小规模单元测试中全部通过，但完整 `gulp vscode-min` 生产构建中的跨文件映射仍存在待查证的精度问题。

Sources: [bundle.ts](build/next/bundle.ts#L20-L46), [bundle.ts](build/next/bundle.ts#L48-L63), [esbuild.ts](build/lib/esbuild.ts#L10-L25), [index.ts](build/next/index.ts#L75-L134), [index.ts](build/next/index.ts#L148-L214), [index.ts](build/next/index.ts#L381-L445), [index.ts](build/next/index.ts#L518-L576), [index.ts](build/next/index.ts#L616-L698), [index.ts](build/next/index.ts#L763-L776), [buildNext.instructions.md](.github/instructions/buildNext.instructions.md#L155-L185), [buildNext.instructions.md](.github/instructions/buildNext.instructions.md#L325-L398)

## build-fast：Git 快照驱动的增量开发构建

`pnpm run build-fast` 是“无监视器的增量构建”：每次调用读取 `.build/build-fast/state.json` 中上次成功构建的输入快照，对比出真正变化的文件，然后只重建受影响的通道。其增量检测是两层的：先做 Git 范围 delta（`HEAD` 与上次快照提交之间的 `diff --name-only`，加上 `ls-files --others` 的未跟踪文件），再对当前脏文件计算 SHA-256 内容指纹——这样既覆盖了提交间的变更，也精确捕捉了工作区中未被提交的修改。构建范围被限定为 `src`、`extensions`、`.vscode/extensions`、`build`、`gulpfile.mjs`、`package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml` 与 `.nvmrc`。

```mermaid
flowchart TD
    A[启动 runBuildFast] --> L[acquireLock<br/>.build/build-fast/lock<br/>PID 检测 + 30s 陈旧判定]
    L --> S[collectSnapshot<br/>HEAD + 脏文件 SHA-256]
    S --> R{读取 state.json}
    R -->|缺失/损坏/schema 不符| F[全量构建所选通道]
    R -->|环境指纹变化<br/>node/esbuild 版本等| F
    R -->|存在 --force| F
    R -->|有效状态| P{createBuildPlan<br/>按通道判定}
    P -->|全局输入变更<br/>build/ 或 lockfile| F
    P -->|client 仅 src/ 变更| I[增量: applyIncrementalClientChanges]
    P -->|extensions/copilot 变更| FE[全量: gulp transpile-extensions<br/>/ copilot compile]
    P -->|无变更| X[直接退出]
    I & FE & F --> V[验证输出存在<br/>out/main.js 等]
    V --> W[写回 state.json<br/>构建中输入再变则保留旧快照]
```

构建被划分为三条**通道**：`client`（`src/`）、`extensions`（`extensions/` 中排除 copilot 的部分与 `.vscode/extensions`）、`copilot`（`extensions/copilot/`）。`createBuildPlan()` 为每条通道输出 `skip`/`incremental`/`full` 三种模式：任何全局输入（`build/` 目录、lockfile 等）变更会触发全量重建；client 通道在仅 `src/` 变更时走文件级增量；扩展与 Copilot 通道一旦输入变化则整体重跑（复用 gulp 的 `transpile-extensions` 任务与 Copilot 扩展自带的 esbuild `compile` 脚本）。前置任务也按需裁剪：全量构建总是执行 `copy-codicons`、`compile-api-proposal-names`、`compile-extension-point-names`，增量构建则仅在 `src/vscode-dts/` 或扩展点清单变化时执行对应任务，并把生成物的指纹合并进快照。

状态管理遵循“先失效、后发布”的事务式纪律：只要有构建工作，state.json 先被删除；所有选中通道成功后才原子写回（临时文件 + rename）。若构建期间输入再次变化，会保留构建前快照，让“迟到的变更”在下次运行时被重建。并发保护通过独占锁文件实现——新进程以 `wx` 标志创建锁并写入 PID，已存在的锁会检查持有进程是否存活，死亡超过 30 秒的锁被判定为陈旧，否则报错退出。环境指纹（recipe 版本、平台、架构、Node 与 esbuild 版本、Copilot 扩展的 esbuild 版本）任一变化都会使增量状态失效。最后，输出存在性校验（`out/main.js`、configuration-editing 产物、Copilot 的 `dist/extension.js`）构成了“构建成功”的可验证定义。工程笔记特别强调：快速通道不做类型检查，显式的编译/类型检查与 CI 工作流仍然不可或缺。

Sources: [build-fast.ts](build/next/build-fast.ts#L25-L31), [build-fast.ts](build/next/build-fast.ts#L64-L131), [build-fast.ts](build/next/build-fast.ts#L136-L156), [build-fast.ts](build/next/build-fast.ts#L224-L266), [build-fast.ts](build/next/build-fast.ts#L268-L322), [build-fast.ts](build/next/build-fast.ts#L365-L396), [build-fast.ts](build/next/build-fast.ts#L410-L425), [build-fast.ts](build/next/build-fast.ts#L465-L503), [build-fast.ts](build/next/build-fast.ts#L578-L583), [buildNext.instructions.md](.github/instructions/buildNext.instructions.md#L37-L52)

## 与 gulp 管线的集成：同一内核，两套驱动

新一代构建并非孤岛。`build/lib/esbuild.ts` 暴露的 `runEsbuildTranspile()` 与 `runEsbuildBundle()` 以子进程方式调用 `build/next/index.ts`，gulp 的 `core-ci` 任务正是通过它们把 transpile 与各目标 bundle 接入官方流水线；`minify` 选项会自动追加 `--mangle-privates`。PR CI 跑的是 `core-ci-pr`，它与 `core-ci` 共享到"转译至 out-build"为止的步骤，但跳过完整的最小化产品 bundle——桌面启动入口的检查由构建脚本测试在内存中完成。本地开发侧，`package.json` 的脚本矩阵清晰展示了分工：`watch` 仍走 gulp 的 `watch-client`，而 `watch-client-transpile` 与 `build-fast` 走新管线，两者并存以便渐进迁移。

Sources: [esbuild.ts](build/lib/esbuild.ts#L27-L82), [package.json](package.json#L36-L60), [package.json](package.json#L87-L99), [buildNext.instructions.md](.github/instructions/buildNext.instructions.md#L54-L70)

## Rspack 与 Vite：开发服务器与组件实验工具链

`build/rspack` 与 `build/vite` 是两条并行的实验性开发服务路径，均以“直接服务源码、绕过完整构建”为目标，并共享 Component Explorer 组件实验体系（详见 [代码质量守护](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi) 所述的同一套质量基础设施生态）。两者的定位差异可以通过下表概括：

| 维度 | build/rspack | build/vite |
|------|-------------|-----------|
| 核心工具 | Rspack 2.x（Rust 化 webpack 兼容） | rolldown-vite（Vite 的 Rolldown 内核版） |
| 编译方式 | 内置 `builtin:swc-loader` 现场编译 `src` TS | esbuild + Rollup 管道 |
| 服务入口 | `vs/code/browser/workbench/workbench.ts` | `workbench-vite.html` → `index-workbench.ts`（浏览器）与 `workbench-electron.ts`（Electron） |
| 端口 | 自动探测 5123 起的空闲端口 | 固定 5199，`root: '../..'` 支持直接引用 `/out/` |
| 独有能力 | CSS 源路径标记 loader；JSONC 主题以 raw 字符串导入；`out/` 缺失 CSS 自动回退到 `src/` | `createHotClass`/`DomWidget` 热替换支持；内置扩展清单注入 HTML |
| 输出位置 | `.build/rspack-serve-out/`（devServer 不落盘时在内存） | `build/vite/dist/` |

Rspack 配置的目标是让 workbench 在“零预构建”状态下可服务：`extensionAlias` 优先解析 `.ts`（组件实验夹具以 `.js` 说明符引用兄弟 TS 模块）、`fallback` 将 `path` 映射到 `path-browserify`、CSS 经 `cssSourceMarkerLoader` 打上仓库相对路径注释以便工具将拼接后的样式文档映射回源文件。Vite 侧则更深地接入运行时：`setup-dev.ts` 启用 `hotReload.ts` 的热重载、注册独立的 `StandaloneWebWorkerService` 并通过猴子补丁防止其被后续注册覆盖，同时设置 `_VSCODE_USE_RELATIVE_IMPORTS` 等全局开关；`injectBuiltinExtensionsPlugin` 复用 `build/lib/extensions.ts` 的扫描逻辑（笔记中注明"用构建工具代码以避免重复实现"），将内置扩展清单替换进 HTML 的 `{{WORKBENCH_BUILTIN_EXTENSIONS}}` 占位符；`createHotClassSupport` 在转换阶段为 `DomWidget` 子类自动追加 `registerWidgetHotReplacement` 调用与 `import.meta.hot.accept()`，实现组件级 HMR。两者的 package.json 中都以 devDependencies 形式固定了 Component Explorer 插件族，且仓库提供了本地 tgz 安装与符号链接脚本以便内部迭代。

```mermaid
flowchart LR
    subgraph Rspack 路径
        W1[workbench-rspack.html] --> RS[rspack serve<br/>SWC + CSS 标记]
        RS --> CE1[ComponentExplorerPlugin<br/>扫描 *.fixture.ts]
        RS --> O1[.build/rspack-serve-out/]
    end
    subgraph Vite 路径
        W2[workbench-vite.html<br/>占位符注入扩展清单] --> VI[rolldown-vite<br/>HMR + hot-reload]
        VI --> CE2[component-explorer-vite-plugin]
        VI --> O2[dist/ 或 :5199 内存服务]
    end
    CE1 -.同一夹具体系.-> CE2
```

Sources: [rspack.serve-out.config.mts](build/rspack/rspack.serve-out.config.mts#L41-L67), [rspack.serve-out.config.mts](build/rspack/rspack.serve-out.config.mts#L70-L120), [rspack.serve-out.config.mts](build/rspack/rspack.serve-out.config.mts#L124-L160), [rspack.serve-out.config.mts](build/rspack/rspack.serve-out.config.mts#L164-L186), [rspack.serve-out.config.mts](build/rspack/rspack.serve-out.config.mts#L33-L38), [rspack/package.json](build/rspack/package.json#L5-L16), [vite.config.ts](build/vite/vite.config.ts#L18-L69), [vite.config.ts](build/vite/vite.config.ts#L73-L127), [vite.config.ts](build/vite/vite.config.ts#L181-L208), [setup-dev.ts](build/vite/setup-dev.ts#L10-L32), [index-workbench.ts](build/vite/index-workbench.ts#L8-L10), [workbench-electron.ts](build/vite/workbench-electron.ts#L8-L10), [workbench-vite.html](build/vite/workbench-vite.html#L8-L21), [vite/package.json](build/vite/package.json#L6-L19), [index.ts](build/vite/index.ts#L8-L23)

## 移动端打包：bundle-mobile 与隔离的移动 Web 包

移动端目标是新一代构建中最完整的垂直切片：它不是把普通 Web 包裁剪一遍，而是以专用入口 `vs/sessions/agents.web.mobile.main.internal`（sessions 层的移动窗口，详见 [sessions 层：Agent 会话窗口与移动端代码边界](13-sessions-ceng-agent-hui-hua-chuang-kou-yu-yi-dong-duan-dai-ma-bian-jie)）独立打包，产出独立的 `out-mobile/` 目录，包含 `out/`（入口、独立 NLS 表、worker 与资源）、按白名单选择的 `node_modules/` 浏览器运行库、精选扩展以及记录构建身份与完整性的 `mobile.json` 清单。

```mermaid
flowchart TD
    A[pnpm run bundle-mobile] --> B[prepareMobile<br/>所有权标记 + 独占锁<br/>先删成功清单]
    B --> C[mobileQuality<br/>校验 product mixin 与 VSCODE_QUALITY 一致]
    C --> D[packageMobileExtensions<br/>vsce 列文件 + esbuild 浏览器构建<br/>剥离 main/scripts/deps]
    D --> E[逐入口 esbuild.build<br/>mobilePlugin 边界检查]
    E --> F{边界违规?}
    F -->|禁用模块/未审贡献/未打包依赖| ERR[构建失败<br/>提示修改 mobilePolicy.json]
    F -->|通过| G[copyMobileLibraries<br/>白名单运行库 + 许可文件]
    G --> H[finalizeNLS<br/>移动端独立本地化]
    H --> I[writeMobileManifest<br/>SHA-256 + gzip 逐资产度量]
    I --> J{预算超标?}
    J -->|是| ERR2[构建失败]
    J -->|否| K[out-mobile/mobile.json]
```

**边界强制是移动包的第一道闸门。** `mobilePlugin` 在 esbuild 的 `onEnd` 中检查 metafile 的全部传递输入——不仅是入口的直接 import：正则匹配直接拒绝 `sessions/workbench` 主文件与任何 `electron-*`、`node`、`test` 路径段；所有 `*.contributions*.ts` / `*.all.ts` 必须出现在 `mobilePolicy.json` 的 `contributions` 白名单（约 140 个已审文件）；`forbiddenModules` 列出被显式排除的桌面实现（截图工具、画布钉选、聊天背景、worktree 建议等——移动入口提供自己的替代实现）；外部化依赖也必须命中 `externalModules` 白名单，否则以"Unpackaged mobile dependency"失败。同一套检查被 `checkMobileBoundary` 脚本在无构建条件下复用（`getBundleOptions(false, 'neutral')` + metafile + 静默日志），并已接入 PR CI 与产品流水线，让作者在合并前而非产品构建中撞见边界问题。

**体积预算是第二道闸门，且明确声明为实验性的回归护栏而非性能目标。** `mobilePolicy.json` 的 budgets 区块给出 gzip 字节上限：主 JavaScript 6,400,000、样式表 275,000、初始包 7,000,000、运行时 16,500,000、扩展 800,000。度量口径有明确定义：初始包 = 主 JS + 样式表 + 语言包；运行时 = worker 与运行库但不含扩展；source map、NLS 元数据与许可声明只登记不计入；预算语义是“各文件独立 gzip 后求和”，不等于真实手机启动下载量。文件头注释 `TODO: Lower these temporary size limits further` 表明这些上限留有共享代码正常增长的空间，工程纪律要求“不得为让构建通过而放宽贡献清单或删除体积检查”。

**输出安全与验证构成第三道保障。** `prepareMobile` 拒绝清理除 `out-mobile/out` 之外的任何路径；目录内已有内容时必须有 `.mobile-build.json` 所有权标记（schemaVersion 1）才允许重建；`.mobile-build.lock` 以 `wx` 独占创建防止并发构建混写；重建开始前先删除上一次的成功清单，保证失败构建绝不留下指向部分输出的 manifest。扩展打包走真实工具链：要求每个扩展有浏览器入口（`./dist/browser/*.js` 且存在对应 `esbuild.browser.mts`）、扩展间依赖必须在包内显式满足、打包时剥离 `main`/`scripts`/`dependencies` 并用 vsce 文件清单复制源资源（排除 dist/out/node_modules），许可缺失即断言失败；source map 还被反向利用来枚举打包别名依赖，补全 `ThirdPartyNotices.txt`。最终的 `writeMobileManifest` 逐资产计算 SHA-256 与 gzip 字节、校验 `%%NLS` 占位符无残留、断言 NLS 键值计数一致且包含移动端实验消息、递归验证主题/语法/字体资源存在性（含 JSONC 主题的 include/fonts/icon 链），然后写出 schemaVersion 2 的完整清单。

Sources: [MOBILE.md](build/next/MOBILE.md#L1-L28), [mobile.ts](build/next/mobile.ts#L22-L33), [mobile.ts](build/next/mobile.ts#L43-L98), [mobile.ts](build/next/mobile.ts#L100-L168), [mobile.ts](build/next/mobile.ts#L198-L251), [mobile.ts](build/next/mobile.ts#L281-L344), [mobile.ts](build/next/mobile.ts#L346-L399), [mobile.ts](build/next/mobile.ts#L402-L558), [mobilePolicy.json](build/next/mobilePolicy.json#L1-L52), [mobilePolicy.json](build/next/mobilePolicy.json#L193-L214), [checkMobileBoundary.ts](build/next/checkMobileBoundary.ts#L9-L20), [MOBILE.md](build/next/MOBILE.md#L30-L94), [package.json](package.json#L57-L59)

## 移动包的发布集成：CI 中的 Mobile 作业

移动包的发布复用标准产品流水线而非另起炉灶。`product-build.yml` 提供 `VSCODE_BUILD_WEB_MOBILE` 参数（显示名"🎯 Mobile"），选中时生成独立的 `Mobile` stage，与 `Web` stage 复用同一作业模板（`product-build-web.yml` 以 `mobile: true` 参数区分）。移动作业在自己的超时与工作区中运行，不与普通 Web 作业争抢时间；流水线步骤依次执行 `pnpm run test-mobile`、`build/lib/test/mobileWebPublication.test.ts` 的发布契约检查、`pnpm run bundle-mobile`，然后将 `out-mobile` 打包为顶层目录为 `vscode-web-mobile/` 的 `vscode-web-mobile.tar.gz` 并注册为 `web-mobile` 平台。错误处理是精心设计的：移动构建或验证失败只发出警告而不阻塞普通发布；但失败的构建或 CDN 上传会在归档发布前终止该作业，确保“缺 CDN 资产的构建”无法被注册。启用 `VSCODE_PUBLISH` 时，现有 CDN 上传器将展开的移动文件与自己的 `files.txt` 放到 `agents/mobile/<quality>/<commit>/`——位于普通编辑器资产目录之外，因此编辑器的预加载清单不包含移动文件。`MOBILE.md` 明确了身份语义：源提交与质量才是发布身份，资产哈希只服务于包完整性与本地缓存失效，移动目标本身不发布或释放任何东西。

Sources: [MOBILE.md](build/next/MOBILE.md#L96-L165), [product-build.yml](build/azure-pipelines/product-build.yml#L85-L86), [product-build.yml](build/azure-pipelines/product-build.yml#L694-L713), [product-build-web.yml](build/azure-pipelines/web/product-build-web.yml#L15-L17), [product-build-web.yml](build/azure-pipelines/web/product-build-web.yml#L212-L236)

## 结语与延伸阅读

新一代构建的架构哲学可以概括为三点：**单一事实来源**（入口清单、打包选项、占位符注入只维护在 `build/next` 一处，gulp 与 CI 通过 `build/lib/esbuild.ts` 复用）、**可验证的增量**（build-fast 的 Git 快照 + 内容指纹 + 事务式状态发布，配合输出存在性校验）、以及**边界即构建失败**（移动包把贡献白名单、依赖禁区和体积预算直接编码为 esbuild 插件与断言，使架构约束无法被静默绕过）。Rspack 与 Vite 路径则服务于更快的内循环：源码直服、组件级 HMR 与共享的组件实验夹具体系。若要继续深入，建议按以下路线阅读：

- 回顾传统 gulp 管线以理解迁移基线：[构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng)
- 理解移动入口所在的会话层与代码边界：[sessions 层：Agent 会话窗口与移动端代码边界](13-sessions-ceng-agent-hui-hua-chuang-kou-yu-yi-dong-duan-dai-ma-bian-jie)
- 构建产物的质量守护机制：[代码质量守护：自定义 ESLint 规则与分层依赖检查器](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)
- Mobile/Web stage 所在的完整发布体系：[CI/CD 与发布流水线：Azure Pipelines 与多平台打包签名](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)
- 构建脚本自身的测试纪律（`build/next/test/` 覆盖 bundle、transpile、resources、svg、mobile 等）：[测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi)