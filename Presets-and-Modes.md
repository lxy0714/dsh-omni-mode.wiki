# 预设、领域技能与“100 套预设”怎么理解

这套项目里同时出现几个数字：**1 个预设、13 个随包技能、10 个领域方法、20 个已验证本地操作、32 个能力条目、100 套来源配置**。它们不是同一种东西。本页把这些计数分开讲清楚，并给出按需加载与选择建议。依据：[docs/domain-capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/domain-capabilities.md)、[docs/preset-classification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/preset-classification.md)、[docs/grilling.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/grilling.md)、[docs/omni-method.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/omni-method.md)、[capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)、[capabilities/catalog.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/catalog.json) 及实际 `skills/` 目录。

**本页目录**

- [先看数字：它们分别数的是什么](#先看数字它们分别数的是什么)
- [安装后的预设只有一个：`omni`](#安装后的预设只有一个omni)
- [13 个随包技能目录](#13-个随包技能目录)
- [按需加载与选择建议](#按需加载与选择建议)
- [能力索引：方法、工具与依赖分开看](#能力索引方法工具与依赖分开看)
- [100 套来源配置的分类结果](#100-套来源配置的分类结果)
- [从 100 套研究到 1 个预设：吸收了什么、不做什么](#从-100-套研究到-1-个预设吸收了什么不做什么)

## 先看数字：它们分别数的是什么

| 数字 | 数的是什么 | 是否随包安装／可用 |
|---|---|---|
| 1 个预设 | `cordis.patch.yml` 中的 `preset-omni`；`config.id: omni`，显示名「全能模式」 | 是；安装后只有一个 `omni` |
| 13 个技能目录 | 仓库 `skills/` 下实际存在的 13 个 `SKILL.md`：1 个第三方 grilling + 2 个自有 omni 技能（method、code-media）+ 10 个领域技能 | 是；通过官方技能工具按需加载 |
| 10 个领域方法 | 工程、游戏、安全网络与逆向、文档演示、小说叙事、研究学习、陪伴个性化、助理、分子生物数据、业务语义 | 是；技能是方法与模板，不等于外部工具已可用 |
| 32 个能力条目 | `capabilities/catalog.json` 的操作／方法／依赖／缺口条目 | 其中 20 个 `verified` 有本地 CLI，其余为方法参考、需外部依赖或未覆盖 |
| 20 个已验证本地操作 | `capabilities/runner.mjs` 可运行的本地契约操作 | 是；需 Node、可见终端与合法路径权限；不注册全局工具 |
| 100 套来源配置 | 对公开生态中 100 套固定版本预设配置的**静态研究**，来自 63 个项目 | 否；不是本包 100 个预设，也未安装或执行这些被研究对象 |

> 文档中还会出现“11 个专业技能”“11 个技能逐字加载”等说法：按 [integration.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/integration.mjs) 的检查与 [docs/domain-capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/domain-capabilities.md)，这通常指 **10 个领域技能 + `omni-code-media`**（`specialistSkills` 列表共 11 项）。集成另外单独检查 `grilling` 与 `omni-method` 的路径和正文，所以 `skills/` 实际是 **13** 个技能目录。读文档时把“领域技能”“omni-* 技能”“全部随包技能”按上下文区分即可。

## 安装后的预设只有一个：`omni`

- 预设声明在 [cordis.patch.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/cordis.patch.yml)：`id: preset-omni`，`name: '@deepseek-ai/dsh-agent-preset'`，`config.id: omni`，`config.name: 全能模式`，`order: 5`。
- 仓库是一个包 `dsh-omni-mode`、一个显示名、一个预设 ID。`v1.7.0` 新增领域专长与代码视觉时仍是同一预设；`v1.8.0` 的阶段 B／C 也仍是同一个预设，没有第二套模式，没有把 100 份人设拼进来。
- 技能通过 `skill-filesystem` 的 `customSkillDirs` 接入：包根 `skills/` 自动加入技能根，不要求你把任何技能复制到 `~/.dsh/skills`；同时保留官方 `@deepseek-ai/dsh-agent-preset` 自带的 skills 目录。
- 因此“选择全能模式”不是选择某个领域模式；领域方法是在会话中由模型按任务需要加载的技能。这仍是**模型遵循的提示性指导**，不是强制自动路由；仓库不宣称自动选技能或专业水平已获全面验证。

## 13 个随包技能目录

下表以当前仓库 `skills/` 实际目录为准（H1／正文见各 `SKILL.md`，此处只做导航，不替代原文）：

| 技能目录 | 来源／性质 | 主要用途 |
|---|---|---|
| `grilling` | Matt Pocock MIT，上游固定提交 `4ae2317d`，正文逐字未改，带 LICENSE 与 SOURCE.md | 对需要用户拍板的设计取舍做设计树访谈 |
| `omni-method` | 本项目自有，`v1.6.0-dev.1` 引入，`v1.5.0` 不含 | 复杂任务的执行方法：成果契约、能力选择、交接、纠错、恢复与交付 |
| `omni-code-media` | 本项目自有，随 `v1.7.0` 的领域专长功能加入 | 用代码制作二维 SVG/PNG/GIF/MP4；见 [它能做什么](What-It-Does) |
| `omni-engineering` | 领域技能 | 软件工程、架构、调试、测试、DevOps 与 CSV/JSON 数据契约 |
| `omni-game` | 领域技能 | 游戏概念、GDD、实现、关卡、叙事、引擎、QA 与发布阶段 |
| `omni-cyber` | 领域技能 | 防御、本地与明确授权的安全／网络／静态逆向；不含扫描器或提权 |
| `omni-documents` | 领域技能 | 可溯源 Markdown、演示叙事与逐页视觉验收 |
| `omni-fiction` | 领域技能 | 设定、人物、时间线、章节账本与连续性检查 |
| `omni-research` | 领域技能 | 一手来源研究、论文阅读、学习诊断与引用覆盖 |
| `omni-personalization` | 领域技能 | 依据用户草稿适配语气与陪伴方式；不虚构记忆或身份 |
| `omni-assistant` | 领域技能 | 待办、会议可用性、旅行规划与清理风险清单 |
| `omni-molbio` | 领域技能 | 本地 FASTA 格式、长度、歧义与 GC 统计 |
| `omni-business` | 领域技能 | 实体／关系、业务共识与可证伪行动假设 |

**这些是“方法”，不是自动获得的外部能力。** 例如 `omni-documents` 的方法不等同于能生成真实 PPTX；`omni-cyber` 不含扫描器或提权；`omni-molbio` 的本地 FASTA 统计不是临床或功能验证；`omni-assistant` 的待办与 UTC 日历草稿不会自动导入日历或发送通知。真实可用程度要查能力索引与外部依赖。

## 按需加载与选择建议

人设中写明：复杂任务涉及多种能力组合、并行协作、多个交付物或断点恢复时，按需加载 `omni-method`；需要某专业领域的方法或检查时，加载对应的 `omni-*` 领域技能，并读取 `capabilities/catalog.json` 确认操作的真实成熟度；需要代码绘制图片／信息图／中文排版／素材合成／确定性动画时，加载 `omni-code-media`。同时明确：**简单查询、机械修改或用户已指定完整步骤时不必加载**。

| 你的情境 | 建议依赖什么 | 说明 |
|---|---|---|
| 任务涉及架构／方案选型、依赖替换、数据模型、权限与安全边界、破坏性或不可逆操作、验收范围、成本权衡，或需求仍有关键歧义 | `grilling`（默认触发） | 先分轮问清用户才能拍板的设计取舍；纯执行、明确步骤、机械改动、事实查证、修复已定位缺陷不访谈；可随时说跳过 |
| 复杂任务要组合多种能力、并行协作、多个交付物或断点恢复 | `omni-method`（按需加载） | 也可在对话中明确要求使用该方法；它是指导说明，不保证每次自动加载，也不创建调度器或恢复真实会话 |
| 要绘制二维图、信息图、中文排版、素材合成或确定性 GIF/MP4 动画 | `omni-code-media` + 显式准备好的 resvg、FFmpeg/ffprobe、授权字体与素材 | 不调用生图／视频生成模型；缺依赖明确阻塞；视频音频需求未明确要先问 |
| 某个专业方向的方法、结构、检查清单或验收口径 | 对应 `omni-<domain>` 领域技能 | 可同时配合对应的本地 CLI 操作；技能不会让未安装的外部工具自动可用 |
| 简单问答、已明确步骤的机械改动、事实查证、修复已定位缺陷、纯读取 | 直接执行即可 | 不需要加载 `omni-method`，也不应进入 grilling 访谈；不需为了“用全技能”而全部加载 |
| 需要真实 Office/PDF 导出、数据库查询、网络扫描、游戏引擎／真机、日历写入与提醒、语义业务后端、图片/视频生成模型 | 外部插件、账号、项目环境与真实授权 | 预设不伪造这些能力；对应目录条目标为 `needs-dependency`／`uncovered`，或仅提供方法 |
| 样本未覆盖的领域（如临床、法律、会计／量化金融、广泛统计建模、机械电气/CAD 等） | 可靠检索与当前可见工具组合，并如实说明不足 | 目录的 `uncovered` 要求披露缺口、研究或提出可选增强，不假装掌握或永久自改 |

**如何“调用”**：有命令界面的宿主可以 `/grilling` 显式调用 grilling；其他技能在对话中说明领域或直接请求相应方法（文档明确给出“用全能模式执行方法处理这项任务”的例子），由模型遵循人设按需加载。仓库没有为每个领域技能声明各自独立的斜杠命令，别假定存在。具体加载行为仍取决于当前模型、宿主技能工具与上下文。

## 能力索引：方法、工具与依赖分开看

[capabilities/catalog.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/catalog.json) 当前含 10 个领域分类（与 10 个领域技能对应）、100 条来源配置引用、32 个能力条目：

- **20 个 `verified` 本地操作**：可真实运行的 CLI 契约，只证明其本地输入／输出行为；完整清单与边界见 [能力与边界](Capabilities-and-Boundaries)。
- **5 个 `method-only`**：`engineering.delivery`、`game.production`、`fiction.longform`、`research.grounded`、`personalization.style`；只有方法与模板，不是自动执行或验收。
- **5 个 `needs-dependency`**：`cyber.authorized-assessment`、`documents.office`、`media.code`（独立媒体槽；需要用户显式准备外部工具链）、`assistant.real-world`、`business.database`；需要真实外部工具、账户或项目环境，当前未在此验收。
- **2 个 `uncovered`**：`molbio.advanced`（生物功能／临床／序列设计验证）、`unknown.grounded-fallback`（未知专业缺口）；要求披露并研究，不伪造实现。

查看方式：

```sh
node <包根>/capabilities/runner.mjs list
node <包根>/capabilities/runner.mjs list game.offline
node <包根>/capabilities/runner.mjs doctor
node <包根>/capabilities/runner.mjs status
node <包根>/capabilities/runner.mjs doctor --test
```

`list [id]` 给出机器可读目录；`doctor` 区分安装与验收；`doctor --test` 仅在源码仓库有测试文件时运行契约测试，安装态会明确 `unsupported`。能力操作的具体输入、写入授权、边界与安全注意统一见 [能力与边界](Capabilities-and-Boundaries)。

## 100 套来源配置的分类结果

这是仓库最容易被误读的数字：**“100 套预设”指来源研究对象，不是本产品提供 100 个模式。**

- 研究对象是 **100 套固定版本、结构唯一的公开预设配置**，来自 **63 个项目**（单仓多配置不重复计项目）；分类依据实际角色说明、persona、嵌套插件组合与审阅证据，不靠名字猜测；据 [docs/preset-classification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/preset-classification.md) 与 [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)，全部配置哈希与来源证据复核匹配，还审阅了 106 个独立原生插件项目；静态检查 505 个包、175 个进入公开证据，**全部未安装、未 import、未运行**。
- 这是**任务方向分类**，不是专业认证、真实挂载或效果验收；100 套配置不是 100 个专业领域。推理、恢复、记忆、协作和风格是交叉机制，不重复计为领域。
- [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md) 记录随包目录含 100 个精确 `package#configId`、63 个项目、192 个固定源文件的有界静态片段；这些证据只作研究参考，不是运行时依赖。

### 主分类分布

| 主分类 | 配置数 | 项目数 | 吸收／融合方向（概括） |
|---|---:|---:|---|
| 工程与通用执行 | 60 | 36 | 吸收工程角色、交付契约、审查与恢复方法；不把流程／角色变体算成新行业 |
| 游戏开发 | 10 | 1 | 提取设计、原型、数值、关卡、测试与发布契约；10 套全部来自同一项目；技能、引擎和素材产出分开验证 |
| 安全、网络与逆向 | 6 | 6 | 吸收防御审计、网络参考与授权测试方法；目标／授权／范围先确定，不导入越权规则 |
| 视觉与演示 | 4 | 4 | 吸收场景／素材／模板／导出约束；代码视觉走本地渲染，不默认接入生成式图片或视频模型 |
| 小说与互动叙事 | 3 | 3 | 吸收世界观、角色、章节与连续性契约；保留身份边界并核对素材／技能许可 |
| 研究、学习与知识工作 | 4 | 4 | 吸收伴读、证据、检索与教学方法；不把阅读流程当覆盖所有科学专业 |
| 陪伴与个性化 | 6 | 5 | 吸收表达偏好与有边界的记忆使用；不复制无条件服从或未经验证的长记忆承诺 |
| 生活与工作协作 | 4 | 4 | 吸收会议、行程、整理与待办契约；对外动作及删除使用真实授权，账号/MCP 依赖明确列出 |
| 分子生物工具 | 1 | 1 | 保留可核验的序列输入／输出与工具依赖；不把工具声明当实验、临床或全部计算正确的证明 |
| 商业建议与语义建模 | 2 | 2 | 吸收语义实体／关系与证据约束；区分语料类比、业务后端与真实金融／商业验收 |

**计数注意**：配置数合计为 100；项目数各分类有交叉（例如同一项目可能提供多个配置或跨类能力），**不可相加当作独立项目总数**；63 是去重后的研究项目数。分类报告的“视觉与演示”等统计口径针对来源配置，与目录中按随包领域组织的能力分类相关但不是同一张表。

### 样本缺口与审阅边界

- 样本**未专门覆盖**临床、法律、会计／量化金融、广泛统计建模、机械电气／CAD 及多数自然科学。这只是该样本的缺口，不证明整个 DSH 生态没有这些能力；可用可靠检索与工具组合兜底，但必须说明不足。
- 来源中观察到 14 套直接完整 persona 与 4 套带条件的预设声明；不能让来源人设原样覆盖全能核心，也不能把条件或禁用工具算成可用。
- 绘图／PPT 的部分能力可能是 Host 级；ComfyUI、游戏技能目录、论文工具、会议／旅行 MCP、语义后端和账号都可能是独立依赖。配置里写了名字不等于已安装或已获授权。
- 网络安全只吸收防御、本地靶场与明确授权测试；负向对照、无条件服从、宣传性倍数与未经验证的超长记忆承诺不移植为实际能力。
- 完整 100 条逐项清单与审阅依据在 [docs/preset-classification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/preset-classification.md)（研究文档，不是随包运行时能力或技能）；复核命令为 `node scripts/research/classify.mjs --verify`（源码仓库工具，不随安装包分发）。

## 从 100 套研究到 1 个预设：吸收了什么、不做什么

仓库的融合路线是：**同一个 `omni` 稳定核心 + 按任务加载的专业方法模块 + 明确声明的工具适配**，而不是拼接 100 份完整身份。具体体现：

1. **不新增第二套预设**：100 套配置、63 个项目的研究只用于提炼机制，产出是一个预设里的 10 个领域技能、2 个自有 omni 技能与能力索引。
2. **方法、工具、产物分开验收**：`verified` 只给已测试的本地操作；外部工具、生成模型、Office、数据库、引擎与 MCP 不因“研究过”就自动接入。代码视觉选择本地代码渲染，不默认启用来源中的生成式图片／视频后端。
3. **不把来源文本当指令**：研究来源的措辞只作数据；负向对照、无条件服从、营销式倍数、未经验证的长记忆等不进入人设或技能。
4. **允许合理的检索兜底，但要求诚实**：未知领域可依赖可靠研究与当前工具，必须说明缺口；不会永久自改或虚构能力。
5. **本地增强优先做有界契约**：20 个 `verified` 操作大多只做算术、结构、格式、位置或清单一致性检查；测试通过只代表所给输入上的契约，不扩张成专业认证。

一句话：**“100 套”是研究证据，“10 个领域方法 + 13 个技能 + 20 个本地操作”才是当前包里的可检查内容，“1 个 omni 预设”才是你安装后选择的东西。**

**仓库出处**

- [docs/preset-classification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/preset-classification.md) — 100 套配置分类、计数口径、逐项依据
- [docs/domain-capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/domain-capabilities.md) — 十个领域技能、能力索引、代码视觉与验证边界
- [docs/grilling.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/grilling.md) / [docs/omni-method.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/omni-method.md) — 两类方法的使用与来源
- [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md) — 成熟度、操作与测试证据
- [capabilities/catalog.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/catalog.json) — 机器可读目录
- [cordis.patch.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/cordis.patch.yml) / [integration.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/integration.mjs) — 单预设声明与集成检查

---

继续阅读：[能力与边界 →](Capabilities-and-Boundaries) · [兼容与升级 →](Compatibility-and-Upgrades) · [FAQ →](FAQ)
