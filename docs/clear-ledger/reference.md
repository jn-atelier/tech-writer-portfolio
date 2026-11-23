# ClearLedger — Technical Reference

This reference provides detailed field definitions, supported user actions, system behaviour rules, and error messages for **ClearLedger**. It supports quality assurance (QA), development, and advanced usage.

---

## 1. Field Definitions

### Expenses & Income

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| **ID** | Number | Unique identifier for each record. | Yes |
| **Date** | Date | The date of the transaction (`YYYY-MM-DD`). | Yes |
| **Description (EN)** | Text | English description of the transaction. | Yes |
| **説明 (日本語)** | Text | Japanese description of the transaction. | Optional |
| **Invoice No.** | Text | Invoice or receipt number associated with the transaction. | Optional |
| **Amount** | Number | Transaction amount. | Yes |
| **Category (EN)** | Select | Category assigned to the transaction. | Yes |
| **カテゴリ (日本語)** | Select | Japanese category name. | Optional |
| **Company (EN)** | Select | Company associated with the transaction. | Optional |
| **会社名 (日本語)** | Select | Japanese company name. | Optional |
| **Tax Code** | Select | Tax code applicable to the transaction. | Optional |
| **Notes** | Text | Additional information about the transaction. | Optional |

### Admin — Field Definitions

#### Categories

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| **Category name (EN)** | Text | English name of the category. | Yes |
| **カテゴリ名 (日本語)** | Text | Japanese name of the category. | Optional |
| **Type** | Select | Defines whether the category is for `expense` or `income`. | Yes |
| **Active** | Boolean | Indicates whether the category is available for use. | Yes |

#### Companies

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| **Company name (EN)** | Text | English name of the company. | Yes |
| **会社名 (日本語)** | Text | Japanese name of the company. | Optional |
| **Tax code** | Text | Tax code associated with the company. | Optional |
| **Notes** | Text | Additional information about the company. | Optional |
| **Active** | Boolean | Indicates whether the company is available for use. | Yes |

#### Users

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| **Username** | Text | Name of the user. | Yes |
| **Role** | Select | User role (e.g., admin, standard user). | Yes |
| **Active** | Boolean | Indicates whether the user account is active. | Yes |
| **Permissions** | Multi-select | Defines access rights for the user. | Optional |

#### User Settings

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| **Default currency** | Select | Currency used by default in the app. | Yes |
| **Language** | Select | Preferred interface language for the user. | Yes |
| **Theme** | Select | UI theme preference (e.g., Light / Dark). | Optional |
| **Table preferences** | Text | User-specific table settings (visible columns, layout). | Optional |

#### Currencies

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| **Currency code** | Text | ISO currency code (e.g., `USD`, `JPY`, `PLN`). | Yes |
| **Symbol** | Text | Currency symbol (e.g., `$`, `¥`, `zł`). | Yes |
| **Exchange rate** | Number | Exchange rate relative to the base currency. | Optional |
| **Active** | Boolean | Indicates whether the currency is available. | Yes |

---

## 2. User Actions

User actions describe what actions are available in each view. Expand the **Details** blocks below each checklist for full action descriptions.

### Operational Views — Expenses & Income

#### Table Actions

* Enable editing (unlock table)
* Disable editing (lock table)
* Filter records
* Export table
* Customize visible columns
* Reset table view

??? info "Table actions — details"

    | Action | Description |
    | :--- | :--- |
    | **Enable editing** | Unlocks the table, allowing the user to modify records. |
    | **Disable editing** | Locks the table to prevent accidental changes. |
    | **Filter records** | Opens the filter panel to narrow down visible entries. |
    | **Export table** | Exports the currently visible data (including active filters). |
    | **Customize visible columns** | Allows selecting which columns are shown in the table. |
    | **Reset table view** | Restores the default column layout and sorting. |

#### Row Actions

* Add a new record
* Edit an existing record
* Delete a record
* Save changes
* Discard changes

??? info "Row actions — details"

    | Action | Description |
    | :--- | :--- |
    | **Add record** | Creates a new entry row in the table. |
    | **Edit record** | Opens the selected row for editing. |
    | **Delete record** | Removes the selected entry permanently. |
    | **Save changes** | Confirms and applies modifications to the database. |
    | **Discard changes** | Cancels editing and restores the previous values. |

#### Navigation Actions

* Switch between Expenses and Income
* Open Admin view
* Open Analysis view
* Open Preferences view

??? info "Navigation actions — details"

    | Action | Description |
    | :--- | :--- |
    | **Switch between views** | Moves between **Expenses** and **Income** tables. |
    | **Open Admin view** | Opens configuration tables and diagnostic tools. |
    | **Open Analysis view** | Displays summaries, charts, and financial insights. |
    | **Open Preferences view** | Opens global user and workspace settings. |

