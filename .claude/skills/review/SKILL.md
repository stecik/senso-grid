---
name: review
description: Use when independently reviewing a SensoGrid change, patch or proposed implementation.
---

# Review the result read-only

1. Compare the actual diff and new files with the requested behavior and base revision. Account for staged and unstaged work. Check caller paths and tests independently of the implementation summary.
2. Trace a success and failure through affected boundaries. Check stale or duplicate frames, sensor moves, queue replay, auth, archived rooms and notification transitions as relevant. For UI verify locale, unit, accessibility and offline behavior. Apply [security](../security/SKILL.md) at trust boundaries.
3. Check evidence against [run-tests](../run-tests/SKILL.md). Distinguish mocked checks, browser observations, live hardware and recovery results. Note missing coverage. Avoid changing the working tree or running live operations.
4. Lead with concrete findings ordered by severity. Include file and line, triggering conditions, impact and a regression check. Separate assumptions from demonstrated defects. If clean, say so and list remaining gaps. Recheck fixes against the updated diff and evidence.
