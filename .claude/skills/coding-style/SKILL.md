---
name: coding-style
description: Use when writing or reviewing SensoGrid Python, TypeScript, Vue and test code.
---

# Match local conventions

- Use explicit imports. Annotate Python parameters and returns, including fixtures and scripts. Follow Ruff's Python 3.12 target and 100-column format. Prefer the existing Protocol and TypedDict patterns for external interfaces. Narrow dynamic JSON at the boundary.
- Keep validation in Pydantic models. Use Literal or an existing enum for closed choices. Distinguish omitted fields from explicit null, zero and false. A battery at 0% is valid.
- Use aware UTC instants for persisted timestamps and monotonic time for elapsed waits. Preserve cancellation and close async resources. Keep blocking operations off the event loop.
- Match surrounding Vue single-file components and strict TypeScript. Reuse typed helpers in `frontend/src/lib/` and localized messages in `src/i18n.ts` under `frontend/`. Avoid reformatting unrelated dense files.
- Keep dependency changes intentional and synchronize the affected lockfile. Use [run-tests](../run-tests/SKILL.md) for static checks.
