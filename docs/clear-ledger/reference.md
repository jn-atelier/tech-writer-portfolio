# ClearLedger — Technical Reference (v3)

This reference provides detailed field definitions, supported user actions, keyboard shortcuts, system behaviour rules, and validation error messages for **ClearLedger v3**.

---

## 1. Field Definitions

### Expenses & Income

Both **Expenses** and **Income** tables use the Single-ID bilingual schema (`EXPENSE_SCHEMA` / `INCOME_SCHEMA`). Text fields marked as *Translatable* store canonical text in the main column and store secondary-language translations in the `translation` table.

| Field | Column Name | Type | Description | Required |
| :--- | :--- | :--- | :--- | :--- |
| **ID** | `expense_id` / `income_id` | Integer | Auto-incremented primary key assigned on save. | Auto |
| **Date** | `date` | Date | Transaction date in `YYYY-MM-DD` format (between `1900-01-01` and today). | Yes |
| **Description** | `details` | Text | Transaction description (supports EN/JA Translation Memory & manual overrides). | No |
| **Invoice No.** | `invoice` | Text | Optional receipt or invoice reference number. | No |
| **Amount** | `amount` | Text / Decimal | Non-negative monetary amount formatted per active currency rules. | Yes |
| **Category** | `category_id` | Integer (FK) | Reference to an active category matching the view type (`expense`, `income`, or `both`). | Yes |
| **Company** | `company_id` | Integer (FK) | Reference to a merchant, vendor, or payer matching the view type. | Yes |
| **Tax Code** | `tax_code_id` | Integer (FK) | Read-only tax code auto-populated from the selected company's mapping. | Auto |
| **Notes** | `comments` | Text | Additional notes or context (supports EN/JA translations). | No |

### Admin — Field Definitions

#### Categories (`category`)

| Field | Column Name | Type | Description | Required |
| :--- | :--- | :--- | :--- | :--- |
| **ID** | `category_id` | Integer | Auto-incremented primary key. | Auto |
| **Name** | `name` | Text | Canonical category name (supports EN/JA dictionary translations). | Yes |
| **Type** | `type` | Enum | Scope of the category: `income`, `expense`, `both`, or `analysis`. | Yes |

#### Companies & Tax Codes (`company` + `company_tax_code`)

The **Companies** admin view joins `company` with `company_tax_code` so merchants and their annual tax codes can be managed in one unified table.

| Field | Column Name | Type | Description | Required |
| :--- | :--- | :--- | :--- | :--- |
| **Company ID** | `company_id` | Integer | Auto-incremented company identifier. | Auto |
| **Company Name** | `name` | Text | Canonical company or payee name (supports EN/JA translations). | Yes |
| **Type** | `type` | Enum | Cashflow direction: `income`, `expense`, or `both`. | Yes |
| **Company Comments** | `comments_company` | Text | Optional notes attached to the company record. | No |
| **Tax Code ID** | `tax_code_id` | Integer | Primary key of the linked tax code entry. | Auto |
| **Tax Code** | `tax_code` | Text | Tax classification code (unique per company and year). | No |
| **Year** | `year` | Integer | Fiscal year (`1900–2100`) for the tax code mapping. | No |
| **Tax Code Comments** | `comments_tax` | Text | Optional notes for the tax code entry (translatable). | No |

#### Users (`user` — Admin Role Only)

| Field | Column Name | Type | Description | Required |
| :--- | :--- | :--- | :--- | :--- |
| **User ID** | `user_id` | Integer | Auto-incremented user identifier. | Auto |
| **Username** | `username` | Text | Unique case-insensitive login name (minimum 2 characters). | Yes |
| **Role** | `role` | Enum | Access role: `admin` (full system access) or `user` (standard access). | Yes |
| **Created At** | `created_at` | Timestamp | UTC creation timestamp. Password hashes are never exposed in the UI. | Auto |

#### User Settings (`user_setting` — Admin Role Only)

| Field | Column Name | Type | Description | Required |
| :--- | :--- | :--- | :--- | :--- |
| **User ID** | `user_id` | Integer (FK) | Target user identifier (`ON DELETE CASCADE`). | Yes |
| **Setting Key** | `key` | Text | Preference key (`default_currency_id`, `language`, `db_primary_lang`, `startup_view`, `theme`, `auto_refresh`). | Yes |
| **Setting Value** | `value` | Text | Stored string value for the setting. | Yes |
| **Updated At** | `updated_at` | Timestamp | Last modification timestamp. | Auto |

