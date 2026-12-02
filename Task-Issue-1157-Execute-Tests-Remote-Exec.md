# Execute Tests — Remote/Automation Execution (`execute_cases`)

Feature implementation for GitHub issue [#1157](https://github.com/sebiboga/testlink-upgraded/issues/1157).

## Why

Legacy TestLink showed an **Execute and Save Results** button on the execution screen when
`$tlCfg->exec_cfg->enable_test_automation` was on (`execSetResults.tpl:275-278`). It handed the
selected version to a remote automation server over XML-RPC (`lib/functions/remote_exec.php`
`executeTestCase()`), wrote the returned result as an automated execution and rendered the
remote feedback block. The modern **Execute Tests** screen had no equivalent.

![Execute Tests — Execute and Save Results button](screenshots/issue-1157-execTest-remote-exec-button.png)

## What landed

- `api/execute/index.php` `GET ?action=init` exposes `test_automation_enabled`.
- New `POST ?action=remoteExec`: rights/`testplan_execute`, automation flag, active + open
  build, plan platform, plan-link and automated-version (`execution_type=2`) guards; endpoint
  resolved via design-time `RE-XMLRPC_url_*` custom fields; legacy `executeTestCase()` XML-RPC
  call; AUTO `executions` row with `tcversion_number`; code/domain result normalization;
  legacy feedback map (`configProblems`, `connectionFailure`, scheduled/timestamp, status).
- `gui/templates/execute/execTest.html`: the **Execute and Save Results** button is gated on
  flag + write access + automated version, and refreshes form/history/list with a localized
  success/error toast. Reuses the `esr.remoteExec*` i18n keys already present in all bundles.

![Execute Tests — remote execution feedback and refreshed history](screenshots/issue-1157-execTest-remote-exec-done.png)

## Edge cases

- Anonymous 401; no `testplan_execute` 403; automation flag off 403.
- Closed/inactive build, unlinked platform, unlinked version → 400/404.
- Manual version → 400 "not marked as automated"; no button in the UI.
- Missing automation fields → `configProblems`; unreachable server → `connectionFailure`.
- Server answers `passed`/`failed`/`blocked` or `p`/`f`/`b` are both normalized; unknown → Blocked.

## Verification

- `php -l api/execute/index.php`, extracted JS `node --check`, i18n coverage gate 9/9 PASS.
- Browser matrix with fixture + mock XML-RPC server: on/off flag, automated/manual gate,
  mock pass, configProblems, invalid platform/build — all PASS.
- Test suite appended to `tmp/TLU_Test_Cases.md` and executed PASS.
- Event Viewer (`events`): 0 new ERROR/WARNING rows.
