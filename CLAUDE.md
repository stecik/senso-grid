# SensoGrid

Local climate monitoring for Xiaomi sensors broadcasting BTHome v2. A FastAPI service
receives measurements and serves a Czech/English Vue PWA. SQLite stores configuration
and current state. InfluxDB 3 Core stores history. See [README](./README.md) for setup.

## Project skills

Start changes with `workflow`. For questions, diagnostics and standalone reviews, go straight
to the relevant skill and keep the investigation read-only.

| Task | Skills |
| --- | --- |
| Implement, refactor or fix | [workflow](./.claude/skills/workflow/SKILL.md), [coding-style](./.claude/skills/coding-style/SKILL.md), [fix-bug](./.claude/skills/fix-bug/SKILL.md) |
| Change FastAPI routes or application lifecycle | [backend](./.claude/skills/backend/SKILL.md) |
| Decode BLE advertisements or change collection | [bthome](./.claude/skills/bthome/SKILL.md) |
| Investigate missing readings or change diagnostic bundles | [diagnostics](./.claude/skills/diagnostics/SKILL.md) |
| Change history, migrate SQLite, recover data or back up | [storage](./.claude/skills/storage/SKILL.md) |
| Change alerts or Web Push | [alerts](./.claude/skills/alerts/SKILL.md) |
| Change or verify the PWA, charts or floor plans | [frontend](./.claude/skills/frontend/SKILL.md) |
| Write or run tests and static checks | [run-tests](./.claude/skills/run-tests/SKILL.md) |
| Review changes or assess security | [review](./.claude/skills/review/SKILL.md), [security](./.claude/skills/security/SKILL.md) |
| Work on Docker, native collection or deployment | [operations](./.claude/skills/operations/SKILL.md) |
| Commit, synchronize or publish a release | [git](./.claude/skills/git/SKILL.md), [release](./.claude/skills/release/SKILL.md) |
| Create or improve project skills | [write-skill](./.claude/skills/write-skill/SKILL.md) |

## Rules

- Work on `develop` by default. Reserve `main` for stable releases. Follow the Git skill before committing or pushing.
- Check current code and tests. The original contract and LT/GATT incident notes describe older behavior.
- Keep demo and live data separate. Never invent missing samples or silently switch to demo.
- Keep credentials, raw diagnostics and private sensor data out of Git and reports.
- Operate devices, services and live stores only within the requested scope.
- Maintain skills in `.claude/skills/`. Codex reads them through the `.agents/skills` symlink.
