# Superstore-Sales-Analysis
Sales analysis using Python, SQL, statistics and Power BI
# Superstore Sales Analysis

End-to-end analysis of a retail store's sales using Python, SQL, statistics and Power BI.

## Business Question
Which states, products and time periods drive sales, and where are the opportunities to grow?

## Dataset
- Superstore Sales Dataset (Kaggle)
- 9,800 rows and 18 columns, from 2015 to 2018
- Note: the dataset has no profit or discount column, so the analysis focuses on sales (revenue).

## Tools Used
- Python (pandas, matplotlib, seaborn, scipy)
- SQL (SQLite)
- Statistics (descriptive statistics, IQR outliers, Kruskal-Wallis test)
- Power BI

## Project Steps
1. **Data cleaning (Python):** removed duplicates, fixed missing postal codes, converted dates (day-first format), created Year, Month and Shipping Days columns.
2. **SQL analysis:** sales by region, state, year, customer and shipping mode.
3. **Statistics:** sales distribution, outlier detection and a hypothesis test across customer segments.
4. **Dashboard (Power BI):** one-page interactive dashboard with slicers and cross-filtering.

## Key Insights
1. California has the highest sales (about $446K), followed by New York and Texas.
2. Phones is the top-selling sub-category (about $328K), just ahead of Chairs.
3. Sales grew about 50% from 2015 to 2018, with peaks in November and December.
4. About 12% of order lines are large sales, but they bring about 64% of total revenue.
5. Consumer, Corporate and Home Office customers spend similarly per order line (Kruskal-Wallis p = 0.80).
6. The top 10 customers make up only about 7% of sales, so revenue does not depend on a few buyers.

## Dashboard
![Dashboard](Dashboard%20.png)

## Files
- `super store sales.ipynb`: Python cleaning, SQL analysis and statistics
- `train(12).csv`: original data
- `superstores_clean.csv`: cleaned data
- `Dashboard .png`: Power BI dashboard screenshot

## Limitations
- No profit data, so the results describe revenue, not profitability.
- Each row is an order line (one product in an order), not a whole order.

## Next Steps
- Repeat the analysis with a dataset that includes profit and discount.
- Add sales forecasting.

## Author
[Poornima.C] | [https://www.linkedin.com/in/poornima-chandrappa-b16a30268?utm_source=share_via&utm_content=profile&utm_medium=member_android]
