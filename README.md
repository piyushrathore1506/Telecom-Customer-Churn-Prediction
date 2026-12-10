# Telecom Customer Churn Analysis & Prediction

## Project Overview

An end-to-end data analytics and machine learning project designed to analyze telecom customer churn, identify high-risk customer segments, and predict customers who are likely to discontinue their services.

The project combines Excel, Python, Machine Learning, and Power BI to generate actionable business insights and support customer retention strategies.

## Business Objectives

- Analyze customer churn patterns.
- Identify factors associated with customer churn.
- Identify high-risk customer segments.
- Develop a machine learning model for churn prediction.
- Build an interactive business intelligence dashboard.
- Recommend customer retention strategies.

## Tools and Technologies

- Microsoft Excel
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab
- Microsoft Power BI
- Power Query and DAX
- GitHub

## Dataset Overview

The Telecom Customer Churn dataset contains 7,043 customer records and 21 original columns, including customer demographics, subscription details, billing information, and churn status.

| Key Performance Indicator | Value |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

## Project Workflow

1. Data collection and understanding
2. Exploratory data analysis using Excel
3. Data cleaning using Python
4. Missing value treatment
5. Feature engineering
6. Categorical encoding and feature scaling
7. Stratified train-test split
8. Machine learning model training
9. Five-fold cross-validation
10. Class imbalance handling
11. Model evaluation and feature analysis
12. Interactive Power BI dashboard

## Machine Learning Model Comparison

The following results represent mean five-fold cross-validation scores on the training dataset.

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 80.44% | 65.82% | 54.85% | 59.82% | 84.57% |
| Decision Tree | 78.65% | 61.91% | 51.84% | 56.02% | 82.64% |
| Random Forest | 78.63% | 62.56% | 48.43% | 54.57% | 82.25% |
| Balanced Logistic Regression | 75.13% | 52.10% | 80.47% | 63.24% | 84.54% |

## Final Model Selection

Balanced Logistic Regression was selected because it achieved higher recall and F1 score during cross-validation.

Identifying customers who are likely to churn is important for customer retention campaigns. Higher recall helps reduce the number of potential churners missed by the model, although it also increases false positives.

### Final Test Set Performance

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 73.88% |
| Precision | 50.52% |
| Recall | 78.61% |
| F1 Score | 61.51% |
| ROC-AUC | 84.17% |

The model successfully identified approximately 79% of actual churned customers in the held-out test dataset.

## Power BI Dashboard

![Telecom Customer Churn Dashboard](dashboard_preview.png)

### Dashboard Features

- Five key performance indicators
- Customer churn distribution
- Churn analysis by contract type
- Churn analysis by tenure group
- Churn analysis by internet service
- Churn analysis by payment method
- Churn analysis by technical support
- Interactive filters for customer segmentation

## Key Business Insights

- Month-to-month contract customers have a churn rate of 42.71%, compared with 2.83% for two-year contract customers.
- New customers have the highest churn rate among tenure groups at 47.44%.
- Fiber optic customers have a churn rate of 41.89%.
- Customers using electronic checks have a churn rate of 45.29%.
- Customers without technical support have a churn rate of 41.64%, compared with 15.17% for customers with technical support.

These findings represent observed associations and do not establish causation.

## Business Recommendations

- Encourage customers to consider long-term subscription plans through suitable incentives.
- Improve onboarding and engagement for new customers.
- Investigate service quality and pricing concerns among fiber optic customers.
- Promote convenient automatic payment methods.
- Improve accessibility and awareness of technical support services.
- Use churn predictions to prioritize customer retention campaigns.

## Repository Structure

    Telecom-Customer-Churn-Prediction/
    |
    |-- README.md
    |-- WA_Fn-UseC_-Telco-Customer-Churn.csv
    |-- Telecom_Customer_Data_Working.xlsx
    |-- Telecom_Customer_Churn_Prediction.ipynb
    |-- telecom_churn_model.pkl
    |-- Telecom_Customer_Churn_Dashboard.pbix
    |-- dashboard_preview.png

## How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter.
3. Install the required Python libraries.
4. Make the dataset available at the path used in the notebook.
5. Execute the notebook cells sequentially.
6. Open the PBIX file using Power BI Desktop to explore the dashboard.

## Future Improvements

- Hyperparameter tuning
- Customer risk segmentation
- Prediction threshold optimization
- Cost-sensitive model evaluation
- Deployment using Streamlit
- Monitoring model performance on new customer data

## Conclusion

This project demonstrates an end-to-end data science workflow, from exploratory data analysis and business intelligence to machine learning and customer churn prediction.

The results can help telecom businesses identify high-risk customer segments and develop targeted retention strategies.

## Author

**Piyush Singh Rathore**

B.Tech Computer Science and Engineering

Aspiring Data Analyst | Data Scientist

[GitHub Profile](https://github.com/piyushrathore1506)

