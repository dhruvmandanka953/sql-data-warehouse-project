# SQL Data Warehouse Project

Welcome to the **SQL Data Warehouse Project** repository! 🚀  
This project showcases an end-to-end modern data warehouse built with **SQL Server**, consolidating raw sales data from **ERP** and **CRM** systems into a clean, analytics-ready **Star Schema** using the **Medallion Architecture** (Bronze, Silver, Gold), following the **Data with Baraa** SQL Data Warehouse project.

---

## 🎯 Business Problem & Project Goal
Organizations often store customer, product, and sales records across separate operational systems (ERP and CRM) with inconsistent formatting, duplicate entries, and missing values. This makes direct reporting slow and unreliable.

The goal of this project is to build a unified SQL Server data warehouse that:
1. **Ingests** raw CSV exports from both ERP and CRM systems into a staging layer (**Bronze**).
2. **Cleans, standardizes, and reconciles** conflicting data across both systems (**Silver**).
3. **Models** the data into an easy-to-query **Star Schema** (**Gold**) so analysts and BI tools can run fast reporting on sales, customers, and products.

---

## 🏗️ Data Architecture (Medallion Architecture)

```text
  Source Systems (CSV)        Bronze Layer            Silver Layer             Gold Layer (Star Schema)
  ┌──────────────────┐     ┌────────────────┐      ┌────────────────┐       ┌──────────────────────────┐
  │  CRM System      │────▶│  Raw Tables    │─────▶│  Cleaned &     │──────▶│  gold.dim_customers      │
  │  • cust_info     │     │  (As-Is Data)  │      │  Standardized  │       │  gold.dim_products       │
  │  • prd_info      │     │                │      │  Data          │       │  gold.fact_sales         │
  │  • sales_details │     │  TRUNCATE &    │      │                │       │                          │
  ├──────────────────┤     │  BULK INSERT   │      │  Deduplicated  │       │  Ready for BI &          │
  │  ERP System      │────▶│                │─────▶│  & Validated   │──────▶│  SQL Analytics           │
  │  • CUST_AZ12     │     │                │      │                │       │                          │
  │  • LOC_A101      │     └────────────────┘      └────────────────┘       └──────────────────────────┘
  │  • PX_CAT_G1V2   │
  └──────────────────┘

