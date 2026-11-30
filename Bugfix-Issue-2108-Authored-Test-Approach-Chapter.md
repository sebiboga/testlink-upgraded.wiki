# Bugfix — Issue #2108: authored Test Approach chapter text

## Symptom

Chapter 4 (*Test Approach*) of the Test Strategy was a read-only page.
`gui/templates/strategy/approach.html` had no textarea and no Save action, so teams
could not record the project-specific test approach, techniques and priorities.
Measured before the fix: `grep -c '<textarea>' gui/templates/strategy/approach.html` = 0,
live DOM showed no authoring controls, and an authenticated BFF init call for
`chapter=approach` returned HTTP 400 `{"status":"error","code":"bad_chapter","message":"Unknown strategy chapter"}`.

## Root cause

The page was still a static translated page. Unlike authored chapters already wired
to `api/strategychapter/index.php` (intro, objectives, scope, NFR chapters), it was
never connected to the chapter-text BFF: `schapterCodes()` in
`api/strategychapter/index.php` had no `approach` entry, so init/save rejected it.
`gui/templates/results/strategyReport.html` `chapterTitle()` also lacked
`approach`, so a stored row would fall back to the raw code as its heading. The
storage table (`testproject_strategy_chapters`) and `api/strategyreport/index.php`
aggregation are generic over `chapter_code` — no schema change was needed. This is
an unfinished rollout of the #2101 authored-chapter mechanism.

## Approach (why this fix)

The fix extends the existing per-project chapter infrastructure rather than
introducing a parallel storage path. Adding `approach` to the BFF allowlist is
additive: every other chapter keeps the same rights checks, CSRF guard, lazy
schema, 20k cap, atomic upsert and `STRATEGY_CHAPTER_SAVE` AUDIT event. The chapter
page mirrors the verified intro/scope Dashio editor, and the report map gains one
key so HTML, Markdown and PDF/print exports show the localized `ts.chapterApproach`
title. Alternatives rejected: localStorage text (not project-scoped, no rights,
absent from report/PDF) and a new BFF/table (duplicates working infrastructure).

## Files changed

- `api/strategychapter/index.php`: added `approach` to `schapterCodes()` and
  updated route docblock/examples so init/list/save use the same per-project
  persistence and rights checks as other authored chapters.
- `gui/templates/strategy/approach.html`: added Dashio editor card with textarea
  `#approachText` (maxlength 20000), author/timestamp metadata, Save button,
  localized status messages, project-context footer and standard 401/403/400 error
  handling. Read-only roles get disabled textarea/Save; existing static
  Strategy/Techniques cards are unchanged.
- `gui/templates/results/strategyReport.html`: added
  `approach: 'ts.chapterApproach'` to `chapterTitle()` so report panel 11,
  Markdown and PDF/print path use the localized chapter title.
- `gui/templates/i18n/*.json`: added `ts.approachNotesTitle`,
  `ts.approachNotesHint`, `ts.approachNotesLabel`, `ts.approachNotesSave` to all
  10 bundles; reused existing shared `ts.rel*` status/meta keys.
- `CHANGELOG`: 2.0.1 KEY BUGFIX line for #2108.
- `tmp/TLU_Test_Cases.md`: regression suite with measured results.

## Screenshots

![Test Approach chapter with project-specific notes editor](issue-2108-approach-editor.png)

![Test Strategy report panel 11 showing Test Approach note](issue-2108-strategy-report-approach.png)

## Verification

- `php -l api/strategychapter/index.php`: no syntax errors.
- Extracted approach page JS: `node --check` clean.
- `python3 -m json.tool` passed for all 10 locale bundles;
  `bash ai/verify_i18n_coverage.sh`: 9 bundles passed, 0 failed.
- Admin API/UI (project 1 `Sample Project`/`SP`): init chapter=approach 200 ok,
  `can_modify true`; save UTF-8/multiline text 200 with update_ts; reload returned
  persisted text/author/admin; browser save produced POST 200 + GET init 200,
  meta updated to `2026-11-30 16:08:10 by admin`, console clean.
- Report: `/api/strategyreport/index.php?action=init&tproject_id=1` included approach
  chapter row; report panel 11 rendered `Test Approach · Last author: admin ·
  Updated: 2026-11-30 16:08:10` with saved text.
- Negative/rights: unauth GET/POST 401 `session_expired`; bad project 404
  `tproject_not_found`; bogus chapter 400 `bad_chapter`; read-only user `ro2108`
  (role 3) POST save 403 `no_right`, DB unchanged.
- Event Viewer: recent events AUDIT/login/STRATEGY_CHAPTER_SAVE only, no new
  Error/Warning.
- Suite gate: `TLU_REQUIRE_SUITE="Issue #2108" bash ai/verify_test_suites.sh`
  → 34 PASS / 0 FAIL / 0 SKIP.

## Result

PASS — Fixes #2108. Refs #2101.
