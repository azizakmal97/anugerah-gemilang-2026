---
name: gate-exit-1-on-soft-warn
description: check-file-sizes.mjs exits 1 on soft warns, so the §18 gate chain always "fails" locally; CI allows exit 1
metadata:
  type: project
---

Symptom (2026-12-03): `npm run lint && npm test && npm run build && node
scripts/check-file-sizes.mjs` ended with exit code 1, even though lint, 111 tests and build
all passed. Only `⚠️ SOFT WARN` lines were printed.

Root cause: `scripts/check-file-sizes.mjs` ends with `process.exit(worst)`, where a soft
breach sets `worst = 1` and a hard breach `worst = 2`. Soft warns are the normal state of this
repo (index.html 235/200, style.css 613/600, forms.js 333/250, vote.js 357/250, four test files).

Fix: read the level, do not trust the exit code. Exit 2 = hard breach, fix it. Exit 1 with only
SOFT lines = pass. CI agrees: `.github/workflows/ci.yml` runs
`node scripts/check-file-sizes.mjs || [ "$?" -eq 1 ]`.

**How to apply next time:** when the chain returns 1, check for a `🛑 HARD FAIL` line before
believing something broke, and do not go hunting for a failure that is not there.
