# ClearLedger — System Architecture (v3)

This page describes the technical architecture of **ClearLedger**, covering its layered Python/PyQt6 structure, Single-ID bilingual localization model, isolated **Production / Demo** environments, and enterprise-grade local security.

## Product Evolution (Excel → v1 → v2 → v3)

ClearLedger evolved across four distinct iterations as functional, localization, and security requirements grew:

| Stage | Stack & Architecture | Key Limitations Solved |
| :--- | :--- | :--- |
| **Prototype (v0)** | **Microsoft Excel** | Initial personal budget tracker; hit hard limits with relational lookups, multi-currency rules, and cross-table validation. |
| **v1 (Desktop MVP)** | **Python + Tkinter (`ttk`) + SQLite** | Introduced a relational SQLite database and basic CRUD forms, but lacked rich inline table editing, multi-column filtering, and modern styling. |
| **v2 (Reactive UI)** | **Python + PyQt6 + SQLite** | Migrated to `QAbstractTableModel` / `QSortFilterProxyModel`, modular mixins, custom delegates, Matplotlib dashboards, and side-by-side EN/JP columns. |
| **v3 (Enterprise Local-First)** | **Python 3.12 + PyQt6 + SQLCipher (AES-256) + Argon2id** | Replaced dual-language columns with **Single-ID Translation Memory**, added multi-user **RBAC authentication**, **Windows DPAPI** key protection, **AES-256** database encryption at rest, and isolated **Production / Demo** database environments. |

## 1. Layered Architecture Overview

ClearLedger is built as a local-first desktop application in **Python 3.12+** and **PyQt6**, organized into five decoupled layers:

```text
ClearLedger/
├── core/
│   ├── security/           # Argon2id password hashing, DPAPI + Fernet + SQLCipher keys, RBAC session
│   ├── localization/       # JSON UI i18n loader & background Argos Translate service
│   ├── validation/         # Schema-aware RowValidator, ChangesValidator & SanityChecker
│   ├── exporter.py         # Unified CSV (UTF-8 BOM) & PDF (NotoSansJP) export engine
│   ├── fk_maps.py          # Foreign-key lookup & company-to-tax-code mapping
│   ├── formatting.py       # Locale-aware currency formatting & transaction fingerprinting
│   └── schema.py           # Declarative column definitions for operational and admin tables
├── data/
│   ├── api/                # User preference persistence API
│   ├── cache/              # In-memory lookup caches (categories, companies, currencies, tax, users)
│   └── crud/               # Parameterized SQLite/SQLCipher repositories
├── database/
│   ├── database_manager.py # Connection lifecycle, WAL mode, runtime env switching, encrypted backups & restore
│   ├── db_config.py        # Multi-environment (prod/demo) SQLCipher driver setup & plaintext migration
│   └── setup.py            # V3 relational schema creation & initial currency seeding
├── scripts/
│   ├── generate_docs.py    # AST schema, multi-locale & release-please SemVer documentation sync
│   └── seed_demo_db.py     # Bilingual (EN/JA) encrypted demo database generator
├── ui/
│   ├── table/              # GenericTableModel, TableModelPresenter, sort/validation helpers, TableView
│   ├── table_mixins/       # Modular mixins (clipboard, delegates, export, filters, pagination, reload, reset, save)
│   ├── delegates/          # Custom cell editors (calendar date picker, live currency input, searchable FK dropdowns)
│   ├── dialogs/            # Login/Setup (with env switcher), Change Password, Translation Editor, Validation Center dialogs
│   └── widgets/            # Custom flat calendar, date range picker, animated notifications
└── views/
    ├── shell/              # AppShell main window, top navigation bar, DEMO badge & cache sync
    ├── admin/              # Metadata management & diagnostic tools (Validation Center, Log Viewer)
    ├── analysis/           # KPI dashboard, Matplotlib charts, audit tables & controller
    ├── log_viewer/         # Threaded log viewer with level, category & date-range filtering
    └── preferences/        # Per-user settings & self-service password management
```

## 2. Single-ID Bilingual Localization Model

In **v3**, ClearLedger replaced legacy dual-language columns (`Description (EN)` / `説明 (日本語)`) with a normalized **Single-ID localization architecture**:

* **Canonical Storage:** Operational tables (`expense`, `income`) and reference dictionaries (`category`, `company`, `company_tax_code`) store a single canonical text value per field alongside a user-configured **Primary Database Language** (`db_primary_lang`).
* **Translation Memory (`translation` table):** Secondary-language translations are stored in a dedicated table keyed by `(entity_type, entity_id, field_name, target_lang)` with SHA-256 `source_hash` tracking and an `is_manual` flag.
* **Non-Blocking Offline Translation:** When a record lacks a translation in the active UI language (`en` or `ja`), `TranslationService` checks the in-memory Translation Memory cache first and, if needed, dispatches an offline neural translation request to a persistent **Argos Translate** worker subprocess without blocking the PyQt6 UI thread.
* **Manual Overrides & Secondary-Language Editing:**
  * Right-clicking any translatable cell or foreign-key reference opens the **Edit Translations (EN / JA)** dialog to save manual translations (`is_manual = 1`), which are preserved across automatic invalidations.
  * Editing a cell while viewing the app in a secondary UI language queues the edit in `_pending_translations` and saves it as a manual translation without overwriting the canonical source column.

## 3. Environment Isolation & Security Architecture

ClearLedger implements defense-in-depth protection and strict runtime isolation between production and demonstration datasets:

* **Isolated Production & Demo Environments:**
  * **`Production` (`prod`):** Connects to `database/finance_tracker.db` with encrypted snapshots stored in `database/backups/`.
  * **`Demo` (`demo`):** Connects to `database/finance_tracker_demo.db` with isolated snapshots stored in `database/backups_demo/`. Switching environments in `LoginDialog` closes the active SQLCipher WAL connection, rebinds `TranslationService`, and forces a full dictionary and foreign-key cache refresh (`refresh_*_cache` + `load_fk_maps(..., force=True)`) to prevent cross-environment ID mismatches.
* **Full Database Encryption at Rest (`SQLCipher 4`):** Both database files are encrypted using **AES-256** (`PRAGMA key`). On startup, `ensure_database_encrypted()` detects any unencrypted SQLite header (`SQLite format 3\x00`), creates a safety backup, and migrates the database in-place via `sqlcipher_export`.
* **OS-Bound Key Management (`Windows DPAPI`):** The 256-bit database encryption key (`.db.key`) and backup encryption key (`.backup.key`) are stored outside the application repository in `%LOCALAPPDATA%\BudgetApp\` and encrypted using **Windows DPAPI** (`CryptProtectData`), binding key decryption to the active Windows user profile.
* **Double-Encrypted Automated Backups:** Every database commit and application startup/shutdown triggers `DatabaseManager.auto_backup()`, creating an encrypted SQLCipher snapshot wrapped in **Fernet** (`AES-128-CBC + HMAC-SHA256`) with automatic retention pruning (latest 30 backups per environment).
* **Authentication & Environment RBAC:**
  * Passwords are hashed using **Argon2id** (`time_cost=3`, `memory_cost=65536`, `parallelism=4`) with automatic parameter rehash upgrades (`needs_rehash`).
  * First-run launches open the **Admin Setup Wizard** rather than relying on hardcoded default credentials.
  * Role-based access control separates **`admin`** users (unrestricted access to both `Production` and `Demo` environments, user accounts, global settings, and system logs) from **`user`** accounts (governed by the admin-configurable `user_env_access` setting: `both`, `prod_only`, or `demo_only`).
