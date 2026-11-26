# How to Add a New Entry

This procedure describes how to add one or more new expense or income records to the table in **ClearLedger**.

!!! note "UI Screenshots Notice"
    The screenshots in this guide reflect an earlier UI build and will be refreshed for the upcoming **ClearLedger v3** release. Button labels and workflow steps match the current version.

---

## Purpose

Create and save one or multiple new financial transactions in the **Expenses** or **Income** view.

## Preconditions

* You are on the **Expenses** or **Income** view.
* Editing mode is set to **Editing Locked** by default.
* Required categories and currencies are already configured in the **Admin** view (see [Field Definitions](../reference.md#1-field-definitions)).

---

## Steps

1. Click **Editing Locked** in the top table toolbar to switch to **Editing Unlocked** mode.

    ![Click Editing Locked to enable table editing](../../assets/images/clear-ledger/add-entry-step-1.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

2. Click **Add** in the row action toolbar that appears below.

    ![Click Add button in the row action toolbar](../../assets/images/clear-ledger/add-entry-step-2.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

3. Enter the number of new entries you want to create in the dialog prompt.

    ![Enter the number of rows to add in the prompt dialog](../../assets/images/clear-ledger/add-entry-step-3.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

4. Click **OK** to confirm.

    ![Confirm the row count by clicking OK](../../assets/images/clear-ledger/add-entry-step-4.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

5. One or more empty rows appear at the top of the table.

    ![New empty row inserted at the top of the table](../../assets/images/clear-ledger/add-entry-step-5.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

6. Fill in all required fields (**Date**, **Description (EN)**, **Amount**, and **Category (EN)**). For complete field rules, see [Field Definitions](../reference.md#1-field-definitions).

7. Click **Save** in the row action toolbar to commit your changes.

    ![Click Save to commit the new record](../../assets/images/clear-ledger/add-entry-step-7.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

8. The new record is saved and appears at the top of the table with its automatically assigned **ID**.

    ![Saved record displayed at the top of the table with an assigned ID](../../assets/images/clear-ledger/add-entry-step-8.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

---

## Expected Result

* ClearLedger creates the specified number of new entries.
* Each valid entry is saved to the local database and displayed at the top of the table with a unique **ID**.

---

## Full Walkthrough Video

!!! info "Video Coming Soon"
    A short video demonstration of adding single and bulk entries will be embedded here once the **ClearLedger v3** UI update is finalized.
