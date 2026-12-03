# Bugfix — Issue #2142: Test Approach `approachNotes*` i18n keys

## Symptom

The Test Approach chapter editor (`gui/templates/strategy/approach.html`) renders its
title, hint, label and Save button through four i18n keys —
`ts.approachNotesTitle`, `ts.approachNotesHint`, `ts.approachNotesLabel`,
`ts.approachNotesSave`. None of the ten locale bundles defined them, so `TLi18n`
fell back to the raw key text in the editor block.

Measured before the fix: `grep -c 'approachNotes' gui/templates/i18n/*.json` → `0` in
`de,en,es,fr,it,ja,pt,ro,ru,zh`, while `approach.html:74-80` still referenced all four
keys. `bash ai/verify_i18n_coverage.sh` still passed because `en.json` had lost the
same keys, so all bundles agreed.

## Root cause

Commit `611382459` ("feat(opencode): leftover changes from task-implementation run")
rewrote the tail of every locale bundle to add execute keys and, in the same edit,
dropped the four `ts.approachNotes*` keys added by the Issue #2108 approach-chapter
feature (`git show 611382459 -- gui/templates/i18n/en.json` shows the `-` lines).
Pure locale data loss. `grep -rln approachNotes` (excluding JSON) matches only
`gui/templates/strategy/approach.html`; nothing else consumes the keys.

## Approach (why this fix)

- **Restore the existing translations** from `611382459^` in all ten bundles instead
  of inventing new text, inserting them in alphabetical position after
  `ts.approachHeaderSub` so unrelated lines are untouched.
- **Pin the keys in `ai/required_i18n_keys.txt`.** That manifest exists for exactly
  this regression class (#2131): the coverage gate compares bundles against
  `en.json`, so a reference-level deletion is invisible. Pinning makes it fail.
- Rejected full-file JSON rewrites (reformat the entire bundle, race with concurrent
  agents) and a one-off script (the manifest is the established guardrail).

## Files changed

- `gui/templates/i18n/{de,en,es,fr,it,ja,pt,ro,ru,zh}.json`
- `ai/required_i18n_keys.txt`

## Verification

- `python3 -m json.tool` on all ten bundles: OK.
- `bash ai/verify_i18n_coverage.sh`: `9 bundle(s) passed, 0 failed` (14649 keys each).
- Browser (en) editor: `Project-specific notes` / `Record the test approach, …` /
  `Test approach notes` / `Save notes`, zero raw `ts.*` keys.
- Browser (ro) editor: `Note specifice proiectului` / `Înregistrați abordarea …` /
  `Note despre abordarea de testare` / `Salvează notele`, zero raw keys.
- Save → `Notes saved.`, meta `Updated: … by admin`; reload returns the saved text.
- Event Viewer: only `log_level=16` AUDIT rows, no Error/Warning.
- `TLU_REQUIRE_SUITE="Issue #2142" bash ai/verify_test_suites.sh`: PASS.

### English editor (post-fix)

![Approach editor English](issue-2142-approach-notes-en.png)

### Romanian editor (post-fix)

![Approach editor Romanian](issue-2142-approach-notes-ro.png)
