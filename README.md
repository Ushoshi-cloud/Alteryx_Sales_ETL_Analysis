README — Alteryx Sales Data ETL & Analysis Project
Project Overview
This project demonstrates an end-to-end ETL (Extract, Transform, Load) workflow built in Alteryx Designer to consolidate, clean, and analyze sales data from multiple sources.
The dataset consists of 12 monthly CSV files containing regional sales records, which were automatically combined, processed, and visualized to produce actionable insights.

Objectives
Automate the import and consolidation of multiple monthly sales CSVs.

Clean and prepare the dataset for accurate analysis.

Generate summary reports highlighting key business metrics.

Produce visual and tabular outputs in a portfolio-ready format.

Workflow Steps
1. Data Ingestion

Used Directory Tool + Dynamic Input Tool to import all 12 monthly sales files automatically.

2. Data Cleaning

Removed null rows and trimmed whitespace.

Converted data types for numeric fields (Units Sold, Price, Revenue).

3. Analysis & Insights

-Regional Performance — Revenue and Units Sold by region and category.

-Top 10 Products by Revenue — Highest revenue-generating products.

-Monthly Sales Contribution (Pie Chart) — Visual representation of each month’s revenue contribution to total sales.

4. Output & Reporting

Exported results into a multi-sheet Excel file containing:

-Regional_Summary

-Top_Products_Revenue

-Monthly_Sales_Pie

Key Features
Fully automated workflow — no manual file handling.

Clean, modular design for easy updates and expansions.

Combination of tabular analysis and visual charts for better stakeholder presentation.

Tools & Skills Demonstrated
Alteryx Designer: Directory, Dynamic Input, Data Cleansing, Select, Summarize, Sort, Sample, Output Data, Charting tools.

Data Analysis: Aggregation, ranking, and visual representation.

Author: Ushoshi Bose
