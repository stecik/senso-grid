---
name: write-skill
description: Use when creating, revising or evaluating SensoGrid project skills or the root task catalog.
---

# Maintain one set of instructions

1. Check the [catalog](../../../CLAUDE.md) for overlap. Choose one ordinary request and a failure case, such as a stalled outbox despite fresh BLE readings. Define success and allowed side effects. Verify paths and commands against code, tests and workflow files.
2. Extend the nearest skill or add `.claude/skills/<kebab-name>/SKILL.md` with YAML `name` matching its directory and a precise `description` explaining when to select it. Use relative links. Link each skill exactly once in the CLAUDE task table. Preserve the one-line AGENTS pointer and the relative `.agents/skills` symlink.
3. From the repository root with Python and PyYAML run `python .claude/skills/write-skill/scripts/test_skills.py`. Check referenced commands and paths beyond those structural tests.
4. Have a fresh independent reviewer try both scenarios with only the task, permitted scope, fixtures and skill access. Keep the rubric private. Use synthetic data or read-only exercises for live operations. Evaluate decisions and evidence, fix confirmed gaps and rerun checks with a fresh reviewer. For this skill, trial a leaf skill without recursive delegation. Report remaining untested behavior.
