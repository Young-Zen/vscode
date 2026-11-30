VS Code 作为覆盖全球数千万用户的编辑器，其界面文案必须能够以数十种语言呈现。但与许多"运行时读取字典文件"的常见方案不同，VS Code 的核心国际化策略是**在构建期把英文文案从代码中剥离**，运行时只通过一个全局字符串数组按索引取回译文。本页将沿着"源码写法 → 构建期改造 → 启动期装配 → 语言包缓存 → Web/远程场景 → 扩展本地化 → 质量守护"这条链路，完整拆解 `nls`（National Language Support）机制与语言包体系的运作方式。

## 核心思想：一套代码，两种形态

理解 VS Code 本地化的关键是 `src/vs/nls.ts` 中的 `localize` 函数具有**两种运行形态**。在开发模式下，调用形如 `localize('key', 'hello {0}', name)`，函数直接返回格式化后的英文原文；而在构建产物中，构建管线会把第一个参数（key）替换为一个**全局递增的数字索引**，把第二个参数（英文 message）替换为 `null`，运行时再从全局数组 `_VSCODE_NLS_MESSAGES` 中按索引取出译文。这一设计被明确记录在类型声明的注释中："在构建期，我们把所有英文字符串从生成的 JS 代码中剥离，替换成一个 `<number>`，再从 `_VSCODE_NLS_MESSAGES` 数组中查找"。

这种"索引化"方案带来三个直接收益：产物体积不随语言数量膨胀（每种语言只是一份扁平字符串数组）、消息查找是 O(1) 数组下标访问、英文原文作为兜底完整保留在 `nls.messages.json` 中，译文缺失时可自动回退。

