# Brazilian E-Commerce Sales & Logistics Analytics Dashboard 🇧🇷📊

📌 **Project Overview**  
An end-to-end Power BI E-Commerce Analytics project built using the Brazilian E-Commerce Public Dataset by Olist. The goal was not simply to visualize sales performance, but to connect revenue, customer behavior, and logistics performance to understand how operational decisions directly impact customer satisfaction.

The analysis focuses on two critical business questions:
1. **Where is the business generating revenue?**
2. **Where are operational issues affecting the customer experience?**

---

## 🖼️ Dashboard Preview

<p align="center">
  <img src="Screenshots/photo_5947404119045773283_y.jpg" alt="Sales & Revenue Overview" width="100%">
</p>

---

## 📊 Executive Business Overview

The analysis covers the following portfolio performance metrics:

| Metric | Performance Value |
| :--- | :--- |
| **💰 Total Revenue** | **$13.59M** |
| **🛒 Total Orders** | **99K** |
| **👥 Unique Customers** | **95K+** |
| **💵 Average Order Value (AOV)** | **$137.75** |
| **🚚 On-Time Delivery Rate** | **89.4%** |

At first glance, the business shows strong sales growth and a high on-time delivery rate. However, deeper analysis revealed a strong correlation between delivery performance and customer review scores.

---

## 🔎 Key Business Insights

### 1️⃣ Sales Are Growing — But Concentration Risk Exists
Monthly sales show a clear upward trend from early 2017, peaking at approximately **$0.99M** in early 2018. However, revenue generation is heavily concentrated geographically:

* **🇧🇷 São Paulo:** Generates **~$5.2M** in sales — more than double the contribution of the second-largest market (*Rio de Janeiro at $1.8M*).

💡 **Business Implication:**  
The strong performance in São Paulo represents both a core revenue engine and a potential concentration risk. Lenders and strategy teams can analyze the underlying drivers (customer density, delivery infrastructure, product availability) to replicate success in secondary states.

---

### 💳 2️⃣ Credit Cards Dominate Payment Methods
* **Credit Card:** **73.93%** of transactions
* **Boleto:** **19.04%** of transactions

💡 **Business Opportunity:**  
Optimize checkout experiences by tailoring promotions, offering flexible installment-based options, and introducing payment-method incentives.

---

### 🚚 3️⃣ Delivery Delays Directly Harm Customer Experience
While the overall **On-Time Delivery Rate is 89.4%** (~88K orders delivered on time), connecting logistics performance with customer reviews reveals a critical drop in satisfaction:

<p align="center">
  <img src="Screenshots/photo_5947404119045773283_y.jpg" alt="Delivery & Operations Performance" width="100%">
</p>

* **On-Time Orders Review Score:** `4.29 / 5.0`
* **Delayed Orders Review Score:** `2.57 / 5.0`

> ⚠️ **Critical Finding:** A delivery delay is not merely an operational KPI — it directly damages customer review scores, brand equity, and retention.

---

## 🎯 From Insights to Business Actions

1. **Improve Delivery Reliability:** Investigate root causes across the fulfillment chain:  
   `Seller Performance` ➔ `Carrier Performance` ➔ `Geographic Distance` ➔ `Processing Time` ➔ `Delivery Time`
2. **Prioritize High-Risk Regions:** Target regions with **High Order Volume + High Delay Rates** to maximize the ROI of logistics optimizations.
3. **Protect Customer Experience:** Mitigating delays serves as an indirect customer acquisition and retention strategy by maintaining higher review scores.

---

## 📊 Dashboard Structure

| Page | Focus Area | Key Visuals |
| :--- | :--- | :--- |
| **Page 1: Sales & Revenue Overview** | Financial Growth & Customer Demographics | Revenue trends, top geographical states, payment breakdowns, AOV. |
| **Page 2: Delivery & Operations** | Fulfillment Logistics & Review Impact | On-time vs. delayed orders, regional delivery bottleneck maps, review score drops. |

---

## 🛠️ Technical Implementation

### **Data Preparation (Power Query)**
* Optimization of column data types and duplicate handling.
* Custom date dimension transformations and analytical table prep.

### **Data Modeling**
Implemented a star schema mapping relationships between `Geography`, `Sales`, `Payment Methods`, `Monthly Trends`, `Logistics`, and `Customer Reviews`.

### **DAX Measures**
```dax
Total_Orders = 
COUNT(dashboard_kpis[order_id])

Delivery_Success_Rate = 
DIVIDE([On_Time_Orders], [Total_Orders], 0)
