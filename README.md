# Swiggy Orders: Data Cleaning and Analysis

Cleaning and analysing 20,000 food delivery orders using Python and Pandas to produce a reliable dataset and uncover business insights.

## Dataset

`swiggy_orders_20k.csv`: The full Swiggy orders dataset containing order details such as city, area, cuisine, order value, discount, delivery time, ratings and cancellation status.

**Note:** The original dataset used during the development of this project was a different version and is no longer available. The uploaded CSV is provided as a reference dataset for further exploration. The notebook retains the original code and saved outputs from the analysis.

Running the notebook with the currently uploaded CSV may produce different results and outputs.

## Cleaning Steps

- Standardised city and area names (trimmed spaces, merged Bangalore into Bengaluru, and converted text to uppercase).
- Parsed mixed date formats into a consistent datetime column.
- Removed 7 active orders with zero order value.
- Removed 599 duplicate orders based on `order_id`.
- Investigated and handled an extreme order value outlier (90,000).
- Filled missing cuisine values with "Unknown".
- Excluded negative delivery times from average delivery time calculations.

**Final cleaned dataset: 19,390 orders.**

## Analysis

- Orders by month, city and area.
- Average delivery time.
- Cuisine with the highest total order value.
- Top 10 areas by order volume.
- Cancellation rate.
- Ratings by cuisine and area.
- Discount bucket analysis and platform earnings model.
- Late-night versus standard-hour delivery comparison.

## Key Findings

- Cancellation rate: 5.67%
- Average delivery time: 33.31 minutes
- Highest-value cuisine: Biryani
- Busiest area: HSR Layout, Bengaluru
- Highest-rated area: CP, Delhi (4.05 average rating)

## Tools

Python, Pandas, Matplotlib, Seaborn.

## Files

- `swiggy_orders_20k.csv`: Reference dataset.
- `swiggy_orders_data_cleaning.ipynb`: Jupyter Notebook containing the cleaning process, analysis, visualizations and saved outputs.

## Project Purpose

This project demonstrates practical skills in data cleaning, data transformation, exploratory data analysis (EDA), and extracting business insights from structured data.
