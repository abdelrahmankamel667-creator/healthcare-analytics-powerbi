# Hospital Performance Analytics — Power BI

An end-to-end Power BI project analyzing hospital operational and financial performance from 2023–2025. Built a complete pipeline from raw data cleaning to an interactive two-page dashboard, surfacing revenue trends, patient volumes, and departmental efficiency.

---

## Dashboard Preview

### Page 1 — Hospital Performance Overview
Revenue, visits & operational KPIs with year-over-year trends.

![Dashboard Page 1](page-1.png)

### Page 2 — Detailed Analysis
Departmental and insurance-level breakdowns.

![Dashboard Page 2](page-2.png)

### Data Model
Star schema connecting fact and dimension tables.

![Data Modeling](data-modeling.png)

---

## Key Highlights

- **253M** total revenue tracked across the period
- **100K** total patient visits analyzed
- **~15%** revenue growth identified in 2025
- Star schema data model for clean, scalable analysis

---

## What I Did

**Data Cleaning (Power Query)**
Handled null insurance IDs (mapped to Self-Pay), removed invalid future dates, resolved duplicate patient records, standardized department names, and corrected data types for stay days and visit costs.

**Data Modeling**
Designed a star schema connecting fact tables (visits, billing) to dimension tables (departments, insurance, hospitals) for efficient querying.

**DAX Measures**
Built measures for Total Revenue, YTD Revenue, Average Cost per Visit, Average Stay Days, and Visits Growth, plus dynamic chart titles.

**Visualization**
Created a two-page interactive dashboard with a custom teal theme, inline insights, and year slicers for self-service exploration.

---

## Tools & Skills

`Power BI` · `Power Query` · `DAX` · `Data Modeling` · `Star Schema` · `Data Cleaning`

---

## Files in This Repo

- **healthcare-project.pbix** — the full Power BI file (open in Power BI Desktop)
- **case-study.pdf** — detailed case study write-up
- **Screenshots** — dashboard preview images

---

*Built by Abdelrahman Kamel — Data Analyst focused on healthcare analytics.*
