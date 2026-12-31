# How to Filter, Sort & Customize Views

This guide explains how to narrow down large transaction tables, sort records, and customize column layouts in **ClearLedger v3**.

## Purpose

Locate specific transactions quickly using multi-column semantic filters, date-range pickers, sorting, and column visibility controls without modifying stored records.

## Preconditions

* You are on any table view (**Expenses**, **Income**, **Admin**, **Financial Audit**, or **Payee Insights**).

## Filter Records by Column

1. Click **Show Filters** in the table action toolbar (or press `Ctrl+F`) to expand the column filter bar.
2. Enter or select criteria in one or more filter controls:
    * **Date Range (`From:` / `To:`):** Click either date input to open the custom calendar popup and pick start and end dates.
    * **Searchable Dropdowns (`Category`, `Company`, `Tax Code`):** Select a value from the list or type to filter options case-insensitively.
    * **Text & Amount Fields (`Description`, `Invoice No.`, `Amount`, `Notes`):** Type any substring to filter matching rows instantaneously.

    ![Multi-Column Filter Bar](../../assets/images/clear-ledger/howto-filter-bar.png)

3. Combine multiple column filters simultaneously; pagination updates automatically to reflect the matching subset.
4. Click **Clear Filters** in the toolbar to remove all active filters and restore the full dataset.

## Sort & Customize Column Layout

1. **Sort by Column:** Click any column header to toggle ascending or descending sort order (defaults to **Date** descending).
2. **Show or Hide Columns (`Columns`):** Click **Columns** in the table action toolbar (or press `Ctrl+Shift+C`) to open the **Select Columns** dialog, check or uncheck individual fields, and confirm your layout.

    ![Select Columns Visibility Dialog](../../assets/images/clear-ledger/howto-column-selector.png)

3. **Reorder or Resize Columns:** Drag column headers horizontally to reorder columns, or drag column borders to adjust widths.
4. **Reset Table Layout (`Reset View`):** Click **Reset View** (`Ctrl+Shift+R`) to restore default column widths, visibility, order, sorting, and pagination without discarding unsaved data edits.

## Expected Result

* Displayed rows and pagination counts update immediately to match your active filters and sort order.
* Hidden columns are excluded from both the table view and subsequent **Export** operations until restored.
