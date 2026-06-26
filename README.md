<div align="center">

# 🛒 Amazon Products Sales Analysis Dashboard

### *Data-Driven Insights to Drive Revenue & Product Strategy*

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-FF6B35?style=for-the-badge&logo=microsoft&logoColor=white)
![CSV](https://img.shields.io/badge/Data_Source-CSV-217346?style=for-the-badge&logo=files&logoColor=white)

[![GitHub stars](https://img.shields.io/github/stars/kabirshaikh232/amazon-sales-analysis?style=social)](https://github.com/kabirshaikh232)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kabir_Shaikh-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/kabirshaikh232)

</div>

---

## 📌 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [🖼️ Dashboard Preview](#️-dashboard-preview)
- [📊 KPIs Tracked](#-kpis-tracked)
- [📈 Charts & Visualizations](#-charts--visualizations)
- [💼 Business Goals](#-business-goals)
- [🔧 Project Workflow](#-project-workflow)
- [💡 Key Insights](#-key-insights)
- [🗂️ Dataset Info](#️-dataset-info)
- [🚀 How to Use](#-how-to-use)
- [👨‍💻 About Me](#-about-me)

---

## 🎯 Project Overview

> **Goal:** Build an interactive Amazon Products Sales Analysis Dashboard in **Microsoft Power BI** using **Power Query**, **DAX**, and **Time Intelligence Functions** to monitor sales performance, product movement, and customer sentiment — empowering data-driven decisions across the business.

This dashboard gives Amazon sellers and business stakeholders a single pane of glass to **monitor**, **analyze**, and **act** on sales and product data — covering YTD & QTD performance, top products, category breakdowns, and weekly trends throughout FY 2024.

| 📋 Category | 📝 Details |
|-------------|-----------|
| **Tool** | Microsoft Power BI |
| **Data Source** | CSV File |
| **Data Period** | FY 2024 |
| **Report Type** | Sales Performance Dashboard |
| **Domain** | E-Commerce / Retail Analytics |

---

## 🖼️ Dashboard Preview

<div align="center">

![Amazon Sales Analysis Dashboard](./dashboard.png)

*📊 Full interactive dashboard built in Microsoft Power BI*

</div>

---

## 📊 KPIs Tracked

<table>
<tr>
<td align="center" width="25%">

### 💰 $2.18M
**YTD Sales**
*Year-to-date revenue*

</td>
<td align="center" width="25%">

### 📆 $811.09K
**QTD Sales**
*Quarter-to-date revenue*

</td>
<td align="center" width="25%">

### 📦 27.75K
**YTD Products Sold**
*Units moved YTD*

</td>
<td align="center" width="25%">

### ⭐ 19.42M
**YTD Reviews**
*Customer reviews tracked*

</td>
</tr>
</table>

### 📌 KPI Descriptions

<details>
<summary>💰 <b>YTD Sales</b> — Click to expand</summary>
<br>

- Monitors **total revenue generated** from January through the current period
- Powered by **YTD time intelligence DAX** functions for rolling calculations
- Helps track whether the business is on pace to meet its **annual revenue target**

</details>

<details>
<summary>📆 <b>QTD Sales</b> — Click to expand</summary>
<br>

- Tracks **quarterly revenue** for the current quarter
- Enables **quarter-over-quarter comparisons** to identify seasonal patterns
- Used to flag underperforming quarters early and trigger **promotional responses**

</details>

<details>
<summary>📦 <b>YTD Products Sold</b> — Click to expand</summary>
<br>

- Counts **total units sold** year-to-date across all product categories
- Helps optimize **inventory management** and avoid overstock/stockout situations
- Broken down by category to identify **high-velocity SKUs**

</details>

<details>
<summary>⭐ <b>YTD Reviews</b> — Click to expand</summary>
<br>

- Tracks **total customer reviews** submitted year-to-date
- High review volume indicates strong customer engagement and product visibility
- Used alongside sales data to spot products with **great reviews but low sales** (discovery problem) or **high sales but poor reviews** (quality issue)

</details>

---

## 📈 Charts & Visualizations

| # | 📊 Chart | 📝 Description |
|---|---------|--------------|
| 1 | 📉 **Sales by Month** | Line chart — monthly revenue trend to identify seasonal peaks and dips |
| 2 | 📊 **Sales by Week** | Column chart — weekly sales for short-term performance monitoring |
| 3 | 🗺️ **Sales by Product Category** | Heat map / text table — YTD Sales, QTD Sales, and % GT YTD Sales per category |
| 4 | 🥇 **Top 5 Products by YTD Sales** | Horizontal bar chart — highest-revenue products for the year |
| 5 | ⭐ **Top 5 Products by YTD Reviews** | Horizontal bar chart — most reviewed products to gauge customer engagement |

---

## 💼 Business Goals

### Strategic Objectives & Expected Impact

| 🎯 Goal | 📝 Description |
|--------|--------------|
| 💰 **Revenue Monitoring** | Track YTD & QTD sales to ensure financial targets are met and growth opportunities are identified early |
| 📦 **Inventory Optimization** | Use product movement data to improve stock management and prevent overstock or stockouts |
| ⭐ **Customer Satisfaction** | Leverage review analytics to understand sentiment, improve product quality, and enhance buyer experience |

### ✅ Key Business Decisions Enabled

- Identify top-performing product categories to **prioritize marketing spend**
- Use seasonal trends (monthly chart) to **plan promotional campaigns** ahead of peak seasons
- Analyse weekly dips to **react quickly** with targeted offers and pricing adjustments
- Focus investment on top-5 YTD Sales products for **maximum ROI**
- Use review data to identify products needing **quality improvement**
- Filter by quarter to **benchmark performance** period over period

---

## 🔧 Project Workflow

```
📋 Business          🔍 Understanding      🔗 Data Connection
   Requirement    →     of Data         →    (CSV → Power Query)
   Gathering
        ↓
🧹 Data Cleaning      📅 Date Tables        🏗️ Data Modelling
   & Quality Check  →    (Power Query)   →    (Relationships &
   (Power Query)                               Star Schema)
        ↓
➕ DAX Measures        📊 Visuals &          📈 Charts &
   (YTD, QTD,      →    Dashboard       →    Reports &
   Time Intelligence)    Layout               Insights ✅
```

<details>
<summary>🔍 <b>Step-by-step breakdown</b> — Click to expand</summary>
<br>

**Step 1 — Business Requirement Gathering**
> Define KPIs (YTD Sales, QTD Sales, Products Sold, Reviews) and charts needed by stakeholders.

**Step 2 — Understanding the Data**
> Explore the raw CSV: columns, data types, date ranges, and data quality issues.

**Step 3 — Data Connection (Power Query)**
> Import the CSV into Power BI via Power Query for a clean, refreshable pipeline.

**Step 4 — Data Cleaning & Quality Check (Power Query)**
> Remove nulls, fix data types, standardize column names, and handle duplicates.

**Step 5 — Date Tables (Power Query)**
> Build a full date/calendar table to enable accurate time-intelligence calculations.

**Step 6 — Data Modelling**
> Create relationships between the fact table and date table for accurate filtering and slicing.

**Step 7 — DAX Measures**
> Write calculated measures: YTD Sales, QTD Sales, YTD Products Sold, YTD Reviews, % GT YTD Sales — using `TOTALYTD`, `TOTALQTD`, `CALCULATE`, `FILTER`, text and date functions.

**Step 8 — Dashboard Layout & Visuals**
> Design the dark-themed layout, add slicers (Product Category, Quarter), and place all KPI cards, charts, and tables.

**Step 9 — Charts, Conditional Formatting & Insights**
> Apply conditional formatting (heat map on category table), format all visuals, and generate final insights.

</details>

---

## 💡 Key Insights

> 🔍 *What the data revealed after analysis:*

- 💰 **Men Shoes dominate revenue** — accounting for **43.18% of total YTD Sales** ($9.4M), making it the single highest-grossing category by a wide margin.

- 📷 **Camera is the #2 revenue driver** — at **22.62% GT YTD Sales** ($4.9M), cameras are a high-ticket category contributing significantly despite lower unit volume.

- 📈 **Sales peak in Q4** — the monthly line chart shows a sharp upward trend from October through December, confirming a classic holiday-season spike.

- 🥇 **Nikon leads by revenue** — Nikon W... ($34K) tops the Top 5 Products by YTD Sales chart, followed by Atomos ($28K) and Solid Gear ($27K).

- ⭐ **Vince Camuto dominates reviews** — with **96K YTD reviews**, Vince Camuto far outpaces all other products in customer engagement, signalling high visibility and conversion potential.

- 📦 **Mobile & Accessories underperforms** — at just **1.80% of YTD Sales** ($39K), this category may need pricing adjustment, better placement, or targeted promotion.

- 📊 **Weekly trend shows consistent growth** — the weekly column chart reveals a steady upward trajectory from Week 1 through Week 50, confirming sustained demand throughout the year.

---

## 🗂️ Dataset Info

<details>
<summary>📁 <b>Dataset Columns</b> — Click to expand</summary>
<br>

| Column | Description |
|--------|-------------|
| `Product_ID` | Unique product identifier |
| `Product_Name` | Name of the Amazon product |
| `Category` | Product category (Men Shoes, Camera, Men Clothes, etc.) |
| `Date` | Date of sale |
| `Sales` | Revenue generated from the sale |
| `Units_Sold` | Number of units sold |
| `Reviews` | Customer review count |
| `Quarter` | Sales quarter (Q1–Q4) |

</details>

---

## 🚀 How to Use

```bash
# 1. Clone this repository
git clone https://github.com/kabirshaikh232/amazon-sales-analysis.git

# 2. Open the Power BI file
Amazon_Sales_Analysis.pbix

# 3. If data doesn't load, go to:
#    Home → Transform Data → Data Source Settings
#    → Update the CSV file path to your local machine

# 4. Use the slicers to filter by:
#    → Product Category (Men Shoes, Camera, Men Clothes, Car Accessories, Mobile & Accessories)
#    → Quarter (Q1 / Q2 / Q3 / Q4)
```

> **Requirements:** Microsoft Power BI Desktop (latest version recommended). CSV data source must remain in the same folder or the path updated in Power Query.

---

## 👨‍💻 About Me

<div align="center">

**Kabir Shaikh** | Data Analyst

*BCA Graduate (2025) | Pursuing MCA @ DY Patil Technical & Agricultural University, Kolhapur*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kabirshaikh232-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/kabirshaikh232)
[![GitHub](https://img.shields.io/badge/GitHub-kabirshaikh232-181717?style=for-the-badge&logo=github)](https://github.com/kabirshaikh232)
[![Email](https://img.shields.io/badge/Email-shaikhkabir232@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shaikhkabir232@gmail.com)

</div>

---

<div align="center">

### ⭐ If this project helped you, please give it a star!

*Made with ❤️ and lots of DAX formulas*

</div>
