VS Code 是一个"一份代码、多种宿主"的项目：同一套编辑器内核与工作台逻辑，需要在 Electron 桌面应用、纯浏览器（vscode.dev）、远程服务器、CLI 进程乃至 Web Worker 中运行。分层架构（base → platform → editor → workbench）解决的是"谁可以依赖谁"的问题，而本文聚焦与之**正交的另一个维度**：每个模块可以触碰哪些**宿主运行时 API**。这个维度被直接编码进了目录名——`common`、`browser`、`node`、`worker`、`electron-browser`、`electron-utility`、`electron-main`——并由构建期的类型检查与 ESLint 规则强制执行。理解这套约定，是读懂 `src/vs` 下任何模块目录结构的前提。

## 设计动机：环境轴与层级轴的正交

分层回答依赖方向，环境回答能力边界。一个 `platform/filesystem` 服务可能同时存在"浏览器实现"（基于 fetch/File System Access API）和"Node 实现"（基于 fs 模块），但两者共享同一套 `common` 目录中的接口定义与数据类型。VS Code 将这一模式固化为命名约定：每个模块内部按目标运行环境划分子目录，环境后缀即该目录代码可用的 API 白名单。

```mermaid
graph TD
    COM["common<br/>纯 JavaScript：类型、逻辑、算法"]
    BRO["browser<br/>DOM 与 Web API"]
    WRK["worker<br/>Web Worker API"]
    NOD["node<br/>Node.js API"]
    EBR["electron-browser<br/>DOM + 受限 Electron IPC"]
    EUT["electron-utility<br/>Electron 实用进程"]
    EMA["electron-main<br/>Electron 主进程"]

    COM --> BRO
    COM --> WRK
    COM --> NOD
    BRO --> EBR
    NOD --> EUT
    NOD --> EMA
    EUT --> EMA
```

上图每一条边都是一条**单向许可**：箭头源端环境可以导入箭头目标端环境的代码，反之禁止。这份许可表在仓库的规范文档中有权威定义：`common` 仅允许基础 JavaScript；`browser` 使用 Web/DOM API 且可依赖 `common`；`node` 使用 Node.js API 且可依赖 `common`；`electron-browser` 可依赖 `common` 与 `browser`；`electron-utility`（Electron 实用进程）可依赖 `common` 与 `node`；`electron-main`（Electron 主进程）可依赖 `common`、`node` 与 `electron-utility`。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L22-L33)

## 环境矩阵：七种目录后缀与依赖许可

规范文档定义了六种核心环境，工具链中还存在着第七种——`worker`（扩展宿主在浏览器构建中以 Web Worker 运行，见 `src/vs/workbench/api/worker/` 下的 extHost 代码，它出现在 lint 豁免清单中）。下表汇总了完整矩阵：

