# How to Export Data

This guide explains how to export filtered and customized table views to external **CSV** or **PDF** files in **ClearLedger v3**.

## Purpose

Generate clean, portable reports from **Expenses**, **Income**, **Admin**, or **Analysis** tables for accounting, backup, or external spreadsheet analysis.

## Preconditions

* The table you want to export contains at least one visible row.
* *(Optional)* Apply any desired column filters (`Ctrl+F`) and hide unneeded columns via **Columns** (`Ctrl+Shift+C`) before exporting.

## Steps

1. Click **Export** in the table action toolbar (or press `Ctrl+Shift+X`).
2. In the **Export Data** file dialog, choose the destination folder and select your preferred file format:
    * **CSV files (`*.csv`)** — exports UTF-8 with BOM (`utf-8-sig`) so Japanese and special currency characters open cleanly in Microsoft Excel.
    * **PDF files (`*.pdf`)** — renders a formatted landscape/letter table using the embedded **`NotoSansJP-Regular`** font for full English and Japanese character support.

    ![Export Data Format Dialog](../../assets/images/clear-ledger/howto-export-dialog.png)

3. Enter a file name (or keep the timestamped default `export_YYYYMMDD_HHMMSS`) and click **Save**.
4. If the target file already exists, confirm whether you want to overwrite it.
5. Confirm the **Export Successful** notification showing the saved file path.

    ![Export Successful Confirmation](../../assets/images/clear-ledger/howto-export-success.png)

## Expected Result

* ClearLedger exports **all rows matching your active filters and sort order** (across all pages, ignoring pagination limits), including **only the columns currently visible** in the table.
* Foreign key IDs (**Category**, **Company**, **Tax Code**) are automatically resolved to their localized display labels in the exported file.
