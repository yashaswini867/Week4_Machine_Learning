\# Breast Cancer Prediction Using Machine Learning Pipeline



\## Project Overview

This project implements a machine learning pipeline to predict whether a breast cancer case is malignant or benign using the K-Nearest Neighbors (KNN) algorithm.



\## Dataset

\- Dataset: Breast Cancer Wisconsin Dataset

\- Total Samples: 569

\- Features: 30

\- Target Classes: Malignant and Benign



\## Technologies Used

\- Python

\- NumPy

\- Pandas

\- Scikit-learn

\- Joblib

\- Jupyter Notebook



\## Pipeline Components

1\. StandardScaler – Standardizes the input features.

2\. KNeighborsClassifier – Predicts the breast cancer class.



\## Steps Performed

1\. Loaded the dataset.

2\. Split data into training and testing sets.

3\. Created a Scikit-learn Pipeline.

4\. Trained the pipeline.

5\. Evaluated model accuracy.

6\. Generated predictions.

7\. Saved the trained pipeline using Joblib.

8\. Loaded the saved model and tested it.



\## Model Saving

The trained pipeline is saved as `breast\_cancer\_pipeline.pkl` using Joblib.



\## Conclusion

A complete machine learning pipeline was successfully developed, trained, evaluated and saved for future predictions.

