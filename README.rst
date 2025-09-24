Adventure Works (Power BI)
==========================

Power BI sales analytics project based on the public Adventure Works dataset (Kaggle).
This repository contains the report project (PBIX + cleaned sources) and a small icon library used in the report.

Folders
-------

- ``Adventure Works Project/`` — the report project:
  
  - ``pbix/AdventureWorks.pbix`` — final Power BI file (tracked via Git LFS)
  - ``data/`` — cleaned Excel/CSV sources used by the model
  - ``assets/`` — *(optional)* screenshots for the README

- ``Icon Library/`` — SVG/PNG icons used in the report. Free to use (MIT). See ``Icon Library/README-ICONS.rst``.

Report Highlights
-----------------

- Dynamic navigation menu (page-aware)
- Slicer reset button
- Q&A visual for natural language queries
- Modern AI visuals (e.g., decomposition tree)
- Custom tooltips for KPIs
- View-switch buttons (e.g., Trend/Region, Topline/Spread/Driver)

Global Slicers
--------------

- **Product Category**
- **Region**
- **Year/Month**

Report Pages
------------

1. **Overview**

   - **KPIs:** Total Sales, Total Quantity, Profit Margin %
   - **Custom Tooltips:**
     - *Total Sales:* Top Region + amount (current context)
     - *Total Quantity:* Profit per Unit + Average Order Value
     - *Profit Margin %:* Total Profit + Total Cost
   - **View Toggle (Trend / Region):**
     - *Trend:* Sales YTD (Area) + Total Sales (Line)
     - *Region:* Total Sales by Region (Bar)

2. **Sales Performance**

   - **KPIs:** Trailing 12-Month Sales, MoM Growth %, Average Order Value
   - **Custom Tooltips:**
     - *T12M Sales:* Orders last 12 months, Avg monthly sales, 12-month trend
     - *MoM Growth %:* Latest vs Previous Month Sales + Delta (USD)
     - *AOV:* Total Orders + 12-month AOV trend
   - **View Toggle (Topline / Spread / Driver):**
     - *Topline:* Sales by Salesperson (Bar)
     - *Spread:* Heatmap Matrix (Years→Months × Region Groups→Regions; values = Total Sales)
     - *Driver:* Decomposition Tree (drivers of Total Sales)

3. **Product Insights**

   - **KPIs:** Best-Seller (context-aware), Median Sales, Active SKUs
   - **Custom Tooltips:**
     - *Best-Seller:* Sales, Profit, Profit Margin
     - *Median Sales:* Mean Sales + Median/Mean ratio
     - *Active SKUs:* Total Products + Active Share %
   - **View Toggle (Profit Leaders / Profit Scatter / Rank Drift):**
     - *Profit Leaders:* Top 20 products by Profit
     - *Profit Scatter:* X = Sales, Y = Profit, Size = Qty, Color = Category, with Play Axis (year)
     - *Rank Drift:* Ribbon chart tracking top 5 profitable SKUs over months

Quick Start
-----------

1. Open ``Adventure Works Project/pbix/AdventureWorks.pbix`` in **Power BI Desktop**.
2. If prompted, confirm data source paths under ``Adventure Works Project/data/``.
3. Refresh to validate data and visuals.

Screenshots (Optional)
----------------------

Place images under ``Adventure Works Project/assets/`` and reference them here:

.. image:: Adventure Works Project/assets/overview.png
   :alt: Overview page
   :width: 900px

.. image:: Adventure Works Project/assets/sales-performance.png
   :alt: Sales Performance page
   :width: 900px

.. image:: Adventure Works Project/assets/product-insights.png
   :alt: Product Insights page
   :width: 900px

License
-------

Code, docs, and icons are licensed under the MIT License — see the ``LICENSE`` file for details.
