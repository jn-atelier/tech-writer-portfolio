# ClearLedger — System Overview

**ClearLedger** provides a clear, eye-friendly desktop interface for managing your personal or business finances efficiently.

This overview explains the application layout, main views, and core workflows that define how ClearLedger operates.

!!! info "Field Definitions & System Logic"
    Looking for detailed field validation rules, data types, and error messages? See the [Technical Reference](reference.md).

---

## 1. Main Interface Overview

When you open ClearLedger, the workspace is organized into four main functional areas:

### Table View

Displays your financial records in a clean, structured grid along with the top navigation bar, table action toolbar, and pagination controls at the bottom.

![Main ClearLedger window showing the Expenses view with the navigation bar, action buttons, and a paginated table of financial transactions](../assets/images/clear-ledger/table-view.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

### Navigation Bar

Provides quick access to all core modules of the application:

* **Expenses** — record and manage outgoing costs.
* **Income** — record and manage incoming payments.
* **Admin** — configure categories, companies, users, and currencies.
* **Analysis** — view financial summaries and reports.
* **Preferences** — customize application settings, language, and display options.

![ClearLedger top navigation bar showing five tabs: Expenses (currently active), Income, Admin, Analysis, and Preferences](../assets/images/clear-ledger/navigation-bar.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }


### Table Action Buttons

Allow you to unlock editing, filter records, export data, and customize the table layout:

* **Editing Locked / Unlocked** — toggles edit mode to prevent accidental changes to your records.
* **Show Filters** — opens the filter panel to narrow down displayed transactions.
* **Clear Filters** — removes all active filters and restores the full list.
* **Export** — saves the current table data to an external file.
* **Columns** — lets you show or hide specific table columns.
* **Reset View** — restores the default column order, width, and sorting.

![ClearLedger table action toolbar with six buttons: Editing Locked, Show Filters, Clear Filters, Export, Columns, and Reset View](../assets/images/clear-ledger/table-actions.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }


### Row Action Buttons

When you click **Editing Locked** to switch to **Editing Unlocked** mode, a secondary toolbar appears below with row-level actions:

* **Save** — commits all new or modified records to the database.
* **Add** — inserts a new empty row to record a transaction.
* **Delete** — removes the currently selected record(s).
* **Discard** — cancels all unsaved changes and reverts the table to its last saved state.

![ClearLedger toolbars showing how switching to Editing Unlocked reveals the row action buttons: Save, Add, Delete, and Discard](../assets/images/clear-ledger/row-actions.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

---

## 2. Operational Views

Operational views are used for entering, editing, and reviewing financial transactions. Both views share the same layout and interaction model.

### Expenses

Use this view to record, edit, and review outgoing costs. Each entry includes fields such as **Date**, **Description**, **Amount**, **Category**, **Company**, and **Tax Code** (see [Technical Reference](reference.md) for the complete list of fields).

![ClearLedger Expenses view with the column filter bar expanded below the main action toolbar](../assets/images/clear-ledger/expenses-view.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

### Income

Use this view to record, edit, and review incoming payments. The layout, column structure, and available actions are identical to the **Expenses** view.

![ClearLedger Income view displaying incoming payment records with the Income navigation tab active](../assets/images/clear-ledger/income-view.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

---

## 3. Configuration View (Admin)

The **Admin** view defines the core metadata used across ClearLedger. Settings configured here control how data is categorized, formatted, and displayed in operational views.

Use the dropdown selector in the top-left corner of the **Admin** view to manage:

* **Categories** — bilingual expense and income categories (`Name (EN)`, `Name (JP)`, and `Type`).
* **Companies** — merchants, vendors, and payers.
* **Users** — user profiles and access records.
* **User Settings** — user-specific defaults and preferences.
* **Currencies** — supported currency codes and formatting rules.

Next to the dropdown selector, you can also access built-in diagnostic tools:

* **Validation Center** — checks data consistency and flags potential record issues.
* **Log Viewer** — displays application logs for troubleshooting and auditing.

![ClearLedger Admin view showing the Categories configuration table, the dropdown selector, and the Validation Center and Log Viewer buttons](../assets/images/clear-ledger/admin-panel-1.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

![Expanded Admin dropdown menu displaying five configuration options: Categories, Companies, Users, User Settings, and Currencies](../assets/images/clear-ledger/admin-panel-2.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

---

## 4. Reporting View (Analysis)

The **Analysis** view provides read-only summaries, aggregated totals, and visual insights to help you track and understand your financial activity over time.

Use the left sidebar inside the **Analysis** view to switch between four analytical sub-views:

* **Dashboard** — displays summary KPI cards (**Income**, **Expenses**, and **Balance**) alongside interactive charts (**Expenses Structure** pie chart and **Balance Trend** line chart).
* **Tables** — presents structured tabular breakdowns of aggregated financial data.
* **Financial Audit** — highlights anomalies, budget variances, and key financial checks.
* **Payee Insights** — analyzes spending distribution across specific companies and merchants.

![ClearLedger Analysis Dashboard showing summary KPI cards for Income, Expenses, and Balance, an Expenses Structure pie chart, a Balance Trend line chart, and a left navigation menu with Dashboard, Tables, Financial Audit, and Payee Insights](../assets/images/clear-ledger/analysis-view.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }

---

## 5. User Preferences View (Preferences)

The **Preferences** view allows you to personalize global application behavior and appearance settings for your workspace.

!!! note "Work in Progress"
    The **Preferences** interface is currently under active development. Some configuration options may not persist across sessions until the upcoming release.

Available settings include:

* **Default Currency** — sets the primary currency used for formatting amounts and summaries (e.g., `PLN`, `JPY`, `USD`).
* **Language** — switches the interface display language (e.g., `English`, `日本語`).
* **Default Startup View** — chooses which tab opens automatically when you launch ClearLedger.
* **Theme** — toggles between visual themes (such as `Light` mode).
* **Auto-refresh tables** — automatically updates table views after changes are saved.

Click **Save Preferences** at the bottom of the screen to apply your changes.

![ClearLedger User Preferences view showing dropdown settings for Default Currency, Language, Default Startup View, and Theme, along with the Auto-refresh tables checkbox and Save Preferences button](../assets/images/clear-ledger/preferences-view.png){ style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);" }
