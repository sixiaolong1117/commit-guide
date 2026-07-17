# Commit Guide Skill

标准化的 Git 提交流程。使用中文提交信息，遵循约定式提交格式。

## 安装

选择你使用的 AI 编程工具，执行对应的安装步骤即可将 Skill 安装到系统并注册 `/commit` 命令。

---

### OpenCode

#### 1. 安装 Skill（系统全局）

```bash
mkdir -p ~/.config/opencode/skills/commit-guide
cp SKILL.md ~/.config/opencode/skills/commit-guide/SKILL.md
```

#### 2. 注册 `/commit` 命令

```bash
mkdir -p ~/.config/opencode/commands
cat > ~/.config/opencode/commands/commit.md << 'EOF'
---
description: 生成规范的 Git 提交信息并执行提交
---
请根据当前暂存区的变更，执行标准化提交流程：

1. 运行 `git status` 检查状态
2. 运行 `git diff --cached` 查看暂存差异
3. 根据变更内容，生成符合 Conventional Commits 规范的中文提交信息
4. 执行 `git commit -m "提交信息"`

暂存区变更如下：
!`git diff --cached`
EOF
```

#### 3. 使用

在 OpenCode TUI 中输入 `/commit` 即可触发。

---

### Codex

#### 1. 安装 Skill（系统全局）

```bash
mkdir -p ~/.agents/skills/commit-guide
cp SKILL.md ~/.agents/skills/commit-guide/SKILL.md
```

#### 2. 注册 `/commit` 命令

```bash
mkdir -p ~/.agents/skills/commit
cat > ~/.agents/skills/commit/SKILL.md << 'EOF'
---
name: commit
description: "当用户请求提交代码或输入 /commit 时，执行标准化 Git 提交流程"
---

# 提交流程

当用户请求提交代码时，执行以下操作：

1. 运行 `git status` 查看变更
2. 运行 `git diff --cached` 查看暂存差异
3. 根据变更内容生成符合 Conventional Commits 规范的中文提交信息
4. 向用户展示并等待确认
5. 确认后执行 `git commit -m <信息>`
6. 输出提交结果
EOF
```

#### 3. 使用

在 Codex 中输入 `$commit` 或 `/commit` 即可触发。

---

### Copilot CLI

#### 1. 安装 Skill（系统全局）

```bash
mkdir -p ~/.copilot/skills/commit-guide
cp SKILL.md ~/.copilot/skills/commit-guide/SKILL.md
```

#### 2. 注册 `/commit` 命令

通过自定义 Agent 实现：

```bash
mkdir -p ~/.copilot/agents
cat > ~/.copilot/agents/commit.agent.md << 'EOF'
---
name: commit
description: 执行标准化 Git 提交流程，生成符合 Conventional Commits 规范的中文提交信息
---

# 提交流程

1. 运行 `git status` 检查当前状态
2. 运行 `git diff --cached` 查看暂存区变更
3. 根据变更内容生成符合约定式提交格式的中文提交信息
4. 执行 `git commit -m "信息"`
EOF
```

#### 3. 使用

在 Copilot CLI 中输入 `/commit` 即可调用该 Agent。

---

### CodeBuddy

#### 1. 安装 Skill（系统全局）

```bash
mkdir -p ~/.codebuddy/skills/commit-guide
cp SKILL.md ~/.codebuddy/skills/commit-guide/SKILL.md
```

#### 2. 注册 `/commit` 命令

```bash
mkdir -p ~/.codebuddy/commands
cat > ~/.codebuddy/commands/commit.md << 'EOF'
请使用 commit-guide 技能执行标准化 Git 提交流程：

1. 运行 `git status` 检查状态
2. 运行 `git diff --cached` 查看暂存差异
3. 根据变更内容生成符合 Conventional Commits 规范的中文提交信息
4. 执行 `git commit -m "信息"`
EOF
```

#### 3. 使用

在 CodeBuddy 中输入 `/commit` 即可触发。

---

### MiMo Code

#### 1. 安装 Skill（系统全局）

```bash
mkdir -p ~/.config/mimocode/skills/commit-guide
cp SKILL.md ~/.config/mimocode/skills/commit-guide/SKILL.md
```

#### 2. 注册 `/commit` 命令

```bash
mkdir -p ~/.config/mimocode/commands
cat > ~/.config/mimocode/commands/commit.md << 'EOF'
---
description: 生成规范的 Git 提交信息并执行提交
subtask: true
---
请根据当前暂存区的变更，执行标准化提交流程：
1. 检查状态：`git status`
2. 查看差异：`git diff --cached`
3. 生成符合 Conventional Commits 规范的中文提交信息
4. 执行提交

暂存区变更如下：
!`git diff --cached`
EOF
```

#### 3. 使用

在 MiMo Code TUI 中输入 `/commit` 即可触发。

---

## 配置

- 技能文件：`SKILL.md`
- 所有命令注册后需重启对应工具或执行 `reload` 命令使其生效
