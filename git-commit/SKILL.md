---
name: git-commit
description: "按 Conventional Commits 规范生成提交信息与 PR 描述，并在提交前检查改动范围、分组与敏感信息。用户要写 commit message、整理提交、写 PR 描述时使用。"
version: 1.0.0
display_name: "git-commit"
visibility: "public"
---

# Git Commit & PR Description

## 提交信息格式（Conventional Commits）

```
<type>(<scope>): <subject>

<body: 为什么改 + 改了什么>

<footer: BREAKING CHANGE / Refs #123>
```

**type**

| type | 含义 |
|---|---|
| feat | 新功能 |
| fix | 缺陷修复 |
| docs | 仅文档 |
| refactor | 重构（不改行为） |
| perf | 性能优化 |
| test | 测试相关 |
| build / ci | 构建或 CI 配置 |
| chore | 杂项维护 |
| revert | 回滚 |

**规则**
- subject 用祈使句，说明"做了什么"，不超过 72 字符，结尾不加句号
- body 写清动机与影响，而不是复述 diff
- 破坏性变更在 footer 写 `BREAKING CHANGE: ...`
- 关联 Issue 用 `Closes #123` / `Refs #123`

## 流程

1. 运行 `git status` 与 `git diff --staged`，确认改动范围
2. 按逻辑分组：一个提交只做一件事；混在一起的改动先拆分
3. 检查不该提交的内容：密钥/令牌、`.env`、大文件、构建产物、个人配置
4. 生成 message 并确认后再提交

## PR 描述模板

```markdown
## 背景
（要解决的问题、关联 Issue）

## 改动
（要点列表，说明关键设计取舍）

## 验证
（如何验证：测试命令、手动步骤、结果）

## 风险
（影响范围、回滚方式、未覆盖的场景）
```

## 示例

```
fix(auth): reject expired tokens on refresh endpoint

The refresh endpoint accepted tokens up to 5 minutes past expiry,
allowing reuse after logout. Compare against the token's exp claim
instead of the session's last-seen timestamp.

Closes #482
```
