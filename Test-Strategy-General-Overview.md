# Test Strategy — General Overview (Modernized)

Refs: issue [#1431](https://github.com/sebiboga/testlink-upgraded/issues/1431) · issue [#1426](https://github.com/sebiboga/testlink-upgraded/issues/1426) · issue [#1425](https://github.com/sebiboga/testlink-upgraded/issues/1425) · issue [#1423](https://github.com/sebiboga/testlink-upgraded/issues/1423)

## What this screen does

The **Test Strategy General Overview** is a Dashio screen that provides a
hub/map of the 18 ISTQB-style chapters that make up a Test Strategy document.
It lives in the ASIDE under "Test Strategy" and is the landing page for the
entire Test Strategy section.

The screen is **BFF-backed** (`api/strategy/index.php`) and all content is
served via `TLi18n` keys — zero hardcoded text.

![Test Strategy General Overview — 19 chapter cards](issue-1426-teststrategy-chapters.png)

## The 19 chapter cards

Each card renders: a teal **number badge** (1–19), an icon, the chapter
**title**, a short **description**, and an **Open chapter** button only where a
dedicated page exists (targets `mainframe` so it works inside the Dashio shell).

| # | Chapter | Dedicated page |
|---|---|---|
| 1 | Introduction & Background | — |
| 2 | Quality Objectives | — |
| 3 | Scope | `gui/templates/strategy/scope.html` |
| 4 | Test Approach | — |
| 5 | Test Levels | — |
| 6 | Test Types | — |
| 7 | Entry & Exit Criteria | `gui/templates/strategy/exitCriteria.html` |
| 8 | Test Environments | — |
| 9 | Roles & Responsibilities | — |
| 10 | Testing Tools & Automation | — |
| 11 | Communication & Status Reporting | — |
| 12 | Test Deliverables | — |
| 13 | Metrics & Measurements | — |
| 14 | Risks & Mitigation | — |
| 15 | Defect Management | — |
| 16 | Change & Configuration Management | — |
| 17 | Training Plan | — |
| 18 | Release Information | — |
| 19 | Severity Configuration | `gui/templates/projects/severityConfig.html` |

## BFF API — api/strategy/index.php

| Route | Auth | Response |
|---|---|---|
| `GET ?action=chapters` | Session required (401 anonymous) | `{ status:'ok', chapters: [...19 entries with num/icon/key/descKey/url], footer:{login,displayName,generated_on,...}, grants }` |
| `GET ?action=info` | Session required | `{ status:'ok', footer:{...}, grants }` |

Error paths: 401 anonymous, 403 non-GET / CSRF guard, 400 `Unknown action`.

## Localization (i18n)

All 79 `ts.*` keys are present in **every** locale bundle (`en`, `ro`, `de`, `es`,
`fr`, `it`, `ja`, `pt`, `ru`, `zh`). Issue #1431 added the keys as English copies
in all 10 bundles; issue #1426 upgraded the 8 non-en/ro bundles with **real
native translations** (including `ts.generatedOn` / `ts.errLoad`), so every
locale now renders the overview without literal keys.

![Test Strategy General Overview — German locale (translated)](issue-1426-teststrategy-chapters-de.png)

## Navigation

Aside menu (shell `index.php`): **Test Strategy → General Overview / Scope /
Exit Criteria / Severity Configuration**.

## Verification

- Regression suites in `tmp/TLU_Test_Cases.md`: Test Suite 1431 (10/10 PASS) + Test Suite 1426 (TC-1426.1–1426.6, **6/6 PASS**).
- Browser: no console errors; `events` table: no new Error/Warning entries.

## Bugfix — Issue #1458 (chapter counter note + aside icon)

**Symptom:** commit `f934433d7` added the 19th chapter (Severity Configuration)
to the BFF chapter map, so the grid renders **19** cards, but two leftovers
remained inconsistent with that:

1. The overview info note (`ts.navAdded3`) still read *"All 18 chapters of a
   Test Strategy are listed below…"* in **all 10** locale bundles.
2. The ASIDE sub-menu item for "Severity Configuration" kept the Risks chapter's
   `fa-exclamation-triangle` icon instead of the chapter's own `fa-sliders-h`.

![Note before fix — claims 18 chapters](issue-1458-severity-chapter-stale-note.png)

**Root cause:** `grep` showed `ts.navAdded3` sat at `en.json:3010` / `ro.json:3010`
(and `*:3220` in the 8 other bundles) — the same stale sentence carried by all
bundles from before chapter 19 existed. The aside icon was copied together with
the *Risks & Mitigation* sub-item block in `aside.tpl:159` and never updated to
the chapter icon `fa-sliders-h` (the one used by the BFF `api/strategy` chapter
19 entry and the General Overview card 19).

**Fix commit:** `dcdc97105` (branch `fix/issue-1458`, `Fixes #1458`):
- `ts.navAdded3` now reads *"The 18 chapters of a Test Strategy and the Severity
  Configuration chapter are listed below; chapters with a dedicated page can be
  opened directly."* (native equivalents in ro and the other 8 bundles; 1-line
  change per file, all `python3 -m json.tool`-valid).
- `aside.tpl:159` icon: `fas fa-exclamation-triangle` → `fas fa-sliders-h`.

Note on the aside icon: `asideMenu.php`/`asideFrame.tpl` JS rewraps each
sub-item link with a `<span class="menu-label">` at runtime, which strips `<i>`
icons in the rendered sub-menu — so the fix aligns the **source** template with
the chapter icon (visual consistency is enforced elsewhere, e.g. the chapter
card and BFF payload); this is documented, not hidden.

![Note after fix — recounts 18 chapters + the Severity Configuration chapter](issue-1458-severity-overview-note-fixed.png)

**Regression:** new suite `Regression — Issue #1458` in `tmp/TLU_Test_Cases.md`
(**10/10 PASS**): note text EN + RO, card count = 19, all 10 bundles valid,
aside source icon, chapter 19 opens from aside + overview card (EN + RO),
severity save regression, `events` table clean, browser console clean.