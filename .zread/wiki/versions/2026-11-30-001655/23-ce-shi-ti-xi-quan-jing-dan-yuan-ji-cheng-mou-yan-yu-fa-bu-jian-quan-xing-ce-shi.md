VS Code 的质量保障建立在一套分层测试体系之上：`test/` 目录是所有测试运行器的家，其 README 明确划分了四个层级——`unit`（单元测试）、`integration`（集成/API 测试）、`smoke`（自动化 UI 测试）与 `sanity`（发布健全性测试）。这四个层级并非简单的重复覆盖，而是分别回答不同的问题：代码逻辑是否正确、真实 API 协作是否正常、打包后的应用能否完成端到端场景、已发布到用户手中的构建是否可以安装并运行。本页作为测试体系的总览，将给出每个层级的定位、运行方式与 CI 编排逻辑，并为后续深入页面提供导航。

Sources: [README.md](test/README.md#L1-L11)

## 四层测试的职责边界

VS Code 的测试分层遵循"越内层越快、越外层越接近真实产物"的经典原则。单元测试运行被测模块本身，秒级反馈；集成测试把模块放进真实的 VS Code 实例与扩展宿主中，验证模块间协作与外部 API 契约；冒烟测试通过 Playwright 驱动一个真实启动的应用，走查用户可见的完整场景；健全性测试则完全脱离源码构建，下载**已发布**的安装包（DEB/RPM/Snap/服务器/Web）在目标平台上安装并验证。层级越靠外，环境越真实、运行越慢、反馈周期越长，因此官方测试指南对它们的文件后缀和存放位置做了明确约定：单元测试为 `src/vs/**/test/` 下的 `*.test.ts`，集成测试为 `*.integrationTest.ts`，扩展测试位于 `extensions/*/` 中。

Sources: [README.md](test/README.md#L1-L11)、[writing-tests.instructions.md](.github/instructions/writing-tests.instructions.md#L10-L15)

阅读下面的分层图时请注意：箭头方向代表"验证目标的真实程度递增"，而非严格的执行顺序——四个层级在 CI 中并行或串行运行取决于触发时机（PR、每日计划任务或发布后的手动流水线）。

```mermaid
flowchart TB
    subgraph inner["内层：开发时运行（秒~分钟级反馈）"]
        UT["单元测试 test/unit<br/>被测对象：src/vs 模块<br/>环境：Electron 渲染进程 / Node / 浏览器"]
        IT["集成测试 test/integration<br/>被测对象：真实外部 API 与扩展宿主<br/>环境：完整 VS Code 实例"]
    end
    subgraph middle["中层：PR 合并前守护"]
        ST["冒烟测试 test/smoke + test/automation<br/>被测对象：打包产物上的端到端 UI 场景<br/>环境：Playwright 驱动的真实应用"]
    end
    subgraph outer["外层：发布后门禁"]
        SAN["健全性测试 test/sanity<br/>被测对象：已发布的安装包/服务器/Web 构建<br/>环境：目标平台、虚拟机与容器"]
    end
    UT -->|"逻辑正确性"| IT
    IT -->|"API 与进程协作"| ST
    ST -->|"端到端场景"| SAN
    SAN -->|"安装与发布物完整性"| SAN
```

四个层级的核心维度对比如下：

| 层级 | 目录 | 被测对象 | 运行环境 | 典型触发时机 | 入口 |
|------|------|----------|----------|--------------|------|
| 单元测试 | `test/unit` | `src/vs` 下的模块 | Electron 渲染进程 / Node.js / 浏览器 | 本地开发 + 每次 PR | `scripts/test.sh`、`pnpm run test-node`、`pnpm run test-browser` |
| 集成测试 | `test/integration` + `extensions/*` | 真实外部 API、扩展宿主 | 完整 VS Code 实例 | 本地开发 + 每次 PR | `scripts/test-integration.sh`、`pnpm run test-extension` |
| 冒烟测试 | `test/smoke` + `test/automation` | 打包产物上的端到端 UI 场景 | Playwright 驱动的真实应用 | PR CI（分片）+ 每日 flaky 检测 | `pnpm run smoketest` |
| 健全性测试 | `test/sanity` | 已发布的构建产物 | 目标平台/虚拟机/容器 | 发布后的手动流水线 | `test/sanity/scripts/` 下的平台脚本 |

Sources: [README.md](test/README.md#L1-L11)、[package.json](package.json#L21-L27)、[package.json](package.json#L76-L77)

## 单元测试：一个测试套件，三种运行环境

单元测试是整个体系中最特别的层级：同一批 `*.test.ts` 文件可以在**三种宿主**中运行，以覆盖 VS Code 自身支持的多种目标平台。官方 README 指出，Electron 运行器是"最接近 VS Code 发布环境的"——它在 Electron 渲染进程中执行，同时具备 DOM 和 Node.js API。入口脚本 `scripts/test.sh` 的逻辑非常直接：确保依赖安装完毕、按需下载匹配版本的 Electron，然后直接用 Electron 可执行文件加载 `test/unit/electron/index.js`。这个入口本身就是一个千余行的 mocha 编排器，它注册 `vscode-file` 等特权协议、接管崩溃报告，并以 TDD 接口加载全部测试文件。

Sources: [README.md](test/unit/README.md#L3-L16)、[test.sh](scripts/test.sh#L36-L47)、[index.js](test/unit/electron/index.js#L10-L30)

三个运行器的定位各不相同：

| 运行器 | 启动命令 | 宿主环境 | 适用层级与说明 |
|--------|----------|----------|----------------|
| Electron | `scripts/test.sh`（Windows: `test.bat`） | Electron 渲染进程（DOM + Node API） | 全部单元测试的默认运行方式，最接近产品环境 |
| Node.js | `pnpm run test-node` | 纯 Node 进程（mocha CLI 直启） | 快速运行子集，脚本经 `test/unit/node/index.ts` 编排 |
| 浏览器 | `pnpm run test-browser --browser chromium --browser webkit` | Playwright 驱动的 chromium/webkit | 仅 `common` 与 `browser` 层的测试，是持续构建的一部分 |

Sources: [README.md](test/unit/README.md#L18-L31)、[package.json](package.json#L22-L24)

值得注意的是三个运行器共享同一套**调度与稳定性选项**，这也是 VS Code 单元测试工程化的核心：`--workers <n>` 将测试文件分发给多个并行进程（每个 worker 是独立的 Electron 或浏览器实例）；`--isolate` 让每个测试文件在全新的窗口中单独运行，避免文件间通过全局注册表产生隐式依赖；`--rerun-failed-files <count>` 对失败用例在新窗口中重试，用于对抗环境噪声；`--runList=<file>` 则接受一个测试文件清单——配合 `build/ripple` 工具计算"本次变更可能影响哪些测试"，即可实现按变更范围选择性执行测试。默认超时在本地为 5 秒、CI 中为 30 秒（通过 `BUILD_ARTIFACTSTAGINGDIRECTORY` 或 `GITHUB_WORKSPACE` 环境变量识别 CI），mocha 全局配置为 TDD 接口（`suite`/`test`）。

Sources: [README.md](test/unit/README.md#L35-L59)、[.mocharc.json](test/.mocharc.json#L1-L6)、[index.ts](test/unit/node/index.ts#L9-L51)

## 集成测试：真实外部 API 与扩展宿主

集成测试由 `scripts/test-integration.sh` 编排，分为性质不同的两半。**前半部分是 Node.js 集成测试**：以 `**/*.integrationTest.js` 为匹配模式，复用单元测试的 Electron 运行器执行，但会显式排除 Agent Host E2E 套件（它们由独立的 `scripts/test-agent-host-e2e.sh` 以隔离进程并行运行）。这一半测试的文件约定是 `*.integrationTest.ts`，官方指南将其定义为"针对真实外部 API 的测试"。

Sources: [test-integration.sh](scripts/test-integration.sh#L233-L244)、[test-integration.sh](scripts/test-integration.sh#L83-L88)、[writing-tests.instructions.md](.github/instructions/writing-tests.instructions.md#L10-L15)

**后半部分是扩展宿主测试**：每个套件都会启动一个**真实的 VS Code 实例**，通过 `--extensionDevelopmentPath`（被测扩展）与 `--extensionTestsPath`（测试代码）参数把测试注入扩展宿主，例如 API 测试套件直接打开 `extensions/vscode-api-tests/testWorkspace` 工作区。为了隔离，所有实例都以一组受控参数启动：禁用遥测/实验/更新/扩展、使用内存密钥存储、禁用工作区信任，并为每个套件分配独立的临时 user-data 目录与日志目录。编排脚本还会基于 Linux CI 上的历史耗时估算，把各套件分组**并行执行**（如耗时 45 秒的 API folder 套件与 5 秒的 API workspace 归入同一组）。

Sources: [test-integration.sh](scripts/test-integration.sh#L269-L270)、[test-integration.sh](scripts/test-integration.sh#L286-L324)、[test-integration.sh](scripts/test-integration.sh#L372-L395)

扩展宿主测试的套件清单（由脚本中的 `KNOWN_SUITES` 与 `.vscode-test.js` 共同定义）如下：

| 套件 | 类型 | 说明 |
|------|------|------|
| api-folder / api-workspace | VS Code API | 以 `vscode-api-tests` 扩展验证稳定 API 与提案 API |
| colorize / terminal-suggest / markdown / emmet / git / git-base / ipynb / notebook-renderers / configuration-editing / github-authentication / copilot | 扩展功能 | 各内置扩展在扩展宿主中的行为验证 |
| css / html / json | 语言服务器 | 独立运行的 CommonJS 测试 |

Sources: [test-integration.sh](scripts/test-integration.sh#L83-L88)、[test-integration.sh](scripts/test-integration.sh#L358-L368)

`.vscode-test.js` 是这层测试的声明式注册表：它基于 `@vscode/test-cli` 的 `defineConfig` 列出所有"选择参与测试"的扩展及其工作区配置，并统一附加隔离参数。一个关键设计是 `useInstallation`——桌面配置默认通过 `INTEGRATION_TEST_ELECTRON_PATH` 环境变量指向真实构建，否则回退到源码启动的 `scripts/code.sh`，这使得"针对发布构建跑集成测试"成为可能。在 CI 环境中，配置还会自动切换为 mocha-multi-reporters 并生成 JUnit 报告。除 Electron 之外，集成测试还有浏览器变体（`scripts/test-web-integration.sh`）与远程变体（`scripts/test-remote-integration.sh`），README 中说明了通过 `VSCODE_REMOTE_SERVER_PATH` 包含远程测试的方式。

Sources: [.vscode-test.js](.vscode-test.js#L26-L114)、[.vscode-test.js](.vscode-test.js#L116-L154)、[browser/README.md](test/integration/browser/README.md#L11-L29)

## 冒烟测试：针对打包产物的端到端 UI 场景

冒烟测试回答的问题是："一个真实启动的 VS Code，能否完成用户会做的那些关键操作？"它运行在**已编译的应用**上（源码构建或 `--build` 指定的打包产物），并复用仓库根的 `pnpm run smoketest` 入口——该脚本先执行 `preLaunch` 检查、编译冒烟测试自身，再以 mocha 运行。测试对 UI 的操控能力来自独立的 `test/automation` 包：一个"自动化驱动器"，从外部进程连接到运行中的 VS Code 并模拟用户交互。

Sources: [package.json](package.json#L76-L77)、[README.md](test/automation/README.md#L1-L4)

驱动器与测试场景是严格分离的两层：`test/automation/src/` 提供面向 UI 概念的页面对象（`application.ts`、`editor.ts`、`explorer.ts`、`quickaccess.ts`、`terminal.ts` 等）以及三套启动通道（`electron.ts`、`playwrightElectron.ts`、`playwrightBrowser.ts`）；而 `test/smoke/src/areas/` 下的每个目录是一组业务场景套件，由 `main.ts` 统一注册——覆盖 workbench 数据丢失防护、首选项、搜索、笔记本、语言、状态栏、扩展安装、多根工作区、终端、任务、Chat、无障碍、Agents Window、策略等真实用户旅程。冒烟测试支持四种运行模式：源码构建（Electron）、`--web`（浏览器，需 distro）、`--build <path>`（指定打包产物）与 `--remote`（远程场景），并可通过 `--shard INDEX/TOTAL` 分片、`--tracing` 记录 Playwright 追踪、`-g` 过滤用例。

Sources: [main.ts](test/smoke/src/main.ts#L22-L60)、[README.md](test/smoke/README.md#L5-L25)、[README.md](test/smoke/README.md#L48-L56)

冒烟测试模式速查：

| 模式 | 命令片段 | 被测对象 |
|------|----------|----------|
| 源码 | `pnpm run smoketest` | 本地编译出的 Electron 应用 |
| Web | `pnpm run smoketest --web --browser chromium` | 浏览器端构建（需 distro） |
| 打包产物 | `pnpm run smoketest --build <path>` | 指定版本的安装产物（含 Insiders/Stable） |
| 远程 | `pnpm run smoketest --build <path> --remote` | 远程开发场景 |

Sources: [README.md](test/smoke/README.md#L5-L25)

## 发布健全性测试：对已发布构建的最后防线

健全性测试与前三个层级有本质区别：它不接触你的源码构建，而是验证**已经发布到用户更新通道的构建**。其 README 将其定位为"针对已发布 VS Code 构建的自动化端到端发布健全性测试，验证关键功能在不同平台与安装方式下的表现"。运行时必须提供两个参数：`--commit`（被测提交）与 `--quality`（`stable`/`insider`/`exploration`），默认通过 `update.code.visualstudio.com` 更新服务解析并下载对应构建（附带 SHA-256 校验）；对于从未发布的验证构建（如 SDK canary），可用 `--artifacts-dir` 从流水线工件目录解析。

Sources: [README.md](test/sanity/README.md#L3-L8)、[README.md](test/sanity/README.md#L54-L68)

健全性测试的可移植性来自一套**能力探测模型**：`detectors.ts` 定义的 `Capability` 枚举覆盖操作系统（linux/darwin/windows/alpine）、架构（x64/arm64/arm32）、包管理器、桌面/浏览器/WSL/GitHub 账号等，`detectCapabilities()` 在启动时探测当前环境并填充能力集合。`main.ts` 构建 `TestContext` 后按能力**注册并按需跳过**六个测试模块——CLI、桌面安装、服务器、服务器 Web、WSL 与 Dev Tunnel，外加独立的 Copilot Shim 包生命周期套件。这意味着同一份测试代码可以在任何目标机上运行，不满足前置条件的用例自动跳过而非误报。

Sources: [detectors.ts](test/sanity/src/detectors.ts#L13-L32)、[main.ts](test/sanity/src/main.ts#L32-L54)

主要命令行选项如下：

| 选项 | 说明 |
|------|------|
| `--commit` / `--quality` | 必填：被测提交与质量通道（stable/insider/exploration） |
| `--no-signing-check` | 跳过 Authenticode/codesign 签名校验 |
| `--no-headless` | 桌面测试以可见 UI 运行 |
| `--no-cleanup` | 保留每次测试下载的文件 |
| `--artifacts-dir <path>` | 从流水线工件而非更新服务解析构建（用于未发布构建） |
| `--screenshots-dir` / `--crash-dumps-dir` | 收集失败截图、应用日志与崩溃转储 |
| `--timeout <sec>` | 单用例超时（默认 600 秒） |

Sources: [README.md](test/sanity/README.md#L13-L36)

在 CI 中，健全性测试由一条**手动触发**的 Azure Pipelines 驱动（`pr: none`、`trigger: none`），参数化指定被测构建的质量与提交；它为每个目标平台生成独立任务——macOS x64/arm64、Windows x64/arm64、Alpine、CentOS Stream、Debian 系发行版等，全部通过共享模板 `common/sanity-tests.yml` 实例化。模板按平台选择执行脚本：Windows 用 `run-win32.cmd`（内含 WSL 固定版本安装与 Ubuntu 导入）、macOS 用 `run-macOS.sh`（安装 Playwright WebKit）、Ubuntu 用 `run-ubuntu.sh`（准备 X11/Chromium/Snap 守护进程）、容器环境用 `run-docker.sh`；此外对 Linux DEB/RPM 安装包还会追加一轮 `--setuid-sandbox` 的验证，确保包在禁用命名空间沙箱时也能启动。所有任务以 `continueOnError: true` 运行，统一产出 JUnit 结果、截图与崩溃转储工件。

Sources: [product-sanity-tests.yml](build/azure-pipelines/product-sanity-tests.yml#L1-L25)、[product-sanity-tests.yml](build/azure-pipelines/product-sanity-tests.yml#L46-L79)、[sanity-tests.yml](build/azure-pipelines/common/sanity-tests.yml#L236-L308)、[sanity-tests.yml](build/azure-pipelines/common/sanity-tests.yml#L331-L347)

## CI 中的测试编排：PR 门禁、每日 flaky 检测与发布门禁

三个外部触发点把测试体系织入研发流程。理解它的前提是知道两类 CI 系统（GitHub Actions 与 Azure Pipelines）的分工：**PR 门禁**在 GitHub Actions 上运行单元、集成、冒烟与 Agent Host E2E；**每日 flaky 检测**与**发布健全性**在 Azure Pipelines 上按计划或手动触发。

```mermaid
flowchart LR
    PR["Pull Request"] --> DC["Detect Changes<br/>计算受影响的测试"]
    DC --> J1["Electron-Unit<br/>(electron / node 分机)"]
    DC --> J2["Browser-Unit<br/>(chromium / webkit)"]
    DC --> J3["Electron 集成测试<br/>node + 扩展宿主套件"]
    DC --> J4["Browser/Remote 集成"]
    DC --> J5["Electron-Smoke<br/>分片运行"]
    DC --> J6["Agent-Host-E2E"]
    SCH["每日 cron 06:00 UTC"] --> FLAKY["product-smoke-flaky.yml<br/>每平台构建一次，<br/>unit/integration/smoke 各重复 20 次"]
    FLAKY --> SLACK["SmokeFlaky 函数汇总<br/>→ Slack #build"]
    PUB["构建已发布"] --> SAN["product-sanity-tests.yml<br/>手动触发，按平台矩阵安装验证"]
```

Sources: [pr-linux-test.yml](.github/workflows/pr-linux-test.yml#L51-L87)、[product-smoke-flaky.yml](build/azure-pipelines/product-smoke-flaky.yml#L1-L29)、[product-sanity-tests.yml](build/azure-pipelines/product-sanity-tests.yml#L1-L25)

PR 流水线的核心思想是**按影响范围裁剪**：`pr-linux-test.yml` 作为可复用 workflow，接收一组"受影响"布尔输入（如 `electron_unit_affected`、`browser_unit_affected`、`electron_smoke_affected`），为 false 时整个作业跳过；作业内部通过 `TEST_SELECTION` 标志只运行 Detect Changes 作业上传的测试计划工件（如 `unit.txt`、`integration.txt`）中列出的文件——这正是上一节 `--runList` 机制在 CI 中的落点。Linux 上的单元测试甚至按 "Electron 单元（electron）" 与 "Electron 单元" 拆分到不同机器，以控制单个作业的时长。

Sources: [pr-linux-test.yml](.github/workflows/pr-linux-test.yml#L10-L49)、[pr-linux-test.yml](.github/workflows/pr-linux-test.yml#L51-L87)

每日 flaky 检测流水线则从另一个方向守护稳定性：它刻意**从源码构建**（而非依赖发布产物，以免错过每日计划），然后为 Linux/Windows/macOS 各生成一次构建，供并行的 Unit、Integration、Smoke 作业复用；每个套件重复 **20 次**，每次迭代是独立的时间线记录，由 vscode-probot 的 `SmokeFlaky` Azure Function 读取构建时间线统计通过率，并把摘要发到 Slack 的 #build 频道。这与 PR 门禁中 `--rerun-failed-files` 的窗口级重试形成互补：前者在时间维度上采样环境噪声，后者在单次运行中对抗噪声。

Sources: [product-smoke-flaky.yml](build/azure-pipelines/product-smoke-flaky.yml#L1-L29)、[README.md](test/unit/README.md#L3-L16)

## 如何选择测试层级

为变更选择测试层级时，可以依据"被验证的对象"来做决策，下表给出经验法则：

| 你修改的是…… | 优先补充的测试 | 理由 |
|----------------|----------------|------|
| `src/vs` 下的模块逻辑 | 单元测试（`*.test.ts`，放在对应 `test/` 目录） | 快速、可精确断言内部行为 |
| 对外部系统/API 的使用方式 | 集成测试（`*.integrationTest.ts`） | 需要真实外部 API 验证协议契约 |
| 扩展或其贡献点行为 | 扩展宿主测试（`.vscode-test.js` 中注册） | 必须在真实扩展宿主中运行 |
| 用户可见的端到端场景 | 冒烟测试（`test/smoke/src/areas/`） | 验证打包产物上的完整用户旅程 |
| 安装器/包格式/更新服务 | 健全性测试（`test/sanity`） | 只有发布产物才能暴露安装层问题 |

同时记住体系内置的稳定性机制，避免重复造轮子：单元测试的 `ensureNoDisposablesAreLeakedInTestSuite()` 会在套件结束时装配并断言无 Disposable 泄漏；冒烟测试的 README 明确警告了 workbench **状态共享**与**单例**（文件路径、TCP 端口、IPC 句柄）两类陷阱——任何测试都应能与其他套件甚至自身并行运行。

Sources: [writing-tests.instructions.md](.github/instructions/writing-tests.instructions.md#L32-L45)、[README.md](test/smoke/README.md#L198-L206)

## 下一步阅读

本页给出了测试体系的宏观地图。要动手编写测试，请继续阅读：[编写单元测试：mocha 用例组织与 Disposable 泄漏防护](24-bian-xie-dan-yuan-ce-shi-mocha-yong-li-zu-zhi-yu-disposable-xie-lou-fang-hu)（TDD 接口、teardown 模式与泄漏防护的完整实践）；要深入 UI 自动化，请阅读：[UI 自动化测试：Playwright 冒烟测试与组件夹具](25-ui-zi-dong-hua-ce-shi-playwright-mou-yan-ce-shi-yu-zu-jian-jia-ju)（automation 驱动器与组件夹具细节）；若想了解测试所依赖的构建与发布流水线全貌，请参考：[CI/CD 与发布流水线：Azure Pipelines 与多平台打包签名](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming)。