| 目录后缀 | 可用 API | 允许依赖 | 典型职责 |
|---------|---------|---------|---------|
| `common` | 仅基础 JavaScript | —（自身） | 接口定义、类型、纯逻辑 |
| `browser` | Web/DOM API | `common` | 浏览器端 UI 与服务实现 |
| `node` | Node.js API | `common` | 服务器/CLI 端服务实现 |
| `worker` | Web Worker API | `common`、`worker` | 浏览器端扩展宿主 |
| `electron-browser` | DOM + 受限 Electron IPC | `common`、`browser` | 桌面端渲染进程 |
| `electron-utility` | Electron 实用进程 | `common`、`node` | 共享进程等辅助进程 |
| `electron-main` | Electron 主进程 | `common`、`node`、`electron-utility` | 窗口与生命周期管理 |

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L26-L33) · [.eslint-plugin-local/code-import-patterns.ts](.eslint-plugin-local/code-import-patterns.ts#L141-L149)

值得注意的一个细节是 `electron-browser` 的定位：它拥有 DOM 能力但只被允许"受限的 Electron IPC"，因此它**不是**完整的 Node 环境。仓库中三个 preload 脚本（Electron 沙箱的 `preload.ts`、`preload-aux.ts` 与 browserView 的 preload）被明确排除在 electron-browser 类型检查之外，注释写明原因是它们"只能访问有限的 Node.js API"——这正说明环境后缀对应的是能力上限，而非运行位置的简单映射。

Sources: [tsconfig.electron-browser.json](build/checker/tsconfig.electron-browser.json#L15-L21) · [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L31)

## 目录命名结构：模块内的环境子目录

约定的物理形态是 `src/vs/{层}/{模块}/{环境}/` 三段式路径。以 `src/vs/platform/environment` 为例，其目录树为：

```
src/vs/platform/environment/
├── common/               # 接口与环境服务抽象
│   ├── environment.ts
│   └── environmentService.ts
├── node/                 # Node 实现：argv 解析、stdin、用户数据路径
│   ├── environmentService.ts
│   ├── userDataPath.ts
│   └── wait.ts
├── electron-main/        # Electron 主进程实现
│   └── environmentMainService.ts
└── test/{common,electron-main,node}/
```

同样的矩阵出现在 `src/vs/platform/request`（`common`/`node`/`electron-utility`）与 `src/vs/code`（`browser`/`electron-browser`/`electron-main`/`electron-utility`/`node`）中。`src/vs/code` 尤其值得一看：它是各环境的**入口目录**，目录名与环境后缀一一对应——`electron-main/main.ts` 是桌面应用主进程入口（该文件在 lint 同步 I/O 规则的豁免清单中被显式点名），`electron-utility/sharedProcess/sharedProcessMain.ts` 是共享进程入口，而 `browser/workbench/workbench.ts` 承载浏览器端工作台入口。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L37-L41) · [eslint.config.js](eslint.config.js#L138-L146) · [request.ts](src/vs/platform/request/common/request.ts#L12-L19)

## 入口文件如何装配环境变体

环境划分最终服务于"同一核心、多端装配"的构建产物。workbench 层提供三个入口文件：`workbench.common.main.ts` 装载所有环境共享的依赖，`workbench.desktop.main.ts` 与 `workbench.web.main.ts` 则只做环境特有部分的增量装配。桌面入口先导入 common 入口，再注册 `electron-browser` 目录下的原生服务实现（原生文本文件服务、文件对话框服务、工作区服务等）；浏览器入口同样先导入 common 入口，再注册 `browser` 目录下的对应实现。两个入口文件顶部都有同一句醒目注释："请把共享的导入加入 WORKBENCH.COMMON.MAIN.TS"——环境特有入口的职责被刻意压缩到"注册差异"这一件事上。

```mermaid
graph LR
    CMM["workbench.common.main.ts<br/>共享部件与服务注册"] --> DESK["workbench.desktop.main.ts"]
    CMM --> WEB["workbench.web.main.ts"]
    DESK -->|"导入 electron-browser 实现"| N1["nativeTextFileService<br/>fileDialogService(原生)"]
    WEB -->|"导入 browser 实现"| N2["browserTextFileService<br/>fileDialogService(浏览器)"]
```

Sources: [workbench.desktop.main.ts](src/vs/workbench/workbench.desktop.main.ts#L7-L40) · [workbench.web.main.ts](src/vs/workbench/workbench.web.main.ts#L14-L32) · [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L49-L55)

这一装配机制与依赖注入体系配合：接口与其装饰器标识定义在 `common`，各环境入口通过 `registerSingleton` 把具体实现绑定到同一接口上。以 `IRequestService` 为例——`createDecorator` 声明与接口契约位于 `platform/request/common/request.ts`，而 `node/requestService.ts` 与 `electron-utility/requestService.ts` 提供各自宿主下的实现，消费方永远只面向 `common` 中的接口编程。

Sources: [request.ts](src/vs/platform/request/common/request.ts#L19-L60) · [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L57-L69)

## 强制机制一：分环境 tsconfig 类型检查

约定若不强制，便会退化为注释。第一道防线是 `build/checker/` 下的六个独立 tsconfig 工程：每个环境只以它**真实拥有**的类型库（`lib`）编译它**真实包含**的目录。`tsconfig.browser.json` 的 lib 为 ES2024 + DOM + DOM.Iterable，且 include 仅覆盖 `common` 与 `browser` 目录；`tsconfig.node.json` 没有 DOM，取而代之的是 `"types": ["node"]`，include 覆盖 `common` 与 `node`；`tsconfig.worker.json` 使用 WebWorker 系 lib。任何文件调用了超出其环境的 API，都会在这套配置下编译失败。

| 检查工程 | lib / types | include 的目录 | 继承自 |
|---------|------------|---------------|-------|
| tsconfig.browser.json | ES2024 + DOM | `common`、`browser` | src/tsconfig.base.json |
| tsconfig.worker.json | ES2024 + WebWorker | `common`、`worker` | src/tsconfig.base.json |
| tsconfig.node.json | ES2024 + @types/node | `common`、`node` | src/tsconfig.base.json |
| tsconfig.electron-browser.json | 继承 browser（DOM） | `common`、`browser`、`electron-browser` | tsconfig.browser.json |
| tsconfig.electron-utility.json | 继承 node | `common`、`node`、`electron-utility` | tsconfig.node.json |
| tsconfig.electron-main.json | 继承 node | `common`、`node`、`electron-main` | tsconfig.node.json |

Sources: [tsconfig.browser.json](build/checker/tsconfig.browser.json#L3-L25) · [tsconfig.node.json](build/checker/tsconfig.node.json#L3-L23) · [tsconfig.worker.json](build/checker/tsconfig.worker.json#L3-L24)

继承链刻意复刻了环境依赖图：`electron-browser extends browser`、`electron-utility extends node`、`electron-main extends node`，从而上层环境自动获得下层环境的 lib 能力。这些工程由 `layersTypeCheck.ts` 驱动：它将六个项目作为独立 tsc 子进程并行执行，并基于可用内存动态限流（单个项目峰值约 3.5GB，脚本按剩余内存决定并发度），任一项目失败即以非零码退出。整个检查通过 `package.json` 中的 `valid-layers-check` 脚本一键触发，同时运行类型检查器与下文将介绍的越界类型检查器。

Sources: [tsconfig.electron-browser.json](build/checker/tsconfig.electron-browser.json#L1-L4) · [layersTypeCheck.ts](build/checker/layersTypeCheck.ts#L12-L55) · [package.json](package.json#L83)

## 强制机制二：越界类型与危险 IPC 的静态规则

tsconfig 只能检查"API 能力"，无法表达"语义归属"。第二道防线 `layersChecker.ts` 弥补这一点：它维护一份 `NATIVE_TYPES` 列表——`NativeParsedArgs`、`INativeEnvironmentService`、`IMainProcessService` 等只在原生环境有意义的类型——并规定 `**/vs/**/common/**`、`**/vs/**/worker/**`、`**/vs/**/browser/**` 中的任何文件都**不得引用**这些类型。换言之，即便某个类型在 TypeScript 层面可解析，只要它的语义属于原生环境，浏览器与 common 代码就必须通过抽象接口间接使用，而不能直接 import 类型本身。规则还内置了少量豁免（如定义这些类型的源头文件自身）。

这份检查器同时守护另一条红线：`electron-main` 与 `electron-utility` 目录中禁止直接引用 `ipcMain`，必须改用 `validatedIpcMain` 包装器，从类型层面堵住未校验的 IPC 注册。文件头部注释说明了它的定位："大多数层级检查已由 tsconfig.<layer>.json 完成"，它是残余规则（disallowedTypes / disallowed identifiers）的兜底执行者。

Sources: [layersChecker.ts](build/checker/layersChecker.ts#L11-L34) · [layersChecker.ts](build/checker/layersChecker.ts#L74-L99)

## 强制机制三：code-import-patterns 的层模板与模块白名单

第三道防线在 lint 期运行。`code-import-patterns` 规则将七种环境编码为 `layerRules` 依赖集（与前文许可表完全一致），并提供了两个关键机制。其一是 **`/~` 模板展开**：在配置中书写 `src/vs/base/~`，规则会展开为 14 条独立规则（7 种环境各生成主规则与 test 规则各一条），同时把限制项中的 `/~` 替换为该环境允许的依赖后缀通配——例如 `vs/base/~` 对 browser 展开为 `vs/base/{common,browser}/**`，对 node 展开为 `vs/base/{common,node}/**`。这意味着跨层导入约束只需维护一份配置：

```js
// target 与 restrictions 中的 /~ 均会被逐层展开
{ 'target': 'src/vs/base/~', 'restrictions': ['vs/base/~'] }
{ 'target': 'src/vs/base/parts/*/~', 'restrictions': ['vs/base/~', 'vs/base/parts/*/~'] }
// layer 选项：不依赖目录推导，显式声明单文件的环境
{ 'target': 'src/vs/platform/agentHost/node/diffWorkerMain.ts', 'layer': 'node', 'restrictions': [...] }
```

Sources: [.eslint-plugin-local/code-import-patterns.ts](.eslint-plugin-local/code-import-patterns.ts#L141-L149) · [.eslint-plugin-local/code-import-patterns.ts](.eslint-plugin-local/code-import-patterns.ts#L178-L228) · [eslint.config.js](eslint.config.js#L1600-L1650)

其二是**按环境能力划分的 npm 模块白名单**。配置通过 `when` 条件声明"具备某能力的所有环境共享这些允许项"：`hasNode` 条件覆盖 node、electron-utility、electron-main 三层，白名单包含 `fs`、`child_process`、`node-pty`、`@vscode/ripgrep-universal` 等 Node 生态模块；`hasElectron` 条件覆盖 electron-utility 与 electron-main，仅允许 `electron` 模块；`hasBrowser` 目前为空表——浏览器层不允许任何 npm 运行时依赖；`test` 条件则向所有 test 目录追加 `assert`、`sinon`。注意白名单中的一条显式反例注释：`'path'` 模块被禁止，代码必须改用 `src/vs/base/common/path.ts` 的跨环境实现。

Sources: [eslint.config.js](eslint.config.js#L1497-L1599) · [.eslint-plugin-local/code-import-patterns.ts](.eslint-plugin-local/code-import-patterns.ts#L51-L68)

该规则还顺带守护 ESM 迁移的两条纪律：`src/vs` 下的相对导入必须以 `.js` 或 `.css` 结尾，且禁止 `vs/...` 形式的绝对导入（两者分别报 `badExtension` 与 `badAbsolute`）；而任何被该配置块覆盖却未匹配到任何 target 的文件都会收到 `badFilename` 提示——即 `src/**/*.ts` 中的每个文件都必须被某条导入模式规则覆盖，不存在"逃逸区"。与之互补的姊妹规则 `code-layering` 则把环境目录名直接当作"层"使用：`eslint.config.js` 中的 `codeLayers` 映射表（`common: []`、`node: ['common']`、`electron-main: ['common','node','electron-utility']`……）驱动它按"最近的祖先目录名"判定文件所属环境并检查导入方向。

Sources: [.eslint-plugin-local/code-import-patterns.ts](.eslint-plugin-local/code-import-patterns.ts#L273-L312) · [eslint.config.js](eslint.config.js#L27-L35) · [.eslint-plugin-local/code-layering.ts](.eslint-plugin-local/code-layering.ts#L23-L38)

## 实践指引：新文件应该放在哪个环境

将前述约定收敛为一张决策表。为模块新增文件时，按"最小能力原则"从上往下匹配——能用更低的环境就不要借用更高的，否则该模块会失去在更低环境复用的资格：

| 你的代码需要 | 应放入 | 理由 |
|------------|-------|------|
| 类型、接口、纯算法 | `common` | 唯一全环境可复用的位置；服务契约的法定居所 |
| DOM 渲染、浏览器事件 | `browser` | Web 构建（vscode.dev）可运行的上限 |
| fs、子进程、Node 模块 | `node` | 服务器/CLI 构建的上限 |
| 原生窗口、对话框、原生菜单 | `electron-browser` | 桌面渲染进程：DOM + 受限 IPC |
| 共享进程、独立辅助进程逻辑 | `electron-utility` | 完整 Node 能力 + Electron 进程身份，但不触碰窗口 |
| BrowserWindow、应用生命周期 | `electron-main` | 唯一拥有完整 Electron 控制权的环境 |

最常见的违规模式是"类型泄漏"：在 `common` 或 `browser` 代码中直接 import 了 `NATIVE_TYPES` 列表中的原生类型，`valid-layers-check` 会立即失败。正确做法是把服务抽象（接口 + `createDecorator`）留在 `common`，将依赖原生 API 的实现下沉到对应环境目录，再由各入口文件装配。若你在为某个独立文件开发而非整个模块，也可以像 `diffWorkerMain.ts` 那样通过 `layer` 选项显式声明环境归属。

Sources: [layersChecker.ts](build/checker/layersChecker.ts#L24-L34) · [eslint.config.js](eslint.config.js#L1641-L1650) · [package.json](package.json#L83)

## 延伸阅读

环境划分与多个主题深度耦合，建议按以下顺序继续探索：先通过[分层架构总览](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)理解环境轴依附的层级骨架，再进入[依赖注入体系](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce)观察接口如何跨环境绑定实现；想深入了解本文反复出现的 lint 机制，请阅读[代码质量守护：自定义 ESLint 规则与分层依赖检查器](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)；electron-main/utility 进程的具体协作模式见[进程模型与 IPC](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng)，而 node 环境在服务端形态下的完整应用则是[远程开发架构](28-yuan-cheng-kai-fa-jia-gou-server-ceng-yu-remote-yun-xing-shi)的主题。