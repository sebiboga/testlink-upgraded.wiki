# Non-Functional Requirements (NFR) — Modernized Screen

Modernization / new feature: **Non-Functional Requirements** per-type management
— GitHub issue [#1462](https://github.com/sebiboga/testlink-upgraded/issues/1462)
(Non-Functional Requirements module, Part B).

TestLink 1.9.20/2.0.1 had no NFR concept: no tables, no API, no screen. This
adds a per-test-project quality-requirement registry — each non-functional
requirement is typed (performance / security / usability / accessibility /
compatibility / reliability / maintainability), carries a target value, a
threshold value, a source reference and a workflow status — as a standalone
Dashio page (`gui/templates/requirements/nfrRequirements.html`) backed by a
plain-PHP REST BFF (`api/nfr/index.php`).

[[nfr_list.png]]

**Path:** ASIDE → Requirements Design → *Non-Functional Requirements*
**URL:** `gui/templates/requirements/nfrRequirements.html?tproject_id=<id>`
**BFF API:** `api/nfr/index.php`
**Rights:** `mgt_view_req` (read) / `mgt_modify_req` (write), enforced server-side
**Tracking issue:** [#1462](https://github.com/sebiboga/testlink-upgraded/issues/1462)

---

## 1. What the screen does

| Feature | Behavior |
|---|---|
| Project selector | dropdown of all test projects; the chosen project persists in the URL (`tproject_id`) |
| Type chips | one chip per NFR type with live count; clicking filters the list server-side (`type` in URL); "All types" resets |
| Requirements table | DataTable: title (+ truncated description), type badge, target value, threshold value, source reference, status badge, updated timestamp, actions |
| Status badges | proposed (gray), approved (teal), in scope (blue), waived (orange) |
| Create / Edit modal | Title (mandatory), type, status, target/threshold values, source reference, description; edit pre-fills via `?action=item`; type pre-selected to the active chip filter |
| Delete | Bootstrap confirm dialog; removes the row and logs `NFR_DELETE` |
| Locale switching | full `TLi18n` client-side localization (verified in Romanian) |
| Add / Edit / Delete gating | buttons hidden/disabled based on the `canEdit` flag (`mgt_modify_req`) returned by the BFF |

[[nfr_edit_modal.png]]

## 2. REST API Reference

All routes live in `api/nfr/index.php` (session auth, `bffSameOriginGuard()`).

- `GET ?action=projects` → `{ projects: [{id,name,prefix}] }`
- `GET ?action=types` → `{ types: [{code,icon}], statuses: [...] }`
- `GET ?action=list&tproject_id=N[&type=X]` → `{ status, project, canEdit, counts, items[] }`
- `GET ?action=item&id=N` → `{ status, item, canEdit }`
- `POST ?action=create|update` → `{ status: ok, id }` (fields: `tproject_id, nfr_type, title, description, target_value, threshold_value, source_ref, req_status`)
- `POST ?action=delete {id}` → `{ status: ok }`

Errors: 401 (unauthenticated), 403 (no right on the owning project), 400
(bad parameter), 404 (missing requirement / test project).

## 3. Data model

One new table, created idempotently by the BFF and registered in the
`getDBTables()` whitelist (`lib/functions/object.class.php`):

```
nfr_requirements(id, testproject_id, nfr_type, title, description,
                 target_value, threshold_value, source_ref,
                 req_status, author_id, creation_ts, updated_ts)
```

Types: `performance, security, usability, accessibility, compatibility,
reliability, maintainability`. Statuses: `proposed, approved, in_scope, waived`.

## 4. i18n Keys

Client keys (all 10 bundles `de en es fr it ja pt ro ru zh`): `nfr.title,
nfr.headerSub, nfr.testProject, nfr.selectProject, nfr.noProject, nfr.typeAll,
nfr.add, nfr.colTitle, nfr.colType, nfr.colTarget, nfr.colThreshold,
nfr.colSource, nfr.colStatus, nfr.colUpdated, nfr.colActions, nfr.edit,
nfr.delete, nfr.deleteConfirm, nfr.emptyList, nfr.errLoad, nfr.errTitleRequired,
nfr.errSave, nfr.savedOk, nfr.deletedOk, nfr.newTitle, nfr.editTitle,
nfr.titleLabel, nfr.descLabel, nfr.targetLabel, nfr.thresholdLabel,
nfr.sourceLabel, nfr.typeLabel, nfr.statusLabel, nfr.footerCount`,
type/status labels (`nfr.typePerformance…nfr.typeMaintainability`,
`nfr.statusProposed…nfr.statusWaived`) and `footers.nfr`.

Aside label `href_nfr_requirements` added to all 19 `locale/*/strings.txt` and
`labels.aside.tpl`; sub-menu entry under Requirements Design (aside.tpl), gated
`reqs_view`, wired via `$actions->nfrRequirements` (common.php).

## 5. Security & auditing

- Server-side right checks on every route (`mgt_view_req` reads / `mgt_modify_req` writes).
- CSRF guard (X-Requested-With / Origin).
- Audit events in `events`: `NFR_CREATE` / `NFR_UPDATE` / `NFR_DELETE`.
- HTML-escaping of all user values (XSS-safe), SQL parameterization.

## 6. Testing

`tmp/TLU_Test_Cases.md` → **Suite — Issue #1462** (16/16 PASS). Browser-verified:
list/empty-state, create (mandatory title), edit (pre-fill + status change),
delete (confirm + count decrement), type chips + URL filter, Romanian locale
switch, viewer permission gating, BFF error/HTTP matrix, Event Viewer clean.