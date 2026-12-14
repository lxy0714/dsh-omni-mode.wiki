# 全能模式（Omni mode）Wiki

> 面向 **DeepSeek Harness（DSH）** 的跨项目、质量优先原生 Agent 预设：理解目标 → 按需规划 → 组合工具与代理 → 验证 → 交付。

「全能模式」是一个可安装、可修改、可 fork 的 **DSH 预设 bundle**：包名为 `dsh-omni-mode`，预设 ID 为 `omni`，界面显示名为「全能模式」。它通过人设、工具组合、推理档位初始化、上下文保留策略和随包技能来改善 Agent 的工作方式，**不是新模型，也不是权限绕过工具**。

**本页目录**

- [它是什么、不是什么](#它是什么不是什么)
- [核心能力速览](#核心能力速览)
- [适合谁读](#适合谁读)
- [页面导航](#页面导航)
- [推荐阅读路径](#推荐阅读路径)
- [仓库状态摘要](#仓库状态摘要)
- [读这套文档时请留意](#读这套文档时请留意)

## 它是什么、不是什么

| 它**是** | 它**不是** |
|---|---|
| 一个 DSH 原生 Agent 预设 bundle（`omni`），由 `cordis.patch.yml` 声明 | 新模型、模型权重或供应商路由；不会更换你的 provider/model |
| 一套工作方式：质量优先、证据优先、按需规划、组合可见能力、验证后交付 | 凭空创造工具、账号、外部服务或专业结论的“万能外挂” |
| 工具子集、推理选档、自适应信息保留与内置技能的组合 | 绕过登录、审批、用户停止、计划模式或工具授权的机制 |
| 普通 JavaScript 运行时包，安装后无需用户另行编译 | npm 公共包；目前仅通过 GitHub 与 Release 分发，`private: true` 防止误发布 |

MIT 许可证允许使用、修改、fork 与再分发；再分发时请保留 [LICENSE](https://github.com/lxy0714/dsh-omni-mode/blob/main/LICENSE)、[THIRD_PARTY_NOTICES.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/THIRD_PARTY_NOTICES.md) 中的适用归属，例如 DeepSeek Harness 的配置改编声明与 Matt Pocock 的 grilling 许可。

## 核心能力速览

| 能力 | 一句话说明 | 深入阅读 |
|---|---|---|
| 跨项目执行方法 | 不把自己限制在某个项目或熟悉工具里；先发现当前会话真实可见的文件、终端、搜索、技能、插件、MCP、资料库和子代理能力，再按步骤组合 | [它能做什么](What-It-Does) |
| 质量优先的人设 | 不为节省费用主动降低推理质量或缩水验收；要求证据、区分“写了/装了/跑了/真实验收”，不伪造完成 | [它能做什么](What-It-Does) |
| 推理选档 | 仅在全新 Agent 启动时，根据模型元数据中可识别的人类可读标签，尝试选择最高推理档位；不换模型，不猜未知标签 | [它能做什么](What-It-Does) |
| 自适应信息保留 | 从声明的窗口与输出预留算出可用容量，在 small / medium / large 三个隔离的官方裁剪池中选择；未知或切换中采用保守档位 | [它能做什么](What-It-Does) |
| grilling | 默认启用的设计决策访谈：对需要用户拍板的取舍，按设计树分轮提问并附推荐答案；纯执行任务不进入访谈 | [它能做什么](What-It-Does) |
| omni-method | 复杂任务的按需执行方法：成果契约、能力选择、执行交接、纠错、恢复与交付 | [预设与模式](Presets-and-Modes) |
| 领域方法与本地操作 | 10 个按需加载的 `omni-*` 领域技能；能力目录记录 20 个已验证本地操作、共 32 个条目，另有 `omni-code-media` 代码视觉技能 | [预设与模式](Presets-and-Modes) / [能力与边界](Capabilities-and-Boundaries) |
| 代码视觉 | 用代码绘制二维图片与动画：场景源码 → SVG → resvg → FFmpeg，支持 SVG/PNG/GIF/MP4；**不调用生图/视频生成模型** | [能力与边界](Capabilities-and-Boundaries) |
| 可验证与可定制 | MIT 源码、npm 脚本验证、隔离 Host 集成、解包消费检查；可修改自己的 fork，也可与上游并存 | [自定义](Customization) / [验证与开发](Verification-and-Development) |

## 适合谁读

- **初次安装的用户**：想知道怎么装、装完如何确认生效、是否与旧包冲突。
- **正在评估是否采用的技术负责人／安全审查者**：想分清哪些是预设行为、哪些必须另装插件、哪些仍需账号与宿主配置。
- **实际任务使用者**：想知道它怎样处理复杂任务、什么时候会反问、为什么没有获得某个外部能力。
- **想 fork／改造的开发者**：需要入口文件、配置项、验证命令和并存改名清单。
- **贡献者与维护者**：需要测试层次、模拟适配器边界、CI 现状与发布检查口径。

## 页面导航

| 页面 | 内容说明 |
|---|---|
| [Home](Home) | 本页：项目定位、能力速览、导航与状态摘要 |
| [安装、升级与卸载](Installation) | 固定 tag 的 CLI 安装、Release/TGZ 方式、旧包迁移、升级/回滚/卸载与注意事项 |
| [它能做什么](What-It-Does) | 人设闭环、工具编排、推理选档、自适应保留、grilling、omni-method、领域能力与代码视觉的详细说明 |
| [能力与边界](Capabilities-and-Boundaries) | 预设能影响什么、另装什么、账号/宿主需要什么、32 个目录条目与 20 个本地操作速查、安全注意 |
| [自定义](Customization) | fork/clone 工作流、关键入口文件、配置与隔离组、修改后验证、替换与并存规则 |
| [验证与开发](Verification-and-Development) | npm scripts、29 个测试文件、证据分层、文档记录数字、模拟适配器事实、VERIFICATION 限制、CI 与贡献指南 |
| [预设与模式](Presets-and-Modes) | 一个 `omni` 预设的组成、13 个随包技能、“100 套来源预设”的真实含义与分类、按需加载和选择建议 |
| [架构与内部机制](Architecture-and-Internals) | 深入源码：包结构与 `cordis.patch.yml`、加载/激活链路、推理选档、自适应保留与官方压缩的关系、隔离组与改代码不变量（偏机制；操作指南见自定义） |
| [领域技能与随包技能参考](Domain-Skills-Reference) | 13 个随包技能的逐项手册：定位、触发条件、核心工作流、交付物、依赖边界与源码链接，附按任务选技能场景索引 |
| [基准、实验与证据口径](Benchmarks-and-Evidence) | 40/52 题受控对照、阶段 A/B/C、12 项领域任务、原生探针与防护前后回归；逐项说明做法、数字、局限及“可引用／不可引用”证据等级 |
| [兼容与升级](Compatibility-and-Upgrades) | 精确 DSH 版本矩阵、`0.3.0-rc.1` 的验证程度、版本里程碑、升级/回滚步骤与兼容性陷阱 |
| [FAQ](FAQ) | 常见问题：是不是新模型、是否绕过权限、为什么测试没跑、怎么反馈问题等 |
| [故障排查指南](Troubleshooting) | 面向使用中的“症状→原因→检查→处理”：版本门禁、旧包冲突、看不到预设、旧会话修订、技能触发、保留/压缩、验证失败、媒体阻塞、CLI 权限与 Issues 反馈清单 |

四个深度页面各有侧重：[架构与内部机制](Architecture-and-Internals) 回答“机制怎么运转、改代码不能破坏什么”，[领域技能与随包技能参考](Domain-Skills-Reference) 是“该用哪个方法、它交付什么”的查询手册，[基准、实验与证据口径](Benchmarks-and-Evidence) 帮评估者分清契约、模拟、真实产物与未证明项，[故障排查指南](Troubleshooting) 在遇到实际问题时按症状定位；只想安装使用可先读原有入门与模式页面。

## 推荐阅读路径

### 新手：先装上并用起来

1. [安装、升级与卸载](Installation) — 核对 DSH/Node 版本，按固定 tag 安装。
2. [它能做什么](What-It-Does) — 理解它如何规划、何时会先问你问题、如何保留上下文。
3. [预设与模式](Presets-and-Modes) — 弄清“一个 `omni` 预设”和“100 套来源预设”不是一回事。
4. [FAQ](FAQ) — 排除“装了是不是就有所有工具”“为什么它没有自动出图”等误解。
5. [能力与边界](Capabilities-and-Boundaries) — 真正要完成外部工具、账号、代码视觉任务前再查依赖。
6. [故障排查指南](Troubleshooting) — 安装被拒、看不到预设、技能不触发、验证/媒体失败时按症状查。

### 自定义：改自己的版本

1. [自定义](Customization) — 找到 `cordis.patch.yml`、`quality.js`、`adaptive.js`、`pool.js` 等入口。
2. [验证与开发](Verification-and-Development) — 用仓库提供的脚本检查改动，理解哪些测试依赖显式配置。
3. [能力与边界](Capabilities-and-Boundaries) — 修改技能或本地操作时，别把方法误写成已验收能力。
4. [兼容与升级](Compatibility-and-Upgrades) — 修改清单或自用版本号时，守住精确宿主门禁与回滚纪律。

### 贡献者／维护者：提交前先对齐证据口径

1. [验证与开发](Verification-and-Development) — 测试类别、`npm run verify` 的组成、模拟适配器的边界。
2. [兼容与升级](Compatibility-and-Upgrades) — 兼容门禁如何冻结、历史标签为何不改写。
3. [预设与模式](Presets-and-Modes) — 领域技能、能力目录与来源研究的口径。
4. 仓库内 [CONTRIBUTING.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CONTRIBUTING.md) 与 [docs/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/README.md) — 贡献规则与完整文档索引。

### 想读懂／审核实现：先看架构与不变量

1. [架构与内部机制](Architecture-and-Internals) — 包结构、组合 YAML、加载链路、选档/保留/压缩时序、隔离组与关键不变量。
2. [领域技能与随包技能参考](Domain-Skills-Reference) — 13 个技能逐项触发与边界，核对“方法”与“执行能力”的区别。
3. [自定义](Customization) — 确认哪些入口可改、改后如何安装与并存。

### 评估者／技术选型：先看证据口径再看结论

1. [基准、实验与证据口径](Benchmarks-and-Evidence) — 每个实验想验证什么、数字与负结果、可引用与不可引用的结论。
2. [验证与开发](Verification-and-Development) — 测试层次、模拟适配器与真实渲染/模型评测的区别。
3. [兼容与升级](Compatibility-and-Upgrades) — 前五版与 `0.3.0-rc.1` 的验证程度差异，避免把加载层核验当完整兼容。
4. [能力与边界](Capabilities-and-Boundaries) — `verified` 本地契约、方法、外部依赖与未覆盖项的边界。

### 按任务找方法／遇到具体故障

1. [领域技能与随包技能参考](Domain-Skills-Reference) — 复杂工程、写作、游戏、图像/视频代码生成、决策访谈等场景该看哪个技能。
2. [预设与模式](Presets-and-Modes) — 技能按需加载、`omni` 单预设与 100 套来源研究的区别。
3. [故障排查指南](Troubleshooting) — 按症状定位并准备可复现、脱敏的反馈信息。

## 仓库状态摘要

以下以当前检出提交 `8975fc7`（`Release 1.8.1: admit DSH 0.3.0-rc.1 to the compatibility gate`）与仓库文件为准；功能与测试数字凡属文档记录都会注明口径。

| 项目 | 当前事实 | 依据 |
|---|---|---|
| 包版本 | `dsh-omni-mode@1.8.1`；`private: true` | [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)、[package-lock.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package-lock.json) |
| 预设身份 | 预设 ID `omni`；显示名「全能模式」；包内只有一个预设声明 | [cordis.patch.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/cordis.patch.yml) |
| 许可证 | MIT；另有 DeepSeek Harness、grilling 等上游声明与可选第三方组件许可说明 | [LICENSE](https://github.com/lxy0714/dsh-omni-mode/blob/main/LICENSE)、[THIRD_PARTY_NOTICES.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/THIRD_PARTY_NOTICES.md) |
| 分发方式 | GitHub 仓库与 Releases（TGZ）；未发布 npm | [README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md) |
| Node.js | `>=24.9.0` | [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json) |
| DSH 兼容门禁 | 接受六个**确切**版本：`0.2.2-rc.1`、`0.2.2-rc.2`、`0.2.2-rc.3`、`0.2.2-rc.4`、`0.2.2-rc.5`、`0.3.0-rc.1` | [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)、[docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md) |
| 验证口径 | 前五版有隔离原生 Host 集成（模拟推理）记录；`0.3.0-rc.1` **只核到加载层**：`cordis.patch.yml` 引用的 29 个宿主模块仍存在，完整集成矩阵未在该版重跑 | [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)、[docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md) |
| 功能基线 | `v1.8.1` 未改功能；继承 `v1.8.0` 的 20 个已验证本地操作、32 个目录条目、10 个按需领域技能与代码视觉链路 | [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)、[capabilities/catalog.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/catalog.json) |
| 测试记录 | `v1.8.0` 文档记录：默认环境 614 项通过（共 624 项，10 项媒体测试依赖显式配置），含 287 项能力契约测试；配置渲染依赖与字体后 624 项全过、23 项媒体测试通过（Linux arm64）。`v1.8.1` 的 CHANGELOG 未公布新重跑数字 | [README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md)、[docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md)、[CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md) |
| 集成事实 | 集成使用真实 DSH 服务与本地确定性**模拟适配器**，不调用付费供应商；不能据此声称真实模型效果或所有环境已验收 | [integration.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/integration.mjs)、[VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) |
| 已验证平台（文档口径） | 本机 Android/Ubuntu 与 GitHub Ubuntu/Node24 CI；其他平台不作已验证承诺；代码视觉真实渲染仅在 Linux arm64 实测 | [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)、[VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) |

## 读这套文档时请留意

仓库内部分文档保留了历史版本段落，或没有随 `1.8.1` 的小版本更新而改写标题，阅读时以较新的 CHANGELOG／兼容性说明为准：

- [README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md) 的「当前更新状态」仍写 **正式版 `v1.8.0`** 及 20 个操作等 `v1.8.0` 基线；其「安装」段与 [README.en.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.en.md) 已写 **`v1.8.1`** 与六个 DSH 版本。`1.8.1` 是兼容门禁更新，功能仍按 `1.8.0` 基线理解才不矛盾。
- [docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md) 的标题与发行门禁标记仍为 `v1.8.0`；它描述的是功能基线，不是 `1.8.1` 的兼容变更。`1.8.1` 变更请看 [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)。
- [VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) 仍写 263 项仓库测试、64 项领域能力契约、23 项真实渲染，以及三版 DSH 的旧口径；[docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md) 顶部已标注这是 `v1.7` 历史记录，并给出 `v1.8.0` 的 614/624/287 口径。
- [docs/migration-rollback.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/migration-rollback.md) 记录的是某台机器在特定日期的 profile 状态与历史回滚基线（含 `/root/...` 路径），不是通用安装路径或当前生效状态；本 Wiki 只采用其中的备份、迁移、回滚方法。
- 各页末尾的「本 Wiki 核对的不确定点」或 [FAQ](FAQ) 会指出文档之间的口径差异；本 Wiki 不把过时数字当作当前事实，也不声称自己实际执行过安装或测试。

---

继续阅读：[安装、升级与卸载 →](Installation)
