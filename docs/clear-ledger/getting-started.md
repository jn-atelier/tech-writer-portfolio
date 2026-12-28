# ClearLedger — Getting Started

This guide walks you through installing **ClearLedger v3**, creating your administrator account on first launch, and navigating the workspace.

## 1. Installation & Launch

### Prerequisites

- **Python 3.12+** (Windows recommended for DPAPI key protection)
- Virtual environment (`venv`) with dependencies from `requirements.txt`

### Running from Source

1. Clone the repository and open the project directory:

    ```bash
    git clone https://github.com
    cd modern-finance-manager
    ```

2. Create and activate a virtual environment, then install dependencies:

    ```bash
    python -m venv .venv
    # Windows (PowerShell):
    .venv\Scripts\Activate.ps1
    # Windows (Git Bash):
    source .venv/Scripts/activate

    pip install -r requirements.txt
    ```

3. Start the application:

    ```bash
    python main.py
    ```

!!! info "Automatic Database Encryption"
    On first launch, ClearLedger automatically initializes an **AES-256 encrypted SQLCipher database** (`database/finance_tracker.db`) and stores your DPAPI-protected encryption keys in `%LOCALAPPDATA%\BudgetApp\`.

## 2. First-Run Admin Setup & Authentication

When launching ClearLedger with a fresh database:

1. The **Create Account** dialog opens automatically with the username pre-filled as **`admin`**.
2. Enter a strong password (minimum **8 characters**, no leading or trailing spaces) and confirm it.
3. Click **Create Account**. The first registered account is automatically assigned the **`admin`** role and seeded with default preferences matching your system locale.

!!! tip "Adding Additional Users"
    To create a second household or team account, either click **Need an account? Register** on the login screen (which creates a **`user`** role account) or add a user row in **Admin → Users** (the new user will be prompted to set their own password on first sign-in).

## 3. Initial Workspace Configuration

After signing in, configure your personal defaults in **Preferences**:

1. Click **Preferences** in the top navigation bar.
2. Choose your **Default Currency** (`JPY`, `PLN`, `USD`, `EUR`, or custom currencies added in Admin).
3. Select your interface **Language** (`English` or `日本語`).
4. Set your **Primary Database Language** (the canonical language stored in main text columns).
5. Select your **Default Startup View** and click **Save Preferences**.

!!! tip "Set Up Categories & Companies First"
    Before adding transactions, open **Admin** to define your **Categories** (`expense`, `income`, `both`, or `analysis`) and **Companies** along with their **Tax Codes**.

## 4. Core Navigation

The top navigation bar provides instant access to five modules:

- **Expenses** — record, edit, duplicate, filter, and export outgoing transactions.
- **Income** — record, edit, duplicate, filter, and export incoming payments.
- **Admin** — manage **Categories**, **Companies** (with Tax Codes), **Users**, **User Settings**, and **Currencies**, plus diagnostic tools (**Validation Center** and **Log Viewer**).
- **Analysis** — explore read-only KPI cards, interactive charts, monthly summary tables, anomaly alerts, and payee insights.
- **Preferences** — manage your currency, language, startup view, and account password (**Change Password…**).

## 5. Next Steps

- [**System Overview**](index.md) — detailed tour of the ClearLedger interface, toolbars, and localization features.
- [**How-To Guides**](how-to/index.md) — step-by-step instructions for daily workflows.
- [**Technical Reference**](reference.md) — complete field schemas, validation rules, shortcuts, and error codes.
