---
name: git
description: "Draft or check SensoGrid commits, choose a branch, tidy unpublished changes, synchronize Git history or push a reviewed batch."
---

# Git workflow

Use `develop` for day-to-day work and `main` for stable releases. Base ordinary changes on `develop`. Promote a verified revision to `main` only as requested, using a fast-forward when possible. Keep branch integration, tagging and deployment separate. Work directly on the agreed branch by default. Open a pull request only when explicitly requested or required by a project rule. Check the current branch, upstream and worktree before switching. Preserve unrelated edits and staging. A request for advice or a commit message needs only a reply.

## Commit one logical change

Inspect `git status -sb`, `git diff`, `git diff --cached` and relevant untracked files. Keep a fix and its regression test together. Stage only intended paths or hunks. Check the staged patch and `git diff --cached --check`, run relevant tests and verify the resulting commit and remaining status.

Use `type(scope): imperative summary` in English. Require one short lowercase scope, a specific lowercase verb and no trailing period. Aim for 50 characters, maximum 72. Choose `feat`, `fix`, `sec` (security), `chore`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `style` or `revert`. Explain non-obvious risks and migrations in a short body. Mark breaking changes with `!` before the colon and a `BREAKING CHANGE:` footer.

```text
fix(ble): ignore incomplete sensor readings
sec(config): redact credentials from logs
```

## Synchronize and publish

- Before integrating or pushing, verify the remote, fetch the target refs and inspect both sides with `git log --left-right --oneline <remote>/<branch>...HEAD`. Check first pushes against the agreed base and verify the destination is absent. Fast-forward when possible. Prefer rebasing private commits onto the updated base over a merge commit.
- Fold corrections into your own unpushed work for this task. Use `git commit --amend --no-edit` for the latest commit or `git commit --fixup=<sha>` then `git rebase -i --autosquash <base>` for an earlier one. Choose a base before the target, check the entire range is private, then verify the history, diff and tests again. Leave older work alone. Use a follow-up commit for published or uncertain history.
- When a push is authorized, review the entire outgoing range for unrelated commits. Unless asked otherwise, finish all intended commits and checks locally and send them in one push to avoid repeated GitHub Actions runs. Deployments, releases and tags require their own scope. Confirm the remote SHA afterward.
- If rejected, fetch and reassess. Never use plain `--force`. Every forced update requires the user's explicit approval for that specific remote, branch, expected old SHA and replacement. Respect branch protection. Only after approval use `git push --force-with-lease=refs/heads/<branch>:<expected-sha> <remote> HEAD:refs/heads/<branch>`. If the lease fails, stop and review the new tip. Previous approval does not cover a retry.
