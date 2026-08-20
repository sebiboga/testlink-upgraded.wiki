# TestLink Dashboard (Landing Page) — Wiki

The Dashboard is the first screen shown after login. It provides a visual overview of the current test plan's execution status, linked bugs, and test case growth over time.

![Dashboard Screenshot](screenshot-dashboard-full.png)

**Path:** Dashboard (top of sidebar, always visible)  
**URL:** `lib/general/mainPage.php` (loaded inside the main frame)

---

## Table of Contents

1. [Screen Layout](#1-screen-layout)
2. [Test Plan Execution Status](#2-test-plan-execution-status)
3. [Test Case Bugs](#3-test-case-bugs)
4. [Monthly Test Case Growth](#4-monthly-test-case-growth)
5. [Footer](#5-footer)

---

## 1. Screen Layout

The dashboard is divided into three stacked sections, all within a single-column layout:

| Section | Description |
|---------|-------------|
| **Test Plan Execution Status** | Pie chart + summary table showing pass/fail/block/not-run distribution |
| **Test Case Bugs** | Table of bugs linked to test cases during execution (only shown if bugs exist) |
| **Monthly Test Case Growth** | Bar chart showing new test cases created per month in the current project |

Each section is conditionally rendered — if there's no data, the section is hidden entirely (no empty states).

---

## 2. Test Plan Execution Status

Displays the execution progress of the **currently selected test plan**.

### Header

| Field | Description |
|-------|-------------|
| **Test Plan** | Name of the active test plan (e.g., "Test Plan: smoke") |
| **Completed** | Percentage and absolute count: `100.0% (1/1)` |

### Pie Chart (Doughnut)

A Chart.js v1 doughnut chart showing four execution statuses:

| Status | Color | Description |
|--------|-------|-------------|
| Passed | Green | Test cases executed successfully |
| Failed | Red | Test cases that failed |
| Blocked | Amber/Yellow | Test cases blocked by an issue |
| Not Run | Gray | Test cases not yet executed |

### Summary Table

A table next to the pie chart with columns:

| Column | Description |
|--------|-------------|
| Color swatch | Matches the pie chart segment |
| Status | The execution status name |
| Count | Absolute number of test cases |
| Percentage | Proportion of total |

The last row shows the **Total** count.

### Data Source

Computed server-side from test plan execution results. The chart is rendered via `Chart.js v1 .Doughnut()`.

---

## 3. Test Case Bugs

A table of bugs that testers linked to test cases while executing tests in the current plan.

**Note:** This section is **hidden entirely** when no bugs are linked — it does not show an empty table.

### Table Columns

| Column | Width | Description |
|--------|-------|-------------|
| Bug ID | 12% | The bug tracker ID (clickable link if URL is available) |
| Summary | auto | Bug title/description |
| Status | 12% | Bug status with color-coded badge (e.g., Open, Closed, In Progress) |
| Test Case Title | 32% | The test case(s) this bug is linked to |

### Data Source

Populated from the `bugsInfo` array computed by the dashboard controller, which aggregates bug links from the current test plan's execution results.

---

## 4. Monthly Test Case Growth

A bar chart showing how many test cases were created each month within the **current test project** (not plan-specific).

### Header

| Field | Description |
|-------|-------------|
| **Title** | "Monthly Test Case Growth on Test Project" |
| **Subtitle** | "based on latest test case version creation date" |

### Bar Chart

| Property | Detail |
|----------|--------|
| **Type** | Chart.js v1 `.Bar()` |
| **X-axis** | Months (e.g., "2026-01", "2026-02", ...) |
| **Y-axis** | Number of test cases created |
| **Color** | Teal (`rgba(78,205,196,0.55)` fill, `rgba(78,205,196,1)` stroke) |
| **Behavior** | Shows project-scoped data even when no test plan is selected |

### Data Source

Computed from `nodes_hierarchy` and test case version creation timestamps, grouped by month.

---

## 5. Footer

| Element | Description |
|---------|-------------|
| Version | TestLink version string (e.g., "TestLink 2.0.1 [TEST]") |
| Link | testlink.org |
| Credits | "Created with Dashio template by TemplateMag" |
| Back-to-top | Floating arrow button to scroll to top |

---

## Conditional Rendering Logic

| Section | Shown When |
|---------|------------|
| Execution Status | A test plan is selected and has execution data |
| Test Case Bugs | At least one bug is linked to a test case in the plan |
| Monthly Test Case Growth | The project has test cases with creation dates |

If no test plan is selected, the dashboard shows a "no records found" message instead of the execution status.

---

## Files

| File | Purpose |
|------|---------|
| `lib/general/mainPage.php` | Dashboard controller (computes chart data) |
| `gui/templates/dashio/mainPage.tpl` | Dashboard template (Smarty, renders charts + tables) |
| `gui/templates/dashio/lib/chart-master/Chart.js` | Chart.js v1 library |
