# Set Results — Modernized

Modernization of the legacy **Set Results** execution popup
(`lib/execute/execSetResults.php`, `level=testcase` path,
`gui/templates/dashio/execute/execSetResults.tpl`) — tracked in
[#817](https://github.com/sebiboga/testlink-upgraded/issues/817).

The legacy Smarty screen is replaced by a standalone Dashio page
(`gui/templates/execute/execSetResults.html`) backed by a plain-PHP REST BFF
API (`api/execsetresults/index.php`). The 5 report screens that still opened
the legacy `execSetResults.php` popup (Results matrix, Test cases with CF,
Assigned TC overview, TC assignments and the shared
`gui/javascript/testlink_library.js` `openExecutionWindow()`) now open the
modern screen.

**Path:** reached from report screens — row **execute** icon opens the popup.
**URL:** `gui/templates/execute/execSetResults.html?tplan_id=..&tcase_id=..&tcversion_id=..[&setting_build=..][&setting_platform=..]`
**BFF API:** `GET ?action=init` + `POST ?action=save` on `/api/execsetresults/`
**Rights:** `testplan_execute` (write) or `exec_ro_access` (read-only — Save
disabled; server returns 403 on write).

![Set Results normal state](ExecSetResults-normal.png)

## Behavior

The BFF reproduces the `level=testcase` path of `lib/execute/execSetResults.php`:

- **`GET ?action=init`** resolves the test plan (access-checked) and the test
  case version (must belong to the case AND be linked to the plan). Returns the
  test case context, version summary/preconditions, steps, executable builds
  (active+open; newest is default), platforms (empty → selector hidden),
  status vocabulary (f/b/p/n/x/u — the virtual filter status `All` is
  excluded), grants, and the **prior execution** of this version on this
  build+platform (including recorded step-level results) so the form resumes
  the last run.
- **`POST ?action=save`** writes the execution with `write_execution()`
  (exec.inc.php) with the same payload shape as `api/execute?action=save`:
  status code, notes, optional per-step results (step ids validated to belong
  to the version → forged ids skipped), execution duration, platform id.
  `not_run` results are ignored (legacy parity), non-executable builds and
  unlinked versions are rejected.

### Parameter normalization

Legacy callers used different key names: `tcase_id`↔`id`, `tcversion_id`↔
`version_id`, `build_id`↔`setting_build`, `platform_id`↔`setting_platform`.
The BFF accepts all aliases.

## Screen

- **Header:** "Set Results" + TC external id / name / version.
- **Toolbar:** Test Project / Test Plan context + locale switcher.
- **Plan context:** Build selector (executable builds) + Platform selector
  (hidden when the plan has none).
- **Prior execution box:** last result / tester / timestamp / notes, resuming
  the previous run (status pre-selected, notes + step results repopulated).
- **TC content:** Summary, Preconditions, Steps table with per-step status and
  notes.
- **Result:** colored overall-status buttons, Notes, Execution time (minutes).
- **Actions:** **Save result** (disabled for read-only) and **Cancel**.

![Set Results prior-execution resume](ExecSetResults-prior-execution.png)

## Flow

1. The popup loads and calls `GET ?action=init` with plan/case/version ids,
   pre-selecting the prior execution status when one exists.
2. The tester sets the overall result, optionally per-step results/notes and
   execution duration, then clicks **Save result**.
3. The front-end `POST ?action=save` (JSON); the BFF writes the execution and
   returns `{status:ok, saved:true, execution_id}`, showing a confirmation
   toast.

## Read-only access

A user with only `exec_ro_access` sees the full context (steps, prior
execution) but the **Save result** button is disabled client-side AND the
`save` route returns HTTP 403 `Insufficient rights` server-side.
`testplan_execute` is required to write.
