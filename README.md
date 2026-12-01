# AI-Powered IoT Intrusion Detection System

**Author:** Adjatay Thach  
**Dataset:** CIC IoT 2023  
**Language:** Python

## Overview

An AI-powered intrusion detection system developed in Python that uses machine learning to identify potentially malicious network traffic in Internet of Things (IoT) environments. The project utilizes the CIC IoT 2023 dataset to analyze network traffic patterns and distinguish between benign and malicious activity.

The system explores and compares multiple machine learning classification algorithms to evaluate their effectiveness in detecting suspicious network behavior. It also examines model performance, computational efficiency, and feature importance to better understand the strengths and limitations of different approaches to IoT intrusion detection.

## Methodology

The project follows a machine learning workflow consisting of data preprocessing, model training, hyperparameter optimization, and performance evaluation.

- **Data Preprocessing:** Cleaned the dataset by handling missing and infinite values, encoding categorical features, and normalizing numerical data.
- **Class Imbalance Handling:** Applied Synthetic Minority Over-sampling Technique (SMOTE) to address class imbalance in the training data.
- **Model Training:** Implemented and evaluated six machine learning classifiers.
- **Hyperparameter Optimization:** Used GridSearchCV to search for model configurations that improve classification performance.
- **Performance Analysis:** Compared classification metrics and computational performance across models.
- **Feature Importance:** Examined influential input features to better understand which characteristics contributed to model predictions.

## Machine Learning Models

- XGBoost
- LightGBM
- Random Forest
- AdaBoost
- Logistic Regression
- Gaussian Naive Bayes

## Evaluation Metrics

Models were evaluated using several classification and computational performance metrics:

- Accuracy
- Precision
- Recall (True Positive Rate)
- F1-Score
- ROC-AUC
- True Negative Rate
- False Positive Rate
- False Negative Rate
- Prediction Latency
- Throughput

## Technologies Used

- **Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, XGBoost, LightGBM
- **Data Balancing:** Imbalanced-learn (SMOTE)
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Dataset

This project uses the CIC IoT 2023 dataset provided by
the Canadian Institute for Cybersecurity at the
University of New Brunswick.

The dataset is not included in this repository.
Users should obtain it directly from the official
source and comply with its applicable terms.

Dataset: https://www.unb.ca/cic/datasets/iotdataset-2023.html

## Project Goals

- Explore machine learning approaches to IoT intrusion detection.
- Compare the effectiveness of different classification algorithms.
- Evaluate detection performance alongside computational efficiency.
- Investigate the importance of network traffic features in identifying potentially malicious activity.
