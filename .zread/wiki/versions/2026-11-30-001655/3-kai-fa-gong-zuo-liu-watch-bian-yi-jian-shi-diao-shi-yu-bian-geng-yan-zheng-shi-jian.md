Code - OSS 仓库体量庞大：`src/vs` 下的核心代码、`extensions/` 下的内置扩展、`extensions/copilot` 都需要在本地频繁编译与调试。本仓库为此准备了一套成熟的开发工作流：用 `pnpm run watch` 保持增量编译、用 VS Code 内置的 `launch.json` 一键调试各个进程、用分层测试脚本验证变更。本文面向初次接触本仓库的开发者，带你走通"修改代码 → 观察编译 → 运行调试 → 验证测试"的完整循环。

## 一个完整的开发循环

在 VS Code 源码仓库中，日常开发遵循一个固定的循环：你在编辑器中修改 TypeScript 源文件；后台的 watch 进程监听文件变化，将快速转译后的 JavaScript 输出到 `out/` 目录；随后你运行（或调试启动）`Code - OSS`，新代码立即生效；最后通过单元测试与静态检查确认变更没有破坏其他部分。理解这个循环是参与本仓库一切开发工作的前提。

官方文档明确将"开发工作流，包括调试和运行测试"列为贡献者需要掌握的核心内容之一，本节之后的各小节将逐一拆解这条链路上的每个环节。

```mermaid
flowchart LR
    A[修改 .ts 源文件] --> B[watch 增量转译<br/>esbuild → out/]
    B --> C[类型检查<br/>tsgo noEmit]
    C --> D[运行 Code - OSS<br/>scripts/code.bat]
    D --> E{是否需要断点?}
    E -- 是 --> F[F5 复合调试<br/>attach 各进程]
    E -- 否 --> G[直接观察行为]
    F --> H[变更验证]
    G --> H
    H --> I[单元测试<br/>scripts/test.bat]
    I --> J[静态检查<br/>hygiene + typecheck]
    J --> K{通过?}
    K -- 否 --> A
    K -- 是 --> L[准备提交]
```

