<!-- AUTO-VER:START -->

# ClearLedger — System Overview (`v3.2.1`)

<!-- AUTO-VER:END -->

**ClearLedger** is a secure, bilingual (**English / Japanese**) desktop application for personal and small-business finance management, built with **PyQt6** and **SQLCipher (AES-256)**.

This overview introduces the main interface, **Production / Demo** environment isolation, workspace modules, and Single-ID bilingual localization workflow.

!!! info "Field Schemas & Validation Rules"
    Looking for exact column definitions, keyboard shortcuts, and validation constraints? See the [Technical Reference](reference.md).

## 1. Main Interface Overview

Before entering the main workspace, the sign-in dialog lets you choose between the **Production** database and the isolated **Demo (Sample Data)** environment:

![Sign-In Screen with Environment Switcher](../assets/images/clear-ledger/auth-login-env-switcher.png)

After signing in, the **AppShell** window presents a unified workspace with a top navigation bar, optional **`DEMO`** environment indicator, session badge (`👤 username` + **Log Out**), notification banner area, and active view container:

### Navigation Bar

![Top Navigation Bar](../assets/images/clear-ledger/auth-demo-mode-header.png)

Provides one-click switching between all five application modules:

* **Expenses** — record and manage outgoing costs.
* **Income** — record and manage incoming payments.
* **Admin** — configure categories, companies, tax codes, users, and currencies.
* **Analysis** — inspect visual dashboards, monthly summaries, and audit insights.
* **Preferences** — customize user-scoped settings and update your password.

### Table Action Toolbar

![Table Action Toolbar](../assets/images/clear-ledger/overview-table-toolbar.png)

Every operational and administrative table shares a consistent top action bar:

* **Editing Locked / Editing Unlocked** (`Ctrl+E`) — toggles edit mode to prevent accidental modifications.
* **Show Filters / Hide Filters** (`Ctrl+F`) — expands or collapses per-column semantic filter controls.
* **Clear Filters** — resets all active column filters and restores the full dataset.
* **Export** (`Ctrl+Shift+X`) — exports the filtered, sorted, and visible columns to **CSV** (UTF-8 with BOM) or **PDF** (with embedded `NotoSansJP` font).
* **Columns** (`Ctrl+Shift+C`) — opens the column visibility selector to show or hide individual fields.
* **Reset View** (`Ctrl+Shift+R`) — restores default column order, smart column widths, sorting, and pagination without discarding unsaved data edits.

### Row Action Toolbar

![Row Action Toolbar](../assets/images/clear-ledger/overview-row-toolbar.png)

Unlocking a table (**Editing Unlocked**) reveals the row-level action bar below:

* **Save** — validates all modified and new rows (including cross-table rules) and commits changes to the encrypted database.
* **Add** — prompts for a row count (`1–100`) and inserts blank rows at the top of the table pre-filled with today's date.
* **Delete** — deletes selected rows (and cleans up associated translations).
* **Discard** — reverts all unsaved cell edits and removes unpersisted new rows.

## 2. Operational Views (Expenses & Income)

**Expenses** and **Income** share an identical layout, schema structure, and interaction model:

* **Single-ID Bilingual Columns:** Instead of cluttered side-by-side language columns, each table displays **ID**, **Date**, **Description**, **Invoice No.**, **Amount**, **Category**, **Company**, **Tax Code**, and **Notes**.
* **Automatic Tax Code Resolution:** Selecting a **Company** automatically populates its mapped **Tax Code** for the active year.
* **Row Duplication (`Ctrl+C` / `Ctrl+V`):** Copying a row captures both its field values and any cached EN/JA translations; pasting in edit mode creates a new row dated today with translations intact.
* **Context-Menu Translation Editor:** Right-clicking any translatable cell (**Description**, **Notes**) or dictionary reference (**Category**, **Company**) lets you inspect or override **English** and **Japanese** translations directly.

![Expenses View (English)](../assets/images/clear-ledger/overview-expenses-en.png)

![Expenses View (Japanese)](../assets/images/clear-ledger/overview-expenses-ja.png)

![Income View](../assets/images/clear-ledger/overview-income.png)

## 3. Configuration View (Admin)

The **Admin** view centralizes reference data and system diagnostics:

* **Metadata Selector:** Switch between **Categories**, **Companies** (joined with **Tax Codes**), **Users**, **User Settings**, and **Currencies**.
* **Role-Based Access & Environment Policy:** Users with the **`admin`** role have unrestricted access to all five tables, the **Log Viewer**, and both **Production** and **Demo** environments. Standard **`user`** accounts can manage **Categories**, **Companies**, and **Currencies**, while **Users**, **User Settings**, and **Log Viewer** remain restricted to administrators and environment access follows `user_env_access` (`both`, `prod_only`, or `demo_only`).
* **Validation Center:** Runs full-table validation across any selected combination of operational and configuration tables and generates an exportable report (`.txt` or `.csv`).
* **Log Viewer:** Streams color-coded application logs (`DEBUG`, `INFO`, `WARNING`, `ERROR`) with live search, category checkboxes, date-range loading, and auto-refresh.

![Admin Overview](../assets/images/clear-ledger/overview-admin.png)

![Admin Metadata Selector](../assets/images/clear-ledger/admin-metadata-selector.png)

## 4. Reporting View (Analysis)

The **Analysis** view provides read-only financial intelligence organized into four sub-views via a left sidebar:

* **Dashboard** — displays summary KPI cards (**Income**, **Expenses**, **Balance**) alongside interactive **Expenses Structure** (donut chart) and **Balance Trend** (line chart) widgets that can be opened in expanded detached windows.
* **Tables** — presents frozen-column monthly matrices for **Income Breakdown**, **Expenses by Category** (with over-budget highlighting), and **Monthly Balance Summary** (with surplus/deficit indicators and cumulative balance).
* **Financial Audit** — flags spending spikes (`> 2.5x` category average), budget overruns, and income drops (`< 40%` category average) with KPI outlier badges.
* **Payee Insights** — aggregates transaction frequency, total cash flow, last interaction date, and relationship direction (`expense`, `income`, `both`) per company.

![Analysis Dashboard Overview](../assets/images/clear-ledger/overview-analysis.png)

## 5. User Preferences View (Preferences)

Settings in **Preferences** are stored per user (`user_setting` table) and persist across sessions:

* **Default Currency** — controls currency symbol, thousand/decimal separators, and decimal precision (e.g., `0` decimals for `JPY`, `2` decimals for `PLN`/`USD`/`EUR`).
* **Language** — switches UI labels and dynamic translations between `English` and `日本語`.
* **Primary Database Language** — defines the canonical language written into main database columns.
* **Default Startup View** — chooses which module opens automatically after sign-in.
* **Theme & Auto-Refresh** — configures display theme and table refresh behavior.
* **Security (`Change Password…`)** — allows any authenticated user to update their own Argon2id password after verifying their current password.

![Preferences Overview](../assets/images/clear-ledger/overview-preferences.png)
