---
name: super-loop
description: 帮调用 AI 为一个项目造一份定期监督自动化回路 · 多项目并发不互抢 Terminal / 状态 / 调度位。触发词：super-loop / 项目监督 / 监督 issue 闭环 / scheduled supervisor tick / cron supervisor / scaffold automation supervisor / 项目级监督回路。
---

# super-loop · 项目级监督自动化创建 skill

## 0. 这是什么 skill · 形态

**形态**：meta-skill · 教调用它的 AI（Claude Code / Codex CLI / 其他产品）怎么为一个项目造监督自动化 · 不是「造好的自动化本身」。家族类比：`anthropic-skills:skill-creator` · `superpowers:writing-plans`。

**用法**：用户在某个项目根目录调 `/super-loop`，调用 AI 跑这份 skill，完成时该项目已经具备一份会按调度定时跑的「监督回路」，回路自身续派给项目的 issue 闭环 skill。

**单轮区分**（不要混）：
- super-loop 自身：「跑一次就退」的 setup 工具。
- super-loop 生成的监督 prompt：「每次调度 fire 一次就退、下次由调度入口接力」的运行体。

**不做事项见 § 8** · 一定先扫一眼。

## 1. 你（调用 AI）要交付的 4 件事

跑完 super-loop 必须为目标项目交付这 4 件事。**目标层定 · 手段由你（调用 AI）看自己手里有什么工具自决**。

### 1.1 per-project 监督 prompt（占位符全实化）

- 把本 SKILL.md § 5 的「通用监督 prompt 模板」复制出来，把所有 `{占位符}` 用项目实际值替换。
- 落盘到 `~/.claude/super-loop/prompts/<project_id>.md`（或调用 AI 在自己产品里习惯放 prompt 的位置 · 但路径必须含 `<project_id>`）。
- 内容必须自洽 —— prompt 自带 `project_id` 等所有身份字段 · 不在运行时查外部 profile 文件。
- 多语言：默认中文 · 若目标项目 README / CONTRIBUTING 主语言不是中文，改对应语言。

### 1.2 定期触发入口

- 目标：让 § 1.1 的 prompt 按固定频率（默认 10 分钟一轮）自动起一次冷会话执行。
- 调用 AI 必须在自己环境里挑一个调度机制实现 —— 见 § 2。
- 调用 AI 必须在交付报告（§ 6）里写清挑了哪个机制、入口在哪、频率多少、怎么停。

### 1.3 项目级 Terminal 隔离约定

- 强制：监督窗口 title = `[<project_id>] Supervisor`（半角方括号 + 项目 id + 空格 + Supervisor）。
- 调用 AI 必须在自己环境里挑一个终端管理工具实现 —— 见 § 2。
- 交付时必须验证按命名约定可被反查（grep custom title / `tmux has-session` 等 · 反查命令写进交付报告）。

### 1.4 per-project 活状态记录

- 路径：`~/.claude/super-loop/state/<project_id>.json`（路径必须含 `<project_id>` · 禁止用其他名字）。
- super-loop 本身只在首次为该 `project_id` 创建该文件时初始化它，之后永不写。
- 监督 prompt 每轮跑时读 + 写这份记录。
- 初始化字段（super-loop 写一次）：`project_id` / `project_label` / `created_at` / `closeout_skill` / `window_title` / `schedule_kind` / `schedule_id` / `worktree_root` / `language`。
- 运行时字段（监督 prompt 维护 · super-loop 不碰）：`last_fire_at` / `last_executor` / `last_tty` / `last_window_id` / `last_processed_issue` / `recent_events[]` / `claude_quota_reset_at`。

## 2. 你（调用 AI）先自检环境

开干前先列「我（调用 AI）手里有哪些可用工具」 · 把列表写进交付报告 · 然后从每类里挑一个用。

### 2.1 调度机制候选

| 候选 | 检测命令 | 落地命令例 |
|---|---|---|
| Claude Code `scheduled_tasks` MCP | 调用 AI 自检工具列表里有无 `mcp__scheduled-tasks__create_scheduled_task` | 直接调该 MCP 工具 |
| macOS launchd | `command -v launchctl` | 写 `~/Library/LaunchAgents/lurenkt.super-loop.<project_id>.plist` + `launchctl load` |
| cron | `command -v crontab && crontab -l` | `(crontab -l; echo "*/10 * * * * <cmd>") \| crontab -` |
| GitHub Actions schedule | repo 在 GitHub + 有写权限 | 写 `.github/workflows/super-loop-<project_id>.yml` 含 `on.schedule.cron` |
| Codex CLI 自有 scheduler | `codex --help` 查是否有 schedule 命令 | 按 Codex 文档 |

### 2.2 终端隔离工具候选

