本页是进入 Code - OSS（VS Code 开源版本）源码世界的第一份实操指南。阅读并跟随本页操作后，你将完成从克隆仓库到亲手启动一个由源码构建的 VS Code 窗口的全过程。内容覆盖三件事：准备符合版本硬约束的开发环境、用 pnpm 完成依赖安装、执行首次构建并运行。构建系统的内部原理与 watch 增量开发流程分别在后续页面展开，本页只保证你"能跑起来"。

## 从克隆到运行：全景路线图

在动手之前，先建立对整个流程的心智模型。一次完整的"上手"由五个阶段组成，其中依赖安装阶段包含自动化校验关卡，首次启动阶段包含自动补齐构建产物的 preLaunch 逻辑——理解这张图后，后面每一步出错时你都能定位自己处在哪个环节。

```mermaid
flowchart TD
    A["克隆仓库"] --> B["准备 Node.js 与 pnpm<br>(版本有硬约束)"]
    B --> C["pnpm install"]
    C --> D{"preinstall 校验"}
    D -- "Node 版本不符" --> E["报错退出<br>对照 .nvmrc"]
    D -- "包管理器不是 pnpm" --> F["报错退出<br>提示安装 pnpm"]
    D -- "Windows 缺 C++ 工具链" --> G["报错退出<br>提示安装 Visual Studio"]
    D -- "校验通过" --> H["下载 Electron 头文件<br>供原生模块编译"]
    H --> I["下载依赖并编译原生模块"]
    I --> J["postinstall 编排:<br>并行安装 build / remote 等独立根"]
    J --> K["pnpm run compile<br>(或 watch 进入增量开发)"]
    K --> L["运行 scripts/code.bat 或 code.sh"]
    L --> M["preLaunch 自动补齐:<br>node_modules → Electron → out → 内置扩展"]
    M --> N["Code - OSS 窗口启动"]
```

图中的 D、H、J、M 四个环节全部由仓库脚本自动完成，你不需要手动执行它们——这正是本仓库对新手友好的地方：`pnpm install` 和启动脚本把大量准备工作封装在了钩子里。

