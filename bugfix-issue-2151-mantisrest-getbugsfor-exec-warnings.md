# Bugfix Issue #2151 — `get_bugs_for_exec()` E_WARNINGs on the type-24 `mantisrestInterface` double

Class of defect: the #1560 session-backed issue-tracker **test double** stopped
honouring the legacy `buildViewBugLink()` contract and lost its `uriview`
configuration, so every consumer of `get_bugs_for_exec()` / `buildViewBugURL()`
logged PHP warnings in the Event Viewer even though the request returned HTTP 200.

## Symptom

`GET api/execute/index.php?action=history&tplan_id=2&tcase_id=4&tcversion_id=5&build_id=1&platform_id=0&enrich=1`
on a project whose tracker is the type-24 `mantisrestInterface` double returned
HTTP 200 but wrote three `log_level=2` rows to `events`:

```
E_WARNING Attempt to read property "link" on string         - lib/functions/exec.inc.php:453
E_WARNING Attempt to read property "isResolved" on string   - lib/functions/exec.inc.php:455
E_WARNING Undefined property: stdClass::$uriview            - lib/issuetrackerintegration/issueTrackerInterface.class.php:487
```

The default `action=history` path without an issue-tracker (raw `execution_bugs`
branch) was unaffected.

## Root cause chain

1. `api/execute/index.php:163-171` builds the tracker interface whenever the
   project has `issue_tracker_enabled` (the fixture sets it to 1); `enrich=1`
   only controls the *async* ITS path at `api/execute/index.php:1091`. The history
   branch at `api/execute/index.php:248` therefore calls
   `get_bugs_for_exec($db, $its, $execId)`.
2. `get_bugs_for_exec()` (`lib/functions/exec.inc.php:452`) follows the legacy
   contract: `buildViewBugLink()` returns an **object**, then it reads
   `$dummy->link` (:453) and `$dummy->isResolved` (:455).
3. `mantisrestInterface::buildViewBugLink()` (pre-fix
   `lib/issuetrackerintegration/mantisrestInterface.class.php:105-108`) returned a
   **bare URL string**. That shortcut was introduced in `f8fd38e4b` when the real
   Mantis REST adapter was rewritten as a self-contained double; every other
   adapter inherits/returns the `{link,isResolved,op}` object from
   `issueTrackerInterface::buildViewBugLink()` (`:346-458`). Reading object
   properties on a string is warnings 1 and 2.
4. Warning 3: `api/execute/index.php:253` calls `$its->buildViewBugURL($bugId)`.
   The double did not override it, so the inherited
   `issueTrackerInterface::buildViewBugURL()` (`:485-488`) read
   `$this->cfg->uriview`. The fixture cfg is only
   `<configuration><userinteraction>1</userinteraction></configuration>`
   (`tmp/fixtures_1560.php:71`), so the property is undefined. The pre-#1560 real
   adapter defined `uriview` in `completeCfg()`; the double dropped it.

## Blast radius

- `get_bugs_for_exec()` / `getBugsForExecutions()` consumers with this double:
  `api/execute/index.php:248`, `api/reports/index.php:4106`,
  `api/bugdelete/index.php:133`, `lib/functions/print.inc.php:2132`,
  `exec.inc.php:646`.
- `buildViewBugURL()` consumers with this double: `api/execute/index.php:253`,
  `api/reports/index.php:194` (`bugViewUrl()`), `api/bugdelete/index.php:138`,
  `api/execsetresults/index.php:987,1473`.
- Real trackers and the no-tracker raw path were never affected. Test-double only
  (fixtures), so the issue is minor.

## Fix and why this method

Fix the **double** so it obeys the same contract as every other adapter, instead
of weakening the shared legacy helper:

```php
public function buildViewBugURL($issueID)
{
    return 'https://issuetracker.example.org/view.php?id=' . intval($issueID);
}

public function buildViewBugLink($issueID, $opt = null)
{
    $url = $this->buildViewBugURL($issueID);
    $ret = new stdClass();
    $ret->link = "<a href='" . $url . "' target='_blank'>" . intval($issueID) . "</a>";
    $ret->isResolved = false;
    $ret->op = true;

    $opt = (array)$opt;
    if (!empty($opt['raw']) && is_array($opt['raw'])) {
        $attrValues = array(
            'summary' => $this->getIssueSummary($issueID),
            'statusVerbose' => $this->getIssueStatusVerbose($issueID),
            'statusCode' => $this->getIssueStatusCode($issueID),
        );
        foreach ($opt['raw'] as $attr) {
            if (is_string($attr) && array_key_exists($attr, $attrValues)) {
                $ret->$attr = $attrValues[$attr];
            }
        }
    }
    return $ret;
}
```

- **Object contract**: `get_bugs_for_exec()` gets `link` / `isResolved`, so the
  E_WARNINGs disappear and `link_to_bts` is the legacy HTML fragment again.
- **Bare URL**: `buildViewBugURL()` is now overridden, so `bug_url` /
  `bugViewUrl()` no longer read the undefined `cfg->uriview`.
- **`raw` attributes**: reports' `results_bugs` requests
  `statusVerbose/summary/...`; the double supplies the ones it can derive and
  simply omits the rest (no warnings because `property_exists()` is respected).
- **Rejected alternative A** — make `get_bugs_for_exec()` accept strings: it is
  shared legacy code used by every tracker; changing it to tolerate one broken
  double risks the whole bug-link surface.
- **Rejected alternative B** — add `<uriview>` to the fixture: fixes the warning
  only for this one fixture and leaves the string-vs-object contract broken.

`api/reports/index.php:182` had a comment asserting the stub returns a bare URL;
it was reworded to describe the generic fallback (behaviour unchanged).

## Verification

- Pre-fix: 3 E_WARNING rows reproduced (events IDs 4–6) on the reported GET.
- Post-fix: same GET → HTTP 200, **0 new events**, and
  `bugs[0] = {id:"156001001", link_to_bts:"<a href='…view.php?id=156001001' …>156001001</a>", bug_url:"https://issuetracker.example.org/view.php?id=156001001"}`.
- Regression: `api/reports/index.php?action=results_bugs&tproject_id=1&tplan_id=2&type=1`
  → HTTP 200, `total_bugs=1`, correct `link`/`url`, 0 new events.
- Default `action=history` (no tracker interface) unchanged, 0 new events.
- `php -l` clean on both touched files; suite gate `TLU_REQUIRE_SUITE="Issue #2151"`
  → 34 PASS / 0 FAIL.

## Files changed

- `lib/issuetrackerintegration/mantisrestInterface.class.php` — `buildViewBugURL()`
  override + `buildViewBugLink()` returns the legacy object.
- `api/reports/index.php` — stale comment only.
- `tmp/TLU_Test_Cases.md` — suite `Regression — Issue #2151`.
- `CHANGELOG` — 2.0.1 KEY BUGFIX entry.
