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