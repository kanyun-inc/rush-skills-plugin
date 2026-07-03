---
name: rush-push
description: Activate when the user has a **Rush-originated project checked out locally** (cloned via `rush-create`, or a working tree whose git origin points at `gitlab-ee.zhenguanyu.com/rush/`, or a directory containing `.rush/env.md`) and wants the Rush pod / preview URL to catch up with local commits. Triggers include "我本地改了代码，推到 Rush 上"、"更新一下 preview"、"同步下 pod"、"push 到 Rush"、"让预览地址生效"、"push the latest commits to my Rush project". Do NOT use for: (1) creating a brand-new project from a prompt — that's `rush-create`; (2) wiring a non-Rush local repo into Rush with DB/OSS — that's `rush-project-link`; (3) publishing to production / custom domain — that's `rush-deploy`; (4) plain local edits the user hasn't asked to sync.
---

# Skill: Sync a local Rush project back to its pod (`task push`)

The user already has a Rush project on disk and wants the platform side (pod + preview URL) to reflect their local commits. `npx -y rush-ai@latest task push` does exactly that: identify the project → `git push` → trigger a pod-side `git pull` → preview reloads, end-to-end in seconds. The authoritative playbook is `npx -y rush-ai@latest playbook push-local-project`.

## When to activate

- User edited a Rush-cloned repo locally and says "推上去 / 同步一下 / 更新 preview".
- User asks why the preview URL doesn't show their local changes.
- You just finished local edits on a Rush project and the user wants the shareable URL refreshed.

Do NOT activate for:

- **No Rush project exists yet** ("把这个想法做成网站") → `rush-create`.
- **Non-Rush local repo needs DB / OSS provisioning** → `rush-project-link`.
- **Production / custom domain publish** → `rush-deploy`. `task push` only refreshes the preview pod.
- Local-only edits with no ask to sync — just edit.

## Playbook

### 1. Sanity-check this is a Rush project

```bash
git config --get remote.origin.url | grep -q 'gitlab-ee.zhenguanyu.com/rush/' && echo "rush origin" || echo "not rush origin"
test -f .rush/env.md && echo "env.md present" || echo "no env.md"
```

Both fail → `task push` will refuse with `NO_RUSH_PROJECT`; route to `rush-create` (net-new) or `rush-project-link` (existing non-Rush repo) instead of forcing it.

### 2. Check auth (once per session)

```bash
npx -y rush-ai@latest auth status --json
```

Not authenticated → stop, ask the user to run `npx -y rush-ai@latest auth login` themselves (opens a browser). Don't fall through — push will 401.

### 3. Pre-check the project

```bash
npx -y rush-ai@latest check --json
```

Fix errors before pushing. The common one: Rush pods serve on `PORT=8000` — Vite projects must read `process.env.PORT` in `vite.config.ts` (the check's `fix` field gives the exact change). A `dev` script in `package.json` is required.

### 4. Commit, then push

`task push` ships **commits**, not the dirty working tree. Commit first, then:

```bash
npx -y rush-ai@latest task push
```

### 5. Report

Tell the user the preview URL refreshed and remind them the same loop (edit → commit → `task push`) works for every future sync.

## Anti-patterns

- ❌ Running `task push` with uncommitted changes and expecting them to ship.
- ❌ Using `task push` to create a project — it never creates, only syncs.
- ❌ Reaching for `task send <id>` when the user edited locally — `send` asks the cloud agent to regenerate; `push` ships the user's own commits. Don't mix them for the same change.
- ❌ Skipping `check` and debugging a dead preview afterwards — the PORT misconfig is the #1 failure.
