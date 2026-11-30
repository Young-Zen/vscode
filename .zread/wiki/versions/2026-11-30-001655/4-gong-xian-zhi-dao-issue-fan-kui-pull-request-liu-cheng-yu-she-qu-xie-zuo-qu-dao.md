即使是初学者，也能在 VS Code 这样的大型开源项目中找到自己的位置——项目的贡献体系刻意设计成"多入口"结构：提问走社区问答、缺陷走 Issue 模板、代码走 Pull Request、安全漏洞则走完全独立的私密通道。本页基于仓库中的真实配置文件（`CONTRIBUTING.md`、`.github/` 目录下的模板与自动化脚本），为你完整还原一条从"发现一个问题"到"代码被合并进 main 分支"的全流程路线。作为入门指南，这里聚焦协作流程本身；环境搭建与代码架构分别由 [快速开始：环境准备、pnpm 依赖安装与首次构建运行](2-kuai-su-kai-shi-huan-jing-zhun-bei-pnpm-yi-lai-an-zhuang-yu-shou-ci-gou-jian-yun-xing) 和 [分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions) 承接。

## 贡献全景：先选对入口

`CONTRIBUTING.md` 开篇即点明："除了写代码，还有多种贡献方式"，并按意图划分了三条主干道——**提问**（Asking Questions）、**反馈**（Providing Feedback）与**报告问题**（Reporting Issues）。其中提问被明确引导至 Stack Overflow 的 `visual-studio-code` 标签页而非 GitHub Issue，因为"你的好问题会成为其他人搜索求助时的资源"；一般性反馈则指向 wiki 的 Feedback Channels 页面。这条分流规则在系统层面被强制执行：`config.yml` 中设置了 `blank_issues_enabled: false`，即不允许直接创建空白 Issue，只保留 Bug report、Feature request、Copilot Bug report 三个模板入口，并额外提供"Question"和"Extension Development"两个跳转链接，把使用类问题与扩展开发讨论分别导向 Stack Overflow 和 GitHub Discussions。

```mermaid
flowchart TD
    A[你想做点什么?] --> B{意图类型}
    B -->|使用疑问| C[Stack Overflow<br/>visual-studio-code 标签]
    B -->|扩展开发讨论| D[GitHub Discussions<br/>vscode-discussions]
    B -->|一般反馈建议| E[wiki: Feedback Channels]
    B -->|可复现缺陷| F[Issue 模板: Bug report]
    B -->|新功能想法| G[Issue 模板: Feature request]
    B -->|Copilot 对话问题| H[Issue 模板: Copilot Bug report]
    B -->|安全漏洞| I[私密通道 aka.ms/SECURITY.md<br/>禁止公开 Issue]
    B -->|修复缺陷/新增功能| J[Pull Request]
    C & D & E --> K[社区互助]
    F & G & H --> L[官方 Issue 追踪流程]
    J --> M[CI 门禁 + 代码审查]
    I --> N[微软安全响应流程]
```

