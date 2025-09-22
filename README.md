# Sleep Disorder Prediction Project

## Overview

This project focuses on building a machine learning model to predict sleep disorders based on a dataset containing various health and lifestyle factors. The goal is to identify key factors influencing sleep disorders and develop a predictive model.

## Project Steps

The project followed these key steps:

1.  **Data Loading:** Loaded the sleep health and lifestyle dataset into a pandas DataFrame.
2.  **Data Preparation:** Handled categorical variables using Label Encoding and removed irrelevant columns.
3.  **Feature Selection:** Used a correlation matrix and heatmap to identify and select important features for the model.
4.  **Data Splitting:** Divided the dataset into training and testing sets.
5.  **Model Selection:** Trained and evaluated several classification models (Random Forest, Decision Tree, KNN, SVM) using accuracy and cross-validation.
6.  **Overfitting Check:** Generated ROC curves for each model using a One-vs-Rest approach to assess their performance and identify potential overfitting.
7.  **Best Model Evaluation:** Evaluated the performance of the best-performing model (Random Forest) on the test set.
8.  **Data Visualization:** Created distribution plots to visualize the spread of data for different parameters.
9.  **Confusion Matrix:** Generated a confusion matrix for the best model to analyze its classification performance in detail.

## Data

The project uses the "Sleep\_health\_and\_lifestyle\_dataset.csv" file.

## Results

The project identified Random Forest as the best-performing model based on the evaluation metrics. The ROC curves and confusion matrix provide further insights into the model's performance on different sleep disorder classes.

## How to Run the Notebook

1.  Upload the "Sleep\_health\_and\_lifestyle\_dataset.csv" file to your Colab environment.
2.  Run the code cells sequentially in the notebook.

## Further Steps

*   Hyperparameter tuning of the best model.
*   Exploring other advanced models.
*   Feature engineering to create new informative features.
*   Interpreting model insights to understand the factors contributing to sleep disorders.
