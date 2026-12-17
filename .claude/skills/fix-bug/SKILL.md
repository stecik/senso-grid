---
name: fix-bug
description: Use when reproducing and correcting SensoGrid defects, intermittent failures or regressions.
---

# Isolate the failure

1. Record expected and observed behavior, mode, affected sensors or views, version and UTC interval. For missing values start with [diagnostics](../diagnostics/SKILL.md). Preserve evidence before intervention.
2. Trace the first divergence from input to output. A recent BLE packet can coexist with stale climate data, and a fresh dashboard can coexist with a blocked outbox. Check each separately.
3. Reproduce in a focused fixture with a controlled clock, fake driver, temporary database or saved synthetic response. Demonstrate the failure before editing the implementation. For a hardware-only issue state the limits of the reproduction.
4. Correct the cause at its owner. Add a neighboring success or boundary case and verify the original symptom and adjacent paths with [run-tests](../run-tests/SKILL.md). Return to [workflow](../workflow/SKILL.md) for review. Separate a confirmed fix from a workaround or untested hypothesis.
