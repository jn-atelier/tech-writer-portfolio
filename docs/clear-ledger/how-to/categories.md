# How to Manage Categories & Companies

This guide describes how to configure **Categories**, **Companies**, **Tax Codes**, and **Currencies** in the **Admin** view of **ClearLedger v3**.

---

## Purpose

Maintain the centralized reference dictionaries used by dropdowns and validation rules across **Expenses**, **Income**, and **Analysis**.

## Preconditions

* You are signed in and open the **Admin** tab from the top navigation bar.
* Note that **`admin`** users can manage all five tables (`Categories`, `Companies`, `Users`, `User Settings`, `Currencies`), while standard **`user`** accounts can manage `Categories`, `Companies`, and `Currencies`.

---

## Manage Categories

1. In the **Admin** toolbar, select **Categories** from the top-left dropdown selector.
2. Click **Editing Locked** (`Ctrl+E`) to unlock the table.
3. Click **Add** to insert a new category row (or double-click an existing row to edit it).
4. Enter the canonical **Name** and choose its **Type**:
   * `expense` — visible only in **Expenses**.
   * `income` — visible only in **Income**.
   * `both` — visible in both **Expenses** and **Income**.
   * `analysis` — reserved for analytical groupings.
5. Click **Save**. Dropdown lists in **Expenses** and **Income** refresh automatically.

---

## Manage Companies & Tax Codes

1. Select **Companies** from the **Admin** dropdown selector.
2. Unlock editing (`Ctrl+E`) and click **Add** (or edit an existing row).
3. Enter the **Company Name**, select its cashflow **Type** (`expense`, `income`, or `both`), and optionally fill in **Tax Code**, **Year**, and comments.
4. Click **Save**.

!!! warning "Changing Category or Company Type"
    ClearLedger prevents changing a category or company `Type` from `both` to `expense` or `income` if existing transactions in the opposite table still reference that record.

---

## Manage Currencies

1. Select **Currencies** from the **Admin** dropdown selector.
2. Unlock editing (`Ctrl+E`) to add or adjust ISO **Code**, **Name**, **Symbol**, **Decimal Separator**, **Thousand Separator**, and **Decimal Places** (`0–4`).
3. Click **Save** and select the currency in **Preferences → Default Currency** if desired.

---

## Expected Result

* New and updated categories, companies, tax codes, and currencies propagate immediately to all operational tables and caches.
