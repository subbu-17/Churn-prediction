Customer Churn Prediction
Overview

This project is about predicting whether a customer will leave (churn) or not. I built this using machine learning models and also added a simple rule-based logic to compare results.

Dataset

I used a dataset with the following features:

Age
Income
Purchases
Membership
Churn (target)
What I did
Data Preprocessing
Removed duplicate rows
Handled missing values:
Used median for Age and Purchases
Used mean for Income
Treated outliers using IQR method
Converted Membership column into numeric using one-hot encoding
Handling Imbalance
Found that the dataset was slightly imbalanced
Used SMOTE to balance the data before training
Models Used

I trained the following models:

Logistic Regression
Random Forest
XGBoost
Evaluation

I evaluated the models using:

Accuracy
Precision
Recall
F1 Score

Also plotted confusion matrices to understand performance.

Rule-Based Logic

Apart from ML models, I created a simple rule:

If Purchases < 5 and Income < 40000 → Churn
Else → Not Churn

This was done to compare with machine learning results.

New Prediction

I also tested the models on a new customer input and compared predictions from:

ML models
Rule-based logic
Results
Machine learning models performed better than rule-based logic
Random Forest and XGBoost gave better results
Rule-based approach was simple but less accurate
How to run
Install required libraries:
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
Open the notebook file (.ipynb)
Run all cells
Final Thoughts

This project helped me understand:

Data preprocessing
Handling imbalance
Model comparison
Real-world prediction workflow