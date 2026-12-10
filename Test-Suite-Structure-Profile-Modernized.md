# Test Suite Structure Profile (suiteStructure)

Modernized screen for issue [#2164](https://github.com/sebiboga/testlink-upgraded/issues/2164) in TestLink 2.0.1.

- Screen: `gui/templates/testcases/suiteStructure.html`
- BFF: `api/suitestructure/index.php`
- Rights: `mgt_view_tc` on the addressed test project (read-only)
- API: `GET|HEAD ?action=init&tproject_id=N`,
  `GET|HEAD ?action=report&tproject_id=N[&band=empty|tiny|small|medium|large|all][&min_cases=0..100000]`
- Test suite: `Issue #2164` in `tmp/TLU_Test_Cases.md`

## Why a new report

TestLink 1.9.20 can render a specification *tree*, but it never answers the
structural question a test architect asks when a project grows: **how is this
specification organised?** How deep is it, which branches spawn many suites,
which branches actually carry the cases, and where is dead structure (empty
suites)? This 2.0.1 report profiles the whole suite tree of a project from
`nodes_hierarchy` alone.

## Screen

- Toolbar: Refresh, Export CSV, size band, min cases, Apply, Close.
- Report-context panel: test project, active band, min cases, largest and
  deepest suite.
- Project verdict banner (`no_data` / `empty` / `attention` / `watch` / `healthy`).
- 10 KPI cards: test suites, test cases, root suites, max depth, empty suites,
  suites with cases, average cases per suite, empty share, largest suite cases
  and the verdict.
- Depth histogram (suites per nesting level).
- Searchable/sortable DataTable, one row per suite: suite, path, depth, child
  suites, direct cases, cases in subtree and size band.
- Guarded CSV export (UTF-8 BOM, `;` separator, localized headers,
  formula-injection guard) and localized 400/401/403/404/405 state cards.

## Semantics

- The unit is a **test suite** of the addressed project (node type 2 under the
  project root).
- **Depth** starts at 1 for a root suite.
- **Direct child suites** and **direct test cases** count only immediate children.
- **Cases in subtree** sums the direct cases of the suite and of every descendant suite.
- **Size band** is derived from the subtree case count: `empty` (0),
  `tiny` (1–5), `small` (6–20), `medium` (21–50), `large` (51+).
- The **KPI cards and verdict always describe the whole project**; the band and
  min-cases filters narrow only the DataTable.
- Verdict: `no_data` (no suites/cases), `empty` (suites but no cases),
  `attention` (more than half the suites empty, or 6+ levels deep),
  `watch` (any empty suite, or 4+ levels deep), else `healthy`.

## Security

- `bffSameOriginGuard()` + `bffEnforceSession()`.
- `mgt_view_tc` is checked on the **addressed** project *before* the project is
  resolved (the #1697 no-oracle ordering); denials are AUDIT-logged.
- Machine codes: `invalid_request` (400), `not_authenticated` (401),
  `no_right` (403), `tproject_not_found` (404), `method_not_allowed` (405).

## Wiring

- `$actions->suiteStructure` in `lib/functions/common.php`
- Test Specification entry in `api/aside/index.php` (`href_suite_structure`)
- `sst.*` (67 keys) + `footers.suiteStructure` in all 10 client bundles
- `$TLS_href_suite_structure` in all 19 server locale `strings.txt`

## Verification

Browser-verified in English and Romanian: default report, `empty` band filter,
`min_cases=7` filter, CSV export, empty project (`no_data`), no-right user
(403 card), anonymous (401), unknown project (404), invalid band/min (400),
`POST` (405) and the ASIDE entry. Console clean; Event Viewer AUDIT only, no
new Error/Warning. Test suite `Issue #2164` — 15/15 PASS; i18n gate 9/9.

## Screenshots

![Test Suite Structure Profile - default report](issue-2164-sst-main.png)

![Test Suite Structure Profile - empty project](issue-2164-sst-nodata.png)
