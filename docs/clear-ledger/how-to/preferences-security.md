# How to Configure Preferences & Account Security

This guide explains how to customize your personal workspace defaults (currency, UI language, database language, and startup view) and change your account password in **ClearLedger v3**.

## Purpose

Tailor number formatting, localization behavior, and personal login credentials without affecting other users on the same installation.

## Preconditions

* You are signed in and open the **Preferences** tab from the top navigation bar.

## 1. Configure Workspace & Localization Defaults

1. In **Preferences**, adjust any of the following user-scoped settings:
    * **Default Currency:** Sets the active currency symbol, thousand/decimal separators, and decimal precision (for example, `0` decimals for `JPY` or `2` decimals for `PLN`/`USD`/`EUR`).
    * **Language:** Switches all interface labels and dynamic table translations between **English** and **日本語**.
    * **Primary Database Language:** Defines the canonical language stored in main database text columns when creating new records.
    * **Default Startup View:** Selects which module (**Expenses**, **Income**, **Admin**, **Analysis**, or **Preferences**) opens automatically after sign-in.
    * **Theme & Auto-Refresh:** Configures visual styling and automatic table refresh behavior.

    ![User Preferences Settings](../../assets/images/clear-ledger/overview-preferences.png)

2. Click **Save Preferences** to persist your changes to the `user_setting` table.

## 2. Change Your Account Password

1. In **Preferences**, click **Change Password…** in the **Security** section.
2. Enter your **Current Password** to verify your identity.
3. Enter a **New Password** (minimum **8 characters**, no leading or trailing spaces, and different from your current password) and confirm it.

    ![Change Password Dialog](../../assets/images/clear-ledger/prefs-change-password.png)

4. Click **Save Password**. ClearLedger hashes the new password with **Argon2id** and updates your user record immediately.

## Expected Result

* Currency formatting, UI translations, and startup preferences apply immediately and persist across future sessions.
* Subsequent sign-ins require your updated password.
