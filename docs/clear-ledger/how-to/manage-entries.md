# How to Edit or Delete Entries

This guide explains how to update existing transactions, manage manual EN/JA translations, discard unsaved edits, or permanently delete records in **ClearLedger v3**.

## Purpose

Modify existing financial entries, customize bilingual translations, or remove obsolete rows safely.

## Preconditions

* You are signed in and viewing **Expenses**, **Income**, or an editable **Admin** configuration table.

## Edit an Existing Record

1. Click **Editing Locked** (or press `Ctrl+E`) to switch to **Editing Unlocked** mode.

    ![Unlocking Table Editing](../../assets/images/clear-ledger/overview-table-toolbar.png)

2. Double-click any editable cell to open its type-specific inline editor:
    * **Text & Numeric Fields (`Description`, `Invoice No.`, `Amount`, `Notes`):** Opens a white text input field within the highlighted row. Right-clicking inside the active input opens standard text-editing actions (**Undo**, **Cut**, **Copy**, **Paste**, **Delete**, **Select All**).
    * **Date (`Date`):** Opens an interactive pop-up calendar picker (or allows typing `YYYY-MM-DD`).
    * **Lookup Fields (`Category`, `Company`):** Opens a searchable dropdown list of active items matching the table type.
    * **Read-Only Fields (`ID`, `Tax Code`):** Cannot be edited directly; **ID** is assigned automatically on save, and **Tax Code** updates automatically when you change **Company**.

    ![Active Inline Cell Editor](../../assets/images/clear-ledger/howto-edit-inline-editor.png)

3. Modify the value and press `Enter` or click another row to trigger inline validation. Validated rows highlight in soft green (`#D4F8D4`), while cells with missing or invalid values highlight in light red (`#FFECEC`) until fixed.

    ![Validated Row Highlighted in Green](../../assets/images/clear-ledger/howto-edit-row-validated.png)

4. Commit or revert your changes from the row action toolbar:
    * Click **Save** to validate and commit all modified rows to the database.
    * Click **Discard** (enabled whenever unsaved edits or new rows exist) to immediately revert all unsaved changes and restore the persisted database values.

    ![All Unsaved Changes Discarded](../../assets/images/clear-ledger/howto-discard-changes.png)

!!! tip "Editing in a Secondary UI Language"
    When your UI **Language** differs from your **Primary Database Language**, editing a translatable cell (**Description** or **Notes**) saves your input as a manual translation in the `translation` table without overwriting the canonical text in the main database column.

## Edit Manual EN / JA Translations

1. Right-click directly on any translatable cell (**Description**, **Notes**) or dictionary reference (**Category**, **Company**) in the table grid (works in both locked and unlocked modes).
2. Select **Edit Translations (EN / JA)…** from the context menu.

    ![Translation Context Menu](../../assets/images/clear-ledger/howto-edit-translations-menu.png)

3. Review the read-only **Source text (original in database)** at the top and enter or adjust the manual **English** and **Japanese** translations below.

    ![Edit Translation Dialog](../../assets/images/clear-ledger/howto-edit-translations.png)

4. Click **Save Translation**. Manual translations (`is_manual = 1`) take priority over automatic neural translations and are preserved across cache reloads.

## Delete Selected Records

1. Switch to **Editing Unlocked** mode (`Ctrl+E`).
2. Select one or more rows in the table (hold `Ctrl` or `Shift` to select multiple rows).
3. Click **Delete** in the row action toolbar to remove the selected records immediately from both the database and the table view.

    ![Deleted Rows Confirmation](../../assets/images/clear-ledger/howto-delete-row.png)

## Expected Result

* Updated records pass row-level and cross-table validation before being committed to the database.
* Reverted edits (**Discard**) and deleted records (**Delete**) update the table view immediately without requiring a manual refresh.
