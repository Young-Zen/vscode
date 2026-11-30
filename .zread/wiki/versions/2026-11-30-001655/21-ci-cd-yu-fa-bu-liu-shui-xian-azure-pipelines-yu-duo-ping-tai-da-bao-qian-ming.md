VS Code 的发布工程是理解"单一仓库如何每天四次向全球投放十几个平台制品"的最佳样本。本文剖析 `build/azure-pipelines/` 下的编排骨架、三大桌面平台的打包签名实现，以及从制品到用户可下载版本之间的发布门禁机制。全部内容基于仓库中可验证的流水线定义与 TypeScript 脚本。

## 流水线全景：定时调度与多阶段扇出

入口流水线 `product-build.yml` 不响应任何 PR 或 push 触发器，而是依靠四个 cron 计划任务驱动——每天 5:00/11:00/17:00/23:00 UTC 各运行一次，其中 5:00 与 17:00 的两次承担"构建+发布+释放"，另外两次只做"构建+发布"。这种设计将持续集成（由 `product-build-ci.yml` 承接）与产品构建彻底解耦：前者验证 PR，后者生产制品。

流水线顶层通过一个布尔表达式确立了整个安全模型的基石：`VSCODE_PRIVILEGED_CONNECTIONS` 仅在源分支为 `main` 或 `release/*` 时为真。所有需要签名、发布或释放服务连接的步骤与 Job 都以此为开关——非特权分支上这些步骤被模板整体剔除，因而服务连接本身可以被 Azure DevOps 限制到这两个分支。

```mermaid
flowchart LR
    subgraph 调度
        CRON[Cron 4x/天] --> PB[product-build.yml]
    end
    PB --> Q[Quality]
    PB --> W[Windows x64]
    PB --> WA[Windows ARM64]
    PB --> L[Linux/Alpine/Snap]
    PB --> M[macOS x64/ARM64]
    PB --> MU[macOS Universal]
    PB --> WEB[Web/Mobile]
    W & WA & L & M & MU & WEB --> PUB[Publish]
    PUB --> AR[ApproveRelease 人工审批]
    AR --> REL[Release 释放]
    PUB --> SAN[SanityTests 发行版矩阵]
```

多平台扇出通过参数化布尔开关（如 `VSCODE_BUILD_WIN32_ARM64`、`VSCODE_BUILD_MACOS_UNIVERSAL`）实现，每个开关再折叠为 stage 级变量（`VSCODE_BUILD_STAGE_*`），供条件插入使用。这允许运维在手动触发时只构建单一平台以节省算力。

