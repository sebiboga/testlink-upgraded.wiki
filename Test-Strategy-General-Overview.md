# Test Strategy — General Overview (chapters map)

Refs: issue [#1426](https://github.com/sebiboga/testlink-upgraded/issues/1426) · Task run · Branch `task/issue-1426`

## What this page is

The **General Overview** is the landing page of the **Test Strategy** section
(`gui/templates/strategy/testStrategy.html`). It is the **map** of a Test Strategy
document: it lists **all 18 standard chapters** numbered 1–18, plus chapter
**19: Severity Configuration**, and lets the user open any chapter that has a
dedicated page directly.

![Test Strategy General Overview — 19 chapter cards](issue-1426-teststrategy-chapters.png)

## The chapter cards

| # | Chapter | Open button |
|---|---|---|
| 1 | Introduction & Background | — |
| 2 | Quality Objectives | — |
| 3 | Scope | `scope.html` |
| 4 | Test Approach | — |
| 5 | Test Levels | — |
| 6 | Test Types | — |
| 7 | Entry & Exit Criteria | `exitCriteria.html` |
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
| 19 | Severity Configuration | `severityConfig.html` |

Each card shows its teal **number badge**, an icon, the chapter **title** and a
short **description**. The **Open chapter** button appears only where a dedicated
page exists; it targets `mainframe` so navigation works inside the Dashio shell.

## Localization

All card titles and descriptions use `ts.chapter*` / `ts.chapter*Desc` i18n keys.
The keys exist in **all 10** locale bundles (`en`, `ro`, `de`, `es`, `fr`, `it`,
`ja`, `pt`, `ru`, `zh`) — this run added the full 77-key `ts.*` set to the 8
bundles that previously had none, so every locale now renders the overview
without literal keys.

![Test Strategy General Overview — German locale](issue-1426-teststrategy-chapters-de.png)

## Navigation

Aside menu (shell `index.php`): **Test Strategy → General Overview / Scope /
Exit Criteria / Severity Configuration**.

## Verification

Test suite "Task — Issue #1426" (`tmp/TLU_Test_Cases.md`, TC-1426.1–1426.6):
**6/6 PASS**. Browser: no console errors; `events` table: no new Error/Warning
entries.