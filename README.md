**Customer-shopping-Analysis-dashboard.**

End-to-end Customer Shopping Behavior Analytics project analyzing 3,900 retail records using Python, SQL, and Power BI to uncover sales trends, product performance, and actionable business insights.


## Project Overview
This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories. It uncovers patterns in spending, customer segments, product preferences, discount dependence, and subscription behavior to support data-driven business decisions.

## Business Objectives
- Understand who spends the most (gender, age group, segment).
- Identify what sells best and what customers rate highest.
- Evaluate discount dependency and its effect on spending.
- Assess whether subscriptions and shipping type influence spend.
- Convert findings into actionable recommendations.

## Dataset

Rows: 3900
Columns: 18
Missing values: 37 in 'Review Rating'

**Feature groups**
- **Customer demographics:** Age, Gender, Location, Subscription Status
- **Purchase details:** Item Purchased, Category, Purchase Amount (USD), Season, Size, Color
- **Shopping behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method

## Tech Stack

Data cleaning & EDA: Python, pandas.
Database: PostgreSQL
Analysis: SQL (aggregations, CTEs, window functions) 
Visualization: Power BI

## Workflow

Raw CSV → Python (clean + engineer features) → PostgreSQL → SQL analysis → Power BI dashboard → Insights & recommendations


## Power BI Dashboard:

Below are a few snippets from the project.
<img width="1315" height="727" alt="image" src="https://github.com/user-attachments/assets/f2fe58d0-3994-44a3-a10b-fe546b7f3058" />

You can see the disparity between Male & female customers
<img width="1316" height="728" alt="image" src="https://github.com/user-attachments/assets/5634e9e8-024e-4235-9b7d-e6bef7a79916" />
<img width="1316" height="708" alt="image" src="https://github.com/user-attachments/assets/1a149a55-d09f-4c4a-a677-9f27e4c86953" />

This interactive dashboard allows you to play around the data & find key business insights like, "How many Male customers who bought clothes happened to make payment via bank transfer"?
<img width="1316" height="708" alt="image" src="https://github.com/user-attachments/assets/697f17b4-2f22-4fd5-b7f8-49a00515d4df" />


## Key Insights
- **Revenue is male-skewed:** Male customers generate **~67.7%** of revenue ($157,890) versus ~32.3% for female ($75,191).
- **Clothing dominates:** Clothing leads category revenue at **$104,264**, followed by Accessories ($74,200), Footwear ($36,093), and Outerwear ($18,524).
- **Subscribers are a minority:** Only **27%** of customers subscribe, yet subscribers and non-subscribers spend nearly the same on average ($59.49 vs. $59.87), so subscription is not currently tied to higher spend.
- **Repeat buyers don't subscribe more:** About 27.6% of repeat buyers (>5 purchases) are subscribers, close to the overall 27% rate, suggesting purchase frequency alone doesn't drive subscription.
- **Customer base is loyal:** **3,116** customers (~80%) fall in the Loyal segment, 701 are Returning, and only 83 are New, indicating strong retention but weak new-customer acquisition.
- **Discounts are broad:** 839 customers used a discount and still spent above the average purchase amount. Hat, Sneakers, Coat, Sweater, and Pants have discount rates of roughly 47-50%.
- **Ratings are tightly clustered:** Top-rated items (Gloves 3.86, Sandals 3.84, Boots 3.82, Hat 3.80, Skirt 3.78) differ only marginally.
- **Shipping:** Express averages a slightly higher spend ($60.48) than Standard ($58.46).
- **Age groups contribute evenly:** Young Adults lead ($62,143), but all four groups fall within a narrow range ($55.8K-$62.1K).
- **Top revenue products:** Blouse, Shirt, and Dress each generate roughly $10.3K-$10.4K.

## Business Recommendations
1. **Grow subscriptions:** Test clear member benefits such as exclusive offers or early access; track subscription rate, repeat purchases, and revenue per customer.
2. **Strengthen loyalty:** Tailor follow-ups and rewards by New, Returning, and Loyal segments; monitor repeat-purchase rate and time between purchases.
3. **Optimize discounts:** Identify products frequently bought on discount, then compare sales and profit to avoid unnecessary markdowns.
4. **Improve product positioning:** Promote products combining strong sales with high ratings; investigate lower-rated products before increasing promotion.
5. **Refine targeted marketing:** Use age-group, category, and gender views to design campaign tests; compare conversion, average order value, and profit before shifting budget.

## Limitations & Future Work
- Dataset covers a single snapshot; **no time-series or profit/cost data**, so margin impact of discounts can't be measured.
- Median imputation for ratings is a simplification; alternatives could be tested.
- Possible extensions: **RFM segmentation, K-Means clustering, churn/subscription prediction, A/B test design for recommendations**.
   ```
2. Run the notebook to clean the data and load it into PostgreSQL (update your connection details).
3. Execute the SQL scripts in `/sql` to reproduce the analysis.
4. Open the `.pbix` file in Power BI Desktop to explore the dashboard.

