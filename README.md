
# ☕ Coffee Sales Analysis Dashboard

## 📌 Overview
This project is an **Interactive Power BI dashboard** designed to analyze coffee shop sales data. It provides insights into revenue trends, top-selling coffee products, payment method distribution, and key performance metrics.

<img width="1914" height="1005" alt="image" src="https://github.com/user-attachments/assets/fd350089-1ffd-41a6-9ee4-b4621defe5d7" />


## 🔍 Features
- **Revenue Analysis** by coffee type with dynamic subtitle (e.g., *“Latte is leading followed by Americano with Milk”*).
- **Monthly Revenue Trend** to track seasonality and growth.
- **Payment Method Breakdown** (Card vs Cash).
- **Key KPIs**:
  - Total Revenue
  - Average Transaction Value
  - Total Transactions
  - Number of Card & Cash Payments
  - Total Products Sold
- **Interactive Filters** for date range and coffee types.

## 🛠 Data Model
- **Fact Table**: `Main` (transactions)
- **Dimensions**:
  - Coffee (`coffee_name`)
  - Cash Type (`payment method`)
  - Date (`Year`, `Month`, `Day`)
- **Relationships**: Star schema for optimized performance.

## 📊 Dashboard Highlights
- Bar chart: Revenue by Coffee Type
- Line chart: Revenue by Month
- Donut chart: Payment Method Split
- Dynamic subtitle for top-performing coffee products
- Slicers for date and coffee type

## 🚀 How to Use
1. Clone the project.
2. Open in Power BI Desktop.
3. Connect to your dataset or use the provided sample data.
4. Explore the dashboard and apply filters.
