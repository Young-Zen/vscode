VS Code 的扩展生态之所以能在数万个扩展共存的前提下保持兼容性稳定，靠的不是口头承诺，而是一套由 TypeScript 声明文件、生成式注册表与运行时门禁构成的三层契约体系。本文剖析这套契约的完整构造：稳定 API 如何在 `src/vscode-dts/vscode.d.ts` 中沉淀为单向承诺，实验性能力如何通过 `vscode.proposed.*.d.ts` 提案文件进入孵化通道，以及核心代码如何在类型检查、静态规则与运行时检查三个维度守护这份合同。理解本页内容是读懂后续扩展宿主架构与提案 API 开发实战的前提。

## 契约总览：一份 d.ts 的三层结构

先从第一性原理思考扩展 API 的本质问题：VS Code 核心代码不断演进，而已发布的扩展可能数年不更新。契约体系必须回答"哪些能力承诺永远不变，哪些能力随时可能变化"。仓库给出的答案是一个清晰的三层结构——**声明层**（`vscode.d.ts` 与提案文件）定义合同文本，**注册表层**（生成的 `extensionsApiProposals.ts`）维护提案元数据，**执行层**（扩展宿主中的门禁函数）在运行时仲裁每个扩展的合法权限：

```mermaid
flowchart TB
    subgraph 声明层["声明层：src/vscode-dts/"]
        A["vscode.d.ts<br/>稳定 API（约 21500 行）"]
        B["vscode.proposed.*.d.ts<br/>提案 API（约 190 个文件）"]
    end
    subgraph 注册表层["注册表层：生成式元数据"]
        C["extensionsApiProposals.ts<br/>allApiProposals + ApiProposalName"]
    end
    subgraph 执行层["执行层：扩展宿主"]
        D["ExtensionsProposedApi<br/>清单授权仲裁"]
        E["checkProposedApiEnabled<br/>逐调用点门禁"]
    end
    F["扩展 package.json<br/>enabledApiProposals 字段"]

    B -->|"watch 时自动生成"| C
    A -->|"随产物打包"| G["out/vscode-dts/vscode.d.ts"]
    C --> D
    F --> D
    D --> E
    E --> H["extHost*.ts 实现<br/>（RPC 通道见扩展宿主架构）"]
```

