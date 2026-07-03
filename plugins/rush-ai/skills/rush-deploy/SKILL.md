---
name: rush-deploy
description: Activate when the user wants to **publish an existing Rush web-builder project to production or a custom domain** — flipping a built version live at `https://<prefix>.rush.zhenguanyu.com/`. Triggers include "上线 / 正式发布 / 发到 prod"、"换个正式域名，别再用 preview 地址"、"deploy 到 <prefix>.rush.zhenguanyu.com"、"把这个版本发到线上"、"配置线上环境变量". Also covers `task versions`（列可发布版本）、`task domain check`（验证域名前缀）、`task env`（preview/production 环境变量）。Do NOT use for: (1) creating a new site — `rush-create`; (2) refreshing the preview pod with local commits — `rush-push`; (3) `task link` projects — they have `template = null` and cannot deploy today; (4) rollback — no rollback command exists, redeploy an earlier version with `--version <hash>`.
---

# Skill: Publish a web-builder project to production (`task deploy`)

The user has a Rush **web-builder** project (created via `rush-create` or the Web UI) and wants a branded, production URL instead of the preview address. `npx -y rush-ai@latest task deploy <id>` picks a built version, optionally binds a custom domain prefix, and flips it live. The authoritative playbook is `npx -y rush-ai@latest playbook deploy-to-prod`.

## When to activate

- "把这个站上线"、"发正式版"、"要一个正式域名".
- User references a web-builder task id and asks for a production URL.
- User wants to manage production/preview env vars, list deployable versions, or check whether a domain prefix is free.

Do NOT activate for:

- **New site from a prompt** → `rush-create`, come back here after.
- **Preview refresh from local commits** → `rush-push`.
- **`task link` projects** → `template = null`, not deployable today; explain the limitation instead of forcing it.
- **Rollback** → no `task rollback` exists; redeploy the earlier version via `--version <hash>`.

## Playbook

### 1. Check auth (once per session)

```bash
npx -y rush-ai@latest auth status --json
```

Not authenticated → stop, ask the user to run `npx -y rush-ai@latest auth login` themselves.

### 2. Confirm the project is deployable

```bash
npx -y rush-ai@latest task status <id> --json | jq '{agent, template}'
```

Required: `agent == "web-builder"` AND `template` non-null (e.g. `react-tailwind-v3`, `nextjs-fullstack`). Either check fails → stop and explain; do not force `task deploy`.

### 3. Pick a version

```bash
npx -y rush-ai@latest task versions <id> --last 5
```

Default to the latest unless the user named a specific commit / version.

### 4. Custom domain (optional)

If the user wants a branded prefix, validate it first — 1-30 lowercase letters/digits/hyphens:

```bash
npx -y rush-ai@latest task domain check <prefix>
```

Taken or invalid → ask the user for another prefix; don't silently pick one for them.

### 5. Production env vars (if the app needs them)

```bash
npx -y rush-ai@latest task env list --json
npx -y rush-ai@latest task env set <KEY> <value>
npx -y rush-ai@latest task env rm <KEY>
```

Set production secrets **before** deploying so the first live version works.

### 6. Deploy — confirm with the user first

Publishing is outward-facing: confirm the version + domain with the user before flipping it live.

```bash
npx -y rush-ai@latest task deploy <id> --version latest --domain <prefix> --yes
# --env test|production (default production; Next.js only deploys to production)
```

### 7. Report

Give the user the production URL, the version deployed, and note that "rollback" = redeploying an earlier hash from `task versions`.

## Anti-patterns

- ❌ Deploying without checking `agent` / `template` — fails with a confusing error on non-web-builder or link projects.
- ❌ Passing `--yes` before the user confirmed the domain and version — publish is outward-facing.
- ❌ Inventing a domain prefix the user never approved.
- ❌ Deploying first, then setting production env vars — the first live version breaks.
- ❌ Using `task deploy` (no id) for preview sync — that legacy shim forwards to `task push`; use `rush-push` explicitly.
