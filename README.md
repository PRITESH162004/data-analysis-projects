# Ecommerce Sales Dashboard

This repository is a hands-on ecommerce data analysis project. It combines order and sales information into an interactive Power BI dashboard that makes it easier to explore business performance across products, customers, states, and payment methods.

## Problem statement

An ecommerce business needs to understand how sales are performing, which products generate profit, and where customer demand is concentrated. Raw order data alone makes these patterns difficult to see quickly.

This project brings the data together to answer questions such as:

- How much has the business sold, and how much profit has it earned?
- Which categories and sub-categories perform best?
- Which states and customers contribute the most sales?
- How do sales quantities and profits change over time?
- Which payment methods are customers using most often?

## What this dashboard shows

The Power BI report presents the data through an easy-to-read, dark-themed dashboard with KPI cards and interactive visualizations.

- **Sales KPIs:** Total amount, profit, quantity, and average order value
- **Time analysis:** Profit trends by month and quarter filters
- **Product analysis:** Profit by sub-category and quantity by category
- **Customer analysis:** Sales amount by customer
- **Regional analysis:** Sales amount by state
- **Payment analysis:** Quantity sold through each payment mode
- **Interactive filters:** Quarter and state slicers

## Repository contents

| File or folder | Description |
| --- | --- |
| `projects/Projects/Orders.csv` | 500 order records with order ID, date, customer, state, and city |
| `projects/Projects/Details.csv` | 1,500 order-detail records with amount, profit, quantity, category, sub-category, and payment mode |
| `projects/Projects/Ecommerce_Sales_Dashboard.pbix` | Interactive Power BI dashboard built from the two CSV files |
| `projects/Projects/dark-gradient.jpg` | Background image used by the dashboard |
| `projects/AI-generated projects/` | Folder reserved for future AI-generated analysis projects |

## Data at a glance

The dataset includes 500 unique orders from 19 states and 25 cities:

- **Total amount:** 437,771
- **Total profit:** 36,963
- **Total quantity:** 5,615
- **Most represented category:** Clothing

## How to use the project

1. Download or clone this repository.
2. Open `projects/Projects/Ecommerce_Sales_Dashboard.pbix` in Microsoft Power BI Desktop.
3. Use the quarter and state filters to explore the report.
4. Select different categories, states, customers, sub-categories, or payment modes to examine the related trends.
