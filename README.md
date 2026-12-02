# fleet

My coding agent skills.

## 安装

用 [skills](https://github.com/vercel-labs/skills) 安装到 Claude Code、Codex、Antigravity、Cursor 等支持 Agent Skills 的工具。

```bash
# 交互选择要安装的 skill 和目标 agent
npx skills add okqin/fleet

# 只安装指定 skill
npx skills add okqin/fleet --skill unslop-zh

# 全局安装，对所有项目生效
npx skills add okqin/fleet -g

# 更新已安装的 skill
npx skills update
```

## Skills

| Skill | 说明 | 触发方式 |
| --- | --- | --- |
| [`unslop-zh`](./skills/unslop-zh/SKILL.md) | 去除中文写作中的 AI 痕迹 | 手动触发（`/unslop-zh` 或 `$unslop-zh`） |
