# 自定义：改自己的全能模式

本页面向想改人设、工具组合、选档、信息保留、技能、本地操作或媒体链路的用户与 fork 维护者。内容依据 [docs/customization.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/customization.md)、[README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md)、[package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)、[cordis.patch.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/cordis.patch.yml) 与根目录运行时代码。本页不声称执行过这些修改或验证。

**本页目录**

- [推荐工作流：fork 或 clone 自己的源码](#推荐工作流fork-或-clone-自己的源码)
- [改哪些文件：入口地图](#改哪些文件入口地图)
- [配置在改什么：`cordis.patch.yml` 要点](#配置在改什么cordispatchyml-要点)
- [修改各模块时的保护事项](#修改各模块时的保护事项)
- [包元数据、导出与发布边界](#包元数据导出与发布边界)
- [修改后如何验证与安装](#修改后如何验证与安装)
- [替换、并存与改名清单](#替换并存与改名清单)
- [许可、隐私与提交卫生](#许可隐私与提交卫生)

## 推荐工作流：fork 或 clone 自己的源码

MIT 允许安装、修改、fork 与再分发，条件是保留版权与许可声明及适用上游归属。推荐先 fork 或 clone，在自己的源码目录中修改，再通过 DSH 插件管理器安装本地绝对路径；**不要直接修改包管理器缓存里的文件**，升级或重装可能覆盖它。

```sh
git clone https://github.com/lxy0714/dsh-omni-mode.git
cd dsh-omni-mode
npm ci --ignore-scripts
npm run verify
# 在自己的源码里做修改，例如改 cordis.patch.yml 的 persona 或工具配置
# 然后把修改后目录的绝对路径交给 DSH 插件管理器安装
```

安装或改动运行时文件后：**重启 DSH 引擎 → 新建对话 → 选择「全能模式」验证**。普通运行时 JavaScript 不需要构建步骤；`npm ci` 安装的是固定版本的开发／测试依赖，不会打进插件运行时。

## 改哪些文件：入口地图

| 文件或目录 | 作用 | 修改时重点 |
|---|---|---|
| [cordis.patch.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/cordis.patch.yml) | 预设声明、persona、工具组合、配置与隔离组 | 只改需要的部分；保持 provider／consumer 的同 realm 关系；不要破坏隔离边界 |
| [quality.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/quality.js) | 推理档位初始化（`omni-quality`） | 保留未知能力、并发手选、取消、超时与恢复保护；不要日志输出供应商错误正文 |
| [adaptive.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/adaptive.js) | 容量缓存、档位选择与活动回合保留（`omni-adaptive-retention`） | 不要在空闲 Session 写入替换的 tool/result；不要修改共享配置或模型设置 |
| [pool.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/pool.js) | 把嵌套 Loader 中的官方裁剪器桥接为私有别名（`omni-retention-pool`） | 只允许白名单别名 `omniSmallPruner`／`omniMediumPruner`／`omniLargePruner`；避免把服务泄漏到 Host realm |
| `skills/omni-*/SKILL.md` | 按需加载的领域方法、`omni-method`、`omni-code-media` | 改技能只改变方法与工作流，不增加工具或权限；保留边界说明与来源许可 |
| `skills/grilling/` | 第三方 grilling 技能、LICENSE、SOURCE.md | 上游正文应保持原样；再分发保留 Matt Pocock 的版权与许可声明 |
| [capabilities/catalog.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/capabilities/catalog.json) 与 `capabilities/*.mjs` | 能力索引、输入 schema、本地操作与 CLI | `maturity` 必须与现实一致；改操作要同步目录、文档与测试，否则 `doctor --test`／一致性检查会失败 |
| `media/` | 代码视觉运行器、SVG 约束、项目校验与示例 | `media/toolchain/` 是独立可选依赖清单；不要把 resvg 等加入主包生产依赖；FFmpeg/ffprobe 始终由用户提供 |
| `locale/` 与 [icon.svg](https://github.com/lxy0714/dsh-omni-mode/blob/main/icon.svg) | 插件管理器显示资源（`zh/en` 文案、图标） | 图标可在 MIT 下修改；保留 `meta.title`／`meta.description` 等导出检查所需字段 |
| [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json)、[package-lock.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package-lock.json) | 包身份、版本、授权、engines、exports、files 白名单与脚本 | 改动导出／文件清单／相对路径后必须完整验证，包括 TGZ 解包消费检查 |
| `research/`、`benchmark/`、`scripts/`、`tools/`、测试文件、`integration.mjs` | 来源研究证据、冻结题集、验证脚本、维护工具与测试 | 按 `files` 白名单不属于随安装包分发的运行时；改这些后仍应运行 `npm run verify`；不要把本地日志／缓存提交进仓库 |
| `docs/` 与根目录 Markdown | 中英文用户文档、发行说明、验证与安全说明 | 改数字或行为后同步文档；当前态数字受 `scripts/check-claims.mjs` 对照测试结果检查 |

> `package.json` 的 `dsh.bundle.patch` 指向 `./cordis.patch.yml`，因此它既是插件清单，也是 DSH 发现预设补丁的入口。`exports` 公开了主入口 `./quality.js` 以及 `./adaptive`、`./pool`、locale、icon、`./package.json` 等子路径。

## 配置在改什么：`cordis.patch.yml` 要点

[package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json) 声明 `dsh.bundle.patch: "./cordis.patch.yml"`。补丁通过 `insert` 加入 `preset-omni` 声明，其 `config` 关键内容如下（以源码为准，下列只是导航）：

| 配置位置 | 当前值／作用 |
|---|---|
| 预设身份 | `id: omni`、`name: 全能模式`、`order: 5`；`description` 说明质量优先、跨项目、初始化选最高可识别推理档位、扩大信息保留、加强协作验证 |
| `persona.config.prefix` | 很长的中文人设正文：核心原则、质量优先、理解与计划、发现并组合能力、自主执行与协作、逐步验证与修正、完成与交付。修改时保留授权与诚实边界 |
| `omni-quality` | 插件名 `dsh-omni-mode`，即推理选档模块 |
| `agent-instructions` | `maxBytes: 65536` |
| 终端工具 | `tool-bash` 在 `process.platform === 'win32'` 时禁用；`tool-pwsh` 在非 win32 时禁用。这是平台适配，不代表平台已通过验收 |
| 文件与搜索 | `tool-fs` 启用 `applyPatch: true`；`tool-fs-search` 设 `sampleOverCapGlobResults: false` |
| 常用工具 | `tool-jobs`、`tool-schedule`、`command-goal`、`tool-goal`、`tool-ask-user`、`tool-web`（`fetch: true`、`searchTimeoutMs: 180000`）、`tool-cordis`、`tool-todo`（`allowParallelInProgress: true`）、`present` |
| `skill-filesystem` | `customSkillDirs` 动态加入官方 `@deepseek-ai/dsh-agent-preset` 的 skills 目录，以及本包根目录解析出的 `skills` 目录；保留已有技能，不要求复制到用户 home |
| `tool-skill` | 提供技能加载工具；与上面的技能提供者配套 |
| `planning` 隔离组 | `isolate: { planMode: true }`；内含 `plan-mode` 及计划模式说明，计划模式未获批准前不使用非只读操作 |
| `compaction` 隔离组 | `isolate` 含 `compaction`、`toolResultPruner`、`omniRetention`、`omniSmallPruner`、`omniMediumPruner`、`omniLargePruner`；内含三个嵌套裁剪池、`adaptive-retention`、`compaction-basic` 与 `command-compact` |
| 三个裁剪池 | `small-pool`／`medium-pool`／`large-pool` 各自包含官方 `@deepseek-ai/dsh-compaction-tool-result-pruner` 与 `dsh-omni-mode/pool` 桥接行；阈值见 [它能做什么](What-It-Does) |
| `adaptive-retention` | 插件名 `dsh-omni-mode/adaptive` |
| `compaction-basic` | 官方压缩配置：`thresholdRatio: 0.8`、`headroomTokens: 8192`、`maxTokens: 8192`、`retainRatio: 0.12` |
| `delegation` 隔离组 | `isolate: { workflowEngine: true }`；包含子代理控制、`subagent`（spawn，`modelSelection: true`、`modelDiscovery: true`）、`subagent_fork`（fork）、`workflow-ptc` 与 `tool-workflow` |
| `tool-plugin-manager`／`tool-plugin-market` | 当不存在 `ctx.get('profileContext')` 时禁用对应工具 |

**改配置的原则**：

- 只改需要的条目，不要为了“全能”把全部官方工具无脑打开；工具可见性本身不等于权限或账号。
- 保留 `compaction` 与 `planning` 等隔离组的 provider／consumer 对应关系；把官方裁剪器与桥接别名移到不同 realm 会导致注入失败或服务泄漏。
- 不要改 `skill-filesystem` 的 `customSkillDirs` 时误删包内 `skills` 根；否则随包技能不可从安装包解析，外部同名技能不能替代它。
- 修改平台禁用表达式或工具名时，先确认对应宿主版本仍有该模块，并同步修改验证脚本的模块引用与测试。

## 修改各模块时的保护事项

### 推理选档（`quality.js`）

- 档位 ID 仍应被视为**不透明**：按声明的可读标签排序，传回原 ID；不要猜测供应商私有命名。
- 保留 `source !== 'startup'` 时跳过、删除或改写并发手选检测、取消与超时处理、未知标签回退、未知当前档位保护。
- 不要绕过公开 Agent 模型选择 API，也不要在此更换 provider/model 或记录可能包含端点／凭据的供应商错误正文。
- 修改标签表或优先级时，同步更新 `quality.test.js` 与文档说明。

### 自适应保留（`adaptive.js`、`pool.js`、压缩隔离组）

- 保留可用容量公式中的输出预留与 8192 安全空间；阈值与三池的 `thresholdChars`／`headChars`／`tailChars` 要匹配，否则选档和实际裁剪不一致。
- 保留“待切换目标元数据覆盖／取当前与目标较小可用容量”的保守逻辑；失败与元数据更新时回退／清缓存。
- 不要在任何会话（尤其空闲或手动压缩事务）里强行写入替换工具结果；只在活动回合调用官方裁剪器，让官方维护可重放的持久事件。
- 保持 `pool.js` 白名单与 `adaptive.js` 的 `inject` 对应；不要将私有服务暴露到 Host 全局。
- 元数据缓存 TTL、条目上限与取消监听属于保护措施，除非有测试和文档支撑，不要删除。

### 技能、能力目录与本地操作

- `skills/grilling/` 为第三方逐字原文；不要把它改成自定义访谈稿后仍声称是上游原文。要改行为可改 `persona` 中的触发策略或另建技能。
- `omni-*` 技能改变的是方法、模板与验收指导，**不会让未安装的外部工具自动可用**；不要删除“不等于什么”“权限边界”“依赖前置条件”等限制。
- 修改 `capabilities/operations.mjs` 等实现时，同步 `capabilities/catalog.json` 的 `inputs`、`outputs`、`checks`、`maturity`、`requiredTools` 与 `capabilities/README.md`；否则 `doctor --test` 或目录一致性校验会失败。
- `verified` 只能表示该本地契约有独立测试；新增外部服务适配不能伪标 `verified`。真实外部条件仍需标 `needs-dependency`／`method-only`／`uncovered` 并如实说明。
- 改 CLI I/O 时保留：二选一输入、JSON Schema 严格校验、有界大小、`--allow-write` 与新建路径、不覆盖已有文件、`--root` 不是沙箱的说明。

### 代码视觉（`media/`）

- `media/toolchain/` 是独立可选依赖清单；不要把 resvg 或系统 FFmpeg 加入主包生产依赖或 profile 依赖。
- 保留素材／音频／字体的显式授权、项目包含性检查、外部字体 `externalAuthorization`、输出根目录授权、新建名称与不覆盖语义。
- 保留“先问音频需求、不把跳过当同意静音”“缺依赖明确阻塞”“真实编码／解码与证明图验证，不用 mock 冒充渲染”的规则。
- 场景源码不是沙箱；SVG 白名单／资源上限不是安全边界，不要移除这些限制后继续声称受控。
- 若改运行器或产物，重跑真实媒体测试（需显式环境变量，见 [验证与开发](Verification-and-Development)）并更新证明记录。

## 包元数据、导出与发布边界

- `name` 当前为 `dsh-omni-mode`，`version` 当前 `1.8.1`，`private: true` 防止误发 npm；许可证 `MIT`，仓库指向 `lxy0714/dsh-omni-mode`。
- `engines.node` 为 `>=24.9.0`；`engines.dsh` 必须是 **semver 字符串**，当前精确枚举六版：`0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.4 || 0.2.2-rc.5 || 0.3.0-rc.1`。不要改成数组（历史上会报 `Plugin manifest engines.dsh must be a string`），也不要为未验证的宿主放宽。
- `devDependencies` 固定 `@deepseek-ai/dsh: 0.3.0-rc.1` 与 `yaml: 2.8.2`；开发 Harness 只用于测试，不打进插件。根 `dependencies` 未声明生产依赖；文档记录根 npm 生产依赖为空，文档核验使用的 CommonMark／Slugger 是随包 vendored 文件。
- 改动版本号时同步 `package-lock.json` 根版本与根 engines；[scripts/verify-package.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/verify-package.mjs) 会核对 lock 元数据、Node 下限、精确 DSH 枚举、预设 ID、重复插件行、模块 Config 校验、locale/icon 导出、grilling 上游 blob 及机器路径泄漏等。
- 若要新增一个 DSH 宿主版本：先在**该版本**隔离实测，再更新 `engines.dsh`、`scripts/verify-package.mjs` 的冻结清单、开发依赖／lock、兼容文档与 CHANGELOG；不要只改 `engines.dsh` 或使用豁免。当前 `0.3.0-rc.1` 的纳入就是“加载层核验、非完整集成”的特殊例子。
- `files` 白名单决定随安装包内容；`exports` 决定可解析子路径。改包名、相对路径、新增运行时模块、改 locale/icon 导出后，必须跑 `npm run verify`，尤其包含 `npm pack` 与解包消费检查的 `pack:check`。

## 修改后如何验证与安装

仓库文档给出的最短验证流程：

```sh
npm ci --ignore-scripts
npm run verify
```

`npm run verify` 的前提、分层与各子命令详见 [验证与开发](Verification-and-Development)。它依次覆盖文档／清单／精确兼容门禁、声明一致性、测试、真实 DSH 服务集成与打包消费；当前 `v1.8.0` 文档记录默认环境 614 项通过、配置媒体依赖后 624 项全过。**这些是仓库提供的验证流程，不是本 Wiki 实际运行结果。**

修改后的安装路径：

1. 在源码目录完成修改并运行需要的验证；若改过 exports、`files` 白名单或相对路径，务必运行 `npm run pack:check` 或完整 `npm run verify`。
2. 如果原版已启用且你要**替换**它：先通过插件管理器移除原版，再安装修改后目录的绝对路径（保留 `omni` 则需要与旧版互斥，详见下一节）。
3. 重启 DSH 引擎，新建对话，选择「全能模式」。
4. 对新会话验证：预设列表条目、技能发现、所需工具可见性、修改涉及的行为；不要用升级前已运行的会话下结论。
5. 如需公开发布：更新 CHANGELOG、发行说明与适当的版本号，通过仓库的 Release 流程；不要直接 npm publish。

## 替换、并存与改名清单

### 用你的版本替换原版

- 先通过插件管理器移除原版，再安装你的版本；不要同时启用两个都声明 `omni` 的包。
- 保留预设 ID `omni` 可以沿用同名预设选择；但存在旧包 `@local/dsh-omni-preset` 时也要一并移除它。
- 安装改好的本地目录绝对路径；不要只替换缓存。保留源码备份，方便回滚。

### 让 fork 与原版同时出现（并存）

[README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md) 与 [docs/customization.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/customization.md) 明确要求：只改显示名称**不足以**避免冲突，必须一致地更换以下标识并测试：

| 类别 | 至少检查的项 |
|---|---|
| 包身份 | `package.json` 的 `name`、`exports` 中的自引用、lock 根名、补丁里的模块子路径（如 `dsh-omni-mode/pool`、`dsh-omni-mode/adaptive`）与测试自引用 |
| 预设声明与预设 ID | `preset-omni` 行 ID、`config.id`（当前 `omni`）、显示名、order（如需要）、调用方对预设 ID 的引用 |
| 私有服务／别名 | `omniRetention`、`omniSmallPruner`、`omniMediumPruner`、`omniLargePruner`、`compaction` 隔离配置中的对应标签，以及桥接插件提供的别名和 `allowed` 白名单 |
| 模块身份与元数据 | 根运行时代码导出的插件 `name`（如 `omni-quality`、`omni-adaptive-retention`、`omni-retention-pool`）及 locale 文案／标识，避免与其他插件冲突 |
| 配置隔离 | `planning`／`delegation`／`compaction` 的 isolate 标签与嵌套 Loader 别名要保持内部一致；不要为了避开重名把它们直接暴露到 Host |
| 验证与文档 | 同步测试自引用、包根解析、文档命令与技能说明；两版并存后实际测试技能发现、工具调用、模型切换、持久化／恢复与卸载其中一个后的行为 |

即使改名后，可观察的名称是否需要在界面语言文件同步、其他设置是否引用旧 preset ID，也要自行检查。现有验证只覆盖本项目组合，不认证所有第三方并存情况。

## 许可、隐私与提交卫生

- **保留许可与归属**：根 [LICENSE](https://github.com/lxy0714/dsh-omni-mode/blob/main/LICENSE)（MIT）、[THIRD_PARTY_NOTICES.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/THIRD_PARTY_NOTICES.md)、`skills/grilling/LICENSE`／`SOURCE.md`、`capabilities/vendor/` 内各第三方许可与 provenance、可选 resvg（MPL-2.0）与用户自备 FFmpeg 的许可注意事项。项目 MIT 不会替代第三方许可。
- **不要提交**：`.verification/`、`node_modules/`、本机 profile／配置、API key／凭据、真实对话／私人项目、原始 Session 或测试日志、生成的压缩包／大日志等。验证脚本应使用可移植路径，不写作者机器固定路径。
- **不要把自己 profile 或 secret 打进自定义 fork**：本地路径示例只放文档，不写进 `cordis.patch.yml`、包清单或默认配置。
- **公开贡献**：fork 仓库、建聚焦单一问题的分支并提 Pull Request，保持运行时改动小，说明行为前后、测试结果与兼容影响；细则见 [验证与开发](Verification-and-Development) 与 [CONTRIBUTING.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CONTRIBUTING.md)。

**仓库出处**

- [docs/customization.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/customization.md) — 修改入口、并存与验证要求
- [README.md — 安装后自己修改](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md)
- [cordis.patch.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/cordis.patch.yml) — 预设与隔离组实际配置
- [quality.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/quality.js) / [adaptive.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/adaptive.js) / [pool.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/pool.js) — 根运行时实现
- [scripts/verify-package.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/verify-package.mjs) — 包与解包检查
- [CONTRIBUTING.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CONTRIBUTING.md) / [docs/license.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/license.md)

---

下一步：[验证与开发 →](Verification-and-Development) · [兼容与升级 →](Compatibility-and-Upgrades)
