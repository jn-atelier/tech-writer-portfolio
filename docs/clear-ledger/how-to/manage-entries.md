# How to Edit or Delete an Entry

This guide explains how to update existing transactions, manage manual EN/JA translations, discard unsaved edits, or permanently delete records in **ClearLedger v3**.

---

## Purpose

Modify existing financial entries, customize bilingual translations, or remove obsolete rows safely.

## Preconditions

* You are signed in and viewing **Expenses**, **Income**, or an editable **Admin** configuration table.

---

## Edit an Existing Record

1. Click **Editing Locked** (or press `Ctrl+E`) to switch to **Editing Unlocked** mode.
2. Double-click any editable cell (**Date**, **Description**, **Invoice No.**, **Amount**, **Category**, **Company**, or **Notes**) to open its inline editor.
3. Modify the value and press `Enter` or click another cell. Modified cells highlight in soft orange (`#FFE4B5`) until saved.
4. Click **Save** in the row action toolbar to commit changes, or click **Discard** to revert all unsaved edits back to their last saved values.

!!! tip "Editing in a Secondary UI Language"
    When your UI **Language** differs from your **Primary Database Language**, editing a translatable cell (**Description** or **Notes**) saves your input as a manual translation in the `translation` table without overwriting the canonical text in the main database column.

---

## Edit Manual EN / JA Translations

1. Right-click any translatable cell (**Description**, **Notes**) or dictionary reference (**Category**, **Company**).
2. Select **Edit Translations (EN / JA)…** from the context menu.
3. Review the read-only **Source text** at the top and enter or adjust the manual **English** and **Japanese** translations below.
4. Click **Save Translation**. Manual translations (`is_manual = 1`) take priority over automatic neural translations and are preserved across cache reloads.

---

## Delete Selected Records

1. Switch to **Editing Unlocked** mode (`Ctrl+E`).
2. Select one or more rows in the table (hold `Ctrl` or `Shift` to select multiple rows).
3. Click **Delete** in the row action toolbar.

---

## Expected Result

* Updated records pass row-level and cross-table validation before being committed to the database.
* Deleted records and their associated `translation` entries are removed immediately.
