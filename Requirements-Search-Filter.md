# Requirements Search & Filter Enhancements

## Issue #164

Fixed requirements search context variables for proper operation context.

## Problem

Requirement search results did not properly maintain project context when opening requirements. Functions like `openLinkedReqWindow()` were missing the `tproject_id` parameter.

## Solution

### JavaScript Function Updates

**Before:**
```javascript
function openLinkedReqWindow(req_id, anchor)
```

**After:**
```javascript
function openLinkedReqWindow(req_id, tproject_id, anchor)
```

### Template Updates

Fixed 6 template files to pass `tproject_id`:

```smarty
<!-- Before -->
<a href="javascript:openLinkedReqWindow({$requirement_id})">

<!-- After -->
<a href="javascript:openLinkedReqWindow({$requirement_id},{$gui->tproject_id})">
```

### Files Updated

**Dashio Templates:**
- gui/templates/dashio/execute/include/exec_test_spec.inc.tpl
- gui/templates/dashio/requirements/reqCreateTestCases.tpl
- gui/templates/dashio/requirements/reqViewVersions.tpl

**Classic Templates:**
- gui/templates/tl-classic/execute/inc_exec_test_spec.tpl
- gui/templates/tl-classic/requirements/reqCreateTestCases.tpl
- gui/templates/tl-classic/requirements/reqViewVersions.tpl

## Impact

### Before Fix
- Requirement windows lose project context
- Navigation issues when opening requirements
- Potential null reference errors
- Poor user experience

### After Fix
✅ Project context maintained  
✅ Smooth requirement navigation  
✅ No context loss  
✅ Better user experience  

## How It Works

### Context Flow

```
Search Results
    ↓
[Click Requirement Link]
    ↓
Pass: req_id, tproject_id
    ↓
openLinkedReqWindow()
    ↓
Opens requirement in correct project context
```

### Why tproject_id Matters

`tproject_id` identifies which project the requirement belongs to:
- Prevents showing wrong requirement data
- Enables project-specific operations
- Validates user permissions
- Ensures data isolation

## Testing Search Results

### Test Workflow

1. Navigate to: Project → Requirements → Search
2. Search for requirements
3. Click on a requirement result
4. Verify: Requirement opens in correct project context
5. Verify: Navigation links work properly
6. Verify: No console errors

### Expected Behavior

- Requirement detail window opens
- Window shows correct project
- Related data loads properly
- Navigation back works smoothly

## Related Improvements

- [[Context-Variables]] - Systematic tproject_id/tplan_id propagation
- [[Code-Quality-Improvements]] - URL building consistency
- [[Security-Hardening]] - Input validation in search

## Related Issues

- #165: Context Variables Management (similar fix)
- #169: Context Variables Propagation (extension)

---

**Status:** ✅ Fixed  
**Issue:** #164  
**Commit:** 3524ce2a1