#### Currencies (`currency`)

| Field | Column Name | Type | Description | Required |
| :--- | :--- | :--- | :--- | :--- |
| **Currency ID** | `currency_id` | Integer | Auto-incremented currency identifier. | Auto |
| **Code** | `currency_code` | Text | Unique ISO currency code (e.g., `JPY`, `PLN`, `USD`, `EUR`). | Yes |
| **Name** | `currency_name` | Text | Display name of the currency. | Yes |
| **Symbol** | `symbol` | Text | Currency symbol (`¥`, `zł`, `$`, `€`). | Yes |
| **Decimal Separator** | `decimal_separator` | Text | Character separating integer and fractional digits (cannot equal thousand separator). | Yes |
| **Thousand Separator** | `thousand_separator` | Text | Grouping separator for thousands. | Yes |
| **Decimal Places** | `decimal_places` | Integer | Number of fractional digits (`0–4`; `0` for `JPY`). | Yes |
| **Updated At** | `updated_at` | Timestamp | Last modification timestamp. | Auto |

---

## 2. User Actions & Keyboard Shortcuts

### Global & Table Keyboard Shortcuts

| Shortcut | Scope | Action |
| :--- | :--- | :--- |
| `Ctrl+E` | Editable Tables | Toggle **Editing Locked** / **Editing Unlocked** mode. |
| `Ctrl+F` | All Tables | Show or hide the column filter bar. |
| `Ctrl+C` | All Tables | Copy the selected row and its cached EN/JA translations to the internal clipboard. |
| `Ctrl+V` | Editable Tables (Unlocked) | Paste the copied row as a new entry dated today with translations preserved. |
| `Ctrl+Shift+X` | All Tables | Open the **Export Data** dialog (CSV or PDF). |
| `Ctrl+Shift+C` | All Tables | Open the **Select Columns** visibility dialog. |
| `Ctrl+Shift+R` | All Tables | Reset table UI (column widths, visibility, order, filters, sorting, pagination). |

### Operational Views — Expenses & Income

* **Table Toolbar Actions:** Unlock/lock editing, show/hide filters, clear active filters, export visible filtered rows, customize column visibility, and reset table UI.
* **Row Toolbar Actions (when Unlocked):** Add multiple blank rows (`1–100`), delete selected rows, save modified/new rows, or discard all unsaved edits.
* **Context Menu Actions:** Right-clicking a translatable cell or FK column opens **Edit Translations (EN / JA)…** to view canonical source text and save manual translations.

### Configuration View — Admin

* **Metadata Selector:** Switch between `Categories`, `Companies`, `Users` (`admin` only), `User Settings` (`admin` only), and `Currencies`.
* **Validation Center:** Select one or more tables (`Expense`, `Income`, `Company & Tax Codes`, `Company`, `Category`, `Currency`, `User Setting`, `User`) to run full-dataset validation and export a `.txt` or `.csv` report.
* **Log Viewer (`admin` only):** Stream daily logs with level toggles (`DEBUG`, `INFO`, `WARNING`, `ERROR`), category filters, date-range loading, live search, and HTML/TXT export.

### Reporting View — Analysis

* **Dashboard:** View KPI summary cards (**Income**, **Expenses**, **Balance**) and interactive **Expenses Structure** (donut) and **Balance Trend** (line) charts, or detach charts into resizable windows.
* **Tables:** Inspect monthly breakdown matrices (**Income Breakdown**, **Expenses by Category**, **Monthly Balance Summary**) with frozen label columns.
* **Financial Audit:** Review automated anomaly alerts (`Spending Spike`, `Budget Exceeded`, `Income Drop`) with read-only filtering.
* **Payee Insights:** Analyze transaction counts, total cash flow, last interaction dates, and relationship direction (`expense`, `income`, `both`) per company.

---

## 3. System & Validation Rules

### Editing & Persistence Rules

* **Edit Lock Protection:** Tables open in **Editing Locked** mode by default. Cells become editable only after toggling **Editing Unlocked**.
* **Visual Row & Cell Highlighting:**
  * Soft yellow (`#FFFACD`) — newly added unpersisted rows.
  * Soft orange (`#FFE4B5`) — modified cells pending save.
  * Light red (`#FFECEC` / `#FFD6D6`) — missing required fields or validation errors.
  * Light amber (`#FFF4C2`) — duplicate record warning requiring user confirmation.
  * Soft green (`#D4F8D4`) — validated row ready for commit.