| 你的意图 | 正确入口 | 理由 |
| --- | --- | --- |
| "这个功能怎么用？" | Stack Overflow（`visual-studio-code` 标签） | 使用类问题会被机器人自动关闭，见下文斜杠命令机制 |
| "我在写扩展，遇到了问题" | GitHub Discussions | 扩展开发者社区聚集地 |
| "软件有个 Bug" | Issue 模板：Bug report | 需要版本、系统、重现步骤等结构化信息 |
| "希望增加某功能" | Issue 模板：Feature request | 进入官方功能请求管道 |
| "Copilot 聊天面板有问题" | Issue 模板：Copilot Bug report | 需要扩展版本、所选模型与日志 |
| "我发现了一个安全漏洞" | aka.ms/SECURITY.md | **严禁**公开 Issue 报告，防止漏洞被滥用 |
| "我能修这个 Bug" | Pull Request | 关联 Issue + 通过 CI + 代码审查 |

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L3-L18)、[config.yml](.github/ISSUE_TEMPLATE/config.yml#L1-L9)

## 报告 Issue：五步写出高质量的缺陷报告

### 定位正确的仓库，并排除扩展干扰

VS Code 项目分散在多个仓库中，`CONTRIBUTING.md` 要求提交者先查阅 wiki 的 Related Projects 列表以确定正确的归属仓库。紧接着有一条对初学者至关重要的自查规则：**先禁用所有扩展重现问题**——如果禁用后问题消失，说明罪魁祸首是你安装的某个扩展，此时应直接到该扩展的仓库反馈，而不是本仓库。Bug report 模板把这一步固化成了必答项："Does this issue occur when all extensions are disabled?: Yes/No"，并在注释中提供了两条自救命令：用 `code --disable-extensions` 启动验证，或用命令面板的 "Help: Start Extension Bisect" 二分定位是哪个扩展导致的。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L24-L28)、[bug_report.md](.github/ISSUE_TEMPLATE/bug_report.md#L10-L20)

### 搜索去重，善用 Reaction 而非 "+1"

提交新 Issue 前必须先搜索 open issues 确认没有重复，并浏览热门功能请求列表。如果找到了已有记录，不要新开 Issue 也不要回复 "+1"，而是用 GitHub 的 **Reaction** 表达支持——👍 表示赞成、👎 表示反对。Reaction 机制的意义在于让维护者能通过排序快速识别呼声最高的请求。这个去重环节同样有机器辅助：仓库配置了实验性重复检测，新 Issue 提交后会自动收到评论，列出疑似重复的现有 Issue 供作者自查。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L30-L41)、[similarity.yml](.github/similarity.yml#L1-L6)

### 用内置工具与模板准备结构化信息

最高效的入口是 VS Code 界面内的 Help → `Report Issue` 菜单项：它会自动填入 VS Code 版本、已安装扩展列表和系统信息，并现场搜索已有 Issue。若选择手动在 GitHub 上创建，则必须遵守"**一个 Issue 只讲一个问题**"的原则，并准备以下七类信息：

| 必含信息 | 说明 |
| --- | --- |
| VS Code 版本 | 稳定版或 Insiders 版 |
| 操作系统 | Windows / macOS / Linux 及版本 |
| 已安装扩展列表 | 用于排查扩展冲突 |
| 重现步骤 | 按 1… 2… 3… 编号的精确操作序列 |
| 期望结果 vs 实际结果 | 明确定义"哪里不对" |
| 截图、动画或视频链接 | 直观展示问题现象 |
| 可复制的代码片段或示例仓库 | **注意**：纯 .gif 中的代码不算数，维护者需要复制粘贴；另附开发者工具控制台（Help > Toggle Developer Tools）的错误输出 |

三个模板各有侧重，反映了不同子系统的信息需求差异：

| 模板 | 必填字段 | 适用场景 |
| --- | --- | --- |
| Bug report | 是否禁用扩展后复现（必答 Yes/No）、VS Code 版本、OS 版本、重现步骤 | 核心产品缺陷 |
| Feature request | 仅要求先搜索去重，然后描述想要的功能 | 新功能与改进建议 |
| Copilot Bug report | Copilot Chat 扩展版本、VS Code 版本、OS 版本、功能（agent/edit/ask 模式）、所选模型、日志 | Copilot 对话界面问题 |

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L43-L63)、[bug_report.md](.github/ISSUE_TEMPLATE/bug_report.md#L21-L28)、[feature_request.md](.github/ISSUE_TEMPLATE/feature_request.md#L10-L15)、[copilot_bug_report.md](.github/ISSUE_TEMPLATE/copilot_bug_report.md#L12-L23)

### 提交前清单与提交后的追踪

`CONTRIBUTING.md` 末尾给出了一份三行自查清单：搜索确认是新 Issue、禁用扩展后重现、简化代码以隔离问题。它还安抚初学者："如果开发人员一时无法重现你的问题，请不要沮丧——他们只会请求更多信息。"提交后，Issue 会进入官方的 issue tracking 工作流，了解这个流程（下一步会讲到自动化部分）能让你知道接下来会发生什么、如何继续配合。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L69-L81)

