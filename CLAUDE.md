# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`lurenkt/lurenkt-skills` is the **public publishing source** for lurenkt's original Claude Code / Codex CLI skills. It contains no application code — every "deliverable" here is a skill, expressed as Markdown plus design/self-test docs. There is nothing to build, lint, or test in the conventional sense: a skill is "correct" when its `SKILL.md` is internally consistent and its design-time invariants hold.

The repository documents in Chinese by default (matching lurenkt's projects); keep that language unless a target context dictates otherwise.

## Layout

```
<skill-name>/
  SKILL.md        # the skill itself — frontmatter + body, this is what Claude Code loads
  docs/           # optional: design.md (rationale), self-test-<date>.md (verification record)
```

Currently the only skill is `super-loop/`. New skills follow the same shape: a top-level directory whose name equals the skill name, containing `SKILL.md`.

## How skills are consumed (deployment model)

Skills are not "installed" by this repo — they are symlinked into a Claude Code skills directory:

```bash
ln -s ~/Documents/Skills/lurenkt-skills/super-loop ~/.claude/skills/super-loop
```

Implications when editing:
- Editing `SKILL.md` in this repo immediately changes the live skill on any machine whose symlink points here. There is no publish step beyond `git push`.
- The same skill also lives as a private snapshot in `lurenkt/codex-skills-memory` (cross-device sync). This repo is the source of truth for *content*; the snapshot repo is for whole-machine migration. Don't try to reconcile them — edit here, push, done.
- `~`-paths are fine in docs and `SKILL.md` prose, but any actual command must use absolute (expanded) paths, since shell `~` expansion is not uniform.

## SKILL.md conventions

- **Frontmatter** has `name:` and `description:`. The `description` doubles as the trigger surface — it ends with an explicit list of natural-language trigger phrases (both Chinese and English), e.g. `触发词：super-loop / 项目监督 / scaffold automation supervisor / ...`. When adding or editing a skill, keep trigger phrases packed into `description` rather than relying on the filename alone.
- The body is a numbered-section spec. `super-loop` runs §0 (what it is) → §1 (deliverables) → ... → §8 (no-go list) → §9 (version/changelog). The **no-go / "不做事项" section is load-bearing**: it defines scope boundaries the skill must never cross. Read it before changing behavior.
- A `## 9. 设计文档与版本` (or equivalent) changelog section at the end records dated, versioned behavior changes.

## super-loop specifics

`super-loop` is a **meta-skill**: it teaches whatever AI invokes it how to scaffold a per-project supervision automation loop — it is not the automation itself. Two distinct "single-turn" semantics must never be conflated, and this distinction recurs throughout the spec:
- **super-loop itself** = a run-once setup tool; it exits when the 4 deliverables are produced and never daemonizes.
- **the supervisor prompt it generates** = the runtime body that fires once per schedule tick and hands off to the next tick.

The four deliverables (`SKILL.md` §1) and ten-plus hard constraints (§3) are the contract. Key invariants that any edit must preserve:
- Everything is namespaced by `project_id` (kebab-case, machine-unique): the prompt path, state file (`~/.claude/super-loop/state/<project_id>.json`), lockfile, schedule entry, and window title `[<project_id>] Supervisor`. Wildcards like `rm *.lock` are explicitly forbidden — they break multi-project isolation.
- §3 enumerates secret-handling, visual-review-gate, single-turn-exit, and closeout-skill-delegation requirements that the generated prompt must contain. The embedded prompt template in §5 is the canonical source for these — edit the template, not just the prose.
- §4 is a 5-scenario concurrency-isolation matrix. Any behavior change must mentally re-run all 5 scenarios; the verification record lives in `super-loop/docs/self-test-<date>.md`.

When changing `super-loop` behavior, update §5's embedded template and the matching design rationale in `docs/design.md` together, and add a dated entry to the changelog section.

## Workflow

- **Commits** use Conventional Commits with a skill scope: `feat(super-loop): ...`, `docs(super-loop): ...`, `test(super-loop): ...`, `fix(super-loop): ...`, `chore: ...`.
- **Verification** is documented, not automated: when a change affects `super-loop`'s isolation guarantees, add/refresh a `super-loop/docs/self-test-<date>.md` that statically argues (with dry-run command snippets) that all 5 scenarios still pass, and reference the `SKILL.md` commit hash it was tested against.
- **Significant behavior changes go through an issue first**, then a PR (per README and the changelog convention) — skill content is lurenkt-led.
