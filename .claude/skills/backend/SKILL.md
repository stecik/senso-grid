---
name: backend
description: Use when changing SensoGrid FastAPI routes, Pydantic validation, runtime lifecycle or the API contract.
---

# Change FastAPI behavior

1. Trace the endpoint in `backend/sensogrid/api.py` through `schemas.py`, `db.py` or `runtime.py` and its consumer in `frontend/src/lib/`. Consult authenticated `/api/openapi.json` on an isolated instance if needed. Verify historical examples against current models.
2. Keep private routes on the authenticated `api` router. Reuse `StrictModel` and existing exception handlers in `main.py`. Preserve JSON `detail`, status codes and actionable validation errors without exposing internal exceptions.
3. For PATCH, validate merged settings and preserve omitted fields. On sensors use `exclude_unset=True`. Explicit null unassigns a room or clears the sampling override. Include false and zero in boundary tests.
4. Keep startup and cleanup in `create_app` lifespan. Start the runtime once, cancel and await background tasks, then release clients. Verify demo seeding is isolated. Delegate persistence to [storage](../storage/SKILL.md).
5. Update TS types, consumers and applicable docs. Extend `backend/tests/test_api.py` for success, unauthorized access, validation and persisted side effects. Include unavailable dependencies where relevant.