## Issue 提交之后：三层自动化防线

你的 Issue 并不会静静地躺在队列里——这个仓库部署了仓库内可见的多层自动化系统来管理 Issue 生命周期。`CONTRIBUTING.md` 概括了其中三项典型行为：被标记 `info-needed` 的 Issue 若 7 天内无回应将自动关闭；Issue 关闭 45 天后自动锁定；功能请求自动进入官方的 feature request pipeline 管道。如果你认为机器人判断有误，可以重新开一个 Issue 申诉。

```mermaid
flowchart TD
    S[新 Issue 提交] --> T1[第一层: AI 分类机器人<br/>issue-triage 工作流]
    T1 --> T1a[垃圾信息检测]
    T1 --> T1b[服务归类/翻译检查]
    T1 --> T1c[建议领域标签 area label]
    T1 --> T1d[依据相似历史 Issue 指派负责人]
    S --> T2[第二层: 深度分类器<br/>classifier.json 按标签自动分配]
    S --> T3[第三层: 相似度检测<br/>similarity.yml 提示疑似重复]
    T1d --> O[领域负责人收到通知]
    O --> V{信息是否完整?}
    V -->|否| N[标记 info-needed<br/>7 天无回应自动关闭]
    V -->|是| C[确认/修复]
    C --> X[关闭后 45 天自动锁定]
    Q[任何人评论 /question 等<br/>命令成员触发] --> L[自动打标签并按策略关闭]
```

### 第一层：AI 分类机器人

