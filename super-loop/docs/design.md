# super-loop · 项目级监督自动化创建 skill · 设计

日期：2026-05-26
关联人：lurenkt
关联背景：LumoThink 当前 `.claude/scheduled_tasks.lock` 链路上裸跑一段约 400 行的 supervisor 长 prompt，没有 skill 化；未来要把 1+ 项目（LumoThink 之外）也接入相同的「定期监督 + 续派 issue 闭环」回路，且每项目的 Terminal 监督窗口、状态文件、调度位互不抢占。

## 1. 终态与非目标

终态：

- 任何 AI 助手（Claude Code、Codex CLI、未来别的）在某个项目根目录下调一次 `/super-loop`，就能为该项目交付一份完整的「定期监督自动化」回路。
- 回路一旦交付，调用者无需再回到 super-loop；之后每次调度触发的是已生成的监督 prompt，super-loop 自身不进自动化。
- 区分两层「单轮」：super-loop 自身是「跑一次就退」的 setup 工具；它生成的监督 prompt 才是「每次调度 fire 一次就退、下次由调度入口接力」的运行体。两者退出策略层不同，本文中明确区分。
- 同一台机器上多项目同时跑监督回路时，Terminal 窗口、状态文件、调度条目、锁文件按 `project_id` 隔离，互不误认、互不抢占。

非目标：

- super-loop 不实现 issue 闭环本身（已有 `lumothink-issue-execution-closeout` 等项目级 skill）。
- super-loop 不假设具体调度机制（不绑定 scheduled_tasks MCP / cron / launchd / GitHub Actions）。
- super-loop 不假设具体终端管理工具（不绑定 macOS Terminal AppleScript / iTerm / tmux）。
- super-loop 不假设具体执行 AI（不绑定 Claude Code）。
- super-loop 不夹带 LumoThink 业务语义；项目特殊性由调用 AI 在为该项目生成监督 prompt 时按需追加。

## 2. 形态

`super-loop` 是 **meta-skill**：教调用它的 AI 怎么为一个项目造监督自动化，不是「造好的自动化本身」。

家族类比：`anthropic-skills:skill-creator`、`writing-plans` 同一类「指导别的 AI 产生具体产物」的 skill。

文件形态：

- 单一 `~/.claude/skills/super-loop/SKILL.md`（与现存 113 个 skill 习惯一致）。
- SKILL.md 末尾内嵌一份 ~200 行的「监督 prompt 通用模板」，占位符全标好。
- 不放 `templates/`、`scripts/` 子目录。

触发：

- 直接 `/super-loop`。
- 自然语言命中：「帮我把这个项目的监督自动化建起来」「为 X 项目搭一个 supervisor」「scaffold automation supervisor」「项目级监督回路」。

## 3. 交付 4 件事 · 目标层 · 手段由调用 AI 自决

每次 `/super-loop` 跑完，必须交付如下 4 件事；具体怎么落地由调用 AI 看自己手里有什么工具自决。

### 3.1 per-project 监督 prompt（占位符全实化）

- 内容：基于 SKILL.md 末尾的通用模板，把所有 `{占位符}` 用项目实际值替换。
- 落盘位置：`~/.claude/super-loop/prompts/<project_id>.md`（或调用 AI 在自己产品里习惯放 prompt 的位置）。
- 内容必须自洽：prompt 自带 `project_id` 等所有身份字段，不在运行时查外部 profile。
- 多语言：默认中文（与 LumoThink 项目规则一致），调用 AI 可在生成时按目标项目语言改。

### 3.2 定期触发入口

- 目标：让上一步生成的 prompt 按固定频率（默认 10 分钟一轮）自动起一次冷会话执行。
- 调用 AI 必须在自己环境里挑一个调度机制实现：
  - Claude Code 环境：优先 `mcp__scheduled-tasks__create_scheduled_task`。
  - Codex CLI 环境：cron / launchd / 项目自己脚本。
  - GitHub Actions：repository_dispatch + schedule。
  - 别的：自行设计。
- 调用 AI 必须在交付报告里写清挑了哪个机制、入口在哪、频率多少、怎么停。

### 3.3 项目级 Terminal 隔离约定

- 强制约定：监督窗口 title = `[<project_id>] Supervisor`（半角方括号 + 项目 id + 空格 + Supervisor）。
- 调用 AI 必须在自己环境里挑一个终端管理工具实现：
  - macOS GUI：`osascript -e 'tell app "Terminal" to set custom title of front window to "[<project_id>] Supervisor"'`。
  - tmux：`tmux rename-session <project_id>-supervisor`。
  - iTerm：iTerm AppleScript。
  - 别的：自行设计。
