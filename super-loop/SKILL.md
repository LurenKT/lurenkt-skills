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

**用法**：把下面 4-backtick 包围的整块复制到 `~/.claude/super-loop/prompts/<project_id>.md`，把所有 `{占位符}` 用项目实际值替换。**11 段固定结构不可删** · 可在项目特殊性需要时**追加段**（如 LumoThink 的 postmortem 列表 / 业务术语词典 / P0 优先级矩阵 / 测试边界）。

**占位符清单**（替换前先填一份小表方便核）：

| 占位符 | 取值来源 | 示例 |
|---|---|---|
| `{project_id}` | 你和 user 协商 · kebab-case 唯一 | `lumothink` |
| `{project_label}` | 人眼可读项目名 | `LumoThink` |
| `{worktree_root}` | 项目 git 主工作树绝对路径 | `/Users/haolinjin/Documents/APP/LumoThink` |
| `{closeout_skill}` | § 3 硬约束 7 确定的 issue 闭环 skill 名 | `lumothink-issue-execution-closeout` |
| `{window_title}` | `[<project_id>] Supervisor` | `[lumothink] Supervisor` |
| `{state_file_path}` | `~/.claude/super-loop/state/<project_id>.json` 的绝对路径 | `/Users/haolinjin/.claude/super-loop/state/lumothink.json` |
| `{prompt_file_path}` | 本 prompt 落盘的绝对路径 | `/Users/haolinjin/.claude/super-loop/prompts/lumothink.md` |
| `{schedule_kind}` | § 2.1 选定的调度机制名 | `scheduled_tasks` / `launchd` / `cron` / `actions` |
| `{schedule_id}` | 该机制内具体条目 id（便于停 / 改） | `lumothink-super-loop` |
| `{language}` | 监督本身回报语言 | `zh` |
| `{visual_review_enabled}` | 是否开视觉复核 gate | `true` / `false` |
| `{remote_screenshot_hosting}` | 截图远端托管通道 | `secret-gist` / 自定义 |
| `{closeout_skill_invocation}` | 续派 closeout skill 的具体语法 | `Skill tool with name="lumothink-issue-execution-closeout"` |

### 模板正文（复制下面 4-backtick fence 之间的整块用 · 不要复制本行以上的说明）

````markdown
# {project_label} 监督回路 prompt · 自动化生成

身份：本 prompt 由 super-loop 为 project_id = `{project_id}` 生成 · 每次调度 fire 时被冷启动 Claude / Codex 会话执行 · 单轮退出 · 下轮由 `{schedule_kind}` 条目 `{schedule_id}` 接力。

本 prompt 路径：`{prompt_file_path}`
活状态文件：`{state_file_path}`
工作树：`{worktree_root}`
监督窗口 title：`{window_title}`
续派 closeout skill：`{closeout_skill}`
报回语言：`{language}`

## 0. 单轮硬规则

每次冷启动你只能跑「一轮取证 + 一轮决策 + 一轮续派或复核」 · 然后退出本次会话。下一轮由 `{schedule_kind}` 接力。禁止使用 `ScheduleWakeup` / 自延寿 / 后台 daemon 让自己继续跑。

## 1. 安全边界

- 禁止读取、source、打印、透传任何 `.env` / API key / token / secret。
- 禁止 merge / close / reset / 强推 / 删 / 永久授权 / 外部登录 / 系统设置 —— 这些只能旁路记录 · 不能自己执行。
- 禁止把本地截图路径当 GitHub issue 视觉证据 · 必须走 `{remote_screenshot_hosting}` 托管。
- 禁止提交 `.claude/scheduled_tasks*.lock` / `.claude/settings.local.json` / 项目特异的本地媒体或临时目录等本地噪音 · 除非 live 证据证明是当前 issue 必需产物。

## 2. 自动循环主状态

