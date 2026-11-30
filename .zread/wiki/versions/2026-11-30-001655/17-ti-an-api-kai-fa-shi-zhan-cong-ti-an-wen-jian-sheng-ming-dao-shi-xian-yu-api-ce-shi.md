本页承接[扩展 API 契约：vscode.d.ts 稳定 API 与提案机制](14-kuo-zhan-api-qi-yue-vscode-d-ts-wen-ding-api-yu-ti-an-ji-zhi)中的概念讲解，将焦点转向可操作的工程实践：如何在 Code - OSS 仓库中新建一个提案 API、如何维护自动生成的提案注册表、如何在 extHost 与扩展点两侧实现并用守卫函数强制门控、如何在 `package.json` 中声明提案以解锁它们，以及如何在内置的 `vscode-api-tests` 扩展中为提案编写集成测试并运行。所有步骤均以仓库中的真实代码为准，不涉及任何推测性设计。

Sources: [README.md](src/vscode-dts/README.md#L13-L19)

## 提案 API 的管控模型总览

提案 API 的核心矛盾是：类型声明是静态的，而“哪个扩展可以在哪个构建里调用它”是运行时决策。Code - OSS 通过四个协作层解决这一矛盾——**声明层**（`vscode.proposed.*.d.ts` 提案文件）、**注册表层**（自动生成的 `extensionsApiProposals.ts`）、**清单层**（扩展 `package.json#enabledApiProposals` 声明）与**运行时门控层**（`ExtensionsProposedApi` 过滤加 `checkProposedApiEnabled`/`isProposedApiEnabled` 守卫）。理解这四层的分工是后续每一步操作的基础。

```mermaid
flowchart LR
    A["声明层<br/>src/vscode-dts/vscode.proposed.xxx.d.ts"] -- "gulp watch 自动扫描" --> B["注册表层<br/>extensionsApiProposals.ts<br/>(生成文件, 勿手改)"]
    B -- "schema enum 校验清单声明" --> C["清单层<br/>package.json#enabledApiProposals"]
    C -- "deltaExtensions 时逐扩展过滤" --> D["运行时门控层<br/>ExtensionsProposedApi<br/>checkProposedApiEnabled"]
    D -- "未声明提案则抛错/清空" --> E["扩展代码中的<br/>vscode.* 提案调用"]
```

Sources: [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L21-L57), [extensions.ts](src/vs/workbench/services/extensions/common/extensions.ts#L326-L337)

值得注意的是，提案注册表 `extensionsApiProposals.ts` 的文件头明确标注 `THIS IS A GENERATED FILE. DO NOT EDIT DIRECTLY`，其内容完全由 `src/vscode-dts` 目录下的提案文件名推导而来；`ApiProposalName` 类型（所有合法提案名的联合类型）也从这里导出，供守卫函数做编译期检查。这意味着“提案是否存在”的单一事实来源始终是 `src/vscode-dts` 目录，而非任何手写清单。

Sources: [extensionsApiProposals.ts](src/vs/platform/extensions/common/extensionsApiProposals.ts#L6-L8), [extensionsApiProposals.ts](src/vs/platform/extensions/common/extensionsApiProposals.ts#L583-L584)

## 第一步：创建提案声明文件

新建提案的第一个动作是在 `src/vscode-dts/` 目录创建一个符合 `vscode.proposed.[a-zA-Z]+.d.ts` 命名模式的**全新**文件（`vscode-dts` 目录内的 ESLint 插件与官方约定都强制这一命名规则）。文件必须以 `declare module 'vscode'` 包裹，把提案 API 写成对现有命名空间的扩展——例如 `workbenchMode` 提案就只在 `workspace` 命名空间上追加了 `mode` 只读属性与 `onDidChangeMode` 事件，整个文件不足 35 行。

Sources: [README.md](src/vscode-dts/README.md#L13-L16), [vscode.proposed.workbenchMode.d.ts](src/vscode-dts/vscode.proposed.workbenchMode.d.ts#L6-L34)

提案文件同时也是对外承诺的“API 合同”，因此要遵守与稳定 API 一致的书写规范。仓库为 `**/vscode.d.ts` 与 `**/vscode.proposed.*.d.ts` 两类文件单独配置了一组 `local/vscode-dts-*` 自定义 ESLint 规则（均为 `warn` 级别），覆盖事件命名（`onDidXxx` 动词前缀）、provider 命名、必须使用 `export`、`Thenable` 优先、JSDoc 中提 `vscode` 而非其他称谓等维度。若提案引入了新的类型或函数形态，这些规则会在 `pnpm run lint` 阶段给出警告提示。

Sources: [eslint.config.js](eslint.config.js#L929-L950)

类型层面，提案文件并非孤立存在：`src/tsconfig.vscode-proposed-dts.json` 把 `vscode.d.ts` 与全部 `vscode.proposed.*.d.ts` 一起纳入编译，保证提案声明与稳定声明可以相互引用且整体通过严格类型检查。实际编码时，可参考 `vscode.proposed.environmentPower.d.ts` 这种较完整的样例——它在 `env.power` 命名空间内同时声明了事件、`Thenable` 方法与字符串字面量类型。

Sources: [tsconfig.vscode-proposed-dts.json](src/tsconfig.vscode-proposed-dts.json#L1-L8), [vscode.proposed.environmentPower.d.ts](src/vscode-dts/vscode.proposed.environmentPower.d.ts#L6-L17), [vscode.proposed.environmentPower.d.ts](src/vscode-dts/vscode.proposed.environmentPower.d.ts#L132-L147)

## 第二步：同步提案注册表

提案文件落盘后，必须让注册表 `src/vs/platform/extensions/common/extensionsApiProposals.ts` 与之保持同步，否则清单声明中的提案名会被视为不存在。生成逻辑位于 `build/lib/apiProposalNames.ts`：它用正则 `/vscode\.proposed\.(?<name>[a-zA-Z\d]+)\.d\.ts$/` 从文件名提取提案名，为每个提案生成指向 `raw.githubusercontent.com` 的 URL，并按名称排序后拼出完整注册表源码。

Sources: [apiProposalNames.ts](build/lib/apiProposalNames.ts#L13-L34)

同步有三条触发路径。**开发时**，`pnpm run watch` / `compile-client` / `build-fast` 会自动再生成——gulp 中 `compile-client` 任务以串行方式包含 `compile-api-proposal-names`，`watch-client` 任务则以并行方式挂载 `watch-api-proposal-names` 监视任务。**显式再生成**可用 `pnpm run gulp compile-api-proposal-names`；**只校验不改文件**则运行 `pnpm run gulp check-api-proposal-names`，它复用同一生成器比对现有文件内容（允许 LF/CRLF 差异），发现过期即报错。

Sources: [README.md](src/vscode-dts/README.md#L21-L44), [gulpfile.ts](build/gulpfile.ts#L25-L45), [compilation.ts](build/lib/compilation.ts#L297-L306)

这项检查在生产 CI 中是 `core-ci` 的第一步（先于类型检查、转译与打包），在 PR CI 中则是 `core-ci-pr` 的第一步并在转译后停止——也就是说，忘记提交更新后的注册表会直接卡在流水线最前面，而不是到打包阶段才暴露。提交提案变更时，请把再生成后的 `extensionsApiProposals.ts` 一并纳入 commit。

Sources: [README.md](src/vscode-dts/README.md#L33-L44)

## 第三步：实现提案 API 并加运行时守卫

声明了类型，还必须有人实现行为。提案的实现位置与稳定 API 相同：extHost 侧在 `src/vs/workbench/api/common/extHost*.ts` 中组装 `vscode.*` 门面对象，mainThread 侧通过 RPC 通道对接工作台（通道模式详见[扩展宿主架构：mainThread 与 extHost 的 RPC 通道模式](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi)）。关键差异在于：稳定 API 直接暴露，而**提案 API 的每个入口都必须显式调用守卫函数**，将提案名作为参数传入。

Sources: [extHost.api.impl.ts](src/vs/workbench/api/common/extHost.api.impl.ts#L30-L30), [README.md](src/vscode-dts/README.md#L17-L18)

两个守卫函数都定义在扩展服务层。`isProposedApiEnabled` 做布尔判断——检查 `extension.enabledApiProposals` 数组是否包含提案名；`checkProposedApiEnabled` 在判断失败时直接抛出错误，错误信息会同时列出该扩展声明了哪些提案、缺少哪个提案，并提示用 `--enable-proposed-api` 或扩展开发模式启动。由于提案名参数的类型是 `ApiProposalName`（由生成注册表导出），拼写错误在编译期即可被发现。

Sources: [extensions.ts](src/vs/workbench/services/extensions/common/extensions.ts#L326-L337)

在 `extHost.api.impl.ts` 的 `vscode.env` 门面中可以看到标准的守卫写法：`telemetryConfiguration`、`isMeteredConnection`、`remoteAuthority`、`appQuality`、`getDataChannel`、`power` 等提案属性/方法，全部以 `checkProposedApiEnabled(extension, '提案名')` 作为 getter 或函数体的第一条语句。这样即使类型层面被提案 `d.ts` 解锁，未声明提案的扩展在运行时仍会被拒绝。

```typescript
get power(): typeof vscode.env.power {
    checkProposedApiEnabled(extension, 'environmentPower');
    return { /* ... */ };
}
```

Sources: [extHost.api.impl.ts](src/vs/workbench/api/common/extHost.api.impl.ts#L452-L465), [extHost.api.impl.ts](src/vs/workbench/api/common/extHost.api.impl.ts#L499-L524)

除了 extHost 侧的程序化 API，提案还常用于解锁**扩展贡献点**（contribution points）。这类门控发生在 mainThread/工作台侧解析清单时，用的是非抛错的 `isProposedApiEnabled`：例如视图容器扩展点规定，向 `remote` 容器注册视图要求启用 `contribViewsRemote` 提案、向 `agentSessions` 容器注册则要求 `chatSessionsProvider` 提案，未启用时仅发出警告并跳过该项贡献，不会导致整个扩展崩溃。

Sources: [viewsExtensionPoint.ts](src/vs/workbench/api/browser/viewsExtensionPoint.ts#L454-L462), [statusBarExtensionPoint.ts](src/vs/workbench/api/browser/statusBarExtensionPoint.ts#L267-L267)

## 第四步：在清单中声明并解锁提案

实现完成后，扩展通过 `package.json` 的 `enabledApiProposals` 数组声明要使用的提案。清单 schema 会根据生成注册表动态生成校验规则——`items.enum` 直接取自 `Object.keys(allApiProposals)`，`markdownEnumDescriptions` 则给出每个提案的 `d.ts` 链接，因此在编辑器里写错提案名会得到即时校验提示；旧的 `enableProposedApi` 布尔字段已被标记废弃。扫描阶段还会对每个提案名执行 `split('@')[0]`，支持 `proposal@version` 形式的写法，并将原始声明备份到 `originalEnabledApiProposals` 以供功能页渲染。

Sources: [extensionsRegistry.ts](src/vs/workbench/services/extensions/common/extensionsRegistry.ts#L243-L250), [extensions.ts](src/vs/platform/extensions/common/extensions.ts#L627-L629), [extensionsScannerService.ts](src/vs/platform/extensionManagement/common/extensionsScannerService.ts#L748-L751)

声明并不等于解锁。扩展服务在注册表增量更新时（`deltaExtensions`）对每个扩展调用 `ExtensionsProposedApi.updateEnabledApiProposals`，按以下决策链**重写** `enabledApiProposals` 字段。理解这条链是排查“提案不生效”问题的关键。

```mermaid
flowchart TD
    S["扩展的 enabledApiProposals 声明"] --> F{"提案名存在于注册表?"}
    F -- "否" --> E1["logService.error 并剔除该提案名"]
    F -- "是" --> X{"在 extensionsAllowedAnyApiProposal<br/>硬编码例外名单中?"}
    X -- "是" --> OK["按声明原样放行"]
    X -- "否" --> P{"product.json<br/>extensionEnabledApiProposals<br/>覆盖了该扩展?"}
    P -- "是" --> OV["以 product.json 清单覆盖,<br/>开发模式下差异部分额外放行并报错"]
    P -- "否" --> EV{"非稳定构建(未打包) /<br/>扩展开发模式 /<br/>--enable-proposed-api 命中?"}
    EV -- "是" --> OK
    EV -- "否" --> E2["非内置扩展: 清空全部提案声明并报错"]
```

Sources: [abstractExtensionService.ts](src/vs/workbench/services/extensions/common/abstractExtensionService.ts#L331-L332), [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L65-L121)

四种解锁机制的作用范围各不相同，实际开发中最常用的是“开发模式自动放行”与 `--enable-proposed-api`；`product.json` 覆盖则服务于微软官方发行版中已被授权使用提案的内置扩展（如 Copilot）。注意 `ExtensionsProposedApi` 的构造逻辑：凡未打包的源码运行一律放行全部声明，而开发扩展指向稳定版构建时提案会被拒绝——这解释了为什么提案调试必须在源码构建或 Insiders 环境进行。

| 机制 | 配置位置 | 生效条件 | 典型场景 |
| --- | --- | --- | --- |
| 硬编码例外清单 | `extensionsProposedApiExceptions.ts` | 任何构建 | 极少数官方团队扩展（改动需 API owner 审批） |
| product.json 覆盖 | `product.json#extensionEnabledApiProposals` | 发行版内置扩展，覆盖扩展自身声明 | Copilot 等官方内置扩展按需授权 |
| `--enable-proposed-api` 命令行 | 启动参数（可带扩展 ID） | 未打包构建或带该参数启动 | 联调、自动化测试 |
| 开发模式放行 | `--extensionDevelopmentPath` + 非稳定质量构建 | 源码运行 / 开发扩展 | 日常提案开发与调试 |

Sources: [extensionsProposedApiExceptions.ts](src/vs/workbench/services/extensions/common/extensionsProposedApiExceptions.ts#L6-L15), [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L33-L38), [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L86-L108)

这套门控本身也有单元测试覆盖：`extensionsProposedApi.test.ts` 通过构造 `enabledApiProposals` 后调用 `updateEnabledApiProposals` 断言过滤结果，是修改门控逻辑时必须同步维护的用例。

Sources: [extensionsProposedApi.test.ts](src/vs/workbench/services/extensions/test/common/extensionsProposedApi.test.ts#L26-L26)

## 第五步：用 vscode-api-tests 编写并运行 API 测试

仓库约定“提案大概率需要在 vscode-api-tests 中补充测试”（`vscode-dts/README.md` 明确要求）。该扩展位于 `extensions/vscode-api-tests`，是一个 `private: true` 的内置扩展，其 `package.json` 声明了 50 余项 `enabledApiProposals`（如 `environmentPower`、`resolvers`、`testObserver`、`tunnels` 等），因此它是在真实扩展宿主中驱动提案 API 的标准载体。为你的提案添加测试时，第一件事就是把提案名加入这份清单。

Sources: [README.md](src/vscode-dts/README.md#L18-L19), [package.json](extensions/vscode-api-tests/package.json#L7-L65)

测试用例本身是普通 mocha 集成测试，直接 `import * as vscode from 'vscode'` 后对提案 API 做行为断言。以 `environmentPower` 提案为例，`env.power.test.ts` 验证 `isOnBatteryPower()` 返回布尔值、`getSystemIdleState()` 返回合法枚举字符串、事件句柄可注册并可 dispose 等；由于该提案在浏览器端部分能力不可用，用例还针对 `PowerSaveBlocker.id === -1` 做了平台分支处理——这提示我们提案测试应显式覆盖运行环境差异。

Sources: [env.power.test.ts](extensions/vscode-api-tests/src/singlefolder-tests/env.power.test.ts#L10-L53)

运行方式有两套入口，底层参数一致。集成测试脚本 `scripts/test-integration.bat|sh` 的 `api-folder` 套件以 `--enable-proposed-api=vscode.vscode-api-tests --extensionDevelopmentPath=<仓库>/extensions/vscode-api-tests --extensionTestsPath=<仓库>/extensions/vscode-api-tests/out/singlefolder-tests` 启动 Electron 并加载测试工作区；`api-workspace` 套件同理运行 `workspace-tests` 目录。开发调试则可用 `pnpm run test-extension`（即 `vscode-test`），其配置文件 `.vscode-test.js` 预置了 `vscode-api-tests-folder` 与 `vscode-api-tests-workspace` 两个标签，`files` 通配分别指向 `out/singlefolder-tests/**/*.test.js` 与 `out/workspace-tests/**/*.test.js`。

| 运行途径 | 命令 | 覆盖范围 |
| --- | --- | --- |
| 集成测试脚本（CI 同款） | `scripts\test-integration.bat --suite api-folder` / `--suite api-workspace` | singlefolder-tests / workspace-tests 全量 |
| 按名称过滤 | `scripts\test-integration.bat --suite api-folder --grep "env.power"` | 匹配的用例子集 |
| 开发调试 | `pnpm run test-extension -l vscode-api-tests-folder` | `.vscode-test.js` 定义的单套件 |
| 单元级门控测试 | `scripts/test.bat --run src/vs/workbench/services/extensions/test/common/extensionsProposedApi.test.ts` | 门控逻辑本身 |

Sources: [test-integration.bat](scripts/test-integration.bat#L190-L204), [.vscode-test.js](.vscode-test.js#L75-L86), [package.json](package.json#L25-L25)

更完整的测试分层（单元/集成/冒烟）见[测试体系全景：单元、集成、冒烟与发布健全性测试](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi)；mocha 用例组织与 `Disposable` 泄漏防护的写法细节见[编写单元测试：mocha 用例组织与 Disposable 泄漏防护](24-bian-xie-dan-yuan-ce-shi-mocha-yong-li-zu-zhi-yu-disposable-xie-lou-fang-hu)。

## 排错指南：提案为何没有生效

提案 API 的失败模式高度收敛，绝大多数问题可对照下表定位。所有错误消息都由前文引用的代码路径产生，因此看到报错时应先核对扩展 `package.json` 与当前启动方式，再检查注册表是否过期。

| 症状 / 错误消息 | 根因 | 处置方式 |
| --- | --- | --- |
| `Extension 'x' wants API proposal 'y' but that proposal DOES NOT EXIST` | 提案已转正（并入 `vscode.d.ts`）或提案名拼写错误 | 从清单移除；若已转正直接使用稳定 API |
| `CANNOT USE these API proposals ... MUST start in extension development mode or use --enable-proposed-api` | 非内置扩展在已构建发行版中声明提案 | 用扩展开发模式或 `--enable-proposed-api <id>` 启动 |
| `checkProposedApiEnabled` 抛出 `CANNOT use API proposal: y` | extHost 门面守卫检测到提案未在（过滤后的）声明中 | 将提案名补入 `enabledApiProposals` |
| `appears in product.json but enables LESS API proposals ... WILL BE BROKEN` | 扩展在 product.json 有授权但清单声明了更多提案 | 同步更新 `product.json#extensionEnabledApiProposals` |
| `API proposal registry ... is out of date`（CI 第一步即失败） | 增删提案文件后未提交再生成的注册表 | 运行 `pnpm run gulp compile-api-proposal-names` 并提交 |
| 类型检查通过但运行时无该属性 | 只写了 `d.ts` 未实现，或实现处缺少守卫导致被跳过 | 按“第三步”补齐实现与守卫 |

Sources: [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L47-L53), [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L70-L78), [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L100-L119), [extensions.ts](src/vs/workbench/services/extensions/common/extensions.ts#L333-L337), [apiProposalNames.ts](build/lib/apiProposalNames.ts#L52-L81)

## 提案转正与收尾清单

提案的生命周期终点有两条路：转正（API 合并入 `vscode.d.ts`、删除提案文件）或废弃（直接删除提案文件）。两种情况下，注册表都会随 `watch` 再生成而移除对应条目；此前引用该提案的 `product.json` 授权与扩展声明会转而收到 "proposal DOES NOT EXIST" 警告/错误，这正是设计意图——强制所有下游同步清理，防止已定稿 API 继续以提案身份流通。日常开发的 watch 工作流（含注册表自动再生成）详见[开发工作流：watch 编译监视、调试与变更验证实践](3-kai-fa-gong-zuo-liu-watch-bian-yi-jian-shi-diao-shi-yu-bian-geng-yan-zheng-shi-jian)。

Sources: [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L47-L53), [extensionsProposedApi.ts](src/vs/workbench/services/extensions/common/extensionsProposedApi.ts#L70-L78)

提交一个完整提案 PR 前，建议对照下列清单逐项确认，每一项都对应前文验证过的机制：

| `#` | 检查项 | 验证手段 |
| --- | --- | --- |
| 1 | 提案文件命名符合 `vscode.proposed.[a-zA-Z]+.d.ts` 且位于 `src/vscode-dts` | 目录比对 |
| 2 | 注册表已随提案文件再生成并纳入 commit | `pnpm run gulp check-api-proposal-names` |
| 3 | 实现处调用 `checkProposedApiEnabled`/`isProposedApiEnabled` 且提案名类型安全 | 编译期 `ApiProposalName` 检查 |
| 4 | 提案已加入 `vscode-api-tests` 的 `enabledApiProposals` 并编写测试 | `--suite api-folder` 运行通过 |
| 5 | `vscode-dts-*` ESLint 规则无新增警告 | `pnpm run lint` |
| 6 | 理解提案不可随扩展发布 | `package.json` schema 说明 |

Sources: [extensionsRegistry.ts](src/vs/workbench/services/extensions/common/extensionsRegistry.ts#L243-L244), [eslint.config.js](eslint.config.js#L943-L966), [package.json](extensions/vscode-api-tests/package.json#L7-L11)

若要理解提案在扩展宿主中的 RPC 落地细节，继续阅读[扩展宿主架构：mainThread 与 extHost 的 RPC 通道模式](15-kuo-zhan-su-zhu-jia-gou-mainthread-yu-exthost-de-rpc-tong-dao-mo-shi)；若关注守护提案质量的 ESLint 规则实现，见[代码质量守护：自定义 ESLint 规则与分层依赖检查器](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi)。