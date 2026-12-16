# Sales & Profitability Dashboard

## Project Overview

This project presents an interactive sales and profitability dashboard built with Microsoft Power BI. It analyzes a simulated retail sales dataset to evaluate business performance across product categories, regions, and time periods.

The dashboard provides an overview of key performance indicators (KPIs), highlights sales trends, and helps identify important revenue and profitability patterns.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV

## Dataset

The project uses a simulated retail sales dataset containing **500 sales transactions** and **12 columns**.

Dataset details:

- 500 sales transactions
- 118 unique customers
- 4 sales regions
- 4 product categories
- 17 distinct products

The dataset includes order information, customer IDs, regions, product details, quantities, unit prices, discounts, revenue, costs, and profit.

## Data Preparation

Data preparation was performed using Power Query:

- Imported the CSV dataset into Power BI.
- Reviewed the dataset structure and column names.
- Assigned appropriate data types to each column.
- Prepared the data for analysis and visualization.

## Key Performance Indicators (KPIs)

The dashboard includes five main measures created using DAX:

| KPI | Result |
|---|---:|
| Total Revenue | 233,098.85 |
| Total Profit | 71,314.85 |
| Profit Margin | 30.59% |
| Total Orders | 500 |
| Total Units Sold | 2,251 |

## Dashboard Visualizations

The dashboard contains three main visualizations:

1. **Total Profit by Category** — Compares profitability across product categories.
2. **Monthly Revenue Trend** — Shows how revenue changes throughout the year.
3. **Total Revenue by Region** — Compares sales performance across the four regions.

## Interactive Filters

The dashboard includes slicers that allow users to explore the data dynamically:

- Region
- Product Category
- Order Date

These filters make it possible to examine performance across different segments and time periods.

## Key Findings

- Total revenue reached 233,098.85.
- Total profit reached 71,314.85.
- The overall profit margin was approximately 30.59%.
- Electronics generated the highest revenue among the four product categories.
- The dashboard enables comparisons of sales performance across regions and monthly periods.

## Project Files

```text
Project 4 Power BI Sales Dashboard/
│
├── Sales_Profitability_Dashboard.pbix
│
├── Dataset/
│   └── Project4_Sales_Dataset.csv
│
├── Dashboard/
│   ├── Sales_Profitability_Dashboard.pdf
│   └── Sales_Profitability_Dashboard.png
│
└── README.md
```

## Project Objective

The objective of this project was to develop practical skills in data preparation, data modeling, DAX calculations, data visualization, and interactive business reporting using Power BI.