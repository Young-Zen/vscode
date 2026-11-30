VS Code 的构建系统是一个基于 gulp 4 的流式任务管道，但其内部几乎没有"传统 gulp"的影子：gulp 仅承担文件流的载入与写出，真正的编译引擎是仓库自研的 **tsb（TypeScript Builder）**，任务编排由一个轻量 task 库接管，类型检查则外包给 TypeScript 7 原生编译器（tsgo）。本文面向中级开发者，剖析从入口脚本到核心编译流的完整链路：任务如何注册与执行、编译管道有哪些阶段、全量编译与快速转译如何分流、watch 如何借助平台原生机制实现增量监视。下一页将覆盖基于 esbuild 的全新打包体系，本文不展开。

## 构建系统全景：入口链与任务注册中心

构建入口是一条极短的委托链。根目录的 `gulpfile.mjs` 只有一行实质代码——`import './build/gulpfile.ts'`，将全部逻辑委托给 `build` 目录。之所以存在这个 shim，是因为 gulp CLI 默认在仓库根目录查找 gulpfile，而真实的构建代码需要依赖 `build/` 目录自身的 node_modules（`build` 是一个独立工作区，拥有自己的 pnpm-lock）。调用方式见根 package.json 的脚本定义：`node --experimental-strip-types --max-old-space-size=8192 ./node_modules/gulp/bin/gulp.js`——直接以 Node 的类型剥离模式运行 TypeScript 源码，无需预编译构建脚本本身。

`build/gulpfile.ts` 是任务注册中心，它先导入 editor 构建文件导出的 `monacoTypecheckTask`（因为顶层 `compile` 任务需要它），然后依次注册核心任务族：`transpile-client`（纯转译）、`compile-client`（开发快速编译）、`watch-client`（监视）、`compile`（并行编译 monaco 类型检查、客户端与扩展）、`watch`，其中 `compile` 同时作为 gulp 的 `default` 任务。文件末尾通过 `glob.sync('gulpfile.*.ts')` 将其余所有构建文件（cli、extensions、hygiene、reh、vscode、vscode.linux、vscode.win32、vscode.web 等）以副作用方式加载，各自向 gulp 注册表挂载任务——这就是为什么运行 `gulp --tasks` 能看到数百个任务，而每个构建文件却相互独立。

```mermaid
flowchart LR
    A["pnpm run gulp<br/>(package.json)"] --> B["gulp CLI"]
    B --> C["gulpfile.mjs<br/>入口 shim"]
    C --> D["build/gulpfile.ts<br/>核心任务注册"]
    D --> E["compilation.ts<br/>compile-client / transpile-client / watch-client"]
    D --> F["gulpfile.extensions.ts<br/>compile-extensions / watch-extensions"]
    D --> G["gulpfile.editor.ts<br/>monaco-typecheck"]
    D --> H["glob 加载其余 gulpfile.*.ts<br/>cli / reh / vscode.* / hygiene / scan"]
    E & F & G & H --> I["build/lib/gulp/task.ts<br/>task() 注册到 gulp"]
```

值得注意的架构约束是：所有构建代码必须从 `build/lib/gulp/facade.ts` 导入 gulp 及其插件，禁止直接 `import 'gulp'`——这条规则由自定义 ESLint 规则 `local/code-no-direct-gulp-import` 强制执行。facade 的价值有二：集中盘点实际使用的 gulp 插件清单；并提供了性能优化的 `filter` 实现，将 glob 模式预编译为 `minimatch.Minimatch` 实例，避免逐文件重复编译模式串。

