<h1 align="center">REVENUE LEAKAGE INTELLIGENCE DASHBOARD</h1>

<p align="center">
  <em>Finding the gaps between revenue generated and revenue protected.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/POWER%20BI-1C493F?style=flat-square&logo=powerbi&logoColor=F2CBA5"/>
  <img src="https://img.shields.io/badge/DAX-1C493F?style=flat-square"/>
  <img src="https://img.shields.io/badge/POWER%20QUERY-1C493F?style=flat-square"/>
</p>

<p align="center">
  <a href="#the-dashboard">THE DASHBOARD</a>&nbsp;&nbsp; · &nbsp;&nbsp;
  <a href="#the-analytical-lens">THE ANALYSIS</a>&nbsp;&nbsp; · &nbsp;&nbsp;
  <a href="#project-details">PROJECT DETAILS</a>
</p>

---

### THE IDEA

Revenue leakage rarely announces itself. It hides in discount decisions, pricing exceptions and refund irregularities.

This project turns transactional sales data into an investigation-ready Power BI experience — helping identify unusual financial patterns, understand where they occur, and determine which transactions deserve attention.

<br/>

## THE DASHBOARD

Three perspectives. One business problem.

### 01 &nbsp; / &nbsp; EXECUTIVE OVERVIEW

**The business at a glance.**

Revenue performance, profitability, order activity and potential leakage indicators in one consolidated view.

<img src="https://raw.githubusercontent.com/Premsharan410/Revenue-Leakage-Intelligence-Dashboard/refs/heads/main/Screenshots/Overview.png" width="100%" alt="Executive Overview dashboard"/>

### 02 &nbsp; / &nbsp; LEAKAGE ANALYSIS

**Where are the exceptions concentrated?**

Explore potential leakage across products, categories, regions, sales channels and time periods.

<img src="https://raw.githubusercontent.com/Premsharan410/Revenue-Leakage-Intelligence-Dashboard/refs/heads/main/Screenshots/Leakage%20Analysis.png" width="100%" alt="Leakage Analysis dashboard"/>

### 03 &nbsp; / &nbsp; TRANSACTION INVESTIGATION

**Move from patterns to individual records.**

Filter transactions, inspect suspicious patterns and identify records requiring further review.

<img src="https://raw.githubusercontent.com/Premsharan410/Revenue-Leakage-Intelligence-Dashboard/refs/heads/main/Screenshots/Transaction.png" width="100%" alt="Transaction Investigation dashboard"/>

---

## THE ANALYTICAL LENS

The analysis is built around three business rules.

| SIGNAL | DETECTION LOGIC |
|:---|:---|
| **01 — Discount** | Discount percentage exceeds 30% |
| **02 — Pricing** | Selling price falls below unit cost |
| **03 — Refund** | Refund amount exceeds transaction value |

<details>
<summary><strong>Explore the calculation logic</strong></summary>

**Discount leakage**

`Quantity × List Price × (Actual Discount − 30%)`

**Pricing leakage**

`Quantity × (Unit Cost − Selling Price)`

**Refund leakage**

`Refund Amount − Transaction Value`

**Potential leakage**

`Discount Leakage + Pricing Leakage + Refund Leakage`

Only transactions meeting the respective conditions contribute to each calculation.

</details>

## FROM RAW DATA TO DECISIONS

<p align="center">
  <strong>TRANSACTION DATA</strong>
  <br/>↓<br/>
  <strong>POWER QUERY · CLEAN & TRANSFORM</strong>
  <br/>↓<br/>
  <strong>DATA MODELING · DAX MEASURES</strong>
  <br/>↓<br/>
  <strong>LEAKAGE IDENTIFICATION</strong>
  <br/>↓<br/>
  <strong>INTERACTIVE ANALYSIS & INVESTIGATION</strong>
</p>

## PROJECT DETAILS

| | |
|:---|:---|
| **Domain** | Business Intelligence & Data Analytics |
| **Platform** | Microsoft Power BI |
| **Data preparation** | Power Query |
| **Calculations** | DAX |
| **Data source** | Transactional CSV dataset |
| **Report pages** | 3 |
| **Analysis focus** | Discount, pricing & refund exceptions |

### REPOSITORY

```text
Revenue-Leakage-Intelligence/
│
├── Dashboard/
│   └── Revenue Leakage Intelligence Dashboard.pbix
│
├── Dataset/
│   └── revenue_leakage_transactions.csv
│
├── Screenshots/
│   ├── Overview.png
│   ├── Leakage Analysis.png
│   └── Transaction.png
│
└── README.md
```

**Explore the report:** Download `Revenue_Leakage.pbix` from the Dashboard folder and open it using Microsoft Power BI Desktop.

> [!IMPORTANT]
> Potential leakage represents rule-based estimates for investigation. It is not proof of fraud, confirmed financial loss, or recoverable revenue. The 30% discount threshold is a project-defined analytical assumption.

---

<p align="center">
  <strong>PREM PATEL</strong>
  <br/>
  <sub>Computer Science & Engineering · Data Analytics · Business Intelligence</sub>
  <br/><br/>
  <em>Turning data into better questions, and better questions into decisions.</em>
</p>
