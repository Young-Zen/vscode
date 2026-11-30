VS Code 仓库拥有约百万行 TypeScript 源码与上百个贡献目录，仅靠代码评审无法保证分层边界、API 契约与编码约定不被悄然突破。本文剖析该仓库的机器质量防线：一套运行在 oxlint 之上的**自定义 ESLint 规则**（`.eslint-plugin-local/`），以及两级**分层依赖检查器**（基于符号解析的 `layersChecker` 与基于受限编译的 `layersTypeCheck`）。阅读本文前，建议先了解[分层架构总览](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)与[目标运行环境划分](6-mu-biao-yun-xing-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding)，因为这两套检查器正是对这些架构约定的机械化执行。

## 质量守护体系总览

整个体系由三道防线构成，防御深度逐层递进：第一道是**静态语法规则**——自定义 lint 规则在 AST 层面拦截违规的 import 方向、代码模式与命名约定；第二道是**符号级类型检查**——`layersChecker` 利用 TypeScript 编译器解析符号，拦截"通过类型推断泄漏"的跨层引用；第三道是**受限环境编译**——`layersTypeCheck` 让每个目标环境只携带自己真实拥有的 `lib` 与类型定义进行编译，任何越层调用 API 都会直接编译失败。

```mermaid
flowchart TB
    subgraph D1["第一道防线：静态规则（oxlint）"]
        A[".eslint-plugin-local/*.ts<br/>60+ 自定义规则"] --> B["eslint.config.js<br/>flat config 分区启用"]
        B --> C["oxlint.config.ts<br/>配置转换"]
        C --> D["build/oxlint.ts<br/>多进程并行执行"]
    end
    subgraph D2["第二道防线：符号级类型检查"]
        E["build/checker/layersChecker.ts<br/>NATIVE_TYPES 引用检查"]
    end
    subgraph D3["第三道防线：受限环境编译"]
        G["build/checker/tsconfig.*.json<br/>6 个目标环境工程"] --> H["layersTypeCheck.ts<br/>受限 lib/types 下编译"]
    end
    D1 --> R["pre-commit 钩子 / CI / 编辑器"]
    E --> R
    H --> R
```

