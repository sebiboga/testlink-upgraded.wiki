# Requirement Export — Modernized

Modernization of the legacy **Requirement Export** screen
(`lib/requirements/reqExport.php`,
`gui/templates/dashio/requirements/reqExport.tpl`) — tracked in
[#1001](https://github.com/sebiboga/testlink-upgraded/issues/1001).

The legacy Smarty page is replaced by a standalone Dashio page
(`gui/templates/requirements/reqExport.html`) backed by a plain-PHP REST BFF
(`api/reqexport/index.php`). Every legacy entry point now opens the modern
screen instead of `reqExport.php`.

**Path:** Requirements → Requirement Specification Management → toolbar **Export**
(whole project), or Requirement Specification Viewer → toolbar **Export** /
**Export branch**
**URL:** `gui/templates/requirements/reqExport.html?scope=tree|branch|items&tproject_id=..[&req_spec_id=..]`
**BFF API:** `GET ?action=options` + `POST ?action=export` on `/api/reqexport/`
**Rights:** `mgt_view_req` on the target test project (same rightsAnd check as
legacy `reqExport.php`).

![Requirement Export form](reqExport-normal.png)

## Behavior

The BFF reproduces `lib/requirements/reqExport.php` `doExport()` so the
produced XML is byte-identical to the legacy download:

- **Scopes** (legacy `scope` param, default `items`):
  - `tree` — every top-level requirement spec of the project
    (`getFirstLevelInTestProject`), root `<requirement-specification>`
  - `branch` — one spec + its whole sub-tree (recursive)
    (`exportReqSpecToXML(RECURSIVE=true)`), root `<requirement-specification>`
  - `items` — direct requirement children of one spec (non-recursive), root
    `<requirements>`
- **File type:** XML always (`get_export_file_types()` returns only XML); the
  legacy CSV branch is kept server-side for parity but not offered in the UI.
- **Export attachments** checkbox → `ATTACHMENTS` option; attachment contents
  are base64-encoded inside `<attachments>`.
- **Default export file name** (legacy `initializeGui()`):
  - `tree` → `all-req.xml`
  - `branch` → `<spec title>-req-spec.xml`
  - `items` → `<spec title>-child_req.xml`

## Flow

1. `GET ?action=options` resolves the scope context → spec title, default
   filename, current `mgt_view_req` right (404 on unknown spec; 400 on bad id).
2. User edits the file name, toggles attachments, clicks **Export**.
3. `POST ?action=export` streams the XML as `application/xml` +
   `Content-Disposition: attachment` (filename CR/LF/quote-sanitized),
   `Pragma: public`, `Cache-Control: must-revalidate`.
4. Browser saves the file via `fetch()` + blob download; JSON errors surface
   as a toast.

## Link switch

- `reqSpecMgmt.html` toolbar: new **Export** button (`btnExportReqs`) →
  `reqExport.html?tproject_id=..&scope=tree`; when a spec is being managed it
  passes `req_spec_id` + `scope=branch`. Always visible (legacy only needs
  `mgt_view_req`, unlike Import which needs modify rights).
- `reqSpecView.html` toolbar: **Export** (items) and **Export branch** links →
  `reqExport.html?req_spec_id=..&tproject_id=..&scope=items|branch`.

![Requirement Export button in spec management](reqSpecMgmt-export-btn.png)
![Export links in the spec viewer](reqSpecView-export-links.png)

## Error handling

- Invalid / unknown `req_spec_id` → clean 404 JSON. Before the fix the legacy
  `requirement_spec_mgr::get_by_id()` produced broken SQL for missing ids and
  the DB layer aborted with a CWE-200 backtrace dump; the BFF now pre-checks
  the node via a flat `nodes_hierarchy` lookup.
- Invalid scope → falls back to `items`; empty file name → client-side toast.
- Unauthenticated → 401, missing right → 403.

## Security

- **Header injection:** `Content-Disposition` filename strips `CR`/`LF`/`"` and
  `basename()` (spaces → `_`)
- **XSS:** all DOM values escaped via `esc()`/`.text()`/`.val()`
- **SQL injection:** ids `intval()`-cast, scope/type whitelisted
- **CSRF / same-origin:** `bffSameOriginGuard()` + `X-Requested-With`

## Related fix (#1002)

While testing this screen a shared defect was found on the other modern XML
export screens (`planExport.html`, `tcExport.html`, `usersExport.html`): their
`$.ajax({ xhrFields: { responseType: 'blob' } })` download reported
**"Export failed"** on every valid export — jQuery sniffed the
`application/xml` response, ran its xml converter over a Blob and routed to
`.fail()`. All four screens now download via `fetch()` + `res.blob()`.

## i18n

All strings use `reqexp.*` keys present in all ten locale bundles.

## Test coverage

**Suite 1001** in `tmp/TLU_Test_Cases.md` — see the suite for the executed
matrix (scopes × attachments × filename validation × right gate).