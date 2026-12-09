# pstack-codex

[![Verify skills](https://github.com/bobbyz3g/pstack-codex/actions/workflows/verify.yml/badge.svg)](https://github.com/bobbyz3g/pstack-codex/actions/workflows/verify.yml)

本项目将 [cursor/plugins 中的 pstack](https://github.com/cursor/plugins/tree/main/pstack) 技能按需移植并适配到 Codex。每个技能均可独立安装，并明确记录对应的上游提交与验证范围。

> [!NOTE]
> 本项目由社区维护。可以通过本仓库的 marketplace 一次安装完整插件，也可以按需安装单个技能。

## 安装完整插件

在支持 `codex plugin` 的 Codex CLI 中运行以下命令。第一条注册本仓库的 marketplace，第二条安装全部 10 个技能，包含 `poteto-mode` 的四份开发流程。

```shell
codex plugin marketplace add bobbyz3g/pstack-codex --ref main
codex plugin add pstack-codex@pstack-marketplace
```

在 Codex 中输入 `$pstack-codex:poteto-mode` 并描述任务。也可直接调用专项技能，例如 `$pstack-codex:architect`。如果同时装有个人版，带前缀的名称会选中插件版。

使用 `statechart` 执行模型检查时，仍需按该技能的说明准备相应运行时。插件版应从 Codex 显示的插件技能目录运行安装脚本。[statechart 运行说明](skills/statechart/SKILL.md#run)

仓库根目录的 [VERSION](VERSION) 记录技能合集的整体版本，各技能的适配版本见下表，对应的上游固定提交见 [UPSTREAM.json](UPSTREAM.json)。

## 技能列表

| 技能 | 功能简介 | 适配版本 | 验证状态 | 触发方式 |
| --- | --- | --- | --- | --- |
| [poteto-mode](skills/poteto-mode/SKILL.md) | 选择调查、修复、功能开发或重构流程，按需调用 9 个专项技能 | 0.2.1 | Windows 已验证安装发现与任务路由 | 手动 `$poteto-mode` |
| [statechart](skills/statechart/SKILL.md) | 用 TLA+/TLC 检查状态模型，或用 Lean 4.34.1 绘制定理依赖图、证明树并报告证明缺口 | 0.2.0 | Windows x64（Node.js 24） | 手动 `$statechart` |
| [correct](skills/correct/SKILL.md) | 从重复纠错中归纳共因，通过结构、类型、静态检查或行为测试防止重犯 | 0.1.0 | 无平台依赖（已在 Windows 完成行为验证） | 手动 `$correct` |
| [reframe](skills/reframe/SKILL.md) | 辨析需求的潜在歧义，核实领域术语并重写描述 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$reframe` |
| [architect](skills/architect/SKILL.md) | 写实现前比较两种设计，明确状态归属、调用接口和模块边界 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$architect` |
| [why](skills/why/SKILL.md) | 结合提交历史与讨论解释设计原因，严格区分证据与推断 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$why` |
| [how](skills/how/SKILL.md) | 以只读方式梳理代码结构、职责划分与运行流程 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$how` |
| [tdd](skills/tdd/SKILL.md) | 用低成本、可靠的失败测试驱动 Bug 修复 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$tdd` |
| [no-comments](skills/no-comments/SKILL.md) | 审查冗余注释、约束说明与抑制指令，在授权范围内清理 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$no-comments` |
| [no-prose](skills/no-prose/SKILL.md) | 审查代理指令，识别可由代码强制执行的规则，并评估其余说明对实际任务的价值 | 0.1.0 | 无平台依赖（未做行为评估） | 手动 `$no-prose` |

- 其余 `pstack` 技能将按需逐步适配并单独说明验证范围，不代表上游全部技能都能在 Codex 中直接运行。
- `statechart` 目前仅在 Windows x64 上完成验证，macOS、Linux 和 Windows ARM 运行时暂未验证。
- 所有技能均已纳入 CI 包校验（元数据、调用策略、来源记录与许可证），但包校验通过不代表代理行为已经过验证。

## 单个技能的安装与使用

通过 `skill-installer` 安装完成后，技能通常在下一轮对话即可使用；如果技能未出现在列表中，请重启 Codex。

### 任务入口 poteto-mode

从仓库的 `skills/poteto-mode` 目录单独安装入口，四份流程随入口安装。只查原因或比较方案走 Investigation，恢复原有行为走 Bug fix，新增或改变行为走 Feature，保持行为的结构调整走 Refactoring。专项技能可按需另行安装和调用，缺少技能时入口会说明受影响的步骤。

```text
$poteto-mode 导出任务取消后偶尔仍显示成功。先追踪当前调用链，再比较两种状态归属方案。只做设计。
```

这个请求通常先用 `how` 追踪回调，再用 `architect` 比较方案，交付设计后停止。各专项技能也可直接调用。

### 通用技能（reframe、architect、why、how、tdd、no-comments、no-prose）

这批技能均可独立安装，无需 `poteto-mode`、WSL 或额外运行时，任务所需的 Git 历史、项目依赖和工具均由目标项目提供。为与上游保持一致，技能名保留为 `no-comments`（而非 `nocomment`）。

#### 安装

在 Codex 中发送以下请求（也可按需只保留其中的部分目录）：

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

#### 使用示例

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

#### 适配说明

- **子代理降级**：`how` 和 `no-comments` 在允许且支持委派时会使用 1 个独立子代理，否则自动降级为直接完成并说明原因。
- **独立运行**：`no-comments` 已内置审查规范，不依赖 Cursor 的 `comment-sicko` 代理注册、`why` 或 `architect` 技能。与上游略有区别的是，未解决的约束说明和正确性抑制指令不会仅为清理注释而被删除。
- **操作边界**：只读请求不修改文件，结构性修复严格遵循已有授权范围。
- **测试与验证边界**：上述技能在上游均不包含独立测试套件。按本仓库维护约定（见 [AGENTS.md](AGENTS.md)），目前未为它们额外新增或运行代理行为评估；CI 仅执行包校验，不能据此宣称代理行为已验证。（注：`tdd` 在实际修复任务中会指导用户项目编写回归测试，这与技能仓库自身是否自带测试是两回事。）

---

### correct

该技能无需安装脚本、后台进程、WSL 或额外运行时；执行目标项目的检查时，使用该项目自身的开发依赖即可。

#### 安装

在 Codex 中发送：

```text
使用 skill-installer 安装这个技能：
https://github.com/bobbyz3g/pstack-codex/tree/main/skills/correct
```

#### 使用示例

先进行只读调查：

```text
$correct 分析最近一个月支付模块反复出现的错误，引用不同发生实例的证据，并提出防止重犯的方案。暂时不要修改文件。
```

确认方案后再授权实施：

```text
$correct 根据刚才的证据，为重复出现的金额校验问题实现最小有效约束。
保持公开接口不变，在隔离副本中证明新检查能拦住历史错误，再验证修复后通过。不要提交。
```

#### 使用约定与适配说明

- **默认只读**：仅输入 `$correct` 时默认先做调查，明确要求修复后才修改文件；提交、推送等操作遵循既有授权，不会因调用技能而自动发生。
- **无自动钩子**：不会安装自动纠错钩子，也不会在每次纠错时自动触发。
- **重复计数规则**：判定“重复错误”需要至少两个独立发生实例，同一次错误的提交、评审评论与修复不重复计数。
- **防重犯优先级与验证**：保留上游“结构 → 类型 → 可操作检查 → 行为测试 → 文档”的优先顺序，并补充了范围控制、只读边界、隔离复现以及证据不足时的处理逻辑。详细验证方法与局限见 [correct 行为验证](tests/correct/README.md)。

---

### statechart

#### 环境要求

- [Node.js 24](https://nodejs.org/en/download)（包含 npm）
- 无需 WSL，无需预装 Java

#### 安装

**方式一：通过 Codex 安装（推荐）**

在 Codex 中发送：

```text
使用 skill-installer 安装这个技能，并按照 SKILL.md 完成运行依赖安装：
https://github.com/bobbyz3g/pstack-codex/tree/main/skills/statechart
```

**方式二：在 PowerShell 中手动安装**

```powershell
git clone https://github.com/bobbyz3g/pstack-codex.git
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
$skillParent = Join-Path $codexRoot 'skills'
$skillDir = Join-Path $skillParent 'statechart'
if (Test-Path -LiteralPath $skillDir) { throw 'statechart 已安装，请按“升级技能”中的步骤升级。' }
New-Item -ItemType Directory -Force -Path $skillParent | Out-Null
Copy-Item -LiteralPath './pstack-codex/skills/statechart' -Destination $skillDir -Recurse
& "$skillDir/scripts/setup-runtime.ps1"
```

安装脚本会从 GitHub Releases 和 npm 获取固定版本的 Temurin JRE、TLC（附 SHA256 校验）以及由锁文件固定版本的 Pele。所有文件均写入技能目录内，不修改系统 `PATH`。

如果 PowerShell 提示脚本执行受策略限制，可仅针对本次运行临时放行（不会修改系统或用户的永久执行策略）：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$skillDir/scripts/setup-runtime.ps1"
```

#### 使用 TLA+ / TLC 检查状态模型

在 Codex 中直接通过 `$statechart` 描述状态与待检性质：

```text
$statechart
我准备实现一个支持取消和重试的后台任务。
请检查“取消被接受后不能再变成成功”和“旧执行的回调不能改变新执行”。
先明确状态、事件和假设，再运行 TLC，给出状态图及违规路径。暂时不要写业务代码。
```

也可以在命令行中直接检查已有模型：

```powershell
& "$skillDir/scripts/statechart.ps1" 'C:/models/Task.tla' --out 'C:/models/task-result'
node "$skillDir/scripts/render-chart.mjs" 'C:/models/task-result/chart.mmd'
```

- `--out` 必须指向尚不存在的新目录或空目录。运行后通常会生成 `report.md`、`chart.mmd` 和 `tlc.out`，渲染脚本另行生成 `chart.svg`。当状态数超出图表上限时，可能仅绘制违规路径或不生成图，具体请以 `report.md` 为准。
- **退出码说明**：
  - `0`：配置中的检查全部通过
  - `1`：发现违规（属于正常检查结果）
  - `2`：运行失败
- 报告中的未完成检查不能视为通过。模型结论仅在明确的前提假设与建模范围内成立，不能替代真实代码复现。

#### 检查 Lean 4 证明

如果仅需检查 Lean 4 证明，无需安装 Java。准备好 Windows x64 版 Lean 4.34.1 后，将工具链目录设为环境变量 `LEAN_SYSROOT`，或将对应版本的 `lean.exe` 与 `lake.exe` 加入 `PATH`，即可运行：

```powershell
& "$skillDir/scripts/statechart.ps1" 'C:/models/Example.lean' 'Example.main' --out 'C:/models/example-proof'
```

- 建议优先查看 `report.md` 和 `lemmas.mmd`，需要逐步跟踪证明细节时再查看 `proof.mmd`。
- 退出码 `1` 表示存在审计发现（例如 `sorry`、未关闭的目标、原生计算或自定义公理）。
- 检查 Lake 项目时，请在临时副本中运行，以免在工作区内生成 Lake 产物。

#### 本地适配说明

- 通过 `agents/openai.yaml` 保留上游的手动触发策略。
- 提供 PowerShell 启动脚本与可重复执行的依赖安装脚本。
- 适配 Windows 进程树清理与临时目录环境变量处理。
- 隐藏 Java/TLC 等后台子进程的控制台窗口。
- 修复 Windows CRLF 输出导致 TLC 违规消息解析失败的问题。
- 借助临时目录联接（junction）避免 JVM 启动参数损坏含中文的模型路径，不复制或修改源模型。
- 内置固定版本的 SVG 渲染器，以及真实 TLC、路径处理、输出保护和进程清理测试。
- 同步上游 SANY 行列诊断与父状态入口箭头修复，覆盖中文路径下的解析错误及 SVG 标题栏避让。

> [!WARNING]
> 在权限受限的沙箱环境中，`taskkill` 或临时目录清理可能因权限不足而失败。遇到此类情况应明确报告失败，不可将任务当作已正确取消。若遇到临时目录权限报错，可将当前进程的 `TEMP` 和 `TMP` 指向已有的可写临时目录。

## 升级技能

1. **检查本地改动**：升级前，将本地已安装的技能目录与对应旧版本的发布文件比对，确认是否存在自行修改或新增的文件。如存在本地改动或无法确认旧版本，请先保留旧副本；确认无改动时，也可在替换期间暂存旧副本，待新版验证通过后再删除。
2. **替换目录并更新依赖**：用新版本完整替换对应的技能目录。升级 `statechart` 时，还需重新执行 `setup-runtime.ps1`。
3. **验证安装**：核对技能版本号以及 Codex 实际识别的技能路径；对于 `statechart`，建议通过安装后的入口运行一个示例确认正常。

## 开发与验证

本仓库固定到经过验证的上游提交，不会静默跟随上游 `main` 分支。详细的来源与适配记录见根目录的 [UPSTREAM.json](UPSTREAM.json) 以及各技能目录下的 `UPSTREAM.json`；新增技能、同步上游与维护规范见 [CONTRIBUTING.md](CONTRIBUTING.md) 和 [AGENTS.md](AGENTS.md)。

本地开发验证：

```powershell
python -m pip install PyYAML==6.0.3
python scripts/validate_skills.py
& ./skills/statechart/scripts/setup-runtime.ps1 -Development
npm --prefix ./skills/statechart/scripts test
```

CI 会自动校验全部技能的安装元数据、调用策略、来源一致性与许可证，并在 Windows 环境下运行 `statechart` 的单元测试和集成测试。`correct` 的代理行为评估需单独执行，CI 包校验不代表代理行为已验证。上游保留的完整测试（`test:upstream`）依赖 Unix shebang、外部工具及其他环境假设，不在本仓库的 Windows 兼容承诺范围内。

## 许可证与来源

本项目保留 `pstack` 原作者 Lauren Tan 的 [MIT 许可证](LICENSE) 及各技能目录内的许可证副本。Java、TLC 和 Pele 遵循各自原有许可证，运行时文件与 `node_modules` 不提交至 Git 仓库。
