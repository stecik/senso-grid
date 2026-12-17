---
name: alerts
description: Use when changing SensoGrid alert rules, event persistence, offline detection, hysteresis or Web Push.
---

# Test rule transitions and delivery separately

- Trace `RuleInput` in `backend/sensogrid/schemas.py`, `Database.save_rule`, `AlertEngine.evaluate`, `PushService` and `frontend/src/pages/Alerts.vue`. Exactly one target is required. Duration is in seconds. Offline thresholds are in minutes.
- For room climate use eligible fresh values from enabled members in the current room. For offline use the youngest member age, so a single silent sensor cannot mark an otherwise active room offline. Stale climate cannot trigger or resolve an event.
- In `backend/tests/test_alerts.py` inject UTC `now` just before and at duration expiry. Check strict trigger, inclusive reset, pending cancellation, persistence through restart, one active event and one resolution. Include disabled rules and room changes.
- Keep local event updates transactional and independent of optional push. Mock delivery in `test_api.py` or a focused test. Cover absent keys, disabled preferences, transient failures and cleanup of expired subscriptions on 404/410. Preserve [security checks](../security/SKILL.md) and existing VAPID identity. Actual push tests contact external providers.
