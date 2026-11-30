本文是 VS Code 核心架构的地图页。`src/vs/` 下的全部核心代码被划分为七个有序的**纵向层**，每个目录又归属于某个**目标运行环境**（横向维度）。理解这两条坐标轴，是读懂本仓库任何一块代码的前提：当你打开任意一个 `.ts` 文件时，它的"位置"本身就声明了它能依赖什么、不能依赖什么，以及它将来会被打包进哪一种产物（桌面端、浏览器端、远程服务器或移动端）。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L6-L12)

## 一张图看懂：双坐标轴架构模型

在深入细节之前，先建立整体心智模型。**纵向**是依赖方向——七层严格自上而下单向依赖，禁止任何反向引用；**横向**是运行环境——每层内部用 `common`、`browser`、`node`、`electron-*` 目录声明 API 边界。下图展示纵向堆叠（箭头表示"允许依赖"），每个方框内的标注示意该层内部的横向环境划分：

```mermaid
flowchart TD
    subgraph TIER5["入口与顶层组装"]
        CODE["code · 桌面应用入口<br/>electron-main / node(CLI) / sharedProcess"]
        SERVER["server · 远程开发服务端<br/>node"]
        SESSIONS["sessions · Agent 会话窗口<br/>browser / common / electron-browser"]
    end
    subgraph TIER4["workbench · 完整工作台"]
        W["api（扩展 API）/ services（核心服务）/<br/>contrib（功能贡献）/ browser + common + electron-browser"]
    end
    subgraph TIER3["editor · Monaco 编辑器内核"]
        E["common / browser / standalone / contrib<br/>（禁用 node 与 electron-* API）"]
    end
    subgraph TIER2["platform · 平台服务层"]
        P["80+ 服务目录（files、log、telemetry…）<br/>每目录内按 common/node/browser 再分"]
    end
    subgraph TIER1["base · 基础工具库"]
        B["common / browser / node /<br/>parts（ipc、sandbox、contextmenu…）"]
    end
    CODE -- "主进程组装 base+platform；<br/>渲染窗口加载 workbench 入口" --> W
    SESSIONS --> W
    SERVER --> P
    W --> E
    E --> P
    P --> B
```

这张图对应仓库中的权威规范：`src/vs/` 被划分为有序的层，**每层只允许 import 其下方的层**，顺序为 base → platform → editor → workbench → code / server / sessions。其中 sessions 是唯一被明确标注"可以引用 workbench 及以下所有层，但 workbench 绝不允许反向引用 sessions"的层。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L12-L20)

## 七个纵向层：定义与职责

七个层各有清晰的单一句职。下表汇总了规范文档中的定义、对应的实际目录，以及它们在整个体系中的角色：

| 层 | 目录 | 职责 | 关键约束 |
|---|---|---|---|
| **base** | `src/vs/base/` | 通用工具库与 UI 构件（含 `parts/` 子模块：ipc、sandbox、contextmenu、request、storage） | 不依赖任何服务 |
| **platform** | `src/vs/platform/` | 服务注入支持与跨层共享的基础服务（约 80 个服务目录） | 只能依赖 base |
| **editor** | `src/vs/editor/` | Monaco 编辑器内核 | 禁止使用 `node` 或 `electron-*` API |
| **workbench** | `src/vs/workbench/` | 完整的 VS Code 工作台：面板、视图与框架 | 只能依赖以上三层 |
| **code** | `src/vs/code/` | 桌面应用入口（Electron 主进程、共享进程、CLI） | 作为组装点存在 |
| **server** | `src/vs/server/` | 远程开发的服务端入口 | 仅含 `node/` 环境 |
| **sessions** | `src/vs/sessions/` | Agent Sessions（Agents 窗口） | 可引用 workbench 及以下；workbench 不可引用 sessions |

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L14-L20)

base 层的 `parts/` 子目录值得单独留意——`contextmenu`、`ipc`、`request`、`sandbox`、`storage` 这五个子模块是 base 中相对独立的"预制件"，例如 `base/parts/ipc` 提供了贯穿全部进程间通信的底层通道实现。这一结构在目录树中可以直接验证。

Sources: [get_dir_structure: src/vs/base/parts](src/vs/base/parts)

platform 层则是服务密度最高的一层：从 `files`、`log`、`telemetry`、`configuration` 这类基础设施服务，到 `terminal`、`chat`、`mcp` 等功能域服务，每个目录都以"接口定义（common）+ 多环境实现"的固定模式组织。服务如何通过装饰器构造函数注入并被消费，将在后续页面展开（见文末阅读路径）。

