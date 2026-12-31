# How to View & Analyze Reports

This guide explains how to explore visual dashboards, monthly breakdown tables, anomaly alerts, and payee statistics in the **Analysis** view of **ClearLedger v3**.

## Purpose

Review aggregated income, expenses, net balance trends, budget adherence, and vendor activity in a read-only analytical workspace.

## Preconditions

* You have recorded transactions in **Expenses** and/or **Income**.
* Click **Analysis** in the top navigation bar.

## 1. Dashboard (KPIs & Interactive Charts)

1. Select **Dashboard** in the left sidebar of the **Analysis** view.
2. Review the three top KPI cards (**Income**, **Expenses**, and **Balance**) formatted in your active currency.
3. Hover over slices in the **Expenses Structure** donut chart or data points in the **Balance Trend** line chart to inspect exact values and percentages.
4. Click the expand icon (`↗`) in the top-right corner of either chart card to open the chart in a resizable **Detached Chart Window** with an interactive category breakdown table or full historical timeline.

    ![Analysis Dashboard with KPIs and Charts](../../assets/images/clear-ledger/overview-analysis.png)

## 2. Monthly Summary Tables

1. Select **Tables** in the left sidebar to switch between three tabbed monthly matrices:
    * **Income Breakdown** — monthly totals per income stream plus grand totals.
    * **Expenses by Category** — monthly spending per category with red highlighting (`#FEF2F2`) whenever spending exceeds a category budget.
    * **Monthly Balance Summary** — monthly income, expenses, net surplus/deficit badge, and running cumulative balance.
2. Scroll horizontally across months while the first label column remains frozen on the left for easy reading.

    ![Monthly Summary Tables](../../assets/images/clear-ledger/analysis-monthly-tables.png)

## 3. Financial Audit (Anomaly Detection)

1. Select **Financial Audit** in the left sidebar.
2. Review the top outlier KPI cards (**Total Anomalies**, **Unusual Frequency**, and **Highest Outlier** multiplier).
3. Inspect the read-only audit grid for flagged transactions:
    * **Spending Spike** — expense exceeding `2.5x` the category's historical average.
    * **Budget Exceeded** — category monthly total exceeding its configured budget.
    * **Income Drop** — income entry falling below `40%` of the category's historical average.
4. Click **Show Filters** (`Ctrl+F`) to filter alerts by date range, category, company, or alert type.

    ![Financial Audit Anomaly Alerts](../../assets/images/clear-ledger/analysis-financial-audit.png)

## 4. Payee Insights

1. Select **Payee Insights** in the left sidebar.
2. Review top summary cards for **Total Payees**, **Top Expense Spot**, and **Top Income Source**.
3. Inspect the table for each company's relationship direction (`expense`, `income`, or `both`), total transaction count, cumulative money flow, last interaction date, and activity status (`Regular Location`, `Two-way Cashflow`, `Occasional Visit`, `Inactive / Dormant`).

    ![Payee Insights Overview](../../assets/images/clear-ledger/analysis-payee-insights.png)

## Expected Result

* All charts, KPI cards, and audit tables update automatically whenever you switch to **Analysis** or change your active UI language (`English` / `日本語`).
