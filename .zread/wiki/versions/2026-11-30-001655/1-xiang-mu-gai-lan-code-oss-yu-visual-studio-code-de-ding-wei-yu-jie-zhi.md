本页是整个知识库的入口，面向初次接触本仓库的开发者。它回答三个基础问题：这个仓库里到底是什么、它与你在日常使用的 Visual Studio Code 是什么关系、以及作为一个超过 2 万行扩展 API 定义、上百个内置扩展的超大型工程，新手应该按什么顺序理解它。阅读完本页后，你将建立一张"仓库地图"，为后续的环境搭建、架构深潜与贡献实践奠定坐标。

Sources: [README.md](README.md#L1-L7)

## 一份代码，两个产品

理解这个仓库的第一把钥匙，是分清 **Code - OSS** 与 **Visual Studio Code** 这两个名字。官方仓库 README 中给出了权威定义：本仓库（"`Code - OSS`"）是 Microsoft 与社区一起开发 Visual Studio Code 产品的地方——不仅代码和 Issue 在这里处理，路线图、月度迭代计划与里程碑也在此公开。

Sources: [README.md](README.md#L5-L7)

而你在官网下载的 Visual Studio Code，则是 Code - OSS 仓库的一个**发行版（distribution）**：它带有 Microsoft 专属的定制内容，并遵循传统的 Microsoft 产品许可协议发布。换句话说，两者共享同一套核心代码，差别在于许可方式与商业定制。下表概括了这一核心区别：

| 维度 | Code - OSS（本仓库构建） | Visual Studio Code（官网发行版） |
|------|--------------------------|----------------------------------|
| 许可协议 | MIT 开源协议 | Microsoft 产品许可（专有） |
| 产品标识 | `Code - OSS` / `code-oss` | Visual Studio Code |
| 用户数据目录 | `.vscode-oss` | `.vscode` |
| 获取方式 | 从源码自行构建 | 官网直接下载安装包 |
| 定制内容 | 纯开源核心 | 附加 Microsoft 专属定制 |

Sources: [README.md](README.md#L9-L19)

这种"一份代码、两种形态"的策略同样反映在产品配置文件 `product.json` 中：仓库默认构建出的应用名为 `code-oss`，数据目录为 `.vscode-oss`，远程服务器组件为 `code-server-oss`，隧道组件为 `code-tunnel-oss`，且许可证明确标注为 MIT。这份配置文件正是发行时替换品牌信息、应用 ID、图标与内置扩展清单的单一入口。

Sources: [product.json](product.json#L1-L38)

许可证层面，仓库根目录的 `LICENSE.txt` 采用标准 MIT 协议，版权归 "2015 - present Microsoft Corporation" 所有，允许自由使用、复制、修改、合并、发布与分发。这是你以学习或二次开发为目的接触本仓库时最重要的法律事实：核心代码完全开放。

Sources: [LICENSE.txt](LICENSE.txt#L1-L21)

## 核心价值：编辑器 + 工具链 + 扩展生态

Visual Studio Code 的产品定位可以概括为：**以代码编辑器的简洁性，覆盖开发者核心的"编辑—构建—调试"循环**。它提供全面的代码编辑、导航与理解能力，配合轻量级调试与丰富的扩展模型，按月迭代发布新特性，支持 Windows、macOS 与 Linux 三大平台，并另有每日更新的 Insiders 版本供尝鲜。

Sources: [README.md](README.md#L15-L19)

从仓库组成看，这份价值由三大板块共同支撑。其一是 **Monaco 编辑器内核**——editor 层的代码同时以独立 npm 包 `monaco-editor-core` 的形式对外发布，由构建脚本自动生成类型声明并通过 `gulp editor-distro` 任务打包；其二是**内置扩展体系**，位于 `extensions/` 目录，包含众多语言的语法高亮（grammars）与代码片段（snippets），提供富语言支持（如内联建议、跳转定义）的扩展以 `language-features` 后缀命名；其三是**扩展 API 契约**，集中定义在 `src/vscode-dts/vscode.d.ts`——单文件超过两万一千行，以 `declare module 'vscode'` 的形式对外暴露整个扩展世界的接口。

Sources: [README.md](README.md#L49-L55)

## 技术栈速览

作为新手，掌握仓库的工程化标识有助于理解后续所有构建与调试操作。以下事实均可从根目录 `package.json` 直接验证：

| 工程要素 | 值 | 说明 |
|----------|-----|------|
| 包名 | `code-oss-dev` | 开发用主包名，标记 `private: true` 不对外发布 |
| 当前版本 | `1.149.0` | 与产品月度发布节奏对应 |
| 包管理器 | `pnpm@12.16.0` | 通过 `packageManager` 字段锁定版本 |
| 原生运行时 | Electron `43.8.13` | 由 `nativeBuild` 字段指定，支持从源码构建 |
| 许可协议 | MIT | 与 LICENSE.txt 一致 |
| 主入口 | `./out/main.js` | 编译产物入口，`type: module` ES Module 体系 |

Sources: [package.json](package.json#L1-L18)

此外，仓库还包含一个独立的 **Rust** 组件群：根目录下的 `cli/` 目录承载 VS Code 的命令行工具与远程隧道实现，`copilot_shim/` 目录则包含辅助组件，二者均以 Cargo（Rust 包管理器）组织。这意味着参与本仓库可能涉及 TypeScript 与 Rust 双语言栈。

Sources: [cli/Cargo.toml](cli/Cargo.toml#L1-L10)

## 仓库全景导览

面对数十个顶层目录，建议先按"功能域"而非逐个文件的方式建立认知。下图概括了与开发者日常最相关的五大板块：

```mermaid
flowchart TB
    ROOT["microsoft/vscode 仓库根目录"]

    ROOT --> SRC["src/ — 核心源码<br/>TypeScript 主体"]
    ROOT --> EXT["extensions/ — 内置扩展<br/>语法高亮 / 语言特性 / 主题"]
    ROOT --> BUILD["build/ — 构建系统<br/>gulp 任务 / Azure Pipelines / 打包签名"]
    ROOT --> CLI["cli/ + copilot_shim/ — Rust 组件<br/>CLI 与远程隧道"]
    ROOT --> TEST["test/ — 测试体系<br/>unit / integration / smoke / sanity"]

    SRC --> VS["src/vs/ — 分层代码<br/>base / platform / editor / workbench / code / server / sessions"]
    SRC --> DTS["src/vscode-dts/<br/>扩展 API 契约（稳定 + 提案）"]
    EXT --> LANG["*-language-features/<br/>富语言支持扩展"]
    EXT --> GRAMMAR["语法与主题扩展<br/>如 cpp / python / theme-*"]

    style VS fill:#e8f0fe
    style DTS fill:#e8f0fe
```

Sources: [README.md](README.md#L49-L66)

`extensions/` 目录值得特别一提：它既是产品功能的一部分（随安装包分发），也是学习"扩展如何编写"的最佳活教材——从纯语法声明类扩展到带完整 `src/` 的功能型扩展，复杂度阶梯分布。此外，仓库自带 **Dev Container** 配置，在 Docker 环境中提供一键式的构建开发容器，本机路径要求至少 4 核 CPU 与 6 GB 内存（推荐 8 GB），macOS 与 Windows 上推荐使用"在容器卷中克隆仓库"的方式获得更好的磁盘 I/O。

Sources: [README.md](README.md#L57-L66)

## 分层架构鸟瞰

`src/vs/` 是整个产品的代码心脏，内部按严格的层次划分组织。以下依赖图展示了七个层目录之间的关系——下层对上层可见，反向依赖则被仓库自研的 ESLint 规则与分层检查器禁止（这一机制将在"代码质量守护"一页展开）：

```mermaid
flowchart TD
    BASE["base<br/>基础工具库 / 生命周期 / 事件模型"]
    PLAT["platform<br/>平台服务与 IPC 基础设施"]
    EDITOR["editor<br/>Monaco 编辑器内核"]
    WORKBENCH["workbench<br/>UI 框架：布局 / 部件 / 视图"]
    CODE["code<br/>Electron 入口与主进程装配"]
    SERVER["server<br/>远程服务器运行时"]
    SESSIONS["sessions<br/>Agent 会话窗口层"]

    BASE --> PLAT
    PLAT --> EDITOR
    PLAT --> WORKBENCH
    EDITOR --> WORKBENCH
    WORKBENCH --> CODE
    WORKBENCH --> SESSIONS
    PLAT --> SERVER

    style BASE fill:#f0f0f0
    style CODE fill:#e8f0fe
    style SERVER fill:#e8f5e9
    style SESSIONS fill:#e8f5e9
```

Sources: [src/vs](src/vs#L1-L10)

作为初学者，不必现在理解每一层的实现细节。建立"**base 是地基、platform 是服务总线、editor 是编辑器内核、workbench 是 UI 骨架、code 是桌面壳、server 与 sessions 是延伸形态**"的心智模型即可，后续架构篇章会逐层展开。

Sources: [src/vscode-dts/vscode.d.ts](src/vscode-dts/vscode.d.ts#L6-L11)

## 开放协作模式

这个仓库的价值不仅在于代码本身，更在于它公开了商业产品的完整研发过程。除写代码外，README 列举了多种参与方式：提交 Bug 与功能请求并协助验证、评审源码变更（Pull Request）、以及为官方文档仓库贡献从错别字到新内容的修改。

Sources: [README.md](README.md#L21-L27)

反馈渠道同样多元：Stack Overflow 问答、Issue 提交、热门功能请求投票、GitHub Discussions 与 Slack 社区、以及官方 X（Twitter）账号。仓库根目录的 `CONTRIBUTING.md` 进一步规范了 Issue 礼仪——先搜索是否已有重复 Issue、每个问题单独建 Issue、使用 👍/👎 反应代替 "+1" 评论，并强调 VS Code 项目横跨多个仓库，报告前应确认正确的归属仓库。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L20-L51)

需要留意的一点边界：README 中"相关项目"部分指出，部分核心组件与扩展（如调试适配器）存放在独立的 GitHub 仓库中，本仓库并非 VS Code 生态的全部。

Sources: [README.md](README.md#L49-L51)

## 建议的阅读路径

基于目录结构，推荐按以下顺序推进学习。若你的目标是**快速上手开发**，走主线流程；若你已有开发环境、想先理解设计思想，可直接进入 Deep Dive 分支：

1. **主线第 2 步**——[快速开始：环境准备、pnpm 依赖安装与首次构建运行](2-kuai-su-kai-shi-huan-jing-zhun-bei-pnpm-yi-lai-an-zhuang-yu-shou-ci-gou-jian-yun-xing)：动手让代码跑起来，`package.json` 中的 `compile`、`watch` 等脚本将是你的日常工具
2. **主线第 3 步**——[开发工作流：watch 编译监视、调试与变更验证实践](3-kai-fa-gong-zuo-liu-watch-bian-yi-jian-shi-diao-shi-yu-bian-geng-yan-zheng-shi-jian)：掌握修改代码后的验证循环
3. **主线第 4 步**——[贡献之道：Issue 反馈、Pull Request 流程与社区协作渠道](4-gong-xian-zhi-dao-issue-fan-kui-pull-request-liu-cheng-yu-she-qu-xie-zuo-qu-dao)：当你准备回馈社区时
4. **深潜起点**——[分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions)：将本页的架构鸟瞰展开为完整地图

Sources: [package.json](package.json#L20-L58)

若你对编辑器内核本身感兴趣，[editor 层：Monaco 编辑器内核与独立发行版构建](11-editor-ceng-monaco-bian-ji-qi-nei-he-yu-du-li-fa-xing-ban-gou-jian) 会解释本页提到的 `monaco-editor-core` 发布流程；若你想以扩展开发为切入点，[内置扩展解剖：语法高亮、语言特性与主题的目录结构](16-nei-zhi-kuo-zhan-jie-pou-yu-fa-gao-liang-yu-yan-te-xing-yu-zhu-ti-de-mu-lu-jie-gou) 将以 `extensions/` 目录为活教材展开。