Sources: [get_dir_structure: src/vs/platform](src/vs/platform)

workbench 层内部有独立的组织约定：`common|browser|electron-browser` 是最小工作台内核，`api/` 提供 `vscode.d.ts` 的 API 实现，`services/` 是非贡献项专属的核心服务，`contrib/` 则按功能划分贡献代码。贡献规则同样严格：contrib 外部不得依赖 contrib 内部；每个贡献有唯一的 `.contribution.ts` 入口；跨贡献依赖必须走统一的公共 API 文件，绝不允许深入他人内部实现。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L35-L47)

## 分层不是口头约定：三重机器强制机制

VS Code 最值得学习的经验是：**分层规则由工具链强制执行，而非依靠 Code Review 的自觉**。仓库中存在三道互相补位的防线。

### 第一道：ESLint 的 `code-import-patterns` 规则（纵向层）

`eslint.config.js` 中为每个纵向层声明了 `target` 与 `restrictions` 白名单。例如 base 层只能引用自己，platform 层的引用范围是 base 与 parts 加自身，editor 层在此之上加入 editor 自身，workbench 层再叠加 workbench、services 与 contrib。这种"累积式白名单"结构正是分层模型在配置中的直接投影：

```javascript
{ 'target': 'src/vs/base/~',
  'restrictions': ['vs/base/~'] },
{ 'target': 'src/vs/platform/*/~',
  'restrictions': ['vs/base/~', 'vs/base/parts/*/~', 'vs/platform/*/~'] },
{ 'target': 'src/vs/editor/~',
  'restrictions': ['vs/base/~', 'vs/base/parts/*/~', 'vs/platform/*/~', 'vs/editor/~'] },
{ 'target': 'src/vs/workbench/~',
  'restrictions': ['vs/base/~', ..., 'vs/editor/contrib/*/~', 'vs/workbench/~',
                   'vs/workbench/services/*/~'] },
```

