#Olist E-Commerce Analytics: End-to-End Data Pipeline & Customer Segmentation

##  Project Overview
Olist, a Brazilian e-commerce platform, connects small businesses to buyers but faces challenges with customer churn and
inconsistent delivery experiences. 

This project aims to build an industry-level data pipeline to:
1. **Identify Operational Bottlenecks:** Statistically analyze how delivery times impact customer review scores.
2. **Segment the Customer Base:** Use RFM (Recency, Frequency, Monetary) analysis and K-Means clustering to group 
customers based on purchasing behavior.
3. **Generate Actionable Insights:** Provide data-driven recommendations to marketing and logistics teams to improve 
Customer Lifetime Value (CLV).

##  Tech Stack & Architecture
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-Learn
* **Techniques:** Data Wrangling, Feature Engineering, ANOVA Statistical Testing, Standard Scaling, K-Means Clustering

##  Key Business Insights & Statistical Validation

### 1. Logistics Directly Impact Revenue (ANOVA Validated)
Through Exploratory Data Analysis, a direct correlation was found between delivery time and customer satisfaction:
* **5-Star Reviews** average a **10-day** delivery time.
* **1-Star Reviews** average a **21-day** delivery time.

**Statistical Proof:** An Analysis of Variance (ANOVA) test was performed on the delivery times across the five review 
groups. 
* **F-Statistic:** 3129.14
* **P-Value:** 0.0
* **Conclusion:** The impact of delivery delays on customer satisfaction is statistically significant and not due to 
random variance. Over ~8% of orders are delivered late, representing a critical operational bottleneck.


### 2. Customer Segmentation (RFM + K-Means)
To move away from a "one-size-fits-all" marketing approach, I engineered Recency, Frequency, and Monetary (RFM) features
for over 96,000 unique customers. After handling extreme right-skewness using `StandardScaler`, a K-Means clustering 
algorithm identified 4 distinct customer segments:

1. **VIPs / Whales (High Spend):** * *Behavior:* Huge spenders averaging $1,196 per customer.
   * *Strategy:* Provide red-carpet treatment, dedicated support, and early access to premium products.
2. **Loyalists (High Frequency):**
   * *Behavior:* The only group with recurring purchases (averaging 2.12 orders).
   * *Strategy:* Target with loyalty programs and automated subscription models.
3. **Recent One-Time Buyers:**
   * *Behavior:* The largest active group (~52,000 customers). Bought recently but only once.
   * *Strategy:* Aggressive upselling and cross-selling campaigns to convert them into Loyalists.
4. **Churned / Hibernating:**
   * *Behavior:* Haven't purchased in over 400 days.
   * *Strategy:* High-ROI win-back campaigns using deep discount codes.

![img.png](img.png)

## 🚀 Future Scope (Phase 2)
The processed analytical dataset (`olist_segmented_customers.csv`) has been exported. Phase 2 of this project will
involve migrating this Pandas pipeline into an automated ETL workflow, loading the cleaned data directly into a 
**relational SQL database** for downstream BI reporting.