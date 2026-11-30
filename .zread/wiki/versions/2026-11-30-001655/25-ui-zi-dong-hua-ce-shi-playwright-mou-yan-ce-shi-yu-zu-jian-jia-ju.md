本页剖析 VS Code 仓库中两条基于 Playwright 的 UI 自动化测试链路：`test/smoke` 下的**端到端冒烟测试**（mocha 编排 + Playwright 驾驶完整应用），以及 `test/componentFixtures` 与 `src/vs/workbench/test/browser/componentFixtures` 组成的**组件夹具体系**（Component Explorer 渲染隔离组件 + 标准 `@playwright/test` 断言）。两者共享 Playwright 技术栈，但测试粒度、编排方式与 CI 策略完全不同。阅读本页前建议先了解 [测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi) 中的分层测试概念。

## 概览：同一框架，两种测试范式

VS Code 的 UI 自动化在仓库中形成互补的两级。冒烟测试面向**整只应用**：它启动真实的 Electron 窗口、浏览器或远程服务器，沿着用户操作路径（打开视图、输入搜索、提交聊天）验证端到端行为；组件夹具面向**单个 UI 组件**：它在隔离页面中用真实的 DI 容器与主题服务渲染一个 widget，然后对计算样式、可访问性属性与截图稳定性做精确断言。前者的失败回答"用户流程是否被破坏"，后者的失败回答"这个组件的视觉契约是否被违反"。

```mermaid
flowchart TB
    subgraph Smoke["冒烟测试链路 test/smoke"]
        A["pnpm run smoketest<br/>(根 package.json)"] --> B["test/smoke/test/index.js<br/>mocha 运行器"]
        B --> C["src/main.ts<br/>解析参数、启动 Application"]
        C --> D["test/automation 驱动层<br/>playwrightElectron / playwrightBrowser"]
        D --> E["Playwright<br/>驾驶 Electron / 浏览器窗口"]
        E --> F["src/areas/*<br/>20+ 功能区套件"]
    end
    subgraph Fixture["组件夹具链路 test/componentFixtures"]
        G[".fixture.ts 文件<br/>src/vs/workbench/test/browser/<br/>componentFixtures/"] --> H["Component Explorer<br/>workbench 静态构建"]
        H --> I["playwright.config.ts<br/>webServer 自动拉起"]
        I --> J["tests/*.spec.ts<br/>@playwright/test 断言"]
    end
    E -.共享技术栈.-> J
```

两条链路的工程参数差异可以用下表概括。注意一个关键区别：冒烟测试中 Playwright 是**被 mocha 编排的底层驾驶库**（依赖 `@playwright/test` 包但仅取其 electron/browser API），而组件夹具使用的是 Playwright Test 完整的 runner 能力（`fullyParallel`、`webServer`、fixture 生命周期）。这是理解仓库测试代码时最容易混淆的一点。

| 维度 | 冒烟测试（test/smoke） | 组件夹具测试（test/componentFixtures/playwright） |
|---|---|---|
| 测试编排 | mocha（`describe`/`it`） | Playwright Test runner |
| 被测对象 | 完整 VS Code（Electron/Web/远程） | 单个 UI 组件（隔离 DOM） |
| Playwright 角色 | 浏览器/Electron 驾驶库 | 测试框架本体 |
| 超时策略 | mocha 全局 2 分钟/用例，slow 阈值 30 秒 | 单测试 30 秒，`retries: 0` |
| 执行方式 | 串行套件 + `--shard` 手动分片 | `fullyParallel: true` |
| CI 入口 | PR/E2E 工作流的 Electron 冒烟步骤 | component-fixtures.yml 双作业 |
| 主要断言对象 | 应用状态（视图、文本、结果数） | 计算样式、aria 属性、PNG 哈希 |