官方 README 明确了自定义规则的定位边界：它们主要用来**强制或禁止特定编码模式**（如分层、禁止 `test.only`、约束 `vscode.d.ts` 契约），而纯风格性选择一般留给领域负责人，除非有全项目范围统一的充分理由。
Sources: [.eslint-plugin-local/README.md](.eslint-plugin-local/README.md#L1-L12)

## 自定义规则的载体：.eslint-plugin-local

规则目录采用"一规则一文件"的组织方式，命名约定直接编码了作用域信息：`code-*` 前缀表示适用于全仓库的通用规则，`vscode-dts-*` 前缀表示仅作用于扩展 API 契约文件 `vscode.d.ts` 的规则。当前目录下有 40 余个 `code-*` 规则与 10 个 `vscode-dts-*` 规则，外加一个 `compat/` 子目录存放第三方插件规则的兼容实现。
Sources: [.eslint-plugin-local/README.md](.eslint-plugin-local/README.md#L22-L27)

规则的注册是全自动的：`index.ts` 在加载时用 `readdirSync` 扫描目录，过滤掉 `index.ts`、`utils.ts` 与隐藏文件后，按文件名（去掉 `.ts` 后缀）作为规则名，逐一 `require` 各文件导出的 `default`，最终以 `{ meta: { name: 'local' }, rules }` 的形式组装成一个符合 oxlint `Plugin` 接口的插件对象。**新增规则因此无需注册代码——建文件即注册**。
Sources: [.eslint-plugin-local/index.ts](.eslint-plugin-local/index.ts#L11-L22)

### 规则的解剖结构

每条规则是一个实现了 `CreateRule` 接口的类实例，核心由两部分组成：`meta` 声明错误消息文案（`messages`）与参数 schema（`schema: false` 表示不接受配置项）；`create(context)` 返回一个**ESTree 访问者对象**，其键是 AST 节点类型或选择器，值是回调函数，在回调中通过 `context.report` 上报违规。以 `code-layering` 为例，它在 `create` 中先根据当前文件路径判断所属层，若文件不在任何层则直接返回空访问者（性能考虑），否则为 `ImportDeclaration`、`ImportExpression` 与 `require` 调用挂载检查。
Sources: [.eslint-plugin-local/code-layering.ts](.eslint-plugin-local/code-layering.ts#L50-L109)

多个 import 类规则共享 `utils.ts` 提供的 `createImportRuleListener` 工具：它统一覆盖 `import … from`、TS 的 `import foo = require(…)`、`export … from` 等全部 import 形态，将字符串字面量节点交给调用方校验。代码注释里特别说明了一个反模式——不要用 `TSImportEqualsDeclaration > TSExternalModuleReference > Literal` 这样的后代选择器，因为它会匹配文件中的**每一个**字面量节点，性能代价高昂。
Sources: [.eslint-plugin-local/utils.ts](.eslint-plugin-local/utils.ts#L10-L40)

## 配置编排：eslint.config.js 的分区作用域

`eslint.config.js` 是全仓库 lint 的主配置（超过 3000 行），采用 ESLint flat config 格式：一个导出数组中的每个区块通过 `files`（文件匹配）、`ignores`（排除）与 `rules`（启用的规则）三要素划定作用域。顶部的全局区块对所有 JS/TS 文件生效，其中集中启用了约 20 条 `local/*` 自定义规则与版权头检查 `header/header`；后续区块则针对特定目录叠加更严格的规则。
Sources: [eslint.config.js](eslint.config.js#L46-L119)

值得注意的是，配置本身也由文本清单文件驱动：`.eslint-ignore` 提供全局排除清单，`.eslint-allowed-javascript-files` 与 `.eslint-allowed-bracket-notation-files` 分别是"允许存在的 JS 文件"与"允许使用方括号取值"的白名单——这些清单在配置加载时被读入并以 `ignores` 形式参与匹配，使例外情况的审查可以走 CODEOWNERS 流程而非散落在规则代码里。
Sources: [eslint.config.js](eslint.config.js#L10-L25)

区块叠加是这套配置的核心模式。例如 `code-no-sync-fs`（禁止同步文件系统调用）以 `error` 级别应用于全部生产代码，但通过 `ignores` 精确豁免启动/关停基础设施（`wait.ts`、`server.main.ts` 等）与测试目录；`code-prefer-event-or-observable` 则只对已迁移到新范式的少数目录启用，体现了"**渐进式收紧**"的工程策略。
Sources: [eslint.config.js](eslint.config.js#L139-L182)

### 分层依赖的静态定义

`eslint.config.js` 顶部定义的 `codeLayers` 映射表是 `local/code-layering` 规则的参数：每个层目录名映射到它**除自身外**允许 import 的层列表。这张表与[分层架构总览](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)中的架构约定一一对应：

| 层目录 | 允许依赖的层 |
| --- | --- |
| `common` | —（无） |
| `node` | `common` |
| `browser` | `common` |
| `electron-browser` | `common`, `browser` |
| `electron-utility` | `common`, `node` |
| `electron-main` | `common`, `node`, `electron-utility` |

Sources: [eslint.config.js](eslint.config.js#L27-L35)

`code-layering` 的实现逻辑值得细读：它对路径做相对化后，用 `findLayer` 从路径段中**由内向外**找到第一个构成层的目录名（因此 checkout 所在的目录层级无关紧要）；文件的允许集合 = 自身层 + 映射表允许的层，其余层全部进入禁止集合；随后对每个 import 说明符解析出目标层并比对。违规消息会明确列出"不允许从哪里 import"与"允许的层"，直接引导修复方向。
Sources: [.eslint-plugin-local/code-layering.ts](.eslint-plugin-local/code-layering.ts#L20-L48)

### 更精细的 import 约束：code-import-patterns

当粗粒度的层检查不够用时，`code-import-patterns` 提供"按文件 glob 设定 import 白名单"的机制：每个配置项包含 `target`（匹配哪些文件）、可选 `layer` 与 `restrictions`（允许 import 的路径模式列表）。它还支持 `when: 'hasBrowser' | 'hasNode' | 'hasElectron' | 'test'` 的**条件模式**，让规则在浏览器/Node 构建或测试场景下放宽限制。规则对未在配置中声明的文件直接报"缺少定义"错误，强制每份核心代码的依赖面都必须显式登记。
Sources: [.eslint-plugin-local/code-import-patterns.ts](.eslint-plugin-local/code-import-patterns.ts#L62-L96)

为支撑全仓库规模的匹配性能，该规则做了两层优化：`minimatch` 模式按字符串缓存编译结果（`getMatcher`）；`mayMatch` 利用 minimatch 内部的模式分解做**前缀字面量预检**——若模式的起始字面量段与路径段不符，可跳过昂贵的完整匹配。这是典型的"模式编译一次、匹配快速筛除"设计。
Sources: [.eslint-plugin-local/code-import-patterns.ts](.eslint-plugin-local/code-import-patterns.ts#L15-L55)

### API 契约规则：vscode-dts-*

`vscode-dts-*` 系列规则守护 `vscode.d.ts` 的对外契约质量。以 `vscode-dts-event-naming` 为例，它用选择器 `TSTypeAnnotation TSTypeReference Identifier[name="Event"]` 定位所有 `Event<T>` 类型注解，再用正则 `/on(Did|Will)([A-Z][a-z]+)([A-Z][a-z]+)?/` 强制事件名遵循 `on[Did|Will]<动词><主体>` 模式；动词与主体都必须来自配置的已知集合，未登记的新动词会触发告警并提示作者补充配置——这是"编译器式词典"思路，防止 API 表面出现措辞漂移。
Sources: [.eslint-plugin-local/vscode-dts-event-naming.ts](.eslint-plugin-local/vscode-dts-event-naming.ts#L13-L60)

## 从 eslint.config.js 到 oxlint 的运行链路

这套规则的实际执行引擎是 **oxlint**（而非 ESLint 本体）。`oxlint.config.ts` 仅 12 行：它 import `eslint.config.js` 的默认导出，交给 `build/lib/oxlintConfig.ts` 的 `toOxlintConfig` 转换函数，生成 oxlint 原生配置。官方 README 对此的解释是：oxlint 以其 ESLint 兼容插件 API 运行这些自定义规则，并同时执行项目中启用的大量标准 ESLint 规则，从而在 CI、pre-commit 钩子、Copilot 扩展的 `pnpm run lint`、编辑器（oxc 扩展）与规则测试中保持一致的规则集。
Sources: [oxlint.config.ts](oxlint.config.ts#L10-L12)

转换函数的关键设计是**同源不同引擎的语义对齐**：ESLint 核心规则、`@typescript-eslint` 与 `jsdoc` 规则由 oxlint 原生实现直接承接；其余插件则通过 `oxlintJsPlugins` 映射表加载为 JS 插件。转换过程是"失败即报错"式的——任何不支持的配置键、任何 oxlint 无法加载的插件都会抛出异常，README 明确强调"规则永远不会静默停止运行"（a rule never silently stops running），这是配置安全性的核心承诺。
Sources: [build/lib/oxlintConfig.ts](build/lib/oxlintConfig.ts#L26-L110)

oxlint 原生未实现的第三方规则由 `compat/` 目录补齐，各目录以**原插件名**暴露同语义实现，只实现 `eslint.config.js` 实际用到的选项：

| compat 模块 | 对应的第三方规则 |
| --- | --- |
| `compat/eslintJs.ts` | ESLint 的 `no-restricted-syntax`、`no-buffer-constructor` |
| `compat/typescriptEslintJs.ts` | typescript-eslint 的 `naming-convention`、`no-restricted-imports` |
| `compat/header.ts` | `eslint-plugin-header`（版权头） |
| `compat/jsdoc.ts` | `eslint-plugin-jsdoc` 中 oxlint 未实现的部分 |
| `compat/stylistic.ts` | `@stylistic` 的 `semi`、`no-extra-semi`、`comma-dangle`、`member-delimiter-style` |

Sources: [.eslint-plugin-local/README.md](.eslint-plugin-local/README.md#L143-L160)

`build/oxlint.ts` 则是大规模运行的调度器：由于 oxlint 的 JS 插件规则在单进程中单线程执行，它会将仓库按文件夹切分为多个进程并行 lint，并以 24,000 字符为命令行长度上限、500 文件为"启动新进程是否划算"的阈值做成本权衡；使用了类型信息（`parserOptions.project`）的扩展在独立进程中以 `--type-aware` 模式运行，避免类型程序构建拖慢其他进程。诊断输出的规则码（如 `local(code-layering)`）还会被反向转换为 ESLint 规则名，保证编辑器与 `eslint-disable` 指令的兼容性。
Sources: [build/oxlint.ts](build/oxlint.ts#L14-L61)

### 规则测试：RuleTester

每条复杂规则配有基于 oxlint `RuleTester` 的单测（`oxlint/plugins-dev` 包），存放在 `.eslint-plugin-local/tests/`。以 `code-layering` 的测试为例：它先用 `node:test` 的 `suite/test` 接管 RuleTester 的描述函数，然后以 `valid`/`invalid` 两组用例驱动——`valid` 组验证合法 import 与动态 `import()` 不误报，`invalid` 组验证静态 import、动态 import、`require` 三种越层方式都被拦截，且 checkout 路径不影响判定。这些测试随 `pnpm run test-build-scripts` 在 CI 执行。
Sources: [.eslint-plugin-local/tests/code-layering.test.ts](.eslint-plugin-local/tests/code-layering.test.ts#L13-L45)

## 分层依赖检查器（第二道防线）：layersChecker

静态规则能拦住"写出越层 import"的代码，但拦不住**类型推断泄漏**——一个 `common` 层文件即使没有 import 任何原生模块，只要引用了某个原生类型的成员（如 `INativeHostService` 的方法），仍会携带原生语义。`build/checker/layersChecker.ts` 正为此而生，其文件头注释开门见山："一个专用于检测某层不允许使用的类型是否被使用的自定义 TypeScript 检查器"，并注明"大多数层检查已由 tsconfig.<layer>.json 完成"。
Sources: [build/checker/layersChecker.ts](build/checker/layersChecker.ts#L10-L23)

它的规则模型极简：`RULES` 数组的每项包含 `target`（glob 匹配文件）、`skip`（豁免）与 `disallowedTypes`（禁用类型名）。核心禁用集合 `NATIVE_TYPES` 包含 6 个仅在原生环境可用的类型（`INativeEnvironmentService`、`INativeHostService` 等），分别施加于 `**/vs/**/common/**`、`**/vs/**/worker/**`、`**/vs/**/browser/**` 等目标；而 `electron-main`/`electron-utility` 层则禁用裸 `ipcMain`，强制使用经过验证的 `validatedIpcMain` 封装。
Sources: [build/checker/layersChecker.ts](build/checker/layersChecker.ts#L24-L99)

### 两遍扫描算法

检查器采用**两遍扫描 + 符号批解析**算法。第一遍收集"按名字引用禁用类型"的标识符（含 import/export 别名），利用 TypeScript 7 原生 API 将最多 20,000 个节点为一批送入编译器解析符号——常量 `SYMBOL_BATCH_SIZE = 20_000` 旁的注释直言"批处理是此检查器快速的原因：逐个解析符号意味着每个标识符都要与编译器往返一次"。解析出的符号被展开为"类型符号 + 全部成员符号"的 id 集合，使后续每次引用检查退化为本地 id 查表。
Sources: [build/checker/layersChecker.ts](build/checker/layersChecker.ts#L103-L241)

第二遍处理更隐蔽的场景：属性访问（如 `foo.serviceBar()`）的名字只与成员名巧合匹配，必须借助符号消歧。检查器先汇总所有禁用类型的成员名，收集同名的属性访问节点再批量解析。此外 `resolveRemainingTypes` 专门兜底"没有任何被检文件按名字引用过的禁用类型"——这类类型可能经由推断泄漏，检查器会在规则未覆盖的文件（即类型声明所在处）中主动搜索其声明并注册符号。
Sources: [build/checker/layersChecker.ts](build/checker/layersChecker.ts#L344-L376)

入口 `runLayerChecker` 从 `src/tsconfig.json` 构建项目快照，逐条输出形如 `Reference to type 'X' violates layer 'Y'` 的违规并附上行列号与源码组织文档链接；脚本通过 `import.meta.main` 判断直接执行场景，发现违规即以非零码退出。它与 `layersTypeCheck` 一起被 `valid-layers-check` 脚本串联执行。
Sources: [build/checker/layersChecker.ts](build/checker/layersChecker.ts#L376-L407)

## 分层依赖检查器（第三道防线）：layersTypeCheck

第二道防线按"类型名"拦截，第三道防线则釜底抽薪：`layersTypeCheck.ts` 的头注释概括其原理——"对每个目标环境的源码做类型检查，但只提供该环境真实拥有的 lib 与类型定义；任何越层调用其他环境 API 的文件会在此编译失败"。换言之，它让**编译器本身成为层检查器**：browser 工程里没有 Node 类型，写了 `import fs` 必然报错。
Sources: [build/checker/layersTypeCheck.ts](build/checker/layersTypeCheck.ts#L15-L22)

六个工程的配置差异体现在 `tsconfig.<layer>.json` 的 `lib` 与 `types` 数组上：

| 工程 | lib（可用标准库面） | types（可用环境类型） |
| --- | --- | --- |
| browser | ES2024, ESNext.Disposable, **DOM, DOM.Iterable** | `[]`（无） |
| node | ES2024, ESNext.Disposable | `node` |
| electron-main | 继承 node | 继承 node |

所有工程都共享 `src/tsconfig.base.json` 的编译选项，include 按目录约定圈定 `common/`、`node/`、`browser/` 等各自环境的文件，并统一排除 `test/` 与 `fixtures/`。
Sources: [build/checker/tsconfig.browser.json](build/checker/tsconfig.browser.json#L1-L31)

工程间的继承关系进一步压缩了配置重复：`tsconfig.electron-main.json` 直接 `extends` node 工程，只改写 include 以加入 `electron-main/` 目录——因为 Electron 主进程是"Node 超集"，其类型面与 Node 一致，仅文件范围不同。
Sources: [build/checker/tsconfig.electron-main.json](build/checker/tsconfig.electron-main.json#L1-L18)

调度实现同样渗透着工程权衡：6 个工程彼此独立但**内存消耗巨大**（最大工程峰值约 3.5GB），因此并发度由 `min(工程数, CPU 并行度, 可负担检查数)` 三者决定，其中"可负担检查数"按空闲内存扣除 25% 余量后除以每检查 4GB 预算计算——注释解释这避免了小内存机器因并发检查陷入交换、反而比串行更慢。编译器入口显式指向 `@typescript/native` 别名安装的 TypeScript 7 原生 tsc，保证运行的是新一代编译器。
Sources: [build/checker/layersTypeCheck.ts](build/checker/layersTypeCheck.ts#L31-L86)

## 编写一条新规则的实操指南

官方 README 给出的流程遵循固定四步，配套模板与调试工具建议：

```mermaid
flowchart TD
    A["1. 创建 .eslint-plugin-local/code-your-rule.ts"] --> B["2. 实现 CreateRule<br/>meta.messages 定义文案<br/>create 返回 ESTree 访问者"]
    B --> C["3. 在 eslint.config.js 启用<br/>'local/code-your-rule': 'warn'"]
    C --> D["4. 编写测试 tests/code-your-rule.test.ts<br/>oxlint RuleTester"]
    D --> E["node --test 运行验证"]
    E --> F{"行为符合预期?"}
    F -->|否| B
    F -->|是| G["pnpm run oxlint 全仓库验证"]
```

模板的核心要素是：`meta.messages` 中为每种错误定义 `messageId` 与文案；`create` 中用 ESTree 选择器定位目标节点；命中时 `context.report({ node, messageId })`。README 建议用 TypeScript ESLint Playground 观察目标代码的 AST 结构来调试选择器；带参数的规则需补充 `meta.schema` 并通过 `context.options` 读取。
Sources: [.eslint-plugin-local/README.md](.eslint-plugin-local/README.md#L78-L130)

### 性能准则：AGENTS.md 的经验法则

由于 oxlint 将一个进程内所有 JS 插件规则跑在单线程上，"每个节点几微秒的叠加就是每次运行几秒钟"。`AGENTS.md` 沉淀了七条性能铁律，其中最关键的包括：**监听罕见节点类型而非在常见节点上挂选择器**（后代选择器会对每个尾类型节点回溯全部祖先）；**推迟作用域分析**——首次调用 `getScope()` 会触发整个文件的作用域分析，应先做廉价的语法检查（是否 import 了目标模块、被调者名字是否匹配）；**选项级与文件级工作只做一次**（编译正则与 minimatch 缓存到模块级、在 `create` 里算好文件相对路径，无检查可能时返回 `{}`）。
Sources: [.eslint-plugin-local/AGENTS.md](.eslint-plugin-local/AGENTS.md#L3-L14)

README 还规定了行为的回归验证方法：对"不得改变行为"的重构，可在基线与改动的两个 git worktree 中临时关闭所有 `eslint-disable` 指令，分别运行 `node build/oxlint.ts` 并排序输出，两份约万条问题的清单**逐行 diff 后应完全一致**。这条流程把 lint 规则当作有严格测试标准的软件来对待。
Sources: [.eslint-plugin-local/AGENTS.md](.eslint-plugin-local/AGENTS.md#L18-L33)

## 执行入口与 CI 集成

全部防线通过 `package.json` 的脚本矩阵接入开发流程：

| 脚本 | 命令内容 | 时机 |
| --- | --- | --- |
| `precommit` | `node build/hygiene.ts` | git 提交前钩子 |
| `oxlint` | `node build/oxlint.ts` | 手动全量/增量 lint |
| `hygiene` | `pnpm run gulp hygiene` | 本地/CI hygiene 任务 |
| `valid-layers-check` | `layersChecker.ts && layersTypeCheck.ts` | CI 层检查 |
| `test-build-scripts` | `pnpm -C build run test` | CI 运行规则单测 |

Sources: [package.json](package.json#L26-L98)

`build/hygiene.ts` 是 pre-commit 阶段的聚合检查器，除 oxlint 外还执行版权头、缩进、Unicode 字符等 hygiene 过滤。其中 `checkNoNewJavaScriptFiles` 值得一提：它用 `git ls-files` 枚举全部已跟踪 JS 文件并与 `.eslint-allowed-javascript-files` 白名单比对，任何未登记的新 JS 文件直接报错并提示"需 CODEOWNERS 评审"——从仓库层面封死了"悄悄混入 JavaScript"的路径，与 `local/code-no-new-javascript-files` 规则形成规则内外的双保险。
Sources: [build/hygiene.ts](build/hygiene.ts#L37-L97)

CI 的增量优化由 `build/lib/changedFiles.ts` 承担：它定义了 `lintFullCheckPaths` 清单——`.eslint-plugin-local/`、`eslint.config.js` 读取的各清单文件、oxlint 转换与执行脚本等——**改动其中任何一个文件都会触发全仓库 lint**，因为它们影响所有文件的检查结果；反之普通源码改动只 lint 变更文件。类似地，`typeAwareLintFolders` 列出使用类型信息 lint 的扩展，改动其一即全量重检该扩展。
Sources: [build/lib/changedFiles.ts](build/lib/changedFiles.ts#L27-L62)

## 小结

VS Code 的质量守护体现了一个清晰的设计哲学：**架构约定必须可执行**。分层规则（`code-layering`）、精细依赖（`code-import-patterns`）、符号检查（`layersChecker`）与受限编译（`layersTypeCheck`）构成从廉价到昂贵、从语法到语义的完整梯度，每一层都精确兜住上一层的盲区；而"规则永不静默失效"的转换约定、RuleTester 单测、AGENTS.md 性能准则与全量触发清单，则保证这套防线本身也处于版本化管理与持续验证之下。

理解了静态防线的原理后，建议继续深入动态防线与工具链的其他环节：构建系统的整体入口见[构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng)，这些检查如何在流水线中编排见 [CI/CD 与发布流水线：Azure Pipelines 与多平台打包签名](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)，而 `code-no-sync-fs`、`code-must-use-super-dispose` 等规则背后的运行时约定可参考 [base 层：基础工具库、Disposable 生命周期与事件模型](9-base-ceng-ji-chu-gong-ju-ku-disposable-sheng-ming-zhou-qi-yu-shi-jian-mo-xing)。