# How to Manage Admin & Diagnostics

This guide describes how to configure **Categories**, **Companies**, **Tax Codes**, and **Currencies** in the **Admin** view of **ClearLedger v3**.

## Purpose

Maintain the centralized reference dictionaries used by dropdowns and validation rules across **Expenses**, **Income**, and **Analysis**.

## Preconditions

* You are signed in and open the **Admin** tab from the top navigation bar.
* Note that **`admin`** users can manage all five tables (`Categories`, `Companies`, `Users`, `User Settings`, `Currencies`), while standard **`user`** accounts can manage `Categories`, `Companies`, and `Currencies`.

## Manage Categories

1. In the **Admin** toolbar, select **Categories** from the top-left dropdown selector.

    ![Admin Metadata Selector](../../assets/images/clear-ledger/admin-metadata-selector.png)

2. Click **Editing Locked** (`Ctrl+E`) to unlock the table.
3. Click **Add** to insert a new category row (or double-click an existing row to edit it).
4. Enter the canonical **Name** and choose its **Type**:
    * `expense` — visible only in **Expenses**.
    * `income` — visible only in **Income**.
    * `both` — visible in both **Expenses** and **Income**.
    * `analysis` — reserved for analytical groupings.

    ![Admin Categories View](../../assets/images/clear-ledger/overview-admin.png)

5. Click **Save**. Dropdown lists in **Expenses** and **Income** refresh automatically.

## Manage Companies & Tax Codes

1. Select **Companies** from the **Admin** dropdown selector.
2. Unlock editing (`Ctrl+E`) and click **Add** (or edit an existing row).
3. Enter the **Company Name**, select its cashflow **Type** (`expense`, `income`, or `both`), and optionally fill in **Tax Code**, **Year**, and comments.

    ![Admin Companies and Tax Codes View](../../assets/images/clear-ledger/admin-companies-tax.png)

4. Click **Save**.

!!! warning "Changing Category or Company Type"
    ClearLedger prevents changing a category or company `Type` from `both` to `expense` or `income` if existing transactions in the opposite table still reference that record.

## Manage Currencies

1. Select **Currencies** from the **Admin** dropdown selector.
2. Unlock editing (`Ctrl+E`) to add or adjust ISO **Code**, **Name**, **Symbol**, **Decimal Separator**, **Thousand Separator**, and **Decimal Places** (`0–4`).

    ![Admin Currencies View](../../assets/images/clear-ledger/admin-currencies.png)

3. Click **Save** and select the currency in **Preferences → Default Currency** if desired.

## Manage Users & Environment Access (`admin` Role Only)

1. Select **Users** from the **Admin** dropdown selector to view registered accounts, roles (`admin` or `user`), and creation timestamps, or to add a new user stub (who will set their password on first sign-in).
2. Select **User Settings** from the dropdown selector to inspect or adjust per-user configuration keys—including **`user_env_access`** (`both`, `prod_only`, or `demo_only`), which controls which database environments standard `user` accounts can sign in to.

## Run Full-Dataset Validation (`Validation Center`)

1. Click **Validation Center** in the **Admin** view to open the cross-table consistency auditor.
2. Select one or more target tables (**Expense**, **Income**, **Company Tax Codes**, **Company**, **Category**, **Currency**, **User Setting**, or **User**) and click **Validate**.

    ![Validation Center Table Selector](../../assets/images/clear-ledger/admin-validation-center.png)

3. Review the **Validation Report** summary, copy it with **Copy to Clipboard**, or export the diagnostic report via **Save as…** (`.txt` or `.csv`).

    ![Validation Report Results](../../assets/images/clear-ledger/admin-validation-report.png)

## Inspect Application Logs (`Log Viewer` — `admin` Role Only)

1. Click **Log Viewer** in the **Admin** view to open the threaded log console.
2. Filter log entries by severity level (**`DEBUG`**, **`INFO`**, **`WARNING`**, **`ERROR`**), subsystem category, date range, or live text search.

    ![Application Log Viewer](../../assets/images/clear-ledger/admin-log-viewer.png)

3. Enable auto-refresh while troubleshooting, or export filtered logs to `.txt` or `.html`.

## Expected Result

* New and updated categories, companies, tax codes, and currencies propagate immediately to all operational tables and caches.
