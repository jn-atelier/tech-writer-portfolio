# ClearLedger — Technical Reference

This reference provides detailed field definitions, supported user actions, keyboard shortcuts, system behaviour rules, and validation error messages for **ClearLedger**.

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
| **Setting Key** | `key` | Text | Preference key (`default_currency_id`, `language`, `db_primary_lang`, `startup_view`, `theme`, `auto_refresh`, `user_env_access`). | Yes |
| **Setting Value** | `value` | Text | Stored string value for the setting (for `user_env_access`: `both`, `prod_only`, or `demo_only`). | Yes |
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
* **Automatic Encrypted Backups:** Every database commit and application startup/shutdown creates an AES-encrypted backup snapshot in `database/backups/` (or `database/backups_demo/` when running in **Demo** mode), retaining the latest 30 snapshots per environment.

### Field & Cross-Table Validation Rules

* **Amounts:** Must be valid non-negative numbers (`>= 0`). Fractional digits cannot exceed the active currency's `decimal_places` (e.g., decimals are rejected when `JPY` is active with `decimal_places = 0`).
* **Dates:** Must follow `YYYY-MM-DD`, cannot be earlier than year `1900`, and cannot be in the future.
* **Foreign Keys & Type Compatibility:** Selected **Company** and **Category** must exist and match the active table type (`expense` or `income`, or `both`). Changing a company or category `type` in **Admin** is blocked if existing transactions would become invalid.
* **Duplicate Detection:** Transactions matching an existing `(date, normalized_amount, company_id, category_id, [tax_code_id], details)` fingerprint trigger a duplicate confirmation dialog before saving.

### Security & Access Control Rules

* **Authentication:** Passwords require at least **8 characters** with no leading or trailing whitespace and are stored as **Argon2id** hashes.
* **Role-Based Access Control (RBAC) & Environment Isolation:**
  * First registered account in an empty database is automatically promoted to **`admin`**.
  * Standard **`user`** accounts cannot view or modify `Users`, `User Settings`, or the `Log Viewer`.
  * **`admin`** accounts have unrestricted access to both **Production** (`finance_tracker.db`) and **Demo** (`finance_tracker_demo.db`) environments. Standard **`user`** accounts follow the admin-configurable `user_env_access` setting (`both`, `prod_only`, or `demo_only`).
