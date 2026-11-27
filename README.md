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
pip install numpy pandas matplotlib seaborn openpyxl jupyter
```

## Author

Created as a portfolio project to demonstrate practical skills in Python, data analysis, data visualization, and business analytics.
