---
name: rush-onboarding
description: Activate when the user's problem is getting `rush-ai` itself installed, authenticated, or unstuck — not doing real work on Rush. Triggers include "rush-ai 怎么装 / 怎么用"、"登录不上 / auth login 没反应"、"明明登录了还说没登录"、any rush-ai command returning 401 / "Not authenticated" mid-flow、"rush-ai 命令行为怪异想先诊断". Also covers installing Rush plugins into IDEs (`rush-ai plugin install`). Do NOT use for: (1) Rush platform questions ("web-builder 是什么") — answer from docs; (2) real platform work — once auth is green, route back to `rush-create` / `rush-push` / `rush-deploy` / `rush-task-manage`; (3) the user's own project failing while rush-ai works fine.
---

# Skill: Onboard and unstick rush-ai (install, login, diagnose)

Single source of truth for install / auth / connectivity problems. Other rush skills stop with "请先登录" — this skill is where the actual fixing happens. The authoritative playbook is `npx -y rush-ai@latest playbook onboarding`.

## When to activate

- First-time user: "怎么装 / 怎么开始用 rush-ai".
- Any rush-ai command 401-ed while you were following another rush skill.
- "已经登录了但还是提示没登录"、login loops, weird CLI behavior.
- User wants a Rush plugin installed into Claude Code / Cursor / Codex.

## Playbook — identify the case first, don't walk all four linearly

### Case A — First-time install

No install step is strictly needed: every rush skill invokes `npx -y rush-ai@latest`, which downloads + caches on first run. If the user prefers a global binary:

```bash
npm i -g rush-ai   # then plain `rush-ai <command>`
```

`npx` missing entirely → the user needs Node.js first.

Clarify the plugin model if the user is confused: `rush-ai` the CLI is installed via npm/npx; `rush-ai plugin install <ref>` is for installing **skill/MCP plugins into IDEs**, not for installing rush-ai itself.

### Case B — Not logged in / 401

```bash
npx -y rush-ai@latest auth status --json
```

Not authenticated → the **user** must run login (opens a browser for CAS; never run it for them):

> 在你的终端里跑 `npx -y rush-ai@latest auth login`，浏览器完成 CAS 登录后告诉我一声。

When they return, re-check `auth status --json`, then route back to the skill you came from.

### Case C — Diagnose weird behavior

```bash
npx -y rush-ai@latest doctor          # environment, auth, connectivity report
npx -y rush-ai@latest doctor --fix    # attempt auto-fixes
```

Run `doctor` before deep-diving any "命令怪怪的" report — it covers env, auth, and connectivity in one shot.

### Case D — Install a plugin into an IDE

```bash
npx -y rush-ai@latest plugin list --available
npx -y rush-ai@latest plugin install <name>@<marketplace> --target claude-code,cursor
npx -y rush-ai@latest plugin update
```

Targets: `claude-code`, `codex`, `cursor`, `claude-3p` (comma-separated). Use `--dry-run` to preview.

## Anti-patterns

- ❌ Running `auth login` on the user's behalf — it blocks on a browser they must drive.
- ❌ Retrying the 401-ed command in a loop instead of fixing auth first.
- ❌ Telling the user to `rush-ai plugin install rush-ai` — the CLI doesn't install itself.
- ❌ Staying in this skill after auth is green — route back to the task skill.
