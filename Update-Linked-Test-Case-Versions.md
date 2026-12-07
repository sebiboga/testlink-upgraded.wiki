# Update Linked Test Case Versions (planUpdateTC) — Wiki

The modernized **Update Linked Test Case Versions** screen replaces the legacy
`lib/plan/planUpdateTC.php`. It re-links the test case versions attached to a
test plan to newer (or any user-chosen) active versions, remapping
executions and custom-field execution values exactly like TestLink 1.9.20
(`doUpdate()` / `doBulkUpdateToLatest()` → `testplan::get_linked_and_newest_tcversions()`).

**Path:** Test Plan > Update Linked Test Case Versions (requires an active test plan)
**URL:** `gui/templates/plans/planUpdateTC.html?tproject_id=<id>&tplan_id=<id>`
**BFF API:** `api/plans/index.php` (REST: GET `/update-linked`;
POST `/update-linked/selected`, `/update-linked/latest`)
**Prerequisite:** menu visibility needs `testplan_update_linked_testcase_versions`;
every mutation requires `testplan_planning` (same as legacy `rightsAnd` check).

![Screen](images/planUpdateTC_main.png)

---
## Table of Contents
1. [Screen Layout](#1-screen-layout)
2. [Row States & Legacy Parity](#2-row-states--legacy-parity)
3. [Three-Table Remap](#2-three-table-remap)
4. [Rights Model](#3-rights-model)
5. [REST API Reference](#4-rest-api-reference)
6. [i18n Keys](#5-i18n-keys)
7. [Testing](#6-testing)

---
## 1. Screen Layout
* Teal Dashio header: title, subtitle, locale switcher.
* Toolbar: test project name, test plan picker, linked-count chip, reload,
  **Update ALL to latest version**, locale switcher.
* Left panel — suite list with updatable counts as badges; clicking a suite
  switches the table.
* Right panel — per-suite table with columns:
  * *tick* checkbox + *Target Version* dropdown (`--` default; every active
    sibling version offered, newest tagged).
  * Test Case (external id + name) with links to **Test Specification**
    (`tcView.html`), **Execution History** (`execHistory.html`) and, when the
    linked version is not the newest active one, **Compare linked vs newest
    version** (`tcCompare.html?tproject_id=&testcase_id=&version_left=<linked>&version_right=<newest>`,
    opens in a new tab with the diff preselected — legacy `planUpdateTC.tpl`
    magnifier parity, issue #1167).
  * Linked Version, Newest Active Version, Status badge (*Latest / Updatable /
    linked version inactive*), Executed counter.
* Footer: selected count + hint line.
* Confirm modals for both bulk actions list each old → new pair before applying.

## 2. Row States & Legacy Parity
* Rows flagged *Latest* still expose checkbox + target select whenever another
  active sibling exists — legacy `tideUpForGUI()` allowed re-linking an
  up-to-date case to any other active version (downgrades included). Only rows
  whose linked version is inactive or has no active siblings are read-only.
* The green "already newest" banner shows when nothing is updatable.
* **Since #624** a row counts as *Latest* only under the exact legacy rule of
  `testplan::get_linked_and_newest_tcversions()`: among ACTIVE siblings take
  those with node id > linked id, newest = max-id candidate, and require its
  VERSION number > linked version number (node-id order ≠ version order after
  imports). The *Linked version inactive* badge outranks the green Latest badge.

## 3. Three-Table Remap
Both mutations re-link using the LIVE link row read from the database and remap,
in one transaction-style sequence, exactly like legacy `doUpdate()`:
1. `testplan_tcversions` — link moved to target tcversion id;
2. `executions` — execution history follows the new version;
3. `cfield_execution_values` — custom field values follow too.
The plan↔project binding is validated server-side on every request (400 when
the supplied `tproject_id` does not match the plan's parent), preventing
cross-project manipulation.

![Confirm modal](images/planUpdateTC_confirm_modal.png)

**#1167 compare affordance (updatable row shows compare icon; opens tcCompare preselected):**
![Compare link](images/issue-1167-planUpdateTC-compare-link.png)

## 4. Rights Model
| Right | Effect |
|---|---|
| `testplan_update_linked_testcase_versions` | ASIDE menu entry visible |
| `testplan_planning` | required by all three BFF routes (403 otherwise) |

No-rights users get a persistent localized error state in the screen and a 403
JSON from the API.

## 5. REST API Reference
| Method & route | Purpose |
|---|---|
| GET `/api/plans/index.php/update-linked?tproject_id=&tplan_id=` | Context payload: project/plan info, suites with updatable counts, per-item linked/newest/target versions + executed qty + state (`ok` / `empty` / `pick`). **Since #624:** `tplan_id=0` with a valid `tproject_id` no longer 400s — it returns the picker payload (`tplans`, `tplan:null`, empty `suites`/`items`) so the screen boots into plan-selection mode |
| POST `/update-linked/selected` `{updates:{tcId:tcversionId}}` | Re-links each listed case to the chosen active version (3-table remap); returns updated count |
| POST `/update-linked/latest` | Bulk move of every non-latest link to its newest active version (legacy `get_linked_and_newest_tcversions()`) |

Errors are JSON with `error_code`: `NO_TPLAN`, `NO_TPROJECT`,
`NO_RIGHTS` (403), plus per-pair validation failures.

## 6. i18n Keys
All UI strings use the client-side `TLi18n` module with `uptc.*` keys present
in **all ten** locale bundles (en, ro, de, es, fr, it, ja, pt, ru, zh),
including `uptc.noPermission`, `uptc.description`, `uptc.feedbackUpdated`
(`{n}` placeholder). Since #624 `apiFail()` maps server `error_code`s to
localized toasts: `NO_TPLAN→uptc.errNoTplan`,
`NO_TPROJECT/BAD_TPLAN→uptc.errNoTproject`, `NO_SELECTION→uptc.noSelection`;
unknown codes fall back to the raw server message.

## 6a. Issue #624 Fix — is_latest semantics & boot dead-end

**Root cause chain**
1. `updTcItems()` derived `is_latest` from node-id ordering only
   (`max(active sibling id) <= linked id`) — legacy requires the additional
   version-number condition (`testplan.class.php:1150,1158`). A link on
   version 5 whose v3 sibling had a higher node id was offered a "downgrade as
   update"; bulk preview disagreed with the bulk action.
2. Badge priority rendered green *Latest* before checking `linked_active`,
   masking inactive-linked rows.
3. GET with `tplan_id=0` hard-failed 400 `NO_TPLAN`, leaving an empty picker
   (dead end) plus a raw English toast (`apiFail()` had no error_code map).
4. Minor: footer printed bare `"0 "`; `getDBTables()` called inside the
   per-item loop of POST `/latest`.

**Fix approach** — replicate the legacy candidate rule in `updTcItems()`
(active sibling with id>linked AND version>linked ⇒ updatable; newest = max-id
such candidate), keep all active non-linked siblings as manual targets
(`tideUpForGUI()` parity); add context-only GET mode returning `state:'pick'`
with the plan list; reorder badge checks (inactive first); map error_codes to
TLi18n keys added to all 10 bundles; localize the 0-row footer; hoist
`getDBTables()`.

Before / after evidence:
![before - downgrade offered on v5](images/issue-624-before-badges.png)
![after - correct states](images/issue-624-after-badges-fixed.png)
![before - dead end boot](images/issue-624-before-deadend.png)
![after - pick mode](images/issue-624-after-deadend-fixed.png)

## 7. Testing
Full suite (15 cases) in `tmp/TLU_Test_Cases.md` — Suite 619, 15/15 PASS:
rendering, suite switching, update-selected with non-newest target, executions
remap proof, bulk-to-latest, no-selection guard, cancel path, empty plan,
permission paths (BFF/screen/menu) and cross-project IDOR guard.
Regression Suite 624 (11 cases R1–R11, all PASS) covers the #624 fixes:
id-order vs version-order edge (v5-linked row stays Latest), inactive-badge
priority, preview==bulk-action agreement, pick-mode boot, localized error
toasts and footer.

![Empty plan](images/planUpdateTC_empty_plan.png)

## 8. Keyword / navigator filter (Issue #1168)

The 1.9.20 navigator filter (`filter_keywords` + `filter_keywords_filter_type`,
read from the plan-mode session by `lib/plan/planUpdateTC.php:162-178` and passed
through `getFilteredSpecView()`) is ported to the modern screen and enforced in
the BFF. The linked set is now narrowed to the test cases carrying the selected
keywords instead of always listing every linked case.

* **UI** — a `Filters` toolbar button opens the Dashio filter panel
  (keyword multi-select + `Any (OR)` / `All (AND)`, Apply / Reset, live hint).
  The selection is preserved in the URL, so `planUpdateTC.html?...&filter_keywords[]=1&filter_keywords_filter_type=Or`
  is a shareable deep link. The panel is hidden when the project has no keywords.
* **BFF** — `GET /update-linked` accepts `filter_keywords[]` (array or legacy
  comma list), `filter_keywords_filter_type` (`Or`/`And`), plus an explicit
  `testcases` / `testcases_to_show` / session `testcases_to_show` set (same
  contract as #1142). Matching is project-scoped against `testcase_keywords`.
  New response fields: `filter_active`, `filtered_count`,
  `filters.keywords`, `filters.selected_keywords`,
  `filters.keywords_filter_type`; `state` gains `nomatch` when the filter
  matches no linked case (distinct from an empty plan).
* **i18n** — `uptc.filterNoMatch` added to all 10 bundles (the panel labels
  reuse the existing `paddtc.filter*` keys).

Filtered result and the no-match state:

![keyword filter active](images/issue-1168-planupdatetc-keyword-filter.png)
![keyword filter matches nothing](images/issue-1168-planupdatetc-filter-nomatch.png)

Verified suite "Task — Issue #1168" in `tmp/TLU_Test_Cases.md` (8/8 PASS):
unfiltered 4 rows, single-keyword OR 3 rows, two-keyword AND 1 row, reset,
no-match state, explicit `testcases` set, and the unfiltered/update regression.

## Navigator deep links (Issue #1169)
The legacy tree opened this screen at three levels (`gui/javascript/testlink_library.js`
`ST()`/`STS()`, `lib/plan/planUpdateTC.php:63-95`). The modern screen now honors
the same contract:

* `level=testcase&id=<tc>&version_id=<tcv>` → single-TC spec view (BFF
  `testcases` restriction), its suite pre-selected, the row highlighted and
  scrolled, with a focused-case / version notice.
* `level=testsuite&id=<suite>` → that suite pre-selected and its rows shown.
* `level=testplan&id=<plan>` → whole-plan bulk view (the default platform).
* `testproject_id` / `testplan_id` aliases are accepted, so the navigator action
  card opens the intended plan.

An unlinked or unknown `level=testcase` id shows the localized
`uptc.deepLinkNotLinked` state. The Plan Navigator
(`gui/templates/plans/planNav.html`) now appends `level=testsuite&id=<selected
suite>` to the **Update Linked TC Versions** action card, so a suite selected in
the tree is carried into the tool. No BFF change was required —
`updTcRequestedTcSet()` already accepted a `testcases` restriction. Five
`uptc.deepLink*` keys were added to all 10 locale bundles.

Single-TC deep link and suite deep link:

![test case deep link](images/issue-1169-planupdatetc-testcase-deeplink.png)
![suite deep link](images/issue-1169-planupdatetc-suite-deeplink.png)

Verified suite "Task — Issue #1169" in `tmp/TLU_Test_Cases.md` (8/8 PASS).

## Help / instructions (Issue #1170)
Legacy `lib/plan/planUpdateTC.php:89` redirects a plain entry (no `level`
parameter) to `staticPage.html?key=planUpdateTC`, the **Purpose / Get Started**
guide from `locale/en_GB/texts.php:402-416` titled *"Update Test Cases in the
Test Plan"*. The modern screen now exposes the same guide without leaving the
grid: a **Help** button (`#btnHelp`, `fa-circle-question`) in the toolbar opens
a Bootstrap-3 modal whose title/body are fetched from the existing
`api/staticpage/index.php?action=show&key=planUpdateTC&locale=<current>`. The
modal never navigates, so unsaved version selections survive, and the footer
offers **Open full page** → `documentation/staticPage.html?key=planUpdateTC`.
Three keys (`uptc.help`, `uptc.helpOpenFull`, `uptc.helpTooltip`) were added to
all 10 locale bundles; no BFF change was needed (#1501 already ships the key).

Help modal in English and German:

![planUpdateTC help modal EN](images/issue-1170-planupdatetc-help-en.png)
![planUpdateTC help modal DE](images/issue-1170-planupdatetc-help-de.png)

Verified suite "Task — Issue #1170" in `tmp/TLU_Test_Cases.md` (7/7 PASS).
