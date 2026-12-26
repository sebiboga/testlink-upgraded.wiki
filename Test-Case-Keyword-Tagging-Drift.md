# Test Case Keyword Tagging Drift (`tcKeywordDrift`) — Refs #2202

Net-new read-only project report answering a question 1.9.20 never exposed: did keyword tags survive redesign? For every test case the BFF reconstructs the keyword tag set of **every** design version (from `testcase_keywords`, joined to project keywords) and compares the latest design against the union of all older versions.

## What it shows

- **6 drift bands** (per case): `lost_all` (every older tag missing on latest), `lost_some` (some older tags missing), `added` (≥2 versions, latest introduced tags not seen before), `stable` (tags unchanged across versions), `single` (only one version exists, so no drift can be measured), `untagged` (no keyword on any version).
- **5 project verdicts** (precedence): `no_data` → `lost` (any case lost tags) → `growing` (only additions) → `watch` (mixed / needs review) → `stable`.
- **20 KPI cards** + verdict banner.
- Filters: test suite (scopes the whole report), drift band, keyword, free-text search. Suite filter narrows scope; band/keyword/search narrow the table rows.
- 15-column DataTable (case, suite, versions, latest tags, older-union tags, lost/new/stable counts, band, latest version, ...).
- Per-case detail modal: per-version tag history (which tags on which version, added/lost markers).
- Guarded UTF-8 CSV export (BOM + `;` separator + formula-injection guard).

## Security / contract

- BFF: `api/tckeyworddrift/index.php` — `GET|HEAD ?action=init|report|detail|csv&tproject_id=P[&suite_id=S][&band=B][&keyword_id=K][&q=TEXT][&tcase_id=C]`.
- Session + `bffSameOriginGuard()` + `bffEnforceSession()`.
- `mgt_view_tc` checked on the **addressed** project **before** resolution (no-oracle #1697). Denials AUDIT-logged.
- Localized 400/401/403/404/405 state cards.

## Wiring / i18n

- Screen: `gui/templates/testcases/tcKeywordDrift.html` (Dashio, teal header, TLi18n locale switcher).
- ASIDE: Test Design entry + `$actions->tcKeywordDrift` in `lib/functions/common.php`.
- i18n: `tkd.*` (111 keys) + `footers.tcKeywordDrift` in all 10 bundles (gate 9/9, 17480 keys) + `$TLS_href_tc_keyword_drift` in 19 server locales.

## Files

| File | Purpose |
|---|---|
| `api/tckeyworddrift/index.php` | Read-only BFF (init/report/detail/csv) |
| `gui/templates/testcases/tcKeywordDrift.html` | Dashio screen + JS |
| `gui/templates/i18n/*.json` | `tkd.*` + footer keys (10 bundles) |
| `api/aside/index.php` | ASIDE Test Design menu entry |
| `lib/functions/common.php` | `$actions->tcKeywordDrift` |
| `locale/*/strings.txt` | `$TLS_href_tc_keyword_drift` (19 locales) |
| `docs/Test-Case-Keyword-Tagging-Drift-Modernized.md` | Docs mirror |
| `tmp/fixtures_2202.php` | Deterministic fixture (local, untracked) |

## Verification

- Browser-verified EN/RO: normal render, band/keyword/suite filters, detail modal, CSV export, no-right (403), unknown project (404). Console clean.
- Event Viewer: AUDIT only, 0 new Error/Warning.
- Suite `Issue #2202` 19/19 PASS in `tmp/TLU_Test_Cases.md`.
- `bash ai/verify_i18n_coverage.sh` 9/9 PASS.

## Screenshots

![Normal](screenshots/2202-keyword-drift-normal.png)
![Filtered](screenshots/2202-keyword-drift-filtered.png)
![Detail modal](screenshots/2202-keyword-drift-detail.png)
![Romanian](screenshots/2202-keyword-drift-ro.png)
![No rights](screenshots/2202-keyword-drift-norights.png)
