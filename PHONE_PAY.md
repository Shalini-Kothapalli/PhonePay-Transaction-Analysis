# 📊 PhonePe Transaction Analysis Dashboard

## 📌 Project Overview

The **PhonePe Transaction Analysis Dashboard** is an interactive Power BI project designed to analyze transaction performance, user behavior, payment status, service usage, and transaction trends.

The objective of this project is to transform raw transactional data into meaningful business insights through interactive visualizations, KPIs, DAX measures, filters, and report page tooltips.

---

## 📊 Dashboard Preview

![PhonePe Dashboard](images/phonepe-dashboard.png)

---

## 🎥 Interactive Dashboard Demo

Click the image below to watch the interactive dashboard demo:

[![Watch Dashboard Demo](images/phonepe-dashboard.png)](YOUR_VIDEO_LINK_HERE)

The demo showcases interactive slicers, payment-status filtering, dynamic KPIs, report page tooltips, Top-N analysis, and other dashboard interactions.

---

## 🎯 Key KPIs

| KPI | Value |
|---|---:|
| 💰 Total Transaction Value | ₹3.47bn |
| 🔄 Total Transactions | 300K |
| 👥 Unique Users | 108K |
| ✅ Successful Rate | 96% |

---

## 🔍 Dashboard Features

- 📅 Month-wise transaction analysis
- 💳 Payment Status analysis — Successful, Failed & Pending
- 📈 Transaction Value MoM analysis
- 🔄 Transaction Count MoM analysis
- 👥 Unique User analysis
- ✅ Successful Transaction Rate
- 🏆 Top 5 Users by Transaction Value
- 💰 Service-wise Transaction Value analysis
- 📆 Weekday vs Weekend analysis
- 👤 User Age Group analysis
- 📊 Monthly transaction trend analysis
- 🎯 Dynamic Top-N filtering
- 🖱️ Interactive Report Page Tooltips
- 🎛️ Interactive Month and Payment Status slicers
- 📉 Mini trend lines / sparklines for KPI analysis

---

## 🧮 DAX Measures

Some of the key DAX measures created for this project include:

```DAX
Total Transaction Value =
SUM(All_Transactions[Amount])

Total Transaction =
COUNTROWS(All_Transactions)

Success Rate =
DIVIDE(
    [Successful Transaction],
    [Total Transaction]
)

Trans Value Prev Month =
CALCULATE(
    [Total Transaction Value],
    DATEADD(Date_Table[Date], -1, MONTH)
)
```

Additional measures were created for:

- Transaction Value MoM %
- Transaction Count MoM %
- Successful Transactions
- Previous Month Transactions
- Unique Users
- Monthly Active Users

---

## 💡 Key Insights

- The dashboard analyzes approximately **300K transactions** with a total transaction value of around **₹3.47 billion**.
- The overall successful transaction rate is approximately **96%**.
- Transaction performance can be compared dynamically across different months.
- Payment status filters allow separate analysis of successful, failed, and pending transactions.
- Top users and services dynamically change according to the selected filters.
- Weekday vs weekend analysis helps identify transaction behavior across different parts of the week.
- Age-group analysis provides insights into user contribution across different customer segments.

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI**
- **Power Query**
- **DAX (Data Analysis Expressions)**
- **Data Modeling**
- **Data Visualization**
- **Business Intelligence**

---

## 📂 Repository Structure

```text
PhonePe-Transaction-Analysis/
│
├── PhonePe-Transaction-Analysis.pbix
├── README.md
├── dataset/
│   └── dataset.csv
│
├── images/
│   └── phonepe-dashboard.png
│
└── demo/
    └── phonepe-dashboard-demo.mp4
```

---

## 🚀 How to Use

1. Download the `.pbix` file from this repository.
2. Install Microsoft Power BI Desktop.
3. Open `PhonePe-Transaction-Analysis.pbix`.
4. Use the Month and Payment Status slicers to explore the dashboard.
5. Hover over visuals to explore interactive report page tooltips.

---

## 📚 Skills Demonstrated

`Power BI` `DAX` `Power Query` `Data Modeling` `Data Visualization` `Dashboard Design` `Data Analysis` `Business Intelligence`

---

## 👤 Author

**Md Arshad Raza**

Data Analyst Aspirant

⭐ If you found this project useful, consider giving the repository a star!
