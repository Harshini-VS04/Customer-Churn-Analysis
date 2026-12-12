📊 Customer Churn Analysis

📌 Project Overview

Customer Churn Analysis is a Data Analytics project that identifies why customers leave a telecom company and discovers patterns that can help businesses improve customer retention.
The project uses Python, Pandas, Matplotlib and data visualization techniques to analyze customer behavior, calculate churn rates and identify the major factors influencing customer cancellations.

🎯 Objectives

- Calculate the overall customer churn rate.
- Analyze churn based on contract type.
- Compare churn across customer tenure groups.
- Examine churn by payment method.
- Identify the impact of monthly charges on customer churn.
- Visualize important patterns and provide practical retention strategies.

📂 Dataset Information

- Dataset: `telecom_customers.csv`
- Source: VirtualWorks Data Analytics Task 2 Project Files.
- Total Records: 7,043 customers.
- Data Type: Synthetic Telecom Customer Dataset.

The dataset contains customer information, contract details, payment methods, monthly charges, tenure and churn status.

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

🔍 Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Handling Missing Values
4. Feature Engineering
5. Overall Churn Rate Calculation
6. Churn Analysis Using GroupBy and Pivot Tables
7. Data Visualization
8. Identifying Major Churn Factors
9. Business Recommendations

📈 Key Analysis Results

Overall Customer Churn Rate: 26.34%**

- Total Customers: 7,043
- Customers Churned: 1,855
- Customers Retained: 5,188

Major Churn Factors

| Factor | Finding |
| Contract Type | Month-to-month: 41.92% churn |
| Customer Tenure | 0–12 months: 42.75% churn |
| Monthly Charges | Highest charge group: 37.48% churn |

Data Visualizations
The project includes four visualizations:

1. Churn Rate by Contract Type
2. Churn Rate by Customer Tenure
3. Churn Rate by Payment Method
4. Churn Rate by Monthly Charges

💡 Business Recommendations

1. Encourage Long-Term Contracts: Offer discounts and benefits to encourage customers to choose longer contract plans.
2. Improve Customer Onboarding: Provide better support and regular follow-ups during the first 12 months.
3. Affordable Pricing Strategies: Introduce suitable pricing plans and billing reviews for customers with higher monthly charges.

📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── telecom_customers.csv
├── customer_churn_analysis.ipynb
├── customer_churn_report.docx
├── churn_by_contract.png
├── churn_by_tenure.png
├── churn_by_payment.png
├── churn_by_monthly_charges.png
└── README.md
```
▶️ How to Run the Project

1. Clone or download this repository.
2. Open the project using Jupyter Notebook or Google Colab.
3. Install the required libraries:
```bash
pip install pandas numpy matplotlib seaborn
```
4. Open `customer_churn_analysis.ipynb`.
5. Run all cells to reproduce the analysis and visualizations.

🏆 Conclusion
This project demonstrates how data analytics can help businesses understand customer behavior and identify potential reasons for customer churn.
The analysis highlights contract type, customer tenure and monthly charges as the three strongest churn-related factors in the dataset.
The findings provide actionable recommendations to improve customer satisfaction, strengthen customer relationships and reduce customer attrition.

