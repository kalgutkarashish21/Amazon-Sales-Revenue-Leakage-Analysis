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
