---

##  Dataset

| Item | Details |
|---|---|
| Size | 1,000 orders, 244 unique customers |
| Period | June 2024 – June 2026 |
| Key columns | Order ID, Order Date, Customer ID, Product Name, Category, Quantity, Unit Price, Sales, Profit, Payment Method, Region |
| Categories | Clothing, Electronics, Footwear, Home |
| Regions | North, South, East, West |

---

## Notebook Walkthrough

The notebook `01_ecommerce_sales_analysis.ipynb` follows these steps:

1. Load data
2. Data quality audit
3. Clean and prepare
4. Business KPIs
5. Category performance
6. Product performance
7. Monthly trend
8. Region and payment method
9. Customer analysis and RFM segmentation
10. Correlation
11. Key insights
12. Recommendations

---

##  Key Results

| KPI | Value |
|---|---|
| Total sales | 71,943,680 |
| Total profit | 10,971,357 |
| Profit margin | 15.25% |
| Orders | 1,000 |
| Customers | 244 |
| Average order value | 71,944 |

### Category performance

| Category | Share of sales | Profit margin |
|---|---|---|
| Footwear | 27.0% | 15.71% |
| Clothing | 26.0% | 14.71% |
| Electronics | 23.7% | 15.05% |
| Home | 23.2% | 15.52% |

### Main findings

- **Footwear** is the top category by sales and has the best margin, but all four categories are close to each other.
- **Sneakers** sell the most, while **Sandals** have the best margin (16.36%) among the top 10 products.
- **Regions are almost balanced.** East is highest, only 6.8% above West.
- **Monthly trend** is measured by year-month (not calendar months added across years), and the two partial months at each end are excluded. February 2026 is the weakest full month.
- **RFM segmentation:**
  - 82 **Champions** (34% of customers) generate **45.3% of revenue**.
  - 40 **At Risk** customers (frequent buyers who have become inactive) hold **21.3% of revenue**, making them the best win-back target.

### Charts

![Monthly trend](E-Commerce-Sales-Analysis/reports/figures/04_monthly_trend.png)
![RFM segments](E-Commerce-Sales-Analysis/reports/figures/06_rfm_segments.png)

More charts are in the `reports/figures/` folder: category sales and margin, top 10 products, product sales vs margin, region and payment method, top customers, and correlation.

---

##  Data Quality Findings

The audit (section 2 of the notebook) found that the numeric and date fields are clean, but several descriptive fields are unreliable:

- Each Customer ID has many different names, genders, ages and cities (73–93% of IDs).
- City, State and Region do not line up (every city appears in all 4 regions and 5 states).
- Product ID maps to several product names and prices.

These fields were **excluded** from the analysis. Customer ID is used only as an identifier for RFM. The dataset looks synthetic, so the conclusions are meant for practice and method demonstration, not for real business decisions.

---

## Recommendations

1. Run win-back campaigns for **At Risk** customers.
2. Reward **Champions** with loyalty perks.
3. Promote **high-margin products**, not just high-volume ones.
4. Improve data capture (one record per customer and product, validated location fields).

---

##  Limitations

- Only about 24 months of data, so seasonality cannot be confirmed.
- Region is used as recorded; it does not follow City.
- The data appears synthetic.

---

##  How to Run

```bash
git clone https://github.com/Jyothikakota08/E-Commerce-Sales-Analysis.git
cd E-Commerce-Sales-Analysis
pip install -r requirements.txt
jupyter notebook notebooks/01_ecommerce_sales_analysis.ipynb
```

---

## Author

**Jyothika Kota**
GitHub: [@Jyothikakota08](https://github.com/Jyothikakota08)
