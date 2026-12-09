# 贡献与维护指南

欢迎参与 `pstack-codex` 的适配与维护。新增或同步技能前，请先阅读 [AGENTS.md](AGENTS.md)，明确本仓库关于新增、适配或重跑测试及代理行为评估的约束。

## 版本管理

- 根目录的 [VERSION](VERSION) 记录技能合集的整体版本。每当一批变更发布到主分支时，在同一批提交中更新 VERSION 和 [插件清单](.codex-plugin/plugin.json) 的 `version`。插件从现有的 `skills/` 目录加载全部技能。
- 各技能在各自的 `UPSTREAM.json` 与根目录 [UPSTREAM.json](UPSTREAM.json) 中独立维护适配版本。

## 新增技能

1. **复制上游文件**：从 `cursor/plugins` 选定的提交复制目标技能到 `skills/<name>/`，一并带入所需的参考文档、脚本、资源和许可证文件。
2. **完成 Codex 适配**：逐项排查 Cursor 专属路径、工具、模型角色、代理类型与关联技能，对尚未适配的依赖作出明确说明；在 `agents/openai.yaml` 中保留上游的手动或自动触发策略。
3. **登记来源与文档**：在技能目录的 `UPSTREAM.json` 中记录实际移植的提交与改动说明，在根目录的 [UPSTREAM.json](UPSTREAM.json) 中登记适配版本和受支持平台，并同步更新 [README 技能列表](README.md#技能列表)（仅将实际验证过的平台标注为已验证）。

> [!NOTE]
> 所有技能都应支持通过 `skill-installer` 单独下载并在仓库外部独立使用。体积较大的运行时依赖应通过安装脚本按固定版本下载，不要将运行时二进制文件或 `node_modules` 提交到 Git。

## 同步上游变更

1. **对比上游差异**：在独立的临时目录中克隆上游仓库，以技能当前记录的提交作为对比基线：

   ```powershell
   git clone https://github.com/cursor/plugins.git upstream-plugins
   git -C upstream-plugins diff <旧提交> <新提交> -- pstack/skills/statechart
   ```

2. **合入并保留本地适配**：将命令中的示例路径替换为目标技能目录，逐项合入适用的改动，并确保不丢失 Codex 本地适配项：
   - **通用**：保留 `agents/openai.yaml` 中的 Codex 调用策略。
   - **`statechart`**：保留 Windows 进程树清理、CRLF 输出解析和隐藏控制台窗口设置。
   - **`correct`**：保留操作授权边界和隔离副本验证要求。
3. **更新记录与复核依赖**：同步更新根目录和技能目录内的 `UPSTREAM.json`，并确认技能目录仍可独立安装。若依赖发生变化，需复核下载来源、SHA256 校验值与 `package-lock.json`，重新安装并验证受影响的功能。
4. **审查与发布**：本仓库不自动合并上游更新。所有同步均应通过可审查的提交或 PR 交付，待 CI 全部通过后，方可将其作为稳定安装版本。

## 本地验证与测试

### 通用包校验

提交前请运行包校验脚本（与 CI 一致）：

```powershell
python -m pip install PyYAML==6.0.3
python scripts/validate_skills.py
```

该脚本会检查 `VERSION` 格式、各技能的元数据、调用策略字段、来源记录一致性及许可证文件。

### statechart 测试

在 Windows x64、Node.js 24 环境下运行：

```powershell
& ./skills/statechart/scripts/setup-runtime.ps1 -Development
npm --prefix ./skills/statechart/scripts test
```

- 默认测试套件会使用真实 TLC 验证违规模型、修复模型及 SVG 渲染输出，并回放上游 Lean 样例。
- 如需验证从 Lean 源文件提取证明，请先将 `$env:LEAN_SYSROOT` 指向包含 `bin/lean.exe` 与 `bin/lake.exe` 的 Lean 4.34.1 工具链目录，再运行上述测试命令；未设置该环境变量时，真实 Lean 编译用例会自动跳过。
- 部分上游用例依赖 Unix 脚本或额外外部工具。在将其纳入 Windows 默认测试套件前，需先完成平台适配并写明运行前提。

### correct 行为验证（历史参考）

`correct` 的[行为验证步骤](tests/correct/README.md)作为历史材料保留。执行时，测试夹具应仅创建在隔离目录中，断言应聚焦于可观察的实际行为，避免绑定模型输出的具体措辞。
