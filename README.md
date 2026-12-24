# Madhav Ecommerce Sales Dashboard

This repository contains an ecommerce sales analysis and a Power BI dashboard built from two CSV datasets.

## Project files

| File | Purpose |
| --- | --- |
| `projects/Projects/Orders.csv` | 500 order records with order ID, date, customer, state, and city |
| `projects/Projects/Details.csv` | 1,500 order-detail records with amount, profit, quantity, category, sub-category, and payment mode |
| `projects/Projects/Madhav_Ecommerce_Sale_Dashboard.pbix` | Interactive Power BI report dashboard |
| `projects/Projects/dark-gradient.jpg` | Dashboard background image |
| `projects/AI-generated projects/` | Reserved for AI-generated project files |

## Power BI dashboard

The `Madhav_Ecommerce_Sale_Dashboard.pbix` report uses `Order ID` to connect the order and detail datasets. It has one dashboard page with a dark-gradient theme and includes:

- Sum of amount, profit, quantity, and average order value cards
- Profit by month
- Profit by sub-category
- Amount by state and customer
- Quantity by category and payment mode
- Quarter and state filters

## Dataset overview

The data contains 500 unique orders across 19 states and 25 cities. Across the order details:

- **Amount:** 437,771
- **Profit:** 36,963
- **Quantity:** 5,615
- **Largest category by records:** Clothing

## How to use

Open `projects/Projects/Madhav_Ecommerce_Sale_Dashboard.pbix` in Microsoft Power BI Desktop. Use the quarter and state slicers to filter the visuals and explore sales, profit, quantity, category, customer, state, and payment-mode trends.