`.github/workflows/issue-triage.md` 定义了一个由 Copilot 驱动的 triage 智能体，它在 Issue 新建或被打上 `stale` 标签时触发，明确声明"分类所有人的 Issue，而不只是有写权限的人"——也就是说初学者的 Issue 同样会被即时处理。其任务清单由五个导入模块构成：垃圾信息检测、Copilot 服务归类、Issue 翻译检查、缺失信息检查（info-needed）、领域标签建议与负责人指派。此外还有一个人工等待机制：机器人在动手前会"等待并给其他人和自动化 3 分钟时间先处理"，避免抢跑。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L83-L91)、[issue-triage.md](.github/workflows/issue-triage.md#L2-L29)、[issue-triage.md](.github/workflows/issue-triage.md#L68-L75)

### 第二层：斜杠命令与标签驱动的关闭策略

`commands.json`（全文 681 行）定义了一套由社区资深成员（如 `cleidigh`、`usernamehw` 等被列入 `allowUsers` 的账号）执行的评论命令，他们输入 `/question`、`/duplicate`、`/needsMoreInfo` 等命令即可让机器人自动打标签并执行对应动作。理解这套机制对初学者的实际意义是：**你能预判 Issue 被关闭的原因**。下表列出最常见的几条"关闭类"标签及其官方话术要点：

| 标签/命令 | 触发后果 | 官方关闭理由摘要 |
| --- | --- | --- |
| `*question` | 关闭（not_planned） | 这是使用类问题，请到 Stack Overflow 寻求帮助 |
| `*dev-question` | 关闭（not_planned） | 扩展开发问题请到 GitHub Discussions 与 Slack 社区 |
| `*extension-candidate` | 关闭（not_planned） | 项目保持精简，该功能适合做成扩展，请查阅 Marketplace |
| `*not-reproducible` | 关闭（not_planned） | 无法按步骤重现，可能已在近期版本修复 |
| `*out-of-scope` / `wont-fix` | 关闭（not_planned） | 近期不打算处理，欢迎进一步说明理由申诉 |
| `*caused-by-extension` | 关闭（not_planned） | 属扩展问题，请向该扩展的仓库反馈 |
| `*as-designed` | 关闭（not_planned） | 属预期行为，如不认同请补充期望与实际的差异 |
| `*duplicate` | 关闭（duplicate） | 与已有 Issue 重复，附相似 Issue 查询链接 |

其中一条命令对**代码贡献者本人**尤为关键：`/verified` 命令的 `allowUsers` 是 `@author`——即 Issue 的原作者可以在修复进入 Insiders 版本后，亲自评论 `verified` 来确认修复有效，机器人随之移除 `author-verification-requested` 标签、打上 `verified` 标签。这是普通贡献者参与验证闭环的直接通道。另有 `L10N` 标签会自动指派本地化团队成员。

Sources: [commands.json](.github/commands.json#L1-L13)、[commands.json](.github/commands.json#L40-L46)、[commands.json](.github/commands.json#L121-L132)、[commands.json](.github/commands.json#L87-L93)、[commands.json](.github/commands.json#L159-L170)、[commands.json](.github/commands.json#L94-L101)

### 第三层：分类器与下游转介

`classifier.json` 是一份超过 300 行的标签-负责人映射表，覆盖从 `accessibility`、`authentication` 到 `editor-*` 系列的数百个领域标签，例如 `authentication` 自动指派给 TylerLeonhardt、`debug` 指派给 roblourens——AI triage 机器人"依据相似与近期 Issue 指派 owner"的建议正以此配置为知识基础。当你把问题报错了地方时也有兜底：`codespaces_issue.yml` 定义了一条斜杠命令，提醒作者 Codespaces 服务问题应到微软社区讨论区下游报告。所有这些自动化与人工协作，都建立在一条社区底线之上——模板中反复引用的微软开源行为准则。

Sources: [classifier.json](.github/classifier.json#L1-L50)、[codespaces_issue.yml](.github/commands/codespaces_issue.yml#L3-L12)、[bug_report.md](.github/ISSUE_TEMPLATE/bug_report.md#L11)

## 安全漏洞：唯一的例外通道

`SECURITY.md` 用加粗字体给出了一条硬性禁令："**请不要通过公开的 GitHub Issue 报告安全漏洞**"。报告方式、联系渠道与处理政策统一收录在 aka.ms/SECURITY.md。对初学者而言，这是贡献流程中唯一一条"不透明即美德"的路径——公开披露只会让漏洞在被修复前被恶意利用。

Sources: [SECURITY.md](SECURITY.md#L5-L12)

## Pull Request 流程：从模板到合并

### 模板即规范：四项基本要求

PR 模板虽然只有八行 HTML 注释，却浓缩了官方 wiki "How to Contribute#pull-requests" 指南的核心要求：**关联一个 Issue**（让变更可追溯）、**确保代码与 main 分支同步**（减少冲突）、**描述变更内容与测试方法**（让审查者知道改了什么、怎么验证）。

Sources: [pull_request_template.md](.github/pull_request_template.md#L1-L8)

### 提交前自查：编码规范速览

仓库将编码规范集中在 `.github/copilot-instructions.md` 中（它同时服务于 AI 编码代理和人类贡献者，`AGENTS.md` 顶部即指向此文件）。提交 PR 前值得对照检查的要点包括：缩进使用 **Tab 而非空格**；`type` 与枚举值用 PascalCase、函数与属性用 camelCase；用户可见字符串必须用 `vs/nls` 模块外化且不使用字符串拼接；所有文件携带微软版权头；可丢弃对象（Disposable）必须在创建后立即注册以便释放。规范还专设"Public Content"一节提醒：**这个仓库是完全公开的**——PR、Issue、评论、提交信息都会公开可查，切勿包含凭据、个人数据或内部遥测数字。

| 检查项 | 规范要求 |
| --- | --- |
| 缩进 | Tab，不用空格 |
| 命名 | 类型/枚举值 PascalCase；函数/方法/属性/局部变量 camelCase |
| 字符串 | 面向用户的字符串用双引号并通过 `vs/nls` 外化，占位符用 `{0}` 而非拼接 |
| 注释 | 函数、接口、枚举、类使用 JSDoc 风格 |
| 异步 | 内部优先 `CancellationToken`/`async-await`，仅在原生/第三方边界适配 `AbortSignal` |
| 资源释放 | Disposable 创建后立即注册，善用 `DisposableStore` 等助手 |
| 公开内容 | 禁止提交凭据、个人数据、内部工具链接与遥测数字 |

Sources: [AGENTS.md](AGENTS.md#L1-L8)、[copilot-instructions.md](.github/copilot-instructions.md#L71-L112)、[copilot-instructions.md](.github/copilot-instructions.md#L144-L165)、[copilot-instructions.md](.github/copilot-instructions.md#L167-L176)

### CI 门禁：变更检测如何决定跑哪些测试

每个面向 `main` 或 `release/*` 分支的 PR 都会触发 `pr.yml` 工作流。其头部注释完整描述了架构："Detect Changes（生成计划）→ 按计划挑选的各测试 Job → PR Gate（将结果汇总为单一检查项）"。系统会列出 PR 改动的文件清单，让无法被这些改动影响的检查直接跳过，从而缩短反馈时间；单元与集成测试还会依据变更规划只运行受影响的测试文件。值得注意的是运行矩阵的差异：**面向 main 的 PR 运行除 Windows 外的全部 Job**，Windows 任务留给合并队列执行（仅保留耗时短于 Linux 任务的三类 Windows 单元测试，用于提前拦截 Windows 路径类 Bug）；而面向 `release/*` 分支的 PR 没有合并队列，所以所有 Job 全跑。更深层的流水线机制（Azure Pipelines 与多平台打包）属于 [CI/CD 与发布流水线：Azure Pipelines 与多平台打包签名](21-ci-cd-yu-fa-bu-liu-shui-xian-azure-pipelines-yu-duo-ping-tai-da-bao-qian-ming) 的范畴，测试本身的组织方式则见 [测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi)。

```mermaid
flowchart LR
    P[开发者提交 PR] --> DC[Detect Changes<br/>生成受影响文件与测试计划]
    DC --> J1[Linux 单元/集成测试]
    DC --> J2[macOS 测试]
    DC --> J3[Windows 单元测试<br/>仅 main 分支 PR 提前运行]
    J1 & J2 & J3 --> G[PR Gate<br/>单一汇总检查]
    G -->|通过| R[维护者审查<br/>CODEOWNERS/CODENOTIFY 通知相关人]
    R -->|批准| Q[进入 main 合并队列]
    Q --> MQ[合并组批量构建<br/>SQUASH 合并策略]
    MQ --> M[合入 main]
    G -->|失败| F[修复后重新触发]
```

Sources: [pr.yml](.github/workflows/pr.yml#L3-L14)、[pr.yml](.github/workflows/pr.yml#L26-L37)、[pr.yml](.github/workflows/pr.yml#L52-L60)

### 双轨通知机制：CODEOWNERS 与 CODENOTIFY

这个仓库用两份配置文件实现"改了谁的地盘，谁就会被找上门"，但二者职责截然不同：

| 维度 | CODEOWNERS | CODENOTIFY |
| --- | --- | --- |
| 性质 | **强制审查者**——不获批准无法合并 | **知会通知**——仅提醒，不阻塞合并 |
| 典型规则 | 所有 `.github/workflows/pr-*.yml` 变更需 8 位 CI 负责人审查；`vscode.d.ts`（稳定 API 契约）变更需 API 团队审查；ESlint 白名单文件新增条目需确认"TypeScript 不是更好的选择" | 按路径列出约百条领域映射，如 `src/vs/platform/terminal/**` 通知终端负责人、`extensions/git/**` 通知 SCM 团队、`test/sanity/**` 通知健全性测试负责人 |
| 对贡献者的含义 | 动这些文件时预期会收到修改意见 | 意味着相关领域专家会围观你的 PR，其评论同样值得认真对待 |

Sources: [CODEOWNERS](.github/CODEOWNERS#L1-L30)、[CODENOTIFY](.github/CODENOTIFY#L38-L54)、[CODENOTIFY](.github/CODENOTIFY#L113-L124)

### 合并队列：main 分支的最后一道闸

通过审查的 PR 并非直接合入 `main`——`.github/rulesets/main-merge-queue.json` 定义了合并队列：采用 **SQUASH** 合并方式（整个 PR 压缩为一个提交）、每组最少 1 个最多 8 个 PR 批量构建、组队等待 5 分钟、`HEADGREEN` 分组策略（组内最后一个 PR 通过即可）、45 分钟检查超时。这套规则的源文件就版本化在仓库里，修改它本身也需要走 PR 流程：先编辑 JSON 文件，合并后由仓库管理员用 GitHub CLI 应用到线上规则集，再运行校验脚本比对。`pr.yml` 头部注释还解释了为什么要用专门的合并队列 runner——面向 main 的普通 PR 与合并队列分组使用不同机器池，避免互相挤占资源。

Sources: [main-merge-queue.json](.github/rulesets/main-merge-queue.json#L18-L31)、[rulesets/README.md](.github/rulesets/README.md#L11-L35)、[pr.yml](.github/workflows/pr.yml#L39-L50)

## 子项目的专属贡献指南

除主仓库外，部分子目录拥有自己的贡献说明，动手前值得先读：`cli/CONTRIBUTING.md` 面向 Rust 编写的命令行组件，要求先执行 `git submodule update --init --recursive` 拉取子模块、安装 rust-analyzer 与 CodeLLDB 扩展、使用上游 Rust 1.97.0 工具链构建，Windows 上还需通过 vcpkg 安装 OpenSSL 静态库（隧道转发所需的密钥交换依赖它）。`extensions/` 内置扩展目录同样带有 CONTRIBUTING.md；内置扩展的目录解剖见 [内置扩展解剖：语法高亮、语言特性与主题的目录结构](16-nei-zhi-kuo-zhan-jie-pou-yu-fa-gao-liang-yu-yan-te-xing-yu-zhu-ti-de-mu-lu-jie-gou)。依赖管理方面，主仓库统一使用 pnpm——`CONTRIBUTING.md` 明确要求安装 pnpm 11 或更新版本后执行 `pnpm install`，实际版本由 `package.json` 的 `packageManager` 字段锁定（当前为 `pnpm@12.16.0`），环境搭建细节见 [快速开始：环境准备、pnpm 依赖安装与首次构建运行](2-kuai-su-kai-shi-huan-jing-zhun-bei-pnpm-yi-lai-an-zhuang-yu-shou-ci-gou-jian-yun-xing)。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L93-L97)、[package.json](package.json#L4)、[cli/CONTRIBUTING.md](cli/CONTRIBUTING.md#L1-L14)、[cli/CONTRIBUTING.md](cli/CONTRIBUTING.md#L18-L25)

## 下一步：把流程知识转化为行动

现在你已经掌握了完整的协作地图。推荐的实践路径是：先以**报告一个高质量 Issue** 或**用 `/verified` 验证他人修复**作为无风险的第一步，熟悉自动化机器人的行为模式；然后按 [快速开始：环境准备、pnpm 依赖安装与首次构建运行](2-kuai-su-kai-shi-huan-jing-zhun-bei-pnpm-yi-lai-an-zhuang-yu-shou-ci-gou-jian-yun-xing) 搭好本地环境，在 [开发工作流：watch 编译监视、调试与变更验证实践](3-kai-fa-gong-zuo-liu-watch-bian-yi-jian-shi-diao-shi-yu-bian-geng-yan-zheng-shi-jian) 中学会用最小代价验证改动；最后动第一个 PR 前，用 [分层架构总览：base、platform、editor、workbench、code、server 与 sessions](5-fen-ceng-jia-gou-zong-lan-base-platform-editor-workbench-code-server-yu-sessions) 和 [目标运行环境划分：common、browser、node 与 electron-* 目录约定](6-mu-biao-yun-huan-jing-hua-fen-common-browser-node-yu-electron-mu-lu-yue-ding) 建立"改动的代码属于哪一层、会被哪些测试覆盖"的判断力。正如 `CONTRIBUTING.md` 的结尾所言：你对开源的贡献无论大小，都让这样的伟大项目成为可能。