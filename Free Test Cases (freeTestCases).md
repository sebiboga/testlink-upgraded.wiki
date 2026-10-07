# Free Test Cases (freeTestCases)

## Modern screen: freeTestCases.html
The Free Test Cases report lists test cases in a project that are not assigned to any test plan. The modern implementation (Dashio-based) provides a DataTables view with columns for Test Suite, Test Case (with external ID and name), and optionally Priority. Each test case row includes an edit/design link to open the test case in a new window.

Key features:
- Filters by project (`tproject_id`)
- Shows priority column if project has priority enabled
- Provides edit link per row (pencil icon) to open `tcView.html?tcase_id=<id>&tproject_id=<id>` in a new window

Refs: #1263

## ExtTable parity: group-by + toolbar + column filters + DESC sort — Issue #1262

The report grid now reproduces the full legacy `tlExtTable` presentation (legacy refs:
`lib/results/freeTestCases.php:110-118`, `getColumnsDefinition():138-150`,
`lib/functions/exttable.class.php:50-60,525-537,588-591`, `gui/templates/dashio/include/inc_ext_table.tpl`):

- **Collapsible group-by-Test-Suite headers** — `Test Suite: <path> (N Items)` per suite
  (DataTables RowGroup plugin), the grouped Test Suite column hidden from the grid exactly like
  legacy `hideGroupedColumn=true`; click a header to collapse/expand that group.
- **6-button grid toolbar** — Expand/Collapse Groups (toggles all), Show all Columns (reveals the
  grouped column + its filter cell), Reset to Default State (filters, groups, multi-sort, order),
  Refresh (ajax reload), Reset Filters (auto-appears only while a filter is active), MultiSort.
- **Per-column filters** in the table footer — text inputs for Test Suite / Test Case and a
  `ListSimpleMatch` **list select** `All / Low / Medium / High` for Importance (legacy
  `filterOptions=[urgency_low, medium, high]`; labels reuse `search.*Importance`).
- **Legacy default sort** — suite ASC, importance DESC (High first) inside each group; test-case
  DESC when priority management is off (`setSortByColumnName(...)` + `sortDirection='DESC'`).
- **MultiSort** — drag a column header onto the MultiSort bar to add a DESC chip; click the chip to
  toggle direction, X/shift+click to remove, drag chips to reorder, `Clear sorts` restores the
  default (legacy `Ext.ux.ToolbarDroppable` workflow).

No BFF change: `GET /api/reports/index.php?action=free_testcases` already returns `suite_path`,
`importance` and `priority_enabled` — grouping/sorting/filtering is entirely client-side.

i18n: 20 new `ftc.*` keys (toolbar, group header template `ftc.groupHeader`/`groupItem(s)`,
MultiSort strings, filter strings, toasts) translated in ALL 10 locale bundles; importance filter
options reuse `search.lowImportance`/`search.mediumImportance`/`search.highImportance`.

Verification: 16/16 scripted browser checks (fixture `FTC1262`, 2 suites x 2 free cases, mixed
importance), Romanian locale pass with zero raw keys on screen, Event Viewer clean,
`ai/verify_i18n_coverage.sh` 9/9 bundles 0 missing. Out-of-scope gap found while testing and filed
separately: importance badge cells show the raw value instead of the localized label (#1874).

![freeTestCases with grouping, toolbar, column filters and DESC sort (after)](issue-1262-freetestcases-after.png)
![Group collapsed + Importance=high filter active + MultiSort bar open](issue-1262-freetestcases-interaction.png)

Refs: #1262
