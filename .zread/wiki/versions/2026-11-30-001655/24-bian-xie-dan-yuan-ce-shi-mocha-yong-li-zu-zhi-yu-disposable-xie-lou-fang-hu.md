VS Code 仓库的单元测试体系建立在两个支柱之上：**mocha 的 tdd UI 套件组织约定**与**全局 Disposable 泄漏检测机制**。本文面向需要为新代码补测试的中级开发者，解剖测试文件从编译产物发现、加载到泄漏校验的完整链路，并给出可直接套用的用例编写模式。所有机制均有仓库内源码佐证，无任何推测成分。

## 单元测试的定位与运行矩阵

仓库将测试分为三类，单元测试以 `.test.ts` 为后缀，放在被测模块同级的 `test/` 目录下（即 `src/vs/**/test/`），集成测试使用 `.integrationTest.ts` 后缀，扩展测试则位于 `extensions/*/` 并走扩展宿主测试系统。单元测试的特殊之处在于：同一份用例会依据其所处分层（common、browser、node 等）在多个运行环境中执行。

| 类型 | 文件后缀 | 位置 | 运行环境 |
|------|---------|------|---------|
| 单元测试 | `.test.ts` | `src/vs/**/test/` | Browser、Electron 或 Node.js（取决于分层） |
| 集成测试 | `.integrationTest.ts` | `src/vs/**/test/` | 真实外部 API |
| 扩展测试 | 标准扩展测试系统 | `extensions/*/` | 扩展宿主 |

