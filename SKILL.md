---
name: commit-guide
description: >
  标准化的Git提交流程。使用中文提交信息，遵循约定式提交格式。
  当用户说"提交代码"、"commit"、"git commit"或需要提交工作时触发。
license: MIT
---

# Commit Guide

## 提交流程

1. 检查状态：`git status`
2. 查看差异：`git diff`
3. 暂存文件：`git add .` 或指定文件
4. 提交：使用中文提交信息，遵循约定式提交格式

## 提交信息格式

```
<类型>: <简短描述>

[可选正文]
```

## 类型

- `feat`: 新功能
- `fix`: 修复bug
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 重构（既不修复bug也不添加功能）
- `perf`: 性能优化
- `test`: 添加或修正测试
- `chore`: 构建过程或辅助工具变动

## 示例

```bash
# 功能添加
git commit -m "feat: 添加用户登录功能"

# Bug修复
git commit -m "fix: 修复表单验证错误"

# 文档更新
git commit -m "docs: 更新README安装说明"

# 重构
git commit -m "refactor: 简化数据处理逻辑"
```

## 注意事项

- 提交信息使用中文
- 一行标题不超过50字符
- 如需详细说明，空一行后写正文
- 每个提交只做一件事