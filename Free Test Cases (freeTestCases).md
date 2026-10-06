# Free Test Cases (freeTestCases)

## Modern screen: freeTestCases.html
The Free Test Cases report lists test cases in a project that are not assigned to any test plan. The modern implementation (Dashio-based) provides a DataTables view with columns for Test Suite, Test Case (with external ID and name), and optionally Priority. Each test case row includes an edit/design link to open the test case in a new window.

Key features:
- Filters by project (`tproject_id`)
- Shows priority column if project has priority enabled
- Provides edit link per row (pencil icon) to open `tcView.html?tcase_id=<id>&tproject_id=<id>` in a new window

Refs: #1263