Sources: [package.json](package.json#L76-L77), [package.json](test/smoke/package.json#L33-L40), [playwright.config.ts](test/componentFixtures/playwright/playwright.config.ts#L10-L27), [index.js](test/smoke/test/index.js#L23-L29)

## 冒烟测试运行链路：从 pnpm 脚本到 mocha 套件

冒烟测试的入口是根 `package.json` 中的两个脚本：`smoketest` 先执行 `build/lib/preLaunch.ts` 预检、编译 `test/automation` 与 `test/smoke` 两个包，再运行 `test/smoke/test/index.js`；`smoketest-no-compile` 跳过编译直接运行（CI 在显式编译步骤后使用）。`test/smoke/package.json` 的 `compile` 脚本还揭示了一个依赖顺序：automation 包必须先于 smoke 包编译，后者通过相对路径 `../../automation` 引用前者。

```mermaid
flowchart LR
    A["pnpm run smoketest"] --> B["build/lib/preLaunch.ts<br/>构建预检"]
    B --> C["cd test/smoke && pnpm run compile<br/>automation 先编译"]
    C --> D["node test/index.js<br/>mocha options"]
    D --> E["mocha.addFile('out/main.js')"]
    E --> F["src/main.ts main()"]
    F --> G["Electron / Web / Remote<br/>三种运行形态"]
```

`test/index.js` 是薄薄一层 mocha 配置：全局超时 2 分钟、`slow` 阈值 30 秒、支持 `-f/-g` 过滤；在 CI 环境（检测 `BUILD_ARTIFACTSTAGINGDIRECTORY` 或 `GITHUB_WORKSPACE`）自动切换为 `mocha-multi-reporters`，同时输出 spec 与 JUnit XML 报告，供流水线展示测试结果。运行结束时它按耗时降序打印每个顶层套件的持续时间——这些数字直接服务于 `shard.ts` 的分片估算（下文详述）。

Sources: [package.json](package.json#L76-L77), [package.json](test/smoke/package.json#L5-L10), [index.js](test/smoke/test/index.js#L23-L43), [index.js](test/smoke/test/index.js#L55-L70)

`src/main.ts` 是真正的编排中枢。文件头部一次性导入约 20 个功能区套件的 `setup()` 函数——从经典的 Data Loss、Search、Terminal，到较新的 Chat Sandbox、Agents Window、Policy——每个套件以 `setup(logger)` 签名注册自己的 mocha 用例。参数解析用 minimist 声明了完整的命令行契约：`--web`（浏览器形态）、`--remote`（远程形态）、`--headless`、`--tracing`、`--build`（指定打包产物）、`--shard`（分片选择）等。随后按 `--web` 分支进入 Electron 或 Web 两条启动路径：Electron 路径下若未传 `--build` 则使用 `.build/electron` 的开发版 Electron 并注入 `VSCODE_DEV=1`；Web 路径下要求提供服务器 web 构建目录或从源码运行。

Sources: [main.ts](test/smoke/src/main.ts#L18-L38), [main.ts](test/smoke/src/main.ts#L43-L64), [main.ts](test/smoke/src/main.ts#L220-L232)

## automation 驱动层：Playwright 如何驾驶 VS Code

`test/automation` 是独立的 npm 包（README 自述："通过独立进程连接的 automation driver 自动化 VS Code UI 的各组件，供 smoke 测试使用"）。它暴露两组启动实现：`playwrightElectron.ts` 用 `playwright._electron.launch()` 拉起桌面应用，`playwrightBrowser.ts` 负责浏览器形态。Electron 启动时向应用注入 `--enable-smoke-test-driver` 参数，使 workbench 侧挂载驱动协议；60 秒的 `LAUNCH_TIMEOUT` 刻意小于 mocha `before all` 钩子的 120 秒超时，确保崩溃的启动快速失败并给出可操作的错误，而不是冒出晦涩的钩子超时。

```mermaid
sequenceDiagram
    participant M as main.ts
    participant P as playwrightElectron
    participant PW as Playwright _electron
    participant App as VS Code Electron
    M->>P: launch(LaunchOptions)
    P->>P: resolveElectronConfiguration()
    P->>PW: _electron.launch(executablePath, args + --enable-smoke-test-driver)
    PW->>App: 启动进程（60s 上限）
    App-->>PW: 第一个窗口
    PW-->>P: { electron, context, page }
    P->>PW: context.tracing.start()（--tracing 时）
    P-->>M: PlaywrightDriver 句柄
```

`code.ts` 中的 `LaunchOptions` 接口定义了驾驶层与编排层之间的全部契约面：`codePath`/`workspacePath`/`userDataDir` 控制应用实例，`web`/`remote`/`remoteAuthority`/`browser` 控制运行形态，`tracing`/`videosPath` 控制诊断产物，`extraEnv` 允许测试注入环境级 mock（如 `VSCODE_COPILOT_CHAT_TOKEN`）。文件还实现了实例注册表与 `teardownAll`：所有启动的 Electron/服务器进程被追踪，进程退出或收到 SIGINT/SIGTERM 时统一回收，防止 CI 机器上残留僵尸进程与端口占用——这正是冒烟测试 README 中"警惕单例（TCP 端口、IPC 句柄）"警告的工程对策。

Sources: [README.md](test/automation/README.md#L1-L4), [playwrightElectron.ts](test/automation/src/playwrightElectron.ts#L20-L32), [code.ts](test/automation/src/code.ts#L10-L46), [code.ts](test/automation/src/code.ts#L57-L100)

驱动层之上是面向测试作者的**区域页面对象**：`test/automation/src` 中每个 UI 区域一个文件（`search.ts`、`terminal.ts`、`quickaccess.ts` 等），冒烟测试通过 `app.workbench.search.searchFor('body')` 这样的语义化 API 操作界面，而不是直接书写选择器。这层抽象让 `test/smoke/src/areas` 下的用例保持声明式——以 Search 套件为例，`setup()` 函数内先用 `installAllHandlers(logger)` 安装共享的 before/after 失败诊断处理，然后用例只表达用户意图：打开搜索视图、搜索关键词、断言结果文本"6 results in 3 files"。

Sources: [search.test.ts](test/smoke/src/areas/search/search.test.ts#L11-L37)

## 套件编写模式、分片与稳定性实践

冒烟测试在 CI 中的执行时间以分钟计，因此仓库实现了**基于估算时长的分片**。`shard.ts` 维护一张顶层套件耗时表（Terminal 在 Linux 上约 10 秒、Windows/macOS 约 135 秒；Data Loss 约 100 秒等），`selectShardSuites` 按"最长优先放入当前负载最小的分片"分配套件；所有分片对同一输入计算出相同分配，保证每个套件恰好运行一次。还有一条与工作流耦合的规则：macOS 的 PAC/Kerberos/Basic 代理套件固定追加到最后一个分片（`lastShardExtraDuration`），因为 `pr-darwin-test.yml` 依赖这个时序约定。仓库文档明确要求：新增套件若明显长于一次应用启动（约 20 秒），必须同步更新 `suiteDurations` 表，否则分片失衡。

Sources: [shard.ts](test/smoke/src/shard.ts#L22-L42), [shard.ts](test/smoke/src/shard.ts#L65-L85), [SKILL.md](.github/skills/smoke-tests/SKILL.md#L44-L57)

调试与运行参数在 `test/smoke/README.md` 与 `.github/skills/smoke-tests/SKILL.md` 中有系统整理。最常用的组合如下表所示，所有参数都经由 `main.ts` 的 minimist 解析后传入驱动层。`--tracing` 值得特别说明：它会开启 Playwright 的 `context.tracing`（截图 + DOM 快照），失败时在 `.build/logs/smoke-tests-*/<N>_suite_<名称>/` 下留下 `playwright-screenshot-*.png` 与可在 trace.playwright.dev 回放的 trace 文件——这是排查 UI 测试失败的第一现场。

| 选项 | 作用 | 典型用法 |
|---|---|---|
| `-g <pattern>` | 按 mocha 套件/用例标题过滤 | `pnpm run smoketest -g "Agents Window"` |
| `--build <path>` | 针对打包产物而非源码 dev 版运行 | CI 式验证、发布前 Endgame |
| `--tracing` | 捕获 Playwright trace 与失败截图 | 排查失败必开 |
| `--web` / `--headless` | 浏览器形态 / 无头浏览器 | `--web --browser chromium` |
| `--remote` | 远程形态冒烟 | 验证 server 链路 |
| `--shard <i>/<n>` | 只运行一部分顶层套件 | CI 并行拆分 |
| `--verbose` | 打印所有底层驱动调用 | 定位启动问题 |

Sources: [README.md](test/smoke/README.md#L8-L26), [README.md](test/smoke/README.md#L55-L62), [SKILL.md](.github/skills/smoke-tests/SKILL.md#L17-L42), [playwrightElectron.ts](test/automation/src/playwrightElectron.ts#L85-L90)

针对**只在 CI 间歇性失败的不稳定测试**，SKILL 文档记录了一套可复用的猎手技法：在一次性分支上，把可疑套件用循环连跑 N 次（如 20 次）并在首次失败即中止——失败快速中止是关键，它保住了当次运行的 trace/截图，避免烧完剩余的近一小时运行时间。这个探针不是永久 CI 夹具，合并前必须移除；在分片工作流中还要用 `SMOKE_SHARD_INDEX == '1'` 之类的条件限制在单一分片内运行，避免多分片同时跑循环。这套技法与 `shard.ts` 的时长打印形成闭环：复现不稳定问题 → 修复 → 依据新时长微调分片表。

Sources: [SKILL.md](.github/skills/smoke-tests/SKILL.md#L59-L82), [SKILL.md](.github/skills/smoke-tests/SKILL.md#L100-L118)

## 组件夹具：`.fixture.ts` 与 Component Explorer

组件夹具体系由三部分组成：夹具定义文件、渲染基础设施、以及消费它们的 Playwright 测试。夹具文件位于 `src/vs/workbench/test/browser/componentFixtures/`（目录下有 90 余个 `.fixture.ts`，覆盖 chat、editor、sessions、scm、statusBar 等区域），通过 `src/**/*.fixture.ts` 模式被开发服务器自动发现。每个文件默认导出一个 `defineThemedFixtureGroup(...)`，为夹具自动生成 Dark/Light 主题变体；渲染函数接收 `ComponentFixtureContext`（含 `container`、`disposableStore`、`theme`），在其中用 `createEditorServices` 构建预注册了基础编辑器服务的 `TestInstantiationService`，再实例化真实 widget 挂载到容器。

```mermaid
flowchart LR
    subgraph FS["夹具定义"]
        F["myWidget.fixture.ts<br/>default export<br/>defineThemedFixtureGroup"]
        U["fixtureUtils.ts<br/>全仓唯一允许导入<br/>@vscode/component-explorer 的文件"]
    end
    subgraph EX["Component Explorer"]
        V["workbench 静态构建<br/>rspack serve-out"]
        S["/___explorer 页面<br/>embedded / headless 模式"]
    end
    subgraph PW["@playwright/test"]
        WS["webServer 自动拉起<br/>explorer serve"]
        T["spec.ts 断言"]
    end
    F --> U
    U --> V
    V --> S
    S --> T
    WS --> S
```

一条架构级约束值得注意：`fixtureUtils.ts` 是全仓库唯一允许从 `@vscode/component-explorer` 导入的文件（文件头有显式注释与 eslint 豁免佐证），所有夹具必须经由它导出的 `defineComponentFixture`/`defineThemedFixtureGroup`/`createEditorServices` 等助手间接使用 explorer 能力。SKILL 文档的助手函数表还列出了 `registerWorkbenchServices`（补充工作台服务）、`createTextModel`（为编辑器夹具构造文本模型）、`setupTheme` 与预加载的 `darkTheme`/`lightTheme` 等，构成夹具作者的完整工具箱。

Sources: [SKILL.md](.github/skills/component-fixtures/SKILL.md#L6-L45), [fixtureUtils.ts](src/vs/workbench/test/browser/componentFixtures/fixtureUtils.ts#L9-L11), [buttonBar.fixture.ts](src/vs/workbench/test/browser/componentFixtures/buttonBar.fixture.ts#L11-L53)

夹具模式与常规单元测试的差异体现在**服务组装**上。以 `buttonBar.fixture.ts` 为例：`createServices` 把上下文的主题传入 `createEditorServices`，并通过 `additionalServices: registerWorkbenchServices` 补充上下文菜单等服务；渲染函数为每个场景创建独立的按钮栏宿主，使配置提供者只需应答单个按钮。服务 mock 遵循仓库既有约定——用 `base/test/common/mock.js` 的 `mock<T>()` 构造类型安全的部分实现，经 `reg.defineInstance(IMyService, myMockInstance)` 注入。这套组合让夹具在"渲染真实产品组件"与"不依赖真实后端"之间取得平衡，其 DI 原理与 [依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce) 一脉相承。

Sources: [buttonBar.fixture.ts](src/vs/workbench/test/browser/componentFixtures/buttonBar.fixture.ts#L55-L63), [SKILL.md](.github/skills/component-fixtures/SKILL.md#L100-L150)

SKILL 文档对**异步渲染就绪**的规范体现了这一体系最深的工程经验：渲染 promise 必须只在夹具呈现其命名状态时 resolve——等待影响截图的资源并 `decode()`；布局变更动作完成后才定位视口；用有界的条件等待替代固定 sleep；依赖原生图片解码或 resize/scroll 回调的夹具使用 `virtualTime: { enabled: false }`。另外两条规则直接塑造了代码组织：不要添加以夹具本身为主题的自动化测试（用 explorer 现有的渲染/截图/稳定性工具验证），以及避免深层嵌套 CSS 选择器——夹具需要手工重建祖先 DOM 才能让产品的深层选择器命中，新组件应使用自包含类名。这些约束使夹具同时服务于截图回归与 Playwright 断言两类消费者。

Sources: [SKILL.md](.github/skills/component-fixtures/SKILL.md#L160-L200), [SKILL.md](.github/skills/component-fixtures/SKILL.md#L95-L99)

## 夹具的 Playwright 测试：嵌入式断言与无头稳定性

`test/componentFixtures/playwright` 是一个标准 Playwright Test 项目（`package.json` 声明 `"type": "module"`，脚本为 `playwright test`）。`playwright.config.ts` 的核心是 `webServer`：它自动执行 `npx component-explorer serve -p ../component-explorer.json --background --attach -vv`，通过监听 stdout 中的 `current: http://localhost:<port>/___explorer` 捕获动态端口；`component-explorer.json` 则描述了后端服务器——执行 `npm run serve-out-rspack` 构建的 workbench 静态产物。也就是说，运行这些测试不需要启动完整 VS Code，只需要一个能渲染真实 workbench 组件的页面宿主。

Sources: [package.json](test/componentFixtures/playwright/package.json#L1-L17), [playwright.config.ts](test/componentFixtures/playwright/playwright.config.ts#L10-L27), [component-explorer.json](test/componentFixtures/component-explorer.json#L1-L28)

测试有两种访问模式。**embedded 模式**由共享工具 `utils.ts` 提供：`openFixture(page, fixtureId, waitForSelector)` 导航到 `/___explorer?mode=embedded&fixture=<id>` 并等待指定选择器可见；`editorTabBar.spec.ts` 是典型消费者——它逐主题打开 editor/tabs 下的夹具变体，然后在浏览器内 `evaluate` 读取 `getComputedStyle`，断言高对比度主题下激活标签的边框色、`--vscode-tab-activeBorderTop` 变量值、伪元素几何等视觉契约的精确归属（谁拥有哪条边、谁是透明）。

**headless 模式**则通过 explorer 注入的 `__componentExplorer__` 全局对象工作：`screenshotStability.spec.ts` 在 `beforeEach` 导航到 `?mode=headless`，调用 `renderFixture(fixtureId)` 并断言渲染与前一夹具的 dispose 均无错误，测试结束后 `disposeCurrentFixture()` 验证清理无泄漏。其杀手锏是 `expectStableScreenshot`：对同一容器截取初始、空闲 750 毫秒后、以及"先渲染其他夹具再重新挂载"三张 PNG，用 SHA-256 哈希严格比对三者一致——这正是 CI "在同一就绪边界对比精确哈希"规范的测试化实现，用于捕捉滚动条淡出、布局漂移等瞬态视觉。

Sources: [utils.ts](test/componentFixtures/playwright/tests/utils.ts#L15-L25), [editorTabBar.spec.ts](test/componentFixtures/playwright/tests/editorTabBar.spec.ts#L9-L45), [screenshotStability.spec.ts](test/componentFixtures/playwright/tests/screenshotStability.spec.ts#L16-L34), [screenshotStability.spec.ts](test/componentFixtures/playwright/tests/screenshotStability.spec.ts#L122-L146)

```mermaid
sequenceDiagram
    participant PW as Playwright Test
    participant CE as Component Explorer 页面
    participant FX as 夹具渲染管线
    PW->>CE: goto /___explorer?mode=headless
    CE->>FX: __componentExplorer__.renderFixture(fixtureId)
    FX-->>CE: { hasError, previousDispose }
    PW->>PW: 断言 hasError === false
    PW->>CE: 截图 initial / idle(750ms) / remounted
    PW->>PW: SHA-256 哈希三图比对
    PW->>FX: disposeCurrentFixture()
    FX-->>PW: { hasError: false }
```

## CI 流水线：双作业架构

`.github/workflows/component-fixtures.yml` 在 push/PR/merge_group 时运行，包含两个作业。**Playwright Fixture Tests** 作业走精简依赖路径：`pnpm install --filter . --filter ./test/componentFixtures/playwright`（跳过 Electron 二进制与 Playwright 浏览器下载），构建 rspack 版组件 explorer（`COMPONENT_EXPLORER_STATIC_BUILD: 1`），经 `.github/actions/restore-playwright` 缓存只安装 Chromium，然后 `pnpm exec playwright test`；失败时上传 `test-results/` 工件。作业还从 workspace 镜像启动以复用依赖，这是该仓库 CI 的通用加速手段，细节见 [CI/CD 与发布流水线：Azure Pipelines 与多平台打包签名](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)。

Sources: [component-fixtures.yml](.github/workflows/component-fixtures.yml#L26-L31), [component-fixtures.yml](.github/workflows/component-fixtures.yml#L105-L143)

**Screenshots** 作业则负责视觉回归：执行 `component-explorer render --project ./test/componentFixtures/component-explorer.json --fixture-id-regex '/Light$'` 无头渲染全部 Light 变体截图，随后依次解析 manifest 检查夹具错误（`hasError` 的 fixture 会以 `::error` 注解输出堆栈）、校验 `blocks-ci-screenshots.md`（由 `build/lib/screenshotBlocksCi.ts` 生成的失败阻断截图清单必须与提交版本一致）、上传截图到 hediet-screenshots 服务，并与基线提交（PR 取 merge-base，push 取父提交）的 manifest 做截图 diff，把差异评论回 PR。该检查是 main 分支合并队列的必需项——这决定了任何影响组件视觉的改动都会在此被拦截。

Sources: [component-fixtures.yml](.github/workflows/component-fixtures.yml#L152-L160), [component-fixtures.yml](.github/workflows/component-fixtures.yml#L222-L232), [component-fixtures.yml](.github/workflows/component-fixtures.yml#L236-L318)

## 本地运行速查

把两条链路的本地命令整理如下表。冒烟测试要求先完成仓库构建（至少运行过一次 `scripts\code.bat` 以生成 `.build/electron`），组件夹具测试则需要先构建 rspack 静态产物；两者的前置条件差异源于被测对象的不同——前者驾驶完整应用，后者只托管组件页面。

| 目标 | 命令 | 说明 |
|---|---|---|
| 运行全部 Electron 冒烟 | `pnpm run smoketest` | 含 preLaunch 预检与编译 |
| 运行已编译冒烟 | `pnpm run smoketest-no-compile` | CI 常用 |
| 只跑某个套件 | `pnpm run smoketest -g "<套件名>" --tracing` | `-g` 为标题子串匹配 |
| 浏览器形态 | `pnpm run smoketest --web --browser chromium --headless` | 需 web 构建或源码运行 |
| 开发冒烟测试 | `cd test/smoke && pnpm run watch` | automation + smoke 双 watch |
| 启动组件 explorer | Component Explorer Server 任务 | 本地浏览/截图夹具 |
| 运行夹具 Playwright 测试 | `cd test/componentFixtures/playwright && pnpm exec playwright test` | webServer 自动拉起 explorer |

Sources: [package.json](package.json#L76-L77), [package.json](test/smoke/package.json#L7-L10), [README.md](test/smoke/README.md#L12-L24), [SKILL.md](.github/skills/component-fixtures/SKILL.md#L12-L17), [playwright.config.ts](test/componentFixtures/playwright/playwright.config.ts#L19-L26)

## 延伸阅读

理解本页两条链路后，可以沿目录继续深入：夹具中大量使用的 `TestInstantiationService` 与服务 mock 细节可回顾 [依赖注入体系：装饰器构造注入与单例服务注册](7-yi-lai-zhu-ru-ti-xi-zhuang-shi-qi-gou-zao-zhu-ru-yu-dan-li-fu-wu-zhu-ce)；夹具渲染的组件本体（chat widget、editor tabs、session 视图）属于 [workbench UI 框架：布局体系、部件与视图组件](12-workbench-ui-kuang-jia-bu-ju-ti-xi-bu-jian-yu-shi-tu-zu-jian) 的范畴；冒烟测试所依赖的 rspack explorer 构建链路与 watch 工作流分别在 [新一代构建：build-fast、Rspack/Vite 与移动端打包](19-xin-dai-gou-jian-build-fast-rspack-vite-yu-yi-dong-duan-da-bao) 与 [开发工作流：watch 编译监视、调试与变更验证实践](3-kai-fa-gong-zuo-liu-watch-bian-yi-jian-shi-diao-shi-yu-bian-geng-yan-zheng-shi-jian) 中展开。若要定位本页在测试金字塔中的位置，请回到 [测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi)，或继续前往 [编写单元测试：mocha 用例组织与 Disposable 泄漏防护](24-bian-xie-dan-yuan-ce-shi-mocha-yong-li-zu-zhi-yu-disposable-xie-lou-fang-hu) 了解夹具所共享的 `DisposableStore` 生命周期约定。