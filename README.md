# AI-Driven SaaS Churn & Retention Analysis

## 📌 Project Overview
This project analyzes customer churn in a SaaS business by integrating
customer accounts, subscriptions, product usage, and support interactions.
The goal is to identify churn drivers, segment customers by risk, and
enable proactive retention decisions using analytics and AI-oriented thinking.

---

## 🎯 Business Problem
Customer churn directly impacts Monthly Recurring Revenue (MRR) and long-term
growth for SaaS companies. While churn metrics are often tracked, many
organizations struggle to understand:
- Who is at risk of churning
- Why customers churn
- What actions can prevent churn

This project addresses these gaps through data-driven analysis and
product-focused insights.

---

## 🧠 Analytical Approach
The project follows an end-to-end analytics workflow:

1. Data ingestion and cleaning  
2. Aggregation of usage and support data to account level  
3. KPI computation (churn rate, engagement, support metrics)  
4. Customer risk segmentation (Low / Medium / High Risk)  
5. Creation of a master customer dataset  
6. Executive dashboarding and AI product framing  

---

## 🗂️ Data Sources
The analysis is based on multiple SaaS datasets:
- **Accounts** – customer-level information  
- **Subscriptions** – plan and lifecycle details  
- **Feature Usage** – product engagement events  
- **Support Tickets** – customer support interactions  
- **Churn Events** – churn outcomes  

All datasets are merged at the **account level** to enable unified analysis.

---

## 📊 Dashboard Output
A one-page Power BI dashboard was created to provide executive-level insights:
- Overall churn rate and customer volume
- Customer risk distribution
- Churn rate by risk segment
- Product usage comparison between churned and active customers
- Key business insights for retention strategy

📷 Dashboard snapshot available in the `dashboard/` folder.

---

## 🤖 AI Product Management Framing
Beyond analytics, the project includes an **AI Product Management document**
that outlines:
- How churn insights translate into product decisions
- Risk-based intervention strategies
- A roadmap from rule-based logic to ML-driven churn prediction
- AI-assisted retention workflows

This bridges the gap between analytics and real-world product implementation.

---

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy)
- Jupyter Notebook
- Power BI
- SQL-style aggregations
- Markdown documentation

---

## 📁 Repository Structure
