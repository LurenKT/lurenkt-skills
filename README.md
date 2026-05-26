# lurenkt-skills

lurenkt 个人原创 Claude Code / Codex CLI skill 集合 · 公开发布源。

## 安装

```bash
mkdir -p ~/Documents/Skills
cd ~/Documents/Skills
git clone https://github.com/lurenkt/lurenkt-skills.git
ln -s ~/Documents/Skills/lurenkt-skills/super-loop ~/.claude/skills/super-loop
```

Claude Code 下一次启动会自动发现 `~/.claude/skills/super-loop/SKILL.md`。

## 更新

```bash
cd ~/Documents/Skills/lurenkt-skills
git pull
```

symlink 自动反映最新版。

## 当前包含的 skill

| skill | 用途 | 触发词 |
|---|---|---|
| [super-loop](./super-loop/SKILL.md) | 帮你为一个项目造定期监督自动化回路 · 多项目并发不抢 Terminal | `/super-loop`、「项目监督」、「监督 issue 闭环」、「scaffold automation supervisor」 |

## 相关仓的职责区分

| 仓 | 可见性 | 职责 | 跟本仓的关系 |
|---|---|---|---|
| `lurenkt/lurenkt-skills`（本仓） | public | 原创 skill 的公开发布源 | 单一职责 |
| `lurenkt/superpowers_lumo` | public | Agentic 技能框架与方法论 | 方法论 · 不放可装载 skill |
| `lurenkt/codex-skills-memory` | private | 跨设备同步快照 | 含本仓 skill 在内的所有本机 skill 私有备份 |

## 贡献

issue / PR 欢迎。skill 内容主导仍是 lurenkt · 重大行为变更 PR 前请先开 issue 对齐。

## License

[MIT](./LICENSE) · Copyright (c) 2026 lurenkt
