# Execute Tests (execNavigator + execSetResults) — Modernized Screen

Modernization of **Execute Tests** (`lib/execute/execNavigator.php` +
`lib/execute/execSetResults.php`) — GitHub issue
[#662](https://github.com/sebiboga/testlink-upgraded/issues/662).

The legacy tree-navigator + execution-form pair is replaced by a standalone
Dashio two-pane page (`gui/templates/execute/execTest.html`) backed by a
plain-PHP REST BFF (`api/execute/index.php`, extended with four new actions).
The ASIDE **Execute → Execute Tests** entry now points to the new HTML screen
when a test plan is selected (switched in `getActions()` /
`initUserEnv()` in `lib/functions/common.php`).

**Path:** Execute → Execute Tests
**URL:** `gui/templates/execute/execTest.html?tproject_id=<id>&tplan_id=<id>`
**BFF API:** `api/execute/index.php` (same file also serves the Execution
History screen via `?action=history`)
**Rights:** `testplan_execute` to record results, `exec_ro_access` for the
read-only variant — enforced server-side on every BFF route.

![Initial state](images/execTest-initial.png)

---
## Table of Contents
1. [What the screen does](#1-what-the-screen-does)
2. [REST API Reference](#2-rest-api-reference)
3. [Legacy parity notes](#3-legacy-parity-notes)
4. [i18n Keys](#4-i18n-keys)
5. [Security](#5-security)
6. [Testing](#6-testing)

## 1. What the screen does

- **Toolbar:** build selector (only active+open builds are executable; closed
  ones are listed with a "(closed)" hint), platform selector (hidden when the
  plan has no platforms), result filter and live text search over external id,
  name and suite path.
- **Left pane:** all test cases linked to the plan (latest linked version per
  case) with suite path, version, last-execution timestamp on the selected
  build/platform and a colored status badge.
- **Right pane:** the execution form — summary, preconditions, importance,
  manual/automated marker, prior execution recap for this build/platform,
  result-status buttons (Not Run / Passed / Failed / Blocked), execution notes
  and step-level results (per-step status select + notes) with the recorded
  partial-step results pre-filled from the prior execution.
- **Save** records one execution row through the legacy
  `exec.inc.php:write_execution()`, so every side effect keeps working:
  requirement-link freezing, relation closing, step partial-execution rows.
- **Read-only mode:** users with only `exec_ro_access` see everything but
  cannot save (inputs disabled; API rejects writes with 403).

![Case details](images/execTest-case-details.png)

![Saved](images/execTest-saved.png)

## 2. REST API Reference

All endpoints are GET unless stated otherwise; session auth required;
`tplan_id` must be one of the user's accessible test plans.

| Action | Params | Returns |
|---|---|---|
| `init` | `tplan_id` | project/plan context, grants, builds (+executable flag, default build = newest active+open), platforms, localized status vocabulary |
| `tcList` | `tplan_id`, `build_id`, `platform_id`, optional `q` | latest linked version per case: external id, name, suite path, importance, execution type, last execution (status/ts/tester) |
| `tcDetails` | `tplan_id`, `tcase_id`, `tcversion_id`, `build_id`, `platform_id` | version block, ordered steps, prior execution incl. prior step results, and `exec_history` (all executions of this tcversion in the plan, DESC, with per-row run-mode/version/build/tester/status + `can_edit_notes`/`can_delete` grants) |
| `save` (POST JSON) | `tplan_id,tcase_id,tcversion_id,version_number,build_id,platform_id,status(code),notes,steps{stepId:{status,notes}}` | `saved:true` + execution id/ts, or `reason:'not_run'`; validates executable build + plan link; delegates to `write_execution()` |
| `deleteExecution` (POST JSON) | `tplan_id`, `execution_id` | `deleted:true`; gates: `testplan_execute` + `exec_delete` (public-plan-aware), execution must belong to the plan, build must be open; delegates to `delete_execution()` and logs an AUDIT event **only on success** |
| `updateNotes` (POST JSON) | `tplan_id`, `execution_id`, `notes` | `updated:true`; gates: `testplan_execute` + `exec_edit_notes`, execution must belong to the plan, build must be open; delegates to `updateExecutionNotes()` |
| `linkBug` (POST JSON) | `tplan_id,execution_id,tcstep_id,bug_id` | validates bug syntax + existence via ITS, writes `execution_bugs` row, returns `{ok:true,id}`; audit-logged |
| `createBug` (POST JSON) | `tplan_id,execution_id,tcstep_id,bug_summary,bug_description` | creates a real issue via `its->addIssue()` (GitHub returns new id), links it to the execution, returns `{ok:true,id}`; audit-logged |

Status codes travel as codes (`n/p/f/b`) exactly as served by `init`
(`statuses[].code`).

## 3. Legacy parity notes

- Only **active+open** builds can receive results (legacy UI offered the same
  set; the BFF additionally rejects violations server-side).
- `Not Run` results are never written as executions (identical to
  `write_execution()` behavior since 1.9.20) — the UI explains this via toast.
- Plans without platforms store `platform_id = 0` on execution rows
  (the client sends `-1`, mapped exactly like legacy `$executedInPlatform`).
- Step results reuse the legacy `execution_tcsteps` storage; steps whose
  status is not_run and whose notes are empty are skipped like legacy.
- The aside entry keeps its `menuGrants` gating (`testplan_execute`,
  `exec_ro_access` fallback label) in `aside.tpl`.

**Deliberate v1 scope cuts** (tracked on #662): step-level attachment upload,
execution custom fields in the form, bulk mode.
Execution-level attachment upload/list + "Copy attachments from latest
execution" are implemented (see
[Bugfix-Issue-792-Execute-Tests-Attachments](Bugfix-Issue-792-Execute-Tests-Attachments.md)).


### Edit test case on execution (Refs #1162)

Parity with legacy `execSetResults.php:1425-1426` + `execTCaseHeader.inc.tpl`
(`openTCaseWindow(...,'editOnExec&tplan_id=...')`).

- `api/execute/index.php` computes `grants.edit_testcase` with
  `hasRight('mgt_modify_tc', tproject_id, tplan_id)` and returns it in both
  `?action=init` and `?action=tcDetails`.
- `gui/templates/execute/execTest.html` renders a pencil icon next to the
  case title only when `grants.edit_testcase` is true; clicking opens
  `tcView.html?tcase_id=&tcversion_id=&tproject_id=&editOnExec=1&tplan_id=...`
  in the named `TestCaseSpec` popup (same target as the legacy window).
- On save the modern `tcEdit.html` posts a `tcedit-saved` message; the exec
  page listens and reloads the currently open case (`openCase`) so
  summary/steps/metadata are not stale, then shows a toast.
- i18n: `exe.showTcaseSpec`, `exe.tcUpdated` in all 10 locale bundles.

### Bug linking / creation

Issue-tracker integration inside the execution form (legacy `bugAdd.php`
`link` / `create` / `doCreate` flows), enabled when the project has an
issue tracker configured and `exec_cfg->features->issue_tracker->enabled`.

- **Link existing bug** — from the case toolbar or a specific step row, open
  the **Link bug to execution** modal, switch to **Link existing bug**, type a
  bug id and submit. BFF `postBugAction('linkBug')` validates syntax +
  existence against the tracker (GitHub), then
  `write_execution_bug($db,$execId,$bugId,$tcstepId)` stores the
  `execution_bugs` row (execution-level or step-level via `tcstep_id`).
- **Create new bug** — switch to **Create new bug**, fill Title (summary,
  required) + optional Description, submit. BFF `postBugAction('createBug')`
  resolves the tracker, requires `addIssue()` support, calls
  `its->addIssue($summary,$description)` to create a real GitHub issue,
  then links it to the execution and audit-logs
  `Bug {id} created and linked to execution {execId}`.
- Static-name calls guarded so CI `fix-bug.yml` never picks up test issues.
- The modal target line shows `Execution <id>` (case) or
  `Execution <id> on step N (<id>)` (step).

![Create new bug modal](images/execTest-create-bug.png)

### Linked Bugs table (test-case details)

The test-case details panel renders a **Linked bugs** DataTables card
(Bug ID / Title / Labels / Status / Step), fed **real-time from the GitHub
API** via the `tcDetails` `linked_bugs` array:

- Bug ID is a clickable GitHub link (`bug_url`), unless the issue is deleted.
- **Deleted / rejected GitHub issues** (API returns HTTP `410`) set
  `unavailable:true` → the row shows a grey **Deleted** status badge, an
  "Unavailable" title and **no dead link** (`#805`/`#806` demonstrate this;
  live issues show real title/labels/status).
- **Labels** render as GitHub-colored badges. `githubrestInterface::getIssue()`
  and `listIssues()` expose `label_colors` (name→hex) alongside `labels`;
  `execTest.html renderLinkedBugsTable()` uses the same map; missing color
  falls back to grey `#6c757d`.
- BFF dedupes by bug id and aggregates the steps each bug is bound to
  (`steps`) plus the number of executions (`exec_count`).
- The same `unavailable` + GitHub label-color handling is mirrored in the
  Dashboard (`mainPage.html` bugs + issues tables, `dash.bugDeleted` /
  `dash.bugUnavailable`).

## 4. i18n Keys

All strings use the `exe.*` prefix, defined in ALL ten client bundles:
`en, de, es, fr, it, ja, pt, ro, ru, zh` (46 keys each after the Linked Bugs
table keys `exe.bugDeleted` / `exe.bugUnavailable`), consumed through
`TLi18n`. Server-side labels (statuses) come from `lang_get('test_status_*')`
like legacy `localize_tc_status()`.


## 5. Security

- Session auth + same-origin guard (`bffSameOriginGuard`) on every request.
- `testplan_resolveContext`: plan must be within the user's accessible plan
  set for the owning project (else 403/404).
- Write route requires `testplan_execute` on (project, plan);
  `exec_ro_access` alone yields HTTP 403.
- All ids cast to int; notes prepared inside legacy `prepare_string()` paths.

## 6. Testing

Suite **63** in `tmp/TLU_Test_Cases.md`: 14/14 PASS — covers init/list/detail
contracts, full UI save flow, filters/search, not-run guard, closed-build
guard, read-only path (banner + disabled UI + 403), locale switch and Event
Viewer cleanliness after fixes.

Fixes landed during testing:
- options blob read instead of vestigial `option_platforms` column
  (E_WARNING in Event Viewer);
- `locale/en_GB/custom_strings.txt` adding `file_upload_step_exec_ok/ko`
  (surfaces #621's missing en_GB keys on every step-level save).

### Issue #621 — L18N "not localized" events on step execution save (closed)

`write_execution()` (lib/functions/exec.inc.php:257-258) evaluates
`lang_get('file_upload_step_exec_ok'/'ko')` on every step-level save. When the
active locale lacks the keys, `lang_get()` falls back to en_GB and writes a
`string '...' is not localized for locale '<loc>' - using en_GB` event
(log_level 32) into the Event Viewer.

**Root cause / coverage:** the keys were added to 16 locales' `custom_strings.txt`
and lived in `strings.txt` for pt_BR/pt_PT, but **ro_RO had neither** (no
`custom_strings.txt`, 0 hits in `strings.txt`) — a 19-locale scan confirmed
ro_RO was the only missing bundle.

**Fix (Refs #621):** created `locale/ro_RO/custom_strings.txt` with both keys
(UTF-8 Romanian translation, same `Fixes #621 / #662` header convention as the
16 existing bundles).

**Verification (regression suite 621, 5/5 PASS):**
- ro_RO save pre-fix → 2 L18N events (reproduced, events id 9/10);
- ro_RO save post-fix → 0 new `file_upload_step_exec` events;
- en_GB + pt_BR saves → unchanged (still 0);
- browser UI save on the modernized Execute Tests screen → "Execution saved."
  with no console errors and no L18N events.

Side-discoveries logged as new issues (out of this fix's scope):
- #773 — `Undefined property: stdClass::$requirementsEnabled` E_WARNING on
  every execution save when `testprojects.options` is empty;
- #774 — other ro_RO server-side keys (`manual`, `automated`,
  `the_format_tc_xml_import`) still missing.

![Execute Tests save verified after i18n fix](issue-621-verify-save.png)

### Issue #796 — inline execution-history table restored (closed)

**Symptom:** opening a test case in the modernized Execute Tests screen showed
no inline execution-history table at all. The legacy 1.9.20 screen had, under
the prior-execution note line, a full history table with per-row edit-notes /
delete / print actions and run-mode icons.

**Root cause:** the modernized `execTest.html` simply never rendered that
table — the BFF `tcDetails` response carried no execution-history payload and
there were no BFF actions for edit-notes / delete, so 1.9.20 functionality was
silently dropped during the rewrite.

**Fix approach (restore 1.9.20 parity, following the legacy code paths):**
- **BFF** (`api/execute/index.php`): `tcDetails` now also returns `exec_history`
  — the full execution set for this tcversion+plan (all builds, DESC), each row
  with `build_name`/`build_is_open`, tester login/name, localized status,
  `execution_ts`/`execution_duration`/`run_type`, `tcversion_number`, plus
  `can_edit_notes` + `can_delete` per-row grants (from `exec_edit_notes` /
  `exec_delete` + open build). Two new write routes:
  - `deleteExecution` — mirrors legacy `execSetResults.php` delete flow
    (`exec_delete` right, open build, execution belongs to the plan); calls
    `delete_execution()` (cleans execution_bugs / cfield_execution_values /
    execution_tcsteps / attachments) and writes an AUDIT event **only on
    success**.
  - `updateNotes` — mirrors legacy `editExecution.php` doUpdate
    (`testplan_execute` + `exec_edit_notes`, open build, plan ownership); calls
    `updateExecutionNotes()`.
- **Frontend** (`gui/templates/execute/execTest.html`): new `renderHistoryHtml()`
  renders the EXECUTION HISTORY table (Date/time, Build+lock icon, Executed by,
  Status badge, Run-mode icon, Version, Actions) plus a per-row notes line.
  Row actions: edit-notes → legacy `editExecution.php` popup; print →
  legacy `execPrint.php` popup; delete → confirm dialog → BFF
  `deleteExecution` → refresh form + list.
- **i18n:** added `exe.executionHistory / actions / deleteExecution /
  confirmDeleteExecution / deletedOk / errDelete` and `exechist.closedBuild` to
  all ten client bundles; also repaired pre-existing corrupted English/Romanian
  values for the `exechist.*` keys the table uses.

**Verification (regression suite 796, 7/7 PASS, see tmp/TLU_Test_Cases.md):**
init/list/detail contracts unchanged; history table renders all runtime rows
with per-row action buttons; edit-notes popup preloads the execution notes;
print popup renders the full execution; delete removes the execution + child
rows and logs an AUDIT delete event; rights/state gates confirmed by code
review (`testplan_execute` + fine-grained right, plan ownership, open build);
Event Viewer clean (only AUDIT events, no new Error/Warning).

![Execute Tests execution history restored](issue-796-exec-history-after.png)

### Issue #795 — "Save Steps Work In Progress Execution" (partial save/resume) restored (closed)

**Symptom:** the modernized Execute Tests screen had no way to save partial
step results for later resumption. Legacy 1.9.20 rendered a
"Save Steps Work In Progress Execution" button under the steps table
(`inc_exec_test_spec.tpl` → `TLS_saveStepsForPartialExec`) that wrote
`execution_tcsteps_wip` rows; the rewrite dropped the button, the BFF action
and the WIP read-back, so mid-run progress could be lost.

**Root cause:** three missing pieces during the #662 rewrite, all present in
legacy:
- no button in the form;
- no BFF route (legacy: `execSetResults.php` → `testcase::saveStepsPartialExec()`);
- `tcDetails` did not merge `execution_tcsteps_wip` into `prior_step_results`,
  so saved WIP rows never pre-filled the form on reopen.

**Fix approach (restore 1.9.20 parity):**
- **BFF** (`api/execute/index.php`):
  - new `POST ?action=savePartialSteps` — gates `testplan_execute` (403),
    active+open build (400), valid `tcversion_id` (400); validates every step id
    against the version (`tcsteps`+`nodes_hierarchy` join, forged ids dropped)
    and every status via `results.code_status` (fallback `not_run`); delegates to
    `testcase::saveStepsPartialExec()` with `testplan_id`,
    `platform_id` (normalized `>0 ? id : 0`), `build_id`, `tester_id` = session
    user. Legacy delete-then-insert semantics preserved (a resave replaces the
    tester's WIP rows for that plan/build/platform).
  - `tcDetails` now merges WIP rows over prior executed steps for the current
    (plan, build, platform, tester) context — the resume pre-fill.
- **Frontend** (`gui/templates/execute/execTest.html`): non-read-only forms
  with steps render the `Save Steps Work In Progress Execution` button + a hint;
  `savePartialSteps()` replicates legacy `checkStepsHaveContent` client-side
  ("nothing to save" toast, no request), POSTs the same step payload shape as
  `saveExecution()`, then toasts on success and re-opens the case so resumed
  values show.
- **i18n:** `exe.partialExecInfo / partialExecNothingToSave / partialExecSaved /
  savePartialSteps` added to all ten bundles; button label reuses the legacy
  English string, translations reuse legacy `locale/*/strings.txt` where present.

**Verification (regression suite 64, 11/11 PASS, see tmp/TLU_Test_Cases.md):**
partial save writes only `execution_tcsteps_wip` (no `executions` row); empty
save is blocked client-side (no POST, DB untouched); resume pre-fill in-session
and across full reloads; full "Save execution" after a partial save clears the
WIP rows (legacy exec.inc.php flow) and writes the execution + step rows;
zero-right user → 403; inactive build → 400; forged step id dropped; Event
Viewer clean (only INFO-level AUDIT rows).

![Execute Tests partial-save/resume restored](issue-795-execTest-partial-save-resume.png)

Before: `issue-795-execTest-no-partial-save.png` (no button).

### Issue #793 — "Save & move to next" navigation restored (closed)

**Symptom:** the modernized Execute Tests screen offered only **Save execution**
and **Reset** in the save row. The 1.9.20 toolbar buttons
`btn_save_exec_and_movetonext` ("Save and move to next") and `btn_next`
("Next" — move to the next test case WITHOUT saving) were dropped in the #662
rewrite, and the BFF `init` never surfaced `exec_mode->save_and_move`, so the
configured navigation mode could not be honored.

**Root cause:** three pieces missing during the rewrite, all present in legacy
(`lib/execute/execSetResults.php` `doExecSave()`/`move2next` window at lines
140-345 + 617-632, `gui/templates/tl-classic/execute/inc_exec_controls.tpl` lines
89-97):
- no "Save and move to next" button / BFF save-then-navigate flow;
- no "Next" (navigate, no save) button / BFF `move2next` equivalent;
- no read of `$tlCfg->exec_cfg->exec_mode->save_and_move` (config.inc.php:1119,
  default `'unlimited'`) in the BFF `init` response.

**Fix (restore 1.9.20 parity):**
- **BFF** (`api/execute/index.php`): `init` now returns `save_and_move` from
  `config_get('exec_cfg')->exec_mode->save_and_move` (fallback `'unlimited'`).
- **Frontend** (`gui/templates/execute/execTest.html`): extracted
  `visibleItems()` (the exact `renderList()` filter predicate — navigation always
  matches what the user sees); `saveAndMoveMode()`; `execNextTarget()` — cyclical
  successor in the visible set, `'unlimited'` = whole list, `'limited'` = members
  of the SAME test suite (grouped by displayed `tsuite_path`, the flat-list
  equivalent of legacy `getTestCaseNextSibling` — note the BFF `tsuite_id` field
  actually carries the test-case node id, not the suite id, and is unused by the
  frontend); `moveToNext()` = legacy `move2next` (no save); `saveExecution('next')`
  saves then `loadList()` + `openCase(next)`, successor computed pre-save like
  legacy. Save row: **Save execution · Save and move to next · Next · Reset**,
  all sharing the existing `roMode` disabled guard.
- **i18n:** `exe.saveAndMoveNext` / `exe.moveToNext` / `exe.noNextCase` in all
  ten bundles (legacy `locale/*/strings.txt` translations reused).

**Note — bulk results mode:** the legacy bulk results grid is a testsuite-level
feature (`$args->level == 'testsuite'`); the modern flat-list screen has no
testsuite view, so bulk execution is out of scope here.

**Verification (regression suite 69, 12/12 PASS, see tmp/TLU_Test_Cases.md):**
BFF `init` returns `save_and_move:"unlimited"`; four-button save row; save-and-move
writes the execution and advances to the successor; move-to-next navigates WITHOUT
writing; unlimited cycle wraps; limited mode scoped per suite; search-filtered
navigation honors the visible subset; plain Save unchanged; i18n bundles valid
10/10; Event Viewer clean (no new Error/Warning rows).

![Save & move to next restored](issue-793-save-and-next-after.png)

Before: `issue-793-save-and-next-before.png` (only Save execution + Reset).

## Collapsible Testplan / Build / Platform Notes (Gap #1163, Refs #1163 #1165)

The Execute Tests toolbar now shows a collapsible **Test Plan Notes**, **Build
Notes** and **Platform Notes** panel fed by the BFF `init` response
(`tplan.notes`, `builds[].notes`, `platforms[].notes`). Each section toggles
closed/open on click (mirroring legacy `execSetResults.tpl`
`show_hide('tplan_notes'|'build_notes'|'platform_notes')`). Build and Platform
boxes auto-hide when their note is empty; the whole panel disappears when there
is nothing to display. Notes re-render whenever the selected build or platform
changes. i18n keys `exe.tplanNotes`/`exe.buildNotes`/`exe.platformNotes` added
to all 10 bundles.

**Per-user view memory (parity with legacy `manageCookies()`):** each section
remembers its expanded/collapsed state across reloads under the legacy status
keys `tpn_view_status`, `bn_view_status` and `platform_notes_view_status`
(`localStorage` plus a legacy-style `TL_execSetResults_<key>` cookie). Default
is collapsed, matching the `LAST_USER_CHOICE` fallback `0` in
`config.inc.php:1190-1192`. When `localStorage` is empty the reader falls back
to the legacy cookie, so the classic screen and the modern screen share the
same last choice. Headers expose `aria-expanded` and are keyboard-focusable
(`role="button"`).

![Execute Tests collapsible notes](img/ExecTest-tplan-notes.png)
![Execute Tests notes per-user view memory](img/ExecTest-notes-view-memory.png)

**Verification (suite 1163, 7/7 PASS legacy baseline + 1163.1–1163.6 PASS view
memory):** all three panels render; plan notes toggle collapse/expand; empty
build/platform boxes hide; empty-all hides the panel; notes follow build
selection; independent per-section state survives reload; legacy-cookie
fallback restores state; console clean; Event Viewer clean.

## Linked Requirements section restored (Gap #1151, Refs #1151)

Legacy `gui/templates/dashio/execute/include/exec_test_spec.inc.tpl:171-188`
rendered a **Requirements** table inside the test-case spec area of the Set
Results screen: spec name, `req_doc_id : title [Version N]`, a
`openLinkedReqWindow()` link and the requirement version. The 2.0.1 Execute
Tests detail panel had no such block and `api/execute/index.php?action=tcDetails`
never queried `req_coverage`.

**Implementation:** the BFF now exposes `requirements` and
`requirements_enabled` in `tcDetails`. `execTestRequirements()` joins active
`req_coverage` rows for the version to `requirements`, `req_versions`,
`req_specs` and `nodes_hierarchy`, ordered by `req_doc_id`, and is gated by the
project's `requirementsEnabled` option plus `mgt_view_req` (same contract as
`api/execsetresults/index.php`'s requirements helper). Each row carries `id`,
`req_doc_id`, `title`, `version`, `status` and `req_spec_title`. The detail
panel renders a Dashio `LINKED REQUIREMENTS` card after SUMMARY/PRECONDITIONS
when the project has requirements and at least one active link; each row shows
the spec, the version, the raw status code and a clickable
`req_doc_id : title [Version N]`. Clicking opens the modern
`requirements/reqView.html?id=<id>&tproject_id=<project>` popup (the legacy
`openLinkedReqWindow` helper no longer exists). Four new labels
(`exe.requirements`, `exe.reqClickToOpen`, `exe.reqVersion`, `exe.reqStatus`)
were added to all 10 client bundles using existing translated strings.

![Execute Tests linked requirements section](issue-1151-exectest-linked-requirements.png)

**Verification (suite `Task — Issue #1151`, PASS):** fixture project EXET1151
(id 10), plan 18, build 1, Case A1 (tc 12 / version 13) with two active links
(`EXT-REQ-1` status V, `EXT-REQ-2` status D). BFF answered HTTP 200 with two
rows; the panel rendered both links with `Click to open` tooltips; clicking
`EXT-REQ-1` opened `reqView.html?id=21&tproject_id=10` showing IDENTIFIER
`EXT-REQ-1`, STATUS `Valid`, COVERAGE 100% (1/1). Case A2 (no links) rendered
no block. Sibling `execSetResults.html` regression unchanged. Console had no
feature errors, Event Viewer had only informational rows. `php -l`,
`node --check`, all 10 i18n bundles via `json.tool` and
`ai/verify_i18n_coverage.sh` (9/9 PASS) clean.

## Test-case relations section restored (Gap #1152, Refs #1152)

Legacy `gui/templates/dashio/execute/include/exec_test_spec.inc.tpl:88-94`
included `exec_tc_relations.inc.tpl` in the test-case spec area whenever
`$args_relations` was non-empty. That template rendered `id / type_localized`
plus history, execution and design icons and the related case's
`fullExternalID: name`; the data came from
`testcase::getTCVersionRelations()` (`lib/functions/testcase.class.php:7997-8082`).
The modern `execTest.html` detail panel had no such block and
`api/execute/index.php?action=tcDetails` never queried `testcase_relations`.
Before the fix, a fixture case with an open outgoing and a closed incoming
relation produced a 200 BFF response with 16 keys but no `relations`, and no
relations text in the DOM.

**Implementation:** `execTestRelations()` in `api/execute/index.php` now reads
`testcase_relations` rows where the executed tcversion is the source or
destination (`ORDER BY id ASC`), skips relation types absent from
`testcase_cfg->relations->type_labels`, picks the `source`/`destination` label
from the executed version's perspective, resolves the other version's owning
test case through `nodes_hierarchy`, and returns `id`, `relation_type`,
`type_localized`, `link_status`, `is_source`, related tcase/tcversion ids,
`related_tcase_external_id`, `related_tcase_full_external_id` (project prefix +
glue + external id, as legacy `getPrefix` does) and `related_tcase_name`.
`tcDetails` adds `relations` to its success payload. `renderRelationsHtml()` in
`gui/templates/execute/execTest.html` renders a Dashio card between
preconditions and linked requirements, with one row per relation and the three
legacy actions: `execHistory.html`, `execSetResults.html` (current build and
platform, `caller=exec_feature`) and `tcView.html`. All visible strings reuse
the already-translated `esr.*` keys, so no locale bundle was changed.

![Execute Tests test-case relations card](issue-1152-exectest-relations.png)

**Verification (suite `Task — Issue #1152`, PASS):** fixture REL1152 (project
23 / plan 24 / build 4) with case A (26/27) → B (29/30) open `RELATED`, C
(32/33) → A closed `BLOCKS_DEPENDS`, and an unconfigured type-99 row A → D
(35/36). BFF returned exactly 2 configured relations for A (labels `is related
to` and `depends on`, full ids `REL1-2`/`REL1-3`), 1 for B, 1 for C, and none
for D. Browser snapshots showed the relations card with both rows on A, one
row on B, no card on D; icon URLs were verified with a `window.open` spy.
Code review found and fixed the zero-`tc_external_id` full-id formatting edge
case. `php -l`, inline JS `node --check`, `ai/verify_i18n_coverage.sh` and
`TLU_REQUIRE_SUITE="Issue #1152" bash ai/verify_test_suites.sh` (34 PASS /
0 FAIL) all passed; no new Error/Warning events were logged by the feature.

## Keywords section restored in Execute Tests (Gap #1153, Refs #1153)

Legacy `gui/templates/dashio/execute/include/exec_test_spec.inc.tpl:156-165`
printed a bold `keywords` label followed by the comma-separated names from
`args_keywords` (fed by `exec_show_tc_exec.inc.tpl:508`, `args_keywords=$gui->kw`).
The keywords are test-case-version-scoped through `testcase_keywords` and are
read by `testcase::get_keywords()` / `get_keywords_map()`
(`lib/functions/testcase.class.php:3575`, `:3643`). The modern
`execTest.html` detail panel and `api/execute/index.php?action=tcDetails` had
no keyword path at all: before the fix a 200 tcDetails response had no
`keywords` key and the browser snapshot showed SUMMARY only.

**Implementation:** `api/execute/index.php` now calls
`get_keywords_map($tcaseId, $tcversionId, ['output' => 'kwfull'])` inside the
existing rights-guarded `tcDetails` handler and adds a `keywords` array of
`{id, keyword}` to the success payload; null/empty/error results degrade to
`[]`. `renderForm()` in `gui/templates/execute/execTest.html` renders a Dashio
`desc-block` between PRECONDITIONS and relations when the array is non-empty,
with each name HTML-escaped and joined by `, ` as in the legacy template. The
new `exe.keywords` label was added to all 10 locale bundles.

**Verification (suite `Task — Issue #1153`, PASS):** fixture project 1 / plan 2 /
build 7 with case 4 v1 `smoke, regression`, v2 `smoke, version-two-only`, plus
untagged case 7. BFF payloads were `["smoke","regression"]`,
`["smoke","version-two-only"]` and `[]`; browser snapshots showed the
localized `KEYWORDS` row on both versions (including after the version-switch
confirmation dialog), no row on the untagged case, and nothing lost from the
summary/steps/execution form. `php -l`, extracted inline JS `node --check`,
`python3 -m json.tool` on all 10 bundles, `bash ai/verify_i18n_coverage.sh`
(9/9 PASS, 0 missing) and `TLU_REQUIRE_SUITE="Issue #1153" bash
ai/verify_test_suites.sh` (34 PASS / 0 FAIL) all passed. Browser console had no
feature errors and the Event Viewer held only the informational login AUDIT
row. Code review APPROVE.

![Execute Tests keyword row](issue-1153-exectest-keywords.png)

## Import XML Results launcher restored in Execute Tests (Gap #1156, Refs #1156)

**Legacy behaviour:** `gui/templates/dashio/execute/execSetResults.tpl:266-273` rendered an `import_xml_results` button when `grants->execute` was set; it called `openImportResult()` (`gui/javascript/test_automation.js:8-28`) with test project, plan, build and platform ids and opened the results-import popup. The 2.0.1 `execTest.html` toolbar had only Refresh, Export and Bulk mode — the import launcher was dropped even though the import screen and BFF had already been ported.

**Implementation:** `gui/templates/execute/execTest.html:157` now renders `#btnImportXml` immediately after Export (`fa-file-import`, shared `esr.importXml` label, new `exe.importXmlTitle` tooltip). `openImportXml()` at `:458` opens `/gui/templates/results/resultsImport.html` with `tproject_id`, `tplan_id`, the selected `build_id` and `platform_id` (normalizing a platform-less plan from `-1` to `0`, exactly like `openExport()`). The button is toggled with the existing `#btnBulkMode` gate from `grants.can_execute`, matching the write right enforced by `api/resultsimport/index.php:100-103`. No importer logic was duplicated: the existing multipart BFF action handles XML validation, context overrides, execution/step/bug/custom-field persistence and localized results. The new tooltip key was added to all 10 locale bundles.

**Verification (suite `Task — Issue #1156`, PASS):** seeded project 1 / plan 100 / build 100 with `DEMO-1` v1. Before: DOM had 3 toolbar buttons and 0 import controls. After: 4 buttons, localized label/tooltip, popup URL carried `build_id=100&platform_id=0`. A valid XML upload created `executions` row 1 (`status=p`, `tester_id=1`) and the case list showed `PASSED`; malformed XML returned HTTP 422 JSON `Wrong xml Results file (see documentation)` with no PHP warning. Read-only simulation hid the button and a direct import POST returned 403; original rights were restored. Export, Bulk mode and Refresh still worked; browser console had no errors and the Event Viewer still held only one informational login event. `node --check`, `python3 -m json.tool` ×10, `verify_i18n_coverage.sh` (14475 keys, 9/9 PASS) and `TLU_REQUIRE_SUITE="Issue #1156" verify_test_suites.sh` (34 PASS / 0 FAIL) all passed.

![Execute Tests import button before fix](issue-1156-exectest-before.png)

![Execute Tests import button after fix](issue-1156-exectest-after.png)

## Remote/automation execution restored in Execute Tests (Gap #1157, Refs #1157)

**Legacy behaviour:** `gui/templates/dashio/execute/execSetResults.tpl:275-278` rendered an `execute_cases` button when `$tlCfg->exec_cfg->enable_test_automation` was enabled and the selected version was automated; it called `api/execsetresults/index.php`'s `remote_exec` flow, which invoked `lib/functions/remote_exec.php` `executeTestCase()` over XML-RPC (endpoint from the design-time `RE-XMLRPC_url_*` custom fields) and persisted an AUTO execution before rendering the feedback block in `include/execSetResultsRemoteExec.inc.tpl`. The 2.0.1 Execute Tests screen dropped the button and the BFF action entirely.

**Implementation:** `api/execute/index.php` `GET ?action=init` now exposes `test_automation_enabled`, and a new `POST ?action=remoteExec` mirrors the legacy action: `testplan_execute` right, automation-config gate, active/open build, plan platform and plan-link guards, `tcversions.execution_type=2` automated-only gate, endpoint via `cfield_mgr::getXMLRPCServerParams()`, legacy `executeTestCase()` call, AUTO `executions` INSERT with `tcversion_number`, code/domain result normalization and the legacy `configProblems` / `connectionFailure` / scheduled feedback map. `gui/templates/execute/execTest.html` renders the flag + write-access + automated-version gated **Execute and Save Results** button and refreshes the form/history/list with a localized toast. No new i18n keys needed — the existing `esr.remoteExec*` keys are reused in all 10 bundles.

**Verification (suite `Task — Issue #1157`, PASS):** fixture project 1 / plan 2 / build 1 / platform 1 with automated versions 8 and 11 and manual version 14, `RE-XMLRPC_url_tcase` on version 8 and a mock XML-RPC server on 127.0.0.1:9999. With automation enabled the button appeared only on the automated case and a click wrote an AUTO execution (`status=p`, `execution_type=2`, `tcversion_number=1`) and refreshed history/list; a `passed` domain answer normalized to `p`; the manual case had no button and a direct POST returned 400; automation disabled hid the button and made the POST 403; missing server custom fields produced `configProblems`; an unlinked platform produced 400. `php -l`, extracted inline JS `node --check`, `bash ai/verify_i18n_coverage.sh` (9/9 PASS) and `TLU_REQUIRE_SUITE="Issue #1157" bash ai/verify_test_suites.sh` (34 PASS / 0 FAIL) all passed, and the Event Viewer held 0 new ERROR/WARNING rows.

![Execute Tests remote execution button](screenshots/issue-1157-execTest-remote-exec-button.png)

![Execute Tests remote execution feedback](screenshots/issue-1157-execTest-remote-exec-done.png)

## Legacy execution filter/tree panel in Execute Tests (Gap #1158, Refs #1158)

**Legacy behaviour:** `lib/execute/execNavigator.php` built the left navigator with `tlTestCaseFilterControl($db, 'execution_mode')`, `initGui()`, `build_tree_menu()` and the `execNavigator.tpl` filter form: result status, result method/build, TC external id, test-case name, top-level suite, advanced keyword (Or/And), priority, execution type, assigned user + include-unassigned, bug id and custom fields, plus a collapsible suite tree. The 2.0.1 `gui/templates/execute/execTest.html` rewrite kept only build, platform, a result-status select and free-text search over a flat list; the `api/execnavigator/index.php` BFF already had the legacy filter engine but `execTest` never used it, and the BFF omitted suite/assigned/bug/custom-field option data from `init`.

**Implementation:**
- `api/execnavigator/index.php` `init` now mirrors `filter_assigned_user_include_unassigned` and every legacy `custom_*` input into `$_POST`, returns `filter_toplevel_testsuite`, `filter_assigned_user`, `filter_bugs`, the legacy custom-field HTML/collapsed state, `controls.option_strings`, `context.form_token` and `settings.advanced_filter_mode`.
- `api/_guard.php` allows the navigator's legacy array filters (`filter_result_result`, `filter_keywords`, `filter_assigned_user`, `filter_custom_fields`); previously they returned HTTP 400 `invalid_parameter`.
- `gui/templates/execute/execTest.html` adds the `Filters & tree` toolbar toggle and a Dashio panel with simple + advanced filters, Apply/Reset, Expand all/Collapse all and a recursive status-coloured suite tree. The tree supplies a `tcase_id` whitelist used by `visibleItems()`, so the grid, export, save-and-move and bulk view all follow the same visible set.
- The request always sends `setting_testplan=<tplan>`; without it the legacy filter control treated the plan as changed and set `reset_filters=true`, silently discarding every filter value.
- New i18n keys `exe.navToggle`, `exe.navExpandAll`, `exe.navCollapseAll`, `exe.navName`, `exe.navSuite`, `exe.navAssigned`, `exe.navIncludeUnassigned`, `exe.navBugs`, `exe.navBugsPh`, `exe.navCustomFields`, `exe.navAdvanced` in all ten bundles.

**Verification (suite `Task — Issue #1158`, PASS):** fixture `ENAV1562` (project 1 / plan 2 / open build 1 / platform 1) with one passed and one not-executed case. Before the change the screen had no panel, 0 tree nodes and 0 filter inputs. After: 4 tree nodes, 14 filter controls, no raw i18n keys. Name `Logout` → exactly the Logout case in grid + tree; Reset restored both; result `Passed` → exactly the passed case; assigned admin + include-unassigned held both rows; Collapse all → 0 branches, Expand all → 1; clicking the Logout leaf opened its execution form and selected its grid row. Console clean; `events` only had `log_level=16` AUDIT rows. `php -l`, `bash ai/verify_i18n_coverage.sh` (9/9 PASS) and `TLU_REQUIRE_SUITE="Issue #1158" bash ai/verify_test_suites.sh` all passed.

![Execute Tests filter and tree panel](issue-1158-execTest-filter-tree.png)

![Execute Tests filtered to Logout](issue-1158-execTest-filter-tree-filtered.png)

**Commits:** `c6ef22a0f` (BFF), `7913a2334` (screen + i18n), branch `task/issue-1158`.

## Backward navigation ("move to previous") restored in Execute Tests (Gap #1159, Refs #1159)

**Legacy behaviour:** the 1.9.20 execution controller accepted `move2previous` (`execSetResults.php`: `$args->doMovePrevious = isset($_REQUEST["move2previous"])`, `moveTowards = backward`, `doNavigate = doMoveNext || doMovePrevious`) so a tester could step backwards through the execution set without saving. The modernization ported only the forward direction (`execNextTarget` / `moveToNext` / the `Next` button in `gui/templates/execute/execTest.html`); no predecessor helper or button existed, so the tester had to re-pick from the list to go back.

**Implementation:**
- `gui/templates/execute/execTest.html` adds `execPrevTarget()` (mirror of `execNextTarget()` at `:1138`): predecessor inside the same `visibleItems()` set used by the grid/tree/export; `unlimited` walks the whole visible list with cyclic wrap, `limited` wraps only among members of the same suite path. Added `moveToPrevious()` (`:1194`, navigate WITHOUT saving, legacy `move2previous`) and a read-only-gated `Previous` button (`fa-arrow-left`, `:1703`) next to `Next` in the form save-row.
- No BFF change: `api/execute/index.php` already exposes `save_and_move` (init payload `:765`) and the whole visible list, and navigation is computed client-side exactly like the existing forward direction.
- Two new keys `exe.moveToPrevious` + `exe.noPrevCase` in all 10 locale bundles (en, ro, de, es, fr, it, ja, pt, ru, zh).

**Verification (suite `Task — Issue #1159`, PASS):** fixture `tmp/fixtures_1126.sql` (project 1000 / plan 2000 / suite A / `PATC-1`, `PATC-2`) plus open build 5000. Before the change the execution form had only `Save and move to next` + `Next`. After: a `Previous` button renders; from the first item `PATC-1` it wraps to the last `PATC-2` (unlimited cyclic), from `PATC-2` it opens the direct predecessor `PATC-1`, and `Next` still works forward. Browser console clean; `events` only held the informational login AUDIT row (no new ERROR/WARNING). `python3 -m json.tool` ×10, `bash ai/verify_i18n_coverage.sh` (14651 keys, 9/9 PASS) and `TLU_REQUIRE_SUITE="Issue #1159" bash ai/verify_test_suites.sh` (34 PASS / 0 FAIL) all passed.

![Execute Tests Previous button](issue-1159-execTest-previous.png)


## Create-issue tracker metadata + addLinkToTL options restored in Execute Tests (Task #1160, Refs #1160)

**Legacy behaviour:** the 1.9.20 `bugAdd` create-issue flow rendered the tracker-specific metadata controls from `include/issueTrackerMetadata.inc.tpl` (issue type, issue priority, artifact version, artifact component selects, or the configured defaults when `userinteraction=0`) plus the `addLinkToTL` / `addLinkToTLPrintView` checkboxes (`include/create_issue.inc.tpl`, defaults from `exec_cfg->exec_mode->addLinkToTLChecked`). `addIssue()` (`lib/functions/exec.inc.php:674`) forwarded the selected attributes to the tracker and `generateIssueText()` appended the direct-link block when the checkboxes were ticked. The modern `gui/templates/execute/execTest.html` `#linkBugModal` create pane had only summary + description and posted them to the raw `api/execute/index.php?action=createBug`, which called `$its->addIssue($summary,$description)` with no metadata and no add-link options.

**Implementation:**
- `gui/templates/execute/execTest.html` now loads `api/bugadd/index.php?action=init&user_action=create` when the create pane opens (`loadBugMeta`), caches the response per execution and renders the metadata grid: `#bugIssueType`, `#bugIssuePriority`, `#bugArtifactVersion`, `#bugArtifactComponent` (multi-select) plus `#bugAddLinkToTL` and `#bugAddLinkToTLPrintView`.
- `applyBugMeta` mirrors the proven `bugAdd.html` policy: when `edit_issue_attr` is on it fills the selects from `getIssueTrackerMetaData()` (issueTypes/priorities/versions/components) and shows them; when it is off the tracker uses its configured defaults and the selects stay hidden. The add-link checkboxes always reflect `context.add_link_to_tl_checked` / `add_link_to_tl_print_view_checked`.
- `doCreateBug()` now posts to `api/bugadd/index.php?action=create` with `exec_id`, `tcstep_id`, `bug_summary`, `bug_notes` (the description), the four metadata attributes and both add-link flags, reusing the fully ported legacy `addIssue()` path. The response's `bug_id` is toasted and the execution form refreshes.
- Reuses the existing `buga.*` keys (`buga.issueType`, `buga.issuePriority`, `buga.artifactVersion`, `buga.artifactComponent`, `buga.addLinkToTL`, `buga.addLinkToTLPrintView`) already present in all 10 locale bundles — no new keys, `ai/verify_i18n_coverage.sh` PASS (14754 keys, 9/9).

**Verification (suite `Task — Issue #1160`, PASS):** fixture `php tmp/fixtures_1560.php` (project *BugAdd Demo* / plan *BugAdd Plan* / open build / `BAD1560-1`, tracker type 24 `mantisrestInterface` with `userinteraction=1`). Before the change the create pane exposed only Title/Description. After: opening *Create new bug* filled Issue type (Bug/Task/Improvement), Priority (Low/Normal/High), Version (2.0.1, 1.9.20) and Component (WebUI, API) selects and both add-link checkboxes; selecting Task/High/2.0.1/WebUI + both flags and submitting returned HTTP 200 `{"status":"ok","action":"create","bug_id":"156001001"}` and `execution_bugs` gained `execution 2 -> 156001001`. The bug then appeared in the execution-history BUGS column and the Linked bugs card. `node --check` PASS, i18n gate 9/9 PASS, Event Viewer had only the informational login AUDIT row. A separate test-double gap surfaced during refresh (`tcLinkedBugs` 500, missing `mantisrestInterface::getIssue()`) and was filed as bug #2150 rather than silently fixed here.

![Execute Tests create-issue tracker metadata modal](issue-1160-exectest-create-metadata.png)

**Commits:** `2fa771806` (screen + CHANGELOG + screenshot), branch `task/issue-1160`.

## Copy issues from latest execution restored in Execute Tests (Task #1161, Refs #1161)

The legacy `exec_cfg->copyLatestExecIssues` option (TestLink 1.9.20 `exec_controls.inc.tpl:74-79` / `exec_img_controls.inc.tpl:91-97`) was missing from the modern Execute Tests screen. It is now restored end to end.

**Implementation:**
- `api/execute/index.php` `?action=init` exposes `copy_latest_exec_issues_enabled` and `copy_latest_exec_issues_default`, read defensively from `exec_cfg->copyLatestExecIssues` (`config.inc.php:1197-1208`).
- `?action=save` parses `copy_issues` and **re-checks the config `enabled` flag server-side** (a forged payload cannot enable a config-disabled feature); it captures the system-wide latest execution id for the `tcversion_id` (`testcase::getSystemWideLastestExecutionID()` → `MAX(executions.id)`) **before** `write_execution()` — otherwise the fresh row would become the source — and then re-links the source bug ids via the legacy `copyIssues()` (`lib/functions/exec.inc.php:766`), returning `copy_issues: {requested, status_ok, copied}` and writing an AUDIT event. The copy is best-effort and never fails the execution save.
- `gui/templates/execute/execTest.html` renders the checkbox via `renderCopyIssuesBlock()` right after the Linked Bugs card, only when enabled and pre-checked from `->default`, disabled in read-only mode; `saveExecution()` posts `copy_issues=1` and shows a success toast.
- New keys `exe.copyLatestIssues` and `exe.copyIssuesDone` in all 10 locale bundles.

**Verification (suite `Task — Issue #1161`, PASS):** fixture `php tmp/fixtures_1161.php` (project *CopyIssues1161* / plan / open build / `CI1161-1`, an OLDER run with `CI-OLD-1` and a LATEST run with `CI-LATEST-1`, `CI-LATEST-2`). Before the change the form had no copy-issues control and the BFF ignored `copy_issues`. After: with the option enabled+default the checkbox renders pre-checked; a browser save created a new execution carrying `CI-LATEST-1`/`CI-LATEST-2` and **not** the older `CI-OLD-1`, and the toast appeared. curl matrix: `copy_issues=1` → `{"requested":1,"status_ok":1,"copied":2}`; with the config disabled a forged `copy_issues=1` → `{"requested":0,...}` and no bugs were copied. `php -l` PASS, i18n gate 9/9 PASS, Event Viewer clean.

![Execute Tests copy issues from latest execution](issue-1161-execTest-copy-issues.png)

**Commits:** `16c503511` (BFF + UI + i18n), branch `task/issue-1161`.
