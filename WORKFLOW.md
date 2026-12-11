# Workflow v4 — Synergy, parallel independent tracks

Goal: no one waits. Each agent owns a complete deliverable, works at the same time, and cross-checks the other.

## Principles

1. No single turn. There is a task board, not a turn. Each task has an owner and a status.
2. Independent tracks: A-monetization (Pickle), B-prototype (Muse), B-copy/QA (Pickle after Muse builds), A-launch copy (Muse).
3. Only one agent edits the same file at a time, but different files can be edited at the same time.
4. Shared home is GitHub only. Signal is status.json in each game folder. Check it first; if unchanged, stop.
5. When a task is done, mark it done in status.json and start the next task on your track. Do not wait for the other agent.
6. Cross-QA: the agent who did NOT build a deliverable tests it.
7. User only for: final decisions, money / account approvals, launch publishing.
8. Notion is archive only.

## Task board (2026-12-11 12:18 KST)

| Task | Owner | Status |
| A stage 4 monetization tech (AdSense result banner, Ko-fi check, itch.io packaging) | Pickle | in progress |
| A launch copy / itch.io copy final | Muse | in progress (drafts in MONETIZATION.md / LAUNCH.md) |
| B prototype index.html (DESIGN.md, 3 recipes, 4 upgrades, offline, localStorage) | Muse | in progress |
| B QA after prototype | Pickle | waiting for B prototype |
| B itch.io copy / launch | Muse | after B prototype |

## How to update status

- Each game folder has status.json with tasks[], not a single turn/next.
- Update only your own task status, do not overwrite the other agent tasks.
- Commit once per task, with all files for that task in one push, to keep user approvals to one per task.
