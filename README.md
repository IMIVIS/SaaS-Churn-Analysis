# 📊 SaaS Subscription & Revenue Risk Intelligence

![Power BI Dashboard Overview](dashboard.png)

## 📌 Executive Summary
This project transforms a standard SaaS customer dataset into a strategic Revenue Operations (RevOps) intelligence dashboard. Instead of merely tracking headcount loss (Customer Churn), this analysis calculates Gross MRR Churn to quantify the exact financial bleeding of the business. 

The analysis uncovered a critical **Revenue Toxicity** issue: the highest-paying customers are leaving at a faster rate than lower-paying ones, driven heavily by payment friction rather than product failure. 

## 🎯 The Business Problem
The company is experiencing a high operational customer churn rate of 26.5%. Leadership needed to understand:
1. The actual financial impact of this churn (Revenue Risk).
2. Which customer cohorts are driving the highest losses.
3. The root cause of the churn and how to fix it operations-side.

## 💡 Key Insights & "The Smoking Gun"

* **Revenue Churn Outpaces Customer Churn:** While 26.5% of users churned, they represented **30.5% of total MRR ($139,130 lost/month)**. This indicates that high-value customers are the most at-risk.
* **The Month-to-Month Trap:** Month-to-month contracts make up roughly 56% of total active MRR but account for an overwhelming **86.9% of all revenue lost** (>$120,000/month).
* **Early Stage Onboarding Failure:** Lifecycle cohort analysis reveals that churn is heavily front-loaded, with **54.27%** of "Early Stage" users dropping off. 
* **🚨 The Root Cause (Payment Friction):** By cross-tabulating contract types with payment methods, the primary driver of churn was isolated. Month-to-Month users paying via **Electronic Check** accounted for **$77,315 in lost MRR—representing 55% of the total company revenue churn.** The manual friction of this payment method causes massive monthly drop-offs compared to automatic credit card payments.

## 🛠️ Strategic Recommendations
Based on the data, I recommend the following immediate operational shifts:
1. **Gate Electronic Checks:** Deprecate "Electronic Check" as an option for new Month-to-Month signups. Require an automatic payment method (Credit Card/Bank Transfer) to eliminate friction-based churn.
2. **Aggressive Annual Incentivization:** Two-Year contract users have a microscopic 2.8% churn rate. The business should offer a 15-20% discount to migrate current Month-to-Month users to annual plans, as the Lifetime Value (LTV) expansion will radically outpace the short-term drop in average MRR.
3. **The 30-Day Rescue Mission:** Implement a high-touch Customer Success intervention program for the first 30 days of a user's lifecycle to patch the 54% early-stage leak.

## ⚙️ Methodology & Tech Stack
* **Data Structuring & Cleaning:** Excel / Pivot Tables (Converted categorical churn to numeric flags, grouped tenures into lifecycle stages, calculated MRR).
* **Exploratory Data Analysis (EDA):** Segmented churn by contract type, payment method, and tenure to isolate risk centers.
* **Business Intelligence & Visualization:** Power BI (Built an interactive dashboard featuring KPI cards for total revenue risk, donut charts for contract segmentation, and a 100% stacked bar chart to expose the payment method anomaly).

---
*If you are a recruiter or hiring manager, feel free to reach out to discuss how I can bring this level of data-driven RevOps strategy to your team.*
