---
name: frontend
description: Use for Vue, localization, responsive UI, charts, PWA caching, floor plan imports and browser verification in SensoGrid.
---

# Change and exercise the PWA

- Trace `frontend/src/main.ts` routes to `pages/` and components. Reuse `api.ts`, `types.ts`, `requests.ts` and `state.ts` under `frontend/src/lib/`. Keep Czech and English in `src/i18n.ts`, light/dark/system appearance and keyboard access. Distinguish stale, missing, loading, offline, unauthorized and demo states.
- Keep stored temperatures and heatmap endpoints in Celsius. Convert display only. Format UTC timestamps locally. Check chart aggregates and real sample counts even where lines bridge gaps. Guard against older requests overwriting newer selections.
- For `Editor.vue` and `Plan.vue` check SVG coordinates under zoom and pan, snap, vertex edits, sensor assignment, undo/redo and export. Preserve stable IDs. POST to `/api/floorplan/preview` without changes, then PUT the validated plan to `/api/floorplan` only on apply. Verify invalid polygons, out-of-room sensors, atomic save and archive behavior in `backend/tests/test_floorplan.py` and geometry/heatmap Vitest tests.
- For PWA edits align `public/sw.js` with the literal replacements in `vite.config.ts`. Inspect the built worker's cache name and precache list. Cache only the shell. Exclude API and health data.
- Follow [run-tests](../run-tests/SKILL.md). Use an [isolated demo](../operations/SKILL.md) in a browser. Check affected flows at phone and desktop sizes, both locales, focus, touch and console errors. For offline changes test a built shell after first online load, offline reload and reconnection. Record which checks ran.
