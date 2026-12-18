
# Amazon Sales Analytics Dashboard | Microsoft Excel Project

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-Portfolio-blue?style=for-the-badge)
![Records](https://img.shields.io/badge/Records-128%2C969-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

## Project Overview

This project presents an interactive Amazon India Sales Analytics Dashboard developed entirely using Microsoft Excel.

The objective was to transform a large, raw transactional dataset into a structured analytical solution that provides meaningful insights into product performance, geographic distribution, order fulfilment, operational efficiency, and data quality.

The project demonstrates the practical application of Excel in data cleaning, exploratory data analysis, business intelligence, KPI development, data visualisation, and analytical reporting.

---

## Dashboard Preview

### 1. Executive Dashboard
Provides a consolidated overview of marketplace performance through key performance indicators, transaction trends, and business summaries.

![Executive Dashboard](dashboard-screenshots/executive-dashboard.png)

### 2. Product Analysis Dashboard
Examines product category contributions, leading SKUs, product sizes, and transaction distribution.

![Product Analysis](dashboard-screenshots/product-analysis.png)

### 3. Geographic Analysis Dashboard
Explores marketplace activity across states, regions, and cities to identify major geographic contributors.

![Geographic Analysis](dashboard-screenshots/geographic-analysis.png)

### 4. Operations Analysis Dashboard
Examines order statuses, fulfilment methods, courier status, sales channels, and other operational indicators.

![Operations Analysis](dashboard-screenshots/operations-analysis.png)

### 5. Data Quality Dashboard
Presents data-quality classifications, missing values, inconsistencies, and reconciliation results.

![Data Quality](dashboard-screenshots/data-quality.png)

---

## Project Objectives

The project was designed to address the following analytical objectives:

- Evaluate overall marketplace transaction performance.
- Identify leading product categories and high-performing SKUs.
- Examine geographic sales distribution and regional contributions.
- Analyse order statuses and fulfilment performance.
- Investigate courier status and sales channel distribution.
- Identify missing values, duplicate records, and data inconsistencies.
- Develop interactive dashboards for business performance monitoring.
- Validate analytical results through data reconciliation.

---

## Dataset Overview

The analysis uses an Amazon India Sales Report dataset covering the period from 31 March to 29 June 2022.

| Dataset Attribute | Description |
|---|---|
| Dataset | Amazon Sales Report |
| Marketplace | Amazon India |
| Original Records | 128,975 |
| Exact Duplicate Records Removed | 6 |
| Cleaned Transaction Lines | 128,969 |
| Distinct Order IDs | 120,378 |
| Reporting Period | 31 March – 29 June 2022 |
| Currency | Indian Rupee (INR) |

The dataset contains information relating to:

- Order IDs and order dates
- Product categories and SKUs
- Product sizes and quantities
- Transaction amounts
- Order statuses
- Fulfilment methods
- Courier statuses
- Shipping locations
- Sales channels
- Business-to-business transactions

---

## Tools & Technologies

**Primary Tool: Microsoft Excel**

The following Excel features and analytical techniques were applied:

| Tool / Technique | Application |
|---|---|
| Power Query | Data preparation and cleaning workflow |
| Excel Tables | Structured data management |
| SUMIFS | Conditional aggregation |
| COUNTIFS | Conditional counting |
| INDEX & MATCH | Lookup and analytical calculations |
| IF & IFERROR | Logical conditions and error handling |
| UNIQUE | Distinct-order calculations |
| Data Validation | Interactive metric-selection controls |
| Excel Charts | Business data visualisation |
| Formula-driven Calculations | KPI development and dashboard reporting |
| Data Reconciliation | Validation of analytical outputs |

---

## Workbook Structure

The Excel workbook is organised into nine worksheets:

| Worksheet | Description |
|---|---|
| Read Me | Project introduction, navigation, and usage instructions |
| Executive Dashboard | Overall marketplace performance and key indicators |
| Product Analysis | Category, SKU, and product-size analysis |
| Geographic Analysis | State, regional, and city-level analysis |
| Operations Analysis | Order status, fulfilment, courier, and channel analysis |
| Data Quality | Missing values, inconsistencies, and reconciliation |
| Methodology | Data preparation procedures, definitions, and assumptions |
| Cleaned Data | Complete cleaned transaction-level dataset |
| Calc | Supporting calculations and chart data |

---

## Key Performance Indicators

The analysis produced the following headline results:

| KPI | Result |
|---|---:|
| Total Recorded Amount | ₹78,590,043.30 |
| Transaction Lines | 128,969 |
| Distinct Orders | 120,378 |
| Missing Amount Records | 7,792 |
| Cancelled Transaction Lines | 18,329 |

**Metric definition:** Total Recorded Amount represents the sum of populated Amount values in the dataset across transaction statuses. It is not equivalent to recognised revenue, profit, or cash collected.

---

## Key Business Insights

### 1. Product Performance

The Set category generated the highest recorded amount, contributing approximately 49.88% of the total.

| Product Category | Recorded Amount | Contribution |
|---|---:|---:|
| Set | ₹39.20M | 49.88% |
| Kurta | ₹21.30M | 27.10% |
| Western Dress | ₹11.22M | 14.27% |
| Top | ₹5.35M | 6.80% |

**Insight:** Recorded transaction value is concentrated in a relatively small number of product categories, particularly Set and Kurta.

### 2. Geographic Performance

The geographic analysis identified the following leading locations:

| Location | Recorded Amount |
|---|---:|
| Maharashtra | ₹13.33M |
| Karnataka | ₹10.48M |
| Bengaluru | ₹8.16M |

**Insight:** Maharashtra and Karnataka were major contributors to recorded marketplace transaction value, while Bengaluru emerged as the leading city in the analysis.

### 3. Order and Operational Performance

The analysis identified 18,329 transaction lines with a Cancelled status.

These transactions accounted for approximately ₹6.92 million in recorded amount.

**Insight:** Order status must be considered when interpreting transaction value. Including cancelled transactions in the overall recorded amount does not mean they represent completed sales.

The operational dashboard also examines fulfilment methods, courier statuses, sales channels, shipping service levels, and B2B transactions.

### 4. Data Quality Assessment

The data-quality assessment identified several issues requiring attention.

| Data Quality Finding | Records |
|---|---:|
| Missing Amount | 7,792 |
| Zero Amount | 2,343 |
| Zero Quantity (primary classification) | 5,136 |
| Geographic Records Flagged for Review | 37 |
| Shipping State Labels Corrected | 162 |
| Exact Duplicate Records Removed | 6 |

Missing and zero values were investigated rather than automatically replaced or deleted.

This approach helped preserve the integrity of the underlying dataset while making data limitations visible.

### 5. Data Validation and Reconciliation

Reconciliation checks were incorporated to compare dashboard calculations against the cleaned transaction dataset.

The inspected workbook's reconciliation checks returned **OK**, supporting consistency across the principal analytical summaries.

---

## Dashboard Features

The project contains four analytical dashboards supported by 13 visualisations.

Key features include:

- Executive-level KPI reporting.
- Product category and SKU comparisons.
- Geographic performance analysis.
- Operational and fulfilment analysis.
- Daily transaction trends.
- Multiple chart types, including bar, line, and doughnut charts.
- Interactive metric-selection dropdowns.
- Formula-driven calculations and supporting tables.
- Dedicated data-quality monitoring.

The metric-selection controls allow users to switch between:

1. Transaction Lines
2. Recorded Amount (INR)

This provides different perspectives on marketplace activity.

---

## Data Cleaning & Methodology

The project followed a structured data analytics workflow.

### Stage 1: Data Preparation

- Inspected the original dataset.
- Removed six exact duplicate records.
- Removed unnecessary columns.
- Standardised column names.
- Corrected data types and date formats.
- Investigated missing values.
- Applied text-cleaning and standardisation techniques.
- Investigated and standardised geographic labels.

### Stage 2: Data Quality Assessment

- Investigated missing and zero values.
- Examined unusual quantities and transaction amounts.
- Applied business-rule validation.
- Classified data-quality exceptions.
- Reviewed geographic inconsistencies.
- Preserved legitimate missing values.
- Documented unresolved exceptions.

### Stage 3: Exploratory Data Analysis

- Developed analytical calculations.
- Evaluated transaction patterns.
- Examined product and geographic performance.
- Analysed operational indicators.
- Developed key performance indicators.

### Stage 4: Dashboard Development

- Designed four analytical dashboards.
- Created supporting calculation tables.
- Developed multiple visualisations.
- Implemented interactive metric selectors.
- Organised the workbook for easier navigation.

### Stage 5: Validation

- Reconciled dashboard figures against the cleaned dataset.
- Reviewed formula outputs.
- Checked analytical consistency.
- Documented assumptions and limitations.

---

## Important Analytical Limitations

To ensure responsible interpretation of the findings, the following limitations should be considered:

1. **Recorded Amount is not profit:** The dataset does not contain sufficient cost information to calculate profitability or profit margins.

2. **Recorded Amount is not necessarily recognised revenue:** Transactions with different order statuses are included where Amount is populated.

3. **Cancelled transactions:** Amounts associated with cancelled transactions should not be interpreted as completed sales or collected payments.

4. **Transaction Lines vs. Orders:** Multiple transaction lines may belong to the same Order ID. Therefore, transaction-line counts and distinct-order counts are different metrics.

5. **Data Quality:** Some geographic records remain flagged for investigation.

6. **Refreshability:** The published workbook contains the prepared dataset and analytical calculations. It does not include an embedded, refreshable Power Query pipeline.

7. **Ranking Maintenance:** The predefined Top 15 SKU and Top 20 City ranking lists require maintenance when new data is introduced.

These limitations are documented to support transparency and responsible business interpretation.

---

## Skills Demonstrated

This project demonstrates practical skills in:

- Data Cleaning and Preparation
- Data Quality Assessment
- Exploratory Data Analysis
- Microsoft Excel
- Power Query
- Excel Formula Engineering
- KPI Development
- Dashboard Design
- Business Intelligence
- Data Visualisation
- Geographic Analysis
- Operational Analysis
- Data Validation and Reconciliation
- Business Insight Communication

---

## Project Deliverable

**Excel Workbook:** `Amazon_Sales_Analytics_Project.xlsx`

The workbook contains the cleaned transaction dataset, supporting calculations, analytical worksheets, interactive dashboards, data-quality assessments, and methodology documentation.

---

## Conclusion

This project demonstrates how Microsoft Excel can be used to transform a large and imperfect transactional dataset into a structured analytical reporting solution.

Beyond dashboard development, the project emphasises the importance of data accuracy, transparent assumptions, appropriate business metrics, and the validation of analytical results.

It represents a practical demonstration of my developing capabilities in data analytics, business intelligence, and data-driven problem-solving.

---

## Author

**Kweku Issaka**

Aspiring Data Analyst | Business Intelligence | Microsoft Excel

Interested in transforming raw data into meaningful insights that support better business decisions.

**GitHub:** [Explore My Projects](https://github.com/1i2s3s4a5k6a)

**LinkedIn:** [Connect with Me](https://www.linkedin.com/)

---

*Thank you for exploring my project. Feedback, suggestions, and professional connections are welcome.*
