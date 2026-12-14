# 兼容与升级：精确版本、验证程度与回退

「全能模式」对 DSH 采用**精确枚举的兼容门禁**：只列经过核验的版本，拒绝相邻未测变体，不使用兼容豁免。本页把当前兼容矩阵、`0.3.0-rc.1` 的实际验证程度、历史版本门禁、升级／回滚方法、常见陷阱和版本里程碑集中说明。依据：[package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)、[CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)、[docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)、[scripts/verify-package.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/verify-package.mjs)、[README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md) 与 [docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md)。

**本页目录**

- [当前兼容矩阵（v1.8.1）](#当前兼容矩阵v181)
- [`0.3.0-rc.1` 到底验证到什么程度](#030-rc1-到底验证到什么程度)
- [精确门禁如何实现](#精确门禁如何实现)
- [历史版本的门禁与标签](#历史版本的门禁与标签)
- [版本里程碑](#版本里程碑)
- [升级步骤与注意](#升级步骤与注意)
- [回滚与卸载](#回滚与卸载)
- [常见兼容性陷阱](#常见兼容性陷阱)
- [文档口径差异记录](#文档口径差异记录)

## 当前兼容矩阵（v1.8.1）

`v1.8.1` 的 `package.json` 中 `engines.dsh` 为：

```text
0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.4 || 0.2.2-rc.5 || 0.3.0-rc.1
```

| 组件 | 当前范围／事实 | 证据口径 |
|---|---|---|
| 包版本 | `dsh-omni-mode@1.8.1`；`private: true`，仅 GitHub／Release 分发 | [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)、[package-lock.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package-lock.json) |
| DSH 前五版 | `0.2.2-rc.1`、`0.2.2-rc.2`、`0.2.2-rc.3`、`0.2.2-rc.4`、`0.2.2-rc.5` | 文档记录：隔离原生 Host 集成（使用模拟推理）；`v1.8.0` 文档还记录五版通过隔离 Host 创建／跨进程续接与解包消费检查 |
| DSH 第六版 | `0.3.0-rc.1` | **仅加载层核验**：`cordis.patch.yml` 引用的 29 个宿主模块仍存在；未在该版重跑完整集成矩阵。见下节 |
| Node.js | `>=24.9.0`；文档记录本机实测 `24.22.1`；CI 为 Node `24.9.0` 与 `24` | [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)、[.github/workflows/ci.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/ci.yml) |
| 开发依赖 | `@deepseek-ai/dsh@0.3.0-rc.1`、`yaml@2.8.2`；只用于开发测试，不打进插件 | [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)、CHANGELOG 1.8.1 |
| 平台 | 本机 Android／Ubuntu 与 GitHub Ubuntu/Node24 CI；真实代码视觉渲染只在 Linux arm64 实测；其他平台不作已验证承诺 | [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)、[VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) |
| 模型 | 推理档位与容量决策依赖模型声明的元数据；未知标签／未知窗口回退，不编造支持；推理档位 ID 是适配器私有值 | [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)、[quality.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/quality.js) |
| 第三方插件 | 已安装、启用、连接且可见的普通工具可按需调用；没有逐一验证全部组合；替换压缩／路由／请求生命周期的插件需单独适配 | [docs/coexistence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/coexistence.md) |
| 桌面／更新器／三维 | 桌面应用实机 UI、Windows 打包更新、其他系统、长期负载、突然断电、三维渲染等未验证 | [CHANGELOG.md — 1.7.0](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)、[docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md) |

## `0.3.0-rc.1` 到底验证到什么程度

这是 `v1.8.1` 最重要的口径差异，CHANGELOG、README、兼容文档与验证脚本注释都反复强调：

- **做了**：核实 `cordis.patch.yml` 引用的 **29 个宿主模块**在 DSH `0.3.0-rc.1` 中全部仍然存在（加载层）；开发依赖与 lock 同步到 `@deepseek-ai/dsh@0.3.0-rc.1`，包清单枚举增加该版本，兼容校验脚本的冻结清单同步更新。
- **没有在该版重跑**：预设激活、技能逐字加载（文档称“11 个技能逐字加载”，见 [预设与模式](Presets-and-Modes) 的计数说明；仓库实际为 13 个技能目录）、推理选档、自适应切换、手动压缩事务、服务隔离、独立进程恢复等完整集成矩阵。
- **结论**：按本项目既有标准，这**不构成“已验证兼容”**；README 与兼容文档要求长期使用前自行按 [VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) 清单在该版本上复跑。完整集成通过后，维护者才应把该行更新为“已运行完整集成”，并同步文档与校验脚本。
- **没有改动的边界**：`v1.8.1` 未改 `omni` 预设 ID、功能、权限边界与外发边界；它是一次兼容门禁与开发依赖更新，不是新功能版。
- **不要过度宣传**：不能把“六个确切版本被接受”说成“六版都跑过完整集成”；准确说法是前五版有隔离原生 Host 集成记录（模拟推理），第六版仅加载层核验。

## 精确门禁如何实现

- `engines.dsh` 必须是 **semver 字符串**（不是数组）。历史上写成数组曾导致 `Plugin manifest engines.dsh must be a string`；验证脚本也改为按 semver 语义判断，而非字符串相等。
- 当前采用显式 `||` 枚举六个确切版本，而不是连续区间。原因是连续范围可能同时接受未测试的嵌套预发布／相邻变体（如 `0.3.0-rc.0`、`0.3.0-rc.2`、`0.2.2-rc.4.1` 等）。
- [scripts/verify-package.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/verify-package.mjs) 冻结清单 `compatibleDsh` 包含六版，并要求 `manifest.engines.dsh` 精确等于其 `join(' || ')`；逐一验证这些版本被接受，同时验证下列版本被拒绝且 `exempted === false`：`0.2.1-rc.5`、`0.2.2-alpha.3`、`0.2.2-rc.0`、`0.2.2-rc.1.1`、`0.2.2-rc.4.1`、`0.2.2-rc.5.1`、`0.2.2-rc.6`、`0.2.2`、`0.2.3-rc.1`、`0.3.0-rc.0`、`0.3.0-rc.2`、`0.3.0`。
- 脚本还验证当前测试使用的官方 DSH 版本落在声明范围内、CLI 与 app-boot 版本一致，以及根锁文件版本与 `engines` 元数据匹配。它测试的是**当前开发依赖这一个实际版本**的安装与模块引用，不代表其余被枚举版本也在该次运行中全部重测。
- 对未列出版本，宿主会拒绝安装；本项目**不使用兼容豁免**，也不要手工改缓存或强装。新增宿主版本的正确流程是先在隔离环境实测，再更新冻结核对清单、开发依赖／lock、兼容文档与 CHANGELOG。

## 历史版本的门禁与标签

历史标签不被改写；旧版本只包含它发布时的功能与门禁。下列为文档明确的版本差异：

| 版本／标签 | DSH 门禁（当时） | 说明 |
|---|---|---|
| `v1.8.1` | 六版：`0.2.2-rc.1`–`rc.5` + `0.3.0-rc.1` | 当前包版本；第六版仅加载层核验；功能沿用 1.8.0 |
| `v1.8.0` | 五版：`0.2.2-rc.1`–`rc.5` | 历史标签保留原五版门禁，不含 `0.3.0-rc.1`；阶段 B／C 功能基线 |
| `v1.7.0` | 原 `0.2.2-rc.1`–`rc.3` | 历史标签保留原门禁；转正时文档记录三版各自隔离安装并跑通完整原生集成，均 `result: PASS`、`serviceLeaks: 0`；保留已知 40 题限制 |
| `v1.7.0-rc.1` | 语义范围 `>=0.2.2-rc.1 <=0.2.2-rc.2` | 实验预发布；历史标签保留；不是当前门禁建议 |
| 更早的 `v1.5.0` 等 | 各自发行时的范围／门禁 | 文档只说明旧版本可从历史标签安装，但须回到各版本自己的宿主兼容范围；不要把当前六版表套用到旧 tag |

**回滚时要特别核对**：`v1.8.0` 与更早版本的清单不接受 `0.3.0-rc.1`（或当时更新的版本）。如果你当前在 `0.3.0-rc.1` 上使用 `v1.8.1`，不能假设直接把本插件换成 `v1.8.0` 就能安装——要么同时使用该旧版本支持的 DSH 宿主，要么留在当前版本并按验证清单自行复核；不要为了回滚而篡改兼容门禁或强制安装。

## 版本里程碑

下表只列 CHANGELOG 明确记录的重要版本，不将每个提交或未发布研究阶段当成正式版：

| 版本 | 状态 | 关键里程碑 |
|---|---|---|
| `1.0.0` | 早期本地预设 | 引入跨项目规划、能力发现、执行、验证与交付规则 |
| `1.1.0` | 本地质量优先 | 增加能力感知推理选档初始化、更大的信息保留设置与失败保护 |
| `1.2.0` | 本地兼容加固 | 增加精确宿主门禁、容量感知保留、服务隔离与原生压缩／恢复；保护空闲裁剪的持久生命周期 |
| `1.3.0` | 首次公开 GitHub 发行 | 使用 `dsh-omni-mode` 包名，保留 `omni` 与中文显示名；MIT、归属、文档与修改指南、发行包检查、解包回归、CI 与 Release；仅 GitHub／Release、禁止误发 npm |
| `1.3.1` | 完整双语文档 | 补齐用户文档、贡献、安全、许可证、Issue 模板、工作流显示文字与发行说明；运行时行为未改 |
| `1.4.0` | 内置 grilling | 随包分发 Matt Pocock 的 MIT `grilling`，固定提交、保留原文／许可／校验；通过官方 `skill-filesystem` 与 `tool-skill` 接入，无需复制到 home |
| `1.5.0` | 默认启用 grilling | 人设要求在设计取舍或会改变实现方向的关键歧义时先访谈，纯执行任务不访谈；可随时跳过 |
| `1.6.0-dev.1` | 开发版（非正式发行） | 增加按需加载的 `omni-method` 执行方法；同一包与预设，不改选档、保留与 grilling 原文 |
| `1.7.0-rc.1` | 实验性预发布 | 十个按需领域技能与 `omni-code-media`、能力索引、11 个本地操作、代码视觉链路与分类研究；**未宣布验收通过**；记录 40 题旧版 38／新版 34 等限制 |
| `1.7.0` | 正式版（历史） | 由 rc.1 转正，功能范围不变；门禁扩到 `0.2.2-rc.1`–`rc.3` 三版完整原生集成；已知 40 题限制保留；渲染测试计数更正为实测 23 项；正式版不表示行为门槛已达成 |
| `1.8.0` | 正式版（功能基线） | 阶段 B／C：同一 `omni` 预设，20 个本地操作、32 个目录条目；新增精确游戏算术、声明图影响、标准 Markdown 核验、交付回执、构建清单、伏笔账本、引文位置、可撤回风格建议；门禁五版；文档记录默认 614／共 624 项通过（含 287 项能力契约），配置媒体依赖后 624 项全过与 23 项真实渲染通过 |
| `1.8.1` | 当前正式版 | 兼容门禁追加 `0.3.0-rc.1`（仅加载层核验）、开发依赖与 lock 同步至该版、验证脚本冻结清单更新；功能、预设 ID、权限与外发边界未改；历史标签不改写；Node 下限仍 `>=24.9.0` |

CHANGELOG 还记录了若干“未发布”研究、评测账目更正与防回归条目，它们不是正式版本号，本表不将其冒充发行版。完整原文见 [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)。

## 升级步骤与注意

1. **先备份**自己改过的源码、fork、本地预设配置与必要回滚记录；不要依赖包管理器缓存或模糊记忆。文档建议记录当前 profile 依赖与预设包来源、备份旧源码、记录仓库提交；[docs/migration-rollback.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/migration-rollback.md) 的具体 `/root/...` 路径只是某台机器的历史示例，不要照抄。
2. **查目标版本门禁与说明**：阅读对应 tag 的 [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md)、[Releases](https://github.com/lxy0714/dsh-omni-mode/releases) 与该版本自己的兼容文档；不要用当前版本文档替旧版本作保证。
3. **通过插件管理器移除旧版本，再安装固定新版本**（GitHub 固定 tag 或对应 TGZ／已备份源码目录）。若从旧本地包迁移，先移除 `@local/dsh-omni-preset`；同一 `omni` ID 不能两包同时启用。
4. **重启 DSH 引擎，新建对话，重新选择「全能模式」**。正在运行的 Agent 保留其原修订；不要指望旧会话热切换或自动套用新定义。文档说明重启／恢复按记录的预设 ID 加载当前定义，但升级后的行为验证应使用新会话。
5. **验证升级生效**：确认预设列表只有一个 `omni`、显示名「全能模式」；目标版本涉及技能／新操作时，按对应文档验证技能发现、CLI、媒体环境与宿主功能。自动化验证以 `npm run verify` 与 Actions 实际结果为准；本 Wiki 不声称当前 HEAD 已通过云端或本地验证。
6. **不要扩大兼容范围**：如果目标版本不接受当前 DSH，升级／降级都会被门禁拒绝是预期行为；应当换到匹配的宿主或选择匹配的包版本，而不是强制豁免。

## 回滚与卸载

### 回滚

- 回滚目标是**回到之前可用的固定版本**：移除当前包，安装历史 tag／TGZ（或恢复备份的源码目录），重启引擎并新建对话。必须满足**目标版本自己的** DSH 兼容范围；参见上文“历史版本的门禁”。
- `v1.7.0`、`v1.8.0` 等历史标签未被改写；安装旧 tag 不会自动带上新版本的功能、修复或新门禁。`docs/migration-rollback.md` 记录的 `@local/dsh-omni-preset@1.2.0` 回滚基线是特定机器迁移前状态，不是当前通用回滚目标。
- 不要删除 profile 其他设置、会话、无关插件或用户数据；回滚不是清空工作环境。删除任何目录前确认绝对路径。若你使用了代码视觉，用户自行准备的 resvg 环境、FFmpeg/ffprobe 与字体是外部依赖，回滚插件不会自动移除它们，按需单独处理。

### 卸载

- 使用插件管理器移除 `dsh-omni-mode`（或按安装来源使用对应 CLI 说明符）；只移除本插件，保留会话与其他插件数据；重启引擎。
- 如果使用旧本地包与新包迁移，不要在未确认旧包是否仍声明 `omni` 的情况下同时保留两者；只卸载你确实不再需要的包。

## 常见兼容性陷阱

| 陷阱 | 正确理解 |
|---|---|
| “DSH 版本是个范围，差不多新一点也能装” | 当前是精确枚举；`0.2.2`、`0.2.3-rc.1`、`0.2.2-rc.6`、`0.3.0-rc.0`、`0.3.0-rc.2`、`0.3.0` 等都会被拒绝。未测新版本可能改变生命周期、会话或组合接口 |
| “0.3.0-rc.1 也在清单里，所以六版都完整验证了” | 只有前五版有隔离原生 Host 集成记录；`0.3.0-rc.1` 仅核对 29 个宿主模块存在（加载层），完整集成矩阵未重跑，按项目标准不算“已验证兼容” |
| “用兼容豁免或改 `engines.dsh` 就能用新 DSH” | 文档明确不使用豁免；兼容豁免不是安全修复。新增宿主版本必须先隔离实测，再按流程更新门禁 |
| “把 `engines.dsh` 写成数组或连续范围更简单” | Harness 要求它是**字符串**并按 `includePrerelease` 解析；数组曾直接安装报错。连续范围会误收未测预发布变体，验证脚本要求精确冻结清单 |
| “装完／改完代码，当前聊天就会用新版” | 既有运行会话保留启动时的修订；README 要求重启引擎并新建对话。正在运行的 Agent 不会自动切修订；升级后不要用旧会话下结论 |
| “模型元数据未知也能选出最高档位／大窗口” | 推理标签语义未知或任一标签不认识时保留原设置；容量未知或待切换无效时回退 small 保守档位；不编造支持 |
| “用户手选会被初始化覆盖” | 只对全新启动尝试选档；恢复、清空、压缩不重设；查询期间用户手改选择会检测到 `selection-changed` 并保留用户选择；用户之后手选优先 |
| “装了全局替换压缩器的插件，这个预设也一定自动用它” | 保留提供者、官方池、桥接与压缩消费者在预设私有隔离组；全局替换可能不作用于本预设；隔离防止意外覆盖，不等于自动集成。替换核心服务插件需专项测试 |
| “纯 UI 插件或目录里写了名字就等于可用” | 工具必须安装、启用、连接并可见；纯 UI 插件要有工具／操作接口；目录条目区分 `verified`、`needs-dependency`、`method-only`、`uncovered` |
| “渲染依赖会随预设自动装好／到哪都能渲染” | resvg 2.6.2、FFmpeg/ffprobe、字体由用户显式准备和授权；缺依赖阻塞；真实渲染仅在 Linux arm64 实测，其他平台未验证 |
| “1.8.1 是功能新版，应该包含新的操作或技能” | 1.8.1 仅兼容门禁、开发依赖与 lock 更新；功能、ID、权限与外发边界未改，功能基线仍是 1.8.0 |
| “旧版本文档里的门禁／路径／测试数也适用于当前” | 以当前 package.json、最新 CHANGELOG 与对应版本的 Release 材料为准；历史标签保留各自的门禁与内容，不被新版文档回写 |

## 文档口径差异记录

本 Wiki 核对仓库时发现以下版本／文档同步现象，使用时请以较新的 CHANGELOG／兼容性说明为准，并避免在贡献材料中继续放大：

1. [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json) 已是 `1.8.1`，[CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md) 最新条目是 `1.8.1`；[README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md) 的安装段已写 `v1.8.1` 与六版，但“当前更新状态”仍写 `v1.8.0`／20 操作等 1.8.0 状态（功能确实未变）；[README.en.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.en.md) 同样保留旧状态段。
2. [docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md) 标题与发行门禁标记仍是 `v1.8.0`；而 [.github/workflows/release.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/release.yml) 要求输入 tag 与 `package.json` 版本一致，且发行说明中存在唯一的 `<!-- dsh-release: ready ${TAG} -->` 标记。若维护者用该工作流发布 `v1.8.1`，当前快照下需要先同步发行说明与标记；本 Wiki 不推断线上 Release 实际发布方式或附件。
3. [VERIFICATION.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/VERIFICATION.md) 仍写 263 项仓库测试、64 项领域能力契约、23 项渲染与三版 DSH 旧口径；[docs/verification.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/verification.md) 顶部已标 `v1.8.0` 为 614／624（含 287 项能力契约）并说明下方为 1.7 历史。`v1.8.1` CHANGELOG 未给出新重跑测试数字。
4. [verification-report.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/verification-report.json) 仍标 `1.3.1` 与旧基线；[capabilities/test-evidence.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/test-evidence.json) 生成于 `1.8.0`。它们是历史／生成时记录，不等于 `1.8.1` 的实测。
5. [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md) 与 [README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md) 的安装段已更新到 `v1.8.1`，但 [docs/capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/capabilities.md) 部分段落仍是旧口径：中文技能表只写 `grilling`、本地操作仍写“11 个本地领域操作”／“11 operations”。较新的 [docs/domain-capabilities.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/domain-capabilities.md) 与 `capabilities/catalog.json` 已更新为 10 个领域方法、`omni-method`、`omni-code-media` 与 20 个本地操作。本 Wiki 以 `v1.8.1` 所继承的 `v1.8.0` 功能基线（20 操作）与仓库实际 13 个技能目录为准。
6. 文档中“11 个技能／11 个专业技能”与仓库实际 `skills/` 的 13 个目录、集成代码中的 `specialistSkills` 长度 11 并非同一口径；详见 [预设与模式](Presets-and-Modes) 的说明。

**仓库出处**

- [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md) — 1.8.1 纳入口径与所有版本记录
- [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md) — 当前兼容矩阵与保留限制
- [scripts/verify-package.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/verify-package.mjs) — 冻结枚举与拒绝项
- [README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md) / [docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md) — 安装、版本状态与发行说明
- [docs/migration-rollback.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/migration-rollback.md) — 历史备份、迁移与回滚方法（路径为特定机器示例）
- [.github/workflows/release.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/release.yml) — 发行检查流程

---

继续阅读：[FAQ →](FAQ) · [安装、升级与卸载 →](Installation) · [验证与开发 →](Verification-and-Development)
