# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A distributable Claude Code skill package. It ships four skills under `skills/` that turn a GitHub Project board into an autonomous Build → QA → Review pipeline. The repo is consumed by installing it into a target project's `.claude/` tree — this repo itself has no app runtime.

## Install / development commands

```bash
# Install into a target project (default: current directory)
./install.sh [target-project-dir]

# Manually copy into a project
cp -R skills/super-board skills/super-build skills/super-qa skills/super-review \
  <project>/.claude/skills/
cp scripts/super-board-run.sh scripts/super-board-gh-guard.sh \
  <project>/.claude/bin/

# Test the dispatcher script directly (from inside a target project)
scripts/super-board-run.sh <config-slug>
scripts/super-board-stop.sh [<config-slug>]
```

There are no tests, linting, or build steps in this repo. All logic lives in bash scripts and SKILL.md prompt files.

## Skill architecture

| Skill | Role |
|---|---|
| `super-board` | Orchestrator. Handles five verbs: `onboard`, `lint`, `status`, `run`, `stop`. Spawns the headless runner via `scripts/super-board-run.sh`. Never does product work itself. |
| `super-build` | Headless Builder worker. Implements an issue in a git worktree, opens a draft PR, moves card Ready→QA. |
| `super-qa` | Headless Tester worker. Runs Playwright path specs, captures evidence, moves card QA→Review or kicks back to Ready. |
| `super-review` | Headless Reviewer worker. Runs merge-readiness checks, posts findings, merges or hands off to a human gate. |

Each skill lives at `skills/<name>/SKILL.md` (the agent-facing prompt) with optional `references/` subdocs and `scripts/`.

## The cardinal rule — orchestrator vs worker

**The interactive Claude session that invokes `/super-board run` is an *orchestrator*, NOT a worker.** The orchestrator only:

1. Validates preconditions (clean git, no orphan workers, GraphQL quota).
2. Spawns the headless runner: `nohup scripts/super-board-run.sh <slug> &`.
3. Reports PID + log path to the user, then exits.

The orchestrator MUST NOT build, test, review, or fix issues itself — all product work is delegated to `claude -p` workers. If a problem surfaces, the orchestrator says "I saw X. Want me to dig in or stop the runner?" and waits.

## Runner script architecture (`scripts/super-board-run.sh`)

Pure bash while-loop. Re-reads the GitHub Project on every tick — holds no Claude session state. Key behaviors:

- **Tick interval:** default 120 s (configurable). One `gh project item-list` call per tick via `fetch_project_items()`.
- **Cheap-tick path:** when all lanes are at the `max_workers` cap, skips the GraphQL fetch entirely and just sleeps.
- **Per-issue lock files** at `.claude/super-board/inflight/<issue-N>` (v1.3.0+ format: `PID=`, `LANE=`, `STARTED=` bash-assignment lines). Survive runner restart; gate `top_card_in_column` even when GitHub state hasn't propagated.
- **Atomic assignee claim** via `gh issue edit --add-assignee` BEFORE spawning a worker, closing the 10–30 s `claude -p` cold-start race.
- **Lane-zombie watchdog:** kills workers whose claimed issue has already moved out of the lane's expected column (uses cached data, no extra API calls).
- **GraphQL rate-limit guard** (`gh_rate_guard`): sleeps until reset when remaining quota < 200.
- **Orphan scan** on startup: refuses to start if prior `super-board` claude workers are already running.
- **Production-merge guard**: refuses to start if `base_branch = main`, `human_approves_merge = false`, and a production deploy workflow or `vercel.json`/`netlify.toml` is detected.

## Worker rules (gh quota discipline)

Workers share the dispatcher's `gh` token bucket. Workers MUST:

- Source `scripts/super-board-gh-guard.sh` at worker start.
- Call `sb_gh_guard_check 200` before any burst of `gh` calls.
- Prefer local `git blame`/`git log` over `gh api graphql` for sub-agents that don't need fresh state.
- Cap adversarial sub-agents at 50 gh calls each; return `confidence: insufficient_data` if quota runs out.
- Append `gh-quota-on-exit: graphql=<n>/5000 rest=<n>/5000` to the PR handoff comment.

Full discipline: `skills/super-board/references/rate-limit-etiquette.md`.

## Configuration

Config files live at `.claude/super-board/configs/<slug>.json` in the target project. The active config pointer is at `.claude/super-board/active` (gitignored, per-machine). Schema reference: `skills/super-board/references/config-schema.json`.

Key fields: `variant` (`full` or `qa-only`), `project.owner`, `project.number`, `base_branch`, `human_approves_merge`, `rebuild_cap`, `tick_seconds`, `max_workers`, `notifications.bot_identity`.

## Installation contract

The release zip is consumed by dropping it into a target project's `.claude/` directory:

```
.claude/
├── skills/super-board/...
├── skills/super-build/...
├── skills/super-qa/...
├── skills/super-review/...
└── bin/super-board-run.sh
    bin/super-board-gh-guard.sh
```

The orchestrator skill expects `scripts/super-board-run.sh` to exist on the project's path. The release zip places it at `.claude/bin/`; users who prefer can symlink to `scripts/`.
