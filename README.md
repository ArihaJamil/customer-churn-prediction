# Customer Churn Prediction

## Project Overview
This project predicts whether a telecom customer is likely to leave the company using Machine Learning classification models.

## Dataset
- **Dataset:** IBM Telco Customer Churn
- **Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **File:** `dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv`
- **Rows:** 7,043
- **Original Columns:** 21
- **Target Variable:** Churn
- **Problem Type:** Binary Classification

## Project Objectives
- Explore customer data through EDA.
- Clean and preprocess the dataset.
- Train and evaluate multiple Machine Learning models.
- Apply Cross-Validation.
- Optimize model parameters using GridSearchCV.
- Identify important features and business insights.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Models
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest

## Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- 5-Fold Cross-Validation

GridSearchCV was used for hyperparameter tuning.

## Results (Test Set)

| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|----------|
| Logistic Regression | 0.807 | 0.658 | 0.567 | **0.609** |
| K-Nearest Neighbors | 0.747 | 0.525 | 0.500 | 0.512 |
| Decision Tree | 0.794 | 0.630 | 0.545 | 0.585 |
| Random Forest | **0.807** | **0.671** | 0.535 | 0.595 |

**Best model:** Logistic Regression — highest F1 Score and recall, further tuned with GridSearchCV (scoring = recall).

## Key Business Insights
- Customers in their first 12 months have a higher churn rate.
- Month-to-month contract customers show higher churn.
- Customers who churn have higher average monthly charges.
- Electronic Check users have a higher churn rate.

## Project Structure
```text
Customer_Churn_Prediction/
│
├── Customer_Churn_Prediction.ipynb
├── README.md
├── requirements.txt
└── dataset/
    └── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

## Author
Ariha Jamil