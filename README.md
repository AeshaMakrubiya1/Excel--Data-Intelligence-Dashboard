# 🛡️ Data Intelligence Dashboard: End-to-End Business Analytics

A comprehensive business intelligence project that transforms raw transactional data into a high-impact decision-making suite. This repository demonstrates a full data lifecycle: from **raw data ingestion** and **advanced statistical modeling** to **dynamic visualization** and **predictive "What-If" analysis**.

---

## 🚀 Key Analytical Pillars

This project is divided into three specialized modules designed to provide 360-degree business visibility:

### 1. 📂 Data Ingestion & Governance (`raw data`)

* **Standardized Tracking:** Management of unique `Transaction_IDs`, `Customer_Segments` (Basic, Standard, Premium), and `Payment_Methods`.
* **Relational Mapping:** Clean categorization of products into specific industry verticals (Electronics, Appliances, Furniture).
* **Audit Ready:** Every record includes a `Customer_Since` timestamp to track long-term loyalty and cohort retention.

### 2. 🧪 Deep Intelligence & Statistics (`analysis`)

* **Predictive Modeling:** Implements **Linear Regression (Y = mX + c)** with automated calculations for Slope and Intercept to forecast revenue based on unit price and quantity.
* **Complex Logic:** Features advanced Excel/SQL-style transformations:
* **Scenario Manager:** Pre-configured data states for high, medium, and low sales projections.
* **String Engineering:** Automated name normalization (UPPER/LOWER) and short-hand generation for CRM indexing.
* **Temporal Analytics:** Using `DATEDIF` and `EOMONTH` to calculate customer tenure and end-of-period financial reporting.


* **Conditional Aggregation:** Uses `SUMIF` and `FILTER` to isolate top-performing customers and specific regional sales metrics.

### 3. 📊 Visual Business Insights (`visualizations`)

* **KPI Scorecards:** Real-time tracking of Total Revenue vs. Targets ($250k goal) with a dynamic **91.6% completion** status bar.
* **Regional Distribution:** Comparative analysis of unit pricing and total sales across North, South, East, West, and Central territories.
* **Category Performance:** High-level summaries of high-ticket items like Laptops and Monitors vs. high-volume items like Bookshelves and Desks.

---

## 🛠️ Technical Stack & Methodology

| Component | Techniques Demonstrated |
| --- | --- |
| **Statistical Analysis** | Mean (X/Y), Deviations, Product of Deviations, and Sum of Square Deviations. |
| **Business Logic** | Scenario Analysis (10 qty vs. 5 qty vs. 15 qty) for price sensitivity. |
| **Data Cleaning** | TRIM, Concatenation, and Case Transformation for CRM data. |
| **Reporting** | Pivot Tables, Window-style running totals, and Trend Forecasting. |

---

## 📖 How to Navigate

1. **Exploration:** Start with the `raw data.csv` to understand the base transactional architecture.
2. **Logic Review:** Examine `analysis.csv` to see the mathematical transformations and the regression model.
3. **Strategic View:** Open `visualizations.csv` for the final executive summaries and target tracking KPIs.

---

## 👤 Author

**Aesha Makrubiya**
