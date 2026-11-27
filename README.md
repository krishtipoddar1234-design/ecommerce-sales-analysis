# E-Commerce Sales & Customer Analytics

## Project Overview

This project focuses on analysing e-commerce transaction data to understand sales performance, product demand, customer purchasing behaviour, and business trends.

The objective is to extract meaningful business insights using Python and data analysis libraries.

## Dataset

- **Source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Original Records:** 541,909
- **Time Period:** December 2010 – December 2011
- **Columns:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Data Understanding
2. Data Cleaning
3. Feature Engineering
4. Exploratory Data Analysis (EDA)
5. Data Visualization
6. Business Insights
7. Customer Analysis
8. Customer Segmentation

## Key Findings

- Total Revenue: £10.64 million
- Total Orders: 19,960
- Total Customers: 4,338
- Average Order Value: £533.17
- Repeat Customer Percentage: 65.58%
- Average Orders per Customer: 4.27
- The United Kingdom generated the highest revenue.
- November 2011 was the highest-revenue month.

## Statistical Analysis

Statistical techniques were used to understand transaction revenue patterns and investigate differences between UK and non-UK sales.

### Key Statistical Findings

- **Mean Revenue:** £20.28 per sales record.
- **Median Revenue:** £9.92 per sales record.
- **Skewness:** 504.23, indicating an extremely right-skewed distribution.
- **Outlier Detection:** 42,624 sales records identified using the IQR method.
- **Correlation:** Quantity and UnitPrice have a negligible linear correlation (-0.0038).
- **Hypothesis Testing:** Welch's independent two-sample t-test identified a statistically significant difference in mean revenue between UK and non-UK sales records (p-value < 0.05).

### UK vs Non-UK Mean Revenue

| Country Group  | Mean Revenue |
| -------------- | -----------: |
| United Kingdom |       £18.75 |
| Non-UK         |       £36.54 |

Non-UK sales records have approximately 94.84% higher mean revenue per sales line than UK sales records.

![UK vs Non-UK Mean Revenue](images/uk_vs_nonuk_mean_revenue.png)

**Note:** These averages represent individual sales records, not complete orders. Statistical significance does not necessarily imply business importance.

## Customer Segmentation

Customers were divided into four groups using median revenue and order frequency:

- High Revenue – High Orders
- High Revenue – Low Orders
- Low Revenue – High Orders
- Low Revenue – Low Orders

This segmentation helps identify valuable customers and opportunities to improve customer retention.

## Business Recommendations

- Improve customer retention through loyalty programmes.
- Explore opportunities in other European markets.
- Use seasonal sales trends for inventory planning.
- Investigate unusually large transactions.
- Encourage repeat purchases through personalised promotions.

## Data Visualizations

### 1. Monthly Revenue Trend

![Monthly Revenue](images/monthly_revenue.png)

### 2. Top 10 Countries by Revenue

![Top Countries](images/top_countries.png)

### 3. Top 10 Products by Quantity Sold

![Top Products](images/top_products.png)

### 4. Daily Revenue Analysis

![Daily Revenue](images/daily_revenue.png)

### 5. Hourly Order Analysis

![Hourly Orders](images/hourly_orders.png)

### 6. Revenue Distribution

![Revenue Distribution](images/revenue_distribution.png)

### 7. Revenue Boxplot

![Revenue Boxplot](images/revenue_boxplot.png)

### 8. Quantity vs Unit Price

![Quantity vs Price](images/quantity_vs_price.png)

### 9. Monthly Revenue Heatmap

![Monthly Heatmap](images/monthly_heatmap.png)

### 10. Customer Spending Distribution

![Customer Spending](images/customer_spending.png)

### 11. Customer Segmentation

![Customer Segmentation](images/customer_segmentation.png)

## Project Structure

```text
Project2_ecommerce-sales-analysis/
├── data/
├── images/
├── notebooks/
├── reports/
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Download the Online Retail dataset from the UCI repository.
4. Place the Excel file inside `data/raw/`.
5. Open the Jupyter Notebook inside `notebooks/`.
6. Run the notebook cells sequentially.

Install dependencies:

```bash
pip install -r requirements.txt
```

## Author

Created as a portfolio project to demonstrate practical skills in Python, data analysis, data visualization, and business analytics.
