#### Introduction
This repository contains a Car Price Prediction project using machine learning techniques. The goal is to predict the price of a car based on its features.

#### Dataset
The dataset used in this project is obtained from the Hugging Face Dataset Repository: https://huggingface.co/datasets/VarunKumarGupta2003/Car-Price-Dataset

#### Exploratory Data Analysis (EDA)
EDA was performed on the dataset to understand its distribution, correlation, and outliers.

#### Model Evaluation
The performance of the models was evaluated using mean squared error (MSE) and R-squared.

*   Random Forest:
    *   Best Parameters: `n_estimators=500`, `max_depth=5`
    *   Best Score: 0.67 (R-squared)
*   XGBoost:
    *   Best Parameters: `learning_rate=0.05`, `max_depth=6`
    *   Best Score: 0.85 (R-squared)