### Configuration View — Admin

#### Configuration Actions

* Select configuration table from dropdown
* Add a new configuration entry
* Edit an existing configuration entry
* Delete a configuration entry
* Save changes
* Discard changes

??? info "Configuration actions — details"

    | Action | Description |
    | :--- | :--- |
    | **Select configuration table** | Switches between Categories, Companies, Users, User Settings, and Currencies. |
    | **Add entry** | Creates a new configuration item in the selected table. |
    | **Edit entry** | Opens the selected configuration row for editing. |
    | **Delete entry** | Removes the configuration item (if not referenced by existing records). |
    | **Save changes** | Confirms and applies modifications. |
    | **Discard changes** | Cancels editing and restores previous values. |

### Reporting View — Analysis

#### Analysis Actions

* Switch between analysis modes (Dashboard, Tables, Financial Audit, Payee Insights)
* Apply filters
* Refresh data

??? info "Analysis actions — details"

    | Action | Description |
    | :--- | :--- |
    | **Switch analysis mode** | Changes the type of summary or visualization displayed. |
    | **Apply filters** | Narrows down the data shown in the analysis view. |
    | **Refresh data** | Reloads the analysis results based on the latest records. |

---

## 3. Behaviour Rules

!!! warning "Under Review — Upcoming v3 Architecture"
    All behaviour rules listed below reflect the previous application architecture and are currently under review following a major codebase refactor ahead of the **ClearLedger v3** release.

Behaviour rules describe how ClearLedger responds to user actions and enforces data integrity.

### Operational Views — Expenses & Income

#### Editing Behaviour

* Editing can only be performed when the table is unlocked (**Editing Unlocked**).
* When editing is enabled, editable fields become active.
* When editing is disabled (**Editing Locked**), all fields return to read-only mode.
* Only one row can be edited at a time.

??? info "Editing behaviour — details"

    | Behaviour | Description |
    | :--- | :--- |
    | **Unlock table** | Enables editing mode for the active view. |
    | **Lock table** | Disables editing mode and prevents accidental edits. |
    | **Single-row editing** | Only one row can be open for editing at once. |
    | **Auto-lock on save** | After saving, the row closes automatically. |

#### Saving & Discarding Behaviour

* Saving applies all changes immediately.
* Discarding restores the previous values without saving.
* Unsaved changes are visually highlighted until confirmed or discarded.

??? info "Saving & discarding behaviour — details"

    | Behaviour | Description |
    | :--- | :--- |
    | **Save changes** | Commits modifications to the local database. |
    | **Discard changes** | Restores original values and closes the row. |
    | **Highlight unsaved changes** | Fields with pending edits are visually marked. |

#### Filtering Behaviour

* Filters apply only to the current view.
* Multiple filters can be combined.
* Filters persist until manually cleared or reset.

??? info "Filtering behaviour — details"

    | Behaviour | Description |
    | :--- | :--- |
    | **Local filters** | Filters affect only the active table. |
    | **Combined filters** | Multiple conditions can be applied simultaneously. |
    | **Persistent filters** | Filters remain active until removed via **Clear Filters** or **Reset View**. |

#### Export Behaviour

* Export includes only visible data.
* Active filters affect the exported dataset.
* Export uses the current column configuration.

??? info "Export behaviour — details"

    | Behaviour | Description |
    | :--- | :--- |
    | **Filtered export** | Only filtered rows are exported. |
    | **Column-based export** | Only visible columns are included. |
    | **Instant export** | Export file is generated immediately. |

#### View Customization Behaviour

* Column visibility changes apply only to the current user.
* Custom column layouts persist across sessions until manually changed.
* Resetting the view restores the original column order and visibility.

??? info "View customization behaviour — details"

    | Behaviour | Description |
    | :--- | :--- |
    | **User-specific layout** | Column settings are stored per user. |
    | **Persistent layout** | Layout remains until manually changed. |
    | **Reset to default** | Restores original column order and visibility. |

### Configuration View — Admin

#### Configuration Behaviour

* Changes in configuration tables affect dropdowns in **Expenses** and **Income**.
* Configuration entries cannot be deleted if they are referenced by existing transactions.
* Only one configuration table can be edited at a time.
* Switching tables closes any open edits.

??? info "Configuration behaviour — details"

    | Behaviour | Description |
    | :--- | :--- |
    | **Linked metadata** | Categories, companies, and currencies update dropdowns in operational views. |
    | **Protected deletion** | Items in use cannot be removed. |
    | **Single-table editing** | Only one configuration table is active at a time. |
    | **Auto-close on switch** | Switching tables closes open edit rows. |