* **Soft Refresh Protection:** Triggering a data refresh while unsaved changes exist preserves pending edits instead of overwriting them.
* **Automatic Encrypted Backups:** Every database commit and application startup/shutdown creates an AES-encrypted backup snapshot in `database/backups/` (retaining the latest 30 snapshots).

### Field & Cross-Table Validation Rules

* **Amounts:** Must be valid non-negative numbers (`>= 0`). Fractional digits cannot exceed the active currency's `decimal_places` (e.g., decimals are rejected when `JPY` is active with `decimal_places = 0`).
* **Dates:** Must follow `YYYY-MM-DD`, cannot be earlier than year `1900`, and cannot be in the future.
* **Foreign Keys & Type Compatibility:** Selected **Company** and **Category** must exist and match the active table type (`expense` or `income`, or `both`). Changing a company or category `type` in **Admin** is blocked if existing transactions would become invalid.
* **Duplicate Detection:** Transactions matching an existing `(date, normalized_amount, company_id, category_id, [tax_code_id], details)` fingerprint trigger a duplicate confirmation dialog before saving.

### Security & Access Control Rules

* **Authentication:** Passwords require at least **8 characters** with no leading or trailing whitespace and are stored as **Argon2id** hashes.
* **Role-Based Access Control (RBAC):**
  * First registered account in an empty database is automatically promoted to **`admin`**.
  * Standard **`user`** accounts cannot view or modify `Users`, `User Settings`, or the `Log Viewer`.
* **Encryption at Rest:** Database files (`SQLCipher 4` AES-256) and backup archives (`Fernet` AES-128-CBC + HMAC-SHA256) rely on **Windows DPAPI**-protected keys stored in `%LOCALAPPDATA%\BudgetApp\`.

---

## 4. Validation & System Messages

When validation fails during inline editing, batch saving, or a **Validation Center** audit, ClearLedger reports the specific rule violation:

| Message | Trigger Condition | Resolution |
| :--- | :--- | :--- |
| **Amount is required.** | The `Amount` field is empty on an expense or income row. | Enter a valid numeric amount (`>= 0`). |
| **Amount must be a valid number.** | Non-numeric characters were entered in `Amount`. | Remove letters or invalid symbols and enter digits only. |
| **Amount cannot be negative.** | A negative value (`< 0`) was entered in `Amount`. | Enter `0` or a positive amount. |
| **Amount has too many decimal places.** | Fractional digits exceed the active currency's `decimal_places`. | Round the value to match the currency's decimal precision. |
| **This currency does not allow decimals.** | Decimal digits were entered while a zero-decimal currency (such as `JPY`) is active. | Enter a whole integer without a decimal point. |
| **Date is required.** | The `Date` cell is blank. | Select or enter a valid date (`YYYY-MM-DD`). |
| **Invalid date format (YYYY-MM-DD required).** | Date text cannot be parsed as `YYYY-MM-DD`. | Use the calendar picker or enter `YYYY-MM-DD`. |
| **Date cannot be in the future.** | Selected date is later than today's system date. | Choose today's date or an earlier date. |
| **Date cannot be earlier than 1900.** | Selected date year is before `1900`. | Enter a valid modern transaction date (`1900` or later). |
| **Duplicate records detected.** | A transaction matches an existing record's fingerprint. | Review the conflicting row IDs and confirm whether to save anyway. |
| **Duplicate tax code for this company and year.** | Two entries share the same `(company_id, tax_code, year)` tuple. | Use a unique tax code or fiscal year per company. |
| **Company/Category is used in N rows…** | Changing `type` in Admin conflicts with existing `expense` or `income` rows. | Keep `type` set to `both` or reassign existing transactions first. |
| **Invalid username or password.** | Login credentials do not match any stored Argon2id user record. | Verify username and password, or register a new account. |
| **Password must be at least 8 characters long.** | Password length is under 8 characters during registration or password change. | Enter a password containing at least 8 characters. |
| **Current password is incorrect.** | Existing password verification failed in **Change Password**. | Re-enter your current active password accurately. |
