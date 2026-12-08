# 💧 Water Quality Prediction and Analysis

## VOIS – AICTE Internship 

### 1. Project Overview

Water Quality Prediction and Analysis is a Machine Learning project that predicts water potability based on its chemical and physical properties.

The project uses classification algorithms to classify water samples into:

- 0 – Non-Potable
- 1 – Potable

The objective is to explore water quality data, perform preprocessing, train Machine Learning models and evaluate their performance.

**Note:** This project is intended for educational analysis. Predictions cannot certify drinking water safety or replace laboratory testing.

### 2. Dataset Description

The dataset contains 3,276 records and 10 columns.

Input features:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

Target variable: Potability.

### 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib
- VS Code

### 4. Machine Learning Algorithms

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### 5. Data Preprocessing

The following preprocessing techniques were implemented:

- Missing value identification
- Median imputation
- Feature scaling using StandardScaler
- Train-test splitting
- Stratified sampling
- Scikit-learn preprocessing pipelines

### 6. Model Performance

The models were evaluated using Accuracy, Precision, Recall and F1-score.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 52.44% | 41.46% | 53.13% | 46.58% |
| Decision Tree | 59.45% | 47.97% | 46.09% | 47.01% |
| Random Forest | 64.18% | 55.44% | 41.80% | 47.66% |

Random Forest achieved the highest accuracy and F1-score among the three evaluated models.

### 7. Project Features

- Dataset exploration
- Missing value handling
- Exploratory Data Analysis
- Data visualization
- Machine Learning model training
- Model comparison
- Confusion matrix visualization
- Feature importance analysis
- Sample water quality prediction
- Model saving using Joblib

### 8. Project Structure

```text
VOIS_Water_Quality_Prediction/
│
├── dataset/
│   └── water_potability.csv
│
├── notebooks/
│   └── Water_Quality_Prediction.ipynb
│
├── models/
│   ├── logistic_regression.pkl
│   ├── decision_tree.pkl
│   └── random_forest.pkl
│
├── visualizations/
│
├── reports/
│
├── requirements.txt
│
└── README.md
```

### 9. Installation and Execution

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Navigate to the project directory**

```bash
cd VOIS_Water_Quality_Prediction
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Open the notebook**

Navigate to:

`notebooks/Water_Quality_Prediction.ipynb`

Run the notebook cells sequentially.

### 10. Project Outputs

The project generates:

- Trained Machine Learning models.
- Model performance comparison.
- Confusion matrices.
- Feature importance visualization.
- Sample prediction results.
- Project documentation.

### 11. Limitations

- The dataset contains missing values.
- The target classes are imbalanced.
- Model performance needs further improvement.
- Predictions depend on the quality and representativeness of the dataset.
- The model cannot replace professional laboratory water testing.

### 12. Conclusion

This project demonstrates the application of Machine Learning in water quality analysis.

Three classification algorithms were trained and evaluated. Random Forest achieved the highest accuracy of 64.18% among the evaluated models.

The project provided practical experience in Python programming, data preprocessing, exploratory data analysis, Machine Learning model development and evaluation.

---

**Project Domain:** Artificial Intelligence and Machine Learning

**Internship:** VOIS – AICTE Internship 2026–2027