声明层中的稳定文件是整个仓库中少数以 `declare module 'vscode'` 形式组织的文件，第 6 行即开启模块声明，导出 `version` 等顶层常量；整个文件体量达 21507 行，是仓库中最大的单一类型契约 [vscode.d.ts](src/vscode-dts/vscode.d.ts#L6-L13)。这份文件的读者有两类：TypeScript 编译器用它为核心代码与扩展做类型约束，扩展开发者用它了解可用能力面。契约的第一原则由此确立——**写入 vscode.d.ts 的每一个签名都是对生态的承诺，不能随意变更或移除**。

Sources: [vscode.d.ts](src/vscode-dts/vscode.d.ts#L6-L13) [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L18-L155)

## 稳定 API：类型层面的单向承诺

稳定 API 文件的组织方式可以从它的编译配置反向理解。`src/tsconfig.vscode-dts.json` 专门为这份文件设立了独立的类型检查入口：`noEmit: true` 意味着只做检查不发产物，`strict: true` 施加最严格的类型模式，而 `include` 数组中仅包含 `vscode.d.ts` 一个文件 [tsconfig.vscode-dts.json](src/tsconfig.vscode-dts.json#L1-L23)。这个看似冗余的配置有明确的架构意图——**稳定 API 必须能在不依赖任何提案文件的情况下自洽编译**。如果某个提案文件意外地修改了稳定声明，这份独立检查会立即暴露断裂。

提案文件的检查则由 `tsconfig.vscode-proposed-dts.json` 承担：它继承稳定配置的全部编译选项，但 `include` 扩展为 `vscode.d.ts` 加上全部 `vscode.proposed.*.d.ts` [tsconfig.vscode-proposed-dts.json](src/tsconfig.vscode-proposed-dts.json#L1-L8)。两份配置组合成一个精巧的约束矩阵：

| 编译入口 | 检查范围 | 架构意图 |
| --- | --- | --- |
| `tsconfig.vscode-dts.json` | 仅 `vscode.d.ts` | 稳定 API 必须自洽，不依赖提案 |
| `tsconfig.vscode-proposed-dts.json` | 稳定 + 全部提案 | 提案增补必须与稳定声明类型兼容 |
| `src/tsconfig.json`（核心编译） | 核心源码 + 两类 d.ts | 宿主实现与契约共同编译，签名不一致即报错 [tsconfig.json](src/tsconfig.json#L27-L34) |

这套类型约束在打包时闭环：`build/gulpfile.vscode.ts` 将 `src/vscode-dts/vscode.d.ts` 重命名复制到产物的 `out/vscode-dts/vscode.d.ts`，随产品分发 [gulpfile.vscode.ts](build/gulpfile.vscode.ts#L236-L237)。稳定 API 因此具有双重身份——编译期的类型合同与发布期的能力清单。

Sources: [tsconfig.vscode-dts.json](src/tsconfig.vscode-dts.json#L1-L23) [tsconfig.vscode-proposed-dts.json](src/tsconfig.vscode-proposed-dts.json#L1-L8) [gulpfile.vscode.ts](build/gulpfile.vscode.ts#L236-L237)

## 提案机制：不稳定 API 的孵化通道

提案机制解决的是契约体系的另一半问题：新能力需要真实扩展的验证才能定型，但又不能让实验性签名污染稳定承诺。官方工作流记录在 `src/vscode-dts/README.md` 中，分为消费与创建两个方向 [README.md](src/vscode-dts/README.md#L1-L26)。

**消费提案**的路径是：在提案目录中找到感兴趣的提案名 → 将其加入扩展 `package.json` 的 `enabledApiProposals` 字段 → 用 `npx vscode-dts dev` 下载对应 d.ts 文件到项目 → 记住使用提案 API 的扩展无法发布到市场。**创建提案**的路径则面向核心贡献者：在本目录新建一个命名必须匹配 `vscode.proposed.[a-zA-Z]+.d.ts` 模式的文件，声明并实现提案，最后在实现代码中用 `checkProposedApiEnabled`/`isProposedApiEnabled` 工具强制执行提案约束。

提案文件在类型层面的本质是**对 `declare module 'vscode'` 的模块增补**。以 `findFiles2` 提案为例，文件导出了全新的 `FindFiles2Options` 接口、`ExcludeSettingOptions` 枚举，并向稳定的 `workspace` 命名空间追加了一个 `findFiles2` 函数签名——签名返回 `Thenable<Uri[]>`，文档注释完整覆盖参数语义与示例 [vscode.proposed.findFiles2.d.ts](src/vscode-dts/vscode.proposed.findFiles2.d.ts#L6-L128)。而 `authSession` 提案展示了另一种增补形态：向稳定命名空间注入一个已标记 `@deprecated` 的过渡性函数 [vscode.proposed.authSession.d.ts](src/vscode-dts/vscode.proposed.authSession.d.ts#L6-L14)。这两种形态共同说明了提案文件的定位：它既能孵化全新 API，也能承载稳定 API 的试验性扩展点。

提案的完整生命周期可以概括为一条可复现的流水线：

```mermaid
flowchart LR
    A["新建<br/>vscode.proposed.X.d.ts"] --> B["pnpm run watch<br/>自动再生成注册表"]
    B --> C["实现提案<br/>extHost*.ts"]
    C --> D["调用点插入<br/>checkProposedApiEnabled"]
    D --> E["在 vscode-api-tests<br/>补充集成测试"]
    E --> F{验证成熟?}
    F -->|否| G["保持提案状态<br/>或废弃删除"]
    F -->|是| H["并入 vscode.d.ts<br/>成为稳定承诺"]
```

Sources: [README.md](src/vscode-dts/README.md#L1-L26) [vscode.proposed.findFiles2.d.ts](src/vscode-dts/vscode.proposed.findFiles2.d.ts#L6-L128) [vscode.proposed.authSession.d.ts](src/vscode-dts/vscode.proposed.authSession.d.ts#L6-L14)

## 提案注册表：生成式元数据

每个提案文件的名字必须在核心代码的多个位置被引用（清单校验、门禁调用、文档渲染），手工维护这份清单必然产生漂移。仓库的解法是**完全生成化**：`src/vs/platform/extensions/common/extensionsApiProposals.ts` 文件头部明确标注 `THIS IS A GENERATED FILE. DO NOT EDIT DIRECTLY.`，其内容是一个按字母序排列的提案名到说明文档 URL 的映射表，文件末尾导出冻结的 `allApiProposals` 对象与 `ApiProposalName` 联合类型 [extensionsApiProposals.ts](src/vs/platform/extensions/common/extensionsApiProposals.ts#L6-L10) [extensionsApiProposals.ts](src/vs/platform/extensions/common/extensionsApiProposals.ts#L582-L585)。

生成器位于 `build/lib/apiProposalNames.ts`：`generateApiProposalNames` 用正则 `/vscode\.proposed\.(?<name>[a-zA-Z\d]+)\.d\.ts$/` 从文件名提取提案名，为每个提案拼出指向 GitHub 主干原始文件的 URL，排序后输出完整的注册表文件内容 [apiProposalNames.ts](build/lib/apiProposalNames.ts#L9-L50)。配套的 `checkApiProposalNames` 提供只读校验——重新生成期望内容并与磁盘上的注册表逐字节比对（容忍 LF/CRLF 差异），任何漂移都会抛出带修复指引的错误 [apiProposalNames.ts](build/lib/apiProposalNames.ts#L52-L81)。

这套生成逻辑被封装为三个 gulp 任务并接入构建管线：`check-api-proposal-names` 调用只读校验，`compile-api-proposal-names` 执行生成并写回 `src` 目录，`watch-api-proposal-names` 则监视 `src/vscode-dts/**` 目录变化并增量再生成 [compilation.ts](build/lib/compilation.ts#L295-L313) [compilation.ts](build/lib/compilation.ts#L360-L367)。这就是 README 中"运行 `pnpm run watch` 即自动更新注册表"的机制根源，也是 CI 在类型检查之前率先运行注册表校验的原因——**注册表漂移会在管线最前端被拦截，而不是在编译深处才暴露**。

Sources: [extensionsApiProposals.ts](src/vs/platform/extensions/common/extensionsApiProposals.ts#L6-L10) [apiProposalNames.ts](build/lib/apiProposalNames.ts#L9-L81) [compilation.ts](build/lib/compilation.ts#L295-L313)

## 运行时门禁：三层授权仲裁

类型检查只保证提案 API 的签名一致性，真正的访问控制发生在扩展宿主启动与 API 调用两个时刻。核心仲裁逻辑封装在 `ExtensionsProposedApi` 类中，它综合三路授权来源对每个扩展的 `enabledApiProposals` 做最终裁决 [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L55-L135)。

仲裁的输入首先是扩展清单——`IRelaxedExtensionManifest` 接口声明了 `enabledApiProposals?: readonly string[]` 与配套的 `originalEnabledApiProposals` 字段 [extensions.ts](src/vs/platform/extensions/common/extensions.ts#L395-L397)。`doUpdateEnabledApiProposals` 方法的裁决顺序构成一个严谨的优先级链：

| 优先级 | 授权来源 | 行为 |
| --- | --- | --- |
| 0 | 无效提案名过滤 | 清单中不存在于注册表的提案名被剔除并记录错误 [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L64-L74) |
| 1 | 硬编码例外清单 | `extensionsAllowedAnyApiProposal` 中的扩展按其清单声明放行（变更需 API Owner 审批） [extensionsProposedApiExceptions.ts](src/vs/workbench/services/extensions/common/extensionsProposedApiExceptions.ts#L9-L15) |
| 2 | `product.json#extensionEnabledApiProposals` | 产品配置**覆盖**扩展自我声明，且扩展不得声明超出产品授权的提案，否则报错；开发模式下放行差额但警告"扩展仍将损坏" [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L81-L110) |
| 3 | 环境级放行 | 未构建产物（源码运行）默认全放行；扩展开发模式在非稳定构建下放行；`--enable-proposed-api` 无参数调用全放行 [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L31-L48) |
| 4 | 严格兜底 | 以上皆不满足时，非内置扩展的提案声明被**直接清空**并记录错误 [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L119-L134) |

清单级仲裁之外，还有第二道逐调用点的门禁。`isProposedApiEnabled` 检查扩展最终裁决后的提案列表是否包含指定提案名，`checkProposedApiEnabled` 在不满足时抛出携带修复指引的异常——错误信息完整列出扩展已声明的提案与缺失的提案名 [extensions.ts](src/vs/workbench/services/extensions/common/extensions.ts#L328-L338)。这道门禁在扩展宿主 API 实现文件中被密集调用（单文件超过 150 处），典型形态是：`authentication.getSession` 在检测到 `learnMore`、`authorizationServer`、`audience` 等试验性选项时分别校验对应提案，未启用则直接抛错而非静默降级 [extHost.api.impl.ts](src/vs/workbench/api/common/extHost.api.impl.ts#L346-L365)；`DocumentFilter.exclusive` 字段的校验同样遵循此模式 [extHost.api.impl.ts](src/vs/workbench/api/common/extHost.api.impl.ts#L335-L337)。

双层设计的原因值得注意：清单级仲裁在宿主启动时一次性完成，无法感知"扩展传入了提案专属参数"这类运行期细节；逐调用点门禁则把检查下沉到每个 API 入口，形成**清单仲裁定权限、调用点门禁做执行的纵深防御**。这两个函数接收的第二个参数类型是 `ApiProposalName`——正是注册表导出的联合类型，编译器由此保证门禁调用的提案名永远真实存在，杜绝字符串拼写错误导致的门禁失效。

Sources: [extensions.ts](src/vs/platform/extensions/common/extensions.ts#L395-L397) [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L31-L135) [extensions.ts](src/vs/workbench/services/extensions/common/extensions.ts#L328-L338) [extHost.api.impl.ts](src/vs/workbench/api/common/extHost.api.impl.ts#L335-L365) [extensionsProposedApiExceptions.ts](src/vs/workbench/services/extensions/common/extensionsProposedApiExceptions.ts#L9-L15)

## 契约质量守护：ESLint 规则集

类型检查保证签名"可编译"，但不保证签名"合理"。API 一旦进入稳定契约，糟糕的命名或不一致的模式将成为永久包袱。仓库用一组自定义 ESLint 规则在 `**/vscode.d.ts` 与 `**/vscode.proposed.*.d.ts` 文件上强制执行官方 API 设计指南 [eslint.config.js](eslint.config.js#L929-L971)。

每条规则的实现位于 `.eslint-plugin-local/` 目录，规则名以 `vscode-dts-` 前缀对应目标文件。两个代表性实现展示了守护的粒度：`vscode-dts-create-func` 遍历所有 `create*` 开头的声明函数，一旦其返回类型为 `Promise` 或 `Thenable` 即报错——理由是 `createXYZ` 函数作为构造器替代品必须同步返回，避免创建过程本身引入异步不确定性 [vscode-dts-create-func.ts](.eslint-plugin-local/vscode-dts-create-func.ts#L12-L41)。`vscode-dts-event-naming` 则匹配所有 `Event<T>` 类型引用，强制事件名遵循 `on[Did|Will]<Verb><Subject>` 模式，且动词必须在配置白名单中、主题词必须在当前契约文件中出现过——后者保证事件语义与已有 API 词汇保持一致 [vscode-dts-event-naming.ts](.eslint-plugin-local/vscode-dts-event-naming.ts#L13-L19) [vscode-dts-event-naming.ts](.eslint-plugin-local/vscode-dts-event-naming.ts#L44)。

| 规则 | 守护目标 |
| --- | --- |
| `vscode-dts-create-func` | `create*` 工厂函数必须同步返回 |
| `vscode-dts-literal-or-types` | 字符串字面量联合的类型定义形态 |
| `vscode-dts-string-type-literals` | 字符串字面量类型的枚举化规范 |
| `vscode-dts-interface-naming` | 接口命名不加 `I` 前缀等约定 |
| `vscode-dts-cancellation` | 长耗时操作必须提供 `CancellationToken` 参数 |
| `vscode-dts-use-export` | 必须使用 `export` 而非命名空间内裸声明 |
| `vscode-dts-use-thenable` | 异步签名统一使用 `Thenable` |
| `vscode-dts-vscode-in-comments` | 注释中引用类型必须用 `{@link}` 链接 `vscode` 命名空间成员 |
| `vscode-dts-provider-naming` | Provider 接口命名与白名单（如 `FileSystemProvider`） |
| `vscode-dts-event-naming` | 事件名的 `onDid/Will + 动词 + 主题` 模式 |

这套规则的本质是把 API Review 的人工判断前置为机器可验证的约束：提案作者在编写 d.ts 的当下即收到风格反馈，而非在稳定化评审时被打回。这也是为什么提案生命周期图中的"并入 vscode.d.ts"一步能够低成本完成——风格合规在孵化阶段已被持续强制。

Sources: [eslint.config.js](eslint.config.js#L929-L971) [vscode-dts-create-func.ts](.eslint-plugin-local/vscode-dts-create-func.ts#L12-L41) [vscode-dts-event-naming.ts](.eslint-plugin-local/vscode-dts-event-naming.ts#L13-L98)

## 契约的验证现场：vscode-api-tests

契约体系的最后一环是行为验证。`extensions/vscode-api-tests` 是官方的 API 集成测试扩展，其 `package.json` 一次性声明了 50 余个提案——从 `activeComment`、`browser` 到 `workspaceTrust`——这份清单本身就是提案机制的活样本 [package.json](extensions/vscode-api-tests/package.json#L8-L63)。README 的提案创建流程也明确要求"最可能需要将提案补充到 vscode-api-tests" [README.md](src/vscode-dts/README.md#L26-L26)，使每个提案都获得宿主真实行为的回归保护。

至此可以给出契约体系的完整心智模型：**类型配置界定声明边界，生成注册表维护提案元数据，ESLint 规则约束契约风格，清单仲裁与调用点门禁执行运行时授权，集成测试验证行为正确性**。五个环节分别拦截五类漂移——签名断裂、注册表失同步、风格退化、越权访问与行为回归。

若要继续深入，两个方向自然衔接：理解门禁函数所处的宿主环境与 `extHost*.ts` 实现到主进程的调用链路，请阅读[扩展宿主架构：mainThread 与 extHost 的 RPC 通道模式](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi)；若计划亲手孵化一个提案，从新建 d.ts 文件到补充测试的完整操作路径在[提案 API 开发实战：从提案文件声明到实现与 API 测试](17-ti-an-api-kai-fa-shi-zhan-cong-ti-an-wen-jian-sheng-ming-dao-shi-xian-yu-api-ce-shi)中逐步展开。