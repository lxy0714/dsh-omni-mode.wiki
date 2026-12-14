# 能力、依赖与边界

「全能模式」改的是**行为与工具子集**：何时追问、如何规划、怎么组合已有能力、何时验证。它**不凭空创造能力**。本页把常见能力按来源拆成“预设能影响的／必须另装插件的／必须账号或宿主配置的”，再给出随包目录、20 个本地操作速查与安全边界。

主要依据：[docs/capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/capabilities.md)、[docs/coexistence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/coexistence.md)、[capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)、[capabilities/catalog.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/catalog.json)、[media/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/media/README.md)、[SECURITY.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/SECURITY.md)。

**本页目录**

- [一、能力来源三层划分](#一能力来源三层划分)
- [二、随包能力目录与四种成熟度](#二随包能力目录与四种成熟度)
- [三、20 个已验证本地操作速查](#三20-个已验证本地操作速查)
- [四、必须显式准备的外部依赖](#四必须显式准备的外部依赖)
- [五、重要边界与不保证事项](#五重要边界与不保证事项)
- [六、安全相关注意](#六安全相关注意)

## 一、能力来源三层划分

### A. 预设本身能影响

| 能力 | 预设实际做了什么 |
|---|---|
| 工作流程 | 把“理解目标 → 按需规划 → 组合能力 → 验证 → 交付”写成人设规则；默认 grilling 决定何时先问 |
| 工具子集 | 通过 `cordis.patch.yml` 选择本预设挂载哪些官方工具（文件、终端、搜索、子代理、计划模式、待办、目标等） |
| 模型选档 | 仅在全新 Agent 启动时，按可识别标签选当前模型的最高推理档位；不换 provider/model |
| 信息保留 | 按声明的模型窗口与输出预留，在三个隔离池中选择官方裁剪策略；保留原生压缩与恢复 |
| 技能 | 随包提供 `grilling`、`omni-method`、`omni-code-media` 与 10 个领域技能；也可在配置中自行加入其他技能目录 |
| 本地领域操作 | 20 个本地 `verified` 操作（Node 内置模块；Markdown 正文核验带固定标准解析器）通过普通终端运行 |
| 代码视觉 | `media/runner.mjs` 用代码生成 SVG/PNG/GIF/MP4；依赖由用户显式准备，缺依赖明确阻塞 |
| 人设与约束 | 质量优先、证据优先、缺证据如实报告、真正歧义先问、不伪造完成、不把模拟当验收 |

### B. 必须另装插件或接入服务

以下能力，预设里写什么都不会凭空出现，必须有对应插件并启用、连接正常、对当前 Agent 可见：

- 上下文压缩／裁剪的**替代实现**（替换核心服务需专项适配）、长期记忆与跨会话召回；
- 模型路由与多供应商接入、视觉／OCR、语音合成与识别；
- 真实浏览器与登录态、会话管理／回滚、通知与 IM；
- Office／数据库文档访问、设备与桌面操控、MCP 桥接与面板；
- 插件市场索引、UI 主题与装饰。

补充要点：

- **纯 UI 插件**需要另外提供工具／操作接口，才会被 Agent 调用。
- **本地领域操作**不注册全局工具，因此不会与其他插件抢工具名；它们仍使用当前终端与宿主权限。
- **代码视觉**是包内自带运行器，但 resvg、FFmpeg/ffprobe 与字体不随包分发；若你同时装其他媒体插件，版本／字体／临时目录各自独立，向同一输出目录并发写入会因不覆盖策略而失败——这是有意的保护。
- **信息保留**的提供者、官方裁剪器池、桥接别名和压缩消费者位于预设私有隔离组，不替换 Host 全局模型或压缩服务。因此全局替换插件可能不作用于本预设；隔离防止意外覆盖，**不等于自动集成**。

### C. 必须账号、凭据或宿主配置

- 任何模型供应商的 API Key 或订阅登录；
- 外部搜索／视觉／TTS 服务额度；
- 数据库连接串、Webhook、机器人凭据、隧道；
- 沙箱、审批策略、权限档位（属于宿主策略）；
- 定时任务调度器、终端形态（TUI／桌面）本身的安装；
- Office/PDF 真实导出、真实网络扫描与授权范围、游戏引擎／真机、日历写入与提醒、语义业务后端、长期记忆等真实外部条件。

## 二、随包能力目录与四种成熟度

`capabilities/catalog.json`（schemaVersion 1）记录：**10 个领域分类、100 套来源配置引用、32 个能力条目**。100 套来源是静态审阅的证据引用，不是 100 个内置技能。各分类均指向对应领域技能与来源引用；操作明细如下：

| 成熟度 | 当前条目数 | 含义 | 不表示 |
|---|---:|---|---|
| `verified` | 20 | 该本地操作契约有独立测试；运行 `doctor --test` 才给出当前验收 | 整个领域已认证、真实账号／服务已验收 |
| `method-only` | 5 | 只有领域方法、模板与验收指导 | 自动执行、已有工具或测试通过 |
| `needs-dependency` | 5 | 需要明确的外部工具、账户或项目环境，尚未在此验收 | 本地已实现或伪造替代 |
| `uncovered` | 2 | 当前未覆盖，需披露缺口、研究或提出可选增强 | 永久自改或假装掌握 |

**32 个条目怎么读**：其中 20 个是下面的本地操作；其余 12 个分别对应方法型条目（`engineering.delivery` 软件工程交付、`game.production` 九类游戏阶段契约、`fiction.longform` 长篇与分支叙事、`research.grounded` 有据研究与教学、`personalization.style` 同意约束的风格适配）、依赖型条目（`cyber.authorized-assessment`、`documents.office`、`media.code`、`assistant.real-world`、`business.database`）与未覆盖条目（`molbio.advanced`、`unknown.grounded-fallback`）。

### 索引与自检命令

```sh
node <包根>/capabilities/runner.mjs list
node <包根>/capabilities/runner.mjs list game.offline
node <包根>/capabilities/runner.mjs doctor
node <包根>/capabilities/runner.mjs status
node <包根>/capabilities/runner.mjs doctor --test
```

- 普通 `doctor`／`status` 检查运行文件与目录，`installed` 只指 CLI；**安装态不等于已挂载 Host 或领域验收**。报告中的 `hostMounted`、`realServiceAccepted` 等没有独立证据时保持 `not-checked`。
- `doctor --test` 只在源码仓库运行 11 个契约测试文件（[capabilities/runtime-files.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/runtime-files.mjs) 的 `CONTRACT_TEST_FILES`），记录真实命令、退出码、有界日志与源码哈希；测试文件不随安装包分发，安装态请求会明确 `unsupported`，但不影响普通 status 与实际 run。
- 测试证据不是签名证明，也不等于 Host 挂载、真实网络／Office／数据库／实机验收；ENOSPC 与异常 link 属**明确模拟的错误回归**，不是实盘磁盘故障或所有文件系统认证。

## 三、20 个已验证本地操作速查

以下操作均支持通过能力 CLI 以 JSON 输入运行；完整、闭合的输入 schema 在目录或 `list` 中，未知字段会被拒绝。所有操作只证明所给输入上的本地契约。

| 操作 ID | 它核对什么 | 重要边界：“不等于” |
|---|---|---|
| `data.validate` | CSV 或 JSON 表的列类型、必填、唯一值、表头与行宽；CSV 保持文本严格校验，JSON 严格类型，空字符串／null 按缺失 | 不推断语义正确，不做外部数据质量认证 |
| `data.transform` | 按显式投影、重命名、严格等值筛选输出 JSON 或 RFC4180 CSV；公式前导字符默认拒绝，显式 `escape` 才加引号；不排序、不推断字段、不求值表达式 | 不是通用电子表格引擎，不执行用户公式 |
| `game.balance` | 单位 HP／伤害／间隔／成本校验，计算 DPS、DPS/cost、正效率比与零输出／阈值问题 | HP 仅校验，不参与生存模型；无护甲、命中、移动、随机或实机反馈，不是完整平衡验收 |
| `game.offline` | 有界整数秒、有理数效率与资源速率／收益上限；完整乘积只取整一次后应用 cap，不结转余数 | 不读游戏存档，不代表真实游戏经济数值 |
| `game.growth` | 有理数倍率的成长曲线，每级从 base 独立计算，显式 floor/ceil/half-up/half-even 取整；大整数以字符串保留并设有界保护 | 不是实机平衡或专业游戏经济认证 |
| `engineering.impact` | 按声明的模块路径、依赖边、测试覆盖与变更路径，反向求影响闭包、挑选候选测试，未知／缺口保守建议 full-suite | **不执行测试**，声明图不证明真实仓库覆盖完整 |
| `engineering.delivery-check` | 限定同一候选摘要与必需回执清单，报告缺失回执、候选不匹配、失败、未跑 | 不读盘、不验签、不跑测试、不部署，也不回显输入摘要 |
| `game.build-check` | 声明目标、构建版本、制品摘要与测试运行；只有匹配当前构建与制品摘要的用例才算满足必测清单 | 不执行引擎构建或真机测试，不上架 |
| `documents.outline` | 由标题、章节、正文与来源生成真实 Markdown 草稿，检查缺失引用 ID／坏 URL，提示无引用章节 | 不是 PPTX／Office/PDF，不证明引用内容真实 |
| `documents.audit` | 用固定版 CommonMark 0.31.2 与 GitHub Slugger 2.0.0 核验所供 Markdown 的结构、引用、锚点、交叉链接及可选资产／标题等；显式报告未解析候选、不受支持的扩展需复核 | 不抓网页、不核实目标文件与文献真伪；是随包解析核验，不是领域认证 |
| `fiction.continuity` | 按声明的实体、事实闭区间与场景断言，报告未知实体、冲突重叠事实、无支撑或不匹配断言 | 不解析正文、不推断年龄、不评判文学质量 |
| `fiction.thread-check` | 按披露顺序匹配伏笔 `setup` 与回收 `payoff`，保留提前／重复事件供复核；开放不算错误 | 不阅读或写入正文、不写记忆、不作文学判断 |
| `research.evidence` | 检查来源／主张 ID 唯一、URL 基础结构与引用覆盖，列出空引用或不存在来源 ID | **不联网**、不核验来源真实性／时效／原文支持或结论真伪 |
| `research.quote-check` | 仅对用户所供片段的起止行逐行逐字比对，区分缺源、越界、行数不符与文字不同；不回显引文与 ID | 不读取原件、不联网、不判断真实性或主张支撑 |
| `personalization.style-draft` | 仅显式 `consent: true` 时生成当前任务／草稿范围的枚举式风格建议与撤回数据；只涉及长度、语气、结构三个封闭维度；`revert` 仅提出恢复建议 | 不读原稿、不收自由提示词、不推断身份、不自动应用、不写记忆 |
| `assistant.todo` | 校验待办 ID、依赖存在／无环、日期有效，提示已完成任务仍有未完成依赖，并生成文本草稿 | 不创建提醒、不调度任务 |
| `assistant.ics` | 校验 UTC 秒级时间、UID 与起止顺序，做 TEXT 转义、75 字节折行，生成 ICS 草稿；DTSTAMP 取给定 start 以保持确定性 | 不解析时区／夏令时／自然语言，不导入日历、不邀请、不预约；草稿不是发送时间证据 |
| `cyber.indicators` | 从给定文本提取规范化 IPv4 与 64 位十六进制 SHA-256 并去重排序 | 不扫描、不连接、不查 DNS／威胁情报、不判恶意或归因、不验证日志真实性 |
| `molbio.fasta` | 校验 DNA/RNA 分开的 IUPAC 字母表，统计每条记录长度、碱基计数、歧义与两种 GC 分母；限制记录数 | **非临床、功能、结构、毒性、设计或实验验证**；不概率分配歧义 |
| `business.model` | 检查声明的实体字段、主键／可空／唯一、关系端点类型与基数、重复定义等结构一致性 | 不连数据库、不执行 SQL、不证明真实数据完整性；多对多需显式中间实体 |

**统一 I/O 约束**：默认 stdout 返回 JSON；`--text` 只对有 `text` 字段的操作输出原始文档／CSV。`run` 需要 `--input` 或 `--json` 二选一；默认不写用户文件，写入需要 `--out <新路径> --allow-write`，永不覆盖已有路径，使用同目录独占临时文件、同步写入与不替换硬链接提交，再删除临时并读回；不支持所需硬链接语义的文件系统会 fail closed。输入不超过 2 MiB、须为普通文件且拒绝末端符号链接；结果不超过 8 MiB。报告保留前 500 条示例（`documents.audit` 前 200 条），以 `totalIssues`／`issueCounts`／`truncated` 说明完整计数。错误以 stderr JSON 返回且退出 1；业务校验发现 `valid:false`／issues 时进程可能仍退出 0，**调用方必须读取结果，不能只看退出码**。

## 四、必须显式准备的外部依赖

按 [docs/capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/capabilities.md) 与 [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md)，新增内容按真实依赖分三档：

### 1. 无需额外依赖

- 20 个本地操作：只用 Node 内置能力；文档核验随包带固定版本 CommonMark 与 GitHub Slugger（约 0.4 MB 源码与许可），只在文档工作进程加载，不常驻 Host。
- 能力目录查询、Markdown 大纲、依赖待办与 UTC 日历草稿等本地命令。
- 注意：仍需要 Node 运行时、可见终端与对输入／输出路径的合法访问权限。

### 2. 需要用户显式准备：代码视觉

| 依赖 | 要求 | 缺失时 |
|---|---|---|
| Node.js | 包整体 `>=24.9.0`；代码视觉文档亦写 Node 24+ | 明确报错／阻塞 |
| `@resvg/resvg-js` | 固定 `2.6.2`（MPL-2.0），安装在用户授权的独立工具环境；从 `media/toolchain/package.json` 与锁文件准备，不从主包或全局隐式解析 | SVG 及后续格式需要它；缺依赖明确 `BLOCKED` |
| FFmpeg／ffprobe | 用户系统提供；按需包含 palettegen/paletteuse、libx264、AAC 等；系统包可能较大，许可以本地构建为准 | PNG 的独立完整解码验证及 GIF/MP4 等受影响，阻塞不静默替换格式 |
| 字体 | 用户显式提供本地字体路径与真实字体族；项目内字体做包含性校验，项目外字体须绝对路径并声明 `externalAuthorization: true`；预设不复制、不分发字体 | 不能用未授权字体；缺字体／覆盖不足需处理或阻塞 |
| 素材 | 有用户提供或明确授权素材优先使用；否则从零代码制作；只接受项目内 PNG/JPEG/GIF 位图，记录来源与许可 | 缺失或未知资源失败；不抓外链素材 |
| 音频决策 | 视频音轨未明确时先询问；已明确不重复；`provided` 需授权项目内音频并只用于 MP4；GIF 无音轨 | 未明确不等于同意静音；缺音频／依赖则阻塞 |

**不要把 resvg、FFmpeg/ffprobe、字体或媒体环境写进根 npm 生产依赖或 profile 依赖**；工具环境与系统软件是用户选择的外部条件。

### 3. 需要真实外部条件（非本地伪造）

Office/PDF 真实导出、数据库连接、真实网络扫描、游戏引擎／真机、日历写入与提醒、TTS／视觉服务、语义业务后端、长期记忆等，在目录中标为 `needs-dependency` 或 `uncovered`。相应领域技能只提供方法、模板与验收指导；需要真实完成时，必须由你安装、启用并授权相应插件／服务／账号，或如实报告不能完成。

## 五、重要边界与不保证事项

1. **工具可见性**：工具必须实际安装、启用并向当前 Agent 开放；插件目录里有名字不等于已安装、已授权或已经验收。
2. **不绕过授权**：不绕过登录、工具确认、审批、用户停止／取消、计划模式或各工具使用条件；“质量优先”不授权无关消费、数据外传、无差别文件访问或破坏性操作。
3. **能力与技能的区别**：`grilling`、`omni-method`、领域技能只是模型遵循的方法与约束，不是自动执行器或权限提升；按需加载不是强制自动加载，也不保证每次都会加载。
4. **`verified` 不是专业认证**：本地契约测试只证明受控输入下的行为；引用结构通过不等于来源真实，提取 IP 不等于扫描或归因，FASTA 统计不是临床／功能结论，Markdown 不是 PPTX，ICS 草稿不等于已预约成功。
5. **模型能力依赖声明的元数据**：推理档位与容量决策依赖模型声明；未知数据回退且不编造支持。推理档位 ID 属适配器私有值；不换供应商或模型；提高档位不等于提高模型本体上限。
6. **不保证上下文永不溢出**：字符不等于 token；不可压缩的固定前缀或单个巨大消息仍可能超限；容量元数据缺失、窗口过小也可能令压缩失败。
7. **不承诺普遍的模型／平台／第三方插件兼容**：替换压缩器、模型路由与请求生命周期的插件尤其需要单独适配；没有逐一验证全部组合。已验证平台范围见 [兼容与升级](Compatibility-and-Upgrades)。
8. **不承诺真实模型行为已提升**：工程测试、CLI 契约验收与真实模型行为验收是不同层次；仓库保留“整体行为验收未通过／未证明提升”的记录，详见 [验证与开发](Verification-and-Development)。
9. **模拟≠验收**：确定性模拟适配器、静态检查、故障 mock、代理自报不能冒充真实供应商效果、实盘磁盘故障、真机或长期负载验收。

## 六、安全相关注意

以下摘自 [SECURITY.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/SECURITY.md)、[docs/coexistence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/coexistence.md) 与各运行器说明，采用前请读原文件。

| 主题 | 需要注意的事实 |
|---|---|
| 插件代码权限 | 本插件在 DSH Host 中执行普通插件代码；**工具审批不等于插件代码沙箱**。审查源码，在不熟悉的改动上先用隔离环境 |
| 凭据与遥测 | 插件本身不需要额外 API key，不采集遥测，不读取作者凭据；它使用宿主提供的元数据和服务。但 Agent 执行的任务仍可能调用你配置的外部模型或工具 |
| 权限与停止 | 保留平台权限、登录要求、用户停止与取消、计划模式及工具级授权；“质量优先”不授权无关消费、外传或破坏性操作 |
| 本地 CLI 的 `--root` | 规范路径防误写限制，**不是安全沙箱**；不向不可信、可并发改动的目录写入。CLI 不授予额外文件权限，遵守宿主审批与停止权 |
| 输入／命令行秘密 | `--json` 参数可能出现在进程列表；敏感输入优先 `--input` 读取已授权普通文件，并先取得读取授权 |
| 代码视觉场景 | 场景源码是经审查的 JavaScript，在自有子进程中运行，**不是沙箱**，不能导入 DSH Host；只运行按现有 shell 策略获准的源码，不执行未信任下载代码。渲染器的 SVG／资源上限不是任意 JS 的安全边界；取消／超时清理只覆盖正常后代，不能保证阻止恶意源码主动逃逸进程组 |
| 文档核验工作进程 | 5 秒、96 MiB V8 old-space、8 MiB 输出的工作进程限制是受控资源边界，不是安全沙箱、总 RSS 保证或签名证明；不抓网页、不核实目标文件或文献真伪 |
| 输出与并发 | 本地 CLI 输出采用独占临时文件、no-replace 硬链接提交与读回，永不覆盖已有路径；代码视觉并发写同一输出目录会失败，这是保护不是 bug；硬链接语义不可验证时 fail closed |
| 字体／素材授权 | 项目内字体与素材做包含性检查；项目外字体须绝对路径并显式 `externalAuthorization: true`。预设不复制、不分发第三方字体／图片／音频；可读不代表可再分发 |
| 敏感反馈 | 不要在公开 Issues 提交秘密、私人项目、原始对话日志或漏洞凭据。疑似漏洞先提交**不含敏感细节**的说明并请求私下报告渠道；渠道建立前不要公开敏感复现材料 |
| 兼容豁免 | 支持范围仅限文档明确验证的 DSH 版本；不要用豁免强装未测版本，兼容豁免不是安全修复 |

**仓库出处**

- [docs/capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/capabilities.md) — 三层能力来源
- [docs/coexistence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/coexistence.md) — 共存、隔离与输出保护
- [capabilities/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/README.md) — 目录、成熟度、操作输入与 I/O 细则
- [media/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/media/README.md) — 代码视觉依赖、格式、上限与安全模型
- [SECURITY.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/SECURITY.md) — 安全与漏洞反馈边界
- [THIRD_PARTY_NOTICES.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/THIRD_PARTY_NOTICES.md) — 第三方组件、字体与许可提示

---

继续阅读：[自定义 →](Customization) · [验证与开发 →](Verification-and-Development) · [预设与模式 →](Presets-and-Modes)
