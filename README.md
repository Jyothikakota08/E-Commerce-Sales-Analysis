---

# E-Commerce Sales Analysis

An end-to-end data analysis project on 1,000 e-commerce orders (Jun 2024 – Jun 2026): data-quality audit, cleaning, KPIs, product / region / monthly analysis and RFM customer segmentation.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter

## Project structure

```
ecommerce-sales-analysis/
├── data/
│   ├── raw/          ecommerce_dataset_1000_rows.csv   (original, untouched)
│   └── processed/    cleaned_ecommerce_data.csv, rfm_customer_analysis.csv
├── notebooks/        01_ecommerce_sales_analysis.ipynb
├── reports/figures/  saved charts (PNG)
├── requirements.txt
└── README.md
```

## How to run

Clone or download this repository, then from its root folder:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_ecommerce_sales_analysis.ipynb
```

## Key results

| KPI | Value |
|---|---|
| Total sales | 71,943,680 |
| Total profit | 10,971,357 |
| Profit margin | 15.25% |
| Orders / customers | 1,000 / 244 |
| Average order value | 71,944 |

- **Footwear** is the top category (27.0% of sales) and has the best margin (15.71%), but categories are close: the largest is only 16% ahead of the smallest.
- **Sneakers** sell the most; **Sandals** have the best margin of all 16 products (16.36%) and are also the #2 seller.
- **Regions** are nearly balanced (East highest, only 6.8% above West).
- **Monthly trend** uses year-month, not calendar month summed across years, and excludes the two partial months at each end. February 2026 is the weakest full month.
- **RFM segmentation** (segments use Recency and Frequency scores; Monetary is reported but not used to segment): 67 *Champions* (27% of customers) generate 39.5% of revenue. 26 *At Risk* customers (frequent but inactive) hold 15.1% of revenue and are the best win-back target. Customers with identical values always get identical scores, so segment sizes are not forced to be equal.

![Monthly trend](reports/figures/04_monthly_trend.png)
![RFM segments](reports/figures/06_rfm_segments.png)

## Data quality findings

The audit (section 2 of the notebook) found that the numeric and date fields are clean, but several descriptive fields are unreliable:

- Each Customer ID has many different names, genders, ages and cities (73–93% of IDs).
- City, State and Region do not line up (every city appears in all 4 regions and 5 states).
- Product ID maps to several product names and prices.

These fields were **excluded** from the analysis (Customer ID is used only as an identifier for RFM). The dataset looks synthetic, so conclusions are for practice and method demonstration, not real business decisions.

## Recommendations

1. Run win-back campaigns for At Risk customers.
2. Reward Champions with loyalty perks.
3. Promote high-margin products, not just high-volume ones.
4. Improve data capture (one record per customer/product, validated location fields).

## Limitations

- About 24 months of data, so seasonality cannot be confirmed.
- Region is used as recorded; it does not follow City.