* **Encryption at Rest:** Database files (`SQLCipher 4` AES-256) and backup archives (`Fernet` AES-128-CBC + HMAC-SHA256) rely on **Windows DPAPI**-protected keys stored in `%LOCALAPPDATA%\BudgetApp\`.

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
| **Your account role does not have permission to access this environment.** | A `user` role account attempted to sign in to an environment restricted by `user_env_access`. | Select a permitted environment or ask an `admin` to update `user_env_access`. |
| **Password must be at least 8 characters long.** | Password length is under 8 characters during registration or password change. | Enter a password containing at least 8 characters. |
| **New password must be different from the current password.** | The new password matches the existing password in **Change Password**. | Choose a distinct new password. |
| **Current password is incorrect.** | Existing password verification failed in **Change Password**. | Re-enter your current active password accurately. |

## 5. Auto-Generated Release & Schema Snapshot

<!-- AUTO-GEN:START -->

# Auto-Generated Schema & Validation Reference

_Applies to **ClearLedger v3.0.0** · Generated from `core/schema.py` and `locales/*.json` (`en`, `ja`) on 2026-12-31 12:55._

---

## 1. Database & UI Table Schemas

### `EXPENSE_SCHEMA`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `expense_id` | `INTEGER` | Yes | — | — | — | — |
| `date` | `DATE` | — | Yes | Yes | — | — |
| `details` | `TEXT` | — | — | Yes | — | Yes |
| `invoice` | `TEXT` | — | — | Yes | — | — |
| `amount` | `TEXT` | — | Yes | Yes | — | — |
| `category_id` | `INTEGER` | — | Yes | Yes | Yes | — |
| `company_id` | `INTEGER` | — | Yes | Yes | Yes | — |
| `tax_code_id` | `INTEGER` | — | — | — | Yes | — |
| `comments` | `TEXT` | — | — | Yes | — | Yes |

### `INCOME_SCHEMA`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `income_id` | `INTEGER` | Yes | — | — | — | — |
| `date` | `DATE` | — | Yes | Yes | — | — |
| `details` | `TEXT` | — | — | Yes | — | Yes |
| `invoice` | `TEXT` | — | — | Yes | — | — |
| `amount` | `TEXT` | — | Yes | Yes | — | — |
| `category_id` | `INTEGER` | — | Yes | Yes | Yes | — |
| `company_id` | `INTEGER` | — | Yes | Yes | Yes | — |
| `tax_code_id` | `INTEGER` | — | — | — | Yes | — |
| `comments` | `TEXT` | — | — | Yes | — | Yes |

### `ANALYSIS_SCHEMA`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `analysis_id` | `INTEGER` | Yes | — | — | — | — |
| `period` | `TEXT` | — | Yes | Yes | — | — |
| `total_expenses` | `REAL` | — | — | — | — | — |
| `total_income` | `REAL` | — | — | — | — | — |
| `net_balance` | `REAL` | — | — | — | — | — |
| `notes` | `TEXT` | — | — | Yes | — | — |

### `category_schema`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `category_id` | `INTEGER` | Yes | — | — | — | — |
| `name` | `TEXT` | — | Yes | Yes | — | Yes |
| `type` | `TEXT` | — | Yes | Yes | Yes | — |

### `company_tax_schema`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `company_id` | `INTEGER` | — | — | — | — | — |
| `name` | `TEXT` | — | Yes | Yes | — | Yes |
| `type` | `TEXT` | — | Yes | Yes | Yes | — |
| `comments_company` | `TEXT` | — | — | Yes | — | Yes |
| `tax_code_id` | `INTEGER` | Yes | — | — | — | — |
| `tax_code` | `TEXT` | — | — | Yes | — | — |
| `year` | `INTEGER` | — | — | Yes | — | — |
| `comments_tax` | `TEXT` | — | — | Yes | — | Yes |

### `user_schema`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `user_id` | `INTEGER` | Yes | — | — | — | — |
| `username` | `TEXT` | — | Yes | Yes | — | — |
| `role` | `TEXT` | — | Yes | Yes | — | — |
| `created_at` | `TEXT` | — | — | — | — | — |

### `user_setting_schema`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `user_id` | `INTEGER` | — | Yes | Yes | Yes | — |
| `key` | `TEXT` | — | Yes | Yes | — | — |
| `value` | `TEXT` | — | Yes | Yes | — | — |
| `updated_at` | `TEXT` | — | — | — | — | — |

### `currency_schema`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `currency_id` | `INTEGER` | Yes | — | — | — | — |
| `currency_code` | `TEXT` | — | Yes | Yes | — | — |
| `currency_name` | `TEXT` | — | Yes | Yes | — | — |
| `symbol` | `TEXT` | — | Yes | Yes | — | — |
| `decimal_separator` | `TEXT` | — | Yes | Yes | — | — |
| `thousand_separator` | `TEXT` | — | Yes | Yes | — | — |
| `decimal_places` | `INTEGER` | — | Yes | Yes | — | — |
| `updated_at` | `TEXT` | — | — | — | — | — |

### `ANOMALIES_SCHEMA`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `date` | `DATE` | — | — | — | — | — |
| `type` | `TEXT` | — | — | — | Yes | — |
| `category_id` | `INTEGER` | — | — | — | Yes | — |
| `company_id` | `INTEGER` | — | — | — | Yes | — |
| `insight` | `TEXT` | — | — | — | — | — |
| `amount` | `AMOUNT` | — | — | — | — | — |
| `avg_amount` | `AMOUNT` | — | — | — | — | — |

### `VENDOR_AUDIT_SCHEMA`

| Column (`name`) | Type | Primary | Required | Editable | Foreign Key | Translatable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `company_id` | `INTEGER` | — | — | — | Yes | — |
| `type` | `TEXT` | — | — | — | Yes | — |
| `total_transactions` | `INTEGER` | — | — | — | — | — |
| `amount` | `AMOUNT` | — | — | — | — | — |
| `last_active` | `DATE` | — | — | — | — | — |
| `days_ago` | `TEXT` | — | — | — | — | — |
| `status_summary` | `TEXT` | — | — | — | — | — |

---

## 2. User Error, Warning & Validation Messages (`locales/*.json`)

| Translation Key | Message (`en`) | Message (`ja`) |
| :--- | :--- | :--- |
| `auth.err_current_password_invalid` | Current password is incorrect. | 現在のパスワードが正しくありません。 |
| `auth.err_generic` | Authentication error occurred. Please try again. | — |
| `auth.err_invalid_credentials` | Invalid username or password. | ユーザー名またはパスワードが正しくありません。 |
| `auth.err_password_too_short` | Password must be at least 8 characters long. | — |
| `auth.err_same_password` | New password must be different from the current password. | — |
| `auth.err_username_too_short` | Username must be at least 2 characters long. | — |
| `dialogs.duplicate_title` | Duplicate Detected | 重複の検出 |
| `dialogs.error_title` | Error | エラー |
| `dialogs.export_error_title` | Export Error | エクスポートエラー |
| `dialogs.invalid_file_type_title` | Invalid File Type | 無効なファイル形式 |
| `dialogs.save_error_title` | Save Error | 保存エラー |
| `dialogs.warning_title` | Warning | 警告 |
| `messages.amount_invalid` | Amount must be a valid number. | 金額は有効な数値である必要があります。 |
| `messages.amount_required` | Amount is required. | 金額は必須です。 |
| `messages.category_type_error` | Category {id} is used in {count} {table} rows but was changed to {new_type}. | カテゴリ {id} は {table} の {count} 件の行で使用されていますが、{new_type} に変更されました。 |
| `messages.category_type_warning` | Category {id} is used in both EXPENSES and INCOME. Changing type to {new_type} may hide or invalidate rows. | カテゴリ {id} は EXPENSES と INCOME の両方で使用されています。{new_type} に変更すると行が非表示または無効になる可能性があります。 |
| `messages.company_type_error` | Company {id} is used in {count} {table} rows but was changed to {new_type}. | 会社 {id} は {table} の {count} 件の行で使用されていますが、{new_type} に変更されました。 |
| `messages.company_type_warning` | Company {id} is used in both EXPENSES and INCOME. Changing type to {new_type} may hide or invalidate rows. | 会社 {id} は EXPENSES と INCOME の両方で使用されています。{new_type} に変更すると行が非表示または無効になる可能性があります。 |
| `messages.crud_delete_error` | Failed to delete record. | レコードの削除に失敗しました。 |
| `messages.crud_insert_error` | Failed to add record. | レコードの追加に失敗しました。 |
| `messages.crud_update_error` | Failed to update record. | レコードの更新に失敗しました。 |
| `messages.date_invalid_format` | Invalid date format (YYYY-MM-DD required). | 日付の形式が無効です（YYYY-MM-DD形式で入力してください）。 |
| `messages.date_required` | Date is required. | 日付は必須です。 |
| `messages.duplicate_confirmation` | Duplicate records detected.  Conflicting rows: {details}  Proceed with save? | 重複レコードが検出されました。  競合する行： {details}  このまま保存しますか？ |
| `messages.duplicate_warning` | This entry appears to be a duplicate of an existing record. | この項目は既存のレコードと重複している可能性があります。 |
| `messages.edit_translation_global_warning` | ⚠ This is a shared dictionary item (Category / Company). Updating this translation changes how it displays across all transactions. | ⚠ これは共有辞書項目（カテゴリ / 会社）です。この翻訳を更新すると、すべての取引の表示に反映されます。 |
| `messages.error_load_view` | Failed to load view. | ビューの読み込みに失敗しました。 |
| `messages.error_save` | Could not save changes. | 変更を保存できませんでした。 |
| `messages.error_unknown` | An unexpected error occurred. | 予期しないエラーが発生しました。 |
| `messages.export_csv_error` | Error exporting to CSV: {error} | CSVへのエクスポート中にエラーが発生しました： {error} |
| `messages.export_pdf_error` | Error exporting to PDF: {error} | PDFへのエクスポート中にエラーが発生しました： {error} |
| `messages.export_unexpected_error` | Error during export: {error} | エクスポート中にエラーが発生しました： {error} |
| `messages.invalid_file_type` | Please choose CSV or PDF. | CSVまたはPDFファイルを選択してください。 |
| `messages.pref_load_error` | Could not load user preferences. | ユーザー設定を読み込めませんでした。 |
| `messages.save_error` | Failed to save file: {error} | ファイルの保存に失敗しました： {error} |
| `messages.save_partial` | {ok} saved, {fail} failed due to validation. | — |
| `messages.table_errors` | There are {count} errors in the table. | テーブル内に {count} 件のエラーがあります。 |
| `messages.table_warnings` | There are {count} warnings in the table. | テーブル内に {count} 件の警告があります。 |
| `messages.tax_duplicate` | Duplicate tax code for this company and year. | この会社と年度の税区分コードが重複しています。 |
| `messages.tax_required` | Tax code is required. | 税区分コードは必須です。 |
| `messages.tax_year_invalid` | Year must be a valid integer. | 年度は有効な整数である必要があります。 |
| `messages.tax_year_range` | Year must be between 1900 and 2100. | — |
| `messages.validation_errors` | Cannot save due to the following errors:  {details} | 以下のエラーがあるため保存できません：  {details} |
| `messages.validation_internal_error` | Internal error during validation. | 検証中に内部エラーが発生しました。 |
| `messages.validation_invalid_date` | Please enter a valid date. | 有効な日付を入力してください。 |
| `messages.validation_invalid_number` | Please enter a valid number. | 有効な数値を入力してください。 |
| `messages.validation_required` | This field is required. | この項目は必須です。 |
| `messages.validation_warnings` | The following issues require confirmation:  {details}  Do you want to continue? | 以下の項目について確認が必要です：  {details}  続行しますか？ |
| `notifications.all_save_failed` | ❌ All changes failed to save. | ❌ すべての変更の保存に失敗しました。 |
| `notifications.reload_failed` | ❌ Failed to reload data | ❌ データの再読み込みに失敗しました |
| `notifications.validation_complete_summary` | Validation complete — {errors} errors, {warnings} warnings. | 検証完了 — エラー {errors} 件、警告 {warnings} 件 |

<!-- AUTO-GEN:END -->
