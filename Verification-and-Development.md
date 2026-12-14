# 验证与开发：证据分层、脚本与贡献

本页说明仓库如何验证自己：npm 脚本各做什么、29 个测试文件覆盖哪些类别、文档记录的测试数字属于哪个版本、**集成测试中的模型是本地模拟适配器**这一关键事实、VERIFICATION 的限制、CI 状态该怎样引用，以及如何贡献。下面所有命令与数字均来自仓库文档／源码，**本 Wiki 没有实际执行测试、安装或 CI**。

**本页目录**

- [先分清证据层次](#先分清证据层次)
- [环境与依赖](#环境与依赖)
- [npm scripts 一览](#npm-scripts-一览)
- [29 个测试文件按类别看](#29-个测试文件按类别看)
- [文档记录的测试数字：分版本，不混用](#文档记录的测试数字分版本不混用)
- [关键事实：集成用真实 Host + 模拟推理](#关键事实集成用真实-host--模拟推理)
- [真实渲染、模拟故障与行为验收](#真实渲染模拟故障与行为验收)
- [VERIFICATION.md 说的限制](#verificationmd-说的限制)
- [CI 状态说明](#ci-状态说明)
- [可复现入口](#可复现入口)
- [贡献方式](#贡献方式)

## 先分清证据层次

仓库反复强调不把不同层次的通过混成一个“已验收”：

| 层次 | 证据内容 | 能说明什么 | 不能说明什么 |
|---|---|---|---|
| 静态／清单检查 | 文档双语与链接、`package.json` 元数据、精确 DSH 门禁、组合 ID 与模块解析、locale/icon 导出、包白名单 | 清单与接线自洽 | 真实运行质量或外部服务已可用 |
| 单元／策略／契约测试 | 选档、保留、取消生命周期、本地操作正常／边界／拒绝路径、评分器与打包逻辑 | 受控输入下实现符合契约 | 真实模型效果、领域专业认证、任意环境验收 |
| 真实 DSH 服务集成 | 隔离 Host 中激活完整预设、工具与技能加载、持久化与独立进程恢复；**模型是模拟适配器** | 真实 Host 服务上的接线、生命周期与恢复机制 | 真实供应商推理质量、付费模型表现 |
| 真实渲染测试 | 真实 resvg + FFmpeg 的编码、探测、全解码、证明图与失败清理 | 已配置工具链下的代码视觉链路 | 所有平台、美术／排版质量、三维能力 |
| 真实模型行为评测／领域任务 | 另行记录的模型调用、受控驱动或指导式任务与人工复核 | 特定范围内观察到的表现与局限 | 不能与单测混算，也不能自动推导整体提升 |

## 环境与依赖

```sh
npm ci --ignore-scripts
npm run verify
```

- Node.js 受支持下限 `>=24.9.0`；`package.json` 的 `devDependencies` 固定 `@deepseek-ai/dsh@0.3.0-rc.1` 与 `yaml@2.8.2`；开发 Harness 只用于测试，不打进插件。
- 测试从项目依赖发现运行时；也可以设置 `DSH_TEST_BASE` 指向已有安装的 `package.json`。`scripts/test-runtime.mjs` 会验证该文件存在并用它解析 DSH 运行时；没有固定作者机器路径。
- 集成与测试使用隔离的临时环境、独立的 `DSH_HOME`／`DSH_AGENTS_HOME`／`DSH_BUNDLED_SKILL_DIR` 等，不读取真实用户凭据、不重启用户引擎、不改用户 profile、不创建付费供应商调用。CI 不放付费 API key。
- `npm ci --ignore-scripts` 避免依赖安装生命周期脚本；仓库没有要求用户侧构建运行时。

## npm scripts 一览

以下来自 [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)：

| 脚本 | 实际命令骨架 | 用途 |
|---|---|---|
| `npm test` | `node --test` 后接 **29 个测试文件** | 运行仓库策略、契约、媒体、评测工具与证据构建的 Node 测试 |
| `npm run test:host` | `node integration.mjs` | 在真实 DSH Host 中运行完整预设集成，推理用本地模拟适配器 |
| `npm run check` | `node scripts/check-docs.mjs && node scripts/verify-package.mjs && node scripts/check-claims.mjs && node capabilities/build-test-evidence.mjs --check` | 文档检查、包与模块/门禁校验、当前态文档数字与实测比对、测试证据记录校验 |
| `npm run pack:check` | `node scripts/verify-package.mjs --pack` | 运行 `npm pack`，检查白名单，解包 TGZ 并重复消费、CLI、技能发现与同名诱饵负例 |
| `npm run verify` | `npm run check && npm test && npm run test:host && npm run pack:check` | 仓库的完整验证入口 |

几个值得知道的细节：

- **`npm run check` 不只是静态检查**：`check-claims.mjs` 会实际运行测试以读取通过数，再比对 `README.md`、`README.en.md`、`docs/verification.md`、`docs/release-notes.md`、`docs/enhancement-evidence.md`、`docs/domain-capabilities.md` 中的当前态数字声明；历史段落须由 `historical v1.7.0` 标记分隔，不参与当前态比对。基线计数时它会移除 `NODE_TEST_CONTEXT`、`OMNI_MEDIA_TOOL_ENV`、`OMNI_MEDIA_TEST_FONT` 等环境因素。
- `verify-package.mjs` 会检查 `engines.dsh` 是字符串、精确等于冻结清单、测试所用官方 DSH 版本被接受、邻近未测版本被拒绝；它还会加载 `cordis.patch.yml`、遍历组合行做重复 ID 与 Config 校验、解析本包导出的主入口／adaptive／pool 及 locale/icon、校验 grilling 上游 blob 与机器路径泄漏。
- `verify-package.mjs --pack` 通过 `npm pack` 生成 TGZ 并解包；在解包内容上运行文档检查、12 项能力 CLI 探针、真实 Host 集成和技能检查；还会分别移除解包副本中的 `grilling` 或 `omni-method` 并放入外部同名诱饵，确认缺失包内技能不能靠外部同名文件补救。
- `check-claims.mjs` 的自动数字比对有明确边界：它只检查匹配特定措辞的仓库测试数与能力契约数；其他数字或分散在历史页面中的说法仍需人工保持准确。旧文档残留的过时数字仍可能存在，见下一节。

## 29 个测试文件按类别看

`npm test` 实际列出 29 个文件，按职责可分为：

| 类别 | 数量 | 文件与覆盖要点 |
|---|---:|---|
| 核心策略 | 2 | `quality.test.js`（推理选档、未知能力、用户手选、取消／超时、恢复保护）、`adaptive.test.js`（容量计算、档位阈值、缓存 TTL／上限、模型切换、空闲保护、广播清理等） |
| 方法与技能接线 | 1 | `omni-method.test.mjs`（随包技能发现、正文完整性、执行方法相关断言） |
| 能力契约 | 13 | `capabilities/operations.test.mjs`、`runner.test.mjs`、`catalog.test.mjs`、`game-idle.test.mjs`、`engineering-impact.test.mjs`、`documents-audit.test.mjs`、`engineering-delivery.test.mjs`、`game-build-check.test.mjs`、`style-draft.test.mjs`、`research-quotes.test.mjs`、`fiction-threads.test.mjs`、`catalog-native.test.mjs`、`build-test-evidence.test.mjs` |
| 代码视觉 | 2 | `media/render.test.mjs`（真实编码／解码／中文／素材／音频／失败清理等）、`media/safety.test.mjs`（schema、路径、字体、SVG 白名单、资源上限、碰撞、日志边界、超时取消等） |
| 评测、研究与工具宿主 | 11 | `scripts/benchmark/grader.test.mjs`、`summarize.test.mjs`、`accept-domains.test.mjs`、`primary-journal.test.mjs`、`contract-report.test.mjs`、`contract-suite.test.mjs`、`replay-receipts.test.mjs`；`scripts/research/classify.test.mjs`、`parsers.test.mjs`；`tools/benchmark-host/index.test.mjs`、`tools/contract-benchmark-host/index.test.mjs` |

**能力契约与 `doctor --test` 的 11 个文件不是同一张清单**：[capabilities/runtime-files.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/runtime-files.mjs) 的 `CONTRACT_TEST_FILES` 只含 `operations`、`runner`、`catalog`、`game-idle`、`engineering-impact`、`documents-audit`、`engineering-delivery`、`game-build-check`、`style-draft`、`research-quotes`、`fiction-threads` 共 11 个；`catalog-native.test.mjs` 与 `build-test-evidence.test.mjs` 也在 `npm test` 中，但不在 `doctor --test` 的固定执行清单里。源码版 `doctor --test` 运行这 11 个契约测试文件并记录真实命令、退出码、有界日志和运行时哈希；安装包不包含测试文件，安装态会返回 `unsupported`。

**契约测试的例子**（据 [docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md)、[capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md) 与测试文件名）：本地操作的正常／边界／拒绝路径、CLI 真实文件读写与不覆盖、父目录软链接拒绝、ENOSPC 与异常 link 的**明确模拟**回归、随包目录校验、标准 Markdown 核验的独立矩阵与故障模拟。模拟故障不是实盘磁盘故障或所有文件系统认证。

## 文档记录的测试数字：分版本，不混用

仓库文档没有在 `v1.8.1` 的 CHANGELOG 中给出重新测试的数字；`v1.8.1` 变更只涉及兼容门禁、开发依赖与 lock。以下是文档明确记录的口径：

| 版本 | 仓库测试 | 能力契约测试 | 真实渲染／媒体测试 | 来源与备注 |
|---|---|---|---|---|
| **`v1.8.0`**（功能基线，当前 `v1.8.1` 沿用） | 默认环境 **614 项通过**，共 **624 项**；其中 10 项媒体测试依赖显式配置。配置渲染依赖与字体后 **624 项全过** | **287 项**本地契约测试（包含在仓库测试内） | 配置真实 resvg + FFmpeg + 字体后 **23 项**媒体测试全过、0 跳过（Linux arm64）；默认环境下相关 10 项未计入通过 | [README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md)、[docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md)、[docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md) 顶部 |
| `v1.7.0`（历史） | 263 项仓库测试通过 | 64 项领域能力契约测试 | 23 项真实渲染测试通过（真实 resvg + FFmpeg，0 跳过） | [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)、[docs/enhancement-evidence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/enhancement-evidence.md) 历史段；注：1.7.0-rc.1 记录曾写 22 项，转正时更正为实测 23 项 |
| `v1.7.0-rc.1`（实验预发布，历史） | 263 项仓库测试 | 64 项能力契约测试 | 文档一度写 22 项，后更正为 23 项；预发布资料保留历史口径 | 见 CHANGELOG 中 1.7.0 与 1.7.0-rc.1 条目；不应与 `v1.8.0` 的 614／287 混用 |
| `v1.8.1`（当前包版本） | CHANGELOG 未公布新重跑数字 | 未公布新重跑数字 | 功能与媒体实现未改；没有新渲染声明 | [CHANGELOG.md — 1.8.1](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)；开发依赖与 lock 同步到 DSH `0.3.0-rc.1` |

**文档中的已知过时处**：[VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) 仍写“当前仓库测试 263 项、领域能力契约 64 项、真实渲染 23 项”及三版 DSH 完整集成；但 [docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md) 顶部已标注这些是 `v1.7` 历史记录，`v1.8.0` 新口径是 614／624／287。根目录 [verification-report.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/verification-report.json) 也仍写版本 `1.3.1` 与旧基线；[capabilities/test-evidence.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/test-evidence.json) 由 `--write` 生成时记录的是 `1.8.0` 与 Node `v24.22.1`。本 Wiki 将这些视为历史产物，不把它们当作 `v1.8.1` 的新实测结果；实际测试数仍应以你检出后运行 `npm run verify` 的输出为准。

## 关键事实：集成用真实 Host + 模拟推理

[integration.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/integration.mjs) 顶部注释写明：**Real DSH kernel, full preset composition and JSONL persistence. Inference is deliberately a local mock adapter: this test never reads active credentials.**

具体含义：

- 它通过固定版本的 `@deepseek-ai/dsh` 运行时，在隔离临时目录中启动真实 DSH 服务、加载真实 `cordis.patch.yml` 与真实官方预设基座；注册本地确定性 `FixtureAdapter`（模型 provider 名为 `omni-fixture`），**不调用真实付费供应商**。
- 它分两个独立子进程执行 `create` 与 `resume`：检查完整预设激活、工具调用与真实事件回路、压力裁剪、切换到较小声明的模型、手动压缩事务、JSONL 会话校验、正常退出与恢复；记录两个 PID 不同、恢复后事件数增加、手动推理选择被保留等。
- 它从被测包解析并逐字比对 `grilling` 与 `omni-method` 的路径和完整正文，确认 `specialistSkills` 长度为 **11**（10 个领域技能 + `omni-code-media`）且都来自包内技能根；还断言能力索引与两个 CLI 运行器随包可解析。
- 报告层标记为 `real-dsh-full-preset-mock-inference`，并写入 `realProvider: "NOT TESTED: no isolated credential/route supplied"`。文档反复强调：**集成通过证明受控条件下执行／生命周期行为与接线，不证明真实供应商效果、长期稳定性或所有平台／第三方组合。**
- `npm run verify` 中的 `pack:check` 会把同一 `integration.mjs` 指向解包后的实际安装内容再跑，并对两个技能做缺失 + 外部同名诱饵负例。同名外部诱饵放在项目根 `.dsh`／`.agents`、隔离 home 等位置，断言缺失包内技能时集成必须失败，防止“外部同名技能冒充包内技能”。

## 真实渲染、模拟故障与行为验收

### 媒体测试怎么才算真实通过

`media/render.test.mjs` 与 `media/safety.test.mjs` 使用真实 resvg + FFmpeg；缺显式工具环境、编码器或授权字体时，测试会明确 `BLOCKED`／跳过，不用 mock 冒充渲染。文档给出的真实运行环境变量包括 `OMNI_MEDIA_TOOL_ENV`、`OMNI_MEDIA_TEST_FONT`（以及可配置的 FFmpeg／ffprobe 相关变量）；准备方式见 [media/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/media/README.md)。`v1.8.0` 文档记录：在 Linux arm64、resvg 2.6.2 + FFmpeg 6.1.1 下 23 项媒体测试通过，包括中文 SVG/PNG/GIF/MP4、GIF/MP4 编码与完整解码、超时／取消清理、输出碰撞、不安全 SVG 拒绝、缺依赖阻塞、音频时长与失败清理等；**其他平台与三维渲染未验证**。技术验证不是自动美术／排版验收，实际视觉质量需查看 `proof/` 图片。

### 哪些是 mock／模拟／静态

- Host 集成推理：**本地模拟适配器**。
- `capabilities/runner.test.mjs` 的 ENOSPC 与异常 link：明确模拟的错误回归，不是实盘磁盘故障。
- 文档核验中的部分传输故障（阶段 B 记录 7 个 transport mock）：明确分离，不声称真实 OOM／超时故障已诱发。
- 来源研究 `research/`：静态审阅，被研究对象**未安装、未 import、未运行**。100 套配置来自 63 个项目；详见 [预设与模式](Presets-and-Modes)。
- CLI 契约验收（如 23 个工程案例／23 个领域工程案例）是本地契约，不是完整专业认证、不是原生 Agent 行为评分。

### 行为验收仍有哪些未通过／未证

- [docs/domain-run-results.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/domain-run-results.md) 记录：模型侧 12 项指导式合成领域任务全部尝试，但存在首轮中断／失败、评分草案缺陷、恢复与交付问题；**不公布总通过率**。后续三个无能力提示的原生探针有产物复核与自主方法选择证据，但工程首轮被取消、恢复后出现用量错误；这些不能当作三次正常首轮通过或整体能力验收。原 40 题未改题的防护前后对照仍有 4 个关键退步信号（1.7.0 CHANGELOG 记旧版 38 通过、新版 34 通过，`research-02`、`review-02`、`recover-03`、`recover-04` 由通过转不通过），不宣称专业提升或整体无退步。
- [docs/benchmark-results.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/benchmark-results.md) 的结论仍是“未通过改善验收／尚未证明至少三类任务改善”；它撤回了此前混合队列与实验臂的 `69/74` 对 `71/74`，保留可复现的探索性账目，并说明模型真实调用但驱动是受控工具循环、不是原生 Agent 执行器；判据在观察结果后有过修订，因此只能诊断，不能当确认性因果提升。
- [docs/enhancement-evidence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/enhancement-evidence.md) 记录 `quality.js`、`adaptive.js`、`pool.js` 与 grilling 原文自 v1.5.0 起字节未变（给出 SHA-256）；“关键无退步”只覆盖工程测试范围，**未确认真实模型行为层面的无退步**。
- `v1.8.0` 是常规发行，新增了精确游戏算术、声明图影响、Markdown 核验等本地切片证据与 20 个本地操作；但这不把上述行为门槛改写成“已证明专业提升”或“模型能力提升”。`v1.8.1` 是兼容门禁更新，更不带来新行为收益。

## VERIFICATION.md 说的限制

[VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) 是仓库根目录的验证入口，中文段写：

- 公开验证记录见 [docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md)，哪些增强已执行、哪些未证明见 [docs/enhancement-evidence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/enhancement-evidence.md)；不发布原始 Session、进程 ID 或作者机器路径。
- 运行 `npm ci --ignore-scripts` 和 `npm run verify` 可复现检查；集成使用真实 Harness 服务与本地确定性模拟推理，**不调用付费供应商**。
- 数字由 `scripts/check-claims.mjs` 与实际测试结果比对（注意其适用范围与文档过时处见上）；真实渲染测试需显式设置工具环境与 FFmpeg，否则明确标记 BLOCKED，不假装通过。
- 文档记录的 DSH `0.2.2-rc.1`、`rc.2`、`rc.3` 隔离安装后跑过完整原生集成，是本地受控测试，不是桌面实机验收（这一句是 `v1.7` 旧口径；`v1.8.0` 的兼容文档已写五版有集成记录，`v1.8.1` 加入的 `0.3.0-rc.1` 仅加载层核验，见 [兼容与升级](Compatibility-and-Upgrades)）。

结合 docs/compatibility.md 与 docs/verification.md，不保证的范围包括：

- 不是桌面应用实机 UI、Windows 打包更新、其他桌面／移动平台或三维渲染的验收；本机实测平台为 Android／Ubuntu，CI 为 GitHub Ubuntu + Node 24 矩阵；真实渲染只在 Linux arm64 验证；
- 不证明付费供应商／真实模型质量、长期负载、突然断电、恶意并发符号链接竞争、真实 OOM／磁盘故障或所有第三方插件组合；
- 不是安全沙箱或对所有文件系统语义的认证（本地 CLI 的硬链接 fail closed、无覆盖策略只在其验证范围内）；
- 行为验收中的整体通过、同路由因果提升、旧题无退步均未获确认。

## CI 状态说明

[.github/workflows/ci.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/ci.yml) 的工作流显示：

- 触发：推送到 `main` 分支与 `pull_request`；
- 权限：`contents: read`；
- 矩阵：`ubuntu-latest`，Node `24.9.0` 与 `24`，`fail-fast: false`，超时 20 分钟；
- 步骤：checkout → setup-node（npm cache）→ `npm ci --ignore-scripts --no-audit --no-fund` → `npm run verify`。

**但工作流文件的存在不等于当前提交已通过云端 CI。** README 明确写“CI 状态以 [Actions](https://github.com/lxy0714/dsh-omni-mode/actions) 实际结果为准；本地通过不冒充云端已通过。”仓库文档提到过若干历史提交在双 Node 矩阵通过的记录，那是历史记录，不是对当前 HEAD 的证明；请自己查看 Actions 实际运行结果。发布流程另见 [.github/workflows/release.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/release.yml) 与 [安装](Installation)。

## 可复现入口

以下是仓库文档列出的复现命令；安装依赖与运行需要相应环境，**本节只是记录，不代表已经运行**：

```sh
npm ci --ignore-scripts
npm run verify                           # 文档、清单/门禁、状态数字、测试、Host 集成、打包消费
npm test                                # 仅 29 个 Node 测试文件
npm run test:host                       # 仅 integration.mjs
npm run pack:check                      # 仅打包与解包消费检查
node capabilities/runner.mjs doctor       # 源码/安装态本地 CLI 状态
node capabilities/runner.mjs doctor --test  # 仅在源码仓库有测试文件，运行契约测试
node scripts/benchmark/accept-domains.mjs   # 领域工程 CLI 契约验收（本地，不是模型评分）
```

- `accept-domains.mjs` 的本地验收为 23 个工程案例契约（文档记录）；它 `realModel:false`、非未见盲测，场景任务不在其中执行。阶段 C 的三个本地实例见 [docs/stage-c-results.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/stage-c-results.md)。
- `doctor --test` 的报告只说明本地契约测试证据；`testsExecuted/localContractTests` 与 `operationInvoked/hostMounted/realServiceAccepted` 是分开的，后者无独立证据保持 `not-checked`。
- 真实媒体测试需要先准备显式的 `OMNI_MEDIA_TOOL_ENV`、授权字体、FFmpeg/ffprobe 等；缺依赖是阻塞而不是 mock 通过。

## 贡献方式

依据 [CONTRIBUTING.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CONTRIBUTING.md)：

1. **Fork 仓库，建立聚焦单一问题的分支并提交 Pull Request**。说明目标、改动前后行为、测试结果与兼容性影响，避免无关的运行时代码改动。
2. 先跑 `npm ci --ignore-scripts` 与 `npm run verify`；固定版本 Harness 仅用于开发测试，不打进插件。也可用 `DSH_TEST_BASE` 指向已有安装的 `package.json`。
3. **新增宿主版本必须先验证**，不能直接放宽 `engines.dsh`；兼容门禁是精确冻结清单，不只是让 semver 范围“碰巧接受”。
4. 使用公开 API，保持服务提供者与消费者隔离，处理取消和卸载清理；不要重写活动 profile、拦截凭据、伪造授权、添加任意 Session 事件类型，或为一个会话修改整个预设共享配置。
5. 测试要区分真实服务与模拟推理；不要从静态检查推导真实模型提升或跨平台兼容。修改 `exports`、`files`、名称或相对路径后，要检查解包后的发行包能否被实际加载和使用（`npm run pack:check` 或完整 verify）。
6. 修改行为或测试数字后同步更新文档、测试证据与 CHANGELOG；不要只改 README 使 `check-claims` 通过，却不改实际测试／实现。
7. **不要提交** `.verification/`、`node_modules/`、本机配置、凭据、真实对话或生成的压缩包；保留 MIT 与上游声明。CI 不应放付费 API key；只有工作流实际运行后其结果才构成证据。
8. 不要把研究目录中的第三方配置、脚本或未审阅代码直接安装、导入或运行；来源研究必须保持静态与可追溯。

**仓库出处**

- [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json) — scripts 与 devDependencies
- [integration.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/integration.mjs) — 集成结构与模拟推理
- [scripts/check-claims.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/check-claims.mjs) / [scripts/verify-package.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/verify-package.mjs) — 声明检查与包验证
- [capabilities/runtime-files.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/runtime-files.mjs) — 契约测试与运行时文件清单
- [VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) / [docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md) — 验证分层与数字口径
- [docs/domain-run-results.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/domain-run-results.md) / [docs/benchmark-results.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/benchmark-results.md) — 行为验收记录
- [.github/workflows/ci.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/ci.yml) — CI 配置
- [CONTRIBUTING.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CONTRIBUTING.md) — 贡献规则

---

继续阅读：[兼容与升级 →](Compatibility-and-Upgrades) · [FAQ →](FAQ)