Sources: [gulpfile.mjs](gulpfile.mjs#L1-L6), [package.json](package.json#L44-L70), [build/gulpfile.ts](build/gulpfile.ts#L9-L66), [build/lib/gulp/facade.ts](build/lib/gulp/facade.ts#L1-L35)

## 任务编排原语：自研 task 库的统一执行引擎

`build/lib/gulp/task.ts` 用约 150 行代码重建了 gulp 的编排语义，却解决了一个 gulp 4 原生 `series/parallel` 的痛点：**组合任务的命名与日志**。该库定义了三种任务形态——返回 Promise 的 `PromiseTask`、返回 Node 流的 `StreamTask`、以及接收回调的 `CallbackTask`，三者共用一个 `BaseTask` 接口（携带 `displayName`、`taskName` 与子任务数组 `_tasks`）。

`define(name, fn)` 负责给任务命名：若传入的是 `series/parallel` 生成的组合任务，它会将名字标注到组合体的最后一个"真实"子任务上；若组合体末端仍是嵌套组合，则注入一个空任务作为命名锚点。`task(name, fn)` 才是真正把函数挂到 gulp 注册表的入口，同时回填 `displayName`。`series` 与 `parallel` 分别以顺序 `await` 和 `Promise.all` 实现，并保留 `_tasks` 数组供 `define` 识别组合结构。

执行引擎 `_execute`/`_doExecute` 体现了一种务实的设计：**无论任务实际返回什么，都统一按回调语义驱动**。函数签名长度为 1 则按回调任务调用；返回值是 `undefined` 视为同步完成；有 `.then` 方法按 Promise 等待；否则当作流，监听 `end` 与 `error` 事件。每个叶子任务的启动与完成都通过 `process.hrtime` 计时并以 `fancy-log` 彩色输出（组合任务不打印，避免日志风暴）。

| 任务类型 | 判定依据 | 完成信号 |
| --- | --- | --- |
| CallbackTask | `fn.length === 1` | 回调无参调用 |
| SyncTask | 返回 `undefined` | 立即完成 |
| PromiseTask | 返回值含 `.then` | Promise resolve |
| StreamTask | 返回 Node 流 | `end` 事件 |

Sources: [build/lib/gulp/task.ts](build/lib/gulp/task.ts#L11-L22), [build/lib/gulp/task.ts](build/lib/gulp/task.ts#L47-L86), [build/lib/gulp/task.ts](build/lib/gulp/task.ts#L88-L138)

## 核心编译管道：createCompile 的流式阶段

`build/lib/compilation.ts` 的 `createCompile(src, options)` 是整个客户端编译的心脏。它读取目标项目的 `tsconfig.json`（开发时为 `src/tsconfig.json`），叠加运行时选项：强制开启 sourceMap（除非设置 `VSCODE_NO_SOURCEMAP` 环境变量）、以源码目录为 `rootDir`/`baseUrl`、按构建文件自身的换行风格推导 `newLine`。`build` 参数控制产物形态：非 build 模式使用 `inlineSourceMap`（source map 内嵌进 JS），build 模式则 `inlineSources` 外置映射文件。

编译本身是一条 vinyl 文件流管道，每个阶段职责单一：

| 阶段 | 实现 | 职责 |
| --- | --- | --- |
| BOM 保护 | `util.$if(isUtf8Test, bom())` | 仅对 `test/**utf8` 文件补回被流处理剥离的字节序标记 |
| sourceURL 注入 | `appendOwnPathSourceURL` | 非 build 模式为运行时 JS 追加 `//# sourceURL=<原始路径>`，让调试器显示真实文件位置 |
| TS 过滤 | `util.filter(/\.ts$/)` | 只让 TypeScript 文件进入编译，其余文件经 restore 旁路直通 |
| 映射装载 | `loadSourcemaps` | 从文件内 `//# sourceMappingURL` 注释读取既有 source map 挂到 `file.sourceMap`，供增量映射合成 |
| **tsb 编译** | `compilation(token)` | 核心转译/编译（下节展开） |
| 声明过滤 | `noDeclarationsFilter` | 编译产出的 `.d.ts` 不落盘（除非用户显式要求） |
| NLS 处理 | `nls.nls({preserveEnglish})` | 仅 build 模式：从 source map 中还原 TS 源码，分析 localize 调用，产出 `nls.metadata.json` 等本地化元数据 |
| 映射写出 | `sourcemaps.write('.')` | 将 `file.sourceMap` 序列化为 `.map` 文件，build 模式内嵌源码内容 |
| 错误出口 | `reporter.end(emitError)` | 聚合诊断并在结束时决定是否抛错 |

管道以 `duplexer(input, output)` 封装为可写可读的双工流，调用方只需 `gulp.src(...).pipe(pipeline()).pipe(gulp.dest(out))`。

```mermaid
flowchart LR
    S["gulp.src(src/**)"] --> BOM{"utf8 测试文件?"}
    BOM -- 是 --> BOOM["bom() 补 BOM"]
    BOM -- 否/继续 --> TSF["tsFilter: 仅 .ts"]
    BOOM --> TSF
    TSF --> LSM["loadSourcemaps<br/>装载既有映射"]
    LSM --> TSB["tsb compilation<br/>转译或全量编译"]
    TSB --> NDF["过滤 .d.ts"]
    NDF --> NLS{"build 模式?"}
    NLS -- 是 --> NLSF["nls() 本地化元数据提取"]
    NLS -- 否 --> SMW
    NLSF --> SMW["sourcemaps.write"]
    SMW --> TSR["tsFilter.restore<br/>非 TS 文件回流"]
    TSR --> REP["reporter.end<br/>错误聚合出口"]
    REP --> D["gulp.dest(out)"]
```

Sources: [build/lib/compilation.ts](build/lib/compilation.ts#L42-L118), [build/lib/util.ts](build/lib/util.ts#L192-L280), [build/lib/nls.ts](build/lib/nls.ts#L22-L60)

## tsb 双路径：全量增量编译与仅转译

tsb 的工厂函数 `create()`（`build/lib/tsb/index.ts`）解析 tsconfig 后按 `config.transpileOnly` 分岔出两条完全不同的路径。这个分岔是 VS Code 构建性能设计的核心：**语法/语义正确性交给类型检查器，产物生成交给最快的转译器**。

**路径一：全量增量编译**（`createTypeScriptBuilder`，用于 Monaco 独立发行版等场景）。它在进程内创建 `ts.LanguageService` + `DocumentRegistry`，通过自定义 `LanguageServiceHost` 以 `addScriptSnapshot` 喂入 vinyl 文件实现增量。`build()` 对每个文件用 `process.nextTick` 调度语法诊断、语义诊断与 emit 三步；emit 阶段为每个 `.d.ts` 计算 SHA-256 签名，通过签名比对决定是否需要重新向下游发出文件——这是声明文件级别的增量缓存。另一个精细实现是 source map 合成：若输入 JS 自带映射（此前被 `loadSourcemaps` 挂载），builder 会提取其中同行映射的列编辑，将其合并进 TypeScript 生成的映射，保证"JS→TS→原始 JS"的两级映射链不断裂。

**路径二：仅转译**（transpile-only 流）。文件直接进入 `createTranspileStream`，跳过诊断与模块图分析，纯做 TS→JS 语法转换；`.d.ts` 文件默认跳过（可经 `transpileOnlyIncludesDts` 打开）。流式接口维持了与全量路径相同的 `IncrementalCompiler` 签名，因此上层管道代码对两种模式无感知——`createCompile` 只需在构造 tsb 时切换一个布尔值。

两条路径的选择逻辑集中在 `create()` 尾部：`transpileOnly` 时按 `transpileWithEsbuild` 决定实例化 `ESBuildTranspiler` 还是 `TscTranspiler`；否则创建全量 builder。

Sources: [build/lib/tsb/index.ts](build/lib/tsb/index.ts#L41-L110), [build/lib/tsb/builder.ts](build/lib/tsb/builder.ts#L44-L96), [build/lib/tsb/builder.ts](build/lib/tsb/builder.ts#L98-L200)

## 多进程转译与类型检查分离

转译层的实现揭示了 VS Code 如何榨干现代硬件。`TscTranspiler` 采用 **worker_threads 工作池**：并行度 `P = floor(cpus().length * 0.5)`，文件先进入队列，积压超过 P² 才批量分发（惰性建池），每个 worker 收到一批 `tsSrcs` 后循环调用 `ts.transpileModule` 并回传结果数组。worker 的入口即模块自身——`new threads.Worker(import.meta.filename)`，同一文件在主线程是类定义、在 worker 线程里走 `!threads.isMainThread` 分支充当监听器，这种"一文件两态"的设计省掉了独立的 worker 脚本。转译时还内嵌了一个兼容逻辑：检测源码是否含顶层 `import/export`，若非 AMD 模块却在 AMD 配置下编译，则强制改用 `ModuleKind.None`，避免旧式脚本被错误包成模块。

`ESBuildTranspiler` 则完全异步：直接调用 esbuild 的 `transform` API，目标是 `ES2024`（从 tsconfig 推导），内联 source map。它对两类项目做了差异化处理——通过检查 tsconfig 路径中是否含 `extensions` 路径段识别内置扩展（platform 设为 `node`，`class-field` 转译开启）；核心代码则保持 `class-static-blocks` 关闭（规避 esbuild 已知 issue #3823）并依赖原生 class fields。模块格式按文件扩展名与 tsconfig 的 `module` 设置（当前为 `nodenext`）动态决定 cjs 或 esm。

类型检查已从转译中彻底剥离，交给 **tsgo**——即 TypeScript 7 原生编译器，通过 `@typescript/native` 别名安装（该包名只存在于仓库根，不会与各扩展本地安装的 typescript ≤ 6.x 冲突）。`spawnTsgo()` 以子进程方式运行 `tsc --incremental`：emit 模式追加 `--sourceMap --inlineSources`；`noEmit` 模式则强制使用独立的 `*.typecheck.tsbuildinfo` 缓存文件——注释明确指出这是因为并发的类型检查若与产出 build 共用缓存会互相删除 build info。转译（快，产出 JS）与类型检查（慢，产出错误）由此并行推进，互不阻塞。

| 维度 | TscTranspiler | ESBuildTranspiler |
| --- | --- | --- |
| 执行模型 | worker_threads 池（P = CPU/2） | 进程内异步 transform |
| 批量策略 | 队列积压 > P² 触发分发 | 每文件独立 Promise |
| Source map | TS 原生生成 | 内联（inline） |
| 特殊处理 | AMD 兼容探测 | class-static-blocks 禁用、扩展/核心差异配置 |

Sources: [build/lib/tsb/transpiler.ts](build/lib/tsb/transpiler.ts#L25-L51), [build/lib/tsb/transpiler.ts](build/lib/tsb/transpiler.ts#L182-L251), [build/lib/tsb/transpiler.ts](build/lib/tsb/transpiler.ts#L253-L399), [build/lib/tsgo.ts](build/lib/tsgo.ts#L24-L96), [src/tsconfig.base.json](src/tsconfig.base.json#L1-L35)

## 三种开发编译模式：transpile、compile 与 watch

`compilation.ts` 将上述引擎封装为三个标准任务工厂，对应三种开发节奏：

**`transpileTask('src', 'out')`** 注册 `transpile-client`：全量转译模式（`build:false` + esbuild），先 `rimraf('out')` 清空再流出，最快获得可运行产物，但完全不做类型检查。此路径另有 esbuild 外置版本 `transpile-client-esbuild`，转而调用 `build/next` 的转译脚本（属于新一代构建体系）。

**`compileTask('src', 'out')`** 注册 `compile-client`，即注释所称"开发时间快速编译"。它的 emit 与 `transpileTask` 同样走 esbuild 快速转译，但并行叠加了 `spawnTsgo(projectPath, {noEmit: true})` 类型检查，`Promise.all` 同时等待两者——**产出速度与转译持平，正确性信号来自独立的类型检查进程**。前置依赖也更多：复制 codicon 字体、生成 API 提案名与扩展点名（见后文代码生成一节）。若 `src === 'src'`，还会启动 MonacoGenerator 同步生成 `monaco.d.ts`。任务入口还有一道物理防线：机器内存低于 4GB 直接抛错拒绝编译。

**watch 组合**：`watch-client` 并行运行五条监视流——`watchTypeCheckTask('src')`（tsgo 类型检查流）、API 提案名监视、扩展点名监视、codicon 监视与 agent-host-crypto 打包。`watchTypeCheckTask` 的实现把文件监视流接上 `util.debounce`（200ms 读延迟 + 500ms 默认防抖）后反复触发 `createTsgoStream`，错误经 reporter 报告后仍让流发出 `end`，保证防抖循环不会因一次失败而停转。

| 模式 | 任务名 | 转译引擎 | 类型检查 | 典型用途 |
| --- | --- | --- | --- | --- |
| 纯转译 | `transpile-client` | tsb + esbuild | 无 | 最低成本产物 |
| 快速编译 | `compile-client` | tsb + esbuild | tsgo --noEmit 并行 | 日常开发 |
| 监视 | `watch-client` | —— | tsgo 增量流 | 编辑器内持续反馈 |

Sources: [build/lib/compilation.ts](build/lib/compilation.ts#L120-L197), [build/lib/compilation.ts](build/lib/compilation.ts#L138-L167), [build/gulpfile.ts](build/gulpfile.ts#L36-L57)

## watch 监视机制：平台分派与原生 watcher

`build/lib/watch/index.ts` 只有一个平台分派：win32 使用本地打包的 `watcher.exe`，其余平台使用 `vscode-gulp-watch` 包。这一分派的存在源于 Windows 上 Node 文件监视 API（`fs.watch` 基于 ReadDirectoryChangesW）在大型仓库上的性能与递归语义问题——预编译的原生 watcher 子进程能以更低开销覆盖全树。

`watch-win32.ts` 揭示了这个进程间协议：watcher 以仓库根为参数启动，stdout 按行输出事件，每行首字符 `0/1/2` 分别编码 `change/add/unlink`，行内剩余部分为相对路径。宿主进程尽早过滤——`.git` 与 `out` 目录的变化直接丢弃，避免污染下游管道——随后包装成 vinyl File（`file.event` 携带变更类型）推入流。进程退出即向流发出 error；`SIGTERM` 与进程退出钩子负责回收子进程。

一个关键的性能设计是**每 cwd 单例共享**：`cache[cwd]` 保证同一目录只存在一个 watcher 子进程，所有监视模式复用同一事件流，再各自经 `filter(pattern)` 分流。分流后还有一次磁盘对账——对每个事件 `fs.stat` + `fs.readFile` 读回当前内容（ENOENT 时保留文件以表达 unlink），使下游拿到的是"事件时刻的真实文件"而非竞态数据。可选的 `base` 重定基通过 `mapStreamSync` 原地修改 `file.base` 完成。

仓库根的 `pnpm run watch` 并非单一 gulp 任务，而是用 `npm-run-all2 -lp` 并行拉起四个进程：`watch-client-transpile`（`build/next` 的转译监视）、`watch-client`（gulp 监视 + 类型检查）、`watch-extensions` 与 `watch-copilot`（内置 Copilot 扩展独立工作区的监视）。这一组合意味着现代开发流程中核心代码的产物生成已由新一代转译管道承担，gulp 监视流主要提供类型检查与派生文件再生。

Sources: [build/lib/watch/index.ts](build/lib/watch/index.ts#L8-L13), [build/lib/watch/watch-win32.ts](build/lib/watch/watch-win32.ts#L28-L110), [package.json](package.json#L44-L61)

## 编译期代码生成：提案名、扩展点与 monaco.d.ts

编译之前有三个"派生文件再生"环节，它们把声明式源码转换为可被编译消费的代码或数据：

**API 提案名生成**：扫描 `src/vscode-dts/vscode.proposed.*.d.ts` 文件名清单，生成 `vs/platform/extensions/common/extensionsApiProposals.ts`（提案 API 注册表）。生成器对比已存在文件内容，仅在变化时才发出发射事件——避免无意义的重编译。`checkApiProposalNames` 则在 CI 侧做一致性校验。

**扩展点收集**：遍历 `src/vs/workbench/**/*.ts`，用 TypeScript 解析器（`ts.createSourceFile`）找出所有 `registerExtensionPoint` 调用并提取扩展点名，排序后序列化为 `vs/workbench/services/extensions/common/extensionPoints.json`。

**monaco.d.ts 生成器**：`MonacoGenerator` 在 `compileTask`/watch 中常驻运行。非 watch 模式下 `monacodts.run3` 若失败会直接抛错终止构建（"构建必须能生成 monaco.d.ts"）；watch 模式通过 `fs.watchFile` 追踪被读取的源文件与 `monaco.d.ts.recipe`，20ms 防抖后重算。结果写入 `src/vs/monaco.d.ts` 与 `standaloneEnums.ts`，若非 watch 模式下发现产物过期，则以流错误形式提醒开发者运行 `gulp watch` 并提交新文件——这是一种"以构建失败驱动声明文件同步"的纪律机制。

Sources: [build/lib/compilation.ts](build/lib/compilation.ts#L199-L255), [build/lib/compilation.ts](build/lib/compilation.ts#L256-L346), [build/lib/compilation.ts](build/lib/compilation.ts#L348-L399)

## 扩展编译：per-extension 任务矩阵与 CI 构建

内置扩展的编译展现出任务库的组合威力。`gulpfile.extensions.ts` 维护一份 40 余项的 tsconfig 清单（含 `.vscode/extensions` 下的测试辅助扩展），对每一项调用 `createExtensionTasks` 生成同名三元组任务：`transpile-extension:{name}`、`compile-extension:{name}`、`watch-extension:{name}`，再以 `task.parallel` 聚合成总任务。`compile-extensions` 中每个扩展的 compile 是"复制非 TS 文件 + tsgo 全量类型检查"的并行；watch 则把监视流一分为三——非 TS 文件直接落盘、TS 文件经 200ms 防抖后触发 `createTsgoStream`。

这里有一个专门服务于 VS Code 内置任务系统的细节：`BuildLifecycle` 聚合器在扩展编译启动/结束时打印 `Starting compilation` / `Finished compilation`——这是仓库 tasks.json 中 problem matcher 依赖的边界标记，保证错误能正确关联到编辑器。

面向发布的 CI 扩展构建则是另一族任务：`compile-extensions-build` 先清空 `.build/extensions`（含 tsbuildinfo），再串行执行市场扩展打包与全量本地扩展打包；Copilot 扩展因体量巨大被拆分为独立的 `compile-copilot-extension-build` 单独清理与打包。Web 扩展（`compile-web`/`watch-web`）不经过 tsb，而是发现所有 `esbuild.browser.mts` 配置文件后逐一调用 esbuild 打包并附带类型检查。

Sources: [build/gulpfile.extensions.ts](build/gulpfile.extensions.ts#L35-L80), [build/gulpfile.extensions.ts](build/gulpfile.extensions.ts#L93-L150), [build/gulpfile.extensions.ts](build/gulpfile.extensions.ts#L158-L242), [build/gulpfile.extensions.ts](build/gulpfile.extensions.ts#L247-L337)

## CI 编译流水线：core-ci 与 core-ci-pr

`gulpfile.vscode.ts` 顶部的 `coreCIOutBuildTask` 定义了 CI 编译的最小闭环，`task.series` 串联：API 提案名校验 → codicon 复制 → 非原生扩展构建 → 扩展媒体构建 → 写入构建日期 → **tsgo 全量类型检查（noEmit）** → esbuild 转译全部单文件到 `out-build`（供单元测试消费）。`core-ci-pr` 到此为止——PR 验证不需要压缩产物；而产品构建用的 `core-ci` 在此基础上并行追加三个 esbuild 打包任务，产出 `out-vscode-min`（桌面端压缩 bundle）、`out-vscode-reh-min`（远程服务器）与 `out-vscode-reh-web-min`（浏览器服务器），全部开启 `--minify --mangle-privates --nls` 并将 sourceMappingURL 指向 CDN 的 commit 级地址。

```mermaid
flowchart TD
    A["coreCIOutBuildTask<br/>(series)"] --> A1["check-api-proposal-names"]
    A1 --> A2["copy-codicons"]
    A2 --> A3["compile-non-native-extensions-build"]
    A3 --> A4["compile-extension-media-build"]
    A4 --> A5["writeISODate(out-build)"]
    A5 --> A6["tsgo-typecheck<br/>全量类型检查 noEmit"]
    A6 --> A7["esbuild-out-build<br/>单文件转译供单测"]
    A7 --> B{"任务终点"}
    B -- "core-ci-pr" --> C1["结束"]
    B -- "core-ci" --> D["task.parallel 打包"]
    D --> D1["esbuild-vscode-min<br/>out-vscode-min"]
    D --> D2["esbuild-vscode-reh-min"]
    D --> D3["esbuild-vscode-reh-web-min"]
```

这套设计体现了一个清晰的分层：**gulp 管道负责"编排与文件搬运"，esbuild 负责"产物生成"，tsgo 负责"正确性裁决"**。三者的耦合点被压缩到 task 依赖声明上，这也是理解后续 CI/CD 流水线（见 [CI/CD 与发布流水线](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)）的基础。

Sources: [build/gulpfile.vscode.ts](build/gulpfile.vscode.ts#L55-L89), [build/lib/esbuild.ts](build/lib/esbuild.ts#L28-L82)

## 错误聚合与构建报告：reporter 与 problem matcher

编译诊断不随文件流逐条抛出，而是由 `createReporter()` 生成的 `ErrorLog` 聚合器统一管理。它维护一个引用计数：第一个流启动时打印 `Starting compilation`，所有流结束后统一去重打印全部错误，并给出错误总数与耗时；结构化的错误行（`path(line,col): message` 格式）还会被解析成 JSON 写入 `.build/log[_id]` 文件供后续工具消费。`pipeline` 的最后一个阶段 `reporter.end(emitError)` 决定错误是致命的（CI 构建失败）还是仅报告（watch 模式保持存活）。

这种"聚合后报告"模式与 VS Code 的 problem matcher 形成了闭环：错误行格式匹配 tasks.json 中配置的正则，开发者能在编辑器 Problems 面板直接点击跳转；扩展编译的 `BuildLifecycle` 边界标记则保证多个并行扩展任务的错误不会互相穿插导致 matcher 失效。

Sources: [build/lib/reporter.ts](build/lib/reporter.ts#L13-L80), [build/gulpfile.extensions.ts](build/gulpfile.extensions.ts#L27-L37)

## 小结与阅读路径

回望整条链路，VS Code 构建系统的演化方向十分明确：gulp 从"编译执行者"退化为"文件流搬运工与任务调度员"，语法转换交给 esbuild 的极致并行，类型裁决交给 TS7 原生编译器的增量缓存，而自研 tsb 仅在需要完整语义的 Monaco 独立发行版场景保留全量编译能力。理解了这套"转译与检查分离、编排与执行解耦"的架构，你可以顺着以下路径继续深入：

- 若关注开发时的日常迭代体验与调试回路，见 [开发工作流：watch 编译监视、调试与变更验证实践](3-kai-fa-gong-zuo-liu-watch-bian-yi-jian-shi-diao-shi-yu-bian-geng-yan-zheng-shi-jian)；
- 若想了解正在取代本文管道的 esbuild 打包体系与移动端产物，见 [新一代构建：build-fast、Rspack/Vite 与移动端打包](19-xin-dai-gou-jian-build-fast-rspack-vite-yu-yi-dong-duan-da-bao)；
- 若关注构建过程中的分层依赖校验与 ESLint 守护，见 [代码质量守护：自定义 ESLint 规则与分层依赖检查器](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)；
- 若要理解 core-ci 之后的多平台打包与签名，见 [CI/CD 与发布流水线：Azure Pipelines 与多平台打包签名](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)。