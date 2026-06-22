# 🛒 E-Commerce Sales Analysis

> Python-based exploratory data analysis on an Indian e-commerce dataset of 8,906 orders — uncovering revenue patterns, brand performance, pricing trends, and regional insights using Pandas, Matplotlib, and Seaborn.

---

## 📌 Project Overview

As a business analyst for an e-commerce company, this project analyses order-level data to answer key business questions around product performance, revenue generation, pricing behaviour, and regional sales trends.

### Business questions answered:
- Which product categories drive the most orders?
- Which brands generate the highest revenue?
- How does the company's tiered commission model affect total revenue?
- Are there significant outliers in retail vs discounted pricing?
- Which regions and months perform best and worst for revenue?

---

## 📊 Dataset

**File:** `data/E-Commerce.csv`

| Detail | Value |
|---|---|
| Total orders | 8,906 |
| Total columns | 17 |
| Object data types | 14 |
| Source | Great Learning — DSBA Program |

### Key columns:
`Customer_uniq_id` · `Region` · `Order_Date` · `Expected_Delivery_Date` · `Delivered_Date` · `product_name` · `product_main_category` · `product_subcategory` · `retail_price` · `discounted_price` · `product_rating` · `Brand`

---

## 🗂 Project Structure

```
ecommerce-sales-analysis/
├── data/
│   └── E-Commerce.csv           ← Dataset (8,906 orders)
├── notebooks/
│   └── E-Commerce_Project.ipynb ← Full analysis notebook
└── README.md
```

---

## 🔍 Analysis Summary

### Q1 — Data Familiarisation
- Dataset has **8,906 rows and 17 columns**
- 14 object (categorical) data types, no Boolean columns
- Dropped non-informative columns: `product_specifications` and `description`

### Q2 — Data Cleaning
- Removed 2 non-informative columns using `df.drop(..., inplace=True)`
- Resulting clean dataset used for all downstream analysis

### Q3 — Brand Level Summary
- Identified number of unique brands
- Calculated **average product rating per brand** using `groupby()`

### Q4 — Product Category Analysis
- Created bar chart of order counts per `product_main_category`
- **Clothing** had the maximum orders
- **Wearable Smart Devices** had the minimum orders

### Q5 — Revenue Calculation (Tiered Commission Model)
Built a custom function to compute company revenue based on discounted price:

| Discounted Price | Commission Rate |
|---|---|
| > ₹600 | 25% |
| ₹350 – ₹600 | 15% |
| ₹100 – ₹350 | 10% |
| ≤ ₹100 | 5% |

Calculated **total net revenue across all 8,906 orders** in rupees.

### Q6 — Top 10 Brands by Revenue
- Computed `BrandRevenue = discounted_price - company_revenue`
- Listed **top 10 brands by total brand revenue** in descending order

### Q7 — Price Outlier Detection
- Boxplots of `retail_price` and `discounted_price` — **outliers confirmed present**
- Scatterplot of retail vs discounted price showing strong positive correlation

### Q8 — Brand-level Dataframe & Pairplot
Created a consolidated brand-level dataframe with:
- Total orders per brand
- Total retail price per brand
- Total discounted price per brand
- Total brand revenue per brand
- Visualised relationships using `sns.pairplot()`

### Q9 — Regional Revenue Analysis
- Converted `Order_Date` to datetime and extracted month
- Line plot of monthly revenue for each region (North, East, South, West)
- **North:** Best — August | Worst — July
- **East:** Best — August | Worst — October
- **South:** Best — March | Worst — May

---

## 🛠 Tools & Libraries

| Tool | Purpose |
|---|---|
| Python 3 | Core programming language |
| Pandas | Data loading, cleaning, groupby analysis |
| NumPy | Numerical operations |
| Matplotlib | Custom plots and charts |
| Seaborn | Boxplots, scatterplots, lineplots, pairplots |
| Jupyter Notebook | Interactive analysis environment |

---

## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://github.com/mvinayak96/ecommerce-sales-analysis.git
cd ecommerce-sales-analysis
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `notebooks/E-Commerce_Project.ipynb`

5. Update the data file path in Cell 3 to:
```python
ECom_Data = pd.read_csv("../data/E-Commerce.csv")
```

6. Click **Run All** to execute all cells

---

## 🎓 Course & Certification

This project was developed as part of the:
- **PG Program in Data Science & Analytics** — Great Lakes / Great Learning *(Sep 2024)*

---

## 👤 Author

**Vinayak M**
- 📧 mvinayak96@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/vinayak-m-b78196ab)
- 🌐 [Portfolio](https://vinayakm.vercel.app)