- 交付时必须验证窗口已按命名约定可被反查（grep custom title / tmux has-session 等）。

### 3.4 per-project 活状态记录

- 路径：`~/.claude/super-loop/state/<project_id>.json`（路径必须含 `project_id`，禁止用项目外名字）。
- 监督 prompt 每轮跑时读这份记录、写这份记录，super-loop 本身只在首次为该 `project_id` 创建该文件时初始化它，之后永不写。
- 初始化字段（生成时写入）：
  - `project_id`、`project_label`、`created_at`、`closeout_skill`、`window_title`、`schedule_kind`（哪种调度机制）、`schedule_id`（在该机制里的具体条目 id）、`worktree_root`、`language`。
- 运行时字段（监督 prompt 每轮维护，super-loop 不碰）：
  - `last_fire_at`、`last_executor`（claude / codex / none）、`last_tty`、`last_window_id`、`last_processed_issue`、`recent_events[]`、`claude_quota_reset_at`。

## 4. 硬约束

调用 AI 在交付 4 件事时必须满足：

1. `project_id` 必须 kebab-case 且全机器唯一（生成前查 `~/.claude/super-loop/state/` 不许撞名）。
2. 监督窗口 title 必须含 `[<project_id>]` 前缀（保多项目并发不误认）。
3. 状态文件路径、锁文件路径、prompt 路径、调度入口名都必须含 `<project_id>`。
4. 监督 prompt 内必须明确 single-turn exit 语义（每次冷启动只跑一轮，下轮由调度入口接力）。
5. 监督 prompt 内必须有「禁止读取 / source / 打印 / 透传 .env、API key、token、secret」段。
6. 监督 prompt 内必须有「视觉复核 gate」段（默认开），并指明截图证据走远端托管（secret gist 或调用 AI 在该项目里指定的别的远端通道），禁止把本地路径当 GitHub 证据。
7. 监督 prompt 内必须续派给具体的 issue 闭环 skill（per-project 指定，如 LumoThink → `lumothink-issue-execution-closeout`；若该项目暂无专属 skill，必须由 user 明确指定通用兜底 skill，否则 super-loop 报错退出）。
8. 监督 prompt 内必须明确「自动循环只有两个主状态：继续执行、ready for human final approval」，禁止 blocked/waiting 当停机态。
9. 不读取、source、打印、透传任何 `.env` / token / secret（super-loop 自身生成期也遵守）。
10. 交付完成 super-loop 自身退出，不进自动化、不挂后台进程。

## 5. 多项目并发隔离 · 自检矩阵

调用 AI 在交付前必须脑跑下列 5 个真实场景，全过才能报告完成：

| 场景 | 期望 | 不通过的征兆 |
|---|---|---|
| 项目 A 调度 fire 时项目 B 监督窗口正在跑 | A 监督只命中 `[<A>] Supervisor`，绝不进 `[<B>] Supervisor` 窗口 | 用 `*Supervisor*` 宽匹配 / 不带 project_id 前缀的 grep |
| 项目 A 监督窗口被用户手动关闭 | A 下次 fire 时 bootstrap 新窗口、改 title、不影响 B | bootstrap 时改的是 frontmost 窗口（可能是 B 的） |
| 项目 A 状态文件丢失 | A bootstrap 新状态文件，活字段重置；B 状态文件不受影响 | 状态文件用 `state.json` 不带 project_id |
| 同项目 lockfile stale | super-loop 不负责回收（监督 prompt 自身处理），但 super-loop 生成的 lockfile 路径必须含 project_id，避免误回收别项目锁 | lockfile 路径 `~/.claude/super-loop.lock` 不带 project_id |
| 用户改了 `project_id` 重跑 super-loop | 视为新项目，不覆盖旧状态文件 / 旧 prompt / 旧调度条目；同时报告旧产物路径让用户决定是否清理 | super-loop 直接覆写旧路径 |

任何场景不过，调用 AI 必须调整设计再交付。

## 6. SKILL.md 内嵌通用监督 prompt 模板 · 占位符规范

SKILL.md 末尾内嵌一份「监督 prompt 通用模板」，约 200 行内，覆盖：

模板段落（固定结构 · 调用 AI 不可删段，可按项目特殊性追加段）：

