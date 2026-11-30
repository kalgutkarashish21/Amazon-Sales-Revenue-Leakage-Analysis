# 📊 Amazon Sales & Revenue Leakage Intelligence Suite

An end-to-end Business Intelligence project analyzing **128,000+ transactional records** from an Indian Amazon retail dataset. This project demonstrates full-lifecycle data analytics: relational database schema design, SQL data hygiene pipelines, Star Schema modeling, centralized DAX calculations, and executive UI/UX dashboard engineering.

![Executive Dashboard](<Screenshot 2026-11-25 123131.png>)

---

## 🛠️ Tech Stack & Core Skills
* **Database & ETL:** PostgreSQL, pgAdmin 4, SQL (DDL, DML, Aggregations, Window Functions)
* **BI & Visualization:** Microsoft Power BI Desktop, DAX, Custom Report-Page Tooltips
* **Data Modeling:** Star Schema Dimensional Modeling (`1:*` Cardinality)

---

## 🏗️ Data Architecture & Star Schema
To ensure fast query performance and prevent double-counting, the raw denormalized dataset was transformed into a normalized Star Schema in PostgreSQL:

* **`fact_orders`**: Central transactional fact table containing `order_id`, financial metrics (`gross_amount`, `net_realized_amount`, `qty`), order statuses, and foreign keys.
* **`dim_products`**: Product hierarchy dimension keyed by unique `sku`, capturing style codes, categories, and sizing.
* **`dim_geography`**: Geographic dimension keyed by unique `ship_postal_code`, featuring standardized state and city mappings.

---

## 📐 Core Reconciled DAX Logic

* **Total Gross GMV:**
  ```dax
  Total Gross GMV = SUM('public fact_orders'[gross_amount])
  ```
* **Net Realized Revenue:**
  ```dax
  Net Realized Revenue = SUM('public fact_orders'[net_realized_amount])
  ```
* **Total Lost Revenue:**
  ```dax
  Total Lost Revenue = [Total Gross GMV] - [Net Realized Revenue]
  ```
* **Revenue Leakage %:**
  ```dax
  Revenue Leakage % = DIVIDE([Total Lost Revenue], [Total Gross GMV], 0)
  ```

---

## 📈 Executive Dashboard Features
1. **Hero KPI Strip:** Real-time visibility into Gross GMV (₹78.6M), Net Realized Revenue (₹70.3M), Lost Revenue (₹8.3M), and Leakage Rate (10.57%).
2. **Dynamic Product Slicing:** Responsive top category buttons providing single-click isolation of product lines.
3. **Monthly Revenue & Leakage Velocity:** Normalized dual-axis combo chart tracking monthly revenue alongside a fixed 20% secondary ceiling for leakage trends.
4. **Geographic Micro-Tooltips:** Custom hidden report page (`State_Tooltip`) providing on-hover drill-down into state-level leakage rate and top 3 cities.

---

## 🎯 Key Business Findings
* **Financial Integrity:** Processed **₹78.59M in Gross GMV**, realizing **₹70.29M** across 120,378 completed orders.
* **Operational Leakage:** Isolated an unavoidable **10.57% (~₹8.31M)** loss across cancellation and return pipelines, remaining stable month-over-month.
* **Fulfillment Dominance:** Amazon FBA accounted for **71.98% (~₹51M)** of net realized revenue compared to Merchant self-fulfillment (**28.02%**).
