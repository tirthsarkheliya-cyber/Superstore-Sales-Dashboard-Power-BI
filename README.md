[README (20).md](https://github.com/user-attachments/files/35602910/README.20.md)
<div align="center">

# 🛒 Superstore Sales

### 🔗 [**View Project File on Google Drive**](https://drive.google.com/file/d/1am-HdTvtwrTZNtdrH7Bn6mQxrNjDumJ7/view?usp=sharing)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-2E7D32?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

*An interactive Power BI dashboard that turns raw Superstore order data into clear sales, profit and regional insights.*

</div>

---

## 📑 Table of Contents
- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Technologies Used](#-technologies-used)
- [Dashboard Output](#-dashboard-output)
- [Program Flow](#-program-flow)
- [Key Insights](#-key-insights)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## ❓ Problem Statement

A retail Superstore records thousands of orders across multiple **regions**, **categories** and **sub-categories**. In raw tabular form it is hard to answer basic business questions:

- Which regions and categories bring the most **sales** and **profit**?
- Which products sell the most, and which ones lose money?
- How much do **discounts** affect profitability?

This project builds an interactive **Power BI dashboard** so management can monitor performance at a glance and drill down into order-level details.

---

## 🎯 Objectives

- ✅ Clean and model the **Sample – Superstore** dataset in Power BI.
- ✅ Show headline **KPIs**: Total Sales, Total Profit, Quantity Sold and Discount.
- ✅ Compare **Sales and Profit by Region**, **Category** and **Sub-Category**.
- ✅ Identify top-selling products using **Quantity by Product and Region**.
- ✅ Provide an **Order Details** page with customer, category, region and date filters.
- ✅ Deliver a clean, professional report theme for decision makers.

---

## 🛠️ Technologies Used

| Tool / Concept | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Data modelling and dashboard creation |
| **Power Query** | Data loading and cleaning |
| **DAX** | Measures and calculations |
| **Data Source** | Sample – Superstore dataset |
| **Visuals** | KPI cards, clustered bar charts, pie charts, multi-row cards, tables, slicers |
| **Custom Theme** | Executive Emerald Obsidian Pro |

---

## 📸 Dashboard Output

> 📌 Save your screenshots inside an `images/` folder using the file names below, and they will appear here automatically.

### 1️⃣ Executive Summary
KPI cards, regional sales and profit, category and sub-category analysis.

![Executive Summary](images/executive-summary.png)

### 2️⃣ Order Details
Order-level table with customer, category, region, order date, quantity, sales and profit.

![Order Details](images/order-details.png)

---

## 🔄 Program Flow

```mermaid
flowchart LR
    A[📂 Superstore Dataset] --> B[🧹 Power Query: Clean & Transform]
    B --> C[🧩 Data Model]
    C --> D[🧮 DAX Measures]
    D --> E[📊 Visuals & KPIs]
    E --> F[📄 Executive Summary Page]
    E --> G[📄 Order Details Page]
    F --> H[💡 Business Insights]
    G --> H
```

1. **Load** the Superstore data into Power BI.
2. **Clean and transform** it in Power Query.
3. **Create the data model** and DAX measures for Sales, Profit, Quantity and Discount.
4. **Design the Executive Summary page**: KPI cards, bar charts, pie charts, tables.
5. **Design the Order Details page**: detailed order table with filters.
6. **Apply the theme** and publish the final report.

---

## 💡 Key Insights

The dashboard helps you quickly see:

- 📍 Which **region** contributes the largest share of sales.
- 📦 Which **sub-categories** deliver high profit and which drag it down.
- 🏷️ How **discounts** relate to profit.
- 🧾 Individual order performance through the Order Details page.

---

## 📁 Project Structure

```
Superstore-Sales/
│
├── Superstore_Sales.pbix     # Power BI report file
├── images/
│   ├── executive-summary.png # Dashboard screenshot
│   └── order-details.png     # Order details screenshot
└── README.md
```

---

## ▶️ How to Run

1. Download `Superstore_Sales.pbix` from the [Google Drive link](https://drive.google.com/file/d/1am-HdTvtwrTZNtdrH7Bn6mQxrNjDumJ7/view?usp=sharing).
2. Open it with **Power BI Desktop**.
3. Explore the **Executive Summary** and **Order Details** pages and use the filters.

---

## 👨‍💻 Author

<div align="center">

**Tirth**

*Data Analytics | Power BI*

⭐ If you like this project, give it a star!

</div>
