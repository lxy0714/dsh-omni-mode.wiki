# 安装、升级与卸载

本页把仓库里分散在 [README.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md)、[docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)、[docs/migration-rollback.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/migration-rollback.md) 与 [docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md) 的安装信息整理成一条可操作路径。涉及命令均来自仓库文档；本页不声称实际执行过安装。

**本页目录**

- [安装前检查](#安装前检查)
- [标准安装：GitHub 固定 tag](#标准安装github-固定-tag)
- [Release／TGZ 安装](#releasetgz-安装)
- [从本地源码安装](#从本地源码安装)
- [旧本地包迁移](#旧本地包迁移)
- [安装后确认](#安装后确认)
- [升级](#升级)
- [回滚](#回滚)
- [卸载](#卸载)
- [常见安装注意事项](#常见安装注意事项)

## 安装前检查

| 项目 | 要求或事实 | 说明 |
|---|---|---|
| DSH 版本 | 当前 `v1.8.1` 只接受六个确切版本：`0.2.2-rc.1`、`0.2.2-rc.2`、`0.2.2-rc.3`、`0.2.2-rc.4`、`0.2.2-rc.5`、`0.3.0-rc.1` | 未列出版本不会适配；不要用兼容豁免或强制覆盖。详见 [兼容与升级](Compatibility-and-Upgrades) |
| Node.js | `>=24.9.0`（`package.json` 的 `engines.node`） | 文档记录本机测试使用 `24.22.1`；CI 使用 Node `24.9.0` 与 `24` |
| 分发渠道 | GitHub 仓库与 Releases（TGZ） | **未发布 npm**；清单 `private: true` 用于防止误发布，不影响 GitHub 或 TGZ 安装 |
| 构建步骤 | 不需要用户编译 | 运行时是普通 JavaScript；开发验证使用 `npm ci --ignore-scripts` 另行安装测试依赖 |
| 账号／凭据 | 插件本身不需要额外 API key | 你的模型供应商、宿主登录与外部工具仍由 DSH 宿主配置；Agent 任务可能调用它们 |
| 安装入口 | `dsh plugin` CLI 或 DSH 插件管理器 | 桌面用户应使用应用自己的插件管理器及**实际 profile**；命令里的 `web` 只是示例 |

> 当前版本号以 [package.json](https://github.com/lxy0714/dsh-omni-mode/blob/main/package.json) 的 `1.8.1` 和 [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md) 的 `1.8.1` 条目为准。

## 标准安装：GitHub 固定 tag

README 给出的当前正式版命令：

```sh
# 当前正式版 / current release
dsh plugin --profile web add github:lxy0714/dsh-omni-mode#v1.8.1
```

执行前把 `web` 换成你实际使用的 DSH profile 名；如果你使用的是桌面应用，按其自带插件管理器入口添加固定版本，不要把某个示例 profile 原样套到所有部署。

安装完成后：

1. **重启 DSH 引擎**。
2. **新建对话**。
3. 在会话预设中选择「**全能模式**」（preset ID 为 `omni`）。

README 特别说明：**既有运行会话不会自动切换到新修订**；安装、升级或修改代码后都应重启引擎并新建对话验证。正在运行的 Agent 保留其原修订，重启／恢复按记录的预设 ID 加载当前定义（[docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)）。

## Release／TGZ 安装

README 与发行说明给出的另一条路径：

1. 打开 [Releases](https://github.com/lxy0714/dsh-omni-mode/releases)，下载**固定版本**的发行附件 TGZ。
2. 通过 **DSH 插件管理器**添加该 TGZ；桌面应用使用自己的插件管理入口。
3. 重启 DSH 引擎，新建对话并选择「全能模式」。

仓库的 [.github/workflows/release.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/release.yml) 显示发布工作流会执行 `npm run verify`、`npm pack --ignore-scripts --pack-destination artifacts`，生成 `.tgz` 与 `SHA256SUMS.txt`，再用 `gh release create` 创建双语 Release。该工作流是手工 `workflow_dispatch`，要求输入标签与 `package.json` 版本一致，并核对 [docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md) 中的发行门禁标记。下载附件后可按该文件核对校验和；本 Wiki 没有联网验证 Release 页面当前列出的附件。

## 从本地源码安装

想修改预设或调试 fork 时，文档推荐先 clone／fork 到自己的源码目录：

```sh
git clone https://github.com/lxy0714/dsh-omni-mode.git
cd dsh-omni-mode
npm ci --ignore-scripts
npm run verify
```

修改自己的源码后，把**修改后目录的绝对路径**交给 DSH 插件管理器安装（不要改包管理器缓存里的文件，升级可能覆盖它）。文档中的本机路径示例仅用于展示迁移流程，不是所有用户都要采用的目录。安装后重启引擎并新建会话验证；普通运行时 JavaScript 无需额外构建。

更完整的入口文件、配置与验证流程见 [自定义](Customization)。

## 旧本地包迁移

1. 旧本地包 `@local/dsh-omni-preset` 与本包一样声明预设 ID `omni`，**不能同时启用**。
2. 先保留旧包源码备份。
3. 通过插件管理器移除旧包（或按迁移文档中使用的 `dsh plugin --profile <profile> remove @local/dsh-omni-preset`）。
4. 再安装本包固定版本，或从已发布 tag／TGZ 安装。
5. 重启引擎，新建对话并选择「全能模式」。

不要手工删除其他插件或整个 profile，也不要删除会话数据。

> [docs/migration-rollback.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/migration-rollback.md) 中的 `/root/...` profile、旧包版本与日期是一次特定机器的历史记录；该文档还保留当时的版本门禁与「整体行为验收未通过」说明，属于历史基线，不应照抄为本机安装路径或当前版本结论。迁移方法（备份、移除旧包、安装固定版本、回滚）仍可参考。

## 安装后确认

仓库文档给出的确认项：

- 预设列表中只有**一个** `omni` 条目，显示名为「全能模式」。
- 新建对话能够使用该预设，并按任务需要加载随包技能（仓库实际包含 13 个技能目录：grilling、omni-method、omni-code-media 与 10 个领域技能；文档中「11 个专业技能」通常指 10 个领域技能加 `omni-code-media`）。
- 代码视觉只有在显式准备好 resvg 工具环境、FFmpeg/ffprobe 与授权字体后才能真实出片；未准备时应明确报告阻塞，而不是假装成功。准备步骤见 [能力与边界](Capabilities-and-Boundaries)。
- 安装态的普通 `doctor`／`status` 只说明本地 CLI 安装状态；`doctor --test` 的契约测试文件不随安装包分发，安装态请求自检会诚实返回 unsupported，并不代表预设坏了。详见 [验证与开发](Verification-and-Development)。

如果只是想排查基本配置，可在找到实际包根目录 `<包根>` 后运行：

```sh
node <包根>/capabilities/runner.mjs doctor
node <包根>/capabilities/runner.mjs status
```

## 升级

推荐流程（以文档为准）：

1. **备份**你改过的源码、fork 或本地配置；不要只依赖包管理器里的副本。
2. 阅读目标版本的 [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md) 与 [Releases](https://github.com/lxy0714/dsh-omni-mode/releases)，确认其 DSH 兼容范围。
3. 通过插件管理器移除旧版本，再安装固定新版本（GitHub tag 或对应 TGZ）。
4. 重启 DSH 引擎，新建对话，重新选择「全能模式」。

关于 `v1.8.1`：它只把 `0.3.0-rc.1` 纳入兼容门禁并同步开发依赖与 lock；功能、预设 ID、权限与外发边界未改。但 `0.3.0-rc.1` 仅核过加载层，长期使用前应自行按验证文档复跑完整集成，见 [兼容与升级](Compatibility-and-Upgrades)。

## 回滚

回滚使用**之前可用的 tag 或 TGZ**，并确保该版本满足它自己的宿主兼容范围：

1. 通过插件管理器移除当前包（或按安装来源使用对应说明符）。
2. 安装之前的固定版本 tag／TGZ，或恢复备份的源码后按本地目录安装。
3. 重启引擎，新建对话，确认预设回到目标版本。

各版本门禁不同（依据 [CHANGELOG.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/CHANGELOG.md) 与 [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)）：

| 目标版本 | 该版本的 DSH 门禁 | 备注 |
|---|---|---|
| `v1.8.1`（当前） | `0.2.2-rc.1`–`rc.5` 与 `0.3.0-rc.1` | `0.3.0-rc.1` 仅加载层核验 |
| `v1.8.0` | `0.2.2-rc.1`–`rc.5` 五个确切版本 | 历史标签不改写，不含 `0.3.0-rc.1` 门禁 |
| `v1.7.0` | 原 `0.2.2-rc.1`–`rc.3` 门禁 | 历史标签保留；功能为原 1.7 范围 |
| 更早版本 | 以各版本自己的清单与文档为准 | 不要默认把新版本门禁套到旧 tag 上 |

回滚是回到迁移前可用状态，**不是删除用户数据**：不要删除 profile 的其他设置、会话或无关插件；删除任何目录前先确认绝对路径确实是目标目录。

## 卸载

1. 使用插件管理器或 `dsh plugin --profile <profile> remove dsh-omni-mode`（按你的实际安装来源／profile）。
2. 重启 DSH 引擎。
3. 只移除本插件；不要删除整个 profile、会话历史或其他插件数据。

代码视觉使用的独立 resvg 工具环境、系统 FFmpeg/ffprobe、授权字体与素材属于用户自行准备的外部依赖，不随包安装；是否清理由你单独决定。卸载预设不会自动撤掉你在外部安装的 Node 包或系统软件。

## 常见安装注意事项

- **不要用豁免强装未列出宿主版本**：新 DSH 可能改变生命周期、会话或组合接口；应先在隔离环境实测。
- **不要同时启用声明相同 `omni` ID 的两个包**：旧 `@local/dsh-omni-preset`、上游 `dsh-omni-mode` 与只改了显示名的 fork 都可能冲突。
- **不要在升级后继续用旧会话下结论**：既有运行会话保留旧修订；请新建对话验证新版本是否生效。
- **不要把 `web` 当通用 profile**：它只是 README 的示例；使用你实际的 profile，桌面端使用自己的插件管理器。
- **不要把「装上」当成「所有工具已可用」**：模型选择、外部插件、账号、工具可见性、审批档位仍由宿主和配置决定。
- **不要跳过源码信任判断**：安装第三方插件会在 DSH Host 执行普通插件代码；工具审批不是插件代码沙箱。请审查源码，在隔离环境试用不熟悉的改动（[SECURITY.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/SECURITY.md)）。
- **不要急着装渲染依赖**：代码视觉的 resvg、FFmpeg 与字体不会在预设激活或渲染时被静默安装；需要你显式准备并授权。

**仓库出处**

- [README.md — 安装、升级、卸载与反馈](https://github.com/lxy0714/dsh-omni-mode/blob/main/README.md)
- [docs/compatibility.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/compatibility.md)
- [docs/migration-rollback.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/migration-rollback.md)
- [docs/release-notes.md](https://github.com/lxy0714/dsh-omni-mode/blob/main/docs/release-notes.md)
- [.github/workflows/release.yml](https://github.com/lxy0714/dsh-omni-mode/blob/main/.github/workflows/release.yml)

---

下一步：[它能做什么 →](What-It-Does) · 遇到问题看 [FAQ](FAQ) 或 [兼容与升级](Compatibility-and-Upgrades)
