# Synthetic-2025-E-Commerce-Performance-Cohort-Analysis.
This repository contains a comprehensive end-to-end data analysis of a synthetic e-commerce electronics dataset consisting of 108,300 records from 2025. The project transitions from raw data processing to high-level strategic insights, focusing on revenue drivers, geographical concentration, and long-term customer retention.

# [Project 1: Synthetic E-Commerce Electronic Sales 2025 Dataset](https://www.kaggle.com/datasets/wojciechkiebowicz/e-commerce-electronic-sales-2025-dataset)

# 📊 Strategic E-Commerce Analytics: 2025 Global Growth & Retention Framework

[![Python](https://img.shields.io/badge/Python-4.6%2B-blue.svg)](https://www.python.org/)
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-cyan.svg)](https://www.kaggle.com/datasets/wojciechkiebowicz/e-commerce-electronic-sales-2025-dataset)
[![Methodology](https://img.shields.io/badge/Methodology-AI--Augmented%20Analysis-orange.svg)](#-ai-augmented-methodology)

## 📌 Project Overview
This repository contains a comprehensive end-to-end data analysis of a synthetic e-commerce electronics dataset (108,300 records). The project transitions from raw data processing to high-level strategic insights, focusing on revenue drivers, geographical concentration, and long-term customer retention.

I developed this framework to solve critical business questions regarding profitability, customer loyalty, and market expansion—providing predictive insights and strategic roadmaps for a global retail environment.

---

## 🎯 Key Analytical Pillars
1. **Customer Retention & Lifecycle:** Built a Cohort Retention Heatmap to identify "leakage" points and a Predictive Reorder Engine to forecast purchase windows.
2. **Pricing Strategy & Elasticity:** Identified the "Sweet Spot" for unit pricing and conducted a Price Consistency Audit to detect brand erosion.
3. **Revenue Growth & Scalability:** Calculated "True" Organic Growth by isolating outliers and designed a 2026 Strategic Expansion Matrix.
4. **Product Performance:** Analyzed product cannibalization to determine if new launches grew categories or stole internal market share.

## 🛠 Tech Stack
* **Python:** Pandas & NumPy for data wrangling and mixed-format date parsing.
* **Visualization:** Matplotlib & Seaborn for executive-level dashboards and strategic quadrants.
* **Statistics:** Coefficient of Variation (CV), Cumulative Distribution (Pareto), and Percentile-based Outlier Detection.

---

## 🤖 AI-Augmented Methodology
In this project, I demonstrate a modern approach to business intelligence by integrating **Advanced Data Science with Generative AI Engineering**. Rather than traditional manual coding, I utilized a **"Prompt-First" methodology**, designing precise AI instructions to generate robust, production-ready Python scripts.

> **Technical Transparency:** To ensure reproducibility, I have documented the **AI Prompt** used to generate the code for each analytical step below.

---

## 📂 Analysis Deep-Dive & AI Prompts

<details>
<summary><b>Phase 1: Exploratory Data Analysis & Fundamentals (Prompts 1-5)</b></summary>

1. **Library Setup:** "Write a Python code block that imports all essential libraries for Exploratory Data Analysis (EDA)."
2. **Data Ingestion:** "Write a Python script to download a CSV file. Read the file into a DataFrame and display the first 5 rows."
3. **General Info:** "Write a Python script to get general information about the dataset."
4. **Descriptive Stats:** "Write a Python script to get Max, Min, Mean, standard deviation about the dataset."
5. **Data Cleaning:** "Write a Python script to check null values in the Data Set."
</details>

<details>
<summary><b>Phase 2: Revenue & Sales Velocity (Prompts 6-13)</b></summary>

6. **Revenue Concentration:** "Act as a Senior Data Analyst and write a professional Python script to identify the top 3 countries contributing to total revenue; the script should aggregate order_value by country, calculate both the individual and cumulative percentage of total revenue, and generate a dual-axis visualization."
7. **Product Leaderboard:** "Act as a Senior Data Scientist and write a professional Python script to compare the top 5 products by total revenue against the top 5 products by total units sold."
8. **AOV Trend:** "Act as a Senior Data Scientist and write a professional Python script to analyze the Month-over-Month (MoM) trend of the Average Order Value (AOV)."
9. **Sales Velocity:** "Act as a Senior Data Scientist and provide a professional Python script to analyze sales velocity by day of the week."
10. **Price Consistency:** "Act as a Senior Data Analyst and write a professional Python script to detect price fluctuations and unplanned discounting."
11. **Basket Size:** "Act as a Senior Data Analyst: write a professional script to analyze an e-commerce CSV to determine the Average Units per Order and generate a high-quality distribution visualization."
12. **Monthly Seasonality:** "Identify the 'Peak' and 'Trough' months based on total order_value and generate a professional line chart."
13. **Revenue Density:** "Calculate the average revenue generated per country and produce a high-quality horizontal bar chart."
</details>

<details>
<summary><b>Phase 3: Retention & Customer Loyalty (Prompts 14-17)</b></summary>

14. **New vs. Returning:** "Calculate the monthly percentage of revenue derived from first-time buyers versus repeat customers and produce a 100% stacked bar chart."
15. **Retention Rate:** "Identify unique customer_id values from January 2025 and determine how many bought again by June 2025; generate a clean donut chart."
16. **Time-to-Second-Purchase:** "Determine the average number of days between a customer's first and second order and generate a sophisticated distribution plot (Histogram with KDE)."
17. **Product Affinity (Entry Point):** "Identify the 'Entry Point' product for long-term loyal customers (3+ orders) and generate a horizontal bar chart."
</details>

<details>
<summary><b>Phase 4: Unit Economics & Risk Analysis (Prompts 18-24)</b></summary>

18. **Geography vs. Profit:** "Determine if specific countries act as premium markets by calculating the average price per unit per country."
19. **Unit Economics:** "Compare the 'Revenue per Unit' ratio for the top 5 and bottom 5 selling products by volume."
20. **Customer Lifetime Value (CLV):** "Calculate the projected 12-month CLV and create a chart showing AOV, Purchase Frequency, and Retention Rate."
21. **Pareto Risk:** "Perform a Pareto Analysis (80/20 rule) to identify 'Whale' dependency using a Lorenz Curve visualization."
22. **Market Basket Analysis:** "Compare the lifetime value of customers acquired in Q1 versus Q4 to determine seasonal value differences."
23. **Lapsed Revenue Recovery:** "Calculate churned revenue opportunity (customers inactive for 180 days) and visualize the active vs. churned split."
24. **Price Optimization:** "Identify the pricing 'Sweet Spot' and generate an area chart visualizing the relationship between unit price and volume."
</details>

<details>
<summary><b>Phase 5: Predictive Modeling & Growth Strategy (Prompts 25-30)</b></summary>

25. **Predictive Reorder:** "Predict which customers are 'due' for their next purchase next week based on historical average purchase cycles."
26. **Cannibalization Analysis:** "Determine if a new product launch caused market cannibalization or category expansion by comparing revenue 90 days pre/post launch."
27. **Outlier Impact:** "Determine the 'True' organic growth of a business by removing top 1% outliers and comparing MoM growth rates."
28. **Strategic Expansion:** "Generate a strategic quadrant visualization to categorize countries into Double Budget, Aggressive Acquisition, Maximize Profit, or Maintain/Hold."
29. **Customer Acquisition:** "Count unique Customer IDs appearing for the first time in 2025 and visualize the acquisition trend."
30. **Retention Heatmap:** "Generate a Customer Retention Heatmap (Cohort Analysis) to show if customers stay or 'leak' out over months."
</details>

---

## 🚀 Business Impact
The final output of this project is a data-driven roadmap that identifies the specific territories ready for doubled investment and the pricing thresholds that maximize sales volume without sacrificing margin.

**Contact:** [NAVEEN B S](https://www.linkedin.com/in/naveenbs2209)