1. 自我身份（项目 id / label / worktree / 续派 skill / 语言）
2. 状态机入口：先取证（核 Terminal 窗口、ps -t、git status、调度入口、issue/PR live state）
3. 执行器决策：Claude 满额 / 重置时间 / 切 Codex / 恢复 Claude
4. 续派或复核：根据上一轮 executor 状态走续派或复核分支
5. 单轮退出语义
6. 安全边界（不读 secret / 不 merge / close / reset / 强推等）
7. 视觉复核 gate
8. 截图证据走远端托管
9. 交付报告模板

占位符清单（生成时必须全实化）：

- `{project_id}`：kebab-case 项目唯一 id
- `{project_label}`：人眼可读项目名
- `{worktree_root}`：项目工作树绝对路径
- `{closeout_skill}`：续派的 issue 闭环 skill 名（必须存在于调用 AI 的 skill 仓里）
- `{window_title}`：监督窗口完整 title（含前缀）
- `{state_file_path}`：活状态文件绝对路径
- `{prompt_file_path}`：本 prompt 自身落盘路径（用于自指引用）
- `{schedule_kind}`：调度机制（scheduled_tasks / cron / launchd / actions / 别的）
- `{schedule_id}`：在该机制里的具体条目 id（便于停 / 改）
- `{language}`：监督本身回报语言（默认 `zh`）
- `{visual_review_enabled}`：`true` / `false`
- `{remote_screenshot_hosting}`：截图远端托管通道（`secret-gist` / 自定义）
- `{closeout_skill_invocation}`：续派 closeout skill 的具体语法（依调用 AI 环境而异）

调用 AI 在为某个具体项目生成 prompt 时，可在模板基础上追加：

- 该项目特有 postmortem 检查段
- 该项目业务术语词典段
- 该项目 P0 / 优先级矩阵段
- 该项目特有测试边界段（如 LumoThink 的 `*.e2e.spec.ts` vs `*.render.spec.ts`）

但不可删除、改写、弱化模板的固定 9 段。

## 7. 交付后自检报告模板

super-loop 跑完最后输出给 user 的内容（中文 · 同样约 200 字内）：

```
[super-loop 交付报告]
项目身份：{project_label} · project_id = {project_id}
监督 prompt：{prompt_file_path}（{N} 行）
调度入口：{schedule_kind} 条目 = {schedule_id}（每 {minutes} 分钟一轮）
Terminal 监督窗口：{window_title}（已验证 AppleScript 反查可命中）
活状态文件：{state_file_path}（已初始化）
续派 closeout skill：{closeout_skill}
多项目并发自检：5/5 通过
下一步：等下一次调度 fire；停回路用 {how_to_stop_command}；查活状态 cat {state_file_path}
剩余风险：{任何调用 AI 觉得 user 应该知道的尚未闭合点}
```

## 8. 风险与剩余缺口

- **模板长度权衡**：内嵌 ~200 行模板让 SKILL.md 在 ~400 行级，仍单文件可读，但比平均 skill 长。可接受。
- **模板被剥离 LumoThink 业务**：原长 prompt 里 LumoThink 特有「postmortem 列表」「P0 优先级矩阵」「LumoThink 测试约束」会从模板剥离 → 由调用 AI 在为 LumoThink 生成时按需追加。第一次为 LumoThink 跑 super-loop 时，需要把这些段以「追加段」形式补回去，并把这份增强 prompt 保留作为下次为 LumoThink 重新生成时的参考。
- **执行 AI 误读环境**：若调用 AI 在 Codex CLI 里跑 super-loop 但误以为有 scheduled_tasks MCP，会写出不可执行的调度入口。模板段 3.2 必须强制调用 AI 列出「我看到了哪些可用工具」再选。
- **窗口 title 编码**：macOS Terminal 对方括号 `[]` 不抢占，验证过；不同终端工具（iTerm / kitty）行为略有差异，调用 AI 必须实测 grep 命中。
- **project_id 唯一性**：单机内靠 `~/.claude/super-loop/state/<project_id>.json` 查重保证；跨机器（同一 user 多台设备）允许重复 id，因为隔离粒度只到本机 Terminal / 本机 cron，跨机不存在抢占可能。
- **首次生成失败回滚**：4 件事任何一件交付失败，已落盘的部分必须由调用 AI 主动清理（删 prompt / 删 state / 删调度条目 / 改回窗口 title），不留半成品。这一行 SKILL.md 里要写死。

## 9. 不做事项 · 防范围漂移

super-loop 永远不做：

