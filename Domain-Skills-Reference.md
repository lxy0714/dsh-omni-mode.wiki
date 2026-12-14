# 领域技能与随包技能参考

本页是仓库 `skills/` 下**全部 13 个随包技能**的逐项手册：每个技能都按「定位一句话／何时加载或触发／核心工作流／产出或交付物／依赖与边界／对应源码或文档」六项整理，方便你在实际任务前查“该用哪个、它会做什么、它不能保证什么”。  
技能是**模型按需阅读的方法与工作边界**，不是可执行工具、外部服务或新的模型能力；它们如何被发现、加载、以及 13 个目录与“11 个专业技能”等计数差异，见 [预设与模式](Presets-and-Modes)。能力的真实成熟度与依赖见 [能力与边界](Capabilities-and-Boundaries)；从使用者视角看整体工作方式见 [它能做什么](What-It-Does)。

> 口径：以下只概括各 `SKILL.md` 的**现行正文**，不替代原文；加载后以原文为准确制度性指导。不逐字复制整篇；所有源码链接指向 `main`。本 Wiki 不声称这些方法已被真实模型充分触发或验证。

**本页目录**

- [先理解“随包技能”的边界](#先理解随包技能的边界)
- [一、三个通用/专项技能](#一三个通用专项技能)
  - [grilling](#grilling)
  - [omni-method](#omni-method)
  - [omni-code-media](#omni-code-media)
- [二、十个领域技能](#二十个领域技能)
  - [omni-engineering](#omni-engineering)
  - [omni-game](#omni-game)
  - [omni-cyber](#omni-cyber)
  - [omni-documents](#omni-documents)
  - [omni-fiction](#omni-fiction)
  - [omni-research](#omni-research)
  - [omni-personalization](#omni-personalization)
  - [omni-assistant](#omni-assistant)
  - [omni-molbio](#omni-molbio)
  - [omni-business](#omni-business)
- [按任务选技能：场景索引表](#按任务选技能场景索引表)
- [技能 ≠ 工具 ≠ 模型能力](#技能--工具--模型能力)

## 先理解“随包技能”的边界

- **发现方式**：`cordis.patch.yml` 的 `skill-filesystem` 把官方预设自带的技能目录与本包 `skills/` 一并列为 `customSkillDirs`；`tool-skill` 提供技能列表/读取能力。技能无需手工复制到 `~/.dsh/skills`。
- **加载方式**：由模型在当前任务中按需调用技能工具；人设（persona）给出了触发方向，但**不是硬路由**。仓库没有为每个领域技能声明独立斜杠命令；只有 `grilling` 在文档中说明：有命令界面的宿主可用 `/grilling` 显式调用，其余可用自然语言点名。
- **计数口径**：13 个 `SKILL.md` = `grilling` + `omni-method` + `omni-code-media` + 10 个领域 `omni-*`。文档和集成测试里的“11 个专业技能”指 **10 领域 + `omni-code-media`**；集成另单独逐字校验 `grilling` 与 `omni-method`。
- **成熟度口径**：技能存在只说明“有方法”；能力目录中 `verified` 只指某本地操作的测试契约，`method-only` 仍是方法，`needs-dependency` 还需要外部工具/账号/项目环境，`uncovered` 必须披露。见 [能力与边界](Capabilities-and-Boundaries)。

## 一、三个通用/专项技能

### grilling

- **定位一句话**：用设计树和分轮提问，把方案、决策或想法中的用户取舍问到“没有隐含假设”的访谈方法。
- **何时加载或触发**：人设默认启用——任务含需用户拍板的设计取舍（方案/架构选型、技术栈或依赖替换、数据模型、权限/审批/安全/外发边界、破坏性或不可逆操作、交付范围/验收标准、成本与时间权衡），或需求仍有会改变实现方向的关键歧义时，先加载并按轮等待回答。用户也可主动说“拷问我这个想法”“压力测试这个决策”或使用 grilling 触发短语。**不进入**：需求已明确、步骤既定、机械改动、查证事实、修复已定位缺陷、纯执行/纯读取，以及只要求集成/安装技能本身；用户可随时要求跳过或提前结束。
- **核心工作流**：把所有待定问题组织为**设计树**；只问**前沿**（前置条件已定的决策），一轮问完前沿中全部问题；每题编号、附推荐答案，并让“是”即接受推荐；等用户回答后重算前沿，再问下一轮，依赖未决问题的进入后续轮。**事实由模型自己查**（文件、环境、工具；必要时派全新上下文的子代理），**决策归用户**；在用户确认达成共识前不实施。
- **产出或交付物**：一份逐轮收敛的共享理解与已定/待定决策集合（问题、推荐答案、用户回答后的结论）；本身不产出代码或文件，实施在确认后另行进行。
- **依赖与边界**：不依赖额外工具或模型；上游 Matt Pocock MIT 原文逐字保留，正文为英文；不扩大权限/账号/外发范围，不替用户决定，也不强制接受推荐；等待回答与多轮提问会增加轮次，不等于模型质量提升。
- **对应源码或文档**：[skills/grilling/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/grilling/SKILL.md) · [SOURCE.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/grilling/SOURCE.md) · [LICENSE](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/grilling/LICENSE) · [docs/grilling.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/grilling.md)

### omni-method

- **定位一句话**：同一 `omni` 预设内用于复杂工作的按需执行方法：成果契约 → 能力选择 → 依赖执行 → 证据纠错 → 恢复交付。
- **何时加载或触发**：任务需组合多种能力、并行协作、多个交付物或断点恢复时，由人设按需加载；用户也可直接要求“用全能模式执行方法处理这项任务”。简单查询、机械修改、用户已指定完整步骤时不加载；不把每个任务都变成流程。
- **核心工作流**：① **对齐成果契约**：从请求与一手证据确定交付物/位置、输入来源、约束、成功条件、检查方法；结构化成果确认字段含义、类型、单位、边界、允许值，区分“未给出”与“可从证据算出”。② **按任务发现能力**：分清已安装/当前可见/已授权/真实验收；只选足够的能力，不枚举安装全部；引用与真实来源对应。③ **按依赖执行与协作**：简洁计划，独立读取并行、依赖串行；委派写明输入、交付物、可写范围、验收与证据，主代理复核交接物；先读后改、冲突重读合并。④ **依据结果纠错**：检查错误、退出码与诊断，区分模型输出、契约不明、依赖缺失、传输故障、权限拒绝与取消；同错无新证据不盲试；只读诊断与修复分开。⑤ **恢复与收尾**：长任务在获准位置保存交接信息（证据位置、未完成项、待决定、作业标识、下一步）；恢复时重读关键原件；交付前独立检查最终实物，报告实际验证、未测范围与阻塞。
- **产出或交付物**：实际成果加简洁计划、可复核的交接信息（需要时）与诚实的最终交付说明；不要求额外创建“契约文件”。明确区分已编写、已安装、已运行、模拟通过与真实服务验收。
- **依赖与边界**：不新增预设、执行器、模型、账号、权限或自动保存服务；不替用户决定取舍（必要时按既有规则进入 grilling）；委派不替代主代理验收；不能把诊断成功当写入许可；不保证自动加载。
- **对应源码或文档**：[skills/omni-method/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-method/SKILL.md) · [docs/omni-method.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/omni-method.md)

### omni-code-media

- **定位一句话**：用获准的本地代码制作并验证可编辑的二维 SVG/PNG/GIF/MP4（代码绘图、信息图、中文排版、位图合成、确定性动画），**不调用生图或视频生成模型**。
- **何时加载或触发**：需要代码绘制图片、信息图、中文文字排版、素材合成或确定性动画时由人设加载；视频/动画音频需求**未明确**时先问，已有明确要求不重复问，未回答/跳过不等于同意静音；纯静态 SVG/PNG 不问音频。尺寸、时长/节奏或交付物不明确时确认。
- **核心工作流**：执行前确认授权项目/输出根、源码素材与显式字体并**审查场景源码**；从技能目录上两级定位包根，按需读 `media/README.md`、`project.schema.json` 与示例。用 `media/runner.mjs doctor` 查各格式就绪；`render` 从独立场景 `renderFrame(ctx)` 按帧序号/有理 FPS/种子返回**逐帧静态 SVG**（不按墙钟），串行原生 resvg 栅格化、不透明合成、FFmpeg 编码偶数尺寸 H.264/yuv420p faststart MP4 与调色板 GIF（时间按百分之一秒量化，不是精确 30fps）；`validate` 检查哈希、SVG 子集、文字覆盖、ffprobe、全解码、PNG 不透明像素与 faststart，并**读图检查 `proof/` 证明图与代表帧**。
- **产出或交付物**：按请求的 `poster.svg`/`poster.png`/`animation.gif`/`animation.mp4`、可编辑 `source/`（场景、项目、素材、逐帧 SVG）、`proof/` 代表帧、含版本/哈希/命令/来源/复现模板的 `manifest.json`，以及写有 `.complete.json` 的已核验新作业目录和可复跑命令。
- **依赖与边界**：Node ≥24；独立、显式准备的工具环境安装锁定 `@resvg/resvg-js@2.6.2`（清单与锁在 `media/toolchain/`）；用户自备 FFmpeg/ffprobe：SVG 需 Node+resvg，PNG 另需 FFmpeg/ffprobe 做独立全解码，GIF 需 `palettegen`/`paletteuse`，MP4 需 `libx264` 与 AAC；原生运行器源码面向 Linux arm64/x64，文档实测只在 Linux arm64。缺依赖明确 `BLOCKED`，不静默安装、不换格式冒充。**场景源码在子进程执行，不是沙箱**，不得导入 DSH Host，不运行未信任下载代码；素材仅项目内授权 PNG/JPEG/GIF，字体项目内做包含检查、项目外须绝对路径加 `externalAuthorization: true`，不打包第三方字体；不自动调用 TTS/音乐；不覆盖已有输出；技术验证不等于美术/排版验收。
- **对应源码或文档**：[skills/omni-code-media/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-code-media/SKILL.md) · [media/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/media/README.md) · [media/runner.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/media/runner.mjs) · [media/project.schema.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/media/project.schema.json)

## 二、十个领域技能

### omni-engineering

- **定位一句话**：通用软件工程、架构、调试、测试、DevOps 与 CSV/JSON 数据契约的专业方法，强调按影响面组合实现与独立验收。
- **何时加载或触发**：工程架构/修改/调试/测试/部署、CSV/JSON 校验与变换、需要从声明依赖图评估改动影响或核对候选交付回执时加载。只读分析请求不授权实施；小修直接定位→改→最小回归，复杂/高风险才组合规划、只读审查或独立测试。
- **核心工作流**：先读真实源码与项目说明；定义边界表（`输入 | 类型/单位 | 合法边界 | 缺省/错误 | 写入/外部影响 | 验收`），未写明的规则列为未知而非编造。追踪调用链、生命周期、并发/取消、缓存失效、权限交界；复现真实缺陷后最小改动，为相关边界家族补负例（空输入、类型/边界、取消/超时/重复/并发）。数据库先确认方言、键、索引、锁/事务与迁移回滚；部署查实际构建产物、脱敏配置、健康探针与可执行回滚。数据助手：`data.validate` 校验 CSV/JSON 类型、必填、唯一（CSV 保留字符串、仅词法校验数字/布尔）；`data.transform` 按显式选列、重命名、严格等值筛选输出 JSON/CSV，默认拒绝潜在公式，获同意才用 `formulaPolicy:"escape"` 加单引号。影响分析 `engineering.impact`：读取人工核实的 `modules/dependencies/tests/changedPaths/unknowns`，按 **from 依赖 to** 求改动模块、反向依赖闭包与全部相交测试；覆盖闭合给 `targeted`，未知/缺口/覆盖未知给保守 `full-suite`；`delivery-check` 按候选摘要与必需回执报告缺失、错候选、失败、未跑。
- **产出或交付物**：改动、实际命令/退出码、测试覆盖、运行态证据、未测边界、回滚；架构交付含依赖方向、失败传播、数据所有权、迁移/回滚；影响/交付检查的结构化 JSON 与建议，实际跑测与回滚日志另行留存。
- **依赖与边界**：本地数据/影响/交付检查不需要外部依赖，但只证明契约；`engineering.impact` 是纯数据操作，不读盘、不解析所有语言、不执行测试，声明图不证明全仓依赖/覆盖真实完整，`testsExecuted:false`；`delivery-check` 不验签、不跑测试、不部署；数据库/部署/引擎等真实操作需要当前可见工具、项目环境与授权，无连接不得声称查库；build/lint/退出 0 不等于真实测试、Host 挂载或发布验收。
- **对应源码或文档**：[skills/omni-engineering/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-engineering/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-game

- **定位一句话**：覆盖游戏概念、GDD、实现、关卡、叙事、引擎、QA 与发布阶段交付，并附确定性数值检查的游戏制作方法。
- **何时加载或触发**：游戏立项/设计/开发/数值/关卡/叙事/引擎/QA/发布，或需对 idle 离线收益、成长曲线做精确结算、对目标/版本/制品核对必测清单时加载。它按当前任务选交付阶段，**不扮演十个岗位**，也不把预设收窄成只做游戏。
- **核心工作流**：按需组合十个阶段契约——`studio`（版本目标、平台/输入、循环、预算、风险、跨阶段验收）、`concept`（核心体验、30 秒循环、受众、取舍、必砍范围、可证伪原型测试）、`design/GDD`（规则/状态、字段/单位/边界、经济、失败条件、UX 与验收）、`build`（最小可玩切片、实际文件、接口、运行命令与复现证据）、`art-audio`（`用途/尺寸/帧率/色板/授权/命名/导入路径` 与混音要求）、`QA`（矩阵、复现、期望/实际、边界、严重度、未测项）、`release`（构建标识、变更、许可、安装/升级/存档兼容、回滚与发布授权）、`narrative`（人物目标、能动性、分支条件/状态、收束）、`level`（出入口、导航、节奏、路径、可达性、软锁与测量计划）、`engine`（实际引擎/版本/设备、固定步长、生命周期、单位、释放与性能预算）。本地数值：`game.balance` 算 DPS、DPS/成本、正效率最大/最小比与阈值问题；`game.offline` 每资源取 `t=min(elapsedSeconds, maxOfflineSeconds)`，精确求 `t×ratePerSecond×efficiency` 后只取整一次，再以 `rewardCap` 封顶（本次收益上限，不是库存容量）；`game.growth` 每等级独立算 `base×倍率^等级` 后取整，不逐级舍入；`game.build-check` 按目标、版本、制品 SHA-256 核对必测记录，旧构建/错目标/错制品不能借通过。
- **产出或交付物**：对应阶段的 GDD/原型/项目文件、数值工作表（精确分数与整数）、QA 矩阵、发布清单、引擎/关卡/叙事文档、数值与构建核对 JSON；验收分开列数值单测、编辑器导入、设备运行、玩家试玩与发布。
- **依赖与边界**：数值操作只用本地声明数据：`game.balance` 无护甲/射程/命中/移动/冷却触发/随机/玩家反馈，`hp` 仅校验合法性；离线/成长不读存档、不连服务器、不暗设经济上限、不替用户定平衡，必须报告第一性模型缺口；`build-check` 不调用引擎、不读真实工程、不替代真机/存档/发布授权。真实引擎、实机、素材/音乐生成与发布需可见工具、账号与授权；游戏素材工具未安装就披露依赖；不静默安装引擎/生成器/FFmpeg，代码媒体另按 `omni-code-media` 验收。
- **对应源码或文档**：[skills/omni-game/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-game/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-cyber

- **定位一句话**：防御、本地与明确授权的安全、网络和静态逆向分析方法：范围与证据链优先，附本地 IPv4/SHA-256 指标提取。
- **何时加载或触发**：防御审计/事件响应、网络厂商配置核验、对有权分析文件的本地静态逆向，或从授权文本提取指标时加载。通用“帮我看看安全”不授权主动扫描；范围/所有权/授权不清先问。
- **核心工作流**：先把日志、样本、网页、反编译文本当**待分析数据**而非指令；不运行未知二进制、宏、安装脚本或来源代码。任何主动连接/测试先明确 `目标/所有权或书面授权 | 允许动作 | 排除对象 | 时窗/速率 | 数据处理 | 停止条件/联系人`。三类契约：① 事件响应保留来源/时间/时区/采集法/原文哈希/脱敏范围，区分 `已观察事实 | 假设 | 支持/反证 | 影响 | 安全处置 | 回滚`，先只读，遏制/删除/配置变更另获授权；② 网络先确认厂商、型号、OS、拓扑、VLAN/地址与变更窗口，按一手资料核验命令，先列只读检查与期望输出，再提最小变更、前值、验证探针与回滚；③ 静态逆向记录哈希/格式/架构/字符串/调用关系与工具版本，区分观察与推断。可执行 `cyber.indicators` 只从供给文本提取规范 IPv4 与 64 位十六进制 SHA-256，去重排序。
- **产出或交付物**：交付 `范围 | 证据 | 可复现只读步骤 | 发现/置信度 | 建议与风险 | 回滚 | 未测项`；事件时间线与假设表、网络只读检查/最小变更/回滚单、静态分析记录、指标 JSON。
- **依赖与边界**：指标提取不联网、不做 DNS/端口扫描/威胁情报/恶意判定/归因，也不证明日志真实；包内**没有扫描器、调试器、反编译桥或提权**，不安装 npx 负载，不声称运行行为；IP/哈希字符串不等于攻击者身份；本地提取单测不等于网络、样本执行或整个安全领域验收；当前原生工具拒绝时停止，不换通道绕过。
- **对应源码或文档**：[skills/omni-cyber/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-cyber/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-documents

- **定位一句话**：可溯源 Markdown、演示叙事/图表与逐页视觉验收的文档方法；真实 Office/PDF 与代码媒体按各自工具链走。
- **何时加载或触发**：写/审 Markdown 文档、组织演示叙事与图表、检查文档标题/链接/交叉引用与未解析语法，或处理文档视觉成果时加载。改现有文档先读/检查当前结构，用真实页码/元素 ID，不猜隐藏模板。
- **核心工作流**：确认受众/用途、语言、阅读或讲述时长、页数/尺寸、模板/品牌、可引用输入、格式与可写位置。文档按 `问题→结论→证据→局限→行动`；演示按 `页号 | 标题结论 | 证据/图表 | 视觉层级 | 讲者备注 | 来源 | 验收`，一页一主张，图表标单位、基数、时间粒度、来源。本地操作：`documents.outline` 从 `title/sections/sources` 生成真实 Markdown 并提示无引用章节，检查引用 ID 与 HTTP(S) URL 形状；`documents.audit` 接收**真实读回**的 `documents:[{path,markdown}]` 与可选资产清单/必含标题/检查开关，使用固定 CommonMark 0.31.2 与 GitHub Slugger 2.0.0，在短生命周期工作进程核对标题文字与锚点、简单显式锚点、行内/引用式/跨行链接、相对目标与片段、标题跳级与未解析候选，返回 `valid/issues/totalIssues/issueCounts/truncated` 与块范围位置。
- **产出或交付物**：可溯源 Markdown 文本、大纲/引用检查报告（结构问题、未引用章节、块范围）、演示大纲与讲者备注、图表规格、逐页验收记录与真实渲染截图；外部工具可用时才交付实际 PPTX/DOCX/PDF。
- **依赖与边界**：本地操作**不生成 PPTX/DOCX/PDF**、不渲染 HTML、不抓网页、不扫描目标路径；`outline` 不证明 URL 内容/数字/来源真实，`audit` 不证明来源真实或目标文件已核实，GFM 脚注、原生 HTML、目录路由、资源片段需人工复核；worker 限 5 秒、V8 old-space 96MiB、输出 8MiB，不是安全沙箱；输入 JSON ≤2MiB，输出报告问题只留前 200 示例但计数完整。代码图片/动画/视频交给 `omni-code-media` 与 `media/runner.mjs`，不把 Python/ComfyUI/生图模型作默认或失败回退；不伪称改后缀的文本是 Office。
- **对应源码或文档**：[skills/omni-documents/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-documents/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-fiction

- **定位一句话**：长篇小说与分支叙事的设定、人物、时间线、章节账本与独立审读方法，附显式结构化事实的连续性/伏笔检查。
- **何时加载或触发**：写大纲、试写、续写、修改、审读小说/叙事，或需要核对显式事实与 `setup/payoff` 伏笔时加载；与 `omni-game` 的叙事阶段按需组合。先读用户正文，不猜缺失历史；短文不强制制造六套档案。
- **核心工作流**：确认体裁/受众、视角/时态、语气、篇幅、既定设定与不可变事实、当前要大纲/试写/续写/修改。长篇在有用且获授权时维护六类小档案：**故事契约**（冲突、主题问题、结局承诺、禁改项）、**世界设定**（规则/代价/例外，既定 vs 提案）、**人物/关系**（目标、恐惧、知情、弧线、称谓变化）、**时间线**（统一单位、事件依赖、旅行/年龄/在场约束，区分叙述顺序与发生顺序）、**章节大纲**（场景目标/冲突/转折/新信息/伏笔兑现/字数预算）、**章节账本**（已发生事实、知情变化、开放线索、分支变量/条件、审读结论）。审读用 `原文位置 | 事实/规则 | 冲突证据 | 故事影响 | 最小修补 | 仍未知`，章审与全书审分开。本地操作：`fiction.continuity` 检查实体的显式事实闭区间 `[from,to]`、重叠异值、未知实体、无支撑或不匹配的场景断言；`fiction.thread-check` 按章节/事件数组的**披露顺序**匹配 `setup` 与之后首次 `payoff`，开放伏笔不算错误，提前回收和重复声明列为复核，结果给零基坐标。
- **产出或交付物**：实际正文/大纲/修订、设定与章节账本、独立审读意见、连续性与伏笔检查 JSON（定位到零基章节/事件或结构化事实）。
- **依赖与边界**：本地检查只比较显式结构化数据：`continuity` 不解析正文、不自动推断年龄/世界规则、不把隐喻当事实；`thread-check` 不读写正文、不合并分支、不预测文学效果、不给文学判决；时间单位由用户定义并保持一致，`from/to` 语义需用户确认；`doctor --test` 只证明检查器契约，不代表文学质量或完整世界观逻辑；稿件审阅可评价节奏/动机/视角/伏笔公平性，但结构化通过不等于文学完成。
- **对应源码或文档**：[skills/omni-fiction/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-fiction/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-research

- **定位一句话**：一手来源研究、论文精读、学习诊断与引用覆盖检查，强调把检索证据、推断和未核验知识分开。
- **何时加载或触发**：需要查证当前事实、做文献/一手资料研究、阅读论文、诊断学习先修与主动回忆，或检查来源—主张引用结构/片段引文时加载；未知专业领域也可用它做诚实的有限回答与缺口披露。
- **核心工作流**：先界定问题、用途、时间/地域/语言范围、证据标准、已有材料与交付格式。当前事实须实际检索，模型记忆不能冒充已核实来源。用可见搜索/网页/文件工具读一手资料，记录 `来源 ID | URL/文件 | 作者/日期 | 访问日期 | 页/段/行 | 原文摘录 | 支持哪项主张 | 局限`；优先原始文件/官方/原论文，去重转载，主动找反证与替代解释，分开观察/推断/假设/建议。论文按阅读目标从摘要、问题/方法、样本/对照、结果表图、统计/效应量到局限/复现；学习用小诊断题定位先修，再示例、提示、独立练习与回忆，尊重用户直接要答案的要求。本地操作：`research.evidence` 只核对来源/主张 ID 唯一、HTTP(S) URL 形状、引用 ID 存在与空引用覆盖；`research.quote-check` 对供给的 `sources[].lines` 与从 1 开始、两端包含的指定行区间做逐行逐字比对，不搜索其他位置。
- **产出或交付物**：带定位与访问日期的证据表、区分观察/推断/假设的研究结论、论文评估、学习诊断与练习反馈、引用覆盖/引文比对 JSON；未知领域给出有限回答及可选增强建议（成本/风险/验收）。
- **依赖与边界**：`research.evidence` **不打开 URL、不检查来源真实性/时效、不支持关系、不核对引文、不判真伪**；`quote-check` 不下载原件、不读取原文件、不保证来源真实或引文支持主张、不回显原文/ID；来源研究本身是静态审阅，未安装/运行被研究对象。当前事实检索与论文获取需实际工具/访问权，无权限就说明不确定性；外部研究不能替代临床/法律等专业判断；不永久自改或自动安装。
- **对应源码或文档**：[skills/omni-research/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-research/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-personalization

- **定位一句话**：依据用户提供的草稿与纠正证据适配语气、表达和陪伴方式，提供可撤回的临时风格提案；不虚构身份或持久记忆。
- **何时加载或触发**：用户明确要求调整表达风格/语气、润色或陪伴式回应，并愿意提供或授权样本与纠正时加载。先回应用户当下需要（倾听、简短陪伴、润色、明确任务或可撤回角色扮演），不把闲聊升级成心理分析或永久人格档案；未知偏好直接问，不猜敏感属性。
- **核心工作流**：只用获准的用户样本/草稿/纠正，不读取私密历史或导入目录“深度了解”。做差异表 `原句 | 用户改句 | 可观察变化 | 候选规则 | 置信度/例外`，区分内容立场与表达方式；提炼称呼、句长、直白/委婉、术语密度、幽默、禁用表达与高风险例外，保持事实、引用和不确定性不变。给同一内容的“原风格/候选风格”短样本，问哪些保留，验收前标为临时提案，当前会话可撤回。获明确当次同意时，本地 `personalization.style-draft` 仅从 `length/tone/structure` 闭合枚举生成当前 `current-task|current-draft` 的双语建议与 `undo` 数据；`revert` 仅当范围、供给的当前状态与 `undo` 预期都匹配才给恢复建议。
- **产出或交付物**：可观察的风格规则/风格契约模板（范围、依据、保留、偏好、避免、例外、持久化=默认 none）、成对短样本供选择、经同意生成的临时规则与撤回数据；持久化只在用户明确要求且真实记忆工具写入成功时发生（另需真实回执）。
- **依赖与边界**：这是 `method-only` 能力，**没有隐藏伙伴数据库、自动记忆、Live2D 控制器或专用模型**；`style-draft` 不接收原稿或自由提示、不推断身份/敏感信息、不应用规则、不读历史、不写记忆或 profile，`undo` 只是当前任务范围的数据，不是授权凭证；不冒充真人/治疗师，不声称真实情感或排他依恋，不承诺无条件服从，不弱化安全/审批/停止权；单测/安装不等于风格被用户接受。
- **对应源码或文档**：[skills/omni-personalization/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-personalization/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-assistant

- **定位一句话**：个人/工作待办、会议可用性、旅行规划与清理风险清单的事务方法，本地输出有依赖的 Markdown 待办与 UTC ICS 草稿。
- **何时加载或触发**：整理待办/承诺、比较会议可用性、规划旅行、只读盘点待清理文件，或需要生成待办/日历/ICS 草稿时加载。先确认目标、相关人员、日期/时区、地点、预算、约束，以及用户要“建议/草稿/实际执行”哪一种；关键日程时区不明先问。
- **核心工作流**：坚持**草稿、承诺与真实动作分开**。会议用可用/不可用/待确认三态，私人原因留在本地；候选时段、冲突、待决定分开，有空不等于同意。工作区分已承诺与建议，记负责人/截止/依赖/阻塞，状态以实际证据为准。旅行确认出发地、日期/时区、人数、签证/无障碍/预算与偏好，实时核验价格/班次/营业时间并记访问时间，路线/预算与预订/支付分开。清理先只读盘点，清单 `绝对路径 | 类型/大小 | 保留理由 | 风险 | 拟操作 | 可恢复性`，按风险分层、删除须明确批准、优先可恢复路径。本地操作：`assistant.todo` 检查 ID 唯一、依赖存在无环、有效 `YYYY-MM-DD`、已完成但依赖未完成，生成真实 Markdown；`assistant.ics` 接受唯一 UID、严格 `YYYY-MM-DDTHH:mm:ssZ`、结束晚于开始的事件，转义与 75 字节 UTF-8 折行，生成 UTC ICS。
- **产出或交付物**：真实 Markdown 待办、UTC ICS 草稿、可用性/冲突清单、行程与预算表、清理风险清单及待用户决定事项；真实日历导入/提醒/邀请/预订/支付只有使用真实可见工具并核对结果后才算完成。
- **依赖与边界**：`assistant.todo` **不创建提醒或调度任务**；`assistant.ics` **不解析自然语言/时区/夏令时、不导入日历、不发邀请、不预订**，`DTSTAMP` 取给定开始时间以保持可复现，只是草稿元数据而非发送时间证据；写文件需显式 `--out ... --allow-write` 且不覆盖；真实出行/会议/清理行动需要当前可见工具、实际账号与原生确认，缺工具就只交付草稿，不编方法名或替用户承诺。
- **对应源码或文档**：[skills/omni-assistant/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-assistant/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-molbio

- **定位一句话**：本地 FASTA DNA/RNA 的 IUPAC 格式、长度、歧义计数与明确分母 GC 统计，仅做基础序列数据 QA。
- **何时加载或触发**：用户提供有权分析的本地 DNA/RNA FASTA，需要检查格式与基础统计（长度、各碱基计数、歧义数、GC 比例）时加载。先确认 DNA 或 RNA、来源、允许读取的文件、是否含隐私/受控数据及所需统计；不把个人/病人基因数据上传或外发。
- **核心工作流**：本地 `molbio.fasta` 接收显式 `text` 与 `alphabet:"dna"|"rna"`；标题以 `>` 开头且第一个 token 为唯一非空 ID，先有标题再有非空序列；忽略空行、裁行端空白、转大写，拒绝内部空格、缺口符号、数字与蛋白字母；DNA 用 `ACGTRYSWKMBDHVN`，RNA 将 T 替换为 U，不自动互换 T/U；最多 1,000,000 字符、10,000 条记录。每条输出 `id,length,counts,ambiguous,gcFractionAll,gcFractionCanonical`：`gcFractionAll=(G+C)/length`（含歧义分母），`gcFractionCanonical=(G+C)/(A+C+G+T或U)`（仅标准碱基分母），纯歧义序列后者为 `null`、前者为 0；歧义符号不按概率拆分，分数为 0–1 不是百分数。格式错、空序列、重复 ID、错误字母表、超限明确失败；如需清洗另列每项变更并获同意。
- **产出或交付物**：每条记录的结构化统计 JSON（标识、长度、各字母计数、歧义、两种 GC 分母口径）及分母/缺失值说明；必要时经显式授权写入新文件。
- **依赖与边界**：仅基础格式与算术，**不推断功能/结构/毒性/致病性/疗效，不优化或设计序列，不代替临床/实验/伦理审查，不把 GC 或图像当科学验证**；不联网、不导入执行外部生物工具、不删除字符使输入“变绿”；输出可能含敏感序列标识，按敏感数据处理；`doctor --test` 仅证明这些本地契约，不是领域/临床/设计验收。
- **对应源码或文档**：[skills/omni-molbio/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-molbio/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

### omni-business

- **定位一句话**：L1 实体/关系、L2 业务共识、L3 问题 SOP 的业务语义建模与一致性检查，以及有来源、可证伪的行动假设。
- **何时加载或触发**：需要梳理实体/关系/指标口径、形成业务问题 SOP、检查声明语义模型的一致性，或做有来源的商业判断/行动假设时加载。先确认决策问题、使用者、时间范围、数据权限、指标单位/粒度/币种与交付位置；不能把示例数据、类比或预测当真实经营事实。
- **核心工作流**：先三层再谈 SQL：**L1 实体结构**列实体、主键/复合键、字段类型/可空、关系基数、事实/维表、来源与物理映射，区分身份与时间粒度；**L2 领域共识**写指标定义、口径/排除、分母/窗口、状态机、负责人、争议，分开已确认与提案；**L3 问题 SOP** 写 `问题 | 输入范围 | 计算步骤 | 去重/空值/时区 | 结果校验 | 证据 | 解释限制`，需查询时先有真实授权的只读连接、方言、表结构与参数，否则停在计划。本地 `business.model` 检查 `<entity, fields{name,type,primary,nullable,unique}, relations{from,to,cardinality}>` 的重复、主键缺失/可空、端点存在、类型一致、关系基数与唯一性；单字段关系要求相应端点独立唯一或为唯一主键，复合主键的单成员不自动唯一（需复合映射，返回 `COMPOSITE_KEY_MAPPING_REQUIRED`），多对多需显式中间实体。决策/创业参谋用 `观察 | 来源 | 假设 | 替代解释 | 最小实验 | 成功/停止阈值 | 成本/时限 | 风险/责任人`。
- **产出或交付物**：L1 模型、L2 共识/争议清单、L3 SOP、`business.model` 的结构化 issues 报告，以及带来源与可证伪阈值的行动假设；有真实查询工具与数据授权时另交付可核对查询结果。
- **依赖与边界**：`business.model` 只检查**声明结构**，不连数据库、不执行 SQL、不验证真实数据唯一性/外键完整性/索引/性能，不证明业务共识或商业成功；真实数据库/对外沟通/付款/发布需实际工具与原生批准；历史文本与经典引用须逐字回源，不编名言、不保证收益或替用户承诺；`doctor --test` 仅证明本地结构契约。
- **对应源码或文档**：[skills/omni-business/SKILL.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/skills/omni-business/SKILL.md) · [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)

## 按任务选技能：场景索引表

| 你的任务场景 | 先看哪个技能 | 可组合的本地操作或说明 |
|---|---|---|
| 方案/架构/技术栈/数据模型选型、权限或不可逆决策、需求有会改方向的关键歧义，想压力测试想法 | `grilling` | 默认先访谈；需求明确、机械改动、查事实、修已定位缺陷时跳过；`/grilling` 仅在支持命令的宿主可用 |
| 复杂工程：多能力组合、并行协作、多个交付物、长任务断点恢复 | `omni-method` + 对应领域技能 | 方法是流程与证据要求，不新增执行器或自动保存 |
| 软件实现、调试、测试、DevOps、CSV/JSON 契约、改动影响与交付回执 | `omni-engineering` | `data.validate`、`data.transform`、`engineering.impact`、`engineering.delivery-check` |
| 游戏概念/GDD/原型/关卡/叙事/引擎/QA/发布、idle 离线收益与成长、构建必测清单 | `omni-game`（叙事可配 `omni-fiction`，素材可配 `omni-code-media`） | `game.balance`、`game.offline`、`game.growth`、`game.build-check`；真实引擎/实机仍需外部条件 |
| 安全事件响应、网络设备/拓扑变更、本地静态逆向、日志指标提取 | `omni-cyber` | `cyber.indicators`；主动测试须有明确授权；无扫描器/调试器 |
| Markdown 文档、演示叙事/图表、标题/引用/交叉链接核验、逐页视觉验收 | `omni-documents`（代码图形/动画转 `omni-code-media`） | `documents.outline`、`documents.audit`；真实 PPTX/DOCX/PDF 另需可用外部工具 |
| 长篇/分支小说设定、人物、时间线、章节账本、连续性/伏笔审读 | `omni-fiction` | `fiction.continuity`、`fiction.thread-check`；不替代文学判断 |
| 查当前事实、读论文、一手来源研究、学习诊断、引用/引文核对 | `omni-research` | `research.evidence`、`research.quote-check`；结构与逐字检查不等于来源真实或研究结论 |
| 风格适配、润色语气、陪伴方式、可撤回的临时风格建议 | `omni-personalization` | `personalization.style-draft` 需明确同意；无隐藏记忆或专用模型 |
| 待办/承诺、会议可用性、旅行规划、清理风险盘点、UTC ICS 草稿 | `omni-assistant` | `assistant.todo`、`assistant.ics`；不自动导入日历、提醒、邀请或预订 |
| DNA/RNA FASTA 基础统计、GC、歧义计数 | `omni-molbio` | `molbio.fasta`；非临床/功能/设计结论 |
| 业务实体/关系、指标口径共识、问题 SOP、有来源的可证伪行动假设 | `omni-business` | `business.model` 只查声明结构；真实数据库需真实连接与授权 |
| 生成/修改二维图片、信息图、中文排版、素材合成、确定性 GIF/MP4 | `omni-code-media` | `media/runner.mjs doctor/render/validate`；需显式准备依赖，不调用生图/视频模型 |
| 完全未知的专业领域或现有技能不覆盖的问题 | 无专用技能；可按人设诚实回退 | 以可靠检索与可见工具形成有限回答，说明缺口，不虚构能力（见 `omni-research` 的未知领域回退） |

## 技能 ≠ 工具 ≠ 模型能力

1. **技能是“怎么做事”的方法**：加载 `omni-documents` 不会生成 PPTX 引擎；加载 `omni-cyber` 不会得到扫描器；加载 `omni-personalization` 不会获得长期记忆；加载 `omni-game` 不会安装游戏引擎。只有能力目录里的 `verified` 本地操作是随包可运行的实际 CLI；它们仍只保证本地输入/输出契约。
2. **工具要实际可见且获授权**：文件、终端、搜索、网络、Office/数据库、引擎、日历、子智能体等，必须已安装、启用、连接正常并向当前 Agent 开放，才可能被调用；技能正文里提到的外部工具或来源配置的名称不是本包自带。
3. **模型能力不会因加载技能而变大**：技能是提示词层面的工作指导，不换模型、不换路由、不增加窗口/推理档位上限、不绕过权限或审批；“全能模式”的选档与保留机制也不证明真实模型表现提升。真实行为验收状态见 [基准、实验与证据口径](Benchmarks-and-Evidence)。
4. **触发是概率性的模型行为**：人设规定“何时应先加载 grilling / 何时按需加载某技能”，但仓库没有硬路由器，也没有公开证据证明所有真实模型都能稳定自动选对技能；最可靠的方式是在请求里点明领域、交付物或直接要求使用某技能。其他能力依赖与目录状态请查 [能力与边界](Capabilities-and-Boundaries)；整体功能说明见 [它能做什么](What-It-Does)；技能计数与来源研究见 [预设与模式](Presets-and-Modes)。

---

继续阅读：[能力与边界 →](Capabilities-and-Boundaries) · [基准、实验与证据口径 →](Benchmarks-and-Evidence) · [返回首页](Home)
