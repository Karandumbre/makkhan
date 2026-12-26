# Makkhan 🧈

**Make any app production ready, and smooth as butter.** *Makkhan* (मक्खन) is Hindi for butter.

Makkhan is a skill for Claude Code. It checks your app against 46 items, shows proof for each result, and fixes the gaps one at a time.

## Install

```bash
git clone https://github.com/Karandumbre/makkhan.git ~/.claude/skills/makkhan
```

Start a new Claude Code session, open your app's folder and type `/makkhan`.

To update:

```bash
git -C ~/.claude/skills/makkhan pull
```

It uses the open [Agent Skills](https://agentskills.io) format. For other agents that support it, clone it into that agent's skills folder.

## Use

| Command | What it does |
|---|---|
| `/makkhan` | Checks the app and marks each item done, partial, missing, n/a or unknown. Changes no app code. |
| `/makkhan security` | Checks one section only. |
| `/makkhan fix` | Fixes the must-have gaps one at a time and tests each one. |
| `/makkhan fix F1 SEC5` | Fixes only the items you name. |
| `/makkhan list` | Shows the checklist. |

Results are saved in your app as `PRODUCTION-CHECKLIST.md`.

## What it checks

| Section | Examples |
|---|---|
| `setup` | separate environments, secrets, migrations |
| `frontend` | debounce, lazy loading, layout shift, responsive layout, empty states |
| `backend` | N+1 queries, pagination, caching, queues, idempotent payments |
| `security` | password hashing, API keys, roles, SQL injection, rate limits, cookies |
| `cloud` | backups, compression, load balancing, scaling, budget alerts |
| `devops` | CI, logs, rollback, p95 latency, tracing |
| `testing` | integration, access, double payment, backup restore, load |

Every item has a priority and a "Done when" test. See the [full checklist](checklist.md).

## Safety

The skill tells Claude to ask before it adds a paid service, deploys, changes production, migrates real data or replaces keys. These are instructions, not a technical lock, so review changes before you ship them. It is not a replacement for a professional security review.

## License

[MIT](LICENSE)
