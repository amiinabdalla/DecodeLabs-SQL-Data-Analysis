# DecodeLabs Project 3: SQL Data Analysis (Batch 2026)

## 📌 Project Overview
This repository contains the complete SQL Data Analysis project developed for **DecodeLabs Project 3 (Milestone Track)**[cite: 1, 2]. The primary objective of this project is to perform relational data querying, filtering, grouping, and aggregation to transform a raw dataset of **1,200 sales transactions** into structured, actionable business intelligence[cite: 1, 2].

By executing advanced structured queries on the dataset, key sales metrics, product performances, and customer purchasing behaviors were calculated directly utilizing Microsoft SQL Server (T-SQL)[cite: 1, 2].

---

## 📊 Key Business Performance Indicators (KPIs)
Below is a high-level executive summary of the core business metrics generated directly from the 1,200 records using SQL aggregation functions:

| Metric | SQL Result Value | Strategic Business Context |
| :--- | :--- | :--- |
| **Total Orders Processed** | **1,200 Orders** | Represents the absolute volume of transactions captured in the database. |
| **Total Gross Revenue** | **$1,264,762.00** | The total gross monetary value generated across all product lines (Approx. $1.26M). |
| **Average Order Value (AOV)** | **$1,053.97** | The average gross spending of a customer per individual checkout transaction[cite: 2]. |

---

## 🛠️ Relational Logic & SQL Techniques Applied
The analysis utilizes standard relational database queries to extract precise datasets:
* **Data Verification:** Implementing `SELECT TOP` commands to preview and inspect the imported flat-file records[cite: 1, 2].
* **General Aggregations:** Utilizing `COUNT()`, `SUM()`, and `AVG()` functions with currency formatting to calculate overall financial performance[cite: 1, 2].
* **Segmented Grouping:** Harnessing `GROUP BY` and `ORDER BY` clauses to structure segmented data (e.g., evaluating top-performing products, analyzing preferred payment methods, and tracking order statuses)[cite: 1, 2].
* **Handling Nulls:** Utilizing functions like `COALESCE()` to clean and present descriptive outputs for missing entries (e.g., categorizing untracked coupon codes)[cite: 2].

---

## 📁 Repository Structure
* **`queries.sql`**: The official, production-ready SQL script containing structured T-SQL queries for all stages of database creation and analysis[cite: 2].
* **`README.md`**: This documentation file, which provides an executive summary of the SQL implementation and insights[cite: 2].

---

## 🚀 How to Replicate and Run This Project
To execute this project locally and verify the results:
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/amiinabdalla/DecodeLabs-SQL-Data-Analysis.git](https://github.com/amiinabdalla/DecodeLabs-SQL-Data-Analysis.git)
---

Setup the Database:
Import your raw spreadsheet flat-file (Dataset for data Analytics (2)) into your MS SQL Server instance[cite: 2].

Run the Script:
Open Microsoft SQL Server Management Studio (SSMS), open the queries.sql file from this repository, and execute it sequentially to generate all reports[cite: 2].

👨‍💻 Intern Details
Name: Mohamed Abdullahi Yuusuf

Batch: 2026

Role: Data Analyst Intern at DecodeLabs[cite: 1]