Sources: [writing-tests.instructions.md](.github/instructions/writing-tests.instructions.md#L10-L16)

这份官方指令文件同时确立了写作基线：使用 mocha 的 `suite`/`test` 接口配合 `assert` 模块与 `sinon` 打桩；每个用例断言尽量精简（倾向单个 `assert.deepStrictEqual` 快照而非多条细粒度断言）；不要往错误的 suite 里塞测试；不要污染全局对象，而应让依赖可注入。此外还有一条容易被忽视的时序纪律：在重启或销毁 fixture 之前，必须 await 测试所断言的后台工作完成——一个被 await 的变更可能只是"调度"了发现或发布动作，此时应优先使用被动完成信号。

Sources: [writing-tests.instructions.md](.github/instructions/writing-tests.instructions.md#L26-L54)

## 基础设施全景：三个运行器，一份用例

单元测试没有采用裸 mocha CLI，而是由三个自研运行器驱动同一批编译产物：**Electron 渲染器运行器**（`scripts/test.bat` / `scripts/test.sh`，最贴近 VS Code 实际发货环境，拥有 DOM 与 Node API）、**浏览器运行器**（`pnpm run test-browser`，经 Playwright 在 chromium/webkit 中运行 common 与 browser 分层用例）、**Node.js 运行器**（`pnpm run test-node`）。三者共享 `test/unit/` 下的并行调度（`parallel.ts`）、报告器与失败重跑逻辑。

```mermaid
graph TB
    subgraph 编译产物
        OUT["out/ 目录<br/>**/test/**/*.test.js"]
    end
    subgraph 三个运行器
        E["Electron 运行器<br/>test/unit/electron/index.js<br/>scripts/test.bat"]
        B["浏览器运行器<br/>test/unit/browser/index.js<br/>pnpm run test-browser"]
        N["Node 运行器<br/>test/unit/node/index.ts<br/>pnpm run test-node"]
    end
    subgraph Mocha 实例
        M["new Mocha({ ui: 'tdd' })<br/>注册 suite / test 全局"]
    end
    subgraph 每个测试套件内
        G["ensureNoDisposablesAreLeakedInTestSuite()"]
        T["DisposableTracker 全局追踪"]
    end
    ESLint["ESLint 护栏规则<br/>code-ensure-no-disposables-leak-in-test 等"]
    E --> M
    B --> M
    N --> M
    OUT --> E
    OUT --> B
    OUT --> N
    M --> G
    G --> T
    ESLint -.强制.-> G
```

Electron 与 Node 运行器的测试发现均基于对 `out/` 目录的 glob 扫描，默认模式为 `**/test/**/*.test.js`——这就是为什么测试文件必须以 `.test.ts` 命名并放在 `test/` 目录：只有这样才能被编译进 `out/` 并被扫描到。

Sources: [testFiles.ts](test/unit/electron/testFiles.ts#L20-L26)

Node 运行器会额外排除 browser/electron 分层的编译产物（`**/{browser,electron-browser,electron-main,electron-utility}/**/*.test.js`）以及依赖 Electron 原生模块的个别用例，实现"同一份源码按分层选择运行环境"的语义。

Sources: [index.ts](test/unit/node/index.ts#L105-L116)

一个常被忽略的组织细节：Node 运行器在加载完所有测试文件后，会向 mocha 追加两个**运行器自建的元套件**——`Loader`（断言加载过程没有报错）与 `Errors`（断言整个运行期间没有未预期的异常）。它们被 `detachFromTestFiles` 摘除了文件归属，因此不属于任何测试文件，却会计入最终结果。这意味着即使你的用例全绿，加载期或运行期的杂散错误仍会让整体失败。

Sources: [index.ts](test/unit/node/index.ts#L288-L305)

三个运行器的关键差异如下表：

| 运行器 | 启动命令 | 环境 | 默认超时 | 备注 |
|--------|---------|------|---------|------|
| Electron | `scripts\test.bat`（Windows） | Electron 渲染器 | 本地 5s / CI 30s | `--dev` 可开 DevTools 调试 |
| 浏览器 | `pnpm run test-browser --browser chromium` | Playwright 管理的浏览器 | 同上 | 覆盖 common/browser 分层，参与持续构建 |
| Node.js | `pnpm run test-node --run <file>` | 原生 Node | 本地 5s / CI 30s | 排除 browser/electron 分层产物 |

Sources: [README.md](test/unit/README.md#L3-L16)、[index.ts](test/unit/node/index.ts#L228-L232)

Windows 下 `scripts\test.bat` 的实质是定位 `.build\electron` 中的 Code.exe（必要时先经 `pnpm run electron` 下载），然后以它执行 `.\test\unit\electron\index.js` 并透传所有参数。

Sources: [test.bat](scripts/test.bat#L21-L23)

## Mocha 用例组织规范：tdd UI 与套件纪律

仓库通过 `test/.mocharc.json` 声明全局默认：`"ui": "tdd"`、`timeout: 10000`；而三个自研运行器在构造 `new Mocha({...})` 时硬编码 `ui: 'tdd'`，`pnpm run test-node` 脚本同样显式传入 `--ui=tdd`。**tdd UI 提供的全局注册函数是 `suite` 与 `test`**，而非 BDD 风格的 `describe`/`it`——新写用例应统一使用前者。

Sources: [.mocharc.json](test/.mocharc.json#L1-L6)、[index.ts](test/unit/node/index.ts#L228-L232)、[package.json](package.json#L24)

围绕套件结构，仓库维护了三条自定义 ESLint 规则，各自封堵一种 mocha 的"静默陷阱"：

| 规则 | 约束 | 为什么 |
|------|------|--------|
| `local/code-no-test-async-suite` | 禁止 `suite(...)` 的工厂函数为 async | mocha 同步注册套件，async 工厂会让注册时机失控 |
| `local/code-no-nested-test` | 禁止在 test 函数体内再声明 test/suite | mocha 会静默丢弃过晚注册的用例，通常源于错位的右花括号 |
| `local/code-no-test-only` | 禁止 `test.only` / `suite.only` | only 是开发期调试工具，禁止入库 |

Sources: [code-no-test-async-suite.ts](.eslint-plugin-local/code-no-test-async-suite.ts#L20-L33)、[code-no-nested-test.ts](.eslint-plugin-local/code-no-nested-test.ts#L9-L15)、[code-no-test-only.ts](.eslint-plugin-local/code-no-test-only.ts#L11-L20)

一个规范的套件文件（以 `strings.test.ts` 为例）呈现如下形态：顶部从相对路径导入被测模块与泄漏防护工具，单一顶层 `suite` 收拢全部用例，且**在 suite 体末尾调用 `ensureNoDisposablesAreLeakedInTestSuite()`**。同时 mocha 也允许根级裸 `test(...)`（不属于任何套件），文件末尾的 `htmlAttributeEncodeValue` 用例即是一例——但根级用例无法挂接套件级泄漏防护。

```typescript
import assert from 'assert';
import * as strings from '../../common/strings.js';
import { ensureNoDisposablesAreLeakedInTestSuite } from './utils.js';

suite('Strings', () => {
    test('equalsIgnoreCase', () => { /* ... */ });
    // ... 更多用例 ...
    ensureNoDisposablesAreLeakedInTestSuite();  // suite 体末尾
});

test('htmlAttributeEncodeValue', () => { /* ... */ });  // 根级用例
```

Sources: [strings.test.ts](src/vs/base/test/common/strings.test.ts#L5-L9)、[strings.test.ts](src/vs/base/test/common/strings.test.ts#L802-L819)

## Disposable 泄漏防护：机制解剖

VS Code 的 UI 与服务代码大量依赖 `IDisposable`（事件监听器、文件观察者、注册返回值等），测试中遗漏 `dispose()` 意味着真实的产品级内存泄漏隐患。防护机制的核心是一个**套件级哨兵函数**：`ensureNoDisposablesAreLeakedInTestSuite()`。它在 `setup` 中创建一个 `DisposableStore` 与一个 `DisposableTracker` 并将后者设为全局追踪器；在 `teardown` 中先释放 store、撤销追踪器，然后**只要当前测试不是失败状态**，就调用 `tracker.computeLeakingDisposables()` 复核——发现泄漏则打印详细报告并抛出 `There are N undisposed disposables!` 错误。函数返回值是 store 的轻量代理（只暴露 `add` 方法），供用例主动登记需要清理的 disposable。

```mermaid
sequenceDiagram
    participant Suite as suite() 注册
    participant Setup as setup 钩子
    participant Test as test 函数体
    participant Tear as teardown 钩子
    participant Tracker as DisposableTracker
    Suite->>Setup: ensureNoDisposablesAreLeakedInTestSuite()
    Setup->>Setup: store = new DisposableStore()
    Setup->>Tracker: setDisposableTracker(new DisposableTracker())
    Test->>Tracker: 创建 disposable 时 trackDisposable(d)（记录栈）
    Test->>Setup: store.add(o)（建立父子关系）
    Test->>Test: dispose() 时 markAsDisposed(d)（移出追踪表）
    Tear->>Setup: store.dispose()（释放登记项）
    Tear->>Tracker: setDisposableTracker(null)
    Tear->>Tracker: computeLeakingDisposables()（测试通过时才复核）
    Tracker-->>Tear: 有泄漏 → console.error(details) + throw Error
```

Sources: [utils.ts](src/vs/base/test/common/utils.ts#L44-L81)

底层追踪由 `src/vs/base/common/lifecycle.ts` 中的 `DisposableTracker` 实现：它在 `Map` 中维护所有存活 disposable 的 `DisposableInfo`（含创建时捕获的 `Error` 栈、父指针、单例标记与自增序号）。`Disposable` 基类与 `DisposableStore` 的构造、销毁路径会调用 `trackDisposable` / `markAsDisposed` / `setParentOfDisposable` 等全局钩子，钩子在无追踪器时是零开销直通。

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L86-L118)、[lifecycle.ts](src/vs/base/common/lifecycle.ts#L271-L282)

泄漏报告的生成算法有两步关键过滤：先筛出"有创建栈且根祖先非单例"的存活对象；再**剔除那些父级本身也在泄漏集合中的子对象**（只报告泄漏链的根，避免噪音；若出现环则直接抛出 cyclic 错误）。报告最多详述 10 条泄漏，并做了共享栈分析——每条栈帧会标注"与多少条其他泄漏共享此帧"，帮助定位是哪一段公共代码路径在制造泄漏。

Sources: [lifecycle.ts](src/vs/base/common/lifecycle.ts#L131-L163)、[lifecycle.ts](src/vs/base/common/lifecycle.ts#L170-L225)

防护体系对外的完整 API 如下：

| API | 作用域 | 典型用法 |
|-----|--------|---------|
| `ensureNoDisposablesAreLeakedInTestSuite()` | 整个 suite（setup/teardown 钩子） | suite 体首或末尾调用，返回 `store.add` 代理 |
| `throwIfDisposablesAreLeaked(body)` | 传入的同步代码块 | 精确校验某段逻辑，`logToConsole` 可关 |
| `throwIfDisposablesAreLeakedAsync(body)` | 传入的异步代码块 | 校验含 await 的流程 |
| `markAsSingleton(d)` | 单个 disposable | 豁免惰性创建、允许存活到测试之外的单例（其子 disposable 随之豁免） |

Sources: [utils.ts](src/vs/base/test/common/utils.ts#L83-L107)、[lifecycle.ts](src/vs/base/common/lifecycle.ts#L293-L299)

## 实战模式：store.add、作用域校验与单例豁免

**模式一：套件级 store 捕获**——最常见形态。在 suite 顶部用 `const store = ensureNoDisposablesAreLeakedInTestSuite()` 捕获返回的代理，之后所有测试体内产生的临时 disposable（事件订阅、`CancellationTokenSource`、调度器等）都经 `store.add()` 登记，teardown 时由哨兵统一释放。`store.add` 返回原对象，可内联书写；若把对象加进一个已释放的 store，`DisposableStore` 会打印带栈的警告（该对象将泄漏）。

Sources: [async.test.ts](src/vs/base/test/common/async.test.ts#L20-L38)、[lifecycle.ts](src/vs/base/common/lifecycle.ts#L467-L485)

**模式二：套件级但不用 store**——当 suite 内不产生需要主动登记的 disposable 时，直接在末尾裸调用 `ensureNoDisposablesAreLeakedInTestSuite()`，仅启用被动侦测（`event.test.ts` 中同时存在 `ds = ensureNoDisposablesAreLeakedInTestSuite()` 与裸调用两种形态，甚至可以在文件内定义以泄漏防护命名的 suite 来承载专项用例）。

Sources: [event.test.ts](src/vs/base/test/common/event.test.ts#L1043-L1080)

**模式三：作用域级校验**——`throwIfDisposablesAreLeaked` 适合校验一个具体函数的清理契约。仓库用它编写了防护机制自身的元测试：订阅事件后不释放会抛错、释放后不抛错、`markAsSingleton` 标记的对象与整棵单例树被豁免。

```typescript
test('throws if an event subscription is not cleaned up', () => {
    const eventEmitter = new Emitter();
    assertThrows(() => {
        throwIfDisposablesAreLeaked(() => {
            eventEmitter.event(() => { /* noop */ });   // 未 dispose → 泄漏
        }, false);
    }, e => e.message.indexOf('undisposed disposables') !== -1);
});
```

Sources: [lifecycle.test.ts](src/vs/base/test/common/lifecycle.test.ts#L512-L558)

**模式四：嵌套 suite 共享防护**——`ensureNoDisposablesAreLeakedInTestSuite()` 可在父子 suite 各自调用，形成分层防护；内层 suite 捕获的 `store` 也可直接 `store.add(thenIfNotDisposed(...))` 这类返回 disposable 的工具调用。

Sources: [lifecycle.test.ts](src/vs/base/test/common/lifecycle.test.ts#L561-L593)

改造前后对照——为既有 suite 补上防护通常只需两处改动：

| 改造前 | 改造后 |
|--------|--------|
| `suite('Foo', () => { ... })`（无防护） | suite 体内追加 `ensureNoDisposablesAreLeakedInTestSuite();` |
| `const sub = event(...)` 直接悬挂 | `const sub = store.add(event(...))` 登记后统一释放 |
| 依赖测试失败时不校验泄漏 | teardown 仅在测试通过时复核泄漏（失败测试免于二次报错干扰） |

## 强制保障：ESLint 自动化护栏

泄漏防护不依赖开发者自觉。`local/code-ensure-no-disposables-leak-in-test` 规则作用于所有 `src/vs/**/*.test.ts` 文件，扫描每个 `suite(...)` 调用语句的源码文本，若未包含 `ensureNoDisposablesAreLeakedInTestSuite(` 则告警，并附带**自动修复**：在 `suite(` 行之后插入一行调用。规则支持 `exclude` 名单，且注释明确要求名单只减不增——文件一旦适配了泄漏检测就应从名单移除。当前全仓库仅一个文件在豁免名单上。

Sources: [code-ensure-no-disposables-leak-in-test.ts](.eslint-plugin-local/code-ensure-no-disposables-leak-in-test.ts#L25-L44)、[eslint.config.js](eslint.config.js#L877-L903)

该规则与 `code-run-with-faked-timers-whole-test`（要求整个测试使用假计时器）、`code-no-timeout-polling-loop`（禁止超时轮询循环，同样带只减不增的 exclude 名单）共同构成 eslint.config.js 中"vscode 测试专用规则"区块，属于 [代码质量守护](20-dai-ma-zhi-liang-shou-hu-zi-ding-yi-eslint-gui-ze-yu-fen-ceng-yi-lai-jian-cha-qi) 所述自定义规则体系在测试域的延伸。

Sources: [eslint.config.js](eslint.config.js#L877-L903)

## 运行、过滤与调试命令速查

三个运行器共享一套过滤与并行参数，日常开发最高频的是定向运行与失败重跑：

| 参数 | 作用 | 示例 |
|------|------|------|
| `--run <file>` | 运行单个文件 | `pnpm run test-node --run src/vs/base/test/common/async.test.ts` |
| `--grep <pattern>` | 按完整标题过滤用例 | `./scripts/test.sh --grep strings` |
| `--glob` / `--runGlob` | 按 glob 选文件 | `./scripts/test.bat --glob **/extHost*.test.js` |
| `--runList <file>` | 只运行清单所列文件（配合 ripple 受影响测试分析） | `./scripts/test.bat --runList=.build/affected-tests.txt` |
| `--workers <n>` | 多进程并行（每 CPU 与每 2GB 内存一个 worker） | `--workers 4` |
| `--rerun-failed-files <count>` | 在全新进程/窗口中重跑失败用例 | `--rerun-failed-files 2` |
| `--timeout <ms>` | 覆盖默认超时（套件级显式超时优先） | `--timeout 10000` |
| `--coverage` | 生成覆盖率到 `.build` 下的 coverage 目录 | `scripts\test --coverage` |

Sources: [README.md](test/unit/README.md#L3-L52)

`--runList` 的完整工作流值得掌握：先用 `git stash create` 固化当前改动，再以 `build/ripple/target/release/ripple affected` 基于 merge-base 计算受影响的测试文件清单，最后把清单喂给任意一个运行器——三份运行器对同一清单语义一致，这是 [测试体系全景](23-ce-shi-ti-xi-quan-jing-dan-yuan-ji-cheng-mou-yan-yu-fa-bu-jian-quan-xing-ce-shi) 中"只跑改动可能影响的面"策略的落地点。

Sources: [README.md](test/unit/README.md#L53-L64)

## 小结与下一步

编写符合仓库规范的单元测试可归结为四步：以 `.test.ts` 命名并放入对应分层的 `test/` 目录；用 `suite`/`test`（tdd UI）组织用例，遵守无 async 套件、无嵌套测试、无 only 的纪律；suite 内接入 `ensureNoDisposablesAreLeakedInTestSuite()`，用 `store.add` 登记、必要时 `markAsSingleton` 豁免；最后借助 `--run`/`--grep`/`--runList` 定向验证。泄漏防护的深层原理（Disposable 生命周期与事件模型）可在 [base 层：基础工具库、Disposable 生命周期与事件模型](9-base-ceng-ji-chu-gong-ju-ku-disposable-sheng-ming-zhou-qi-yu-shi-jian-mo-xing) 中进一步展开；若你的用例需要真实扩展宿主环境，请转向 [提案 API 开发实战：从提案文件声明到实现与 API 测试](17-ti-an-api-kai-fa-shi-zhan-cong-ti-an-wen-jian-sheng-ming-dao-shi-xian-yu-api-ce-shi)；UI 层面的自动化验证则属于 [UI 自动化测试：Playwright 冒烟测试与组件夹具](25-ui-zi-dong-hua-ce-shi-playwright-mou-yan-ce-shi-yu-zu-jian-jia-ju) 的范畴。