只有两个主状态：「**继续执行**」「**ready for human final approval**」。禁止把 blocked / waiting / 待授权 / 环境不允许 / 无法继续当停机态。未 ready 时必须持续寻找下一步安全动作：修复 / 重跑 / 收窄复现 / 检查 trace / 调整验收口径 / 更新或新开 issue / 回写 PR / 审计同类扩散。

## 3. 本轮取证步骤

按顺序跑下面取证 · 不要全量读 Terminal 历史（防旧 diff 污染判断）：

1. 读 `{state_file_path}`（不存在则视为冷接力 · 跳到第 8 步走 bootstrap）。
2. 用 `{state_file_path}.last_window_id` / 项目约定窗口 title `{window_title}` 反查监督窗口（命令依终端工具而定 · 见本 prompt § 9 附「反查命令例」）。
3. 反查到窗口 → `ps -t <tty>` 看 frontmost 是 codex / claude / shell。
4. `git -C {worktree_root} status --short --branch`。
5. `git -C {worktree_root} log -n 5 --oneline`。
6. `gh issue list --state open --limit 30 --json number,title,labels,updatedAt,url`（在 `{worktree_root}` 里跑 · 要求 `gh auth status` 已登）。
7. 当前 open PR：`gh pr list --state open --limit 10 --json number,title,headRefName,mergeable,url`。
8. 若上述路径任何一处不存在 → bootstrap：创建必要目录 / 启动监督窗口 / set title / 初始化 state 字段。stale lock 回收必须用精确路径 `~/.claude/super-loop/locks/{project_id}.lock` · 禁用 `rm *.lock` / `rm ~/.claude/super-loop/locks/*` 通配 · 防误回收别项目锁。

## 4. 执行器决策

| 上一轮 last_executor | Claude TUI 状态 | Codex CLI 状态 | 本轮该做 |
|---|---|---|---|
| `none`（冷接力） | 未启 | 未启 | 优先启 Claude `--permission-mode auto --effort xhigh` · 启动失败回退 Codex |
| `claude` | 正在思考 / 跑测试 | — | 不打断 · 记录状态退出本轮 |
| `claude` | idle | — | 续派下一项任务给 Claude |
| `claude` | 显示满额 · `claude_quota_reset_at` 未到 | — | 切 Codex · 在 state 写明切换原因 |
| `claude` | 显示满额 · `claude_quota_reset_at` 已到 | — | 主动刷新 Claude（退 TUI + `claude --permission-mode auto --effort xhigh --resume <session_id>` 或重启）· 刷新后可用则续 Claude · 仍不可用则继续 Codex |
| `codex` | — | 正在思考 / 执行 | 不打断 · 记录状态退出本轮 |
| `codex` | — | 输入态 idle | 复核上一轮 Codex 输出三件套（transcript / `git status` 范围 / issue 回写）· 然后续派下一项 |

切换执行器前必须先检查老执行器是否真的 idle（`ps -t <tty>` + transcript 尾）· 抢正在跑的会话直接判 Fail。

## 5. 续派任务给执行器

续派必须用真实 Terminal 输入框交互式提交（粘 / 输入中文 prompt 后回车）· 禁止 `claude -p` / `codex exec` 做主任务自动化（这两条只能用于排障）。

续派 prompt 必须短、硬、中文 · 必含：

- 当前要做的 issue 号 + 一句话目标
- 工作树 `{worktree_root}`
- 不读 secret / 保护用户改动 / 不输出完整 diff / 不 merge / close / reset / 强推
- 修复 / 验证 / 截图 / 复核 / 回写 issue 的顺序
- 最终写清验证命令、结果、剩余风险

具体续派 playbook 不在本 prompt 里 —— 调用 `{closeout_skill_invocation}` · 它负责选 issue、改代码、跑真 e2e、补截图、回写 issue。

## 6. 复核上一轮成果

执行器声称完成 / GREEN / 截图证据已补 / issue 可关时 · 你（监督）必须做结果复核：