Sources: [eslint.config.js](eslint.config.js#L1628-L1792)

值得注意的两个例外白名单：`workbench.common.main.ts` 作为入口文件，额外允许引用 `vs/workbench/contrib/sessions/providers/*` 与 `vs/sessions/sessions.core.main.js`——这说明**只有入口点被授予跨贡献、跨层组装的特权**；而 `src/` 根目录下的引导文件（`main.ts`、`server-main.ts`、`bootstrap-*.ts` 等）作为最外层组装点，只被允许引用各层的 `common/node` 环境与 Node.js 内置模块，绝不进入 UI 层。

Sources: [eslint.config.js](eslint.config.js#L2003-L2019) ； [eslint.config.js](eslint.config.js#L2093-L2100)

### 第二道：ESLint 的 `code-layering` 规则（横向环境）

纵向层之外，横向的运行环境顺序也有一条同名规则守护。`eslint.config.js` 顶部定义了 `codeLayers` 映射表——每个环境目录名映射到它允许引用的下层环境，并被注册为 `local/code-layering` 规则：

```javascript
// The layers of `local/code-layering`: each folder name maps to the layers it may import, besides its own.
const codeLayers = {
    'common': [],
    'node': ['common'],
    'browser': ['common'],
    'electron-browser': ['common', 'browser'],
    'electron-utility': ['common', 'node'],
    'electron-main': ['common', 'node', 'electron-utility'],
};
```

Sources: [eslint.config.js](eslint.config.js#L27-L35) ； [eslint.config.js](eslint.config.js#L108)

规则实现位于 `.eslint-plugin-local/code-layering.ts`：它根据当前文件路径定位所属环境层，计算"允许集合 = 自身 + 映射表条目"，再逐条检查 import 语句，一旦命中禁止集合即报出 `layerbreaker` 错误。规则同时覆盖静态 import、动态 `import()` 与 `require()` 三种引用形态，杜绝绕过。

Sources: [.eslint-plugin-local/code-layering.ts](.eslint-plugin-local/code-layering.ts#L29-L46) ； [.eslint-plugin-local/code-layering.ts](.eslint-plugin-local/code-layering.ts#L76-L86)

### 第三道：构建期 TypeScript 检查器

前两道防线拦截**模块引用**，第三道防线拦截**类型使用**。`build/checker/layersChecker.ts` 是一个自定义 TS 检查器，专门防止 `common` 层使用只在原生环境存在的类型（如 `INativeHostService`、`IMainProcessService`），其注释明确指出"大多数层检查已由 tsconfig.\*.json 文件完成"——即 `build/checker/` 下的 `tsconfig.browser.json`、`tsconfig.electron-main.json` 等六个配置各自以受限的 lib 集合编译对应环境，让 API 误用在编译期就暴露。

Sources: [build/checker/layersChecker.ts](build/checker/layersChecker.ts#L18-L34) ； [build/checker/layersChecker.ts](build/checker/layersChecker.ts#L74-L78) ； [get_dir_structure: build/checker](build/checker)

## 横向维度：目标运行环境划分

纵向层回答"能依赖哪些层"，横向环境回答"能调用哪些 API"。每个层内部的标准目录约定如下表：

| 目录 | 可用 API | 允许引用 |
|---|---|---|
| `common` | 仅基础 JavaScript | — |
| `browser` | Web/DOM API | `common` |
| `node` | Node.js API | `common` |
| `electron-browser` | 浏览器 API + 受限 Electron IPC | `common`、`browser` |
| `electron-utility` | Electron 实用进程 | `common`、`node` |
| `electron-main` | Electron 主进程 | `common`、`node`、`electron-utility` |

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L24-L33)

把这张表画成依赖图，可以看到它是一个**双分支汇聚结构**：`browser` 分支面向渲染端（最终汇入 electron-browser），`node` 分支面向进程端（汇入 electron-utility 与 electron-main），而 `common` 是两支共享的最大公约数。这也解释了为什么"纯逻辑"代码应当写进 `common`——它同时获得两个分支的复用资格：

```mermaid
flowchart LR
    COMMON["common<br/>纯 JS，最大复用"] 
    BR["browser<br/>DOM API"] --> COMMON
    NODE["node<br/>Node.js API"] --> COMMON
    EBR["electron-browser<br/>受限 Electron IPC"] --> BR
    EU["electron-utility<br/>实用进程"] --> NODE
    EM["electron-main<br/>Electron 主进程"] --> EU
    EM -.-> NODE
```

Sources: [eslint.config.js](eslint.config.js#L27-L35)

这一维度将在专页中深入展开：[目标运行环境划分：common、browser、node 与 electron-\* 目录约定](6-mu-biao-yun-xing-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding)。

## 入口点与组装：层如何变成运行中的程序

分层是静态约束，程序是动态实体——把两者连接起来的是一组**入口点文件**。规范明确："只有被入口点文件引用的代码才会被加载"，workbench 的三个入口分别对应共享依赖（`workbench.common.main.ts`）、桌面专属（`workbench.desktop.main.ts`）与 Web 专属（`workbench.web.main.ts`）。

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L49-L55)

从进程视角观察，整个产品的启动链路如下（箭头表示"引导/加载"关系）：

```mermaid
flowchart TD
    subgraph P1["Electron 主进程（桌面）"]
        M1["src/main.ts<br/>enableNodeCompileCache"] --> M2["src/mainImpl.ts<br/>沙箱/路径/NLS/crashReporter"]
        M2 --> C1["vs/code/electron-main/main.ts + app.ts<br/>DI 组装 base+platform 服务"]
    end
    subgraph P2["渲染进程窗口（桌面）"]
        R1["vs/code/electron-browser/<br/>workbench/workbench.ts"] -- "动态加载" --> R2["workbench.desktop.main.js"]
    end
    subgraph P3["浏览器窗口"]
        R3["vs/code/browser/workbench/workbench.ts"] --> R4["workbench.web.main.internal.ts"]
    end
    R2 --> W1["workbench.common.main.ts<br/>editor.all.js + 各 contrib"]
    R4 --> W1
    subgraph P4["远程服务器进程"]
        S1["src/server-main.ts<br/>HTTP 服务器"] --> S2["vs/server/node/<br/>remoteExtensionHostAgentServer.ts"]
    end
    subgraph P5["Agents 窗口"]
        A1["sessions.desktop.main.ts /<br/>sessions.web.main.ts"] --> A2["sessions.common.main.ts"]
    end
```

桌面主进程的引导从仓库根部的 `src/main.ts` 开始，它仅启用 Node 编译缓存后动态导入 `src/mainImpl.ts`；后者完成沙箱开关、用户数据路径、崩溃报告、协议注册等 Electron 全局配置，随后才进入 `vs/code` 层。

Sources: [src/main.ts](src/main.ts#L10-L13) ； [src/mainImpl.ts](src/mainImpl.ts#L10-L23)

`vs/code/electron-main/main.ts` 是主进程的组装点：通篇 import 只有 `base`、`base/parts` 与 `platform`（以及 electron 原生模块），通过 `InstantiationService`/`ServiceCollection` 实例化 `CodeApplication`——这正是"入口层只做组装、不做业务"的直接证据（该文件中不存在任何 `workbench` 引用）。

Sources: [src/vs/code/electron-main/main.ts](src/vs/code/electron-main/main.ts#L6-L60)

渲染进程窗口由 `vs/code/electron-browser/workbench/workbench.ts` 承载：它声明 `IDesktopMain` 类型指向 workbench 层的 `desktop.main.js`，并在运行时通过 URL 动态加载 `workbench.desktop.main.js`（开发模式下是相对路径，产品构建下是完整 URL）。Web 版则由 `vs/code/browser/workbench/workbench.ts` 直接导入 `workbench.web.main.internal.js`，走纯浏览器链路。

Sources: [src/vs/code/electron-browser/workbench/workbench.ts](src/vs/code/electron-browser/workbench/workbench.ts#L20) ； [src/vs/code/electron-browser/workbench/workbench.ts](src/vs/code/electron-browser/workbench/workbench.ts#L513-L515) ； [src/vs/code/browser/workbench/workbench.ts](src/vs/code/browser/workbench/workbench.ts#L24)

`workbench.common.main.ts` 则展示了"入口点拥有组装特权"的实例：它首先导入 `editor.all.js` 注册编辑器全体贡献点，随后成批导入 workbench 的 actions 与 API 扩展点（如菜单、配置扩展点）——这些跨贡献的批量引用只允许出现在入口文件中。

Sources: [src/vs/workbench/workbench.common.main.ts](src/vs/workbench/workbench.common.main.ts#L6-L40)

远程开发链路的入口在 `src/server-main.ts`：它先完成参数解析与许可证检查，随后创建 Node.js HTTP 服务器，将请求与 WebSocket 升级事件全部委托给 `vs/server/node/remoteExtensionHostAgentServer.ts` 实现的 `IServerAPI`。注意 server 层目录下全部代码位于 `node/` 环境——远程服务端不存在浏览器形态。

Sources: [src/server-main.ts](src/server-main.ts#L13) ； [src/server-main.ts](src/server-main.ts#L100-L156)

## sessions 层：叠在 workbench 之上的新顶层

`sessions` 层实现了 **Agents 窗口**（Agent Sessions），是当前架构中最年轻的顶层。规范只用了两句话概括它的定位：`vs/sessions` 可以引用 `vs/workbench` 及以下所有层；`vs/workbench` 绝不允许引用 `vs/sessions`。这个单向阀保证了 Agent 窗口可以最大化复用整个工作台，而工作台完全不知道它的存在。

Sources: [src/vs/sessions/README.md](src/vs/sessions/README.md#L8-L10) ； [src/vs/sessions/README.md](src/vs/sessions/README.md#L55-L61)

sessions 层内部还有一套**自己的四级子分层**（由 `local/code-import-patterns` 的独立 restrictions 条目强制）：

| 子层 | 路径 | 权限 |
|---|---|---|
| 核心 | `sessions/{browser,common,electron-browser}` | 可引用 workbench（含共享 sessions 代码）与 `sessions/services`，禁止引用 contrib |
| 服务 | `sessions/services/*/{browser,common}` | 核心权限 + 兄弟服务 + `workbench/contrib/*`，禁止引用 contrib |
| 贡献 | `sessions/contrib/*`（chat、sessions、changes 等） | 服务权限 + 兄弟贡献，**禁止引用 providers** |
| 提供者 | `sessions/contrib/providers/*`（agentHost、copilotChatSessions、remoteAgentHost） | 最宽：可引用一切，包括兄弟提供者 |

Sources: [src/vs/sessions/LAYERS.md](src/vs/sessions/LAYERS.md#L11-L40) ； [eslint.config.js](eslint.config.js#L2284-L2297)

这条链的终点有一个被反复强调的**关键约束**：`contrib/* ──✕──▶ contrib/providers/*`——非提供者贡献严禁 import 提供者代码。若提供者暴露的符号被普通贡献需要，必须把它下沉到 `services/`、`common/` 或共享 contrib 模块。反向则完全放行：提供者可以引用非提供者贡献与兄弟提供者。

Sources: [src/vs/sessions/LAYERS.md](src/vs/sessions/LAYERS.md#L135-L143)

另一个结构性细节是**共享代码的安家位置**：跨窗口复用的 Sessions 模型、Services part 框架与提供者契约被特意放在 `vs/workbench/services/sessions/`、`vs/workbench/browser/parts/sessions/`、`vs/workbench/contrib/sessions/` 等处，以便普通编辑器窗口也能承载 Sessions UI；这些代码遵循 workbench 规则、永不反向引用 `vs/sessions`，且不在模块顶层注册任何东西——所有注册都由 sessions 层的入口完成。

Sources: [src/vs/sessions/LAYERS.md](src/vs/sessions/LAYERS.md#L126-L135)

sessions 层的完整剖析（含移动端打包边界）见专页：[sessions 层：Agent 会话窗口与移动端代码边界](13-sessions-ceng-agent-hui-hua-chuang-kou-yu-yi-dong-duan-dai-ma-bian-jie)。

## editor 层的特殊地位：可独立发行

editor 层有一个其他层不具备的属性：它同时是 **Monaco 编辑器**的源代码，可独立于 VS Code 发布。`editor.api.ts` 通过 `createMonacoBaseAPI`/`createMonacoEditorAPI`/`createMonacoLanguagesAPI` 组装出对外 API 并导出 `Emitter`、`Position`、`Range` 等公共类型；配套的 `editor.main.ts`、`editor.all.ts` 与 `editor.worker.start.ts` 分别承担完整版组装、贡献点注册与 Web Worker 启动。这也解释了分层规范中 editor 层"禁止 node/electron-\* API"的由来——它必须在纯浏览器环境中自洽。

Sources: [src/vs/editor/editor.api.ts](src/vs/editor/editor.api.ts#L6-L25) ； [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L16)

## 分层架构速查：多层对比

最后用一张多维对比表收拢全貌，便于回查：

| 维度 | base | platform | editor | workbench | code | server | sessions |
|---|---|---|---|---|---|---|---|
| 核心职责 | 工具库与 UI 构件 | 服务定义/注入 | Monaco 内核 | 工作台框架与功能 | 桌面入口组装 | 远程服务端 | Agents 窗口 |
| 可依赖层 | 无 | base | base、platform | 以上全部 + 自身 | base、platform（主进程）+ 加载 workbench | base、platform | workbench 及以下全部 |
| 典型环境目录 | common/browser/node | 全部六种 | common/browser/standalone | 全部六种 | electron-main/node/electron-utility/browser | 仅 node | browser/common/electron-browser |
| 内部再分层 | parts/ 子模块 | 服务目录模式 | contrib + standalone | api/services/contrib | 进程对应子目录 | node/test | core → services → contrib → providers |
| 被谁引用 | 全部 | editor 及以上 | workbench 及以上 | code 窗口、sessions | 进程引导 | CLI 与产品部署 | 独立窗口入口 |

Sources: [.github/instructions/source-code-organization.instructions.md](.github/instructions/source-code-organization.instructions.md#L14-L33) ； [src/vs/sessions/LAYERS.md](src/vs/sessions/LAYERS.md#L45-L77)

## 延伸阅读路径

本文是"架构设计"章节的总纲，建议按以下顺序深入各专页，与本文的双坐标轴模型一一呼应：

1. **横向维度深化**：[目标运行环境划分：common、browser、node 与 electron-\* 目录约定](6-mu-biao-yun-xing-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding)
2. **platform 层的服务机制**：[依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce) 与 [功能贡献模型：workbench/contrib 与注册表扩展点](8-gong-neng-gong-xian-mo-xing-workbench-contrib-yu-zhu-ce-biao-kuo-zhan-dian)
3. **逐层剖析**：[base 层：基础工具库、Disposable 生命周期与事件模型](9-base-ceng-ji-chu-gong-ju-ku-disposable-sheng-ming-zhou-qi-yu-shi-jian-mo-xing) → [platform 层：平台服务全景与 IPC 通信基础设施](10-platform-ceng-ping-tai-fu-wu-quan-jing-yu-ipc-tong-xin-ji-chu-she-shi) → [editor 层：Monaco 编辑器内核与独立发行版构建](11-editor-ceng-monaco-bian-ji-qi-nei-he-yu-du-li-fa-xing-ban-gou-jian) → [workbench UI 框架：布局体系、部件与视图组件](12-workbench-ui-kuang-jia-bu-ju-ti-xi-bu-jian-yu-shi-tu-zu-jian)
4. **守护机制的实现**：[代码质量守护：自定义 ESLint 规则与分层依赖检查器](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)
5. **进程与远程专题**：[进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng) 与 [远程开发架构：server 层与 remote 运行时](28-yuan-cheng-kai-fa-jia-gou-server-ceng-yu-remote-yun-xing-shi)