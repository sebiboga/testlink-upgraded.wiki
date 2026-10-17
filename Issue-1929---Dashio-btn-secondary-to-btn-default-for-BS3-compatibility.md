# Issue #1929 — Dashio btn-secondary → btn-default for BS3 compatibility

## Symptom
Modal Cancel/Close and other secondary buttons rendered unstyled across modern Dashio screens. Templates used Bootstrap 4/5 class `btn-secondary` while the theme ships Bootstrap 3.4.1 (no `.btn-secondary`; BS3 uses `.btn-default`).

## Root cause
- `gui/templates/dashio/lib/bootstrap/css/bootstrap.min.css` is Bootstrap v3.4.1 (BS3)
- BS3 defines `.btn-default` for secondary/default styling; `.btn-secondary` does not exist in BS3
- 37 HTML templates under `gui/templates/` contained `btn-secondary` (69 occurrences total)

## Fix
Replaced all `btn-secondary` with `btn-default` in affected HTML templates. Minimal class-name substitution only.

## Affected files (summary)
37 HTML template files across areas including plans, requirements, testcases, results, cfields, environments, keywords, usermanagement, testdata, etc. (69 total occurrences).

## Verification
- Post-fix grep: `grep -rn 'btn-secondary' gui/templates` → 0
- Secondary buttons now use BS3 `btn-default` styling
- No functional behavior changes; no new console/server errors
- Event Viewer shows no new Error/Warning entries
- Regression test suite added to `tmp/TLU_Test_Cases.md`

## Evidence
Commit hashes (on branch `fix/issue-1929`): 913e986c6 (fix), 19258b92d (regression suite), 04dff1caf (docs)
Diff summary: 38 files changed (37 HTML templates + .ci_target_issue), 70 insertions(+), 70 deletions(-)

## Status
Fixed and pushed to `fix/issue-1929`. VERIFIED.
