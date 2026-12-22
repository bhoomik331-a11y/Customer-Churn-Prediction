# Customer Churn Prediction

## Project Overview
This project predicts whether a telecom customer will leave the service (Churn) using Machine Learning.

## Dataset
- **Dataset:** Telco Customer Churn
- **Source:** Kaggle
- **Total Records After Cleaning:** 7,032

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Data Preprocessing
- Handled missing values.
- Converted TotalCharges into numeric format.
- Removed customerID.
- Encoded categorical features.
- Split data into training and testing sets.

## Machine Learning Models
1. Logistic Regression
2. Random Forest

## Model Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 80.45% |
| Random Forest | 78.96% |

## Conclusion
Logistic Regression performed better than Random Forest on this dataset, achieving 80.45% accuracy.

This project demonstrates how Machine Learning can help identify customers who may leave a telecom service.
