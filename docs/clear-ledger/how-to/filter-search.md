# How to Filter, Sort & Search

This guide explains how to narrow down large transaction tables and customize column layouts in **ClearLedger v3**.

---

## Purpose

Locate specific transactions quickly using multi-column semantic filters, date-range pickers, and sorting without modifying stored records.

## Preconditions

* You are on any table view (**Expenses**, **Income**, **Admin**, **Financial Audit**, or **Payee Insights**).

---

## Filter Records by Column

1. Click **Show Filters** in the table action toolbar (or press `Ctrl+F`) to expand the column filter bar.
2. Enter or select criteria in one or more filter controls:
   * **Date Range (`From:` / `To:`):** Click either date input to open the custom calendar popup and pick start and end dates.
   * **Searchable Dropdowns (`Category`, `Company`, `Tax Code`):** Select a value from the list or type to filter options case-insensitively.
   * **Text & Amount Fields (`Description`, `Invoice No.`, `Amount`, `Notes`):** Type any substring to filter matching rows instantaneously.
3. Combine multiple column filters simultaneously; pagination updates automatically to reflect the matching subset.
4. Click **Clear Filters** in the toolbar to remove all active filters and restore the full dataset.

---

## Sort & Customize Columns

* **Sort by Column:** Click any column header to toggle ascending or descending sort order (defaults to **Date** descending).
* **Show / Hide Columns:** Click **Columns** (`Ctrl+Shift+C`) to toggle visibility for individual columns.
* **Reset Table Layout:** Click **Reset View** (`Ctrl+Shift+R`) to restore default column widths, visibility, order, sorting, and pagination without discarding unsaved data changes.

---

## Expected Result

* Displayed rows and pagination counts update immediately to match your active filters and sort order.
