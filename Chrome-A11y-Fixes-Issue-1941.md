
## Chrome a11y fixes (Issue #1941) — cross-screen

### Summary
Minimal a11y fixes (pattern #1939):
- buildsView: label `bv.withExecStatus` associated with `#fExecStatus` (`for` added); DataTable filter input gets id/name after init.
- planUpdateTC: row checkboxes get `id="chk_<tcid>" name="chk_<tcid>"`.
- cfieldsAssignView: row checkboxes get `id="assigned_chk_<id>" name="assigned_chk_<id>"` and `id="available_chk_<id>" name="available_chk_<id>"`; DataTable filter inputs get ids after init.

### Verification
- buildsView label association fixed; console a11y clean. php -l passed. No new Event Viewer errors.
- Regression added to `tmp/TLU_Test_Cases.md` (Issue #1941), gate passed.

### Files changed
- `gui/templates/plans/buildsView.html`
- `gui/templates/plans/planUpdateTC.html`
- `gui/templates/cfields/cfieldsAssignView.html`
