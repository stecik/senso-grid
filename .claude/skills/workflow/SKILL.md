---
name: workflow
description: Use when implementing a SensoGrid feature, bug fix, refactor or test change.
---

# Deliver a change

1. Inspect the worktree, relevant skills, callers and tests. Preserve unrelated work. Questions and standalone reviews skip this cycle.
2. Write a short spec with the expected behavior, failure case and observable acceptance criteria. Plan the files, tests and checks. Keep small tasks inline. For longer tasks use uniquely named notes under `docs/specs/` and `docs/plans/` and record their exact paths.
3. For defects use [fix-bug](../fix-bug/SKILL.md). Add a failing test first and confirm why it fails. For documentation or tooling, use a concrete example or an executable check.
4. Implement the smallest complete change, including affected contracts, translations and docs. Follow [run-tests](../run-tests/SKILL.md) and verify affected browser flows.
5. Give a fresh independent reviewer the request, criteria, base revision, changed and new files, evidence and [review](../review/SKILL.md). Verify findings, fix confirmed issues, retest and repeat independent review until clean. If unavailable, record the gap and leave review open.
6. On success remove only temporary spec and plan files created for this completed task. Check ownership and intervening edits first. Keep unfinished, shared and pre-existing documents including `docs/implementation-plan.md`. Inspect the final diff and report results, skipped checks and residual risk.
