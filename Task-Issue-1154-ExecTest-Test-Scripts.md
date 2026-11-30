# Task #1154 — ExecTest test scripts (CTS) section restored

Legacy `execSetResults.php` shows a read-only table of source scripts linked
to the test case version when the project has a code tracker
(`$gui->scripts[$tcversion_id]` → `showScriptsTable.inc.tpl`, `can_delete=false`).
The modern Execute Tests screen had no equivalent and its BFF returned no CTS
data. Before the fix, even with a tracker and a linked script, the form showed
only attachments and steps:

![ExecTest form before the fix — no scripts block](issue-1154-before.png)

## Implementation

- `api/execute/index.php`: new `execTestCodeTracker()` (same project gate and
  tracker resolution as `api/testcases/index.php::tcViewCodeTracker()`) and
  `execTestScripts()` (same `testcase_script_links` query, composite script id
  and `buildViewCodeURL()` as `tcViewScripts()`). `tcDetails` now returns
  `codeTrackerEnabled` and `scripts`.
- `gui/templates/execute/execTest.html`: `renderScriptsHtml()` draws the table
  between attachments and steps. It is read-only — view link only, no
  link/edit/delete controls, all values escaped.
- Labels reuse the existing `tcview.cts*` keys so all ten locale bundles
  already carry the translations.

After the fix, the same probe case shows the scripts table:

![ExecTest form after the fix — relevant test scripts](issue-1154-after.png)

The labels also localize; in Romanian:

![ExecTest scripts table in Romanian](issue-1154-ro.png)

## Verification

`php -l` OK; BFF 200 with one script row; browser A11y snapshot confirms the
four columns, the link and no delete control; `code_tracker_enabled=0` and a
tracker with no linked row both yield an empty section; i18n gate 9/9; suite
`Task — Issue #1154` PASS; 0 Error/Warning rows in `events`.

Refs #1154, #1039.
