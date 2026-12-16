# **Business Insights 360**

## Problem Statement
AtliQ Hardware, a rapidly growing global consumer electronics company, suffered major financial losses in its Latin America operations after opening new stores based on intuition, manual surveys, and fragmented Excel files. Because the company lacked a centralized, scalable business intelligence system to track performance across its expanding global markets, leadership struggled to identify margin leaks, forecast inaccuracies, and underperforming segments before significant losses occurred.
## Project Objective
* **Centralize Data:** Replace disconnected Excel files by integrating 4M+ records from MySQL and Excel into a single automated Power BI model.
* **Eliminate Blind Spots:** Track Net Sales, Gross Margin, and Net Profit across regions including ***Latin America*** to catch margin leaks and underperforming segments early.
* **Improve Forecast Accuracy:** Monitor Net Error and Forecast Accuracy % in Supply Chain to reduce inventory risks and prevent future financial losses.
* **Enable Self-Service Decisions:** Provide role-specific views across Finance, Sales, Marketing, Supply Chain, and Executive teams to replace guesswork with real-time data.
## Tech Stack & Key Skills
- **Power BI Desktop & Service:** Data modeling, report design, custom tooltips, page navigation, and cloud publishing.
- **DAX (Data Analysis Expressions):** Dynamic P&L statements, YoY growth, YTD/YTG metrics, and Forecast Accuracy calculations.
- **Power Query (M Language):** ETL pipeline automation, data cleaning, and multi-source transformation.
- **MySQL:** Extracting and querying large-scale relational datasets (~4M+ records).
- **Microsoft Excel:** Secondary financial data integration and metric validation.
- **Data Modeling & UI/UX:** Designed a Snowflake Schema and role-based dashboards across Finance, Sales, Marketing, Supply Chain, and Executive teams.

## Dashboard Views

### 1. Home & Navigation View
- Central landing page providing quick access to all department views, project overview, and key objectives.
<img width="1288" height="728" alt="Home-BI" src="https://github.com/user-attachments/assets/c8e8c09a-5464-41e7-92c7-c1d2032f04b0" />

### 2. Finance View
- Dynamic Profit & Loss (P&L) statement tracking Net Sales, COGS, Gross Margin, Operational Expenses, and Net Profit across fiscal years and markets.
<img width="1285" height="725" alt="Finance-BI" src="https://github.com/user-attachments/assets/4a290079-f374-41f2-b5ff-8e02d1135b94" />

### 3. Sales View
- Evaluates customer performance (top and bottom performers), Net Sales, and Gross Margin using a profitability/growth matrix.
<img width="1288" height="727" alt="Sales-Bi" src="https://github.com/user-attachments/assets/05f2f11b-75af-41bc-b7ef-91d1b017b977" />

### 4. Marketing View
- Analyzes product, segment, and category performance alongside unit economics to optimize marketing spend.
<img width="1287" height="727" alt="Marketing-BI" src="https://github.com/user-attachments/assets/604977d6-d978-40b1-9548-e477d9666e7b" />

### 5. Supply Chain View
- Tracks inventory reliability and forecasting efficiency using Forecast Accuracy %, Net Error, and Absolute Error.
<img width="1287" height="727" alt="Supply-BI" src="https://github.com/user-attachments/assets/683c50cd-04c7-424c-8d1f-31799985af77" />

### 6. Executive View
- High-level summary of revenue, gross margin, market share, and overall company performance for C-suite leadership.
<img width="1288" height="732" alt="Executive-BI" src="https://github.com/user-attachments/assets/c8e2dd03-0526-4e6c-b1f5-b7013b56e0ee" />

## Data Modeling
Built a *Snowflake Schema* connecting central fact tables (fact_sales_monthly, fact_forecast_monthly) with dimension tables (dim_customer, dim_product, dim_market, dim_date) and supplementary cost/expense tables (freight_cost, gross_price, manufacturing_cost, operational_expense).
<img width="1248" height="785" alt="Data Modelling-BI" src="https://github.com/user-attachments/assets/3147adc5-abaf-4302-bcfc-dc4eb6eeffa3" />

## Key Business Insights
- *Latin America Losses:* High operational expenses and heavy discounting eroded net profits despite growing sales volume in the region.
- *Top Revenue Drivers:* Retailers (such as Amazon and AtliQ Exclusive) generated the highest Net Sales volume, while the PC and Peripherals segments drove core revenue.
- *Forecasting Gaps:* Specific product categories showed high Net Error and low Forecast Accuracy %, leading to excess inventory holding costs and stockouts.



