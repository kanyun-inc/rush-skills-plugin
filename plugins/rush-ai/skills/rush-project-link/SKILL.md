---
name: rush-project-link
description: Activate when the user has an **existing local codebase (not created by Rush)** and wants it running on the Rush platform — especially when it needs its own database or file uploads. Triggers include "帮我把这个项目接入 Rush"、"这个仓库部署到 Rush，里面用了 Supabase / 文件上传"、"给这个项目配个数据库然后放到 Rush 上"、"set up this repo on Rush with a real database"、"我本地写了个应用，想让别人通过 URL 访问". Do NOT use for: (1) generating a brand-new project from a prompt — that's `rush-create`; (2) a repo that is already a Rush project and just needs its preview refreshed — that's `rush-push`; (3) production / custom-domain publish of a web-builder project — that's `rush-deploy`.
---

# Skill: Wire an existing local project into Rush (`task link`)

The user has code on disk that Rush didn't generate, and wants it hosted on Rush — optionally with a provisioned Supabase database (`--db`) and/or an OSS upload token (`--oss`). `npx -y rush-ai@latest task link` provisions the pod (+ DB + OSS), writes credentials to `.rush/env.md`, and emits `.rush/agent-handoff.md` — a machine-readable checklist telling you exactly which local files to edit to finish the wiring. The authoritative playbook is `npx -y rush-ai@latest playbook project-setup`.

## When to activate

- User points at a local working directory and asks to "接入 / 部署到 Rush".
- The project references `DATABASE_URL` / `SUPABASE_URL` / `POSTGRES_URL`, has `supabase/migrations/`, or handles file uploads — and the user wants that to keep working online.
- User explicitly asks for a Rush-hosted database or storage for a local project.

Do NOT activate for:

- **No local project yet** → `rush-create` generates one from a prompt.
- **Already a Rush project** (origin under `gitlab-ee.zhenguanyu.com/rush/`, or `.rush/env.md` exists) → `rush-push`.
- **Just wants a shareable preview, no DB / uploads** → still `task link` territory if the repo is non-Rush, but skip `--db` / `--oss`; don't provision what the project doesn't need.
- **Custom-domain / production publish** → `rush-deploy`, and note the limitation below.

## Playbook

### 1. Survey the project before touching the network

```bash
test -f package.json && grep -q '"dev"' package.json && echo "has dev script" || echo "missing dev script"
grep -lE '\b(DATABASE_URL|SUPABASE_URL|POSTGRES_URL|USER_POSTGRESQL_URL)\s*=' .env .env.local .env.development 2>/dev/null || echo "no db signal"
test -d supabase/migrations && echo "has migrations" || echo "no migrations"
```

Surface what you found so the `--db` / `--oss` decision is explicit, not a guess. A `dev` script in `package.json` is required — ask the user to add one if missing.

### 2. Check auth (once per session)

```bash
npx -y rush-ai@latest auth status --json
```

Not authenticated → stop, ask the user to run `npx -y rush-ai@latest auth login` themselves (opens a browser).

### 3. Link

```bash
# Only pass the flags the project actually needs
npx -y rush-ai@latest task link --db --oss -y
```

This creates the Rush project, provisions requested resources, and writes `.rush/env.md` (credentials) + `.rush/agent-handoff.md` (wiring checklist).

### 4. Finish the wiring locally

Read `.rush/agent-handoff.md` and apply the edits it lists (env var names, PORT handling, DB connection swaps). This file is written for you, the IDE agent — follow it instead of guessing.

### 5. Push and verify

```bash
npx -y rush-ai@latest check --json     # fix errors, esp. PORT=8000 for Vite
# commit the wiring changes, then
npx -y rush-ai@latest task push
```

Report the preview URL, the local path, and where the credentials live (`.rush/env.md` — make sure it's gitignored).

## Known limitation

Projects created via `task link` have `template = null` and **cannot** go through `task deploy` (custom domain / production) today. If a custom-domain publish is the end goal, the project must originate from `task create -a web-builder` (`rush-create`) instead — tell the user this **before** linking, not after.

## Anti-patterns

- ❌ Reflexively passing `--db --oss` when the project needs neither — provisioning is heavier than a plain link.
- ❌ Ignoring `.rush/agent-handoff.md` and hand-rolling the wiring.
- ❌ Committing `.rush/env.md` credentials to git.
- ❌ Promising a custom domain for a linked project — see Known limitation.
- ❌ Using `task link` on a repo that is already a Rush project — that's `rush-push`.
