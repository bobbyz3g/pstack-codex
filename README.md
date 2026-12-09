# pstack-codex

[![Verify skills](https://github.com/bobbyz3g/pstack-codex/actions/workflows/verify.yml/badge.svg)](https://github.com/bobbyz3g/pstack-codex/actions/workflows/verify.yml)

将 [cursor/plugins 的 pstack](https://github.com/cursor/plugins/tree/main/pstack) 技能逐个适配到 Codex。每个技能独立安装、记录上游版本和验证范围。

[VERSION](VERSION) 记录这套 Codex 技能合集的整体版本。下表列出各技能的适配版本；每个技能对应的上游提交见 [UPSTREAM.json](UPSTREAM.json)。

这是社区适配仓库，不是 Cursor 或 OpenAI 的官方插件。当前按技能目录分发，尚不提供整套 marketplace 插件安装。

## 技能

| 技能 | 功能 | 适配版本 | 验证平台 | 触发方式 |
| --- | --- | --- | --- | --- |
| [statechart](skills/statechart/SKILL.md) | 用 TLA+/TLC 检查状态模型，或用 Lean 4.34.1 绘制定理依赖图、证明树并报告证明缺口 | 0.2.0 | Windows x64，Node.js 24 | 手动 `$statechart` |
| [correct](skills/correct/SKILL.md) | 从重复纠错中找出共同原因，用结构、类型、检查或行为测试防止重犯 | 0.1.0 | Windows 上完成行为验证；技能本身无平台依赖 | 手动 `$correct` |
| [reframe](skills/reframe/SKILL.md) | 区分需求的可能含义，核实领域术语并重写描述 | 0.1.0 | 无平台依赖；未做行为评估 | 手动 `$reframe` |
| [architect](skills/architect/SKILL.md) | 写实现前比较两种设计，明确状态归属、调用接口和模块边界 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$architect` |
| [why](skills/why/SKILL.md) | 根据提交与讨论解释设计原因，区分证据和推断 | 0.1.0 | 无平台依赖；未做行为评估 | 手动 `$why` |
| [how](skills/how/SKILL.md) | 只读解释代码结构、职责和运行流程 | 0.1.0 | 无平台依赖；未做行为评估 | 手动 `$how` |
| [tdd](skills/tdd/SKILL.md) | 用便宜且可靠的失败测试驱动 Bug 修复 | 0.1.0 | 无平台依赖；未做行为评估 | 手动 `$tdd` |
| [no-comments](skills/no-comments/SKILL.md) | 审查冗余注释、约束和抑制指令，在授权范围内清理 | 0.1.0 | 无平台依赖；未做行为评估 | 手动 `$no-comments` |
| [no-prose](skills/no-prose/SKILL.md) | 审查代理指令，识别可由代码执行的规则，评估其余说明对实际任务的作用 | 0.1.0 | 无平台依赖，已做包校验 | 手动 `$no-prose` |

其他 pstack 技能按需适配，并分别说明验证范围，不代表上游全部技能都能在 Codex 中直接运行。statechart 的 macOS、Linux 和 Windows ARM 运行时暂未验证。

## 安装和使用 reframe、architect、why、how、tdd、no-comments、no-prose

这些技能均可独立安装，无需 poteto-mode、WSL 或额外运行时。任务本身需要的 Git 历史、项目依赖和可用工具由目标项目提供。保留上游名称 `no-comments`，不是 `nocomment`。

在 Codex 中发送下面的安装请求，也可以只选择其中一个目录：

```text
使用 skill-installer 从 bobbyz3g/pstack-codex 安装以下技能：
skills/reframe
skills/architect
skills/why
skills/how
skills/tdd
skills/no-comments
skills/no-prose
```

安装后下一轮使用；若未出现，重启 Codex。示例：

```text
$reframe 根据导出模块的代码和领域文档，区分“任务”和“执行”，核实术语并重写需求。

$architect 导出任务取消后仍会收到成功回调。请比较两种状态归属方案，分别给出调用接口，并推荐一种。只做设计。

$why 为什么订单模块使用异步回调？查阅相关提交和讨论，只读回答，指出证据缺口。

$how 解释订单取消从 API 到执行器的调用流程和状态归属，不修改文件。

$tdd 修复报价接口接受负折扣的问题。先运行能复现错误的测试，再修复，不提交。

$no-comments 只读审查当前分支改动中的注释，指出冗余说明和需要保留的约束。

$no-comments 按刚才的审查清理冗余注释，保留公共 API 文档和未解决约束，不改业务行为、不提交。

$no-prose 只读审查根目录的 AGENTS.md。逐条指出哪些规则已有代码或 CI 保证，哪些仍需要维护者判断，并给出依据。
```

`how` 和 `no-comments` 在允许且支持委派时使用一个独立子代理，否则直接完成并说明降级。`no-comments` 自带审查说明，不依赖 Cursor 的 comment-sicko 注册、why 或 architect 技能；与上游不同，未解决的约束和正确性抑制不能仅为清理注释而删除。只读请求不改文件，结构性修复遵循已有授权范围。

上游 0.15.42 中这四个技能目录均只有 SKILL.md，没有各自的测试套件。按本仓库维护者要求，本次未新增或运行技能行为测试；已有 CI 包校验仍会检查元数据和来源记录，不能据此宣称代理行为已验证。`tdd` 在实际修复任务中指导用户项目编写回归测试，与技能仓库自身是否有测试是两回事。

## 安装和使用 correct

在 Codex 中发送：

```text
使用 skill-installer 安装这个技能：
https://github.com/bobbyz3g/pstack-codex/tree/main/skills/correct
```

下一轮对话即可使用；若未出现，重启 Codex。它没有安装脚本、后台进程或额外运行时，不需要 WSL。执行目标项目的检查仍需要该项目自己的开发依赖。

先只读调查：

```text
$correct 分析最近一个月支付模块反复出现的错误，引用不同发生实例的证据，并提出防止重犯的方案。暂时不要修改文件。
```

授权实施：

```text
$correct 根据刚才的证据，为重复出现的金额校验问题实现最小有效约束。
保持公开接口不变，在隔离副本中证明新检查能拦住历史错误，再验证修复后通过。不要提交。
```

只输入 `$correct` 默认先调查；明确要求修复才修改文件。提交、推送等操作遵循已有授权，不会因调用技能自动发生。技能不会安装自动纠错钩子，也不会为每次纠错自动运行。重复错误需要至少两个独立实例，同一次错误的提交、评论和修复不重复计数。

适配保留上游“结构 → 类型 → 可操作检查 → 行为测试 → 文档”的优先顺序，并补充范围控制、只读边界、隔离复现和证据不足时的处理。验证方法与局限见 [correct 行为验证](tests/correct/README.md)。

## 安装 statechart

先安装 [Node.js 24](https://nodejs.org/en/download)（包含 npm）。不需要 WSL，不需要预装 Java。

在 Codex 中发送：

```text
使用 skill-installer 安装这个技能，并按照 SKILL.md 完成运行依赖安装：
https://github.com/bobbyz3g/pstack-codex/tree/main/skills/statechart
```

也可以手动安装。在 PowerShell 中运行：

```powershell
git clone https://github.com/bobbyz3g/pstack-codex.git
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
$skillParent = Join-Path $codexRoot 'skills'
$skillDir = Join-Path $skillParent 'statechart'
if (Test-Path -LiteralPath $skillDir) { throw 'statechart 已安装，请按“更新与维护”中的步骤升级。' }
New-Item -ItemType Directory -Force -Path $skillParent | Out-Null
Copy-Item -LiteralPath './pstack-codex/skills/statechart' -Destination $skillDir -Recurse
& "$skillDir/scripts/setup-runtime.ps1"
```

安装脚本会下载固定版本的 Temurin JRE 和 TLC，验证 SHA256，并通过 npm 锁文件安装 Pele。文件只写入技能目录，不修改系统 PATH。需要访问 GitHub Releases 和 npm。

若 PowerShell 提示脚本执行被策略禁止，可为这一次执行使用：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$skillDir/scripts/setup-runtime.ps1"
```

这不会修改系统或用户的永久执行策略。安装后在新一轮对话中使用 `$statechart`；如果未出现，重启 Codex。

## 使用 statechart

```text
$statechart
我准备实现一个支持取消和重试的后台任务。
请检查“取消被接受后不能再变成成功”和“旧执行的回调不能改变新执行”。
先明确状态、事件和假设，再运行 TLC，给出状态图及违规路径。暂时不要写业务代码。
```

也可以直接运行已有模型：

```powershell
& "$skillDir/scripts/statechart.ps1" 'C:/models/Task.tla' --out 'C:/models/task-result'
node "$skillDir/scripts/render-chart.mjs" 'C:/models/task-result/chart.mmd'
```

`--out` 必须是新目录或空目录。通常输出 `report.md`、`chart.mmd`、`tlc.out`；渲染脚本另外生成 `chart.svg`。超过图的状态预算时，可能只画违规路径，或不生成图，具体以报告为准。

退出码：`0` 表示配置中的检查通过；`1` 表示发现违规，是正常检查结果；`2` 表示运行失败。报告中的未完成检查不能视为通过。模型结论只适用于明确的假设和范围，不能代替真实代码复现。

### 检查 Lean 4 证明

准备 Windows x64 的 Lean 4.34.1，将工具链目录设为 `LEAN_SYSROOT`，或将对应版本的 `lean.exe` 和 `lake.exe` 加入 PATH。独立的 Lean 检查无需安装 Java。下面的命令生成引理依赖图、证明报告和可用的证明树：

```powershell
& "$skillDir/scripts/statechart.ps1" 'C:/models/Example.lean' 'Example.main' --out 'C:/models/example-proof'
```

先看 `report.md` 和 `lemmas.mmd`，需要逐步查看证明时再看 `proof.mmd`。退出码 `1` 表示存在审计发现，例如 `sorry`、未关闭的目标、原生计算或自定义公理。Lake 项目请在临时副本中运行，以免在工作区生成 Lake 文件。

## statechart 本地适配内容

- 使用 `agents/openai.yaml` 保留上游的手动触发意图。
- 增加 PowerShell 启动和可重复执行的依赖安装脚本。
- 适配 Windows 进程树清理与临时目录变量。
- 隐藏 Java/TLC 等后台子进程的控制台窗口。
- 修复 Windows CRLF 输出导致 TLC 违规消息解析失败的问题。
- 使用临时目录联接避免 JVM 启动参数损坏中文模型路径；不复制或修改源模型。
- 提供固定版本的 SVG 渲染器，以及真实 TLC、路径、输出保护和进程清理测试。
- 同步上游 `bf0c7cd` 的 SANY 行列诊断和父状态入口箭头修复，覆盖中文路径下的解析错误及 SVG 标题栏避让。

在限制较强的沙箱中，`taskkill` 或临时目录清理可能需要额外权限。此时应报告失败，不能将任务当作已正确取消。遇到临时目录权限错误，可将本次进程的 `TEMP` 和 `TMP` 指向已有的可写 scratch 目录。

## 更新与维护

升级前，将已安装的技能与其对应旧版本的发布文件比对，检查本地修改和自行添加的文件。发现本地改动或无法确认旧版本时，保留旧副本。确认没有本地改动时，可在替换期间临时保留旧副本，待新版验证通过后删除。

用新版本完整替换对应技能目录。statechart 还需重新执行 `setup-runtime.ps1`。核对安装版本和 Codex 识别的技能路径；对于 statechart，再通过安装后的入口运行一个示例。

来源与适配记录见 [UPSTREAM.json](UPSTREAM.json)，每个技能也携带自己的来源记录。仓库固定到已验证的上游提交，不会静默跟随 `main`。新增技能及同步流程见 [CONTRIBUTING.md](CONTRIBUTING.md)。


开发验证：

```powershell
python -m pip install PyYAML==6.0.3
python scripts/validate_skills.py
& ./skills/statechart/scripts/setup-runtime.ps1 -Development
npm --prefix ./skills/statechart/scripts test
```

CI 验证所有技能的安装元数据、调用策略、来源一致性和许可证，并运行 statechart 单元测试及 Windows 集成测试。correct 的代理行为评估单独执行，不把包校验宣称为行为验证。保留的上游完整测试中有 Unix shebang、外部工具和额外依赖假设，`test:upstream` 不属于本仓库的 Windows 兼容承诺。

## 许可证与来源

保留 pstack 原作者 Lauren Tan 的 [MIT 许可证](LICENSE)及技能内的许可证副本。Java、TLC 和 Pele 使用各自的许可证，运行时和 `node_modules` 不提交到 Git。
