# hospital_operations_revenue_analytics

# 🏥 Hospital Operations & Revenue Leakage Analytics (Excel | SQL | Power BI)

## 📌 Project Overview
An end-to-end Healthcare Data Analyst portfolio project analyzing 8,288+ multi-specialty hospital records across 5 relational tables (Doctors, Patients, Appointments, Billing, and Medicines) to uncover unpaid revenue leakage, scheduling bottlenecks, and regional pharmacy demand.

## 🛠️ Tech Stack
* Microsoft Excel: Data auditing, primary-key deduplication, text standardization (TRIM/PROPER), and mathematical outlier recovery.
* DB Browser for SQLite: Multi-table relational querying (JOIN, LEFT JOIN, CASE WHEN, CTEs) and live DML UPDATE remediation.
* Power BI Desktop: Star-schema data modeling (1:*), executive KPI cards, and cross-filtering visuals.

## 📊 Key Business Findings
* ₹2.64M Total Billed Revenue across 1,941 bills, 3,000 appointments, and 500 unique patients.
* Severe Department Revenue Leakage (58%–72% Unpaid): Orthopedics leads dollar exposure with ₹2,99,450 at risk (70.0% unpaid), followed by Dermatology (₹2,87,600), while Neurology has the highest default rate at 71.97%.
* Payer Default Risk: Unpaid rates span **Government Scheme (67.94%), Self-pay (65.04%), and Insured (63.83%)** segments.
* Scheduling Bottlenecks: Dr. Nisha Gupta (Pediatrics) recorded a 32.77% lost appointment rate (91.6 min average patient wait time).

## 📂 Repository Contents
* Hospital_Operations_Complete_Master_Book.pdf — Full step-by-step project documentation, formulas, SQL queries & findings
* Hospital Operations & Revenue Leakage executive dashboard.pbix — Interactive Power BI Executive Dashboard
* hospital_db.sqbpro — SQLite multi-table analytical queries
* *_cleaned.csv — Standardized datasets (Doctors, Patients, Appointments, Billing, Medicines)
