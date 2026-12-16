# 🛒 E-Commerce Sales Analysis

An end-to-end data analysis project on **1,000 e-commerce orders (June 2024 – June 2026)**. It covers a data-quality audit, cleaning, business KPIs, product, region and monthly analysis, and RFM customer segmentation.

**Tools:** Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## 📌 Project Objectives

- Check the quality of the raw data and decide which fields can be trusted
- Clean and prepare the data for analysis
- Measure overall business performance (sales, profit, margin, average order value)
- Find the best-performing categories, products, regions and months
- Segment customers with RFM (Recency, Frequency, Monetary) analysis
- Turn the findings into practical business recommendations

---

## 📂 Project Structure

```
E-Commerce-Sales-Analysis/
├── data/
│   ├── raw/          ecommerce_dataset_1000_rows.csv   (original, untouched)
│   └── processed/    cleaned_ecommerce_data.csv, rfm_customer_analysis.csv
├── notebooks/        01_ecommerce_sales_analysis.ipynb
├── reports/
│   └── figures/      8 saved charts (PNG)
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🗂️ Dataset

| Item | Details |
|---|---|
| Size | 1,000 orders, 244 unique customers |
| Period | June 2024 – June 2026 |
| Key columns | Order ID, Order Date, Customer ID, Product Name, Category, Quantity, Unit Price, Sales, Profit, Payment Method, Region |
| Categories | Clothing, Electronics, Footwear, Home |
