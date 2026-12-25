# workbuddy-skills

个人 Agent Skills 集合，遵循 [Agent Skills](https://github.com/anthropics/skills) 的 `SKILL.md` 规范，适用于 WorkBuddy、Claude Code 等支持 SKILL.md 的 Agent。

## 技能列表

| 技能 | 用途 | 典型触发场景 |
|---|---|---|
| [github](github/SKILL.md) | 管理 GitHub Issues、PR、CI 运行与高级 API 查询 | "看下这个 PR 的 CI"、"列出最近失败的 workflow" |
| [code-review](code-review/SKILL.md) | 结构化代码审查，聚焦正确性、安全、边界条件与可维护性 | "审查这段改动"、"review 这个 PR" |
| [systematic-debugging](systematic-debugging/SKILL.md) | 系统化排错：复现 → 定位 → 假设 → 验证 → 最小修复 → 回归 | "这个报错怎么修"、"为什么测试挂了" |
| [open-source-research](open-source-research/SKILL.md) | 开源方案选型调研：检索、过滤、核验、对比、结论 | "找个开源的 XX 工具"、"对比这几个库" |
| [git-commit](git-commit/SKILL.md) | 规范提交信息（Conventional Commits）与 PR 描述 | "帮我写 commit message"、"整理提交" |

## 安装

**WorkBuddy（用户级，所有项目可用）**

```bash
# 克隆后按需复制单个技能目录
git clone https://github.com/Matt-1021/workbuddy-skills.git
cp -r workbuddy-skills/code-review ~/.workbuddy-ai/skills/
```

**WorkBuddy（项目级，随仓库共享）**

```bash
cp -r workbuddy-skills/code-review <项目>/.workbuddy-ai/skills/
```

**Claude Code**

```bash
cp -r workbuddy-skills/code-review ~/.claude/skills/
```

复制后重启会话即可生效。

## 目录结构

```
workbuddy-skills/
├── README.md
├── github/SKILL.md
├── code-review/SKILL.md
├── systematic-debugging/SKILL.md
├── open-source-research/SKILL.md
└── git-commit/SKILL.md
```

## 如何新增技能

1. 新建 `<skill-name>/SKILL.md`
2. 写 YAML frontmatter，至少包含 `name` 和 `description`（description 要说清"做什么 + 何时用"）
3. 正文写成步骤化流程，保持精简（建议 150 行以内）
4. 在本 README 的表格中登记一行

## 致谢与参考

- [anthropics/skills](https://github.com/anthropics/skills)：Agent Skills 规范与官方示例
- [obra/superpowers](https://github.com/obra/superpowers)：技能驱动的软件开发方法论
