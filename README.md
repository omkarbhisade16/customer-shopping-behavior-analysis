# Customer Shopping Behavior Analysis

An end-to-end data analytics project analyzing **3,900 customer transactions** across multiple product categories to uncover spending patterns, customer segmentation, discount dependency, and subscription behavior using **Python, SQL, and Power BI**.

---

## Project Overview
The objective of this project is to transform raw retail transactional data into actionable business recommendations. The workflow covers data cleaning and feature engineering in Python, business query analysis in SQL, and interactive KPI reporting in Power BI.

### Dataset Summary
* **Total Records:** 3,900 rows
* **Features:** 18 columns covering customer demographics (Age, Gender, Location, Subscription Status), purchase details (Item Purchased, Category, Purchase Amount, Season, Size, Color), and shopping behavior (Discount Applied, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type).

---

## Tech Stack & Workflow

1. **Data Cleaning & Feature Engineering (Python - Pandas, SQLAlchemy)**
   * Imputed 37 missing values in Review Rating using the median rating per product category.
   * Standardized all column names to snake_case.
   * Engineered ge_group (quartile binning into *Young Adult, Adult, Middle-aged, Senior*) and purchase_frequency_days.
   * Verified redundancy between discount_applied and promo_code_used, dropping the duplicate column.
   * Loaded the cleaned dataset into a relational database (Customer_db) via SQLAlchemy.

2. **Business Analysis (SQL)**
   * Executed 10 structured analytical queries evaluating revenue drivers, shipping preferences, customer loyalty tiers, and top-performing items per category.

3. **Data Visualization (Power BI)**
   * Built an interactive **Customer Behavior Dashboard** featuring dynamic slicers for Subscription Status, Gender, Category, and Shipping Type alongside core KPIs (3.9K Customers, $59.76 Avg Purchase, 3.75 Avg Rating).

---

## Key Insights & Findings
* **Revenue by Gender:** Male customers generated **,890** vs. **,191** from female customers.
* **Subscription Gap:** Only **27%** (1,053) of customers are subscribed, while **73%** (2,847) are non-subscribers generating ,436 in revenue. Even among repeat buyers (>5 purchases), 2,518 remain unsubscribed.
* **Customer Loyalty:** **3,116** customers fall into the *Loyal* segment, followed by *Returning* (701) and *New* (83).
* **Discount Sensitivity:** **839** customers used a discount while spending above the average purchase amount (.76). *Hats* (50.00%) and *Sneakers* (49.66%) rely most heavily on discounts.
* **Age Group Contribution:** *Young Adults* lead revenue generation (**,143**), followed by *Middle-aged* (**,197**), *Adult* (**,978**), and *Senior* (**,763**).
* **Shipping & Ratings:** Express shipping users spend slightly more on average (**.48**) than Standard shipping users (**.46**). *Gloves* (3.86) and *Sandals* (3.84) hold the highest average review ratings.

---

## Business Recommendations
1. **Boost Subscriptions:** Offer exclusive perks (e.g., free express shipping or early seasonal access) targeted at the 2,518 unsubscribed repeat buyers.
2. **Customer Loyalty Programs:** Implement tiered rewards to convert the 701 *Returning* customers into the *Loyal* segment.
3. **Optimize Discount Policy:** Re-evaluate heavy discounting on high-dependency items (*Hats, Sneakers, Coats*) to protect margins.
4. **Targeted Marketing & Positioning:** Highlight top-rated items (*Gloves, Sandals*) and category best-sellers (*Jewelry, Blouse, Sandals, Jacket*) in campaigns aimed at *Young Adults*.
