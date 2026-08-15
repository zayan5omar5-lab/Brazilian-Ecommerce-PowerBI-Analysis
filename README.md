Brazilian E-Commerce Sales & Logistics Analytics Dashboard 🇧🇷📊
📌 Project Overview

An end-to-end Power BI E-Commerce Analytics project built using the Brazilian E-Commerce Public Dataset by Olist.

The goal was not simply to visualize sales performance, but to connect revenue, customer behavior, and logistics performance to understand how operational decisions can impact customer satisfaction.

The analysis focuses on two critical business questions:

Where is the business generating revenue, and where are operational issues affecting the customer experience?

📊 Executive Business Overview

The analysis covers approximately:

💰 $13.59M Total Revenue
🛒 99K Orders
👥 95K+ Unique Customers
💵 $137.75 Average Order Value
🚚 89.4% On-Time Delivery Rate

At first glance, the business shows strong sales growth and a high on-time delivery rate.

However, deeper analysis revealed an important relationship between delivery performance and customer satisfaction.

🔎 Key Business Insights
1️⃣ Sales Are Growing — But Growth Is Highly Concentrated

Monthly sales show a clear upward trend from early 2017, reaching approximately $0.99M at the peak around early 2018.

However, revenue is heavily concentrated geographically.

🇧🇷 São Paulo

São Paulo generated approximately:

$5.2M in sales

More than double the contribution of the second-largest market, Rio de Janeiro at $1.8M.

💡 Business Implication

The strong performance in São Paulo represents both an advantage and a potential concentration risk.

The business can investigate what drives São Paulo's performance — customer density, product availability, delivery infrastructure, or purchasing behavior — and determine whether similar strategies can be replicated in other states.

💳 2️⃣ Credit Cards Dominate Customer Payments

Credit cards account for approximately:

73.93% of transactions

followed by:

Boleto — 19.04%

This indicates a strong customer preference for card-based payments.

💡 Business Opportunity

Payment behavior can be used to optimize the checkout experience and potentially support future strategies such as:

Installment-based offers
Targeted promotions
Payment-method incentives
Personalized checkout experiences
🚚 3️⃣ Delivery Delays Are a Customer Experience Problem

The overall On-Time Delivery Rate is 89.4%, with approximately 88K orders delivered on time or early.

At first glance, this appears to be a strong operational result.

But when we connect delivery performance with customer reviews, the picture changes dramatically.

⭐ Customer Satisfaction Impact

Average Review Score:

On-Time Orders → 4.29

Delayed Orders → 2.57

That's a significant drop in customer satisfaction associated with delayed deliveries.

This is one of the most important findings in the project.

💡 Business Implication

Delivery delays should not be viewed only as an operational KPI.

They can directly affect the customer experience and brand perception.

A logistics problem can therefore become a customer retention and revenue problem.

🎯 From Insights to Business Actions

Based on the analysis, several areas should be prioritized:

1. Improve Delivery Reliability

Investigate the root causes behind delayed orders:

Seller Performance → Carrier Performance → Geographic Distance → Processing Time → Delivery Time

The goal is not simply to increase the On-Time Delivery Rate, but to understand where delays originate.

2. Prioritize High-Risk Delivery Regions

Since sales are highly concentrated in specific states, logistics performance should be analyzed by geography.

Identifying regions with both:

High Order Volume + High Delay Rate

can help prioritize operational improvements where they will have the greatest customer impact.

3. Protect Customer Satisfaction

Because delayed orders are associated with significantly lower review scores, improving delivery reliability can potentially generate value beyond logistics efficiency.

Better delivery performance can contribute to:

Higher Customer Satisfaction → Better Reviews → Stronger Customer Experience → Potentially Higher Retention

Further analysis would be required to quantify the exact financial impact.

📈 From Dashboard to Decision-Making

The main goal of this project was to move beyond questions such as:

"How much did we sell?"

and ask more valuable questions:

"Where is our revenue concentrated?"

"Where are operational bottlenecks occurring?"

"How do delivery problems affect customer satisfaction?"

The most important takeaway is that sales and logistics should not be analyzed separately.

A business can achieve strong revenue growth while still losing customer satisfaction through operational issues.

By connecting Sales + Geography + Logistics + Customer Reviews, the dashboard provides a more complete view of E-Commerce performance.

🛠️ Technical Implementation
Data Preparation

Data was prepared using Power Query, including:

Data type optimization
Duplicate handling
Date transformation
Data cleansing
Preparation of analytical tables
Data Modeling

Implemented a structured Star Schema with relationships supporting analysis across:

Geography
Sales
Payment Methods
Monthly Trends
Logistics
Customer Reviews
DAX

Created dynamic DAX measures for key performance indicators, including:

Total_Orders =
COUNT(dashboard_kpis[order_id])
Delivery_Success_Rate =
DIVIDE([On_Time_Orders], [Total_Orders], 0)

Additional measures were developed for revenue, delivery performance, customer reviews, and operational KPIs.

📊 Dashboard Structure
Page 1 — Sales & Revenue Overview

Focuses on:

Revenue
Orders
Customers
AOV
Monthly Sales Trends
Payment Methods
Geographic Performance
Page 2 — Delivery & Operations Performance

Focuses on:

On-Time Delivery
Delayed Orders
Delivery Performance
Customer Review Scores
Geographic Logistics Performance
🎯 Key Takeaway

The biggest lesson from this project is:

A delivery delay is not just a logistics metric — it can become a customer experience problem.

The data shows that delayed orders are associated with a substantial decline in customer review scores.

Therefore, improving logistics reliability should be viewed not only as an operational objective, but also as an important part of customer experience and business growth strategy.

🛠️ Tools

Power BI | Power Query | DAX | Data Modeling | Data Analytics | E-Commerce Analytics

📂 Dataset

The project uses the Brazilian E-Commerce Public Dataset by Olist, available on Kaggle.

The raw CSV files are not included in this repository due to file-size limitations.
