# Revenue Leakage Intelligence Dashboard

<p align="center">
  <strong>Turning Transaction Data into Actionable Business Insights</strong>
</p>

<p align="center">
  An interactive Power BI dashboard designed to identify potential revenue leakage, investigate transaction-level anomalies, and support data-driven business decisions.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Cleaning-5B9BD5?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DAX-Data%20Modeling-8A5CF6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-2E8B57?style=for-the-badge" />
</p>

---

## Overview

Revenue leakage is a common business challenge where organizations lose potential revenue through excessive discounts, incorrect pricing, and refund irregularities.

This project presents a **Revenue Leakage Intelligence Dashboard** built using Microsoft Power BI. It transforms transactional sales data into an interactive analytical solution that helps identify unusual financial patterns, quantify potential leakage, and investigate individual transactions.

The dashboard follows a three-layer analytical approach:

- **Monitor:** Understand overall revenue performance and identify potential leakage.
- **Analyze:** Explore leakage patterns across products, regions, categories, and sales channels.
- **Investigate:** Drill down into individual transactions to identify records that require further review.

The objective is not simply to visualize sales data, but to demonstrate how business intelligence can help identify areas that deserve attention.

## Dashboard Preview

### 01. Executive Overview

Get a high-level view of business performance through key financial indicators, revenue trends, and potential leakage metrics.

![Executive Overview](Screenshots/overview.png)

### 02. Leakage Analysis

Explore potential revenue leakage across different dimensions, including products, regions, categories, time periods, and sales channels.

![Leakage Analysis](Screenshots/leakage-analysis.png)

### 03. Transaction Investigation

Inspect individual transactions using interactive filters and investigation flags to identify unusual discounts, below-cost sales, and abnormal refunds.

![Transaction Investigation](Screenshots/transaction-investigation.png)

---

## Business Problem

Organizations process thousands of transactions across multiple sales channels. However, unusual pricing decisions, excessive discounts, and refund irregularities can go unnoticed when transactions are examined individually.

This project addresses three key business questions:

1. **Discount Leakage:** Are transactions receiving discounts beyond an acceptable threshold?
2. **Pricing Leakage:** Are products being sold below their unit cost?
3. **Refund Leakage:** Are refund amounts exceeding the original transaction value?

By identifying these exceptions, the dashboard helps prioritize transactions for further investigation.

## Key Analytical Features

| Feature | Description |
|---|---|
| Revenue Monitoring | Track total revenue, gross profit, orders, and refunds. |
| Discount Analysis | Identify transactions with discounts exceeding 30%. |
| Pricing Analysis | Detect transactions where selling price is below unit cost. |
| Refund Analysis | Identify refunds exceeding transaction value. |
| Channel Analysis | Compare potential leakage across sales channels. |
| Product Analysis | Identify products contributing to potential leakage. |
| Transaction Investigation | Filter and inspect individual flagged transactions. |
| Interactive Filtering | Explore results using date, category, region, and other filters. |

## Key Performance Indicators

The dashboard uses the following measures to evaluate business performance:

| KPI | Purpose |
|---|---|
| Total Revenue | Total sales value based on quantity and selling price. |
| Gross Profit | Revenue minus product cost. |
| Total Orders | Distinct number of transactions. |
| Total Refunds | Total refund amount recorded. |
| Potential Leakage | Combined estimated amount from the three leakage rules. |
| Leakage Percentage | Potential leakage as a percentage of revenue. |
| Affected Orders | Distinct transactions triggering at least one leakage rule. |

## Leakage Calculation Methodology

The project uses three rule-based calculations to estimate potential revenue leakage.

**1. Discount Leakage**

Identifies the discount amount exceeding the defined 30% threshold.

`Discount Leakage = Quantity × List Price × (Actual Discount % − 30%)`

Applied only when the actual discount exceeds 30%.

**2. Pricing Leakage**

Identifies the difference between unit cost and selling price when a product is sold below its unit cost.

`Pricing Leakage = Quantity × (Unit Cost − Selling Price)`

Applied only when Selling Price is less than Unit Cost.

**3. Refund Leakage**

Identifies the refund amount exceeding the original transaction value.

`Refund Leakage = Refund Amount − (Quantity × Selling Price)`

Applied only when the refund exceeds the transaction value.

**Overall Potential Leakage**

`Potential Leakage = Discount Leakage + Pricing Leakage + Refund Leakage`

**Leakage Percentage**

`Leakage % = (Potential Leakage / Total Revenue) × 100`

These calculations represent rule-based potential leakage indicators. They should not be interpreted as confirmed financial losses or proven fraudulent activity.

## Technology Stack

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Measures, calculated columns, and business calculations |
| CSV / Excel | Transactional data source |

## Data Preparation

The project uses a transactional dataset containing sales, pricing, product, customer, channel, and refund-related information.

The dataset includes fields such as:

- Transaction ID
- Transaction Date
- Customer ID
- Product and Category
- Region and Sales Channel
- Quantity
- List Price and Selling Price
- Discount Percentage
- Unit Cost
- Refund Amount
- Return Flag
- Payment Status

Data preparation involved:

- Removing duplicate transaction records.
- Handling missing categorical values.
- Correcting data types.
- Preparing fields for analysis.
- Creating calculated measures and investigation flags.

## Project Workflow

```text
Transactional Dataset
        |
        v
Data Cleaning & Transformation
        |
        v
Power Query
        |
        v
Data Modeling & DAX
        |
        v
Revenue Leakage Calculations
        |
        v
Interactive Dashboard
        |
        v
Transaction Investigation
```

## Key Business Insights

The dashboard is designed to help business users:

- Identify sales channels with comparatively higher potential leakage.
- Recognize products and categories contributing to unusual financial patterns.
- Monitor changes in potential leakage over time.
- Identify transactions requiring further review.
- Compare potential leakage against overall revenue to avoid misleading conclusions from absolute amounts alone.

Actual findings should be interpreted in the context of transaction volume, revenue, and the selected filters.

## Repository Structure

```text
Revenue-Leakage-Intelligence-Dashboard/
│
├── Dashboard/
│   └── Revenue_Leakage.pbix
│
├── Dataset/
│   └── revenue_leakage_transactions.csv
│
├── Screenshots/
│   ├── overview.png
│   ├── leakage-analysis.png
│   └── transaction-investigation.png
│
└── README.md
```

## How to Explore the Project

1. Clone or download this repository.
2. Open the `Dashboard` folder.
3. Download `Revenue_Leakage.pbix`.
4. Open the file using Microsoft Power BI Desktop.
5. Interact with the report using slicers, filters, charts, and the transaction investigation table.

**Note:** Power BI Desktop is required to interact with the original `.pbix` report. The screenshots above provide a preview of the dashboard.

## Project Limitations

- Leakage identification is based on predefined business rules.
- The 30% discount threshold is an analytical assumption, not a universal industry standard.
- Selling below unit cost does not automatically mean a business has incurred a loss after considering other business factors.
- Refund irregularities require additional investigation and validation.
- Potential leakage values are estimates, not verified recoverable amounts.

## Future Enhancements

- Integrate SQL-based transaction data sources.
- Automate data refresh and reporting.
- Introduce configurable business thresholds.
- Add more advanced anomaly detection techniques.
- Develop transaction-level drill-through analysis.

## Author

**Prem Patel**

B.Tech Computer Science & Engineering

Interested in Data Analytics, Data Engineering, and Business Intelligence.

<p align="center">
  <strong>Built with Microsoft Power BI</strong>
  <br/>
  Transforming raw data into meaningful business insights.
</p>
