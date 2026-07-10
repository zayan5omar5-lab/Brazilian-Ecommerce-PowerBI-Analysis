# Brazilian E-Commerce Public Dataset Analysis & Dashboard

## 📌 Project Overview
This project presents a comprehensive, data-driven analysis of a real-world Brazilian e-commerce dataset using **Power BI**, **DAX**, and data modeling techniques. The objective was to transform raw operational and sales transactions into actionable business insights by designing a highly professional, interactive 2-page dashboard. 

The analysis focuses on two primary business pillars: **Sales Performance** and **Logistical Efficiency**, exposing critical bottlenecks that directly impact customer retention and satisfaction.

---

## 📂 Dataset Source
> ⚠️ **Note on Data Size:** Due to GitHub's file size limitations for large datasets, the raw CSV files are not uploaded directly to this repository. You can download the complete official dataset from the following link:
> 
> 👉 **[Kaggle: Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)**

---

## 📊 Dashboard Visuals

### Page 1: Sales & Revenue Overview
![Sales Overview](Screenshots/photo_5947404119045773283_y.jpg)

### Page 2: Delivery & Operations Performance
![Delivery Operations](Screenshots/photo_5947404119045773284_y.jpg)

---

## 🛠️ Key Insights & Business Value

### 💰 1. Revenue & Sales Performance (Page 1)
* **High-Level Financials**: The platform generated a total revenue of **$13.59M** across **99K processed orders**, serving over **95K unique customers** with an Average Order Value (AOV) of **$137.75**.
* **Macro Trends**: A clear upward trend in monthly sales is observed from early 2017, peaking around early 2018 at **$0.99M**, indicating aggressive market acquisition.
* **Customer Preferences**: Credit cards are overwhelmingly the preferred payment method, driving **73.93%** of all transactions, followed by Boleto at **19.04%**.
* **Geographical Dominance**: Sales are heavily centralized in the state of **São Paulo (SP)**, contributing **$5.2M**—more than double its closest runner-up, Rio de Janeiro (RJ) at $1.8M.

### 🚚 2. Logistics & Customer Satisfaction (Page 2)
* **Delivery Performance**: Out of 99K total orders, **88K** were delivered on time or early, resulting in a solid **89.4% On-Time Delivery Rate**.
* **The Impact of Delays**: While delayed orders constitute a minor fraction (~8K orders), they have a catastrophic effect on user retention. A dual-axis combo chart reveals that when an order is delayed, the **Average Review Score plummets from 4.29 to a dismal 2.57**. This uncovers a direct operational mandate to optimize the delivery supply chain to protect brand reputation.

---

## 🏗️ Data Model & Tech Stack
* **Data Cleansing & ETL**: Handled initially via Power Query to optimize data types, remove duplicates, and properly structure date fields.
* **Data Modeling**: Implemented a robust Star Schema layout creating explicit 1-to-many relationships between dimension tables (Geographic, Monthly Trends, Payment Methods, and Logistics) and custom aggregated performance metrics.
* **DAX Formulas**: Designed custom measures to keep calculations dynamic, clean, and organized.

### Example DAX Measures Implemented:
```dax
// 1. Total Orders Formulated Dynamically
Total_Orders = COUNT(dashboard_kpis[order_id])

// 2. Calculating the Logistics Success Ratio
Delivery_Success_Rate = DIVIDE([On_Time_Orders], [Total_Orders], 0)
