# 💳 Credit Card Financial Weekly Dashboard

**An end-to-end Business Intelligence project** that transforms raw transactional and customer data into a decision-ready weekly performance dashboard — built on a **SQL → Power BI** pipeline with DAX-driven KPIs, week-over-week trend analysis, and customer/risk segmentation.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-yellow)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Project Architecture](#-project-architecture)
- [Data Model (ERD)](#-data-model-erd)
- [Data Preparation & SQL](#-data-preparation--sql)
- [DAX Measures & Calculated Columns](#-dax-measures--calculated-columns)
- [Dashboard Pages](#-dashboard-pages)
- [Key Business Insights](#-key-business-insights)
- [Repository Structure](#-repository-structure)
- [How to Reproduce This Project](#-how-to-reproduce-this-project)
- [Results & Impact](#-results--impact)
- [Future Improvements](#-future-improvements)
- [Acknowledgements](#-acknowledgements)

---

## 📖 Project Overview

This project delivers a **comprehensive credit card weekly performance dashboard** that gives stakeholders real-time visibility into revenue, transaction behavior, customer demographics, and delinquency risk. Data is sourced from a relational database (PostgreSQL), modeled and transformed in Power BI, and enriched with custom DAX measures to support **week-over-week (WoW)** and **quarter-over-quarter (QoQ)** performance tracking.

The dashboard is built to answer the kind of questions a bank's finance, risk, and marketing teams ask every week:

- Is revenue trending up or down versus last week / last quarter?
- Which card category, spend category, and customer segment drive the most revenue?
- How risky is the current active customer base (delinquency rate)?
- Which channels (chip / swipe / online) and states generate the most transaction volume?

---

## 🎯 Business Problem

A credit card company needs a **repeatable, single source of truth** report to monitor weekly transaction and customer performance across card tiers, without manually pulling numbers from raw SQL tables every week. The goal was to design a dashboard that:

1. Automatically refreshes key metrics (Revenue, Interest Earned, Transaction Amount/Count) as new weekly data lands.
2. Surfaces **week-over-week** revenue movement to flag anomalies early.
3. Breaks down performance by **card category, spend type, channel, demographics, and geography**.
4. Tracks **delinquency risk** at an overall and job-segment level.

---

## 🛠 Tech Stack

| Layer | Tool |
|---|---|
| Data Storage | SQL (PostgreSQL) |
| Data Modeling & Transformation | Power Query (M) |
| Calculations | DAX (Data Analysis Expressions) |
| Visualization | Microsoft Power BI Desktop |
| Source Data Format | CSV |

---

## 🗂 Dataset

The data is split into two fact/dimension-style domains, each with a base load and a weekly incremental (append) load — simulating a real weekly reporting cycle:

| File | Rows | Description |
|---|---|---|
| `credit_card.csv` | 10,108 | Base transaction & account-level data (Weeks 1–52, FY2023) |
| `customer.csv` | 10,108 | Base customer demographic & profile data |
| `cc_add.csv` | 185 | Week-53 incremental transaction update |
| `cust_add.csv` | 185 | Week-53 incremental customer update |

**`credit_card` table — key fields:** `Client_Num`, `Card_Category` (Blue / Silver / Gold / Platinum), `Annual_Fees`, `Activation_30_Days`, `Customer_Acq_Cost`, `Week_Start_Date`, `Week_Num`, `Qtr`, `current_year`, `Credit_Limit`, `Total_Revolving_Bal`, `Total_Trans_Amt`, `Total_Trans_Ct`, `Avg_Utilization_Ratio`, `Use Chip` (Chip / Swipe / Online), `Exp Type` (Bills / Entertainment / Food / Fuel / Grocery / Travel), `Interest_Earned`, `Delinquent_Acc`.

**`customer` table — key fields:** `Client_Num`, `Customer_Age`, `Gender`, `Dependent_Count`, `Education_Level`, `Marital_Status`, `state_cd`, `Zipcode`, `Car_Owner`, `House_Owner`, `Personal_loan`, `contact`, `Customer_Job`, `Income`, `Cust_Satisfaction_Score`.

Together, the datasets cover **10,293 customer accounts** across **28 U.S. states**, **6 job categories**, and **6 education levels**, spanning **all 4 quarters of FY2023 (Weeks 1–53)**.

---

## 🏗 Project Architecture

```
CSV Source Files
       │
       ▼
PostgreSQL Database  ───►  CREATE TABLE + COPY (bulk load)
       │
       ▼
Power BI (Power Query)  ───►  Connect to SQL, transform, merge tables
       │
       ▼
Data Model  ───►  Relationships + DAX (measures & calculated columns)
       │
       ▼
Interactive Report  ───►  3 dashboard pages, slicers, drill-through
```

The pipeline mirrors a real production analytics workflow: **raw CSV → structured SQL tables → Power BI semantic model → business-facing dashboard**, with a weekly incremental load process (`cc_add.csv` / `cust_add.csv`) simulating how new week's data would be appended in production.

---

## 🧩 Data Model (ERD)

Two tables, joined **1:1 on `Client_Num`**:

```
cc_detail (fact)              cust_detail (dimension)
──────────────────            ─────────────────────────
Client_Num (PK)  ◄──────────► Client_Num (PK)
Card_Category                 Customer_Age
Annual_Fees                   Gender
Activation_30_Days            Dependent_Count
Customer_Acq_Cost             Education_Level
Week_Start_Date               Marital_Status
Week_Num                      State_cd
Qtr                           Zipcode
Current_year                  Car_Owner
Credit_Limit                  House_Owner
Total_Revolving_Bal           Personal_Loan
Total_Trans_Amt               Contact
Total_Trans_Ct                Customer_Job
Avg_Utilization_Ratio         Income
Use_Chip                      Cust_Satisfaction_Score
Exp_Type
Interest_Earned
Delinquent_Acc
```

---

## 🗄 Data Preparation & SQL

**1. Table creation (PostgreSQL DDL):**

```sql
CREATE TABLE cc_detail (
    Client_Num INT,
    Card_Category VARCHAR(20),
    Annual_Fees INT,
    Activation_30_Days INT,
    Customer_Acq_Cost INT,
    Week_Start_Date DATE,
    Week_Num VARCHAR(20),
    Qtr VARCHAR(10),
    current_year INT,
    Credit_Limit DECIMAL(10,2),
    Total_Revolving_Bal INT,
    Total_Trans_Amt INT,
    Total_Trans_Ct INT,
    Avg_Utilization_Ratio DECIMAL(10,3),
    Use_Chip VARCHAR(10),
    Exp_Type VARCHAR(50),
    Interest_Earned DECIMAL(10,3),
    Delinquent_Acc VARCHAR(5)
);

CREATE TABLE cust_detail (
    Client_Num INT,
    Customer_Age INT,
    Gender VARCHAR(5),
    Dependent_Count INT,
    Education_Level VARCHAR(50),
    Marital_Status VARCHAR(20),
    State_cd VARCHAR(50),
    Zipcode VARCHAR(20),
    Car_Owner VARCHAR(5),
    House_Owner VARCHAR(5),
    Personal_Loan VARCHAR(5),
    Contact VARCHAR(50),
    Customer_Job VARCHAR(50),
    Income INT,
    Cust_Satisfaction_Score INT
);
```

**2. Bulk load base data:**

```sql
COPY cc_detail   FROM 'credit_card.csv' DELIMITER ',' CSV HEADER;
COPY cust_detail FROM 'customer.csv'    DELIMITER ',' CSV HEADER;
```

**3. Weekly incremental load (simulating Week 53 refresh):**

```sql
COPY cc_detail   FROM 'cc_add.csv'   DELIMITER ',' CSV HEADER;
COPY cust_detail FROM 'cust_add.csv' DELIMITER ',' CSV HEADER;
```

Power BI then connects directly to the PostgreSQL database and imports both tables for modeling.

---

## 🧮 DAX Measures & Calculated Columns

**Calculated Columns**

```dax
AgeGroup = SWITCH(
    TRUE(),
    'cust_detail'[customer_age] < 30, "20-30",
    'cust_detail'[customer_age] >= 30 && 'cust_detail'[customer_age] < 40, "30-40",
    'cust_detail'[customer_age] >= 40 && 'cust_detail'[customer_age] < 50, "40-50",
    'cust_detail'[customer_age] >= 50 && 'cust_detail'[customer_age] < 60, "50-60",
    'cust_detail'[customer_age] >= 60, "60+",
    "unknown"
)

IncomeGroup = SWITCH(
    TRUE(),
    'cust_detail'[income] < 35000, "Low",
    'cust_detail'[income] >= 35000 && 'cust_detail'[income] < 70000, "Med",
    'cust_detail'[income] >= 70000, "High",
    "unknown"
)

week_num2 = WEEKNUM('cc_detail'[week_start_date])
```

**Core Measures**

```dax
Revenue = 'cc_detail'[annual_fees] + 'cc_detail'[total_trans_amt] + 'cc_detail'[interest_earned]

Current_week_Revenue = CALCULATE(
    SUM('cc_detail'[Revenue]),
    FILTER(
        ALL('cc_detail'),
        'cc_detail'[week_num2] = MAX('cc_detail'[week_num2])
    )
)

Previous_week_Revenue = CALCULATE(
    SUM('cc_detail'[Revenue]),
    FILTER(
        ALL('cc_detail'),
        'cc_detail'[week_num2] = MAX('cc_detail'[week_num2]) - 1
    )
)

WoW_Revenue_% = DIVIDE(
    [Current_week_Revenue] - [Previous_week_Revenue],
    [Previous_week_Revenue]
)
```

These measures power the **week-over-week revenue trend table** and the headline WoW% callout on the dashboard.

---

## 📊 Dashboard Pages

The report contains **3 pages**, all cross-filtered by a common set of slicers: Quarter (Q1–Q4), Week Start Date, Gender, Card Category, and Utilization Band (Low/Med/High).

### 1️⃣ CC Transaction Report
Top-line KPIs — **Revenue: 57M | Total Interest: 7.98M | Transaction Amount: 45.5M | Transaction Count: 667.2K** — alongside a revenue-by-card-category breakdown table, quarterly Revenue vs. Transaction Count trend, and revenue splits by expenditure type, education level, and customer job.

![CC Transaction Report](screenshots/transaction_report.png)

### 2️⃣ CC Customer Report
Customer-centric view — Revenue, Interest, **Total Income: 588M**, and **Average Customer Satisfaction Score: 3.19** — with revenue segmented by state, marital status, dependent count, education level, and age group, plus a weekly revenue trend line.

![CC Customer Report](screenshots/customer_report.png)

### 3️⃣ Insight Page
The operational/risk page — a **week-over-week revenue movement table**, an **overall delinquency-rate breakdown**, a **delinquency rate by customer job** cross-tab, and a full-year transaction amount trend by week.

![Insight Page](screenshots/insight_page.png)
---

## 💡 Key Business Insights
*(as of Week 53 / FY2023 year-end)*

- 📈 **Week-over-week revenue jumped 28.8%** in the final reporting week (Week 53), reversing a mild 2-week softening trend (Weeks 49–52 ranged from **-12.8% to +4.7%** WoW).
- 💰 **Total YTD revenue: ~57M**, driven by **~46M in transaction amount** and **~8M in interest earned**.
- 🚹🚺 **Male customers contributed more revenue (31M)** than female customers **(26M)**.
- 💳 **Blue and Silver cards together account for 93% of all transactions** — Gold and Platinum, despite higher per-user limits, represent a small share of volume.
- 🗺️ **Texas, New York, and California together contribute 68% of total revenue**, indicating strong geographic concentration.
- ✅ **Overall card activation rate (within 30 days): 57.5%** — a clear improvement opportunity in onboarding/activation campaigns.
- ⚠️ **Overall delinquency rate: 6.06%**, with **Self-employed customers showing the highest delinquent share (1.70%)** and **Retirees the lowest (0.60%)** among delinquent accounts — useful for risk-based segmentation.
- 💳 **Swipe is the dominant transaction channel (36M revenue)**, followed by Chip (17M) and Online (4M), suggesting in-person swipe transactions still outweigh contactless/online adoption.

---

## 📁 Repository Structure

```
credit-card-financial-dashboard/
│
├── data/
│   ├── credit_card.csv          # Base transaction data (Weeks 1-52)
│   ├── customer.csv             # Base customer data
│   ├── cc_add.csv               # Week-53 transaction incremental load
│   └── cust_add.csv             # Week-53 customer incremental load
│
├── sql/
│   └── create_and_load_tables.sql   # DDL + COPY statements
│
├── powerbi/
│   └── Credit_Card_Financial_Dashboard.pbix
│
├── docs/
│   └── Credit_Card_Weekly_Status_Report.pdf   # Project write-up & insights summary
│
├── screenshots/
│   ├── transaction_report.png
│   ├── customer_report.png
│   └── insight_page.png
│
└── README.md
```

---

## ▶️ How to Reproduce This Project

1. **Set up the database** — create a PostgreSQL database and run the scripts in `sql/create_and_load_tables.sql` to create `cc_detail` and `cust_detail` tables.
2. **Load the data** — use the `COPY` commands to bulk-load `credit_card.csv` and `customer.csv`, then append `cc_add.csv` / `cust_add.csv` to simulate the Week-53 refresh.
3. **Connect Power BI** — open Power BI Desktop → Get Data → PostgreSQL Database → point to your local instance and import both tables.
4. **Build the model** — create the 1:1 relationship on `Client_Num`, then add the calculated columns and measures listed in [DAX Measures](#-dax-measures--calculated-columns).
5. **Open the report** — load `powerbi/Credit_Card_Financial_Dashboard.pbix` (or rebuild the 3 pages using the layout described above) and refresh.

---

## 🏆 Results & Impact

- Replaced manual weekly SQL pulls with a **self-service, auto-refreshing dashboard**.
- Reduced time-to-insight for weekly performance reviews from hours of manual querying to a few clicks via slicers.
- Gave risk teams a **repeatable delinquency-by-segment view** to prioritize outreach for higher-risk job categories.
- Established a **reusable SQL → Power BI template** that can be extended to future weekly data drops with minimal rework.

---

## 🚀 Future Improvements

- Automate the weekly incremental load via a scheduled ETL job instead of manual `COPY` commands.
- Add a **customer churn / attrition risk score** using historical utilization and transaction trends.
- Introduce **row-level security (RLS)** for regional stakeholders to see only their state's data.
- Publish to **Power BI Service** with a scheduled data refresh and email subscriptions for the WoW revenue alert.

---

## 🙏 Acknowledgements

This project was built as a hands-on practice project following the **Credit Card Financial Dashboard**.

---

### 📬 Connect
If you have feedback or questions about this project, feel free to open an issue or reach out via LinkedIn.
