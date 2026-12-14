# 故障排查指南

本页把「全能模式」实际使用中最常遇到的问题按 **症状 → 可能原因 → 检查 → 处理** 组织。内容只依据仓库 `README.md`、`CHANGELOG.md`、`docs/`、各 `scripts/`、`quality.js`、`adaptive.js`、`capabilities/runner.mjs`、`media/README.md` 与 `package.json`（检出 `8975fc7`／`v1.8.1`）。  
**本 Wiki 没有实际执行安装或测试**；DSH 桌面界面没有在仓库中给出具体按钮路径或错误原文的地方，本页会明确写“文档未说明，请收集信息反馈”，不编造命令或报错字符串。通用安装/升级步骤见 [安装、升级与卸载](Installation)，版本矩阵见 [兼容与升级](Compatibility-and-Upgrades)，测试与证据口径见 [验证与开发](Verification-and-Development) 和 [基准、实验与证据口径](Benchmarks-and-Evidence)。

**本页目录**

- [0. 排查前先做这些](#0-排查前先做这些)
- [1. 安装或升级被版本门禁拒绝](#1-安装或升级被版本门禁拒绝)
- [2. 与旧包 @local/dsh-omni-preset 冲突或新包不生效](#2-与旧包-localdsh-omni-preset-冲突或新包不生效)
- [3. 装后看不到「全能模式」](#3-装后看不到全能模式)
- [4. 旧会话没切换新修订／行为没变化](#4-旧会话没切换新修订行为没变化)
- [5. 技能没触发或误触发（含 grilling）](#5-技能没触发或误触发含-grilling)
- [6. 自适应保留／压缩异常或未知模型窗口](#6-自适应保留压缩异常或未知模型窗口)
- [7. npm run verify 或 npm test 失败](#7-npm-run-verify-或-npm-test-失败)
- [8. 媒体／真实渲染测试被阻塞或缺依赖](#8-媒体真实渲染测试被阻塞或缺依赖)
- [9. doctor --test 返回 unsupported](#9-doctor---test-返回-unsupported)
- [10. 本地 CLI 环境、参数与权限错误](#10-本地-cli-环境参数与权限错误)
- [11. 如何收集信息并提交 Issues](#11-如何收集信息并提交-issues)
- [12. 反馈前检查清单](#12-反馈前检查清单)

## 0. 排查前先做这些

1. **确认你面对的是哪一层**：预设没加载（安装/版本/重启问题）、模型没按人设做（提示遵循问题，不一定是安装故障）、技能没被模型选中（触发概率问题）、本地 CLI 报错（输入/schema/权限）、媒体依赖未配置（`BLOCKED`）、测试环境缺开发依赖——处理方式完全不同。
2. **从管理工作区/仓库根目录执行命令**：涉及 `npm run ...` 的命令需在源码检出根目录；涉及本地能力/媒体 CLI 的命令用**实际安装包根的绝对路径**替换 `<包根>`，不要猜作者路径或直接把包管理缓存目录当工作项目。
3. **不改凭据、不绕过审批、不手删 profile**：帮助排查时只做只读检查；权限拒绝是策略结果，不是技术故障。不要为了让命令通过而关闭审批、改全局 `NODE_OPTIONS`、把 `engines` 放宽到未测版本或修改其他插件。
4. **先留证据再重试**：保存完整报错首行/末段、退出码、实际命令、依赖版本；不要在未观察状态前反复重放有副作用的安装/写入。

## 1. 安装或升级被版本门禁拒绝

**症状**：`dsh plugin ... add` 或插件管理器添加固定 tag/TGZ 时报不兼容、版本不满足，或 `npm run verify` 报 Node/DSH 门禁失败。

**可能原因**：
- 当前 DSH 版本不在 `package.json` 的精确枚举内。`v1.8.1` 只接受 `0.2.2-rc.1`、`0.2.2-rc.2`、`0.2.2-rc.3`、`0.2.2-rc.4`、`0.2.2-rc.5`、`0.3.0-rc.1` 六个**确切**版本；历史标签有各自旧门禁（例如 `v1.8.0` 只列前五个）。
- 版本是相邻/未测变体，例如 `0.2.2-rc.4.1`、`0.2.2-rc.6`、`0.3.0-rc.0`、`0.3.0-rc.2`、正式版 `0.2.2`/`0.3.0` 等，均被精确清单拒绝；**没有兼容豁免**。
- Node 低于 `>=24.9.0`。
- 你改过 fork 的清单：`engines.dsh` 必须是**字符串** semver 范围且恰好枚举冻结清单，不能写成数组；`verify-package.mjs` 还会核对 lock 根版本与 `engines` 一致。

**检查**：
- 查看实际安装的 DSH 版本（DSH 安装清单/版本信息）与 `node --version`；对照目标 tag 的 `package.json` 和 [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)。注意 `v1.8.1` 的六个版本里，`0.3.0-rc.1` 只做了加载层核验，不等于完整集成验证。
- 在源码仓库运行 `npm run verify` 时，下面的错误文本来自 [scripts/test-runtime.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/test-runtime.mjs) / `verify-package.mjs`（不是 DSH 安装器自己的文案）：`Current Node does not satisfy the package Node minimum`、`tested <版本> is outside the declared range ...`、`engines.dsh must be a string`、`engines.dsh must enumerate the compatibility census`、`Lock root versions must match the package manifest`。

**处理**：
- 升级/切换到门禁内的 DSH 版本，或安装与当前 DSH 匹配的历史 tag（各自兼容范围见 `docs/compatibility.md`）；不要用豁免/手改 `engines` 强装未列版本。Node 升到 `>=24.9.0`。
- 若使用 fork：先通过隔离环境实测，再按 [自定义](Customization) 同步更新 `package.json`、`package-lock.json`、`scripts/verify-package.mjs` 的冻结清单与兼容文档；只改范围不测试不算支持。
- 若错误消息与上述均不符：文档未说明该安装器报错，请按第 11 节收集完整消息与版本再反馈。历史 `1.7.0-rc.1` CHANGELOG 曾记录数组形式 `engines.dsh` 导致 `Plugin manifest engines.dsh must be a string`，现行 `v1.8.1` 已用字符串，若在现行版本看到它，先确认是否装了旧包/修改过的清单。

## 2. 与旧包 @local/dsh-omni-preset 冲突或新包不生效

**症状**：装了新包但行为像旧版、预设列表异常，或两套都指向「全能模式」/`omni`；只想让 fork 与原版并存却互相覆盖。

**可能原因**：旧本地包 `@local/dsh-omni-preset` 与本包都声明预设 ID `omni`，**不能同时启用**。即使显示名不同，ID 重复仍冲突；仅改显示名不能解决。

**检查**：
- 在 DSH 插件管理器中查看已安装/已启用插件，确认是否同时有 `@local/dsh-omni-preset` 和 `dsh-omni-mode`；回忆是否曾把旧包复制到 profile 其他位置。
- 若为并存 fork：逐项核对包名、`cordis.patch.yml` 的声明行 `preset-omni`、`config.id`、私有 service/alias 名（`omniSmallPruner` 等）与测试自引用是否都改过；还检查两版是否声明了相同的全局工具/服务名。

**处理**：
- 保留旧包源码备份，通过插件管理器**只卸载旧包**，再安装 `dsh-omni-mode`；重启 DSH 引擎，新建会话重新选择「全能模式」。不要手工删除其他插件或整个 profile。
- 想让两个版本同时出现：按 `docs/coexistence.md` / `docs/customization.md` 做一致改名并跑完整验证（含解包消费与原生组合）；仅改显示名不够。若仍不生效，文档未给出更多 UI 级错误说明，请收集插件管理器状态、实际两个包清单与日志。

## 3. 装后看不到「全能模式」

**症状**：插件管理器显示已添加，但在新会话的预设选择里找不到「全能模式」。

**可能原因**：安装后未重启引擎；用的是旧运行会话；装到了非预期 profile（命令示例里的 `web` 只是占位，桌面端应使用应用自己的插件管理器与实际 profile）；版本门禁/安装未真正完成；与其他声明 `omni` 的包冲突；fork 破坏了 `dsh.bundle.patch` 或 `files` 白名单。

**检查**：
- 确认安装目标为 `github:lxy0714/dsh-omni-mode#v1.8.1`（或固定 TGZ），实际 profile 不是照抄示例的 `web`；观察安装命令退出码与插件管理器状态。
- 查看已安装包 `package.json` 是否仍有 `dsh.bundle.patch: "./cordis.patch.yml"`，以及包内 `cordis.patch.yml`、`quality.js`、`adaptive.js`、`pool.js`、`locale/`、`skills/` 是否齐全；预设应显示为 `id: omni`、`name: 全能模式`、`order: 5`。
- 确认旧包已移除、DSH 引擎已重启，并在**新建对话**中查看预设选择。

**处理**：
- 重启 DSH 引擎 → 新建对话 → 选择「全能模式」；不要只在旧对话里找。
- 如仍不可见：仓库文档没有给出 DSH UI 的进一步诊断命令或错误原文；请保留插件管理器状态/日志、DSH 版本、安装方式、实际 profile、loader 报错（如有）与是否改过 fork，按第 11 节反馈。不要通过改其他插件或全局默认模型“强行显示”。

## 4. 旧会话没切换新修订／行为没变化

**症状**：升级或修改源码后，原来的对话仍沿用旧提示/旧组合；或恢复会话后推理档位没有重新被“拉满”。

**可能原因**：
- 正在运行的 Agent 保留其启动时的预设修订；只有重启/恢复时按记录的预设 ID 解析当前定义，而 README 明确要求**重启引擎、新建对话**后选择「全能模式」。
- 推理选档只对 `source === 'startup'` 的全新 Agent 生效；恢复、清空、压缩都会保留原有选择，**特别是用户手动改过的档位优先**。这不是故障。
- 自适应保留按每个会话当前/目标模型重新计算，不是全局固定档位；旧会话的请求头不同，裁剪策略也可能不同。

**检查**：
- 确认 DSH 引擎已重启，且现在使用的是升级后**新建**的对话，而不是仍在运行或旧修订的会话。
- 如果是 fork 修改：确认安装的是修改后目录的绝对路径，且已重启、新建会话；仅改包管理器缓存里的文件会在升级时被覆盖，也可能根本不生效。
- 对推理档位：确认你期望的是“新会话首次初始化”还是“手动选档被保留”；恢复后没有重新拉档是设计行为。测试集成用 `create` 阶段选到 `effort-high`、`resume` 阶段保留手选 `effort-medium` 验证了这一点。

**处理**：
- 重启 DSH 引擎并新建对话；旧数据是否保留由宿主会话/恢复机制决定，本包不修改存档。如新会话仍不正常，记录 DSH 版本、预设 ID、会话是否新建、模型与声明的 reasoning 标签/默认值、日志中 `[全能模式]` 告警。

## 5. 技能没触发或误触发（含 grilling）

**症状**：需要领域方法时模型直接做、没用 `omni-engineering`/`omni-code-media` 等；或者简单任务被反复追问、进入 grilling；`/grilling` 或其他斜杠命令不可用。

**可能原因**：
- 技能是**按需加载的提示性指导**，由模型自行决定是否调用技能工具；仓库没有硬路由器，也未证明所有真实模型都能稳定自动选对技能。工具目录/当前模型/上下文都可能影响加载。
- 人设把 `grilling` 默认用于**需要用户拍板的设计取舍或会改变实现方向的关键歧义**，不是所有任务都访谈。触发边界见下。
- 只有 `grilling` 在文档中明确可由有命令界面的宿主 `/grilling` 调用；其他技能没有各自独立斜杠命令的声明。宿主是否实现 `/grilling`、如何触发仍需看该宿主。
- 安装不完整/外部同名文件导致找不到包内技能；或只把技能复制到 `~/.dsh/skills` 而未正确安装本包。

**检查（grilling 何时不进入）**：
- **预期可能进入**：方案/架构选型、技术栈或依赖替换、数据模型、权限/审批/安全/数据外发边界、破坏性或不可逆操作、交付范围/验收标准、成本与时间权衡，或需求仍有会改变方向的关键歧义；用户也可主动说“拷问我”“压力测试这个决定”。
- **预期不进入**：需求已明确、只需执行既定步骤、机械改动、查证事实、修复已定位缺陷、纯执行/纯读取，以及用户只是要求把技能集成或安装进预设。用户随时可要求跳过或提前结束访谈。
- 检查生效预设是否为 `omni`、是否新建会话、技能目录是否随包可见、是否在请求里明确了领域/方法。对改造过的 fork 检查 `skills/**/*.md` 是否真的打包、`skill-filesystem.customSkillDirs` 是否仍指向包根 `skills`。

**处理**：
- 需要特定方法时**显式点名**（如“使用 omni-code-media 的方法”“按全能模式执行方法处理这项任务”），并说明交付物与约束；这能降低自动路由不确定性，但不保证模型一定遵守。
- 不想访谈就直接说“跳过访谈，按我的方案执行/直接做”；已回答的决策可提醒不要重复问。
- 技能没被列出：重启引擎、新建会话，确认装的是完整包且旧包已移除；包内技能无需复制到 `~/.dsh/skills`。若仍缺失，收集生效预设、可用技能清单、安装包内 `skills/` 实际文件和 DSH 日志反馈；若只是“模型没选它”，也请记录模型/路由与原始请求里是否含技能触发提示，不要直接判断为安装损坏。
- 没有用户级开关可单独关闭某个技能或强制启用全部技能；需要改触发边界只能 fork 后改 persona/skill 并自行验证，见 [自定义](Customization) 与 [领域技能与随包技能参考](Domain-Skills-Reference)。

## 6. 自适应保留／压缩异常或未知模型窗口

**症状**：模型窗口不小的会话却用了很紧的裁剪；切换小窗口模型时输出变短/被裁剪；上下文仍然溢出；手动压缩或恢复后行为异常；日志出现 `[全能模式]` 警告。

**可能原因与预期行为**：

| 观察 | 机制解释 |
|---|---|
| 未知窗口或元数据暂不可用，却采用保守裁剪 | `adaptive.beforeStep` 查询 `resolveModelInfo`（20 秒截止）；失败、取消或 `contextWindow` 无效时 `pending.valid = false`，`chooseTier` 直接选 `small`（8192 字符阈值），不会猜大窗口；告警只输出一次 |
| 切到小窗口模型时似乎过早收紧 | 每步前已有 `pending = 无效`（先保守），拿到目标模型信息后把当前会话容量与目标容量取 `min`；未知目标保持 `small`，所以切换前就会收紧 |
| 恢复/继续会话后仍用旧的档位或没重新选档 | 推理选档只在全新 `startup` Agent 初始化；恢复保留手动选择是预期。保留策略本身每步按会话当前模型元数据重新判断，并缓存最多 60 秒 |
| 空闲时手动压缩，本包似乎没参与裁剪 | `adaptive.pruneSession` 只对 `activeTurns` 中的会话工作；空闲返回 0 条替换，由官方 `compaction-basic` 摘要事务处理，避免写出无效生命周期事件。这是设计，不是失效 |
| 仍有超大固定前缀/单条巨大消息导致溢出 | 自适应只在三档官方工具结果裁剪器间选择；字符数≠token 数，预留 8192 tokens 安全空间不等于无限容量；官方摘要也有阈值与保留比例，系统/工具前缀不可压缩时仍可能失败 |
| 第三方压缩、模型路由/请求改写插件不生效或冲突 | 信息保留的提供者、池、桥接与压缩消费者在预设私有隔离组内，不替换全局服务；全局替换插件可能不作用于本预设。隔离防误覆盖，不等于自动集成 |

**检查**：
- 查日志中的准确告警：
  - `[全能模式] 模型窗口信息暂不可用，采用保守保留档位；未改变模型或推理设置。` → 元数据查询失败/超时/无效或取消后的保守回退；模型与推理设置没被改。
  - `[全能模式] 当前推理档位未出现在能力清单中，保留原选择，避免误降档。` → 当前手选/继承档位不在新能力清单，系统保留。
  - `[全能模式] 推理档位语义未知，保留当前选择，未猜测最高档位。` → 适配器给出的 `effort.name` 有不在识别表中的标签，整个模型放弃猜测。
  - `[全能模式] 无法应用最高推理档位，已保留原模型设置；请检查模型能力或手动选档。` → 初始化查询异常/超时；日志故意不回显供应商错误文本。
- 核对模型元数据：适配器是否声明了 `contextWindow`、`defaultMaxTokens`、可识别的人类可读 `reasoning.efforts[].name` 与有效 `id`；未知标签/缺窗口会走保守路径。模型目录或适配器更新事件（`llm/models-updated`、`llm/adapters-updated`）会清空缓存，下一步重新查询。
- 若你改过源码：对照 [架构与内部机制](Architecture-and-Internals) 的公式与三池参数，确认 `cordis.patch.yml` 的 `isolate`、`config.as`、`inject` 与 `adaptive.js` 的阈值未被改坏；检查是否把 `pool.js` 别名或 `activeTurns` 闸门改掉。
- 观察是否同时启用替换压缩器/路由/请求生命周期的第三方插件；仓库未认证这些组合。

**处理**：
- 未知窗口或档位告警本身不要求 reinstalling：模型/推理设置已被保留，保守裁剪是为避免溢出；修正适配器/模型元数据声明，或在宿主允许的地方手动选档。本包没有文档化的用户级命令可强制指定窗口或档位覆盖。
- 上下文溢出时先减少不可压缩前缀/拆分巨大输入，配合官方压缩；不要把“有自适应保留”当作永不溢出保证。手动压缩走宿主官方入口（`command-compact` 挂载，但仓库未给出用户侧具体按键/命令拼写，按你的 DSH 版本界面为准）。
- 怀疑第三方压缩插件冲突：在隔离环境一次只启用一个做对照，记录两者工具/压缩结果；不要改全局服务来绕过。
- 仍异常：保存告警原文、DSH/插件版本、provider/model 与声明的 reasoning 标签/窗口、是否切模型/恢复/并发选择、已启用的压缩/路由插件与最小复现。

## 7. npm run verify 或 npm test 失败

**先分清在跑哪一层**（源码仓库；安装用户不需要运行测试）：

| 命令 | 实际做什么 | 常见失败点 |
|---|---|---|
| `npm run check` | `check-docs.mjs` → `verify-package.mjs` → `check-claims.mjs` → `build-test-evidence.mjs --check` | 文档缺中英/坏本地链接；清单/门禁/导出/locale/icon/上游 grilling blob 校验；文档数字与实测不符；测试证据清单/哈希/执行记录不符 |
| `npm test` | 29 个 Node 测试文件（核心策略、方法、能力契约、媒体、评测/研究工具等） | 缺开发依赖或 Node 版本；媒体依赖缺失会 `BLOCKED` 跳过（默认 10 项）而非伪造通过；真实功能/契约回归 |
| `npm run test:host` | `node integration.mjs`，真实 DSH 服务 + 模拟推理 | 找不到运行时；子进程超时/断言失败（技能来源/正文、选档、压缩事务、服务泄漏、持久化等） |
| `npm run pack:check` | 打包、白名单、解包，重复消费/CLI/集成/技能诱饵负例 | 环境缺 `npm`/`tar`、目录只读、`files` 漏运行时、解包后技能缺失或外部同名诱饵误补救 |
| `npm run verify` | `check && test && test:host && pack:check` 全链路 | 以上任一失败都会让总命令非零；`npm test` 通过不代表全链路通过 |

**可能原因与检查**：
- **运行时/依赖**：需 Node `>=24.9.0`。先 `npm ci --ignore-scripts` 安装固定开发依赖（`@deepseek-ai/dsh@0.3.0-rc.1`、`yaml@2.8.2`）。若报 `Install development dependencies with npm ci, or set DSH_TEST_BASE to an existing Harness installation package.json.`，说明既没有可解析的开发 DSH，也没有提供 `DSH_TEST_BASE`；若报 `DSH_TEST_BASE must point to an existing package.json`，检查该变量是否指向**实际存在的 package.json 绝对路径**。固定 dev 版本或 `DSH_TEST_BASE` 只影响测试，不代表要装到用户 profile。
- **`check-docs` 失败**：报错通常指出缺双语文本、链接越出仓库或 `Broken local link: 文件 -> url`。修改文档/移动文件后同步修正链接与中英段落；`LICENSE` 必须保留英文 MIT 原文开头；Issue/工作流显示文字也需双语（打包时只查包内页面与内联文档）。
- **`verify-package` 失败**：检查 `package.json` 的 `name`、MIT、`private:true`、`engines` 精确字符串、Node 下限不低于官方、lock 根版本/engines 与清单一致、`repository.url`；检查 JS 语法、机器路径泄漏、YAML 解析零警告、组合 ID 唯一与每个模块可解析/配置通过 `Config`；检查三个导出（根/adaptive/pool）及 locale/icon；检查 grilling 上游 blob 仍为 `d2f09a18e6a6c65c55f1271ba08dfeaf06f0bed3`。依赖都从仓库的 `yaml` 或官方运行时解析。
- **`check-claims` 失败**：它实际运行 `package.json` 的完整测试清单和能力契约测试（为得到基线计数会清掉 `NODE_TEST_CONTEXT`、`OMNI_MEDIA_TOOL_ENV`、`OMNI_MEDIA_TEST_FONT`，避免可选环境改变声明数字），再匹配 README/README.en、docs/verification、release-notes、enhancement-evidence、domain-capabilities 的当前态数字。报 `documented claims disagree with measured counts (repo=<x>, capability=<y>)` 时，先确认测试确实全过、没有因你的改动改变计数；改了真实测试/实现就诚实同步文档与证据，**不要只改数字让门禁变绿却不改实现或测试**。报 `could not read a pass count from the test run` 往往是测试运行器没产出计数或环境异常。
- **`build-test-evidence --check` 失败**：`capabilities/test-evidence.json` 是源码维护记录（当前记录由 `--write` 生成，生成时 packageVersion 1.8.0、Node v24.22.1，287 能力测试全过）。修改本地契约或测试后需维护者重新 `node capabilities/build-test-evidence.mjs --write`（仅在真实通过时；失败、跳过或空执行拒绝刷新）。若异常退出留下生成器锁，文档要求先确认没有生成器在写入，再由维护者处理，不自动抢锁。
- **`npm test` 失败**：看首个失败测试文件名定位类别；媒体相关大量 skip 且标 `BLOCKED` 是未配置真实依赖，不是功能失败（见第 8 节）。若是媒体非阻塞断言失败或安全失败，保留完整 TAP 输出。评测/研究工具宿主测试依赖 `tools/`、`scripts/`，包装漏文件会失败。源码已有 `NODE_TEST_CONTEXT` 陷阱修复：`doctor --test` 与 `check-claims` 会主动删除该变量；你自己跑嵌套测试时也不要设置继承上下文，且不要改全局 `NODE_OPTIONS`。
- **`test:host` 失败**：先看 `create` 或 `resume` 的 stdout/stderr 尾段（日志写到 `.verification/run-*/`，失败时会回显末尾）；`processReport` 可能报 `create worker failed: status=..., signal=..., error=...`、`worker returned an invalid JSON report`、`worker returned an invalid report shape`，也可能是断言失败（如 `bundled <skill> skill must be discoverable`、预设 `broken`、服务泄漏、恢复后档位/事件数不符）。它需要真实 DSH 包和隔离环境，固定推理是 `omni-fixture` 本地模拟，不读真实凭据；不要求联网调用付费模型。若你的平台/文件系统不支持其符号链接/临时目录/超时，文档未保证其他平台通过。
- **`pack:check` 失败**：需要能运行 `npm pack`、`tar -xzf` 并写仓库下 `.verification/`；若目录只读或环境缺工具会失败。还会把测试版拷到内存外的临时目录、为两个技能做“缺失 + 外部同名诱饵”负例；看到 `unexpected release file`、`missing ...` 或解包后技能相关断言，按提示修 `files`/导出/相对路径，而不是删除检查。
- **fork 文档数字滞后**：修改功能或测试后 `check-claims` 报错可能是预期门禁，不是环境坏；同步真实测试、证据记录与文档，再跑完整 `npm run verify`。测试数字和版本记录不要把 `v1.8.1` 写成新重跑结果（CHANGELOG 未公布）。

**处理**：保留首个失败阶段和原始退出码，修复后从 `npm ci --ignore-scripts` / `npm run verify` 重跑；如果你的环境是未验证平台（如 Windows/macOS）且失败在符号链接、打包或集成，按第 11 节反馈环境信息，不把本地环境推论为跨平台缺陷，也不要跳过失败项宣称全过。

## 8. 媒体／真实渲染测试被阻塞或缺依赖

**症状**：`npm test` 里媒体测试显示跳过并带 `BLOCKED`，默认通过数比总数少 10；`media/runner.mjs doctor` 报 `BLOCKED` 或退出码 2；`render` 报依赖/字体/工具链错误；在非 Linux 上原生渲染不可用。

**可能原因**：媒体测试/渲染依赖**从不隐式安装**：未设 `OMNI_MEDIA_TOOL_ENV`、工具环境没有精确锁定的 `@resvg/resvg-js@2.6.2`、未设授权 `OMNI_MEDIA_TEST_FONT`、系统缺 FFmpeg/ffprobe 或缺编码器/过滤器、非 Linux arm64/x64、或 `NODE_OPTIONS`/模块提升导致解析到错误依赖。默认 10 项跳过是环境未配置，不是 mock 通过或功能失败。

**检查**：
- 源码测试跳过文本例如：`BLOCKED no explicit OMNI_MEDIA_TOOL_ENV / 未指定授权媒体工具环境`、`BLOCKED real dependencies: ...`、`BLOCKED no explicit CJK font / 未指定中文字体`、`BLOCKED no OMNI_MEDIA_TEST_FONT; no font claim / 缺少显式测试字体`。
- 按 [media/README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/media/README.md) 显式创建授权工具环境：复制 `media/toolchain/package.json` 与 `package-lock.json` 到独立目录，再在授权联网前提下用 `npm ci --prefix "$ENV" --ignore-scripts --registry=https://registry.npmjs.org` 安装；FFmpeg/ffprobe 由用户另行安装并确认 `ffmpeg -encoders` 含 `libx264`/`aac`、`ffmpeg -filters` 含 `palettegen`/`paletteuse`（具体是否联网/系统包需你另行授权，本包不自动做）。
- 运行 `node <包根>/media/runner.mjs doctor --tool-env <授权工具环境>`（可显式加 `--ffmpeg`、`--ffprobe`）：看 `status`、`blocked[]` 与 `perFormat.{svg,png,gif,mp4}.ready/requires`。格式依赖：**SVG** 需 Node≥24 + resvg；**PNG** 还需 FFmpeg/ffprobe 做独立完整解码与不透明像素核验；**GIF** 还需 `palettegen`/`paletteuse`；**MP4** 还需 `libx264` 与 AAC（有供给音频时）。`doctor` 可能因非必需编码器缺失总体 `status=BLOCKED`/退出 2，但 `perFormat.svg.ready` 仍为真，SVG 仍可渲染。
- 测试环境变量（来自 `media/*.test.mjs`）：`OMNI_MEDIA_TOOL_ENV`、`OMNI_MEDIA_TEST_FONT`、可选的 `OMNI_MEDIA_FFMPEG`、`OMNI_MEDIA_FFPROBE`。例如在 POSIX shell 中设置后再跑 `node --test <包根>/media/render.test.mjs <包根>/media/safety.test.mjs`；Windows 请用你的 shell 语法设置同名变量，平台是否支持另见下条。
- 平台检查：`media/toolchain.mjs` 的原生 resvg 加载器只支持 `linux` 的 `arm64/x64`，其他平台报 `BLOCKED supported native runner targets Linux arm64/x64 / 当前原生运行器支持Linux arm64或x64`；文档实测只在 Linux arm64（proot），不代表 Windows/macOS 或所有 Linux 已验收。
- 其他实际错误文本来源：缺少显式工具环境 `BLOCKED --tool-env is required; setup is explicit / 缺少显式工具环境，请先按说明配置`；工具环境依赖版本不直接锁定会因 `directly pin` 约束被拒；渲染目标缺依赖报 `BLOCKED / 所需格式依赖未就绪: ...`；缺可执行程序会明确 `BLOCKED`（如安全测试断言 `BLOCKED missing executable`）。

**处理**：按 `perFormat` 只准备你需要的格式，安装是显式管理员/用户动作；不把 resvg 加到主包生产依赖、不依赖 profile 的 `node_modules`、全局模块或 sharp 回退，不静默改用其他格式或生图模型。字体必须是授权的真实字体文件与真实 family；项目外字体需绝对路径并声明 `externalAuthorization: true`，不打包第三方字体。`render` 产物需有 `.complete.json` 且通过 `validate`、真的看 `proof/` 图；字体证明图的 `…` 是明示截断不是渲染破损。测试被阻塞时在报告中写清缺的依赖/环境，不报成“渲染已通过”。

## 9. doctor --test 返回 unsupported

**症状**：运行 `node <包根>/capabilities/runner.mjs doctor --test` 退出码为 1，输出中 `evidence.supported: false`、`missingTests` 列出文件，`localContractTests: "unsupported"`。

**可能原因**：**安装包不包含测试文件**（`files` 白名单排除 `*.test.*`、构建/证据脚本），因此安装态无法运行契约测试，这是诚实报告，不是安装损坏，也不影响普通 `doctor`/`status` 或实际 `run`。源码仓库才有这 11 个契约测试文件（`operations`、`runner`、`catalog`、`game-idle`、`engineering-impact`、`documents-audit`、`engineering-delivery`、`game-build-check`、`style-draft`、`research-quotes`、`fiction-threads`；注意 `catalog-native.test.mjs` 与 `build-test-evidence.test.mjs` 在 `npm test` 中但不在这 11 个自检清单内）。

**检查**：
- 确认你运行的是已安装包路径还是源码检出。安装态正常 `doctor`/`status` 仍工作；源码态 `doctor --test` 会启动测试子进程，证据里应有真实命令、退出码、有界日志尾与源码/模块哈希。
- 若源码态也报 unsupported：检查 11 个契约测试文件是否都在 `capabilities/`，是否误把源码目录裁剪或安装成解包后的发布内容。若 `executed:true` 但 `accepted:false`，则是测试真实失败，看 `output` 尾段与 `exitCode`，不是缺文件。
- 不要把普通 `doctor` 的 `installed:true` 当成 Host 已挂载或真实服务验收：输出明确 `hostMounted`、`operationInvoked`、`realServiceAccepted` 等为 `not-checked`；需要完整验证请到源码仓库跑 `npm run verify`（Host 集成仍是模拟推理）。

**处理**：安装用户无需也无法运行 `doctor --test`；做本地操作直接 `run` 或看 `list` 即可。维护者/贡献者在源码仓库安装依赖后运行；若自检失败，检查是否继承 `NODE_TEST_CONTEXT`（脚本已主动清除），并保留 `evidence` JSON 与末尾日志反馈；不要为了变绿删测试或把 `supported` 手工改成 true。

## 10. 本地 CLI 环境、参数与权限错误

**症状**：`node <包根>/capabilities/runner.mjs ...` 或 `node <包根>/media/runner.mjs ...` 失败、写入无效、找不到命令/模块。

**可能原因与检查**：
- **找不到包/模块**：`<包根>` 必须是实际安装目录（以真实可见文件工具或安装位置确认），不是凭记忆的作者工作区；这两个 CLI 只用 Node 内置模块与随包代码，无需 `npm install` 或网络，但需要 Node 可用（整个 DSH 组合下限 `>=24.9.0`；媒体需要 Node≥24）。不要通过设置全局模块路径绕过。
- **能力 CLI 通用参数**：用法是 `list [<id>]`、`doctor [--test]`、`status`、`run <id> (--input <json-file> | --json <json>) [--text] [--out <new-file> --allow-write] [--root <directory>]`。`run` 必须恰好一个 `--input` 或 `--json`；重复/未知选项报 `E_ARGUMENT`；`--text` 仅对实际有 `text` 字段的操作有效（如 `documents.outline`、`assistant.todo`、`assistant.ics`、`data.transform` 的 CSV 输出等），否则 `E_OUTPUT`。`--json` 的敏感内容可能出现在进程列表，优先用授权常规 JSON 文件。
- **能力 CLI 常见错误（stderr JSON `{error:{code,message,path?}}`，退出 1）**：

| 错误码 | 含义／处理 |
|---|---|
| `E_ARGUMENT` | 选项未知/重复/缺值；`run` 未给或同时给 `--input`/`--json`；`--allow-write` 未配 `--out` 等；对照用法修正 |
| `E_OPERATION` | `run`/`list <id>` 的未知操作；用 `list` 查当前实际支持的 id 与完整 schema |
| `E_JSON` | 输入不是合法 JSON；修正输入，不是模型/安装故障 |
| `E_PATH` | `--input` 不是常规文件或不可读/叶符号链接等；给显式授权的普通 JSON 文件 |
| `E_SCOPE` | 路径超出显式 `--root`，或写提交前后输出父目录发生变化；检查 root 是否为授权目录并避免并发替换 |
| `E_AUTHORIZATION` | 指定了 `--out` 却没有 `--allow-write`；显式加标志并确认你确实获准写入该新路径。标志不是授权替代品 |
| `E_LIMIT` | 输入超过 2MiB、输出超过 8MiB，或操作自身上限（字符串/数量/大数等）；拆分或缩小合法输入，不绕过上限 |
| `E_OUTPUT` | 对无 `text` 字段的操作要求 `--text`；去掉 `--text` 看 JSON |
| `E_FILESYSTEM` | 文件系统不支持已验证的硬链接无覆盖提交、读回不一致等；换到支持语义的授权本地文件系统，不覆盖重试 |
| `E_SCHEMA` / `E_DUPLICATE` | 领域输入 schema/语义不合法（如零分母、重复资源/ID）；用 `list <id>` 核对闭集 schema，不删验证规则硬凑通过 |
| `E_INTERNAL` | 未归类的意外异常（或未捕获的系统错误码透出，如目标已存在时的冲突）；保留 stderr、实际命令与输入（脱敏）反馈 |

- **域名检查 `valid:false` 但退出码 0**：结构/业务问题在报告里（`issues`/`issueCounts`/`totalIssues`/`truncated`，报告型操作最多保留前 500 示例，`documents.audit` 前 200，但计数完整），进程正常返回；调用方必须读结果，不能只看退出码。`documents.audit` 的“未解析/脚注/HTML 候选”是需复核提示，不一定是错误，也不应为了消提示随意关开关。
- **写入失败/不覆盖**：默认不写用户文件；写新文件必须 `--out <新路径> --allow-write`，且从不覆盖已有路径；`--root` 只做规范路径防误写，**不是安全沙箱**，不授予额外权限，仍受宿主原有 shell 审批/权限与用户停止权约束。纯 Node fs 不能完全防恶意并发祖先符号链接替换，不要向不可信且可被并发改动的目录写。若宿主拒绝权限，按当前工具规则报告为被拒绝，不换通道绕过。
- **媒体 CLI 参数与输出**：只接受 `doctor|render|validate` 及 `--project`/`--output-root`/`--name`/`--tool-env`/`--ffmpeg`/`--ffprobe`/`--timeout-ms`/`--artifact`；未知/重复/缺值选项直接报错。`render` 要求已存在且获授权的输出根、全新简单目录名；失败/取消只清理本作业有所有权标记的暂存；已有 `.complete.json` 或同名/不完整目录不会被覆盖（重试需要新名称）。缺依赖 `BLOCKED` 见第 8 节。

**处理**：按错误码修正输入/参数/路径；不要把 `--root` 或 `--allow-write` 当提权手段，也不要向不可信目录并发写入。若错误码为 `E_INTERNAL`、`E_FILESYSTEM` 或行为与文档矛盾，保留完整 stderr、命令（含脱敏参数）、Node/OS/包版本与最小输入反馈。

## 11. 如何收集信息并提交 Issues

依据 `README.md`、[SECURITY.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/SECURITY.md) 与 `.github/ISSUE_TEMPLATE/bug_report.yml`，请到 [Issues](https://github.com/lxy0714/dsh-omni-mode/issues) 提交可复现问题。模板要求/建议包含：

| 项目 | 应写清的内容 |
|---|---|
| 版本与环境 | 插件版本（`v1.8.1` 或实际 tag/commit）、DSH 版本与 profile、Node 版本、操作系统与架构、安装方式（GitHub 固定 tag / Release TGZ / 本地目录 / fork）、是否修改过源码、是否重启并新建会话 |
| 最小复现 | 预期行为、实际行为、尽量少的步骤与合成/脱敏输入；涉及技能写明生效预设、模型/路由、原始请求是否点名技能；涉及自适应/选档写清模型声明的能力元数据（provider/model、reasoning effort 名称与 ID、contextWindow、defaultMaxTokens）及是否切换/恢复/并发手选 |
| 涉及范围 | 模板选项：预设行为与授权 / 领域技能与能力目录 / 本地领域操作（`capabilities/runner.mjs`）/ 代码视觉（`media/runner.mjs`）/ 安装与兼容 / 文档 |
| 脱敏错误 | 实际命令与退出码、报错首行和关键尾段、稳定相关的日志；对 CLI 保留 stderr JSON 的 `code`/`message`；对 `npm run verify` 保留首个失败阶段；对 `doctor --test` 保留 evidence 摘要；对媒体保留 `doctor` 的 `status`、`blocked`、`perFormat` 与实际 resvg/FFmpeg/ffprobe 版本、字体是否授权；对保留/选档保留 `[全能模式]` 告警原文 |
| 共存插件 | 是否同时启用旧 `@local/dsh-omni-preset`、其他声明 `omni` 的包、压缩器/模型路由/请求生命周期插件、其他媒体插件；启用/禁用对照结果 |
| 已做检查 | 是否在门禁内 DSH、Node 版本、是否重启引擎、是否新建会话、是否复现于原始未改动包、是否已按文档配置依赖 |

**隐私红线**：绝不提交 API key/token/登录凭据、整个 profile、私人项目文件、原始对话/用户数据、受控基因数据、未脱敏本机路径（如用户名/家目录）、恶意样本或漏洞利用细节。CLI/manifest 可能含本机字体与程序路径，公开前先脱敏。工具审批不是插件代码沙箱；若怀疑安全漏洞，按 `SECURITY.md` **先提交不含敏感细节的说明并请求私下报告渠道**，在渠道建立前不要公开敏感复现材料、凭据或完整日志。上传前自行检查错误文本里是否夹带凭据/端点/源码。

## 12. 反馈前检查清单

- [ ] 已记录插件版本/tag 与是否 fork 改过；核对目标 tag 的 DSH 门禁与 Node `>=24.9.0`；没有用豁免强装未列版本。
- [ ] 已确认旧包 `@local/dsh-omni-preset` 或其他 `omni` 声明未同时启用；若为共存 fork，已改包名/声明 ID/`config.id`/私有别名。
- [ ] 安装后已**重启 DSH 引擎并新建对话**，选择的是「全能模式」；旧运行会话未自动切修订是已知行为。
- [ ] 知道技能是模型按需加载的方法，不是自动执行器；对 grilling 能对照“何时进入/不进入”；已在请求里显式点名所需方法或领域。
- [ ] 对自适应/压缩：已查 `[全能模式]` 告警原文与模型元数据；理解未知窗口保守用 `small`、切模型取较小容量、空闲不写替换、字符≠token 仍可能溢出；没有把手动选档在恢复后保留误判为故障。
- [ ] 源码验证失败：已 `npm ci --ignore-scripts`；Node/DSH 固定依赖满足；失败发生在哪个阶段（check/test/test:host/pack:check）已定位；未删除失败测试/改数字糊弄 `check-claims`；未改全局 `NODE_OPTIONS`。
- [ ] 媒体测试：知道默认未配依赖的 10 项是 `BLOCKED` 跳过；按需显式准备 resvg 2.6.2 / FFmpeg/ffprobe / 授权字体并读 `perFormat`；未要求自动安装或伪造通过。
- [ ] `doctor --test` 在安装态返回 unsupported 已确认为预期；本地 CLI 错误码与实际输入/权限已核对，未绕过 `--root`/`--allow-write`/原生审批。
- [ ] 已准备最小复现、退出码、脱敏日志、共存插件与已尝试步骤；日志和附件已移除凭据、私人路径、源码、对话与其他敏感数据。
- [ ] 若问题依赖本机原始收据/会话或文档未说明的界面行为，已明确标注“文档未说明/无法核实”，没有编造错误字符串或把 CLI 契约当模型能力结论。

---

继续阅读：[常见问题 FAQ →](FAQ) · [兼容与升级 →](Compatibility-and-Upgrades) · [架构与内部机制 →](Architecture-and-Internals) · [返回首页](Home)
