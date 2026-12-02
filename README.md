[README (21).md](https://github.com/user-attachments/files/35725623/README.21.md)
<div align="center">

# 🛒 Superstore Sales

### 🎥 [▶️ Watch the Video Recording](https://drive.google.com/file/d/1am-HdTvtwrTZNtdrH7Bn6mQxrNjDumJ7/view?usp=sharing)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-2E7D32?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interactive-Dashboard-E91E63?style=for-the-badge)

**An interactive Power BI dashboard that turns Superstore sales data into clear, actionable business insights.**

</div>

---

## 📑 Table of Contents

- [🎥 Video Recording](#-video-recording)
- [❓ Problem Statement](#-problem-statement)
- [🎯 Objectives](#-objectives)
- [🛠️ Technologies Used](#️-technologies-used)
- [🔄 Program Flow](#-program-flow)
- [📊 Dashboard Output](#-dashboard-output)
- [💡 Key Insights](#-key-insights)
- [📁 Project Structure](#-project-structure)
- [🚀 How to Run](#-how-to-run)
- [👨‍💻 Author](#-author)

---

## 🎥 Video Recording

> 🎬 **Full project walkthrough:** [Click here to watch the video recording](https://drive.google.com/file/d/1am-HdTvtwrTZNtdrH7Bn6mQxrNjDumJ7/view?usp=sharing)

---

## ❓ Problem Statement

Superstore handles thousands of orders across multiple **regions**, **categories**, **sub-categories** and **customer segments**. In raw spreadsheet form, it is hard to answer important questions such as:

- 📉 Which regions and categories generate the most **sales** and **profit**?
- 💸 Are **discounts** reducing profitability?
- 📦 Which products and sub-categories sell the most **quantity**?
- 👥 Which customers and segments contribute the most to the business?

Without a visual, interactive view, decision-makers waste time digging through rows of data and may miss **loss-making areas** and **growth opportunities**.

> **This project solves that by building a Power BI dashboard that summarizes the data in one place and lets users filter and explore it instantly.**

📸 **Output Preview**

<!-- Add your screenshot below -->
![Problem Statement Output](images/problem-statement.png)

---

## 🎯 Objectives

- ✅ Analyze overall **Sales**, **Profit**, **Quantity** and **Discount** using KPI cards
- ✅ Compare **region-wise** sales and profit performance
- ✅ Identify top and bottom performing **categories** and **sub-categories**
- ✅ Find the best-selling **products** by quantity
- ✅ Understand the impact of **discounts** on profit
- ✅ Provide **slicers/filters** (Region, Category, Sub Category) for interactive exploration
- ✅ Offer a detailed **Order Details** page with customer, segment, and date-level data

📸 **Output Preview**

![Objectives Output](images/objectives.png)

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 📊 **Microsoft Power BI Desktop** | Building the interactive dashboard and reports |
| 🧮 **DAX** | Measures and calculations (Sum of Sales, Profit, Quantity, Avg Discount) |
| 🔧 **Power Query** | Data loading, cleaning, and transformation |
| 🗃️ **Excel / Sample Superstore Dataset** | Source data |
| 🎨 **Custom Theme (Executive Emerald Obsidian Pro)** | Professional dashboard look and feel |

**Visuals used:** KPI Cards • Multi-row Card • Clustered Bar Chart • Pie Chart • Slicers • Detail Table

📸 **Output Preview**

![Technologies Output](images/technologies.png)

---

## 🔄 Program Flow

```mermaid
flowchart LR
    A[📥 Load Superstore Data] --> B[🔧 Clean & Transform<br/>Power Query]
    B --> C[🗂️ Build Data Model]
    C --> D[🧮 Create DAX Measures]
    D --> E[📊 Design Visuals<br/>Cards, Bars, Pie]
    E --> F[🎛️ Add Slicers & Filters]
    F --> G[📄 Create Pages<br/>Executive Summary + Order Details]
    G --> H[🚀 Insights & Reporting]
```

**Step-by-step:**

1. 📥 **Import data** – Load the Sample Superstore dataset into Power BI
2. 🔧 **Clean & transform** – Fix data types, handle nulls, prepare the date hierarchy
3. 🗂️ **Data modeling** – Prepare fields (Sales, Profit, Quantity, Discount, Region, Category, etc.)
4. 🧮 **DAX measures** – Create totals and averages for KPIs
5. 📊 **Visualization** – Build KPI cards, bar charts, and pie charts
6. 🎛️ **Interactivity** – Add slicers for Region, Category and Sub Category
7. 📄 **Report pages** – Executive Summary page and Order Details page
8. 💡 **Analysis** – Draw insights from the final dashboard

📸 **Output Preview**

![Program Flow Output](images/program-flow.png)

---

## 📊 Dashboard Output

### 📄 Page 1 — Executive Summary

High-level view of the business with KPIs (Sales, Profit, Quantity, Discount), Region-wise sales, Category vs Region comparison, Sub-category profit and product quantity share.

![Executive Summary](images/executive-summary.png)

### 📄 Page 2 — Order Details

Detailed drill-down table with Order Code, Customer Name, Segment, Category, Sub Category, Region, Sales, Profit, Quantity and order date hierarchy.

![Order Details](images/order-details.png)

---

## 💡 Key Insights

- 🌍 Region-wise comparison shows which markets drive revenue and which lag behind
- 💰 Sales growth does not always mean profit growth — some sub-categories sell well but earn less
- 🏷️ High discounts can reduce profit margins
- 📦 A few products account for a large share of total quantity sold

> *(Update these points with the exact numbers from your dashboard.)*

---

## 📁 Project Structure

```
📦 Superstore-Sales
 ┣ 📊 Superstore_Sales.pbix     # Power BI dashboard file
 ┣ 📂 images                    # Output screenshots
 ┃ ┣ 🖼️ problem-statement.png
 ┃ ┣ 🖼️ objectives.png
 ┃ ┣ 🖼️ technologies.png
 ┃ ┣ 🖼️ program-flow.png
 ┃ ┣ 🖼️ executive-summary.png
 ┃ ┗ 🖼️ order-details.png
 ┗ 📄 README.md
```

---

## 🚀 How to Run

1. 📥 Download or clone this repository
2. 🖥️ Install **Power BI Desktop** (free from Microsoft)
3. 📂 Open `Superstore_Sales.pbix`
4. 🎛️ Use the slicers and click on visuals to explore the data
5. 🎥 Or simply [watch the video recording](https://drive.google.com/file/d/1am-HdTvtwrTZNtdrH7Bn6mQxrNjDumJ7/view?usp=sharing)

---

## 👨‍💻 Author

<div align="center">

### **Tirth**

📊 Power BI • Data Analysis • Dashboard Design

⭐ *If you like this project, don't forget to give it a star!* ⭐

</div>
