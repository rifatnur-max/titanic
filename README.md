📊 Machine Learning Classification Project
🚀 Overview

This project explores multiple machine learning algorithms for a classification problem. It includes model training, evaluation, hyperparameter tuning, and ensemble learning using stacking.
The goal is to compare different models and improve performance using advanced techniques like Grid Search, Randomized Search, and Stacking Classifier.

🧠 Models Used

The following models were implemented and evaluated:

Linear Regression (used for classification with rounding)
K-Nearest Neighbors (KNN)
Gaussian Naive Bayes
Support Vector Machine (SVM)
Decision Tree Classifier
Logistic Regression
⚙️ Techniques Applied
🔹 Data Preprocessing
Feature scaling using StandardScaler
Label encoding (if applicable)
Train-test split
🔹 Model Evaluation

Models were evaluated using:

Accuracy
Precision
Recall
F1-score
Classification Report
🔹 Hyperparameter Tuning
Grid Search
Used GridSearchCV to find the best parameters for SVM
Parameters tuned:
C
kernel
Randomized Search
Used RandomizedSearchCV for faster tuning
Limited iterations for efficiency
🔹 Ensemble Learning (Stacking)

A stacking classifier was implemented using:
Base Learners:
Decision Tree
Support Vector Machine
Logistic Regression
Meta Learner:
Logistic Regression

📈 Final Model Performance
Stacking Classifier Results:
Accuracy: 0.82
