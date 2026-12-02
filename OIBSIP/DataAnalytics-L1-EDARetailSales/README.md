# Exploratory Data Analysis (EDA) on Retail Sales Data

**Oasis Infobyte Internship | Data Analytics | Level 1 | Task 1**

## Objective
Explore a retail sales dataset to find sales trends, customer patterns and product performance, and turn them into business recommendations.

## Dataset
- **Source:** [Customer Shopping Dataset – Retail Sales Data (Kaggle)](https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset)
- **Size:** 99,457 transactions, 10 columns
- **Period:** January 2021 to March 2023 (data ends on 8 March 2023)
- **Scope:** 10 shopping malls in Istanbul, 8 product categories
- **Currency:** Turkish Lira (TL)

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Steps
1. **Data inspection:** checked shape, data types, missing values and duplicates (none found)
2. **Data cleaning:** converted `invoice_date` from text (day/month/year) to datetime, then created Month, Quarter and Day columns
3. **Feature engineering:** divided `price` by `quantity` and found exactly one unit price per category. This shows that `price` is already the line total, so revenue = `price` (not price × quantity)
4. **Descriptive statistics:** mean, median, mode and standard deviation
5. **Time series analysis:** monthly and quarterly revenue
6. **Customer analysis:** age groups and gender
7. **Product and mall analysis:** revenue and units by category, top 10 malls
8. **Correlation analysis:** heatmap of age, quantity, unit price and revenue
9. **Extra insights:** payment methods and day of week

## Key Insights
| # | Insight |
|---|---------|
| 1 | **Clothing** brings in **45%** of total revenue (31.1M of 68.6M TL) and is also the most sold category (103,558 units). |
| 2 | **More units does not mean more revenue.** Cosmetics and Food & Beverage are #2 and #3 in units sold but near the bottom in revenue. Technology sells only 15,021 units but ranks #3 in revenue (15.8M TL). |
| 3 | Revenue depends more on **unit price (correlation 0.85)** than on **quantity (0.34)**. Age has no relationship with spending (~0.00). |
| 4 | **Mall of Istanbul** and **Kanyon** together generate **40%** of all revenue. |
| 5 | **Cash** is the most used payment method (45% of orders), followed by Credit Card (35%) and Debit Card (20%). |
| 6 | **60%** of customers are female. Revenue is spread almost evenly across all 7 days of the week. |
| 7 | Monthly revenue is stable at about 2.3M to 2.8M TL. The drop in March 2023 is because the data stops on 8 March, not a real decline. |

## Recommendations
1. Keep Clothing well stocked and promoted, as it drives both revenue and volume.
2. Bundle high-volume, low-price items (Cosmetics, Food & Beverage) with higher-value products to raise the average order value.
3. Study what works at Mall of Istanbul and Kanyon and apply it to lower-performing malls.

## Limitations
- March 2023 contains only 8 days of data.
- No product names, cost or profit data, so the analysis covers revenue only.
- The "56+" age group covers a wider age range than other groups, which partly explains why it has the most customers.

## Visualizations
| | |
|---|---|
| ![Revenue by Category](images/01_revenue_by_category.png) | ![Units by Category](images/02_units_by_category.png) |
| ![Top 10 Malls](images/03_top10_malls.png) | ![Correlation](images/04_correlation_heatmap.png) |
| ![Monthly Revenue](images/05_monthly_revenue.png) | ![Quarterly Revenue](images/06_quarterly_revenue.png) |
| ![Age Groups](images/07_age_groups.png) | ![Gender](images/08_gender.png) |
| ![Payment Method](images/09_payment_method.png) | ![Day of Week](images/10_day_of_week.png) |

## Files
| File | Description |
|------|-------------|
| `EDA_Retail_Sales_Muhammad_Awais.ipynb` | Full analysis notebook |
| `customer_shopping_data.csv` | Original dataset |
| `images/` | All charts |

## Author
**Muhammad Awais**
BS Software Engineering, Lahore Garrison University
[LinkedIn](https://www.linkedin.com/in/awaisimran11/) | [GitHub](https://github.com/SyedAwais34)
