# Water Quality Prediction and Analysis

**Internship:** VOIS – AICTE Internship  
**Batch:** 2 (2026–2027)  
**Domain:** Artificial Intelligence and Machine Learning

## 1. Introduction

Water quality is an important factor in public health. Different chemical and physical properties determine the characteristics of water.

This project uses Machine Learning algorithms to predict water potability based on water quality measurements.

The system classifies water samples into two categories:
- 0 – Non-Potable
- 1 – Potable

## 2. Problem Statement

The objective is to develop a Machine Learning classification system that predicts water potability using nine water quality parameters.

The project involves data cleaning, exploratory data analysis, preprocessing, model training and performance evaluation.

## 3. Dataset Description

The dataset contains 3,276 records and 10 columns.

The nine input features are:

1. pH
2. Hardness
3. Solids
4. Chloramines
5. Sulfate
6. Conductivity
7. Organic Carbon
8. Trihalomethanes
9. Turbidity

Target variable: Potability.

## 4. Data Preprocessing

The dataset was inspected for missing values and duplicate records.

Missing values were identified in:

| Feature | Missing Values |
|---|---:|
| pH | 491 |
| Sulfate | 781 |
| Trihalomethanes | 162 |

No duplicate records were found.

Median imputation was implemented using a Scikit-learn preprocessing pipeline.

StandardScaler was used for feature scaling.

An 80:20 train-test split was used with stratification.

## 5. Exploratory Data Analysis

The following visualizations were created:

- Potability distribution.
- Feature distributions.
- Correlation heatmap.
- Feature importance graph.
- Confusion matrices.

These visualizations helped understand the dataset and model performance.

## 6. Machine Learning Algorithms

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

All three models were trained using the same training and testing datasets.

## 7. Model Evaluation

The models were evaluated using accuracy, precision, recall and F1-score.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 52.44% | 41.46% | 53.13% | 46.58% |
| Decision Tree | 59.45% | 47.97% | 46.09% | 47.01% |
| Random Forest | 64.18% | 55.44% | 41.80% | 47.66% |

Random Forest achieved the highest accuracy and F1-score among the three models.

Logistic Regression achieved the highest recall for the potable class.

Random Forest was selected as the leading model based on the overall comparison, although its ability to identify potable samples needs further improvement.

## 8. Feature Importance Analysis

Feature importance was extracted from the trained Random Forest classifier.

The most influential features in the model were:

1. pH
2. Sulfate
3. Hardness
4. Chloramines
5. Solids

Feature importance represents the contribution of features to the model's predictions and does not establish causal relationships.

## 9. Sample Prediction

The trained Random Forest model was tested using sample water quality measurements.

The model successfully generated potable and non-potable predictions.

Sample predictions were also compared against actual labels to understand classification performance.

## 10. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib
- VS Code

## 11. Conclusion

This project demonstrates how Machine Learning algorithms can be applied to water quality data for potability classification.

Three classification algorithms were trained and compared.

Random Forest achieved the highest accuracy of 64.18% among the evaluated models.

The project provided practical experience in data preprocessing, exploratory data analysis, Machine Learning model development, evaluation and model saving.

## 12. Limitations

- The dataset contains missing values.
- The dataset has an imbalance between potable and non-potable samples.
- The evaluated models have limited predictive performance.
- Model predictions depend on the quality and representativeness of the training dataset.
- The system cannot replace laboratory water testing or certify drinking water safety.

The predictions should only be considered educational and analytical outputs, not proof of water safety.