---
name: security
description: Use for a defensive SensoGrid review or when changing authentication, input validation, secrets, network access or diagnostics.
---

# Check trust boundaries

- In `api.py` check first-user setup, login throttling, hashed credentials and sessions, expiry and logout. Require the authenticated router for data, diagnostics and OpenAPI. Preserve Origin and Fetch Metadata checks, strict HttpOnly cookies and secure proxy configuration.
- Trace untrusted BLE data, floor plan imports, history filters and paths. Keep bounds, finite values, schema validation, SQL parameter binding or existing quoting and static file containment. Test invalid inputs against local fixtures.
- Preserve `push.py` HTTPS provider restrictions, public DNS checks and redirect rejection. Mock DNS and delivery. Keep API and health responses outside service worker caches.
- Protect `.env`, `.secrets/`, cookies, push endpoints and raw diagnostic archives. Check redaction and bounded reads. Keep Influx private and the app unprivileged.
- For dependency work check `.github/workflows/security-scan.yml` and actual scan coverage. Trivy checks both lockfiles including dev dependencies and flags HIGH/CRITICAL. The image and OS require separate evidence. Report incomplete scans explicitly.
