# Eniac’s Discount Strategy — Data Analysis Project

Analyze whether product discounts help or hurt Eniac’s business by exploring internal order and product data with Python, pandas, and seaborn. This project emphasizes real-world data cleaning, exploratory analysis, and business storytelling.

## Objectives

Answer key questions to advise the Board on discount strategy:
- How should products be classified into meaningful categories?
- What is the distribution of product prices by category?
- How many products are discounted? By how much (% off base price)?
- How do seasonality and special dates (e.g., Christmas, Black Friday) affect sales?
- What data quality issues exist? How can data collection be improved?

At the end, deliver:
- A concise, compelling presentation for the Board with findings and recommendations.
- Cleaned datasets or documented cleaning steps.
- Reproducible code and visuals.

## Data

You will work with four CSV files:
- orders.csv — order-level information (order_id, created_date, total_paid, state)
- orderlines.csv — line items (id, id_order, product_id, product_quantity, sku, unit_price, date)
- products.csv — product catalog (sku, name, desc, price, promo_price, in_stock, type)
- brands.csv — brand mapping (short, long; short = 3-char prefix of products.sku)

Notes:
- order states include: Shopping basket, Place Order, Pending, Completed, Cancelled.
- Black Friday and Christmas need explicit date filters (see Seasonality section).
- Expect inconsistencies: missing values, wrong encodings, duplicated rows, mismatched joins, and corrupted timestamps.

## Recommended Repository Structure

- data/
  - raw/          # Original CSVs (read-only; do not edit)
  - processed/    # Cleaned and derived datasets
- notebooks/      # EDA and analysis notebooks
- src/            # Reusable Python scripts (data loading, cleaning, features, plots)
- reports/        # Figures and presentation assets
- README.md
- requirements.txt (pandas, seaborn; see below)

The .gitignore is configured to keep raw/processed placeholders and ignore generated artifacts.

## Environment Setup

- Python: 3.9.6
- Key packages: pandas, seaborn, matplotlib (optional for additional control)
- Install via pip

### to run first create a virtual environment depending on your OS with 
```python3 -m venv venv```

### activate the virtual environment depending on your OS
```source venv/bin/activate```

### install the packages
```pip install -r requirements.txt```
