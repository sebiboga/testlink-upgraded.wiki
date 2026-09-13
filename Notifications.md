# Notifications (Refs #896)

GitHub-style per-user **Notifications** center for TestLink 2.0.1, built LIVE
from the data TestLink already stores. Legacy 1.9.20 had **no** notification
subsystem (verified: zero `%notif%` tables, no bell in any modern screen), so
this feature was implemented from scratch as a dedicated modern screen backed
by a new plain-PHP BFF endpoint, following the Dashio bell widget pattern
(`gui/templates/dashio/index.html` lines 172-215).

## Screens

| Screen | File | BFF |
|---|---|---|
| Notifications | `gui/templates/notifications/notifications.html` | `api/notifications/index.php` |
| Dashboard bell badge | `gui/templates/mainpage/mainPage.html` | `GET /api/notifications/count` |

## What you get notified about

The BFF computes, for the **current user**, four notification groups directly
from existing TestLink tables (no new table, no schema migration):

1. **Test case assigned to you** (`type=assignment`) — rows of
   `user_assignments` (`assignment_types.description='testcase_execution'`)
   for the current user from the last 30 days. Shows the test case
   (`prefix-id: name`), test plan, build, assigner and an optional deadline.
2. **Milestone approaching / overdue** (`type=milestone`) — rows of
   `milestones` whose `target_date` is within [-7, +14] days of today. Past
   target = "overdue" (red); upcoming = "approaching" (amber, with days left).
3. **Test plan fully executed** (`type=plan_completed`) — test plans whose
   linked test cases are all executed (`testplan_tcversions` vs `executions`,
   `HAVING linked>0 AND linked=executed`), finished within the last 14 days.
4. **New bug filed** (`type=bug`) — bug links from `execution_bugs` joined to
   `executions` in the last 14 days (helps avoid duplicate bug reports).

## BFF API (`/api/notifications/`)

- `GET /` → `{status, notifications[], totals{total,unread,by_type{}}}`
- `GET /count` → lightweight payload for the Dashboard bell badge.
- `POST /read` — `{"ids":[...]}` (selected) or `{"all":true}` → marks read,
  returns refreshed list + totals.

Session-based authentication + `bffSameOriginGuard()`. Read/unread state is
stored per login in `$_SESSION['tl_notif_read']` — deliberately not in the DB
(no schema migration allowed; DB re-imported on every CI run). Each group has
a schema-drift guard (INFORMATION_SCHEMA probe) so a not-yet-migrated DB
skips the group instead of killing the JSON.

## UI behaviour

- Summary cards (Assignments / Milestones / Plans completed / New bugs) with
  live counts; click to filter the table, click again to clear.
- DataTable with icon, localized message + relative time, read/unread badge,
  select-all / mark-selected-read / mark-all-read, toast feedback, empty state.
- Locale switcher. Dashboard toolbar shows a bell with a red unread badge
  linking to the screen.

## i18n

38 new keys (`notif.*` + `footers.notifications`) in all 10 locale bundles
(de/en/es/fr/it/ja/pt/ro/ru/zh), en+ro fully translated, all validated.

## Screenshots

![Notifications screen](issue-896-notifications-screen.png)

![Dashboard bell badge](issue-896-dashboard-bell.png)

## Verification

Browser-tested (admin) with fixture `tmp/fixture_notifications_896.php`
(project NoteTest, 4 TCs, PlanA fully executed with bug #42 + overdue
milestone, PlanB with assignment + approaching milestone): all 4 groups
render, category filter works, select/mark-selected/mark-all-read update the
counts, Romanian locale translates messages/badges. Dashboard bell shows the
unread badge and links to the screen. No new Event Viewer Error/Warning rows
after the fixed API. See `tmp/TLU_Test_Cases.md` suite `Task — Issue #896`.