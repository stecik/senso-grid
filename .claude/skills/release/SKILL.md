---
name: release
description: Use when preparing, publishing or verifying a versioned SensoGrid GitHub release or GHCR image.
---

# Verify the release chain

1. Confirm requested scope, version and intended commit with [git](../git/SKILL.md). Separate local preparation, publication and deployment. Inspect `.github/workflows/release.yml`, `checks.yml`, `export-image.yml` and the separate security scan.
2. Match `X.Y.Z` across `pyproject.toml`, `frontend/package.json` and lockfiles. Review the README stable link and image, FastAPI version metadata and `docs/releases/X.Y.Z.md`. Describe behavior, backup needs, compatibility, rollback and checks. Call out existing metadata drift.
3. Run both suites via [run-tests](../run-tests/SKILL.md), review changes and confirm the exact revision. Pushing `vX.Y.Z` triggers checks, Linux amd64 image publication under `ghcr.io/stecik/sensogrid` with version and latest tags, a GitHub release and archive export. Push only within authorized publication scope.
4. Verify workflow outcomes, tag commit, image digest and OCI version/revision labels. Check release notes, `sensogrid-X.Y.Z-linux-amd64.tar.gz` and its `.sha256` checksum. If export alone failed, inspect existing assets and the manual export workflow before any authorized retry. Do not move an existing tag.
5. Report preparation, publication, asset verification and any [deployment](../operations/SKILL.md) separately.
