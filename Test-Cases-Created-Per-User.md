# Test Cases Created Per User (tcCreatedPerUserOnTestProject)

The "Test Cases Created Per User" report shows every test case version created by a selected user within a given time window.

## Core elements
- Filters: user, start date/hour, end date/hour; global search in the results grid.
- Toolbar: Expand/Collapse Groups, Show all Columns (toggles the hidden User column), Reset Filters, MultiSort.
- Results: DataTable grouped by User (legacy behavior: group by first column, hide grouped column), with per-column filters in the footer.

### Per-column filters
The modernized screen includes per-column footer filters (matching legacy ExtJS GridFilters):
- **User**, **Test Suite**, **Test Case**, **Created**, **Last Modification**: text inputs (case-insensitive partial match).
- **Importance**: select with values `All` / `Low` / `Medium` / `High` (exact match on the rendered importance label).

`Reset Filters` clears all column filters, resets search/order, and restores the legacy default sort (User asc, Test Suite desc).

