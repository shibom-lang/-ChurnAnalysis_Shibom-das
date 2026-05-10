#  Customer Churn Prediction & Risk Segmentation Dashboard

##  Overview
This project is an end-to-end machine learning pipeline designed to predict telecom customer churn. It analyzes customer demographics, services, and billing data to identify who is likely to leave, and segments customers into High, Medium, and Low risk tiers to help businesses take proactive retention measures.

##  Key Features
* **Exploratory Data Analysis (EDA):** Visualized distributions and correlations of customer data.
* **Feature Engineering:** Created custom metrics like `ChargesPerMonth` and `SeniorWithNoSupport` to improve model accuracy.
* **Machine Learning:** Trained and compared Logistic Regression, Random Forest, and XGBoost models. 
* **Risk Segmentation:** Categorized customers into risk tiers based on churn probability.
* **Business Insights:** Identified that Month-to-Month contracts and early tenure are the biggest drivers of churn.

##  Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn, XGBoost
* **Visualization:** Matplotlib, Seaborn, Plotly

##  How to Run
1. Ensure you have Python installed.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt

## Visualizations
![chart1](charts/chart1_feature_importance.png)
![chart2](charts/chart2_churn_by_contract.png)
![chart3]![alt text](charts/chart3_tenure_distribution.png)
![chart4](charts/chart4_risk_tier_donut.png)
