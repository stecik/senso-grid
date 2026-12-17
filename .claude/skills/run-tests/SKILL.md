---
name: run-tests
description: Use when writing regression tests, choosing checks or verifying a SensoGrid change locally or against CI.
---

# Write and run checks

## Design

- Put pytest cases in `backend/tests/test_*.py`. For API tests follow `test_api.py` with `tmp_path`, `Settings(mode="off", data_dir=tmp_path)`, `create_app(..., runtime_factory=FakeRuntime)` and a TestClient context. The real runtime still starts the Influx writer in off mode.
- Inject synthetic advertisements, fixed timestamps, fake storage and mocked push delivery. Assert persisted state after restart and failure paths where relevant. Avoid sleeps and real adapters.
- Put Vitest cases beside helpers in `frontend/src/lib/*.test.ts`. Check units, unavailable data, geometry or late responses at the public boundary. Use [frontend](../frontend/SKILL.md) for actual interaction.
- Run a focused case before and after the edit, e.g. `uv run pytest backend/tests/test_bthome.py -q` or `npm run test -- src/lib/geometry.test.ts` from `frontend/` for the latter.

## Verify

Match `.github/workflows/checks.yml`. Use Python 3.13 and Node 22.12+ with locked dependencies. Run the affected suite. Run both suites for cross-stack changes and releases. Keep `SENSOGRID_TEST_INFLUX_URL` unset for ordinary runs.

Prepare the environment with `uv sync --frozen --group dev` and run the Python checks from the repository root.

```sh
uv run ruff check .
uv run ruff format --check .
uv run ty check --error-on-warning
uv run pytest
```

Run the client checks from `frontend/`. Start with `npm ci` on a fresh checkout or lockfile change.

```sh
npm run lint
npm run test -- --run
npm run build
```

Build includes vue-tsc. Only opt into `backend/tests/test_influx_integration.py` with a disposable Core instance and both `SENSOGRID_TEST_INFLUX_URL` and `SENSOGRID_TEST_INFLUX_TOKEN`. It writes to `sensogrid_integration`. Report failures and skips separately.
