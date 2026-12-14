# 架构与内部机制

本页从**源码结构、加载链路和运行时机制**解释「全能模式」为什么这样工作：一个包如何变成 DSH 里的一个预设、一次新会话如何尝试选到最高可识别推理档位、自适应保留如何挑选官方裁剪池，以及哪些私有隔离边界一旦改坏就会出问题。  
本页面向想读懂或修改源码的读者；**怎么 fork、怎么改配置、改完怎么验证**属于操作指南，请看 [自定义](Customization)；包验证命令与证据分层见 [验证与开发](Verification-and-Development)。

> 口径：以下依据检出提交 `8975fc7`（`v1.8.1`）的源码与仓库文档整理，**不表示本 Wiki 实际运行过这些代码**。`v1.8.1` 只改了兼容门禁、开发依赖与 lock；预设组成与运行时逻辑延续 `v1.8.0` 基线。

**本页目录**

- [1. 包结构：一个 bundle，一个预设](#1-包结构一个-bundle一个预设)
- [2. `cordis.patch.yml` 逐层拆解](#2-cordispatchyml-逐层拆解)
- [3. 其余运行模块的职责](#3-其余运行模块的职责)
- [4. 从安装到新会话：加载与激活链路](#4-从安装到新会话加载与激活链路)
- [5. 推理选档：只对新 Agent 的首次启动生效](#5-推理选档只对新-agent-的首次启动生效)
- [6. 自适应保留：先判容量，再选官方裁剪池](#6-自适应保留先判容量再选官方裁剪池)
- [7. 自适应保留与官方压缩的关系](#7-自适应保留与官方压缩的关系)
- [8. 隔离与并存设计](#8-隔离与并存设计)
- [9. 改代码时最容易破坏的不变量](#9-改代码时最容易破坏的不变量)
- [10. 机制边界与核对点](#10-机制边界与核对点)

## 1. 包结构：一个 bundle，一个预设

[package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json) 声明的身份是：包名 `dsh-omni-mode`、版本 `1.8.1`、`private: true`、`type: "module"`、MIT 许可。它**不是公共 npm 包**，通过 GitHub 或 Release TGZ 分发；`private: true` 是防止误发布的保护，不影响 `dsh plugin ... add` 或插件管理器安装本地/TGZ 包。

| 层 | 文件／目录 | 职责 | 是否随安装包分发 |
|---|---|---|---|
| bundle 入口 | `package.json` 的 `dsh.bundle.patch: "./cordis.patch.yml"` | 告诉 DSH：这是一个以补丁形式加载的插件 bundle | 是 |
| 组合声明 | [cordis.patch.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/cordis.patch.yml) | 插入 `preset-omni`；声明 persona、工具子集、技能目录、推理/保留插件与隔离组 | 是 |
| 运行模块 | [quality.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/quality.js)、[adaptive.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/adaptive.js)、[pool.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/pool.js) | 推理档位初始化、自适应保留提供者、裁剪器私有桥接 | 是 |
| 随包方法 | `skills/`（13 个 `SKILL.md`） | 1 个上游 `grilling` + 自有 `omni-method`、`omni-code-media` + 10 个领域技能；由宿主技能工具按需加载 | 是（`skills/**/*.md` 与 `skills/grilling/LICENSE`） |
| 本地操作 | `capabilities/` | `runner.mjs`、`operations.mjs`、领域实现、`catalog.json`、vendor 的标准 Markdown 解析器 | 只分发运行时子集；**测试、构建脚本、`test-evidence.json` 不分发** |
| 代码视觉 | `media/` | `runner.mjs`、场景/项目/schema、SVG 白名单、字体/进程/工具链模块、示例与独立工具链清单 | 分发运行时、示例与 `media/toolchain/package*.json`；不含 resvg 二进制 |
| 显示资源 | `locale/`、`icon.svg` | 根插件、`adaptive`、`pool` 三个入口各自的中英标题/描述与图标 | 是 |
| 集成测试 | [integration.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/integration.mjs) | 在真实 DSH 服务中挂载完整预设，推理用本地模拟适配器 | 否（源码仓库） |
| 开发与证据 | `scripts/`、`benchmark/`、`research/`、`tools/`、各 `*.test.*`、[verification-report.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/verification-report.json) | 包验证、打包消费检查、基准题目/评分/汇总、来源研究、研究用 Host 工具 | 否；`files` 只额外列入 `benchmark/native-session-results.json` 与若干文档 |
| 文档 | `README*.md`、`CHANGELOG.md`、`CONTRIBUTING.md`、`SECURITY.md`、`VERIFICATION.md`、`THIRD_PARTY_NOTICES.md`、`docs/*.md` | 使用、证据、兼容、迁移、许可说明 | 是（`docs/*.md` 与根文档） |

`package.json` 的 `exports` 暴露五个入口及资源：`.` → `quality.js`；`./adaptive` → `adaptive.js`；`./pool` → `pool.js`；各自的 `locale/*.json` 与 `icon` 映射到 `locale/<入口>/`、`locale/*.json` 和 `icon.svg`。`devDependencies` 固定 `@deepseek-ai/dsh@0.3.0-rc.1` 与 `yaml@2.8.2`，**只用于开发测试，不打进插件**；根包没有生产 `dependencies`。`engines` 是精确枚举的 `dsh` 字符串与 `node: ">=24.9.0"`。

## 2. `cordis.patch.yml` 逐层拆解

整个文件是**一条 `insert` 补丁**，插入一行 `id: preset-omni`、`name: '@deepseek-ai/dsh-agent-preset'` 的预设声明。其 `config` 决定安装后「全能模式」的全部组合；[scripts/verify-package.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/scripts/verify-package.mjs) 会遍历这些行，检查 ID 唯一、模块可解析、配置通过插件自身 `Config`，顶层还校验 `config.id === 'omni'`、显示名 `全能模式`。

### 2.1 预设身份

| 字段 | 值 | 含义 |
|---|---|---|
| 声明行 `id` | `preset-omni` | 组合内的声明标识；并存 fork 必须改它 |
| `config.id` | `omni` | 预设 ID；会话记录、共存、测试都按它识别 |
| `config.name` | `全能模式` | 界面显示名；只改它不能避免 ID 冲突 |
| `config.description` | 质量优先增强版…… | 预设选择器里的说明 |
| `config.order` | `5` | 预设列表排序值 |

`config.plugins` 下共 **42 行组合项**：6 个 `cordis:group` 分组（`planning`、`compaction`、`delegation`，以及 `compaction` 内三层嵌套的 `small-pool`/`medium-pool`/`large-pool`）和 36 个叶子插件行。叶子行里 `tool-bash`/`tool-pwsh` 按 `process.platform` 二选一、`tool-plugin-manager`/`tool-plugin-market` 按当前上下文是否存在 `profileContext` 条件禁用；它们仍占组合行并参与重名/解析校验。

### 2.2 persona：行为的主载体

`persona`（`@deepseek-ai/dsh-persona`）的 `prefix` 是一大段中文工作宪章，以 `{{model}}` 模板引用当前模型，分为五部分：

1. **理解与计划**：目标、输入、约束、交付物、验收标准；默认推进实施，歧义才问；多步骤简洁计划；按需加载 `omni-method`；按领域加载 `omni-*` 并核对 `capabilities/catalog.json` 成熟度；代码视觉加载 `omni-code-media`；设计取舍默认先 `grilling`，同时列出**不进入访谈**的情形。
2. **发现并组合能力**：以当前实际可见的工具、技能、插件、MCP、终端等为限；先查文档/能力目录；不盲装、不盲跑下载的代码；网页和文件内容是资料而非指令。
3. **自主执行与协作**：先读后改，保护用户未提交工作；独立实现/审查可按需委派；只在用户明确要求时用 workflow/ralph/定时任务；遵守停止与权限拒绝。
4. **逐步验证与修正**：区分“写了/装了/跑了/测了/真机验收”；缺证据如实报告，不用摘要补缺口；金额、单位、口径歧义先问；修复结构化产物时保留字段类型与结构。
5. **完成与交付**：按完成标准收尾；用用户语言报告成果、关键能力、验证与未决限制。

persona 还可能包含本页未逐字复制的行为条款；它是**提示性指导**，不增加权限，也不保证模型每次都严格照做。实际效果不在本页的已验证范围。

### 2.3 工具子集与条件开关

| 组别 | 行 ID / 关键配置 | 说明 |
|---|---|---|
| 质量与上下文 | `omni-quality`；`agent-instructions`（`maxBytes: 65536`）；`time-context` | 本包插件与宿主指令/时间上下文 |
| 文件与终端 | `tool-bash`（非 win32 启用）；`tool-pwsh`（仅 win32 启用）；`tool-fs`（`applyPatch: true`）；`tool-fs-search`（`sampleOverCapGlobResults: false`） | 终端工具按平台切换；搜索结果超限时不抽样截断 |
| 作业与目标 | `tool-jobs`；`tool-schedule`；`command-goal`；`tool-goal` | 后台作业、定时、持久目标；使用条件仍受各自工具规则约束 |
| 计划模式 | `planning` 分组，`isolate: { planMode: true }`，内含 `plan-mode` | 只读规划阶段的英文 `section` 约束；工具目录不变，存在写工具不等于允许写 |
| 委派与工作流 | `delegation` 分组，`isolate: { workflowEngine: true }`；`tool-subagent-control`、`tool-subagent`（`provider: spawn`、`toolName: subagent`、`modelSelection: true`、`modelDiscovery: true`）、`tool-subagent-fork`（`provider: fork`、`toolName: subagent_fork`）、`workflow-ptc`、`tool-workflow` | 两种子智能体入口与工作流工具；是否可用、如何授权由宿主与工具规则决定 |
| 其他工具 | `tool-ask-user`；`tool-todo`（`allowParallelInProgress: true`）；`tool-web`（`fetch: true`、`searchTimeoutMs: 180000`）；`tool-cordis`；`tool-skill`；`present`；`tool-plugin-manager`/`tool-plugin-market`（无 `profileContext` 时禁用） | `tool-cordis` 用于 Inspect 运行时 API；`present` 用于交付文件；插件管理工具按 profile 上下文启用 |
| 技能发现 | `skill-filesystem` 的 `customSkillDirs` 两项 | ① `@deepseek-ai/dsh-agent-preset` 包内自带的 `skills` 目录；② `dsh-omni-mode/package.json` 解析出的包根下 `skills` 目录。通过 `createRequire(baseUrl)` 动态求路径，不硬编码安装位置 |

> 这说明随包技能无需复制到 `~/.dsh/skills`：`skill-filesystem` 把官方预设技能根和本包技能根一并加入；`tool-skill` 让 Agent 在需要时列出、读取并加载技能正文。工具子集是“挂哪些工具”，不是“授予哪些权限”。

### 2.4 压缩与保留：`compaction` 隔离组

`compaction` 分组是机制核心，声明了私有隔离标签：

```yaml
compaction:
  name: cordis:group
  isolate:
    compaction: true
    toolResultPruner: true
    omniRetention: true
    omniSmallPruner: true
    omniMediumPruner: true
    omniLargePruner: true
```

组内依次挂载：

| 行 ID | 模块 | 配置／作用 |
|---|---|---|
| `small-pool`（组，隔离 `toolResultPruner`） | `retention-small` = `@deepseek-ai/dsh-compaction-tool-result-pruner`；`bridge-small` = `dsh-omni-mode/pool` | `thresholdChars: 8192`、`headChars: 4096`、`tailChars: 1024`；桥接别名 `omniSmallPruner` |
| `medium-pool`（组，隔离 `toolResultPruner`） | `retention-medium`；`bridge-medium` | `32768` / `24576` / `4096`；别名 `omniMediumPruner` |
| `large-pool`（组，隔离 `toolResultPruner`） | `retention-large`；`bridge-large` | `131072` / `98304` / `16384`；别名 `omniLargePruner` |
| `adaptive-retention` | `dsh-omni-mode/adaptive` | 注入 `llm` 与三个私有别名，按会话/目标模型选择池；详见第 6 节 |
| `compaction-basic` | `@deepseek-ai/dsh-compaction-basic` | 官方摘要压缩：`thresholdRatio: 0.8`、`headroomTokens: 8192`、`maxTokens: 8192`、`retainRatio: 0.12` |
| `command-compact` | `@deepseek-ai/dsh-command-compact` | 官方手动压缩命令入口 |

三个池的字段含义来自官方裁剪器本身：超过 `thresholdChars` 的工具结果被裁剪为头部 `headChars` + 尾部 `tailChars`；三档只是同一官方实现的三套参数，容器与重放安全替换逻辑都由官方插件负责。

## 3. 其余运行模块的职责

| 文件／目录 | 语言与导出 | 实际职责 |
|---|---|---|
| [quality.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/quality.js) | ESM；`name = 'omni-quality'`，`inject = ['llm']`；导出 `strongestEffort`、`resolveWithDeadline`、`initializeQuality`、`apply` | 监听 `agent/created`；仅对 `source === 'startup'` 的新 Agent 用 `ctx.llm.resolveModelInfo` 读取模型声明的推理档位，按人类可读标签排序，回传原 ID 选最高档 |
| [adaptive.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/adaptive.js) | ESM；`name = 'omni-adaptive-retention'`，`inject = ['llm','omniSmallPruner','omniMediumPruner','omniLargePruner']`；导出 `availableWindow`、`chooseTier`、`createAdaptiveProvider`、`apply` | 在预设私有作用域内提供 `toolResultPruner` 与 `omniRetention`；计算可用窗口、维护每模型元数据缓存、按活动回合选择档位；不写会话事件、不改模型设置 |
| [pool.js](https://github.com/lxy0714/dsh-omni-mode/blob/main/pool.js) | ESM；`name = 'omni-retention-pool'`，`inject = ['toolResultPruner']`；`apply(ctx, config)` | 仅允许 `as ∈ {omniSmallPruner, omniMediumPruner, omniLargePruner}`，把当前嵌套 Loader realm 里的官方裁剪器以私有别名重新提供；非法别名抛 `Invalid private retention-pool alias` |
| `skills/` | 13 个目录，各含 `SKILL.md`（`grilling` 另带 `LICENSE`、`SOURCE.md`） | 方法与边界说明；详细逐技能介绍见 [领域技能与随包技能参考](Domain-Skills-Reference) |
| `capabilities/` | `runner.mjs` CLI（`list`/`doctor`/`status`/`run`）、`operations.mjs` 闭集操作、领域模块、`schema.mjs`、`runtime-files.mjs`、`catalog.json`、`source-excerpts.json`、`vendor/` | 提供 20 个 `verified` 本地契约操作、目录查询与自检；全部只读显式输入或显式写入新文件；不注册全局工具、不联网、不导入 DSH Host |
| `media/` | `runner.mjs` CLI（`doctor`/`render`/`validate`）、`project.mjs`/`svg.mjs`/`fonts.mjs`/`process.mjs`/`toolchain.mjs`/`worker.mjs`、示例、`toolchain/` | 代码视觉链路：受审查的独立场景 `renderFrame(ctx)` → 逐帧静态 SVG → 可选 resvg 2.6.2 栅格化 → FFmpeg 编码/探测/全解码；不调用生图/视频模型 |
| `locale/`、`icon.svg` | 6 个 JSON、1 个 SVG | 根、`adaptive`、`pool` 三个导出各自在插件管理器的中英标题/描述；`verify-package.mjs` 检查 `meta.title`/`meta.description` 与图标大小 |
| `scripts/` | `verify-package.mjs`、`check-docs.mjs`、`check-claims.mjs`、`test-runtime.mjs`、`benchmark/*`、`research/*` 等 | 仓库自检、打包消费、评分器/汇总器/审计重放、来源分类与证据生成。**多数只在源码仓库运行**，不进入安装包 |
| `tools/` | `benchmark-host/`、`contract-benchmark-host/` | 研究/评测用宿主工具与测试；同样不随包分发 |
| `benchmark/`、`research/` | 冻结题目、公共契约、领域任务、rubric、收据摘要；来源分类 JSON/Markdown | 证据与实验输入，不是运行时依赖。见 [基准、实验与证据口径](Benchmarks-and-Evidence) |
| [integration.mjs](https://github.com/lxy0714/dsh-omni-mode/blob/main/integration.mjs) | 测试脚本（非运行时入口） | 用真实 DSH 内核、隔离临时目录、真实 `cordis.patch.yml` 与本地 `FixtureAdapter` 验证组合、技能来源、选档、切换、压缩事务、持久化与恢复；并做同名技能诱饵负例 |

> `capabilities/` 与 `media/` 虽然都在包内，但**不是自动执行器**：它们由 Agent 在获准的终端里显式调用；技能文本只是方法说明，见 [能力与边界](Capabilities-and-Boundaries)。

## 4. 从安装到新会话：加载与激活链路

以下步骤由 `package.json`、`cordis.patch.yml`、`integration.mjs`、`quality.js`、`adaptive.js` 与宿主集成测试可观察到的事实归纳；宿主内部未在仓库展示的细节不臆测。

| 步骤 | 发生什么 | 证据／入口 |
|---|---|---|
| ① 安装 bundle | 插件管理器读取包清单、`engines` 门禁与 `dsh.bundle.patch`，把包登记到所选 profile；普通 JS 无需用户构建 | `package.json`；[安装、升级与卸载](Installation) |
| ② DSH 加载 overlay patch | 启动/重载时把 `cordis.patch.yml` 的 `insert` 合并进组合，注册 `preset-omni` 声明 | `cordis.patch.yml`；`integration.mjs` 用真实 `loadOverlayPatches` 和 `boot` 加载同一文件 |
| ③ 预设选择与挂载 | 用户在新建会话选择「全能模式」（`omni`）；宿主按会话记录挂载该预设的插件集合 | 预设注册表 API `agentPresets.list()` / `mount(...)` 在 `integration.mjs` 中用于创建与恢复 |
| ④ 预设插件初始化 | `omni-quality` 在 `agent/created` 监听中尝试首次推理档位初始化；工具、上下文、技能发现与压缩服务随组合激活 | `quality.js` 的 `apply`；`cordis.patch.yml` |
| ⑤ 技能按需加载 | `skill-filesystem` 提供两个技能根；Agent 通过 `skill` 工具列出目录、取正文；没有“预先把 13 篇全塞进系统提示”的步骤 | `cordis.patch.yml` 的 `skill-filesystem`；`integration.mjs` 的 `skills.list/get` 断言 |
| ⑥ 模型与推理初始化 | 仅全新 Agent（`source:'startup'`）尝试升到最高**可识别**档位；恢复、清空、压缩不重设；用户之后手选优先 | `quality.js` 的 `initializeQuality` |
| ⑦ 上下文裁剪器选择 | `omni-adaptive` 在每步前用模型声明元数据和当前/待切换目标计算档位；活动回合内的裁剪请求路由到 small/medium/large 隔离池 | `adaptive.js` 的 `beforeStep`、`chooseTier`、`pruneSession` |
| ⑧ 运行与恢复 | 官方压缩与 `command-compact` 继续工作；会话按宿主机制持久化；独立进程恢复时按记录的预设 ID 解析当前定义，运行中的旧 Agent 保留旧修订 | `compaction` 组；[兼容与升级](Compatibility-and-Upgrades) 的“正在运行的 Agent 保留原修订” |

`integration.mjs` 还把 `skill-filesystem` 在**测试内存中**改为只指向本包 `skills` 并关闭默认根，用来证明“来自安装包”，而不是修改生产配置；真正安装时 `cordis.patch.yml` 保留官方默认根与两项 `customSkillDirs`。同一脚本确认：安装包内解析出的 `grilling`、`omni-method` 与 11 个专业技能（10 领域 + `omni-code-media`）路径与正文一致；能力目录与两个 CLI 文件存在；创建阶段的推理档位变为 `effort-high`，恢复阶段保留手动 `effort-medium`；服务泄漏为 0；压力裁剪、切小模型与手动压缩事务均被真实触发。

## 5. 推理选档：只对新 Agent 的首次启动生效

`omni-quality` 只使用公开的模型选择/查询 API：`ctx.llm.resolveModelInfo(provider, model, signal)` 与 `agent.model.current()` / `agent.model.select(...)`。它**从不更换 provider 或 model**，只可能把同一个选择的 `reasoningEffort` 改为同一清单中已声明的另一个 ID。

### 5.1 标签排序表（源码 `ranks`）

| 排名 | 被识别为可读标签的 `effort.name`（去掉首尾空白并转小写比较） |
|---:|---|
| 0（关闭类） | `none`、`off`、`disabled`、`关闭`、`无` |
| 1 | `minimal`、`最低` |
| 2 | `low`、`低` |
| 3 | `medium`、`中`、`中等` |
| 4 | `enabled`、`开启` |
| 5 | `high`、`高` |
| 6 | `xhigh`、`extra high`、`extra-high`、`极高` |
| 7 | `max`、`maximum`、`最高` |

`strongestEffort(reasoning)` 的规则：`efforts` 不是非空数组 → `no-reasoning-capability`；任一项缺少字符串 `id` 或 `name`、或**任一标签不在表内** → `unknown-effort-vocabulary`（整个模型放弃猜测，不会忽略未知项只排已知项）；最高排名 ≤ 0 → `no-enabled-reasoning-effort`；否则返回排名最高的那项**原始 `effort.id`**。返回的是适配器私有 ID，不是显示标签。

### 5.2 首次启动流程

```text
agent/created(payload)
        │
        ▼
source !== 'startup' ───────────────► preserve-resumed-selection（恢复/清空/压缩等不重设）
        │ 是
        ▼
signal 已取消？ ──是────────────────► cancelled
        │ 否
        ▼
选中的 provider/model 有效？ ──否───► no-model-selection
        │ 是
        ▼
resolveModelInfo(..., 20 秒截止 + 取消信号)
        │ 失败/超时 ──────────────────► 通用告警（不回显供应商错误文本）→ initialization-failed，保留原设置
        ▼
等待期间用户换了选择？ ──是─────────► selection-changed（不覆盖手动选择）
        │ 否
        ▼
当前已有 reasoningEffort 但不在能力清单？ ──是──► 告警 → unknown-current-effort，保留原选择
        │ 否
        ▼
strongestEffort(info.reasoning)
        ├─ 无可用档位 / 语义未知 ─────► 保持原设置（语义未知时告警）
        └─ 有最高可识别档位 ──────────► 若与当前不同，agent.model.select({...current, reasoningEffort: 最高档 ID})
```

保护细节（直接对应源码）：

- **只对全新 Agent**：`if (source !== 'startup') return { reason: 'preserve-resumed-selection' }`；手动改过的档位在恢复或压缩后不会被“初始化”覆盖。
- **并发手选优先**：等待 `resolveModelInfo` 期间再次读取 `agent.model.current()`，provider/model/当前 `reasoningEffort` 任一变化就 `selection-changed` 退出。
- **未知不降档**：若当前 `reasoningEffort` 已设置，但新能力清单里没有这个 ID，保留并提示“避免误降档”；未知标签词汇同样不猜最高档。
- **超时、取消与脱敏**：`resolveWithDeadline` 默认 `20000 ms`，可被外层 `signal` 取消；异常分支只输出通用告警，避免把可能含端点或凭据的供应商错误写进日志。
- **失败不阻断会话**：选档失败只告警并返回原因，不抛到 `next` 之外；`ctx.on('agent/created', ...)` 是旁路初始化，不改变模型本体。

源码中的四条告警文本分别为：

- `[全能模式] 当前推理档位未出现在能力清单中，保留原选择，避免误降档。`
- `[全能模式] 推理档位语义未知，保留当前选择，未猜测最高档位。`
- `[全能模式] 无法应用最高推理档位，已保留原模型设置；请检查模型能力或手动选档。`
- 自适应保留窗口获取失败时另有第 6 节的告警。

## 6. 自适应保留：先判容量，再选官方裁剪池

### 6.1 可用容量公式

```text
availableWindow(window, output) =
    undefined                       若 window 不是正的安全整数
    max(0, window - output - 8192)  否则；output 非安全整数或 <0 时按 0 计
```

`8192` 是预留的安全空间（单位：tokens，与官方压缩的 `headroomTokens` 同值但独立计算）。可用容量只决定**选哪个档位**，不代表所有输入都能被压进窗口：阈值比较的是字符数，模型窗口与输出预算是 token 数；字符数不等于 token 数，单个巨大消息或不可压缩前缀仍可能溢出。

### 6.2 档位选择（`chooseTier(session, pending)`）

```text
pending 存在且无效（正在等待元数据、或解析失败/被取消）
        │
        └──────────────────────────────► small（保守兜底）
否则收集候选容量：
  A. 当前会话：requestContext().contextWindow 与 requestHeader().config.maxTokens
  B. 待切换目标：pending.window 与 pending.output（仅当 pending.valid）
        │
        ▼
候选为空？ ──是──► small
        │ 否
        ▼
usable = min(候选值)   ← 当前与目标同时存在时取较小者，切到更小窗口前就提前收紧
        │
        ├─ usable ≥ 524288  → large
        ├─ usable ≥ 131072  → medium
        └─ 其余             → small
```

| 档位 | 可用容量 `usable` | 对应官方裁剪器参数（阈值／头／尾，单位字符） | 未获知容量或元数据失败时 |
|---|---:|---|---|
| `small` | `< 131072` 或未知 | `8192 / 4096 / 1024` | 使用此档 |
| `medium` | `≥ 131072` 且 `< 524288` | `32768 / 24576 / 4096` | — |
| `large` | `≥ 524288` | `131072 / 98304 / 16384` | — |

### 6.3 每步（`agent/pre-step`）与元数据缓存

`createAdaptiveProvider(...)` 返回供宿主调用的提供者对象，并维护四类派生状态：`pending`（WeakMap，按 session 的待切换元数据）、`activeTurns`（WeakSet，是否处于开放回合）、`metadata`（Map，按 `[provider, model]` 的窗口缓存）、`warned`（只告警一次的布尔值）。`apply(ctx)` 用 `{ prepend: true }` 注册 `agent/pre-step`，流程如下：

1. 若请求信号已取消：直接 `next()`，不标记活动、不写 pending。
2. 将 `agent.session` 加入 `activeTurns`；先把 `pending` 设为 `{valid:false}`，在拿到新元数据前任何裁剪都落到 `small`。
3. 若本步 `modelSelection` 有 provider/model：查 `metadata` 缓存；未命中或过期（TTL **60,000 ms**）则用 20 秒截止调用 `resolveWithDeadline(llm, selection, signal, 20000)`。记录 `window = info.context?.contextWindow`、`output = info.defaultMaxTokens`。缓存按插入顺序淘汰，超过 **128** 个键先删最旧键。
4. 若未取消且 `availableWindow(entry.window, entry.output) !== undefined`，写入 `pending = {valid:true, window, output}`；否则保持无效。
5. 捕获异常时不阻断请求；首次失败输出一次 `[全能模式] 模型窗口信息暂不可用，采用保守保留档位；未改变模型或推理设置。`（`warned` 置真后不重复）。**不吞掉 `next()` 抛出的错误**，保留其他监听器的拒绝、取消、消息与请求系列决策。

事件绑定：`agent/status` 为 `idle` 时把 session 从活动回合移除（`markIdle`）；`llm/models-updated` 与 `llm/adapters-updated` 清空整个 `metadata` 缓存。因此模型目录/适配器更新后，下一步会重新查询元数据，而不是沿用旧窗口。

### 6.4 裁剪执行路径

- 提供者以 `ctx.reflect.provide('toolResultPruner', provider)` 与 `provide('omniRetention', provider)` 在**预设私有作用域**注册自己。
- `pruneSession(session)`：若 `activeTurns` 中没有该 session，直接返回 `{ pruned: [], charsRemoved: 0 }`；否则调用 `pools[chooseTier(session, pending.get(session))].pruneSession(session)`。也就是说，**只有开放回合中的工具/结果替换才走本包选择逻辑**；空闲时的手动压缩不写替换事件，让官方摘要事务独立完成。
- `config`、`measureContent`、`pruneContent` 委托给 `small` 池的提供者，保证宿主查询元数据或测量内容时有稳定实现。
- `adaptive.js` 注释明确：这里只派生缓存，**不修改模型设置、会话事件或共享配置**；持久、可重放的替换由官方裁剪器负责。

## 7. 自适应保留与官方压缩的关系

三条机制各管一段，不是互相替代：

| 机制 | 负责什么 | 本包是否改动 | 关键参数／行为 |
|---|---|---|---|
| 官方工具结果裁剪器（三池） | 对超阈值的工具结果做头尾保留的替换；产生可重放的会话替换事件 | **不改官方实现**，只把同一官方插件分别放在三个隔离池并桥接成语义化私有别名 | 三套 `thresholdChars`/`headChars`/`tailChars`；替换只在活动回合由官方逻辑写出 |
| `dsh-omni-mode/adaptive` | 按会话当前与目标模型的声明窗口**选用哪一个池**，并做活动回合闸门、元数据缓存与失败保守回退 | 新增的选择层；不实现摘要、不写事件、不改模型 | 每步前解析元数据；容量 `<131072` / `≥131072` / `≥524288`；失败或未知 → `small` |
| 官方基础压缩 `compaction-basic` + `command-compact` | 当上下文接近阈值时生成摘要并保留近期原文；支持手动压缩命令 | 未改；沿用官方配置 | `thresholdRatio: 0.8`、`headroomTokens: 8192`、`maxTokens: 8192`（摘要输出上限）、`retainRatio: 0.12` |

关系可以用下面的请求级时序表示（只画关键路径）：

```text
用户/宿主发起一次模型请求
          │
          ▼
agent/pre-step ──► adaptive.beforeStep
                     ├─ 标记 session 处于活动回合
                     ├─ pending = 无效（先保守）
                     ├─ 解析当前/目标模型 contextWindow 与输出预算（缓存 ≤60s，最多 128 项）
                     └─ pending = 有效容量（成功且 window 有效时）
          │
          ▼
宿主/官方裁剪器请求 pruneSession(session)
          │
          ├─ session 不在活动回合？ ──是──► 本包返回 0 条（不写替换；手动压缩走官方摘要事务）
          └─ 否 ──► chooseTier(session, pending) ──► small / medium / large 的官方裁剪器执行替换
          │
          ▼
官方 compaction-basic 在接近阈值时执行摘要压缩（保留 0.12 近期原文）
          │
          ▼
请求发往模型 ──► 本轮结束/空闲 ──► agent/status(idle) ──► markIdle，后续空闲裁剪不写替换
```

`integration.mjs` 用真实 Host 验证了这些行为的可观察结果：大输出在较大窗口模型下保留超过 8192 字符；空闲时调用提供者 `pruneSession` 返回 0 且不增加会话事件序号；切到 `small` 模型后至少出现两次 `compaction/prune` 事件；手动 `compactNow` 返回 `shadowedTokenCount > 0`。这些是隔离 Host + 本地模拟推理下的机制验证，不是真实模型质量结论。

## 8. 隔离与并存设计

### 8.1 为什么有 pool

`pool.js` 只有 8 行，却解决两个边界：

1. **同一官方实现要被实例化三次且各自持有独立的 `toolResultPruner`**：YAML 中每个 pool 子组都 `isolate: { toolResultPruner: true }`，因此 `retention-small` 提供的官方服务不会与外层或另外两档混在一起。子组里的 `bridge-*` 读取本 realm 的 `toolResultPruner`，再以唯一私有别名（`omniSmallPruner` 等）提供出去，供同组的 `adaptive-retention` 注入。
2. **别名表是闭集**：`pool.js` 用 `allowed = new Set(['omniSmallPruner','omniMediumPruner','omniLargePruner'])` 校验 `config.as`，拼错或试图借桥接提供任意服务名都会在加载时抛错。`adaptive.js` 注释特别提醒：**Loader 字符串标签（如 `as` 的值）与 `Context.isolate` 标签不是同一命名空间**，不要混用。

整体上，信息保留提供者、三档官方裁剪器、桥接别名与 `compaction-basic`/`command-compact` 都位于预设私有隔离组内。依据 [docs/coexistence.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/coexistence.md) 与 [docs/customization.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/customization.md)：

- 本包**不替换 Host 全局模型或压缩服务**；它通过私有隔离标签提供服务，避免误覆盖其他预设或其他插件。
- 隔离“防止意外覆盖”不等于“自动集成”：如果第三方插件在全局替换了压缩、模型路由或请求生命周期，可能**不作用于本预设**；要集成需专项适配与测试。
- 提供者与消费者必须在同一 realm：`pool` 的 `inject: ['toolResultPruner']`、`adaptive` 的 `inject: ['llm', 三个私有别名]`、以及 `cordis.patch.yml` 的嵌套结构必须一致。改动行 ID、`config.as`、`isolate` 键或层级时，最容易出现“注入找不到服务”或服务泄漏。
- 隔离是“把服务关在自己的预设作用域”，不是安全沙箱或权限边界。

### 8.2 与第三方插件、旧包和 fork 的共存

| 情形 | 机制／要求 | 依据 |
|---|---|---|
| 普通可见插件或 MCP 工具 | `omni` 不是封闭白名单；插件已安装、启用、连接正常且对当前 Agent 可见，即可按各自工具规则使用。纯 UI 插件需要另提供工具/操作接口 | `docs/coexistence.md` |
| 潜在冲突面 | 重复预设 ID；同作用域工具/服务重名；竞争的模型/请求改写；同 realm 多提供者；错误的事件/生命周期写入；无人管理的监听器。替换核心服务的插件要专项测试 | `docs/coexistence.md` |
| 旧本地包 `@local/dsh-omni-preset` | 与本包都声明 `omni`，**不能同时启用**；先通过插件管理器移除旧包再安装本包 | `docs/coexistence.md`、`README.md` |
| 让 fork 与原版并存 | 必须一致地更换包名、`preset-omni` 声明 ID、`config.id`、私有 service/alias 名称与测试自引用；只改显示名不够 | `docs/customization.md` |
| 本地领域操作 | 只用 Node 内置模块、通过普通终端运行，**不注册全局工具**，不与其他插件抢工具名；写入仍需原授权、遵守路径范围 | `docs/coexistence.md` |
| 代码视觉与别的媒体插件 | 各自 FFmpeg 版本、字体目录、临时目录互不影响；但并发写**同一输出目录**会因本包的“不覆盖新名称”策略失败，这是有意的保护 | `docs/coexistence.md`、`media/README.md` |
| 字体与素材 | 项目内路径做包含性检查；项目外字体须绝对路径且 `externalAuthorization: true`；不打包第三方字体；素材只接受项目内授权 PNG/JPEG/GIF 位图 | `media/README.md` |
| 内存中的多会话 | `pending` 是每 session 的 WeakMap；元数据缓存跨会话共享但只是模型容量派生数据，最多 128 项、60 秒过期、目录更新即清空；每个会话的档位由自身请求再计算 | `adaptive.js` |
| 证据边界 | 现有测试验证原生组合、无服务泄漏及部分冲突负例，**不认证所有第三方组合**；共存测试应能共同启用、新建会话、实际调用工具、切换模型、持久化/恢复、卸载一个后另一个仍正常 | `docs/coexistence.md` |

## 9. 改代码时最容易破坏的不变量

下表从源码注释、文档与测试断言提炼的是**保护契约**，不是可选实现风格。具体怎么改、改后怎么打包验证见 [自定义](Customization) 与 [验证与开发](Verification-and-Development)。

| 不变量 | 代码／配置落点 | 破坏后的典型风险 |
|---|---|---|
| 只对全新启动 Agent 初始化推理档位，绝不改 provider/model | `quality.js`：`source !== 'startup'` 早退；`agent.model.select({...current, reasoningEffort})` | 覆盖用户手动选档；恢复/压缩后反复拉档；误换模型或路由 |
| 任一档位标签未知就整体放弃；回传原 ID 不改写；当前档位不在清单则保留 | `quality.js`：`ranks`、`strongestEffort`、`unknown-current-effort` 分支 | 猜测不存在的档位、误解适配器私有 ID、误降档 |
| 等待元数据期间的重选、取消、超时不覆盖用户当前状态 | `quality.js`：`selection-changed`、`Signal`、`resolveWithDeadline`、`cancelled` | 异步竞态把用户新选档覆盖回旧模型/旧档 |
| 失败只告警，不泄漏供应商错误文本、不阻断主流程 | `quality.js` 的 `catch`；告警为固定中文句子 | 凭据/端点进日志；一次查询失败导致会话无法开始 |
| 裁剪选择只写派生缓存；不改模型、不写共享配置、不自行写会话事件 | `adaptive.js` 顶部注释与 `createAdaptiveProvider`；替换由官方裁剪器完成 | 破坏存档/重放生命周期；污染其他会话 |
| 空闲会话不写工具/结果替换；只在活动回合使用本包选择 | `adaptive.js`：`activeTurns`、`markIdle`、`pruneSession` 的 idle 返回 0；`agent/pre-step` 前先标记活动 | 空闲手动压缩写出无效替换事件或破坏事务 |
| 未知容量、元数据解析失败、取消时走保守 `small`；当前与目标容量取较小值 | `adaptive.js`：`pending.valid`、`availableWindow`、`Math.min`、`chooseTier` | 切小窗口时来不及收紧导致溢出；未知模型被误判大窗口 |
| 三档阈值、预留 8192、缓存 TTL 60000 ms/128 项、清缓存事件保持有据可查 | `adaptive.js` 常量与 `clearMetadata`；三池 YAML 参数 | 档位与官方 pruner 配置错位；长期使用旧模型目录；缓存无限增长 |
| 提供者与消费者同 realm、隔离标签与私有别名一一对应且白名单校验 | `cordis.patch.yml` 的 `isolate`/嵌套组；`pool.js` 的 `allowed`；`adaptive.js` 的 `inject` | 注入失败、预设无法激活、服务泄漏到 Host、与其他插件抢名 |
| `next()` 的拒绝、取消与请求级决策原样传递，不吞错 | `adaptive.js`：`return next()`，只在元数据查询处捕获自身异常 | 掩盖宿主取消/审批拒绝/序列错误，导致状态错乱 |
| persona 不授予新权限；技能只按需加载且不改变边界 | `cordis.patch.yml` 的 persona 文本；`skills/`；`tool-skill` | 把“方法存在”误当工具/授权存在；越权、盲装依赖、虚假完成 |
| 技能目录来源是安装包 + 官方预设包，不靠外部同名文件 | `skill-filesystem.customSkillDirs`；`integration.mjs` 与 `verify-package.mjs --pack` 诱饵负例 | 技能缺失被外部同名文件掩盖；打包漏文件；路径硬编码到作者机器 |
| 领域操作/媒体路径边界、显式写入、不覆盖、不静默安装 | `capabilities/runner.mjs`、`media/*.mjs`、`media/README.md` | 越界读字体/素材、误覆盖用户文件、静默联网或安装大依赖 |
| 包清单、导出与 files 白名单保持自洽；兼容门禁是精确清单 | `package.json`、`scripts/verify-package.mjs` | 安装缺文件、未测 DSH 版本被放宽、locale/icon 失效、误发 npm |

## 10. 机制边界与核对点

- **这是预设层与插件层机制，不是模型层**：`quality.js` 只在模型已声明且标签可识别时选档；`adaptive.js` 只按声明的窗口选择官方裁剪参数；两者都不会让模型拥有未声明的能力、更大窗口或更高本体上限。
- **真实模型效果未由本页机制证明**：`integration.mjs` 使用真实 DSH 服务但推理是本地确定性模拟适配器；推理选档、自适应切换、手动压缩事务与恢复的通过仅说明受控接线与生命周期行为。真实模型评测的结论与未证项见 [基准、实验与证据口径](Benchmarks-and-Evidence)。
- **版本差异**：`v1.8.1` 的 CHANGELOG 只新增 `0.3.0-rc.1` 的加载层核验（29 个宿主模块存在），没有在该版重跑完整集成；`0.3.0-rc.1` 不等于“完整验证兼容”。详见 [兼容与升级](Compatibility-and-Upgrades)。
- **内部实现的可观察入口**：`quality.js`、`adaptive.js`、`pool.js` 导出纯函数供单测；真实接入断言在 `integration.mjs`；告警文本在 `quality.js`/`adaptive.js`；阈值在 `adaptive.js` 与 `cordis.patch.yml` 两处共同决定实际行为。改任一侧都要同步核对另一侧与测试。

**延伸阅读**：架构决定“怎么改不能坏什么”，[自定义](Customization) 讲“怎么改、怎么装、怎么并存”；[验证与开发](Verification-and-Development) 讲自检命令与测试分层；[它能做什么](What-It-Does) 从使用者角度解释同一机制。

---

继续阅读：[领域技能与随包技能参考 →](Domain-Skills-Reference) · [自定义 →](Customization)
