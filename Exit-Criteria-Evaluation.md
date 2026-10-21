# Exit Criteria Evaluation (modernized) — Issue #1953 / feature #1088

Screen: `gui/templates/strategy/exitCriteriaEvaluation.html`
BFF: `api/exitcriteriaevaluation/index.php`
ASIDE: Test Strategy → *Exit Criteria Evaluation* (new entry, `$TLS_href_test_strategy_exit_evaluation`, present in all 19 server locales).

## Purpose

The [Exit Criteria Definitions](Exit-Criteria-Definitions) screen (#1936) captures
the criteria of a test project — test level, entry/exit text and one **measurable
metric** with a target value. It is CRUD only: it never says whether those criteria
are actually **met** by the execution of a test plan. This screen is the evaluation
half of feature issue #1088 (*Implement definition of EXIT CRITERIA*) and answers
exactly that question, read-only.

## Screen features

- Teal Dashio header with subtitle + client-side `TLi18n` locale switcher (10 locales).
- Toolbar: **project** selector, **test plan** selector, **build** selector,
  **platform** selector, **Evaluate** and **Refresh** buttons.
- **Verdict banner**: `ready` / `not_ready` / `manual` / `no_data` with a body
  sentence and the counts `Met · Not met · Manual · N/A`.
- **Six KPI tiles**: Criteria, Measurable, Met, Not met, Manual, Met %.
- **Plan-results strip**: Assigned, Executed, Not run, Passed, Failed, Blocked,
  Progress %, Pass rate %.
- **By test level** table: the six canonical levels (unit, integration, system,
  acceptance, regression, release) with their criteria / met / not met / manual /
  N/A counts.
- **Criteria DataTable**: Name (clickable → details modal), Level, Metric, Actual,
  Target, Status, Actions. Sortable and searchable; explicit *no match* state.
- **Details modal**: test level, metric, the comparison line
  (`85.7% ≥ 80% (minimum)`), the status, the entry criteria and the exit criteria.
- **Three convention hints** that state the judging rules in words.
- Footer: `N exit criteria.` + the generated timestamp.
- State cards for 401 / 403 / 404 / 400 / 405.

## The model

- **Unit of work** — a `testplan_tcversions` assignment row (a test case version
  assigned to the plan).
- **Result of a test case version** — its **latest** execution
  (`MAX(executions.id)`) for that (tcversion, platform) inside the selected plan
  and build.
- **Percentage metrics** (`progress`, `pass_rate`, `req_coverage`) are
  **minimums** — the criterion is met when `actual ≥ target`.
- **Count metrics** (`failed`, `blocked`) are **maximums** — met when
  `actual ≤ target`.
- `metric = none` is never judged automatically → **Manual review**.
- A criterion without a target value is **Not evaluated**.
- **Verdict** — `no_data` when the plan has no assigned test case; `manual` when
  no criterion is measurable; `not_ready` when at least one measurable criterion
  is not met; `ready` otherwise.
- **Scope** — the whole plan, optionally restricted to one build and/or one platform.

## BFF API — `api/exitcriteriaevaluation/index.php`

Session auth + same-origin CSRF guard (`bffSameOriginGuard`) + inactivity timeout
(`bffEnforceSession`). Read only — there is **no write verb at all**. Rights are
checked on the **addressed** test project **before** it is resolved (the #1697
lesson: no existence oracle).

| Route | Meaning |
|---|---|
| `GET\|HEAD ?action=projects` | `{projects:[{id,name,prefix}]}` — the projects the caller may read |
| `GET\|HEAD ?action=init&tproject_id=N` | `{context:{project, plans, builds, platforms}, metrics, levels}` |
| `GET\|HEAD ?action=evaluate&tplan_id=M[&tproject_id=P][&build_id=B][&platform_id=PL]` | `{context, verdict, metrics, levels, criteria[]}` |

- read = `mgt_view_tc` **or** `mgt_modify_tc` on the project.

Machine codes: `not_authenticated` (401), `no_right` (403), `unknown_action` (400),
`invalid_request` (400), `invalid_parameter` (400 — an array parameter), `tplan_not_found`
(404), `tproject_not_found` (404), `project_mismatch` (404 — the plan belongs to
another project), `method_not_allowed` (405, `Allow: GET, HEAD`).

## i18n

92 `ecv.*` keys plus `footers.exitCriteriaEvaluation` in **all 10** client bundles
(`gui/templates/i18n/*.json`), plus `$TLS_href_test_strategy_exit_evaluation` in
all 19 server locales. `ai/verify_i18n_coverage.sh` passes (9324 keys, 9/9 bundles).

## Verification

Suite `Suite — Issue #1953` in `tmp/TLU_Test_Cases.md` (15/15 PASS). Verified in the
browser as admin: render, verdict, build and platform filters, the criteria search,
the details modal, the empty-project state, the 403 (right-less user) and 404
(unknown project / cross-project plan) states; console clean; Event Viewer shows
only AUDIT rows, **0 new Error/Warning**. BFF error paths exercised over curl
(400/401/403/404/405). English and Romanian render fully translated, with no raw
`ecv.*` key on the page. `php -l` clean on the BFF.

## Bugs found while testing this screen

1. **The build selector, the platform selector and the Evaluate button were dead.**
   The global function was named `evaluate()`, and an inline `onchange` / `onclick`
   handler resolves a name through `document` **before** `window` — so
   `document.evaluate` (the XPath API) shadowed it and the console logged
   3 × `Uncaught TypeError: Failed to execute 'evaluate' on 'Document': 2 arguments
   required, but only 0 present. (0 args)`. The function was renamed to
   `runEvaluation()`; the BFF `action=evaluate` contract is unchanged.
2. **An unknown deep link silently fell back to the first accessible project.**
   `?tproject_id=99999` (or a `?tplan_id=` of another project) now shows the
   **Not found** state card instead of quietly displaying a different project.

## Screenshots

![Exit Criteria Evaluation — verdict banner, KPI tiles, plan-results strip, per-level breakdown and the criteria grid (English)](ecv_en.png)
![Exit Criteria Evaluation — the criterion details modal](ecv_details.png)
![Exit Criteria Evaluation — the same dashboard in Romanian](ecv_ro.png)
