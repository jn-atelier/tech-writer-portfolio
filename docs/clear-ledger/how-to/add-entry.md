# How to Add a New Entry

This procedure explains how to create single or multiple new expense or income records in **ClearLedger v3**, as well as how to duplicate an existing transaction.

!!! note "UI Screenshots Notice"
    Step-by-step screenshots for this workflow are being refreshed for the **ClearLedger v3** Single-ID interface. All button labels and workflow steps below reflect the current release.

---

## Purpose

Record and persist one or more new transactions in the **Expenses** or **Income** view.

## Preconditions

* You are signed in and viewing either the **Expenses** or **Income** tab.
* Required **Categories** and **Companies** are already configured in the **Admin** view (see [Technical Reference](../reference.md#1-field-definitions)).

---

## Method A: Add Blank Rows

1. Click **Editing Locked** in the top table toolbar (or press `Ctrl+E`) to switch to **Editing Unlocked** mode.
2. Click **Add** in the row action toolbar that appears below.
3. Enter the number of entries to create (`1–100`) in the dialog prompt and click **OK**.
4. One or more yellow-highlighted empty rows appear at the top of the table with **Date** pre-filled to today's date.
5. Fill in all required fields (**Date**, **Amount**, **Category**, and **Company**) along with optional fields (**Description**, **Invoice No.**, **Notes**). Selecting a **Company** automatically populates its mapped **Tax Code**.
6. Click **Save** in the row action toolbar to validate and commit your new records.

---

## Method B: Duplicate an Existing Row (`Ctrl+C` / `Ctrl+V`)

1. Click any existing row in **Expenses** or **Income** and press `Ctrl+C` to copy the row and its cached EN/JA translations.
2. Ensure the table is in **Editing Unlocked** mode (`Ctrl+E`) and press `Ctrl+V`.
3. A duplicated row appears at the top of the table with **Date** set to today and **ID** cleared.
4. Adjust the amount or description if needed and click **Save**.

---

## Expected Result

* Validated records are saved to the AES-256 encrypted database and assigned an auto-incremented **ID**.
* If a transaction matches an existing record's fingerprint, ClearLedger prompts you to confirm before saving.
