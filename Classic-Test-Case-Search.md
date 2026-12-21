# Classic Test Case Search Form (tcSearchForm)

Refs #2189.

## Summary

The 1.9.20 classic test case search form is replaced by a standalone Dashio screen and a read-only REST BFF. No Smarty is used. Submitting the criteria form forwards every field to the already-modernized `searchView.html` results grid.

- Screen: `gui/templates/testcases/tcSearchForm.html?tproject_id=<id>`
- BFF: `api/tcsearchform/index.php` (`action=init`)
- Access: ASIDE > Test Case Management, via `$actions->tcSearchForm` in `lib/functions/common.php`; the `Classic search form` button on `searchView.html` returns here.
- Legacy `lib/testcases/tcSearchForm.php` and `lib/search/searchForm.php` are guarded 302 shims that preserve the requested project id.

## What it does

The screen reimplements the legacy criteria form: test case ID/version, title, created-by, edited-by, summary, preconditions, steps, expected results, four date bounds, importance, status, keyword, custom field + value and requirement document ID. Deep links prefill every criterion. The configured default importance is applied on first load and on Reset, while an explicit `importance=0` is preserved.

## UI

- Teal Dashio header, contextual project panel, locale switcher and grouped criteria form.
- Feature-gated groups for keywords, custom fields and requirement specs.
- Toolbar: Find, Reset and Back to search.
- Localized state cards for 400/401/403/404/405/500 and loading states; state text is resolved client-side from a machine code, not from the English BFF message.
- Locale switcher backed by `TLi18n`; EN and RO verified.

## BFF and security

- `GET|HEAD` only: `400 invalid_tproject | invalid_parameter | unknown_action`, `401 not_authenticated`, `403 no_right`, `404 tproject_not_found`, `405 wrong_method`, `500 db_error | server_error`.
- Session auth + `bffSameOriginGuard()` + `bffEnforceSession()`.
- `mgt_view_tc` is checked **on the addressed project** before context or helper data is returned.
- Every helper query is scoped to the addressed test project; all query values are scalar-checked and length-capped.
- `action=init` returns context, domains, feature flags, the default importance and an echo of accepted deep-link criteria.

## i18n

`tcsf.*` keys plus `search.classicForm` in all 10 client bundles. `bash ai/verify_i18n_coverage.sh` passes 9/9 (16688 keys).

## Verification

- PHP lint clean; all bundles parse; i18n and test-suite gates PASS.
- Browser/API verified: full form load, deep-link prefill and forwarding, all four date fields in `searchView.html`, Reset/default importance, return navigation, RO locale, anonymous 401, role-3 403, invalid 400, unknown project 404, POST 405 and shim redirects.
- Two test-found defects fixed: deep-link criteria were dropped before the BFF call, and the no-right explanation stayed in English in the RO UI.
- Console clean apart from deliberate negative requests; Event Viewer has no Error/Warning rows (AUDIT logins/logouts only).
- Suite `Issue #2189` in `tmp/TLU_Test_Cases.md` recorded PASS (17/17).

## Screenshots

![Classic Test Case Search Form — clean EN form](issue-2189-tcsearchform-en.png)

![Classic Test Case Search Form — Romanian UI](issue-2189-tcsearchform-ro.png)

![Classic Test Case Search Form — unknown project state](issue-2189-tcsearchform-404.png)

![Classic Test Case Search Form — access denied for role without mgt_view_tc](issue-2189-tcsearchform-norights.png)
