Adventure Works (Power BI)
==========================

Power BI sales analytics project based on the public Adventure Works dataset (Kaggle).
This repository contains the report project (PBIX + sources) and a small icon library used in the report.

Folders
-------

- ``Adventure Works Project/`` — the report project:
  
  - ``pbix/AdventureWorks.pbix`` — final Power BI file
  - ``data/`` — cleaned Excel/CSV sources used by the model
  - ``assets/`` — screenshots for the README

- ``Icon Library/`` — SVG/PNG icons used in the report. Free to use (MIT). See ``Icon Library/README-ICONS.rst``.

Report Highlights
-----------------

- Dynamic navigation menu (page-aware)
- Slicer reset button
- Q&A visual for natural language queries
- Modern AI visuals (e.g., decomposition tree)
- Custom tooltips for KPIs and main visuals
- View-switch buttons (e.g., Trend/Region, Topline/Spread/Driver)

Global Slicers
--------------

- **Product Category**
- **Region**
- **Year/Month**

Report Pages
------------

*Note:* Several visuals (KPIs and key charts) include **custom tooltips** for extra context.

1. **Overview**

   - **KPIs:** Total Sales, Total Quantity, Profit Margin %
   - **View Toggle (Trend / Region):**

     - **Trend:** Sales YTD (Area) + Total Sales (Line) over time
     - **Region:** Total Sales by Region (Bar)

2. **Sales Performance**

   - **KPIs:** Trailing 12-Month Sales, MoM Growth %, Average Order Value
   - **View Toggle (Topline / Spread / Driver):**

     - **Topline:** Sales by Salesperson (Bar)
     - **Spread:** Heatmap Matrix — Years→Months on rows; Region Groups→Regions on columns; value = Total Sales
     - **Driver:** Decomposition Tree (drivers of Total Sales)

3. **Product Insights**

   - **KPIs:** Best-Seller (context-aware), Median Sales, Active SKUs
   - **View Toggle (Profit Leaders / Profit Scatter / Rank Drift):**

     - **Profit Leaders:** Top 20 products by Profit
     - **Profit Scatter:** Scatter/Bubble — X = Sales, Y = Profit, Size = Qty, Color = Category, with Play Axis (year)
     - **Rank Drift:** Ribbon chart tracking top 5 profitable SKUs across months

Quick Start
-----------

1. Open ``Adventure Works Project/pbix/AdventureWorks.pbix`` in **Power BI Desktop**.
2. If prompted, confirm data source paths under ``Adventure Works Project/data/``.
3. Refresh to validate data and visuals.

Screenshots
------------

Overview
~~~~~~~~

.. figure:: Adventure%20Works%20Project/assets/overview_1.png
   :alt: Overview page — KPI panel (Total Sales, Total Quantity, Profit Margin %)
   :width: 900px

   Overview — KPI panel with custom tooltips.

----

.. figure:: Adventure%20Works%20Project/assets/overview_2.png
   :alt: Overview page — Trend vs Region toggle
   :width: 900px

   Overview — view toggle between **Trend** (Sales YTD + Total Sales over time) and **Region** (Sales by Region).

----

Sales Performance
~~~~~~~~~~~~~~~~~

.. figure:: Adventure%20Works%20Project/assets/sales_performance_1.png
   :alt: Sales Performance — T12M Sales, MoM Growth %, AOV KPIs
   :width: 900px

   Sales Performance — KPIs with custom tooltips (T12M, MoM %, AOV).

----

.. figure:: Adventure%20Works%20Project/assets/sales_performance_2.png
   :alt: Sales Performance — Topline view
   :width: 900px

   Sales Performance — **Topline**: Total Sales by Salesperson.

----

.. figure:: Adventure%20Works%20Project/assets/sales_performance_3.png
   :alt: Sales Performance — Spread and Driver views
   :width: 900px

   Sales Performance — **Spread** heatmap (Years→Months × Region Groups→Regions) and **Driver** (Decomposition Tree).

----

Product Insights
~~~~~~~~~~~~~~~~

.. figure:: Adventure%20Works%20Project/assets/product_insights_1.png
   :alt: Product Insights — Best-Seller, Median Sales, Active SKUs
   :width: 900px

   Product Insights — KPIs with context-aware tooltips.

----

.. figure:: Adventure%20Works%20Project/assets/product_insights_2.png
   :alt: Product Insights — Profit Leaders
   :width: 900px

   Product Insights — **Profit Leaders**: Top 20 products by Profit.

----

.. figure:: Adventure%20Works%20Project/assets/product_insights_3.png
   :alt: Product Insights — Profit Scatter and Rank Drift
   :width: 900px

   Product Insights — **Profit Scatter** with Play Axis and **Rank Drift** ribbon chart.

----

Navigation & Menu
~~~~~~~~~~~~~~~~~

.. figure:: Adventure%20Works%20Project/assets/menu_expanded.png
   :alt: Dynamic navigation menu (expanded)
   :width: 900px

   Dynamic, page-aware navigation menu (expanded state).

----

License
-------

This project is licensed under the MIT License - see the `LICENSE <LICENSE>`_ file for details.