| 候选 | 检测 | 设 title 命令例 |
|---|---|---|
| macOS Terminal.app | `osascript -e 'tell app "System Events" to exists process "Terminal"'` | `osascript -e 'tell app "Terminal" to set custom title of front window to "[<project_id>] Supervisor"'` |
| iTerm2 | `osascript -e 'tell app "System Events" to exists process "iTerm2"'` | `printf '\033]0;[<project_id>] Supervisor\007'`（iTerm 内执行）+ AppleScript 验证 |
| tmux | `command -v tmux` | `tmux new-session -d -s <project_id>-supervisor` + `tmux rename-window <project_id>-Supervisor` |
| kitty | `command -v kitty` + `KITTY_LISTEN_ON` 已设 | `kitty @ set-window-title "[<project_id>] Supervisor"` |

### 2.3 反查窗口命中工具

| 候选 | 反查命令例 |
|---|---|
| macOS Terminal.app | `osascript -e 'tell app "Terminal" to get name of every window'` \| `grep "[<project_id>] Supervisor"` |
| tmux | `tmux has-session -t <project_id>-supervisor` |
| iTerm2 | `osascript -e 'tell app "iTerm2" to get name of every window'` |

**报告写法**：在交付报告（§ 6）「调用 AI 自检环境」段，逐项列「检测命令 / 检测结果 / 最终选用」 · 不要默不作声地选。

## 3. 硬约束

交付 4 件事时必须全部满足。任何一条违反 · 调用 AI 必须停下来重写设计 · 不可绕过。

1. `project_id` 必须 kebab-case（`[a-z0-9-]+`）且单机唯一 —— 生成前必须查 `~/.claude/super-loop/state/` 不许撞名。
2. 监督窗口 title 必须含 `[<project_id>]` 前缀（半角方括号 · 防多项目并发误认）。
3. 状态文件路径、锁文件路径、prompt 路径、调度入口名都必须含 `<project_id>`。
4. 生成的监督 prompt 内必须明确 single-turn exit 语义 —— 每次冷启动跑一轮就退 · 下轮由调度入口接力。
5. 生成的监督 prompt 内必须含「禁止读取 / source / 打印 / 透传 .env、API key、token、secret」段。
6. 生成的监督 prompt 内必须含「视觉复核 gate」段（默认开 · 由目标项目决定关）· 并指明截图证据走远端托管（默认 `secret-gist` · 调用 AI 可按项目改） · 禁止把本地路径当 GitHub 证据。
7. 生成的监督 prompt 内必须续派给具体的 issue 闭环 skill。续派目标确定顺序：
   - 调用 AI 在 `~/.claude/skills/` 里 grep `<project_id>-issue-execution-closeout` —— 找到就用。
   - 找不到 → 必须由 user 显式指定通用兜底 skill（如 `lumothink-issue-execution-closeout` · 仅当 user 同意复用）。
   - 仍找不到 → super-loop 报错退出 · 不可造没续派目标的监督回路。
8. 生成的监督 prompt 内必须含「自动循环只有两个主状态：继续执行、ready for human final approval」段 · 禁止把 blocked / waiting / 待授权当停机态。
9. super-loop 自身生成期也不读取 / source / 打印 / 透传任何 `.env` / token / secret。
10. 交付完成后 super-loop 自身退出 · 不挂后台进程 · 不进自动化。
11. 交付失败回滚硬规则：4 件事任何一件落地失败 · 已落盘部分（prompt 文件 / state 文件 / 调度条目 / 窗口 title 改动）必须主动清理 · 不留半成品。

## 4. 多项目并发隔离自检矩阵

交付前你（调用 AI）必须脑跑下列 5 个真实场景 · 全过才能在 § 6 报告里写「自检 5/5 通过」。任何不过必须调整设计再交付。

| # | 场景 | 期望行为 | 不通过征兆 |
|---|---|---|---|
| 1 | 项目 A 调度 fire 时项目 B 监督窗口正在跑 | A 的查找命令只能命中 `[<project_id_A>] Supervisor` · 绝不进 `[<project_id_B>] Supervisor` 窗口 | 用 `*Supervisor*` 通配 / 不带 project_id 前缀的 grep |
| 2 | 项目 A 监督窗口被用户手动关闭 | A 下次 fire bootstrap 新窗口、改 title、不影响 B 窗口 | bootstrap 时改的是 frontmost 窗口（可能是 B 的） |
| 3 | 项目 A 状态文件丢失（机器重启 / 清缓存） | A bootstrap 新状态文件 · 活字段重置 · B 状态文件不受影响 | 状态文件叫 `state.json` 而非 `<project_id>.json` |
| 4 | 同项目 lockfile stale（前轮 supervisor 异常退出） | super-loop 自身不回收（监督 prompt 处理 stale lock） · 但 super-loop 生成的 lockfile 路径必须含 project_id · 避免误回收别项目锁 | lockfile 路径 `~/.claude/super-loop.lock` 不带 project_id |
| 5 | 用户改了 `project_id` 重跑 super-loop | 视为新项目 · 不覆盖旧 state / 旧 prompt / 旧调度条目 · 在 § 6 报告里列出旧产物路径让用户决定清理 | super-loop 直接覆写旧路径 |

## 5. 内嵌通用监督 prompt 模板

## 6. 交付后报告模板

## 7. 风险与回滚

## 8. 不做事项

## 9. 设计文档与版本
