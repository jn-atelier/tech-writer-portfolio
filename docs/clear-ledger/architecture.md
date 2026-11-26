# ClearLedger — Architecture & Roadmap

This page outlines the high-level technical architecture of **ClearLedger** and documents key structural improvements planned for the upcoming **v3** release.

---

## 1. Current Architecture (v2)

* **Frontend / UI:** Desktop GUI built in Python using **Qt (PyQt / PySide)** with custom QSS styling for low-contrast, eye-friendly ergonomics.
* **Data Storage:** Local relational database (**SQLite**) keeping all financial records offline on the user's machine.
* **Bilingual Model (Legacy):** Dual-column schema storing English and Japanese labels side-by-side (`Description (EN)` / `説明 (日本語)`).

---

## 2. Planned Refactoring for v3 (Localization & UI Simplification)

### Problem Statement
Displaying dual-language columns simultaneously in operational tables creates visual clutter, increases horizontal scrolling, and limits scalability to additional languages.

### Planned Solution (Single-ID Localization)
In **ClearLedger v3**, the database and UI will migrate to a unified **Single-ID localization model**:

* **Cleaner Table Schema:** Operational tables (**Expenses** and **Income**) will display a single set of columns (`Description`, `Category`, `Company`) instead of duplicated bilingual columns.
* **Centralized Language Control:** Switching the language in **Preferences** will dynamically render system labels and mapped metadata in the selected language.
* **Database Migration:** Existing dual-language records will be migrated into normalized reference tables linked by a single `ID`, supporting both automated translation libraries and manual user overrides.
* **Admin Environment Switcher:** A built-in database switcher in the **Admin** view will allow seamless toggling between production and test/demo databases without modifying source code.