### Reporting View — Analysis

#### Analysis Behaviour

* **Analysis** is read-only.
* Filters affect only the displayed summary.
* **Analysis** updates automatically when data changes.

??? info "Analysis behaviour — details"

    | Behaviour | Description |
    | :--- | :--- |
    | **Read-only mode** | No editing is allowed in Analysis. |
    | **Filtered summaries** | Filters adjust the displayed insights. |
    | **Auto-refresh** | Analysis reflects the latest saved data. |

---

## 4. System Rules

!!! warning "Under Review — Upcoming v3 Architecture"
    The global system rules listed below are currently being audited and updated to align with the refactored **ClearLedger v3** release.

System rules define global behaviours and constraints that apply across the entire **ClearLedger** application.

### Global Editing Rules

* Only one row can be edited at a time across the entire app.
* Editing is only possible when the table is unlocked (**Editing Unlocked**).
* Switching views is blocked during active editing to prevent data loss.
* Editing mode activates all editable fields in the selected row.

??? info "Global editing rules — details"

    | Rule | Description |
    | :--- | :--- |
    | **Single active edit** | Only one row can be open for editing across all views. |
    | **Edit lock required** | Editing is only enabled when the table is unlocked. |
    | **View switch protection** | Prevents losing unsaved changes. |
    | **Global field activation** | All editable fields become active when editing is enabled. |

### Validation Rules

* Amount must be greater than `0`.
* Date cannot be in the future.
* Categories, companies, and currencies must exist in the **Admin** configuration tables.
* Required fields must be completed before saving.
* Deactivated items cannot be selected.

??? info "Validation rules — details"

    | Rule | Description |
    | :--- | :--- |
    | **Positive amount** | Amount must be greater than zero. |
    | **No future dates** | Transactions cannot be created with future dates. |
    | **Metadata dependency** | Dropdown values must exist in the Admin configuration. |
    | **Required fields** | Mandatory fields must be filled before saving. |
    | **Active-only selection** | Only active items appear in dropdowns. |

### Metadata Rules

* Dropdowns are always generated from the **Admin** configuration tables.
* Deactivated items disappear from selection lists immediately.
* Configuration changes propagate instantly to all views.

??? info "Metadata rules — details"

    | Rule | Description |
    | :--- | :--- |
    | **Centralized metadata** | Admin configuration is the single source of truth. |
    | **Active filtering** | Only active items are available. |
    | **Instant propagation** | Updates appear immediately in all views. |

### Security & Permissions Rules

* Only administrators can modify **Admin** configuration tables.
* Standard users can edit only **Expenses** and **Income**.
* Some fields may be read-only depending on user role.

??? info "Security & permissions rules — details"

    | Rule | Description |
    | :--- | :--- |
    | **Admin-only configuration** | Only admins can modify configuration tables. |
    | **Limited editing** | Standard users can edit operational data only. |
    | **Role-based restrictions** | Certain fields may be locked based on permissions. |

### Export Rules

* Export reflects the current table state.
* Hidden columns are excluded from the output file.
* Active filters apply to exported data.
* Export format is consistent across views.

??? info "Export rules — details"

    | Rule | Description |
    | :--- | :--- |
    | **View-based export** | Export includes only visible rows. |
    | **Column-based export** | Only visible columns are included. |
    | **Filtered export** | Active filters affect exported results. |
    | **Unified format** | Export uses a consistent file format. |

### Data Loading & Refresh Rules

* All views load data when opened.
* **Analysis** refreshes automatically when data changes.
* Filters do not carry over between views.

??? info "Data loading & refresh rules — details"

    | Rule | Description |
    | :--- | :--- |
    | **Load on entry** | Each view loads its data when opened. |
    | **Auto-refresh analysis** | Analysis updates when new data is saved. |
    | **View-scoped filters** | Filters apply only to the current view. |

---

## 5. Error Messages

!!! note "Draft — Expanding in v3"
    This list covers core validation errors and will be expanded with database and import/export error codes as **ClearLedger v3** progresses.

When validation fails, ClearLedger displays a notification banner explaining the issue:

| Error Message | Cause | Resolution |
| :--- | :--- | :--- |
| **Invalid amount** | The entered amount is zero, negative, or contains non-numeric characters. | Enter a positive numeric value greater than `0`. |
| **Missing category** | No category was selected for the transaction, or the category does not exist. | Select an active category from the dropdown, or create one in the **Admin** view first. |
| **Date not allowed** | The selected transaction date is in the future or uses an invalid format. | Choose today's date or an earlier date (`YYYY-MM-DD`). |
