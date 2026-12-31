# Disease Prediction from Medical Data

## Project Overview

This project focuses on predicting disease categories using Machine Learning classification algorithms. It uses medical-related features such as age, symptoms, and blood test results to classify different disease categories.

The project demonstrates the complete Machine Learning workflow, including data preprocessing, model training, evaluation, best model selection, and prediction on new data.

### Input Features

1. Age
2. Fever
3. Fatigue
4. Cough
5. Breathlessness
6. Glucose
7. Hemoglobin
8. WBC_Count
9. TotalCholesterol
10. Platelet_Count

### Target Variable

- Disease

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib
- Jupyter Notebook

## Machine Learning Algorithms

Four classification algorithms are implemented:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. Random Forest Classifier
4. XGBoost Classifier

## Data Preprocessing

The following preprocessing techniques are performed:

- Handling missing values
- Removing duplicate records
- Detecting and handling outliers
- Separating features and target variables
- Label Encoding
- Train-Test Split
- Feature Scaling using StandardScaler

## Model Evaluation

All four models are evaluated using:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score

The best-performing model is selected based on the highest weighted F1-score.


