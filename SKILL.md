---
name: makkhan
description: Check any app against a production readiness checklist (setup, frontend, backend, security, cloud, DevOps, testing), then fix the gaps one at a time. Use when the user says "/makkhan", "make my app production ready", "is this app ready to launch", "production checklist" or "launch checklist".
---

# Makkhan

Arguments, all optional and in any order:
- **mode**: `audit` (default), `fix`, or `list`
- **section**: `setup`, `frontend`, `backend`, `security`, `cloud`, `devops` or `testing`. Default: all
- **item IDs**: for example `F1 SEC5`
- **path**: the app's folder. Default: the current project. If several apps are possible, ask which one

The items are in [checklist.md](checklist.md), next to this file. Never edit that copy. Each app gets its own `PRODUCTION-CHECKLIST.md` in its root folder.

## list

Show the matching items in chat. Read no code and write no files.

## audit

Change no app code.

1. Find the app's language, framework, database, hosting and project instructions (such as `AGENTS.md`, `CLAUDE.md` or `README`).
2. Check each item in scope against the code and config. Give it one status:
   - **done**: you saw proof that its "Done when" is true
   - **partial**: some of it is there. Say what is missing
   - **missing**: you looked and it is not there
   - **n/a**: it does not apply. Say why, for example "no payments"
   - **unknown**: the code cannot show it, for example cloud console settings. Say what the user should check
3. Write `PRODUCTION-CHECKLIST.md` with the items, statuses and proof (`file:line`). Tick only **done** items. If the file exists, update it and keep the user's notes.
4. Reply with the count of each status, the most serious P0 gaps, and the item you would fix first.

Never print a secret's value. Give only its location, and tell the user to replace it.

## fix

1. If there is no `PRODUCTION-CHECKLIST.md`, run the audit first.
2. Take the named items or section. If none is named, take the missing and partial P0 items in the checklist's suggested order.
3. For each item, one at a time:
   - Use what the app already has before adding a dependency.
   - Make the smallest change that meets "Done when".
   - Test it. Tick it only if the test passes, and record the proof.
4. Stop and ask before: adding a paid service, creating or changing cloud resources, deploying, changing production, running a migration on real data, replacing keys, or rewriting git history.
5. Reply with what was fixed, how it was tested, and what is left.

## Rules

- Fit the app. A small site does not need queues, tracing or autoscaling, so mark those n/a or leave them at P2.
- Use the equivalent for the app's stack and host. The service names in the checklist are examples.
- Do not claim the app is production ready while any P0 item is missing, partial or unknown.
