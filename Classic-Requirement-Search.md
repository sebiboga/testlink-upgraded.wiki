# Classic Requirement Search (reqClassicSearch)

Refs #2185.

## Summary

The 1.9.20 classic requirement search pair — the criteria form `lib/requirements/reqSearchForm.php` and the results renderer `lib/requirements/reqSearch.php` — is replaced by a standalone Dashio screen and a read-only REST BFF. No Smarty is used.

- Screen: `gui/templates/requirements/reqClassicSearch.html?tproject_id=<id>`
- BFF: `api/reqclassicsearch/index.php` (`action=init`, `action=search`)
- Access: ASIDE > Requirements, via `$actions->reqClassicSearch` in `lib/functions/common.php`

## What it does

The screen reimplements the legacy AND-combined criteria form and the same UNION search over requirement versions and revisions. It returns one row per requirement with all matching `vN` / `vNrM` links into `reqView.html`.

Criteria: requirement doc ID, version, title, scope, status, type, expected coverage, relation type, created/modified date bounds, linked test case ID, log message and a project-linked design custom field plus value. Deep links prefill every criterion.

## UI

- Teal Dashio header, toolbar (Find / Refresh / Reset / Close) and localized context panel.
- Form panel with all legacy criteria, status/type/relation/custom-field domains and dynamic relation/coverage/custom-field groups.
- DataTables result grid with sorting, paging and a labeled search box.
- Localized state cards for loading, empty result, 400, 401, 403, 404 and 500; a toast reports result truncation.
- Locale switcher backed by `TLi18n`; EN and RO verified.

## BFF and security

- `GET|HEAD` only: `400 invalid_parameter | 401 not_authenticated | 403 no_right | 404 tproject_not_found | 405 wrong_method | 500 server_error`.
- Session auth + `bffSameOriginGuard()` + `bffEnforceSession()`.
- `mgt_view_req` or `mgt_modify_req` is checked **on the addressed project before it is resolved**, so an unauthorized caller cannot probe project existence.
- Every SQL branch is scoped through `req_specs.testproject_id`; all criteria are escaped via `prepare_string()` / `prepare_int()`.
- `action=init` returns context, localized domains, custom fields, feature flags and echoed deep-link criteria; `action=search` returns grouped matches.

## i18n

54 `rcs.*` keys plus `footers.reqClassicSearch` in all 10 client bundles. `bash ai/verify_i18n_coverage.sh` passes 9/9.

## Verification

- PHP lint clean; all bundles parse with `python3 -m json.tool`; i18n and test-suite gates PASS.
- Browser/API verified: form load, all-criteria search, custom-field filter, version/revision matches, deep links, no-match state, stale-state clearing on new search and Reset, DataTables search/sort, Refresh, Close, RO locale, anonymous 401, role-3 403, invalid 400, unknown project 404 and POST 405.
- Console clean apart from deliberate negative requests; Event Viewer has no Error/Warning rows after test-induced cleanup (AUDIT logins only).
- Suite `Issue #2185` in `tmp/TLU_Test_Cases.md` recorded PASS.

## Screenshots

![Classic Requirement Search — clean criteria form](issue-2185-rcs-form.png)

![Classic Requirement Search — results grid](issue-2185-rcs-results.png)

![Classic Requirement Search — custom-field filtered results](issue-2185-rcs-filtered.png)

![Classic Requirement Search — access denied for a role without mgt_view_req](issue-2185-rcs-denied.png)
