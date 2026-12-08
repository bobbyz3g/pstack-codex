# 维护方式

## 版本号

根目录 `VERSION` 使用 `主版本.次版本.修订号` 标识技能合集。将一批技能变更发布到主分支时，在同一批提交中更新一次整体版本。各技能独立维护适配版本，并在各自的 `UPSTREAM.json` 中固定上游提交。

## 添加一个技能

1. 从 `cursor/plugins` 的明确提交复制目标技能到 `skills/<name>/`，保留所需 references、scripts、assets 和许可证。
2. 检查 Cursor 专属路径、工具、模型角色、代理类型和关联技能。没有完成适配的依赖要明确标出，不要宣称独立可用。
3. 用 `agents/openai.yaml` 表达 Codex 调用策略。保留上游原有的手动或自动触发意图。
4. 在技能的 `UPSTREAM.json` 记录来源提交和改动；在根目录 `UPSTREAM.json` 登记版本及平台。
5. 遵循 [AGENTS.md](AGENTS.md) 的测试约束：上游没有测试，就不新增本地测试、夹具、评估框架或代理行为评估，除非用户明确要求。上游已有测试时，按变更范围沿用和适配。包格式检查不等于行为验证。
6. 更新 README 技能表。未运行验证的平台不能标成已验证。

技能目录必须自包含：通过 skill-installer 单独下载后，不应依赖仓库根目录的运行脚本。体积较大的运行时通过固定版本的安装脚本准备，不提交二进制或 node_modules。

## 同步上游

在独立临时目录获取上游，以技能记录的提交为旧基线：

```powershell
git clone https://github.com/cursor/plugins.git upstream-plugins
git -C upstream-plugins diff <旧提交> <新提交> -- pstack/skills/statechart
```

先看上游改动，再将适用部分带入本仓库。不要用整个上游文件夹覆盖适配版。按目标技能替换示例路径。保留 Codex 调用策略；statechart 还需保留 Windows 进程管理、CRLF 解析和隐藏窗口设置，correct 需保留授权边界与隔离验证要求。

更新后：

1. 按需运行依赖安装；上游已有测试时运行相关测试，没有则遵循上述约束。
2. 确认技能可以独立安装；statechart 还需检查违规模型、修复模型及 SVG 输出。
3. 检查下载地址、SHA256 和 npm 锁文件；依赖更新须重新验证。
4. 更新根目录与技能内的来源记录。未同步的其他技能保持原提交。
5. 通过一个可审查的提交或 PR 交付；只有 CI 通过的提交才适合作为稳定安装版本。

不要自动合并上游更新或把未验证的代码自动发布成稳定版。

## statechart 测试

Windows x64、Node.js 24：

```powershell
& ./skills/statechart/scripts/setup-runtime.ps1 -Development
npm --prefix ./skills/statechart/scripts test
```

测试覆盖图生成、TLC 消息解析（包括 CRLF）、编译流水线，以及真实 TLC 的违规/通过模型、中文和空格路径、已有输出保护、SVG 渲染、PowerShell 启动和进程树清理。

默认测试也回放上游 Lean 样例，核对报告、图和退出码，并使用锁定版本的 Pele 和 Mermaid 验证渲染。要从源文件实际提取证明，把 `$env:LEAN_SYSROOT` 设为含 `bin/lean.exe` 和 `bin/lake.exe` 的 Lean 4.34.1 工具链目录，再运行同一命令。未设置该变量时，测试会跳过真实 Lean 编译。

不要在默认测试中直接运行所有上游测试：其中部分依赖可直接执行的 Unix 脚本和额外工具。若扩展这部分覆盖，应单独完成平台适配并说明所需条件。

## correct 与通用包验证

```powershell
python -m pip install PyYAML==6.0.3
python scripts/validate_skills.py
```

这条命令也在 CI 运行，检查技能发现所需元数据、调用策略、来源记录和许可证。它不执行代理，不证明指令会被正确遵循。

correct 已有的 [行为验证步骤](tests/correct/README.md) 作为历史验证材料保留。上游没有测试，后续修改不默认新增或重跑这些行为评估；仅在用户明确要求时执行。不要把测试夹具复制进用户的业务仓库，也不要把模型输出措辞作为断言。
