# Nigeria FMCG Commercial, Margin & Working Capital Analytics (H1 2026)


## Business Problem

Commercial finance and supply chain leaders in Nigerian FMCG operations must balance top-line revenue growth against gross margin erosion, SKU stockouts, and working capital tied up in overdue distributor receivables (Days Sales Outstanding > 30 days). 

This end-to-end project analyzes 2,500 regional transactions across Lagos, Abuja, Port Harcourt, and Kano to pinpoint profit drivers, credit exposure, and July 2026 inventory demand.

## Headline KPIs (H1 2026)

* Net Revenue: ₦2.94 Billion

* Gross Profit: ₦595.9 Million

* Average Gross Margin: 23.76%

* Average Days Sales Outstanding (DSO): 39.8 Days


## Tech Stack & Analytical Workflow

* Data Cleaning & Financial Feature Engineering: Python (pandas, numpy) — standardized missing trade discounts, corrected negative stock anomalies, and engineered unit economics (Net Revenue, COGS, Gross Margin %, and Overdue Receivables Flag).

* Analytical Querying: SQL (DuckDB) — aggregated regional P&L performance, DSO exposure by distributor tier, and SKU-level stockout alerts.

* Predictive Demand Forecasting: Python (scikit-learn Linear Regression) — generated July 2026 SKU unit demand forecasts and 20% safety-stock buffers.

* Executive BI Dashboard: Google Looker Studio — built an interactive KPI scorecard, monthly revenue vs. gross profit trend line, regional breakdown, and overdue receivables tracker.


## Live Interactive Dashboard

* [View Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/926b7e9a-1445-4e24-8094-b9c77fbe6693) 


## Key Business Recommendations

* Tighten Distributor Credit Controls: Overdue receivables (>30 days) drive an average DSO of nearly 40 days. Enforcing stricter credit limits and early-payment incentives on Key Distributors and Wholesalers will unlock trapped working capital without slowing Modern Trade turnover.

* Protect High-Margin SKUs from Stockouts: Pairing SKU gross margin visibility with regression-based safety-stock targets prevents revenue loss on fast-moving staples like Devon Kings Oil 5L and Peak Milk while avoiding excess cash locked in slower-moving items.
