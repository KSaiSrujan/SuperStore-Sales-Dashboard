#### Sales Analytics & Forecasting Dashboard (Power BI)

#### Overview

An interactive, two-page **Power BI** business intelligence solution designed to track historical sales performance, analyze regional and product-level revenue drivers, and forecast future demand. Built to help sales and supply chain teams align inventory planning with projected customer demand. 

#### Dashboard Structure

#### Page 1: Executive Sales Performance Dashboard

* **Core KPI Cards:** Real-time summary of Total Revenue, Total Units Sold, Profit Margin %, Average Order Value (AOV), and Year-over-Year (YoY) Growth.
* **Sales Trend & Seasonality Analysis:** Time-series line and column charts tracking monthly/quarterly revenue performance against sales targets.
* **Product & Regional Breakdown:** Interactive bar/map visuals highlighting top-performing product categories, customer segments, and sales territories.
* **Dynamic Slicers:** Filter across Date/Year, Region, Product Category, and Sales Channel for instant ad-hoc analysis.

#### Page 2: Sales Forecasting & Demand Outlook

* **Predictive Sales Forecast:** Time-series forecasting visualization projecting future revenue and unit demand with upper and lower confidence intervals.
* **Actual vs. Forecast Variance:** Comparison view evaluating historical forecast accuracy to support better inventory planning and stock allocation.

#### Technical Architecture & Features

* **Data Transformation (Power Query):** Cleaned, standardized, and shaped raw transactional sales datasets, handling missing values, data types, and date hierarchies.
* **Data Modeling:** Built a Star Schema connecting the central **Sales Fact Table** with **Date, Product, Customer, and Region** dimension tables.
* **DAX Calculations:** Engineered custom DAX measures for Total Sales, YoY Growth %, Moving Averages, and Target Variance.
* **Forecasting Engine:** Leveraged Power BI’s built-in exponential smoothing forecasting models to project short- and medium-term demand trends.
* **UI/UX Design:** Styled with the Microsoft **Fluent 2** theme for clean executive readability and intuitive cross-filtering.

#### Tools & Technologies

* **Business Intelligence:** Microsoft Power BI Desktop
* **Data Modeling & Analytics:** Power Query (M), DAX, Time-Series Forecasting
* **Data Source:** Microsoft Excel / CSV Sales Dataset

#### How to Run This Project

1. Download or clone this repository to your local machine.
2. Open the .pbix file in **Microsoft Power BI Desktop**.
3. If updating the underlying dataset, go to **Home > Transform Data > Data Source Settings** to point to your local .xlsx or .csv file, then click **Refresh**.
4. Use the slicers on Page 1 to explore historical performance and switch to Page 2 to inspect demand projections.

#### Author

**Sai Srujan K**
Domain Analytics & Operations | Hyderabad, India