Sources: [product-build.yml](build/azure-pipelines/product-build.yml#L1-L16), [product-build.yml](build/azure-pipelines/product-build.yml#L52-L114), [product-build.yml](build/azure-pipelines/product-build.yml#L287-L310)

## 编排骨架：1ES 模板、SDL 集成与阶段依赖

流水线通过 `extends` 关键字继承微软内部的 1ES 官方流水线模板（`v1/1ES.Official.PipelineTemplate.yml@1esPipelines`），而不是直接书写 stages。模板参数中集中配置了软件开发生命周期（SDL）防护：Binskim 扫描所有 `.exe/.dll/.node` 二进制、CredScan 凭据扫描、ESLint、反恶意软件扫描与 TSA 威胁分析。值得注意的是 CodeQL 的编译型分析被显式禁用，注释给出了可验证的原因：它会破坏 macOS 上的 ESRP 代码签名。

另一个关键设计是私有仓库资源的注入。流水线声明了 `distro`（`microsoft/vscode-distro`，微软官方发行版的混合配置）、`capi`、`encrypt`、`vsda` 等闭源仓库——开源构建在编译时与这些资源"混合"（mixin），产物才成为 Visual Studio Code 产品。SDL 扫描的 `sourceRepositoriesToScan.exclude` 明确排除了它们，因为扫描仅针对开源代码本身。

Stage 依赖关系上有一个精妙细节：`Publish` 阶段声明 `dependsOn: []`，但它并不因此提前运行——`product-publish.yml` 中的 job 通过下载 `artifacts_processed_*.txt` 文件并等待所有其他阶段的制品来完成同步。同样，macOS Universal 阶段的注释明确指出它"等待未签名的 x64 与 arm64 客户端制品而非依赖其阶段，从而保持并行"。

| Stage | 触发条件 | 关键职责 |
|---|---|---|
| Quality | 总是 | 静态质量门禁 |
| Windows/Linux/macOS/Alpine/Web | 对应平台开关 | 编译、打包、签名、测试 |
| macOSUniversal | privileged + 双 arch 开启 | 合并签名后的两个单架构客户端 |
| Publish | `VSCODE_PUBLISH` | 汇集制品并创建构建记录 |
| ApproveRelease + Release | insider + 手动参数 | 人工审批后执行释放 |
| SanityTests | 有制品时 | 依赖 Publish，在十几种真实发行版容器中冒烟验证 |

Sources: [product-build.yml](build/azure-pipelines/product-build.yml#L225-L283), [product-build.yml](build/azure-pipelines/product-build.yml#L668-L731), [product-publish.yml](build/azure-pipelines/product-publish.yml#L10-L21)

## Windows：ESRP 云签名、三路并行与 Inno Setup 安装器

Windows 打包步骤（`product-build-win32-package.yml`）展示了"制品组装 → 云端签名 → 归档 → 安装器"的完整链路。首先从独立流水线下载 CLI 二进制并按 `product.json` 中的 `tunnelApplicationName` 重命名混入客户端 `bin/` 目录，随后以同样方式混入 Copilot shim。特权构建接着安装 ESRP（Enterprise Sign-RGBA Protection）签名工具并通过 glob 定位其 `esrpcli.dll`。

核心编排由 `win32/package.ts` 完成——这是一个基于 `zx` 的 PowerShell 编排脚本。它同时发起三个签名进程：`sign-windows` 处理 `*.dll/*.exe/*.node`、`sign-windows-appx` 处理 PowerShell 脚本、第三个（exploration 质量除外）处理资源管理器右键菜单的 `*.appx`。签名完成后用 7z 归档客户端/服务端/Web 服务端，最后以 `npm-run-all2 -lp` 并行运行 system 与 user 两个 Inno Setup 安装器 gulp 任务。

```mermaid
flowchart TD
    CLI[下载 CLI 制品] --> MIX1[混入 bin/tunnel.exe]
    SHIM[下载 Copilot shim] --> MIX2[混入 client/server]
    MIX1 & MIX2 --> SIGN
    subgraph SIGN[ESRP 并行签名]
        T1[sign-windows: dll/exe/node]
        T2[sign-windows-appx: PowerShell 脚本]
        T3[sign-windows-appx: 右键菜单 appx]
    end
    SIGN --> ZIP[7z 归档 client/server/web]
    ZIP --> INNO[gulp system-setup / user-setup --sign]
    INNO --> OUT[VSCodeSetup-x64-版本.exe]
```

Inno Setup 的签名集成是最具技巧性的部分。`gulpfile.vscode.win32.ts` 中的 `packageInnoSetup` 在命令行出现 `--sign` 时向 `code.iss` 传入 `Sign='true'` 定义，并追加参数 `/sesrp=node build/azure-pipelines/common/sign-win32.ts $f`——这利用 Inno Setup 的 SignTool 机制，让安装器在生成每个待签名文件时回调 ESRP shim。`code.iss` 中对应的声明 `SignTool=esrp` 位于 `#ifdef Sign` 条件块内，未签名的开发构建完全跳过该路径。

`common/sign.ts` 的 `getParams` 是全部签名策略的单一事实来源，每种签名类型映射到 ESRP 的 keyCode 与操作集：

| 签名类型 | keyCode | ESRP 操作 | 用途 |
|---|---|---|---|
| sign-windows | CP-230012 | SigntoolSign + SigntoolVerify | PE 二进制，SHA256 摘要 + RFC3161 时间戳 |
| sign-windows-appx | CP-229979 | SigntoolSign | AppX 包与脚本 |
| sign-pgp | CP-450779-Pgp | LinuxSign | deb/rpm 包 |
| sign-darwin | CP-401337-Apple | MacAppDeveloperSign | macOS 客户端（`--options=runtime` 硬化） |
| notarize-darwin | CP-401337-Apple | MacAppNotarize | Apple 公证提交 |
| nuget | CP-401405 | NuGetSign + NuGetVerify | SDK 包 |

`sign-windows` 的参数值得注意：`Append=/as` 追加签名而非替换，时间戳指向微软内部的 RFC3161 服务器。签名之后还有 `SigntoolVerify /all` 验证操作，形成"签后必验"的闭环。

Sources: [product-build-win32-package.yml](build/azure-pipelines/win32/steps/product-build-win32-package.yml#L51-L91), [package.ts](build/azure-pipelines/win32/package.ts#L17-L77), [gulpfile.vscode.win32.ts](build/gulpfile.vscode.win32.ts#L29-L51), [code.iss](build/win32/code.iss#L41-L46), [sign.ts](build/azure-pipelines/common/sign.ts#L33-L127)

## macOS：双层签名体系与 Apple 公证

macOS 采用独特的**双层签名**架构：第一层在构建机本地用真实的 Apple 开发者证书完成应用包签名（deep codesign），第二层通过 ESRP 云服务提交 Apple 公证。这种分层的原因在文件中清晰可见：本地签名需要私钥操作密钥链，而公证需要与 Apple 服务器交互，二者的失败模式与重试策略完全不同。

第一层始于 `product-build-darwin-sign-local.yml`：从 Key Vault 拉取 base64 编码的证书与密钥，创建一次性 keychain，导入 `.p12` 证书，然后从 keychain 中提取 40 位十六进制的签名身份。签名本体由 `build/darwin/sign.ts` 执行，基于 `@electron/osx-sign` 库。该脚本体现了对 macOS 签名细节的深度掌握：

- **分文件 entitlements**：`optionsForFile` 回调按路径匹配为 Helper (GPU)/(Renderer)/(Plugin)/主应用分发不同的 `.plist` 权限文件——Electron 的每个子进程需要最小化权限集；
- **hardenedRuntime: true**：满足公证的硬性要求；
- **Info.plist 用途声明注入**：仅对单架构构建用 `plutil -replace` 写入 `NSMicrophoneUsageDescription` 等六项声明（universal 构建从 x64 侧复制，重复写入会失败）；
- **瞬时错误重试**：`retryOnTransientSignError` 针对 keychain 访问与 Apple 时间戳服务两类已知瞬时故障做指数退避重试（最多 5 次，初始 10 秒），且依赖 `codesign --force` 幂等覆盖旧签名的特性保证重签安全。

第二层公证由 `darwin/codesign.ts` 编排，且通过 `pnpm exec deemon --detach --wait` 放入后台守护进程运行、`--attach` 在 job 尾部收割结果——这是应对公证耗时不定（该 job 整体超时 240 分钟）的手段。公证逻辑针对 ESRP 的一种已知故障模式做了防御：`MacSignFailed` 通常在几分钟后自行恢复，因此脚本以 3 分钟间隔最多重试 2 次，其他错误则立即终止。

签名完成后有一个极具工程价值的验证步骤：直接启动签名后的应用并传入 `--prof-append-timers`，若启动计时器文件未生成则判定失败——注释指出这"可能表明二进制因受限 entitlements 被 AMFI（Apple Mobile File Integrity）击杀"。这行检查将签名正确性从"工具报告成功"提升到"进程真能运行"。

| 层 | 执行位置 | 密钥载体 | 覆盖对象 | 失败重试 |
|---|---|---|---|---|
| 本地签名 | macOS 构建代理 | Key Vault 证书 → 临时 keychain | 应用包、Helper、server 二进制 | 瞬时错误指数退避 ×5 |
| ESRP 公证 | ESRP 云 → Apple | ESRP keyCode CP-401337-Apple | client zip、DMG、server zip | MacSignFailed ×2，间隔 3 分钟 |

Sources: [product-build-darwin-sign-local.yml](build/azure-pipelines/darwin/steps/product-build-darwin-sign-local.yml#L3-L26), [sign.ts](build/darwin/sign.ts#L20-L115), [codesign.ts](build/azure-pipelines/darwin/codesign.ts#L16-L63), [product-build-darwin-package.yml](build/azure-pipelines/darwin/steps/product-build-darwin-package.yml#L73-L117)

## Linux：多格式打包、系统完整性约束与 PGP 签名

Linux 打包不涉及代码签名（Linux 生态无强制签名机制），但产出格式最多：tar.gz 归档（client/server/web 三类）、deb、rpm 与 snap。`product-build-linux-package.yml` 的流程与 Windows 高度同构——下载 CLI 与 Copilot shim 制品、混入构建目录——但有几个 Linux 特有的约束值得注意。

deb 包构建后有一个压缩格式断言：用 `file` 命令验证产物确实是 `data compression xz`，未知压缩格式直接失败。server 归档使用 `tar --owner=0 --group=0` 强制归档内所有文件属主为 root——否则不同 UID 的构建代理会把自身 UID 烧进 tar 包，解包后产生不可预测的文件所有权。armhf 架构跳过 server 归档，因为 32 位 ARM 不提供服务端产品。

签名环节由 `linux/codesign.ts` 承担，它对 deb 与 rpm 分别发起 ESRP 的 `sign-pgp` 操作（keyCode `CP-450779-Pgp`，操作集 `LinuxSign`）——本质上是用微软托管的 PGP 密钥对包做分离签名，供 apt/dnf 仓库的 GPG 校验链使用。

snap 打包独立在 `build-snap.sh` 中，且 `product-build.yml` 中的 Linux x64 开关同时控制 snap 与 tar.gz（`VSCODE_BUILD_STAGE_LINUX_X64 = LINUX or LINUX_SNAP`）。整个 Linux 产物族在 `SanityTests` 阶段接受真实发行版矩阵的检验：CentOS Stream 9、Debian 12/13、Fedora 42/43、openSUSE Leap 16、RHEL UBI 9、Ubuntu 22.04/24.04 的容器镜像逐一安装冒烟。

Sources: [product-build-linux-package.yml](build/azure-pipelines/linux/steps/product-build-linux-package.yml#L63-L92), [codesign.ts](build/azure-pipelines/linux/codesign.ts#L14-L26), [product-build.yml](build/azure-pipelines/product-build.yml#L733-L880)

## Universal 合并：等待制品而非等待阶段

macOS Universal 构建是流水线中"制品级同步"的典范。x64 与 ARM64 两个 stage 各自独立编译并本地签名，Universal job 不依赖任何 stage（`dependsOn: []`），而是直接等待两个未签名的客户端制品出现在制品流中，然后合并为 fat binary 并独立签名。这样 Universal 的等待时间只覆盖最慢的单架构编译，而非整条 stage 链路。

`product-build-darwin-universal.yml` 还展示了制品输出的 SBOM 集成：每个 `pipelineArtifact` 输出声明了 `sbomBuildDropPath` 与 `sbomPackageName`，为 macOS 客户端归档与 DMG 自动生成软件物料清单——这是 1ES 模板合规要求的直接体现。

```mermaid
sequenceDiagram
    participant X64 as macOS x64 stage
    participant ARM as macOS ARM64 stage
    participant UNI as macOSUniversal job
    X64->>UNI: 发布 unsigned client zip (x64)
    ARM->>UNI: 发布 unsigned client zip (arm64)
    Note over UNI: lipo 合并 fat binary
    UNI->>UNI: 本地签名 + ESRP 公证
    UNI-->>PUB: universal zip + DMG (含 SBOM)
```

Sources: [product-build.yml](build/azure-pipelines/product-build.yml#L668-L680), [product-build-darwin-universal.yml](build/azure-pipelines/darwin/product-build-darwin-universal.yml#L1-L36)

## 发布机制：Cosmos DB 构建记录与人工审批门禁

`Publish` 阶段的 job（超时 300 分钟，运行在专用 `1es-windows-2022-x64-publishing` 池）将散落各平台的制品转化为一条可发布的构建记录。流程从幂等性设计开始：先下载已有的 `artifacts_processed_*.txt` 判断该构建是否已处理过，未处理才调用 `createBuild.ts` 在 Cosmos DB 的 `builds` 数据库中创建文档。文档结构值得细读：`id` 是 commit SHA、`version` 按 quality 追加后缀（stable 无后缀，其余为 `-insider` 等）、`isReleased: false` 初始为假、`assets: []` 待各平台制品逐个登记、`history` 记录生命周期事件。

真正的制品处理由 `common/publish.ts` 完成——这个 1119 行的脚本使用 MSAL `ConfidentialClientApplication` 获取令牌、Azure Blob SDK 计算 SAS 签名上传、`worker_threads` 并行搬运、JWS 校验签名、最后将每个资产写入 Cosmos DB 并向 ESRP 提交加密分发请求。`getPublishAuthTokens.ts` 通过 Azure CLI 的联合身份（`addSpnToEnvironment: true` 注入的 id token）换取 Cosmos DB 访问令牌，全程无静态密钥。

释放分两条路径。**自动释放**：insider/exploration 的定时构建在 Publish 尾部调用 `releaseBuild.ts`，且只有 displayName 匹配 5:00/17:00 两个 cron 的运行才触发——脚本先查询 quality 配置文档，若 `frozen: true`（发布冻结期，如重大事故响应）则跳过并打上 `release-skipped-frozen` 构建标签；未冻结则执行 `releaseBuild` 存储过程将构建标记为已释放，更新服务据此向用户推送更新。**手动释放**：`ApproveRelease` 阶段挂接 `VSCodePeerApproval` 变量组实现人工审批，`Release` 阶段依赖 `[Publish, ApproveRelease]`，审批通过后由 `product-release.yml` 执行同样的 `releaseBuild.ts`（支持 `force` 参数绕过冻结）。

```mermaid
flowchart TD
    ART[全平台制品] --> CB{已处理过?}
    CB -- 否 --> CREATE[createBuild.ts<br/>Cosmos DB 构建记录]
    CB -- 是 --> SKIP[跳过创建]
    CREATE --> PROC[publish.ts<br/>Blob 上传 + ESRP 分发]
    PROC --> ASSET[assets 逐个登记]
    ASSET --> GATE{释放路径}
    GATE -- 定时 insider --> FROZEN{quality 冻结?}
    FROZEN -- 否 --> REL1[releaseBuild 存储过程]
    FROZEN -- 是 --> TAG[release-skipped-frozen 标签]
    GATE -- 手动 --> APPROVE[ApproveRelease 人工审批]
    APPROVE --> REL1
    REL1 --> PUSH[更新服务推送 / 下载中心可见]
```

Sources: [product-publish.yml](build/azure-pipelines/product-publish.yml#L96-L151), [createBuild.ts](build/azure-pipelines/common/createBuild.ts#L42-L62), [releaseBuild.ts](build/azure-pipelines/common/releaseBuild.ts#L43-L71), [product-release.yml](build/azure-pipelines/product-release.yml#L60-L64), [product-build.yml](build/azure-pipelines/product-build.yml#L706-L731)

## 可靠性工程：停滞检测、超时分级与守护进程

这套流水线沉淀了大量针对真实故障模式的防御代码，集中在签名基础设施层。`common/sign.ts` 提供的 `EsrpProgress` 类解析 ESRP 的输出流（`N file(s) remaining` 与 `Signed file:` 模式），跟踪"已报告待处理却长时间无进展"的停滞状态——默认 20 分钟阈值可被 `VSCODE_ESRP_STALL_TIMEOUT_MINUTES` 覆盖，注释中甚至给出了数据支撑："115 个采样签名 job 中最长此类等待为 5.3 分钟，超过 20 分钟的会话必然卡死"。

超时是分层的：Windows 签名 job 整体 90 分钟，因此其 ESRP 会话超时收敛到 60 分钟；macOS 签名 job 长达 240 分钟，会话超时相应放宽到 120 分钟。长时操作（公证、Linux 制品等待）统一用 `deemon` 守护进程 detach 运行、`--attach` 收割，绕开单步超时限制。

| 防御机制 | 针对的故障 | 实现 |
|---|---|---|
| 瞬时签名错误重试 | keychain 访问抖动、Apple 时间戳服务不可用 | `sign.ts` 指数退避 ×5 |
| MacSignFailed 重试 | ESRP 公证间歇失败 | `codesign.ts` ×2 次、3 分钟间隔 |
| ESRP 停滞检测 | 会话卡死占满 job 超时 | 输出流解析 + 无进展计时 |
| 幂等发布 | Publish 阶段重跑重复建记录 | artifacts_processed 标记文件 |
| AMFI 启动验证 | entitlements 错误导致进程被杀 | `--prof-append-timers` 启动探针 |

Sources: [sign.ts](build/azure-pipelines/common/sign.ts#L127-L200), [codesign.ts](build/azure-pipelines/darwin/codesign.ts#L16-L37), [product-build-darwin-package.yml](build/azure-pipelines/darwin/steps/product-build-darwin-package.yml#L101-L117)

## 目录导览与延伸阅读

`build/azure-pipelines/` 的布局与阶段结构一一对应：顶层 `product-build*.yml` 是编排入口；`win32/`、`darwin/`、`linux/`、`alpine/`、`web/`、`cli/` 各自包含该平台的构建/测试/CLI 子模板与 `steps/` 细分步骤；`common/` 存放跨平台共享的签名、发布、制品工具（`sign.ts`、`publish.ts`、`createBuild.ts`）；`distro/` 负责闭源发行版 mixin；`oss/` 是许可证审计脚本。打包的实现细节在仓库另一侧：`build/darwin/`（DMG 与签名）、`build/win32/`（Inno Setup 脚本）、`build/linux/`（依赖生成）。

理解了流水线如何消费构建产物后，建议继续深入产出这些产物的构建系统本身——[构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng) 覆盖了 `vscode-win32-*-setup` 等 gulp 任务的定义机制；打包产物中的 Rust CLI 是独立编译单元，详见 [Rust 组件解析：VS Code CLI 与远程隧道实现](22-rust-zu-jian-jie-xi-vs-code-cli-yu-yuan-cheng-sui-dao-shi-xian)；流水线中引用的各类测试 Job（unit/integration/smoke/sanity）的分层逻辑在 [测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi) 中有系统阐述。