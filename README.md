# Commit Guide Skill

为 Codex 和 OpenCode 提供标准化的 Git 提交流程：审阅变更、生成中文 Conventional Commits 提交信息，并在范围明确时创建单一提交。

## 行为约定

- 优先提交已暂存的变更，不擅自修改暂存区。
- 暂存区为空时，只暂存用户明确要求或当前任务相关的文件。
- 拒绝猜测混合变更的提交范围，也不提交疑似敏感文件。
- 不创建分支、不推送、不修改历史，除非用户另行明确要求。

## 安装

### Codex

全局安装：

```bash
mkdir -p ~/.agents/skills/commit-guide
cp SKILL.md ~/.agents/skills/commit-guide/SKILL.md
```

仅在当前仓库启用时，复制到仓库根目录下的 `.agents/skills/commit-guide/SKILL.md`。

安装后可直接要求“提交当前暂存区的变更”，或在 Codex CLI / IDE 中使用 `$commit-guide` 显式调用。若未立即显示该技能，重启 Codex。

### OpenCode

全局安装：

```bash
mkdir -p ~/.config/opencode/skills/commit-guide
cp SKILL.md ~/.config/opencode/skills/commit-guide/SKILL.md
```

仅在当前仓库启用时，复制到仓库根目录下的 `.opencode/skills/commit-guide/SKILL.md`。

安装后直接提出提交请求，例如“提交当前暂存区的变更”。OpenCode 会根据技能描述按需加载该流程。

## 提交信息

```text
<type>(<scope>): <中文祈使式摘要>
```

支持 `feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore` 和 `revert`。详细流程、提交范围和破坏性变更规则见 [SKILL.md](SKILL.md)。