Sources: [package.json](package.json#L31-L32)，[scripts/code.bat](scripts/code.bat#L9-L15)

## 第一步：环境准备与版本硬约束

VS Code 仓库对工具链版本的控制非常严格，这不是官僚作风，而是因为原生模块（如 `node-pty`、`sqlite3`）必须针对特定 Node.js ABI 和 Electron 版本编译，版本漂移会直接导致安装或启动失败。下表列出了你需要准备的全部内容：

| 工具/条件 | 要求 | 版本定义位置 |
| --- | --- | --- |
| Node.js | **v24.22.3 或更新的同主版本**（24.x） | [.nvmrc](.nvmrc#L1) |
| pnpm | 本地安装 pnpm 11 或更新；仓库内部自动切换到锁定的 **12.16.0** | [package.json](package.json#L4) 的 `packageManager` 字段 |
| Git | 常规克隆与检出即可 | — |
| C/C++ 工具链（仅 Windows） | Visual Studio 2026/2022/2019（含 C++ 负载） | [build/npm/preinstall.ts](build/npm/preinstall.ts#L76-L80) |
| Electron 头文件 | 自动下载，目标版本 43.8.13 | [package.json](package.json#L6-L12) 的 `nativeBuild` 字段 |

版本锁定的机制值得新手理解：`.nvmrc` 文件只有一行 `24.22.3`，如果你使用 nvm、fnm 等版本管理器，在仓库目录执行 `nvm use` 或 `fnm use` 即可自动切到正确版本。而 pnpm 的版本控制更精巧——`packageManager` 字段固定了 `pnpm@12.16.0`，配合工作区配置中的 `pmOnFail: download`，任何其他版本的 pnpm 执行仓库命令时会自动下载并切换到锁定版本再运行，因此你本地只需有一个"够新"的 pnpm（11+）作为入口。

Sources: [.nvmrc](.nvmrc#L1)，[package.json](package.json#L4-L12)，[pnpm-workspace.yaml](pnpm-workspace.yaml#L86-L92)，[CONTRIBUTING.md](CONTRIBUTING.md#L93-L97)

## 第二步：pnpm install——一条命令背后的三道关卡

在仓库根目录执行：

```bash
pnpm install
```

这条命令会触发两段自定义钩子脚本（`preinstall` 与 `postinstall`），它们承担了环境校验、多工作区安装编排等关键工作。理解它们的内容，能让你在出错时快速自救。

### 关卡一：preinstall 环境校验

`preinstall` 脚本在任何依赖下载之前依次执行四项检查。第一项是 Node.js 版本校验：脚本读取 `.nvmrc` 中的目标版本，要求运行中的 Node 与其**主版本相同**且次版本/补丁版本不低于目标，否则打印红色错误并中止——错误信息会明确告诉你"请使用 .nvmrc 指定的 v24.22.3 或更新的同主版本"。设置环境变量 `VSCODE_SKIP_NODE_VERSION_CHECK` 可以跳过此检查（仅建议明确知道后果时使用）。

第二项是包管理器校验：脚本从 `npm_config_user_agent` 识别当前使用的包管理器，如果你用 npm 或 yarn 触发了安装，会得到 "This repository uses pnpm. Run `pnpm install`." 的明确提示；如果 pnpm 版本过旧、无法自动切换到锁定的 12.16.0，错误信息还会给出 `pnpm self-update 12.16.0` 或 `npm install -g pnpm@12.16.0` 的修复命令。

第三项是 Windows 专属的 C++ 工具链检查：脚本扫描 Visual Studio 2026/2022/2019 的常见安装路径（也支持通过 `vs2026_install` / `vs2022_install` / `vs2019_install` 环境变量指定自定义路径），找不到就报 "Invalid C/C++ Compiler Toolchain"。第四项是架构一致性提醒：如果 Node.js 进程架构与操作系统架构不一致（例如在 64 位系统上装了 32 位 Node），会警告这将显著拖慢构建。

校验全部通过后，preinstall 会下载 Electron 头文件——这是后续编译原生模块的前提，disturl 与 target 版本均来自根 `package.json` 的 `nativeBuild` 字段，无需手动配置。

Sources: [build/npm/preinstall.ts](build/npm/preinstall.ts#L19-L46)，[build/npm/preinstall.ts](build/npm/preinstall.ts#L48-L70)，[build/npm/preinstall.ts](build/npm/preinstall.ts#L116-L146)，[build/lib/pnpm.ts](build/lib/pnpm.ts#L71-L91)

### 安装体量与多根工作区

这个仓库不是单一的 npm 包，而是一个 pnpm 多根工作区（monorepo）。根 `pnpm-workspace.yaml` 声明了五十余个成员包，包括 `extensions/` 下所有功能型内置扩展、`test/` 下的各类测试套件、`scripts/` 工具包等；此外 `build/` 和 `remote/` 两个目录各自拥有独立的 `pnpm-workspace.yaml` 与 `pnpm-lock.yaml`，是真正独立的安装根。工作区采用 `nodeLinker: isolated` 隔离链接模式，并显式禁止按包名提升工作区包——因为 `emmet`、`gulp`、`npm`、`git` 这些扩展名与知名 npm 包重名，提升会遮蔽真正的依赖。

另一个新手需要知道的策略是供应链防护：`minimumReleaseAge: 10080` 要求所有依赖发布满 7 天才会被安装（防 supply chain 攻击），仅对 `@vscode/*`、`electron`、`typescript`、`playwright` 等核心高频包豁免；`strictDepBuilds: true` 配合 `allowBuilds` 白名单精确控制哪些原生模块允许执行构建脚本。因此首次安装可能比一般项目慢，且耗时主要在原生模块编译上，属正常现象。

Sources: [pnpm-workspace.yaml](pnpm-workspace.yaml#L1-L59)，[pnpm-workspace.yaml](pnpm-workspace.yaml#L60-L83)，[pnpm-workspace.yaml](pnpm-workspace.yaml#L96-L98)

### 关卡二：postinstall 编排与收尾

依赖下载完成后，`postinstall` 脚本接管剩余工作。它把安装任务分成两组并行执行：**原生编译根**（`build/`、`remote/`、`.build/distro/npm/remote`）各自独立安装并编译原生模块，因为它们的 node_modules 互相独立、且 preinstall 已提前装好头文件，并行不会争抢 node-gyp 缓存（如需串行可设 `VSCODE_SEQUENTIAL_NATIVE_INSTALLS`）；**JS-only 根**（各扩展与测试包）则以 `min(CPU 核数, 8)` 的并发度批量安装。

收尾阶段还会自动完成几件事：确保 Electron 类型声明就绪、清理过期的 postinstall 状态文件、设置 `git config pull.rebase merges` 与 blame 忽略文件，并把 agent 工具的配置文件软链接到规范位置。看到命令结束后没有任何红色输出，即代表安装成功。

Sources: [build/npm/postinstall.ts](build/npm/postinstall.ts#L208-L276)，[build/npm/postinstall.ts](build/npm/postinstall.ts#L244-L259)

## 第三步：首次构建

依赖就绪后即可执行首次编译：

```bash
pnpm run compile
```

这条命令借助 `npm-run-all2` **并行**执行两个子任务：`compile-client`（调用 gulp 编译主客户端）与 `compile-copilot`（编译 copilot 扩展）。注意仓库的官方口径：**必须构建完整产品才能成功运行，只构建客户端是不够的**——`compile` 与 `watch` 都会覆盖客户端和 `extensions/` 下的全部内置扩展。首次编译耗时较长属正常现象，产物输出到根目录的 `out/` 文件夹。

如果你打算马上进入日常开发，也可以直接用 `pnpm run watch` 替代一次性编译——它并行启动四路监视（客户端转译、客户端编译、扩展编译、copilot 编译），修改源码后自动增量重编译。watch 模式的细节与调试工作流将在下一页展开，本页只需记住：**一次性构建用 `compile`，持续开发用 `watch`**。

| 命令 | 行为 | 适用场景 |
| --- | --- | --- |
| `pnpm run compile` | 一次性并行编译客户端 + copilot 扩展 | 首次构建、CI 验证 |
| `pnpm run watch` | 并行监视四路增量编译 | 日常开发 |
| `pnpm run build-fast` | 新一代快速构建入口 | 大型构建优化（进阶） |
| `pnpm run typecheck-client` | 仅做 TypeScript 类型检查 | 快速验证类型改动 |

Sources: [package.json](package.json#L33-L36)，[package.json](package.json#L44-L45)，[.agents/skills/launch/SKILL.md](.agents/skills/launch/SKILL.md#L28-L30)

## 第四步：首次运行——启动你的第一个 Code - OSS

编译完成后，运行对应平台的启动脚本（Windows 用 `code.bat`，macOS/Linux 用 `code.sh`）：

```bash
.\scripts\code.bat    # Windows
./scripts/code.sh     # macOS / Linux
```

这个脚本的工作方式对新手非常友好：它先执行 `build/lib/preLaunch.ts` 做运行前自检，自动补齐一切缺失的准备项——发现没有 `node_modules` 就补跑 `pnpm install`，发现没有 Electron 就执行 `pnpm run electron` 下载对应平台的二进制（存放于 `.build/electron/`），发现没有 `out/` 编译产物就补跑 `pnpm run compile`，最后同步内置扩展。全部就绪后，脚本以开发模式启动 Electron 可执行文件：设置 `NODE_ENV=development`、`VSCODE_DEV=1`、`ELECTRON_ENABLE_LOGGING=1` 等环境变量，并禁用 `vscode.vscode-api-tests` 测试扩展。片刻之后，一个由你本机源码构建出的 VS Code 窗口就会出现在屏幕上。

| 启动脚本 | 形态 | 说明 |
| --- | --- | --- |
| `scripts/code.bat` / `code.sh` | 桌面应用（Electron） | 绝大多数贡献场景的入口 |
| `scripts/code-web.bat` / `code-web.sh` | 浏览器版（无服务端） | 需要 Node 可执行文件，脚本会自动下载 |
| `scripts/code-server.bat` / `code-server.sh` | 远程服务器形态 | server 层开发用 |

值得注意的是，根 `package.json` 中已废弃的 `pnpm run web` 命令会直接提示你改用 `./scripts/code-server` 或 `./scripts/code-web`，这是历史命令迁移的痕迹。三个启动变体共享同一套 preLaunch 自检逻辑，区别仅在最终以何种形态拉起进程。

Sources: [scripts/code.bat](scripts/code.bat#L9-L49)，[build/lib/preLaunch.ts](build/lib/preLaunch.ts#L30-L59)，[scripts/code-web.bat](scripts/code-web.bat#L9-L24)，[scripts/code-server.bat](scripts/code-server.bat#L9-L33)，[package.json](package.json#L87)

## Windows 环境特别说明

如果你正在 Windows 上阅读本页（很可能如此），有三点需要特别留意。首先是 **C++ 工具链是硬性前置条件**：原生模块（如 `node-pty`）必须在本地编译，preinstall 会扫描 Visual Studio 2026、2022、2019 的默认安装路径，均未命中则中止安装；若你把 Visual Studio 装在自定义位置，设置形如 `set vs2022_install=<路径>` 的环境变量即可，错误信息中会给出这个提示。

其次是**使用 `.bat` 系列脚本而非手动执行底层命令**：`code.bat`、`code-web.bat`、`code-server.bat` 封装了 Windows 特有的路径解析与环境变量设置，直接调用底层命令容易遗漏配置。最后是架构一致性问题：从 Node.js 官网下载安装包时请选择与系统架构匹配的版本（绝大多数现代机器为 x64），否则 preinstall 的 "ARCHITECTURE MISMATCH" 警告意味着构建时间可能大幅增加。

Sources: [build/npm/preinstall.ts](build/npm/preinstall.ts#L56-L63)，[build/npm/preinstall.ts](build/npm/preinstall.ts#L72-L114)，[build/npm/preinstall.ts](build/npm/preinstall.ts#L67-L70)

## 替代路径：Dev Container 一键环境

如果本机环境难以满足上述要求（尤其是 Windows 工具链），仓库提供了开箱即用的开发容器方案：`.devcontainer/` 目录包含完整的容器定义，支持本地 Docker 和 GitHub Codespaces 两种用法。对资源的要求是 **Docker 至少 4 核 8 GB 内存（推荐 9 GB）**，容器定义中也声明了 `hostRequirements.memory: 9gb`。

容器创建完成后，`post-create.sh` 会自动执行三步：安装 `packageManager` 字段锁定的 pnpm 版本、运行 `pnpm install`、执行 `pnpm run electron` 下载 Electron——恰好是本页第二、三步的自动化版本。由于容器内没有显示器，图形界面通过 VNC 访问：web 客户端在端口 6080（`http://localhost:6080`），VNC 协议端口为 5901，默认密码 `vscode`。在容器内启动 Code - OSS 的命令与本地完全一致：`pnpm install` 后执行 `bash scripts/code.sh`，窗口会出现在 VNC 桌面中。

Sources: [.devcontainer/README.md](.devcontainer/README.md#L11-L13)，[.devcontainer/devcontainer.json](.devcontainer/devcontainer.json#L36-L52)，[.devcontainer/post-create.sh](.devcontainer/post-create.sh#L1-L7)，[.devcontainer/README.md](.devcontainer/README.md#L88-L93)

## 常见问题排查

新手在首次上手时遇到的问题高度集中，几乎都能对应到 preinstall 的某个校验关卡。下表汇总了最典型的报错与修复方式：

| 报错/现象 | 根因 | 修复方式 |
| --- | --- | --- |
| `Please use Node.js v24.22.3 or newer with the same major version (24)...` | Node 版本低于 `.nvmrc` 要求或主版本不同 | 在仓库目录执行 `nvm use` / `fnm use` 切换版本 |
| `This repository uses pnpm. Run pnpm install.` | 用 npm/yarn 触发了安装 | 全局安装 pnpm 后从仓库根目录执行 `pnpm install` |
| `This repository uses pnpm 12.16.0..., but pnpm x.y.z didn't switch to it` | 本地 pnpm 过旧无法自动切换，或 `--pm-on-fail` 关闭了切换 | `pnpm self-update 12.16.0` 或 `npm install -g pnpm@12.16.0` |
| `Invalid C/C++ Compiler Toolchain`（仅 Windows） | 未检测到 Visual Studio C++ 工具链 | 安装 VS 2019/2022/2026 的 C++ 负载，或设置 `vs2022_install` 等环境变量 |
| `ARCHITECTURE MISMATCH` 警告 | Node 进程架构与系统架构不一致 | 重装与系统架构匹配的 Node.js |
| 启动后窗口异常或行为不符预期 | 拉取新代码后 `node_modules` 或 `out/` 过期 | 重跑 `pnpm install` 与 `pnpm run compile` |

最后一条值得展开：preLaunch 的自检只判断产物**是否存在**，不判断是否**过期**——拉取代码、切换分支或依赖清单变更后，需要主动重跑安装与构建，否则运行的还是旧产物。

Sources: [build/npm/preinstall.ts](build/npm/preinstall.ts#L40-L54)，[build/lib/pnpm.ts](build/lib/pnpm.ts#L85-L88)，[build/lib/preLaunch.ts](build/lib/preLaunch.ts#L30-L49)，[.agents/skills/launch/SKILL.md](.agents/skills/launch/SKILL.md#L30)

## 下一步去哪里

到此为止，你已经拥有一个可运行的源码构建版 VS Code。建议按以下顺序继续深入：

1. **[开发工作流：watch 编译监视、调试与变更验证实践](3-kai-fa-gong-zuo-liu-watch-bian-yi-jian-shi-diao-shi-yu-bian-geng-yan-zheng-shi-jian)** —— 学会用 watch 增量编译、打断点调试，把"能跑起来"升级为"能高效改代码"；
2. **[分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)** —— 理解你刚编译出来的产物在架构上由哪些层组成；
3. **[构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng)** —— 深入本页被"黑盒化"的 compile/watch 背后的 gulp 任务体系；
4. 需要验证改动时，查阅 **[测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi)**。

如果你还没读过 **[项目概览：Code - OSS 与 Visual Studio Code 的定位与价值](1-xiang-mu-gai-lan-code-oss-yu-visual-studio-code-de-ding-wei-yu-jie-zhi)**，建议回头补上，它解释了本仓库与微软官方发行版的关系——这会影响你理解后续页面中 "distro" 相关的概念。