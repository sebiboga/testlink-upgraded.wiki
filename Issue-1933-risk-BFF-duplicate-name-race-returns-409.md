# Issue #1933: risk BFF duplicate-name race returns 409

**Symptom**: api/risk/index.php returned 500 (insert_failed/save_failed) on duplicate-name race instead of 409 (duplicate_name).

**Root cause**: exec_query() logs ERROR to events on the same DB connection before throwing for XHR; logger write resets mysqli errno to 0, so error_num()==1062 in catch is dead (same as #1932).

**Fix**: Replace errno-based 1062 detection with defensive re-check in both catch blocks:
- UPDATE: re-query for (testproject_id,name) with id!=current; if exists → 409 duplicate_name else 500 save_failed.
- INSERT: re-query for (testproject_id,name); if exists → 409 duplicate_name else 500 insert_failed.

**Files**: api/risk/index.php

**Verification**: php -l clean; no remaining errno==1062 in risk API; regression suite added (Regression — Issue #1933), gate passed.
