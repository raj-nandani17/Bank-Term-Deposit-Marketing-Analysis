# Bank Term-Deposit Marketing Analysis

## Project Overview
This project focuses on analyzing customer behavior and predicting whether a customer will subscribe to a bank term deposit using machine learning techniques.

## Dataset
The project uses the Portuguese Bank Marketing dataset containing 41,188 records and 21 features. It includes customer information, campaign details, contact methods, and economic indicators.

## Project Approach
- Data Loading and Cleaning
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Engineering
- Handling Class Imbalance
- Model Building and Evaluation
- Hyperparameter Tuning
- Prediction Threshold Optimization

## Machine Learning Models
The following algorithms were implemented:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

## Best Model
Tuned XGBoost was selected based on 5-fold cross-validation, achieving a ROC-AUC score of 0.8007. Tuned Random Forest achieved the highest test ROC-AUC of 0.8166.

Threshold optimization of XGBoost at 0.73 improved Precision from 0.3462 to 0.4895 and F1-score from 0.4605 to 0.5294.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Conclusion
This project helps identify potential customers who are more likely to subscribe to bank term deposits. It can support banks in improving marketing strategies, prioritizing customers, and making data-driven decisions.