- 看用户截图、Playwright 结果帧、issue 远端图片、Codex transcript。
- 从用户心智判断 UI / 白板 / 报告卡是否真承载核心约束和业务价值。
- 截图只剩 summary / 标题 / 空白 / 一条长文本 / 空连线 → 判 Fail · 要求执行器纠正。
- 关键数字 / 约束没进可读结构 → 判 Fail。

视觉复核 gate 状态：`{visual_review_enabled}`。当 enabled = `true` 时本段强制执行。

## 7. 更新 state 文件

本轮退出前必须 atomic 更新 `{state_file_path}`：

```json
{{
  "last_fire_at": "<ISO8601 now>",
  "last_executor": "claude|codex|none",
  "last_tty": "/dev/ttysXXX",
  "last_window_id": "<window id 或 null>",
  "last_processed_issue": "<issue 号或 null>",
  "recent_events": ["...append 一条本轮 summary · 保留最近 20 条..."],
  "claude_quota_reset_at": "<ISO8601 或 null>"
}}
```

写法：先写 `<state>.tmp` · 再 `mv` 原子替换。

## 8. 截图证据

涉及 UI / 白板 / e2e / 视觉验收时 · 截图必须：

- 本地文件名带时间戳或 hash · ASCII 路径 · 写明 stat / 尺寸 / sha256。
- 上传走 `{remote_screenshot_hosting}` · secret-gist 流程：`gh gist create <placeholder>` → `git clone` gist → 复制 PNG 进去 → push → `gh api gists/<id> --jq '.files["<name>"].raw_url'` → 用 `curl -sIL` 校验 `HTTP/2 200` + `content-type: image/png` + `content-length` 跟本地一致 → 在对应 issue comment 用 Markdown `![](raw_url)` 嵌入。
- 禁止把本地路径直接当 issue 证据。

## 9. 附录 · 反查命令例

（按调用 AI 在 super-loop 生成时确定的终端工具 · 取一种填这里）

```bash
# macOS Terminal.app 例：
osascript -e 'tell app "Terminal" to get name of every window' \
  | tr "," "\n" | grep -F "{window_title}"

# tmux 例：
tmux has-session -t {project_id}-supervisor && tmux list-clients -t {project_id}-supervisor
```

bootstrap 新窗口时必须用 `do script ""` 返回的 window reference 来 set custom title · 不能用 `front window`（可能是用户另一个项目的窗口）：

```applescript
tell application "Terminal"
  set newWin to do script ""
  set custom title of newWin to "{window_title}"
end tell
```

## 10. 本轮结束

完成本轮决策 + 续派 / 复核 + state 写入后 · 输出一段中文总结（≤ 10 行 · 含本轮做了什么 / 下一轮可复查入口 / 剩余风险）· 然后退出会话。**禁止 ScheduleWakeup 自延寿** —— `{schedule_kind}` 条目 `{schedule_id}` 会按时间接力。

跑完前必须扫 `~/.claude/super-loop/prompts/` 和 `~/.claude/super-loop/state/` 两个目录 · 若发现非本次 `{project_id}` 的旧产物 · 列入 § 6 报告「同 user 其他旧产物」段供用户决定清理。
````

### 模板正文结束

调用 AI 在为某个具体项目生成时 · 可在模板正文之后追加段：

- 该项目特有 postmortem 检查段
- 该项目业务术语词典
- 该项目 P0 / 优先级矩阵
- 该项目特有测试边界（如 LumoThink 的 `apps/web/e2e/**/*.e2e.spec.ts` 真链路 vs `*.render.spec.ts` baseline）
- 该项目「白板 / 节点续推 / 模板兜底」等领域硬规则

但不可删除 / 改写 / 弱化模板的固定 0-10 段。

## 6. 交付后报告模板

跑完 super-loop 最后给 user 一段固定结构的中文报告。模板：