- 不自己跑监督回路（每轮跑的是 super-loop 生成的产物，不是 super-loop 本身）。
- 不实现 issue 闭环（续派给 `{closeout_skill}`）。
- 不假设特定 AI 产品 / 特定终端 / 特定调度机制。
- 不夹带任何项目业务语义。
- 不读取、source、打印、透传 secret。
- 不替用户决定调度频率（默认 10 分钟但调用 AI 必须问 / 或在交付报告里写清值供 user 调整）。

## 10. 后续工作衔接

- 本设计经 user review 通过后，进入 `writing-plans` 写实施计划。
- 实施计划必须覆盖：
  1. 在 `~/Documents/Skills/lurenkt-skills/` 起 git 仓骨架（README / LICENSE / `super-loop/SKILL.md`）
  2. `gh repo create lurenkt/lurenkt-skills --public` 推首版
  3. 在本机用 symlink 接入 `~/.claude/skills/super-loop`
  4. SKILL.md 内容写作（含末尾 200 行内嵌通用监督 prompt 模板 + frontmatter 触发词）
  5. 跑一次「为 LumoThink 项目自测」（5 场景并发隔离自测）
  6. 实施完成后，第一个真实落地动作：为 LumoThink 跑 `/super-loop`，把当前 `.claude/scheduled_tasks.lock` 上的裸 prompt 换成 super-loop 生成的 per-project prompt + 调度条目。

## 11. GitHub 仓库发布

仓事实：

- 名：`lurenkt-skills`（带 s · 集合仓 · 跟 anthropic 官方 `anthropic-skills` 结构呼应）
- owner：`lurenkt`
- 可见性：**public**
- LICENSE：**MIT**
- URL：`https://github.com/lurenkt/lurenkt-skills`
- 已确认远端不存在 · 实施期由 `gh repo create` 新建

仓内结构（初始版）：

```
lurenkt-skills/
  README.md              # 仓介绍 · 安装方法 · skill 列表
  LICENSE                # MIT · 内容用 SPDX 标准 MIT 全文 · 版权方 lurenkt · 年份 2026
  .gitignore             # 至少 .DS_Store / 编辑器临时文件
  super-loop/
    SKILL.md             # 本设计的产物
```

README.md 必含段：

- 一句话仓简介：「lurenkt 个人原创 Claude Code / Codex CLI skill 集合」
- 安装方法（贴两条命令 · 见 § 12）
- 当前包含的 skill 列表（初版只有 super-loop · 写明 skill 名 + 一句话用途 + 进口触发词）
- 更新方法：`cd ~/Documents/Skills/lurenkt-skills && git pull`
- 贡献说明：本仓接受 issue / PR · 但 skill 内容由 lurenkt 主导
- 与其他相关仓的关系（不抢职责）：
  - `lurenkt/superpowers_lumo`：方法论 / 框架仓 · 不放可装载 skill
  - `lurenkt/codex-skills-memory`：私有快照仓 · 跨设备同步用 · 含 super-loop 在内的所有本机 skill
  - 本仓 `lurenkt/lurenkt-skills`：原创可装载 skill 的公开发布源

## 12. 本机同步约定

- clone 位置：`~/Documents/Skills/lurenkt-skills/`（跟现有 `~/Documents/APP/LumoThink` · `~/Documents/Codex/codex-skills-memory` 二层 topic/repo 习惯统一）
- 本机接入命令（一次性 · 也写进仓 README）：

  ```bash
  mkdir -p ~/Documents/Skills
  cd ~/Documents/Skills
  git clone https://github.com/lurenkt/lurenkt-skills.git
  ln -s ~/Documents/Skills/lurenkt-skills/super-loop ~/.claude/skills/super-loop
  ```

- 修改流程：直接编辑 `~/Documents/Skills/lurenkt-skills/super-loop/SKILL.md` → `git commit` → `git push` · symlink 自动反映
- 新机部署：上面两条命令搞定（前提 `gh auth status` 已登）
- 与 `sync-codex-skills-memory` 共存约定：
  - 那个 skill 复制 `~/.claude/skills/` 下符号链接的目标内容到 `codex-skills-memory` 私有快照
  - 因此 super-loop 同时存在于两个地方：公开源在 `lurenkt-skills`、私有快照在 `codex-skills-memory`
  - 两条线互不抢：日常改在 `lurenkt-skills` git push；跨机器整体迁移走 `codex-skills-memory` snapshot/restore；恢复后 symlink 仍指向 clone 路径
- 路径含 `~` 的写法：仓内 README / SKILL.md 文档里允许用 `~`；脚本 / 命令必须 expand 成绝对路径（避免 zsh 不同 expand 行为）
