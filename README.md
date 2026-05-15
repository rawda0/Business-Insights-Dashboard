# 📊 Business Insights Dashboard

> **Internship Project** | Data Science & Artificial Intelligence  
> **Trainee:** Rawda Attia | **Company:** Exology | **Mentor:** Nada Mostafa  
> **Program:** CET191 – CET Internship I | Elsewedy University of Technology

---

## 🧾 Project Overview

An interactive **Power BI dashboard** designed and delivered to provide actionable business insights, supporting smarter, data-driven decision-making for the business team.

---

## 🎯 Project Scope & Tasks

| # | Task |
|---|------|
| 1 | Receive & Explore the Dataset |
| 2 | Understand the Business |
| 3 | Clean and Model the Data |
| 4 | Build a Moodboard |
| 5 | Build a Power BI Dashboard |
| 6 | Extract Meaningful Insights |

---

## 🛠️ Tools & Technologies

- **Power BI** – Dashboard building & data visualization
- **Power Query** – Data collection, transformation & cleaning
- **DAX (Data Analysis Expressions)** – Custom measures & calculations
- **Star Schema** – Data modeling design
- **SQL** – ERD design & database mapping

---

## 🧹 Data Cleaning Steps

- Corrected formatting across all columns
- Removed duplicate records
- Transformed text, numerical, and date columns
- Merged and appended tables
- Profiled data quality using Power Query

---

## 🗂️ Data Model

The data model follows a **Star Schema** structure with the following tables:

**Fact Tables:**
- `fact_order_items` – line_total, quantity, discount_amount
- `fact_orders` – order_date, payment_method, customer_id
- `fact_inventory_logs` – quantity_change, movement_type

**Dimension Tables:**
- `Dim_customers` – customer_id, segment, country, gender
- `Dim_products` – product_id, brand, price, category_id
- `Dim_categories` – category_id, category_name, parent_category
- `Dim_reviews` – rating, comment, is_verified_purchase

---

## 📐 DAX Measures

```dax
Total Customers = COUNTROWS(Dim_customers)
Total Orders    = COUNTROWS(fact_orders)
Total Sales     = SUM(fact_order_items[line_total])
Total Quantity  = SUM(fact_order_items[quantity])
Average Rating  = AVERAGE(Dim_reviews[rating])
```

---

## 📊 Dashboard KPIs

| Metric | Value |
|--------|-------|
| 💰 Total Sales | 763.04M |
| ⭐ Average Rating | 3.97 |
| 📦 Total Orders | 5M |
| 👥 Total Customers | 500K |

---

## 💡 Key Insights

- **Category Sales:** Laptops lead; Tablets & Smartphones follow. Cameras & Books underperform → promotion opportunity.
- **Customer Segmentation:** Even split among Budget, Premium & Regular segments (~33% each).
- **Payment Methods:** Digital Wallet & Debit Card are most used; Cash on Delivery still significant.
- **Sales Trends:** Growth Jan–Jun, peak in June, drop in July, recovery after.
- **Geographical:** Europe & North America lead; growth opportunity in weaker regions.

---

## ✅ Recommended Actions

1. 📦 Promote underperforming categories with bundle deals
2. 💳 Incentivize Digital Wallet use with exclusive discounts
3. 📅 Plan marketing campaigns around seasonal peaks (June)
4. 🌍 Expand into low-performing regions with targeted ads

---

## 🎨 Design (Moodboard)

| Element | Value |
|---------|-------|
| **Color Palette** | Cream, Mauve, Dark Red, Charcoal |
| **Font Family** | Roboto Bold, Roboto, Sans-serif |
| **Style** | Professional, Clean, Business-focused |

---

## 📁 Repository Structure

```
📂 Business-Insights-Dashboard/
├── 📊 Sales_Visualization_and_Documentation.pbix   ← Power BI file
├── 📄 Business_Insights_Presentation.pdf           ← Full presentation
├── 📝 Business_Insights.docx                       ← Documentation (Word)
├── 📝 Project_Documentation.docx                   ← Project docs (Word)
├── 🎨 Moodboard.png                                ← Design moodboard
└── 📖 README.md                                    ← This file
```

---

## 📅 Weekly Learning Journey

| Week | Focus Area |
|------|-----------|
| Week 1 | Business analytics basics, Power BI Connectors, Power Query, data quality profiling |
| Week 2 | Database normalization, Star & Snowflake schemas, filter context, bridge tables |
| Week 3 | DAX fundamentals, custom measures, real-world data analysis problems |
| Week 4 | ERD design, SQL, data visualization, insight writing for business decisions |
| Week 5 | Final project – clean & model data, build dashboard, documentation & presentation |
| Week 6 | Final project delivery & presentation |

---

<div align="center">
  <i>Built with ❤️ by Rawda Attia | Elsewedy University of Technology × Exology</i>
</div>