Sources: [README.md](README.md#L29-L34), [package.json](package.json#L20-L113)

## 理解 watch：四条并行监视轨道

根目录 `package.json` 中的 `watch` 脚本是整个增量编译体系的总入口，它通过 `npm-run-all2 -lp` 并行启动四个子任务，`-l` 参数会在终端中为每条轨道的输出添加标签，`-p` 参数让它们同时运行。这意味着你只需要敲一条命令，核心代码转译、核心类型检查、内置扩展编译、Copilot 扩展编译就全部进入监视状态。

在终端执行 `pnpm run watch` 是最直接的方式；四条轨道的职责划分如下表所示：

| 轨道脚本 | 底层命令 | 职责范围 |
|---|---|---|
| `watch-client-transpile` | `node build/next/index.ts transpile --watch` | `src/vs` 核心代码 → 快速转译到 `out/` |
| `watch-client` | `pnpm run gulp watch-client` | 核心类型检查、API 提案名、扩展点名称、codicons 图标 |
| `watch-extensions` | `pnpm run gulp watch-extensions watch-extension-media` | `extensions/` 下全部内置扩展 |
| `watch-copilot` | `pnpm -C extensions/copilot run watch` | Copilot 扩展单独编译 |

如果只想监视其中一部分，也有对应的单轨道脚本，例如只转译核心的 `watch-client-transpile`、只编译扩展的 `watch-extensions`，它们都可独立运行。

Sources: [package.json](package.json#L44-L68)

### 双轨机制：为什么转译与类型检查要分开

`watch` 体系最重要的设计是"快速产出"与"严格校验"分离。Gulp 任务 `watch-client` 并不重新编译代码，而是并行执行多个监视子任务：`watchTypeCheckTask('src')` 使用 tsgo（TypeScript 的原生实现）以 `noEmit` 模式持续做类型检查——它只报类型错误、不产出文件；同时 `watchApiProposalNamesTask`、`watchExtensionPointNamesTask`、`watchCodiconsTask` 等任务监视着 API 提案名清单、扩展点注册表和图标字体这些派生文件。而真正产出可运行 JavaScript 的快速通道由 esbuild 承担（`watch-client-transpile`），二者各司其职。

这种设计的价值在于：你在编辑器里保存文件后，几秒内就能在 `out/` 目录看到最新的 JavaScript（可以立刻运行验证），而类型错误会在稍后由类型检查轨道陆续浮出，不会阻塞你的运行尝试。一次性编译任务 `compile` 也遵循同样的双轨结构——esbuild 转译与 `spawnTsgo` 类型检查通过 `Promise.all` 并行执行。

```mermaid
flowchart TB
    subgraph watch ["pnpm run watch（并行编排）"]
        subgraph fast ["快速轨：产出可运行代码"]
            T1["watch-client-transpile<br/>esbuild 转译 src → out/"]
            T2["watch-extensions<br/>内置扩展编译"]
            T3["watch-copilot<br/>Copilot 扩展编译"]
        end
        subgraph strict ["校验轨：只查不出"]
            C1["watch-client<br/>watchTypeCheckTask → tsgo noEmit"]
            C2["API 提案名 / 扩展点 / codicons 监视"]
        end
    end
    T1 --> OUT["out/ 目录<br/>（Code - OSS 运行时加载）"]
    T2 --> OUT
    T3 --> OUT
    C1 -.->|类型错误| ERR["终端报错，不阻塞运行"]
```

Sources: [gulpfile.ts](build/gulpfile.ts#L40-L51), [compilation.ts](build/lib/compilation.ts#L115-L165)

### 用 deemon 把 watch 变成后台守护进程

长期开着 watch 终端窗口会影响开发体验，本仓库引入了 `deemon` 工具将 watch 进程变成后台守护进程。命名规律非常直观：`watchd` 是 `watch` 的守护版（字母 d 表示 daemon），`watch-clientd`、`watch-extensionsd`、`watch-copilotd` 同理；对应的 `kill-watchd`、`restart-watchd` 系列脚本用于终止和重启守护进程。

这不仅是命令行技巧，仓库还把 deemon 体系封装成了 VS Code 任务。`.vscode/tasks.json` 中的 **"VS Code - Build"** 任务（注册为默认构建任务，按 `Ctrl+Shift+B` 即可触发）由四个后台任务组成：`Core - Transpile`、`Core - Typecheck`、`Ext - Build`、`Copilot - Build`，分别对应上述四条轨道的守护版本。每个后台任务都配置了带 `background.beginsPattern` / `background.endsPattern` 的 problemMatcher——例如转译轨道以 "Starting transpilation..." 开头、"Finished transpilation with" 结尾，VS Code 据此判断一次编译何时完成，并将 esbuild/tsc 的错误输出转化为"问题"面板中可直接跳转的条目。

| VS Code 任务标签 | 对应守护命令 | 作用 |
|---|---|---|
| Core - Transpile | `pnpm run watch-client-transpiled` | esbuild 后台转译 |
| Core - Typecheck | `pnpm run watch-clientd` | tsc 类型检查后台监视 |
| Ext - Build | `pnpm run watch-extensionsd` | 内置扩展后台编译 |
| Copilot - Build | `pnpm run watch-copilotd` | Copilot 后台编译 |
| Kill VS Code - Build | 四个 kill 命令组合 | 一键停止全部守护进程 |
| Restart VS Code - Build | 先 Kill 再 Build（顺序执行） | 一键重启全部守护进程 |

Sources: [package.json](package.json#L46-L68), [tasks.json](.vscode/tasks.json#L117-L251)

### 新手友好的任务快捷入口

如果你不想理解上述细节，`.vscode/tasks.json` 还准备了两个"一站式"复合任务，它们按顺序（`dependsOrder: "sequence"`）串联了依赖安装、编译与监视。首次配置环境或拉取最新代码后，运行它们即可进入就绪状态：

- **"Install & Watch (Client)"**：依次执行 `pnpm install` → `pnpm run compile`（完整编译一次）→ `pnpm run watch-client-transpile`（持续转译监视），适合修复 bug 或开发新功能的典型场景。
- **"Install & Watch (All)"**：安装依赖后启动完整的 `pnpm run watch`，覆盖核心、扩展与 Copilot 三部分。
- **"Run VS Code"**：直接调用 `scripts/code.bat`（Windows）或 `scripts/code.sh`，以工作树内的独立用户数据目录启动开发版 VS Code。

Sources: [tasks.json](.vscode/tasks.json#L4-L34)

## 从源码运行 Code - OSS

有了 watch 编译的最新产物，下一步是把 `Code - OSS` 跑起来。Windows 下的入口是 `scripts/code.bat`，它首先执行启动前检查：除非环境变量 `VSCODE_SKIP_PRELAUNCH` 已设置，否则运行 `build/lib/preLaunch.ts` 确保环境完整。随后脚本从 `product.json` 中解析出产品短名，定位到 `.build\electron\` 目录下的 Electron 可执行文件，设置 `NODE_ENV=development`、`VSCODE_DEV=1`、`ELECTRON_ENABLE_LOGGING=1` 等开发环境变量，最后以当前工作树为打开目录启动应用，并默认禁用 `vscode.vscode-api-tests` 测试扩展（除非你显式传入了 `--extensionTestsPath` 参数）。

`preLaunch.ts` 的准备工作分四步依次执行，这一逻辑同样被 `launch.json` 的 "Ensure Prelaunch Dependencies" 任务复用：

1. **ensureNodeModules**：`node_modules` 不存在时执行 `pnpm install`；
2. **getElectron**：按 `package.json` 中声明的 Electron 版本检查并按需下载；
3. **ensureCompiled**：`out/` 目录不存在时执行一次 `pnpm run compile`；
4. **getBuiltInExtensions**：拉取声明的内置扩展。

因此，即使你从未手动执行过任何构建命令，直接运行 `scripts\code.bat` 也能获得一个可用的开发版 VS Code——当然，日常开发中更好的习惯是让 watch 保持在后台运行，这样每次启动都加载的是几秒前的最新代码。

Sources: [code.bat](scripts/code.bat#L8-L48), [preLaunch.ts](build/lib/preLaunch.ts#L30-L59)

## 调试配置全景：launch.json 与进程端口

VS Code 是一个多进程应用：渲染进程（界面）、主进程、扩展宿主、共享进程、搜索进程、PTY 宿主、Agent 宿主各自独立。`.vscode/launch.json` 针对每个进程都提供了 Attach 调试配置，每个进程分配了固定的调试端口。理解这张端口表是高效调试的前提——你不需要记住它们，但遇到"断点不生效"时，应该首先确认是否 attach 了正确的进程：

| 调试配置名称 | 端口 | 对应进程 |
|---|---|---|
| Attach to Extension Host | 5870 | 扩展宿主（调试扩展代码必用） |
| Attach to CLI Process | 5874 | CLI 进程 |
| Attach to Main Process | 5875 | Electron 主进程 |
| Attach to Search Process | 5876 | 搜索进程 |
| Attach to Pty Host Process | 5877 | 终端 PTY 宿主 |
| Attach to Agent Host Process | 5878 | Agent 宿主 |
| Attach to Shared Process | 5879 | 共享进程 |
| Attach to VS Code | 9222 | 渲染进程（Chrome 协议） |

最常用的入口是名为 **"VS Code"** 的复合调试配置：它一次性启动五个调试会话——`Launch VS Code Internal`（以调试模式启动应用本体）、`Attach to Main Process`、`Attach to Extension Host`、`Attach to Shared Process`、`Attach to Agent Host Process`。按下 `F5` 选择该配置，即可同时拥有主进程、扩展宿主和渲染层的断点能力。

Sources: [launch.json](.vscode/launch.json#L14-L89), [launch.json](.vscode/launch.json#L723-L739)

### Launch VS Code Internal 的关键参数

`Launch VS Code Internal` 是复合配置的核心，它本质上通过 `scripts/code.bat`（Windows）启动应用，但注入了几个值得注意的参数。环境变量 `VSCODE_SKIP_PRELAUNCH=1` 跳过了重复的 preLaunch 检查（因为调试任务已通过 `preLaunchTask: "Ensure Prelaunch Dependencies"` 显式完成了依赖准备）；命令行参数 `--inspect-brk=5875` 让主进程在 5875 端口监听调试协议并在首行暂停；`userDataDir` 指向 `${userHome}/.vscode-oss-dev`，保证开发版的用户数据与你日常使用的 VS Code 完全隔离；`cascadeTerminateToConfigurations: ["Attach to Extension Host"]` 则确保关闭主调试会话时级联终止关联的 attach 会话，避免残留进程占用端口。

此外还提供 "VS Code (Hot Reload)" 复合配置，它通过 Vite 开发服务器（`VSCODE_DEV_SERVER_URL` 指向 `localhost:5199`）加载工作台页面，实现渲染层代码的热重载；"VS Code Server (Web)" 与 "VS Code Web" 系列配置则在 Chrome/Edge 中调试服务端或纯 Web 版本。初学阶段掌握标准复合配置即可，其余配置属于进阶场景。

Sources: [launch.json](.vscode/launch.json#L249-L292), [launch.json](.vscode/launch.json#L339-L387)

## 变更验证：从快速反馈到全量守护

修改代码后，验证分为三个层级：针对单个测试文件的快速验证、针对模块的单元测试、以及覆盖集成场景的集成测试与静态检查。本仓库的单元测试有三种运行环境，各有适用场景：

| 运行方式 | 命令 | 运行环境 | 适用场景 |
|---|---|---|---|
| Electron | `scripts\test.bat` | Electron 渲染进程（含 DOM + Node API） | 与产品运行环境最接近，默认选择 |
| Browser | `pnpm run test-browser --browser chromium --browser webkit` | Playwright 驱动的浏览器 | `common`/`browser` 层代码的跨平台验证 |
| Node | `pnpm run test-node --run <file>` | 纯 Node.js 进程 | 快速跑纯逻辑测试 |

Electron 方式最值得初学者掌握。`scripts\test.bat` 会先确保 Electron 已下载（检查 `.build\electron\version` 与 `package.json` 声明的版本是否一致，不一致则自动执行 `pnpm run electron` 重新下载），随后以 `ELECTRON_RUN_AS_NODE` 模式运行 `test\unit\electron\index.js` 测试入口。几个高频参数：`--run <file>` 或 `--glob <pattern>` 只运行部分测试；`--dev` 打开带 DevTools 的窗口方便调试；`--coverage` 生成覆盖率报告到 `.build/coverage`；`--rerun-failed-files <count>` 对失败用例自动重跑以排除偶发失败。例如 `scripts\test.bat --glob **/extHost*.test.js` 只运行所有 extHost 相关测试。

Sources: [test/unit/README.md](test/unit/README.md#L3-L33), [test.bat](scripts/test.bat#L8-L51)

### 在调试器中运行单元测试

命令行跑测试效率高，但遇到复杂失败时需要断点。`.vscode/launch.json` 提供了 "Debug Unit Tests" 复合配置：`Run Unit Tests` 启动配置以 `.build/electron/Code - OSS.exe` 为运行时可执行文件，在调试协议下执行 `test/unit/electron/index.js`，同时开启 `--remote-debugging-port=9222`；与之配对的 `Attach to VS Code` 通过 Chrome 协议接入渲染进程，让你既能单步调试测试代码、也能检查被测 UI 的运行时状态。还有一个更精准的变体 **"Debug Unit Tests (Current File)"**，它把当前打开的文件通过 `--run ${relativeFile}` 传给测试入口——在某个测试文件中按下 F5，就只运行这一个文件。

集成测试则由 `scripts\test-integration.bat` 承担，它支持 `--run`/`--grep`/`--suite` 等过滤参数，覆盖 node.js 集成测试与扩展宿主测试两大部分（可用 `--only-node-tests` 或 `--only-extension-host-tests` 单独运行其一），默认以 `scripts\code.bat` 的开发版构建为测试宿主，崩溃报告与日志分别写入 `.build\crashes` 与 `.build\logs\integration-tests`。

Sources: [launch.json](.vscode/launch.json#L576-L637), [launch.json](.vscode/launch.json#L795-L816), [test-integration.bat](scripts/test-integration.bat#L43-L135)

### 只运行受变更影响的测试

全量单元测试耗时可观，仓库提供了一种"精确打击"手段：先用 `build/ripple` 工具分析两次提交之间的依赖影响面，生成受影响测试文件的清单，再通过 `--runList` 参数让任意一个测试运行器只执行清单中的文件。典型用法如下（shell 脚本示例）：

```bash
head=$(git stash create)
build/ripple/target/release/ripple affected --config build/ripple/vscode.jsonc --base "$(git merge-base origin/main HEAD)" --head "${head:-HEAD}" > .build/affected-tests.txt
./scripts/test.sh --runList=.build/affected-tests.txt
```

三个运行器（Electron、Browser、Node）都支持 `--runList`，且清单格式统一，因此同一位清单可以在不同运行环境间复用。这一实践在你只改动了少数模块、希望快速获得回归信号时尤其有价值。

Sources: [test/unit/README.md](test/unit/README.md#L53-L59)

### 静态检查：提交前的最后一道关卡

除了运行时测试，仓库还有两道静态防线需要在你提交前本地通过。其一是 **hygiene 检查**：`precommit` 脚本执行 `node --experimental-strip-types build/hygiene.ts`，它配合 `gulp hygiene` 任务检查版权头、格式规范等项目约定的卫生规则；其二是 **完整类型检查**：`pnpm run typecheck-client` 以 `tsc --noEmit` 对 `src/tsconfig.json` 项目做全量类型校验（watch 模式下由 tsgo 增量完成，提交前建议再跑一次权威版本）。两者都不通过时，持续集成流水线会在远端拦截你的 PR，本地先跑一遍可以节省大量往返时间。

Sources: [package.json](package.json#L69-L71)

## 新手实践路线：修改一个文件后的完整验证

把前文所有环节串成一次真实操作。假设你要修改 `src/vs/base/common/strings.ts` 并为其新增一个工具函数：

1. **进入监视状态**：通过命令面板运行任务 "Install & Watch (Client)"（首次）或确保 "VS Code - Build" 守护任务已在运行；观察终端出现 "Finished transpilation with" 后即代表 `out/` 已更新。
2. **快速运行验证**：任务面板执行 "Run VS Code"，在启动的开发版窗口中手动体验你的改动。
3. **断点调试**（需要排查行为时）：按 F5 选择 "VS Code" 复合配置，在源码中设置断点，触发对应功能路径后单步观察。
4. **类型确认**：留意类型检查轨道的输出；如有错误，"问题"面板会列出精确的文件与行列位置。
5. **测试验证**：优先运行受影响测试——在对应 `strings.test.ts` 中打开并按 F5（"Debug Unit Tests (Current File)"），或在终端执行 `scripts\test.bat --run src/vs/base/test/common/strings.test.ts`；随后可用 ripple 影响面清单做一轮回归。
6. **提交前守护**：执行 `pnpm run precommit` 与 `pnpm run typecheck-client`，全部通过后再创建 PR。

```mermaid
flowchart TD
    S1[运行任务 Install & Watch Client] --> S2[等待 Finished transpilation]
    S2 --> S3[任务 Run VS Code 快速体验]
    S3 --> S4{行为符合预期?}
    S4 -- 否 --> S5[F5 复合调试定位问题]
    S5 --> S6[修改代码] --> S2
    S4 -- 是 --> S7[测试文件中 F5 单文件调试]
    S7 --> S8[test.bat --run 回归受影响测试]
    S8 --> S9[precommit + typecheck-client]
    S9 --> S10[创建 Pull Request]
```

Sources: [tasks.json](.vscode/tasks.json#L4-L34), [launch.json](.vscode/launch.json#L723-L739), [test/unit/README.md](test/unit/README.md#L3-L16)

## 常见问题排查

初次搭建工作流时最常遇到的问题及其对策如下表。排查的总体原则是：先确认"输出产物是否最新"（watch 状态），再确认"调试端口是否正确"（进程归属），最后确认"测试是否与变更匹配"（验证范围）。

| 症状 | 可能原因 | 对策 |
|---|---|---|
| 修改代码后运行无变化 | watch 未运行或转译轨道失败 | 检查终端/任务输出中的 esbuild 错误；重启 "VS Code - Build" 任务 |
| 断点不生效 | attach 了错误的进程端口 | 对照端口表确认断点代码所属进程，补充对应 Attach 配置 |
| 启动时报 Electron 缺失 | 版本不匹配或未下载 | 删除 `.build/electron` 后重跑 `scripts\code.bat`，或执行 `pnpm run electron` |
| 测试"莫名"失败且与改动无关 | 依赖的运行产物过期 | 确保测试前 watch 已完成一轮转译；必要时用 `--rerun-failed-files` 排除偶发 |
| 端口被占用导致 attach 失败 | 上次调试会话残留进程 | 使用任务 "Kill VS Code - Build" 与复合配置的 `stopAll` 级联终止后重试 |
| 类型错误大量涌现 | `node_modules` 未安装或依赖过期 | 重跑 "Install Dependencies" 任务后重启类型检查轨道 |

Sources: [tasks.json](.vscode/tasks.json#L238-L331), [test.bat](scripts/test.bat#L36-L51)

## 下一步阅读

掌握本文的工作流后，建议按以下路径继续深入：理解 watch 背后的构建原理可阅读 [构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng) 与 [新一代构建：build-fast、Rspack/Vite 与移动端打包](19-xin-dai-gou-jian-build-fast-rspack-vite-yu-yi-dong-duan-da-bao)；系统地掌握测试分层可阅读 [测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi) 与 [编写单元测试：mocha 用例组织与 Disposable 泄漏防护](24-bian-xie-dan-yuan-ce-shi-mocha-yong-li-zu-zhi-yu-disposable-xie-lou-fang-hu)；若你想理解调试时各进程的职责划分，[进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng) 将给出完整的架构解释。