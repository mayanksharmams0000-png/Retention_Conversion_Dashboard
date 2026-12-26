# Customer Retention & Conversion Dashboard

An end-to-end Business Intelligence project focused on analyzing customer purchasing behaviour, customer segmentation, repeat purchases, cohort retention, and regional sales performance using **SQL Server, Power BI, and DAX**.

The project transforms 200,000 transactional sales records into interactive dashboards that provide insights into customer behaviour, business performance, and long-term retention patterns.

![Dashboard Preview](./PowerBI/Summary.jpg)

---

## Project Overview

This project focuses on understanding two important aspects of customer behaviour:

- **Customer Conversion:** Understanding how customers progress from one-time buyers to returning, repeat, and loyal customers based on purchase frequency.
- **Customer Retention:** Understanding how customer purchasing activity changes over time across different monthly cohorts.

The project combines SQL-based data analysis, DAX calculations, and interactive Power BI visualizations to generate meaningful business insights.

---

## Dashboard Pages

### 1. Summary Dashboard

Provides an overview of overall business performance through key performance indicators and sales analysis.

![Summary Dashboard](./PowerBI/Summary.jpg)

### 2. Customer Analysis

Examines customer purchasing behaviour and segmentation based on the number of orders placed.

![Customer Analysis](./PowerBI/Customer_Analysis.jpg)

**Key Metrics:**
- Returning Customer Rate (2+ orders)
- Repeat Customer Rate (3+ orders)
- Loyal Customer Rate (6+ orders)
- Customer segmentation by purchase frequency
- Orders by customer segment
- Revenue by customer segment

### 3. Cohort Analysis

Tracks monthly customer retention based on the first month of purchase.

![Cohort Analysis](./PowerBI/Cohort_Analysis.jpg)

**Key Analysis:**
- Monthly customer cohorts
- Total cohort size
- Active customers by month
- Month-over-month activity-based retention rates
- Retention heatmap using conditional formatting

### 4. Regional Performance

Evaluates revenue and profitability across geographical regions.

![Regional Performance](./PowerBI/Regional_Performance.jpg)

**Key Analysis:**
- Total revenue by region
- Total profit by region
- Revenue contribution by region
- Profit margin by region
- Revenue by state
- Interactive region filtering

---

## Dataset

- **Records:** 200,000
- **Columns:** 14
- **Data Type:** Transactional sales data
- **Format:** Compressed CSV (GZIP)

The dataset contains:
- Order details
- Customer information
- City, state, region, and country
- Product categories and subcategories
- Product names
- Quantity
- Unit price
- Revenue
- Profit

**Dataset File:** `database/product_sales_dataset.csv.gz`

The GZIP file must be extracted before importing the CSV into SQL Server.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| SQL Server | Database creation, data loading, and SQL analysis |
| Power BI Desktop | Interactive dashboards and visualizations |
| DAX | KPI calculations and customer segmentation |
| Power Query | Data cleaning and transformation |
| Git & GitHub | Version control and project documentation |

---

## SQL Analysis

### Phase 1: Database Creation and Data Loading

**Script:** `SQL/01_Create_Database_and_Load_Data.sql`

- Created the `product_sales_db` database.
- Designed the sales table with 14 columns.
- Loaded transactional records using `BULK INSERT`.

### Phase 2: Customer Cohort Retention Analysis

**Script:** `SQL/02_Cohort_Retention_Analysis.sql`

Used Common Table Expressions (CTEs) to:

- Identify each customer's first purchase month.
- Calculate total unique customers in each cohort.
- Track customer purchasing activity across subsequent months.
- Calculate monthly activity-based retention rates.

---

## Key DAX Measures

The Power BI data model includes the following measures:

- Total Revenue
- Total Profit
- Total Customers
- Total Orders
- Average Order Value (AOV)
- Returning Customer Rate
- Repeat Customer Rate
- Loyal Customer Rate
- Profit Margin
- Revenue Contribution %

### Customer Segmentation

Customers are categorized based on their distinct order count:

| Segment | Purchase Behaviour |
|---|---|
| One-Time | 1 order |
| Returning | 2 orders |
| Repeat | 3–5 orders |
| Loyal | 6+ orders |

---

## How to Run the Project

1. Clone or download this repository.
2. Extract `database/product_sales_dataset.csv.gz`.
3. Open SQL Server Management Studio (SSMS).
4. Execute `SQL/01_Create_Database_and_Load_Data.sql` after updating the CSV file path in the `BULK INSERT` statement.
5. Execute `SQL/02_Cohort_Retention_Analysis.sql` to generate the cohort retention analysis.
6. Open `PowerBI/Retention.pbix` in Power BI Desktop.
7. Configure the data source connections for your local SQL Server instance if required.

**Note:** The Phase 1 SQL script contains a `DROP TABLE` statement. Review it before execution because it removes an existing table with the same name.

---

## Project Outcomes

This project demonstrates an end-to-end Business Intelligence workflow involving:

- Relational database creation and data ingestion.
- SQL-based analytical queries and cohort calculations.
- Customer segmentation using purchase frequency.
- DAX-based business metrics and KPI calculations.
- Interactive dashboard development.
- Customer retention and regional performance analysis.
- Data-driven business insights.

---

## Repository Structure

```text
Customer-Retention-Conversion-Dashboard/
│
├── PowerBI/
│   ├── Cohort_Analysis.jpg
│   ├── Customer_Analysis.jpg
│   ├── Regional_Performance.jpg
│   ├── Retention.pbix
│   └── Summary.jpg
│
├── SQL/
│   ├── 01_Create_Database_and_Load_Data.sql
│   └── 02_Cohort_Retention_Analysis.sql
│
├── database/
│   └── product_sales_dataset.csv.gz
│
└── README.md

```

## Author's Note

I built this project to strengthen my understanding of how raw data can be transformed into meaningful business insights. Working through the complete process—from data preparation and SQL analysis to DAX calculations and Power BI visualization—helped me connect technical skills with practical business problems.

One of the most interesting parts was developing the cohort retention analysis and customer segmentation logic, where getting the calculations right was just as important as presenting the results clearly.

This project represents my hands-on learning in data analytics and business intelligence, and I'm continuously looking to improve through practical projects and feedback.

Thank you for taking the time to explore my work!

**Mayank Sharma**