Sources: [vscode-globals-nls.d.ts](src/typings/vscode-globals-nls.d.ts#L8-L37) [nls.ts](src/vs/nls.ts#L83-L107)

## 运行时核心：vs/nls.ts 的 API 表面

`src/vs/nls.ts` 是整个体系运行时的唯一入口，理解它的每个导出是阅读后续内容的前提。核心函数有两个：`localize` 返回翻译后的纯字符串，`localize2` 额外返回 `original` 字段（英文原文与译文的对照），供需要同时展示两种语言的场景使用。占位符采用 `{n}` 记法，由内部的 `_format` 函数完成替换，并支持 `pseudo` 伪语言——当语言为 `pseudo` 或 URL hash 包含 `pseudo=true` 时，会把元音字母双写并包裹全角方括号，用于测试布局是否有足够的文本扩展空间。

配置层面，`INLSConfiguration` 接口描述了一次完整的本地化决策结果：`userLocale`（来自 `argv.json` 或 Electron 的 `app.getLocale()`）、`osLocale`（操作系统首选语言）、`resolvedLanguage`（最终生效语言），以及可选的 `languagePack` 子配置（`translationsConfigFile`、`messagesFile`、`corruptMarkerFile` 三个路径）。接口后半段还保留了一组 `@deprecated` 字段，注释明确说明它们仅为兼容历史遗留的 `vscode-nls` 模块而存在。

Sources: [nls.ts](src/vs/nls.ts#L6-L53) [nls.ts](src/vs/nls.ts#L55-L107) [nls.ts](src/vs/nls.ts#L142-L156) [nls.ts](src/vs/nls.ts#L180-L238)

## 构建期改造：从 localize 调用到全局索引表

**前置说明**：下图展示的是构建管线视角，即源码如何被逐文件改写并汇总成 NLS 数据文件；箭头方向为数据流。

```mermaid
flowchart LR
    A[TS 源码中的<br/>localize / localize2 调用] --> B[TypeScript AST 分析<br/>nls-analysis.ts]
    B --> C{构建路径}
    C -->|gulp 管线| D[nls 流: 改写 JS + 修补 SourceMap]
    C -->|esbuild 管线| E[nls 插件: 先注入占位符<br/>%%NLS:moduleId#key%%]
    E --> F[finalizeNLS 排序建索引<br/>再后处理替换为数字]
    D --> G[nls.messages.json<br/>nls.keys.json<br/>nls.metadata.json<br/>nls.messages.js]
    F --> G
    G --> H[运行时全局消息表]
```

仓库中实际并存两条等价的构建路径。经典的 gulp 路径位于 `build/lib/nls.ts`：它以流的方式处理每个带 SourceMap 的 JS 文件，用 `analyzeLocalizeCalls` 在**原始 TypeScript 源码**上定位 `localize`/`localize2` 调用，再借助 SourceMap 把改写坐标映射回编译后的 JS，最后在流结束时统一产出四个文件。值得注意的细节是：流的第一步是 `sort()`，注释强调"NLS 消息是跨所有文件全局提取并索引的，必须排序才能保证元数据生成稳定"——这意味着**消息索引的稳定性依赖确定性的文件排序**。

新一代 esbuild 路径位于 `build/next/nls-plugin.ts`：它先在转译阶段把每个调用的 key 替换为形如 `%%NLS:vs/workbench/...#someKey%%` 的占位符（`localize2` 使用 `NLS2` 前缀以区分"message 保留"的语义），所有构建共享一个 `NLSCollector` 收集条目；构建完成后 `finalizeNLS` 按 `moduleId + key` 排序分配索引，写出与 gulp 路径完全相同的四个文件，最后 `postProcessNLS` 把占位符回改为数字索引。

Sources: [nls.ts](build/lib/nls.ts#L22-L85) [nls.ts](build/lib/nls.ts#L180-L237) [nls-plugin.ts](build/next/nls-plugin.ts#L45-L61) [nls-plugin.ts](build/next/nls-plugin.ts#L174-L230) [nls-plugin.ts](build/next/nls-plugin.ts#L67-L149) [nls-analysis.ts](build/lib/nls-analysis.ts#L108-L120)

### 四个 NLS 产物的分工

| 产物文件 | 内容 | 消费者 |
|---|---|---|
| `nls.messages.json` | 全量英文消息的扁平字符串数组（索引即序号） | 语言包合并时的英文兜底；Web 端回退加载 |
| `nls.keys.json` | `[moduleId, [key1, key2...]]` 数组，记录每条消息的所属模块与 key | 主进程按构建顺序合并语言包翻译 |
| `nls.metadata.json` | `keys` 与 `messages` 按模块分组的映射 | 翻译工具链（XLF 导入导出） |
| `nls.messages.js` | 一行 `globalThis._VSCODE_NLS_MESSAGES=[...]` 的可执行脚本 | 浏览器端通过 `<script>` 直接注入全局变量 |

`nls.messages.js` 的序列化由 `serializeNlsData` 完成：它把所有非 ASCII 字符转义为 `\uXXXX`，确保产物是纯 ASCII，避免任何编码问题。

Sources: [nls.ts](build/lib/nls.ts#L50-L79) [nlsMessages.ts](build/lib/nlsMessages.ts#L6-L9) [nls-plugin.ts](build/next/nls-plugin.ts#L121-L144)

构建编排层面，`build/gulpfile.vscode.ts` 中的 `core-ci` 任务在并行执行三个 esbuild 打包（桌面、server、server-web）时，注释明确说明"bundles 也会把 NLS 文件写入 out-build"，即上表中的产物随打包流程一并生成。产品化阶段还会用 `computeNLSMetadataHash` 对 `commit + nls.keys.json + nls.messages.json` 计算 SHA-256 哈希（存入 `product.json` 的 `nlsMetadataHash`），它是后续语言包缓存目录的失效判据。

Sources: [gulpfile.vscode.ts](build/gulpfile.vscode.ts#L82-L90) [nlsMetadata.ts](build/lib/nlsMetadata.ts#L10-L18)

## 启动链路：主进程如何装配 NLS 配置

**前置说明**：下图描述桌面版（Electron）从进程启动到 `localize` 可用的时序，涉及主进程引导与渲染进程引导两个阶段。

```mermaid
sequenceDiagram
    participant M as mainImpl.ts (主进程引导)
    participant R as resolveNLSConfiguration<br/>(base/node/nls.ts)
    participant B as bootstrap-esm.ts
    participant W as workbench 渲染进程
    M->>M: 读取 argv.json 中的 locale
    M->>R: resolveNLSConfiguration(...)
    R->>R: 读 userData/languagepacks.json
    R->>R: 按语言链回退定位语言包
    R->>R: 命中/重建 clp 缓存目录
    R-->>M: INLSConfiguration
    M->>M: process.env.VSCODE_NLS_CONFIG = JSON
    M->>B: import vs/code/electron-main/main.js
    B->>B: doSetupNLS(): 读 messagesFile
    B->>B: 填充 globalThis._VSCODE_NLS_MESSAGES / _LANGUAGE
    B->>W: 加载工作台
    W->>W: localize(索引, null) → _format(译文)
```

主进程引导代码在 `app.ready` 之前就尝试提前解析 NLS：如果用户在 `argv.json` 中显式声明了 `locale`，立即发起 `resolveNLSConfiguration`（因为 OS 语言必须等 `app.ready` 后才能获取，提前解析可以缩短启动耗时）；否则推迟到 `onReady` 中与创建代码缓存目录并行执行，并把 `regionalLocale`（区域格式 locale，独立于 UI 语言）补充进配置。此外有一个针对 Windows/Linux 的细节：若 locale 是 `qps-ploc`（微软伪语言语言包），传给 Electron 的 `lang` 开关强制使用 `en`。

最终配置以 JSON 字符串写入 `process.env['VSCODE_NLS_CONFIG']`，随后才 `import` 真正的主进程模块图——这正是渲染进程与实用进程能共享同一份配置的传递通道。

Sources: [mainImpl.ts](src/mainImpl.ts#L136-L161) [mainImpl.ts](src/mainImpl.ts#L163-L174) [mainImpl.ts](src/mainImpl.ts#L217-L249)

`bootstrap-esm.ts` 的 `doSetupNLS` 是全局变量的最终装配点：它解析 `VSCODE_NLS_CONFIG`，根据配置里是否存在 `languagePack.messagesFile` 或 `defaultMessagesFile` 决定读哪份消息文件；开发模式（`VSCODE_DEV`）或无消息文件时直接返回 `undefined`——此时全局 `_VSCODE_NLS_MESSAGES` 保持未定义，`localize` 走"非构建形态"直接用英文原文。若语言包消息文件读取失败，会先写入 `corruptMarkerFile` 标记缓存损坏（下次启动时删除重建），再回退读取英文默认文件，保证界面至少以英文呈现。

Sources: [bootstrap-esm.ts](src/bootstrap-esm.ts#L215-L291)

## 语言包解析与缓存：resolveNLSConfiguration 内部

`src/vs/base/node/nls.ts` 中的 `resolveNLSConfiguration` 是整个体系最核心的决策函数，其逻辑可归纳为五条短路规则与一条缓存链。五种情况下直接返回英文默认配置：开发模式（`VSCODE_DEV`）、伪语言 `pseudo`、`en` 开头的 locale、无 commit（未构建）、无 userDataPath。这条短路注释写得直白——`defaultNLSConfiguration` 只需返回 `resolvedLanguage: 'en'` 和英文消息文件路径。

语言包查找依赖用户数据目录下的 `languagepacks.json`。该文件由语言包扩展的安装/卸载事件驱动维护，结构为 `{ 语言ID: { hash, label, extensions[], translations: { 资源ID: 文件路径 } } }`。定位语言时采用**逐级裁剪回退**：对 `zh-hans-cn` 这样的 locale，先查全串，再依次裁掉最后一个 `-` 后缀重试，直到语言链耗尽。核心翻译条目的 ID 是字面量 `'vscode'`（`translations?.['vscode']`）。

缓存设计利用了"索引稳定性"这一构建期保证：缓存目录为 `<userData>/clp/<packHash>.<language>/<nlsMetadataHash 或 commit>/`，命中时只需 `touch` 目录；未命中时，读取英文 `nls.keys.json` 恢复每条消息的 `(moduleId, key)` 顺序，再逐条到语言包的 `contents[moduleId][key]` 中查译文，查不到就放英文原句，最终把合并结果写为缓存内的 `nls.messages.json`，同时把 `translations` 映射快照写为 `tcf.json`。读取失败则写入 `corrupted.info` 并在下次启动时整目录删除。`nlsMetadataHash` 的意义在此显形：**英文索引表一变（哪怕 commit 未变），缓存路径即刻失效并重建**。

Sources: [nls.ts](src/vs/base/node/nls.ts#L47-L58) [nls.ts](src/vs/base/node/nls.ts#L60-L120) [nls.ts](src/vs/base/node/nls.ts#L122-L158) [nls.ts](src/vs/base/node/nls.ts#L168-L204) [nls.ts](src/vs/base/node/nls.ts#L206-L219)

## 语言包的注册：localizations 贡献点与 languagePacks.json

语言包本质上是普通扩展，其 `package.json` 通过 `contributes.localizations` 声明支持的语言及各资源翻译文件路径。`NativeLanguagePackService`（运行在共享进程中，桌面前端通过 `registerSharedProcessRemoteService` 远程调用它）注册了扩展管理的 `postInstall`/`postUninstall` 参与者：凡是带 `localizations` 贡献的扩展安装或卸载，就触发 `update()` 全量重建 `languagepacks.json`。重建过程遍历所有已装扩展，把每个 `localizationContribution.translations` 展开为 `语言ID → { translations: { 资源ID: 绝对路径 } }`，并用各扩展 UUID+版本号的 MD5 作为语言包 `hash`——这个 hash 与前文的 `clp` 缓存目录名直接对应，装了新版本语言包，hash 变化，缓存自然重建。

服务还提供两类查询能力：`getInstalledLanguages` 从缓存文件枚举已装语言；`getBuiltInExtensionTranslationsUri` 根据 `translations[id]` 找到某个内置扩展在当前语言下的翻译文件 URI——这正是内置扩展（如 Git、配置编辑等）文案被语言包覆盖的机制。语言包基类 `LanguagePackBaseService` 则封装了市场侧逻辑：通过 `category:"language packs"` 查询可用语言包，扩展的 `lp-<locale>` 标签即语言标识（`getLocale` 函数解析它）。

Web 版没有本地文件系统，`WebLanguagePacksService` 的 `getInstalledLanguages` 直接返回空数组，仅保留基于市场清单查询翻译 URI 的能力。

Sources: [languagePacks.ts](src/vs/platform/languagePacks/common/languagePacks.ts#L15-L31) [languagePacks.ts](src/vs/platform/languagePacks/common/languagePacks.ts#L44-L74) [languagePacks.ts](src/vs/platform/languagePacks/node/languagePacks.ts#L32-L51) [languagePacks.ts](src/vs/platform/languagePacks/node/languagePacks.ts#L134-L169) [languagePacks.ts](src/vs/platform/languagePacks/node/languagePacks.ts#L171-L179) [languagePackService.ts](src/vs/workbench/services/localization/electron-browser/languagePackService.ts#L6-L9) [languagePacks.ts](src/vs/platform/languagePacks/browser/languagePacks.ts#L73-L77)

### 用户切换语言的完整交互

用户在命令面板选择"Configure Display Language"后的落地实现是 `NativeLocaleService.setLocale`：若目标语言包未安装，仅允许安装发布者为 `ms-ceintl`（微软官方翻译团队）的语言包，否则只打开扩展视图引导用户；安装完成后弹出重启确认对话框，确认后通过 `IJSONEditingService` 把 `"locale": "<语言ID>"` 写入 `argv.json` 并重启。`clearLocalePreference` 则反向地删除该字段回到英文。这也解释了为什么 `argv.json` 被称为"运行时设置"——它是 locale 偏好的持久化位置，主进程引导时的提前解析正是读取它。

Sources: [locale.ts](src/vs/workbench/services/localization/common/locale.ts#L9-L22) [localeService.ts](src/vs/workbench/services/localization/electron-browser/localeService.ts#L80-L129) [localeService.ts](src/vs/workbench/services/localization/electron-browser/localeService.ts#L131-L179)

## Web 与远程场景：语言协商在哪里发生

**前置说明**：下图展示 vscode.dev / 远程 Web 客户端确定语言的决策流。与桌面版"主进程读 argv.json"不同，Web 端由服务器在渲染 HTML 时完成协商。

```mermaid
flowchart TD
    A[浏览器请求 / ] --> B{Cookie<br/>vscode.nls.locale 存在?}
    B -->|是| C[locale = Cookie 值]
    B -->|否| D[locale = Accept-Language<br/>首选项]
    C --> E{以 en 开头 且<br/>配置了 nlsCoreBaseUrl?}
    D --> E
    E -->|否| F[WORKBENCH_NLS_URL 置空<br/>英文回退脚本生效]
    E -->|是| G[构造 CDN 地址<br/>commit/version/locale/nls.messages.js]
    F --> H[渲染 workbench.html]
    G --> H
```

服务器端 `webClientServer.ts` 的语言协商只有三行核心逻辑：优先取 `vscode.nls.locale` Cookie，其次取 `Accept-Language` 头的第一项，缺省 `en`。非英文时通过 `createNlsUrl` 拼出形如 `<nlsBaseUrl>/<commit>/<version>/<locale>/nls.messages.js` 的 CDN 地址。`workbench.html` 模板则固定加载两个 `<script type="module">`：先加载英文兜底 `nls.messages.js`，再尝试加载语言包版本——后者会覆盖前者设置的全局变量，注释特意写明加载顺序不可更改。对应的 CSP 策略中专门放行了 `nlsBaseUrl` 域名。

远程开发场景下，服务端（VS Code Server）也需要自己的 `INLSConfiguration`：`remoteLanguagePacks.ts` 提供了带内存缓存的 `getNLSConfiguration`，内部复用与桌面完全相同的 `resolveNLSConfiguration`，只是 `nlsMetadataPath` 指向服务器安装目录。这使得扩展宿主进程在远程机器上同样能拿到正确语言的消息表。

Sources: [webClientServer.ts](src/vs/server/node/webClientServer.ts#L141-L143) [webClientServer.ts](src/vs/server/node/webClientServer.ts#L145-L159) [webClientServer.ts](src/vs/server/node/webClientServer.ts#L453-L470) [workbench.html](src/vs/code/browser/workbench/workbench.html#L95-L99) [remoteLanguagePacks.ts](src/vs/server/node/remoteLanguagePacks.ts#L13-L39)

## 扩展的本地化：vscode.l10n 与 bundle 文件

核心代码用 `vs/nls`，而**扩展作者**面对的是 `vscode.l10n` API，其运行时实现位于 `extHostLocalizationService.ts`。扩展本地化采用"约定文件名"而非索引表：语言包（或扩展自身 `l10n` 目录）中的 `bundle.l10n.<语言>.json` 是一个 `{ 消息key: 译文 }` 的扁平字典，key 就是英文原文本身（若带注释则追加 `/注释` 后缀）。`getMessage` 在默认语言下直接 `format2` 英文串；非默认语言则先查 `bundleCache`，查不到记录警告并回退英文。缓存按扩展 ID 组织，首次激活该扩展时通过 `initializeLocalizedMessages` 拉取：非内置扩展从 `扩展目录/l10n/bundle.l10n.<语言>.json` 读取，内置扩展则询问主进程侧的 `getBuiltInExtensionTranslationsUri`（即上文语言包 `translations` 表），且内置扩展的译文要取返回内容中的 `contents.bundle` 字段——这是语言包 JSON 中的一个约定 key。

翻译的生产侧同样有配套工具：`build/npm/update-localization-extension.ts` 把 XLF 翻译文件导入语言包扩展仓库，生成 `translations/` 目录并回写 `package.json` 的 `contributes.localizations.translations` 路径；核心与扩展的翻译项目划分由 `build/lib/i18n.resources.json` 定义——`vs/base`、`vs/editor`、`vs/platform` 归入 `vscode-editor` 项目，`vs/code`、`vs/workbench` 归入 `vscode-workbench` 项目，每个内置扩展是独立项目。语言清单（`defaultLanguages`/`extraLanguages`，如 `zh-cn → chs`、`pt-br → ptb` 的目录名映射）维护在 `build/lib/i18n.ts` 中，XLF 的解析与生成则委托给 `@vscode/l10n-dev` 工具库。

Sources: [extHostLocalizationService.ts](src/vs/workbench/api/common/extHostLocalizationService.ts#L16-L50) [extHostLocalizationService.ts](src/vs/workbench/api/common/extHostLocalizationService.ts#L60-L105) [update-localization-extension.ts](build/npm/update-localization-extension.ts#L69-L120) [i18n.resources.json](build/lib/i18n.resources.json#L1-L31) [i18n.ts](build/lib/i18n.ts#L23-L47) [i18n.ts](build/lib/i18n.ts#L14)

## 质量守护：让"忘记本地化"在提交前就失败

本地化体系的一致性依赖强制的静态检查。核心规则 `code-no-unexternalized-strings` 的工作方式颇具巧思——**它以引号风格作为外部化标记**：代码约定单引号字符串为普通字符串，**双引号字符串被视为"未外部化"**并报错；`localize`/`localize2` 调用中出现的字符串字面量会从违规集合中移除（key 与 message 分别登记），`l10n.t` 调用亦然。在此之上规则还执行两项深度检查：key 必须匹配 `^[_a-zA-Z0-9][ .\-_a-zA-Z0-9]*$` 的合法标识符模式；同一 key 若对应不同 message 内容，判为重复键冲突。

| 规则文件 | 约束目标 | 防护的问题 |
|---|---|---|
| `code-no-unexternalized-strings.ts` | 双引号字面量、localize key 格式与唯一性 | 面向用户的文案未走本地化管道 |
| `code-no-localization-template-literals.ts` | 禁止在本地化场景使用模板字符串 | 动态拼接破坏翻译单元完整性 |
| `code-no-nls-in-standalone-editor.ts` | standalone editor 构建禁止依赖 nls | Monaco 独立发行版无语言包体系 |
| `code-no-icons-in-localized-strings.ts` | 本地化字符串中禁止内嵌图标语法 | 图标标记会被翻译人员误改 |

前两条规则相互配合，构成了"写 UI 文案必须 `localize`，`localize` 必须规范"的双向约束；对规则的完整设计思路（含分层依赖检查器）在本目录其他页面有专门展开，可参见[代码质量守护：自定义 ESLint 规则与分层依赖检查器](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)。

Sources: [code-no-unexternalized-strings.ts](.eslint-plugin-local/code-no-unexternalized-strings.ts#L26-L39) [code-no-unexternalized-strings.ts](.eslint-plugin-local/code-no-unexternalized-strings.ts#L46-L103) [code-no-unexternalized-strings.ts](.eslint-plugin-local/code-no-unexternalized-strings.ts#L124-L173) [code-no-unexternalized-strings.ts](.eslint-plugin-local/code-no-unexternalized-strings.ts#L180-L199)

## 实践清单：正确编写一条可翻译文案

基于以上机制，为 `src/vs` 下的核心代码贡献文案时需要遵守的规则可以压缩为一张清单：

1. **导入与调用**：从 `vs/nls.js` 导入 `localize`（纯文案）或 `localize2`（需要英文原文对照时），不要自己拼接字符串。
2. **引号约定**：key 与 message 一律使用双引号字面量——这是被 ESLint 规则识别为"已外部化"的标记；其余字符串保持单引号。
3. **占位符**：使用 `{0}`、`{1}` 位置占位符；改动了占位符的数量或含义时**必须更换 key**，接口注释明确警告这会导致复用不兼容的旧翻译。
4. **翻译注释**：对含义不明显的文案，使用对象形态 `localize({ key: '...', comment: ['...'] }, ...)` 提供上下文，注释会随 XLF 发送给翻译人员。
5. **key 唯一且合规**：key 需匹配规则中的合法字符集，且整个仓库范围内同一 key 不得对应不同 message（CI 会因重复键报错）。

扩展开发侧的对应实践则是：文案用 `vscode.l10n.t`，翻译文件放在 `l10n/` 目录并命名为 `bundle.l10n.<语言>.json`，`package.json` 中声明 `"l10n": "./l10n"`；扩展描述类元数据（如命令标题）则使用 `package.nls.json` + `"%key%"` 引用机制——这属于[内置扩展解剖：语法高亮、语言特性与主题的目录结构](16-nei-zhi-kuo-zhan-jie-pou-yu-fa-gao-liang-yu-yan-te-xing-yu-zhu-ti-de-mu-lu-jie-gou)中扩展清单约定的范畴。

Sources: [nls.ts](src/vs/nls.ts#L17-L21) [nls.ts](src/vs/nls.ts#L55-L81) [extHostLocalizationService.ts](src/vs/workbench/api/common/extHostLocalizationService.ts#L96-L105)

## 机制全景回顾

把各阶段串起来，VS Code 本地化体系的完整生命周期可以概括为一张四段式流水线：**编码期**（`localize` 调用 + ESLint 约束）→ **构建期**（AST 分析、字符串索引化、四份 NLS 产物、元数据哈希）→ **启动期**（argv.json/OS 语言协商 → languagepacks.json 定位语言包 → clp 缓存合并译文 → 环境变量传递 → 全局变量注入）→ **运行期**（`localize(索引, null)` 数组取值 + `pseudo` 验证 + 译文缺失回退英文）。每个环节都有明确的失效与回退策略：缓存有 corrupt marker、Web 有英文兜底脚本、译文缺条目用原句顶上——"永不白屏、永不报错地缺译"是该体系贯穿始终的工程信条。

若想继续深入与本页相邻的主题，推荐阅读顺序：先看[构建系统解析：gulp 任务管道与核心编译流程](18-gou-jian-xi-tong-jie-xi-gulp-ren-wu-guan-dao-yu-he-xin-bian-yi-liu-cheng)理解 NLS 产物如何随打包生成，再看[进程模型与 IPC：Electron 主进程、实用进程与共享进程](27-jin-cheng-mo-xing-yu-ipc-electron-zhu-jin-cheng-shi-yong-jin-cheng-yu-gong-xiang-jin-cheng)理解语言包服务为何寄居于共享进程，最后以[远程开发架构：server 层与 remote 运行时](28-yuan-cheng-kai-fa-jia-gou-server-ceng-yu-remote-yun-xing-shi)收尾，把 Web 端语言协商放回远程整体架构中观察。