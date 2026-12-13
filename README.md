# Swiggy Orders: Data Cleaning and Analysis

Cleaning and analysing 20,000 food delivery orders in Python and Pandas to produce a reliable dataset and business metrics for a dashboard.

## Dataset
`swiggy_orders_20k.csv`: 20,000 orders with city, area, cuisine, order value, discount, delivery time, rating and cancellation flag. [Add the source, e.g. course practice dataset.]

## Cleaning steps
- Standardised city and area names (trimmed spaces, merged Bangalore into Bengaluru, uppercase).
- Parsed mixed date formats into one datetime column.
- Removed 7 active orders with zero order value.
- Removed 599 duplicate orders (same order_id).
- Removed one extreme order value outlier (90,000).
- Filled missing cuisines with "Unknown" and excluded negative delivery times from averages.
- Final dataset: [row count from your notebook] orders.

## Analysis
- Orders by month, city and area
- Average delivery time
- Cuisine with the highest total order value
- Top 10 areas by order volume
- Cancellation rate
- Ratings by cuisine and area
- Discount bucket analysis and a platform earnings model

## Key findings
- Cancellation rate: [x%]
- Average delivery time: [x minutes]
- Highest-value cuisine: [name]
- Busiest area: [name]
- Highest-rated area: [name]

## Tools
Python, Pandas, Matplotlib, Seaborn

## Files
- `swiggy_orders_data_cleaning.ipynb`: full notebook with outputs
- `cleaned_swiggy_data.csv`: cleaned dataset
