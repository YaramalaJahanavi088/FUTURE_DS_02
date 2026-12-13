# Customer Retention & Churn Analysis

## Future Interns – Data Science & Analytics Internship
**Task 2: Customer Retention & Churn Analysis**

## Project Overview
This project focuses on analyzing customer churn patterns and identifying customers who are at risk of leaving a telecommunications service provider. The analysis uses data cleaning, exploratory data analysis, feature engineering, machine learning, and Power BI visualization to generate actionable business insights.

## Objectives
- Analyze customer churn patterns and retention trends.
- Identify key factors influencing customer churn.
- Perform data cleaning and preprocessing.
- Create meaningful features for analysis.
- Build machine learning models to predict customer churn.
- Develop a Power BI dashboard to communicate insights.
- Generate customer risk categories to support retention strategies.

## Dataset
**Dataset:** IBM Telco Customer Churn

- Total records: 7,043
- Original features: 21
- Target variable: `Churn`
- Missing values in `TotalCharges` were handled during preprocessing.

## Tools & Technologies
- **Python** – Data analysis and preprocessing
- **Google Colab** – Development environment
- **Pandas & NumPy** – Data manipulation
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning
- **Power BI** – Interactive dashboard development
- **GitHub** – Project documentation and version control

## Project Workflow
1. Data collection and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature engineering
5. Model building
6. Model evaluation
7. Customer churn risk analysis
8. Power BI dashboard development
9. Business insights and recommendations

## Machine Learning Models

Two classification models were implemented:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 73.81% |
| Random Forest | 77.08% |

Random Forest achieved higher accuracy, while Logistic Regression achieved higher churn recall and ROC-AUC. Both models provide useful perspectives for churn prediction.

## Key Findings
- Overall customer churn rate was **26.54%**.
- Month-to-month contract customers showed a higher churn rate than customers with longer-term contracts.
- Customers with shorter tenure were more likely to churn.
- Electronic check users showed a higher churn rate than other payment-method groups.
- Customers using fiber optic internet had a higher churn rate than DSL customers.
- Customers who churned had higher average monthly charges than retained customers.

## Customer Risk Segmentation
Customers were grouped into three risk categories using model-generated churn scores:

- **Low Risk:** 3,668 customers
- **Medium Risk:** 1,493 customers
- **High Risk:** 1,882 customers

These categories can help prioritize customer retention activities. They are model-based prioritization groups, not confirmed future churn outcomes.

## Power BI Dashboard
The interactive dashboard presents:
- Customer churn rate
- Customer retention overview
- Churn distribution
- Contract-based churn analysis
- Tenure-based churn patterns
- Payment method analysis
- Customer risk segmentation

Example:
`Customer_Churn_Dashboard.png`

## Repository Contents
- `README.md` – Project overview and documentation
- `Customer_Churn_Cleaned.csv` – Cleaned dataset
- `Customer_Churn_Risk_Report.csv` – Customer risk segmentation output
- `FUTURE_DS_02_Customer_Churn_Analysis_Report.pdf` – Detailed project report
- `Customer_Churn_Dashboard.png` – Power BI dashboard screenshot

## Conclusion
This project demonstrates how data analytics and machine learning can be used to understand customer churn behavior and support customer retention strategies. The findings can help businesses identify customers who may be at risk and take proactive steps to improve customer satisfaction and retention.

## Internship Details
**Program:** Future Interns - Data Science And Analytics 
**Task:** Task 2 – Customer Retention & Churn Analysis  
**Duration:** December 2026 – January 2027

---

*Developed as part of the Future Interns Data Science & Analytics Internship.*