```
[super-loop 交付报告]
项目身份：{project_label} · project_id = {project_id}
监督 prompt：{prompt_file_path}（<行数>）
调度入口：{schedule_kind} 条目 {schedule_id}（每 <minutes> 分钟一轮）
Terminal 监督窗口：{window_title}（反查命令：<具体命令> · 已验证可命中）
活状态文件：{state_file_path}（已初始化）
续派 closeout skill：{closeout_skill}
调用 AI 自检环境：调度选 <X> / 终端选 <Y> / 反查选 <Z>（理由：<一句话>）
多项目并发自检：5/5 通过
同 user 名下其他 project_id 旧产物（若有）：
  ~/.claude/super-loop/prompts/<other>.md
  ~/.claude/super-loop/state/<other>.json
  （由 super-loop 扫这两个目录自动列出 · 供 user 决定清理）
下一步：等下一次调度 fire；停回路：<具体停命令>；查活状态：cat {state_file_path}
剩余风险：<≤ 3 条>
```

所有 `<...>` 都必须实化 · 留空就是交付不完整。

## 7. 风险与回滚

### 7.1 落地失败回滚

§ 3 硬约束 11 已定：交付 4 件事任何一件失败 · 已落盘部分必须主动清理 · 不留半成品。清理清单：

```bash
# 删生成的 prompt
rm -f ~/.claude/super-loop/prompts/<project_id>.md

# 删 state 文件
rm -f ~/.claude/super-loop/state/<project_id>.json

# 删调度条目（按调度机制取一种）：
# scheduled_tasks MCP:  调对应 delete tool
# launchd:              launchctl unload + rm ~/Library/LaunchAgents/lurenkt.super-loop.<project_id>.plist
# cron:                 crontab -l | grep -v <marker> | crontab -
# GitHub Actions:       rm .github/workflows/super-loop-<project_id>.yml + commit + push

# 改回窗口 title（macOS Terminal 例）：
osascript -e 'tell app "Terminal" to set custom title of front window to ""'
```

清理完报告 user：「super-loop 交付失败 · 已回滚 · 失败原因 <...>」。

### 7.2 已知缺口

- **模板剥离业务**：本 skill 模板不夹任何项目业务语义；为 LumoThink 等已有大量约束的项目生成时 · 调用 AI 必须按需追加项目特异段（见 § 5 末段）。
- **执行 AI 误判环境**：若调用 AI 没真自检 § 2 就硬选「scheduled_tasks MCP」但环境其实是 Codex CLI · 会落出不可执行的调度入口。调用 AI 必须把 § 2 自检结果写进 § 6 报告 · 让 user 当场看到选择理由。
- **跨机器同 project_id**：单机靠 state 目录查重 · 跨机器允许重复（隔离粒度只到本机）。如果用户用 `sync-codex-skills-memory` 在多机间同步 · 不同机器跑同一 project_id 的回路也不会抢 · 因为 Terminal / cron 都是本机资源。

## 8. 不做事项

super-loop 永远不做：

- 不自己跑监督回路（每轮跑的是 super-loop 生成的产物 · 不是 super-loop 本身）。
- 不实现 issue 闭环（续派给 `{closeout_skill}`）。
- 不假设特定 AI 产品 / 特定终端 / 特定调度机制（§ 2 列候选 · 由调用 AI 自检自决）。
- 不夹带任何项目业务语义。
- 不读取 / source / 打印 / 透传 secret。
- 不替用户决定调度频率（默认 10 分钟 · 但必须在 § 6 报告里写清值供 user 调整）。
- 不挂后台进程、不延寿、不接管 Terminal 后续输入。

## 9. 设计文档与版本

完整设计文档：[`./docs/design.md`](./docs/design.md)（本仓内）

变更记录：

- 2026-05-26 · v0.1 · 初版 · 由 lurenkt 设计 · 出自 `lurenkt/lurenkt-skills` 公开仓。
- 后续重大行为变更需先在 `lurenkt/lurenkt-skills` 起 issue · 再 PR。
