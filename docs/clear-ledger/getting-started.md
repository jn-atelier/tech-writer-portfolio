# ClearLedger — Getting Started

This guide walks you through installing **ClearLedger**, creating your administrator account on first launch, switching between **Production** and **Demo** environments, and navigating the workspace.

## 1. Installation & Launch

### System Requirements

- **Operating System:** Windows 10 / Windows 11 (recommended for native Windows DPAPI encryption key protection)
- **Local Storage:** ~150 MB of free disk space for the application and offline EN/JA neural translation models

### Installing & Starting ClearLedger

1. Download and install **ClearLedger** from the official release package (Microsoft Store distribution planned).
2. Launch **ClearLedger** from the Windows Start menu or desktop shortcut.

!!! info "Automatic Database Encryption"
    On first launch, ClearLedger automatically initializes an **AES-256 encrypted SQLCipher database** (`finance_tracker.db`) and stores your DPAPI-protected encryption keys in `%LOCALAPPDATA%\BudgetApp\`.

## 2. First-Run Admin Setup & Authentication

When launching ClearLedger with a fresh database:

1. Select the target **Environment** at the top of the sign-in card (**Production** or **Demo (Sample Data)**).
2. If the selected database has no accounts yet, the **Create Account** dialog opens automatically with the username pre-filled as **`admin`**.
3. Enter a strong password (minimum **8 characters**, no leading or trailing spaces) and confirm it.
4. Click **Create Account**. The first registered account is automatically assigned the **`admin`** role and seeded with default preferences matching your system locale.

![Sign-In Screen with Environment Switcher](../assets/images/clear-ledger/auth-login-env-switcher.png)

!!! tip "Adding Additional Users"
    To create a second household or team account, either click **Need an account? Register** on the login screen (which creates a **`user`** role account) or add a user row in **Admin → Users** (the new user will be prompted to set their own password on first sign-in).

## 3. Isolated Demo Environment (Sample Data)

ClearLedger includes an isolated, AES-256 encrypted **Demo** database (`finance_tracker_demo.db`) so you can explore features and test workflows safely without touching your production financial records.

### Signing In to Demo Mode

1. Open **ClearLedger** and select **Demo (Sample Data)** from the **Environment** dropdown on the sign-in screen.
2. Sign in with one of the pre-seeded demo accounts:

    - **Administrator (English UI):** `admin` / `DemoAdmin123!`
    - **Standard User (Japanese UI):** `demo_user` / `DemoUser123!`

??? note "For Evaluators: Resetting or Launching Demo Mode via CLI"
    If you are evaluating ClearLedger from a local build environment, you can regenerate the bilingual (`EN` / `JA`) demo dataset or launch directly into Demo mode from the terminal:

    ```bash
    python scripts/seed_demo_db.py --reset
    python main.py --demo
    ```

!!! note "Visual Demo Indicator"
    Whenever the **Demo** environment is active, ClearLedger displays `ClearLedger [DEMO]` in the window title and an amber **`DEMO`** badge next to your username in the top navigation bar.

![Demo Mode Header Badge](../assets/images/clear-ledger/auth-demo-mode-header.png)

## 4. Initial Workspace Configuration

After signing in, configure your personal defaults in **Preferences**:

1. Click **Preferences** in the top navigation bar.
2. Choose your **Default Currency** (`JPY`, `PLN`, `USD`, `EUR`, or custom currencies added in Admin).
3. Select your interface **Language** (`English` or `日本語`).
4. Set your **Primary Database Language** (the canonical language stored in main text columns).
5. Select your **Default Startup View** and click **Save Preferences**.

![Preferences Overview](../assets/images/clear-ledger/overview-preferences.png)

!!! tip "Set Up Categories & Companies First"
    Before adding transactions, open **Admin** to define your **Categories** (`expense`, `income`, `both`, or `analysis`) and **Companies** along with their **Tax Codes**.

## 5. Core Navigation

The top navigation bar provides instant access to five modules:

- **Expenses** — record, edit, duplicate, filter, and export outgoing transactions.
- **Income** — record, edit, duplicate, filter, and export incoming payments.
- **Admin** — manage **Categories**, **Companies** (with Tax Codes), **Users**, **User Settings**, and **Currencies**, plus diagnostic tools (**Validation Center** and **Log Viewer**).
- **Analysis** — explore read-only KPI cards, interactive charts, monthly summary tables, anomaly alerts, and payee insights.
- **Preferences** — manage your currency, language, startup view, and account password (**Change Password…**).

## 6. Next Steps

- [**System Overview**](index.md) — detailed tour of the ClearLedger interface, toolbars, and localization features.
- [**How-To Guides**](how-to/index.md) — step-by-step instructions for daily workflows.
- [**Technical Reference**](reference.md) — complete field schemas, validation rules, shortcuts, and error codes.
