# Fraud Detection Using Machine Learning

## Overview

This project implements a machine learning-based fraud detection system to identify fraudulent financial transactions using supervised learning algorithms. The primary objective is to analyze transaction data, train multiple machine learning models, evaluate their performance, and determine the most effective model for fraud detection.

The project follows a complete machine learning workflow, including data exploration, preprocessing, exploratory data analysis (EDA), model development, evaluation, and model comparison.

---

## Problem Statement

Financial fraud has become increasingly common with the growth of digital payment systems and online banking. Manual fraud detection is inefficient due to the large number of daily transactions. This project aims to automate fraud detection by applying machine learning algorithms capable of distinguishing fraudulent transactions from legitimate ones.

---

## Dataset

**Dataset:** Credit Card Fraud Detection Dataset

- Source: Kaggle
- Total Transactions: **284,807**
- Features: **31**
- Target Variable:
  - **0** → Legitimate Transaction
  - **1** → Fraudulent Transaction

After preprocessing:

- Duplicate Records Removed: **1,081**
- Final Dataset Size: **283,726** records

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## Project Structure

```
Fraud-Detection-Using-ML/
│
├── data/
│   └── creditcard.csv
│
├── notebooks/
│   └── fraud_detection.ipynb
│
├── images/
│
├── models/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## Machine Learning Workflow

### 1. Data Loading

- Import required libraries
- Load the dataset
- Verify dataset structure

### 2. Dataset Exploration

- Dataset information
- Statistical summary
- Missing value analysis
- Duplicate record detection
- Class distribution

### 3. Exploratory Data Analysis (EDA)

- Class distribution visualization
- Transaction amount distribution
- Transaction time distribution
- Correlation heatmap
- Feature correlation analysis

### 4. Data Preprocessing

- Duplicate removal
- Feature and target separation
- Feature scaling
- 80:20 Train-Test Split
- Stratified sampling

### 5. Model Development

Three supervised machine learning algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

### 6. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Classification Report
- Confusion Matrix

### 7. Model Comparison

The performance of all models was compared to determine the best-performing classifier.

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|---------:|----------:|--------:|---------:|
| Logistic Regression | 97.26% | 5.11% | 87.37% | 9.65% |
| Decision Tree | 99.90% | 73.49% | 64.21% | 68.54% |
| **Random Forest** | **99.95%** | **94.52%** | **72.63%** | **82.14%** |

### Best Performing Model

**Random Forest** achieved the highest overall performance, providing the best balance between precision and recall while maintaining excellent classification accuracy.

---

## Feature Importance

The Random Forest model was further analyzed to determine the most influential features contributing to fraud detection using feature importance scores.

---

## Output

The project automatically generates:

### Saved Models

```
models/
├── logistic_regression.pkl
├── decision_tree.pkl
└── random_forest.pkl
```

### Generated Visualizations

- Class Distribution
- Transaction Amount Distribution
- Transaction Time Distribution
- Correlation Heatmap
- Confusion Matrices
- Model Comparison
- Feature Importance

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/Fraud-Detection-Using-ML.git
```

Navigate to the project directory:

```bash
cd Fraud-Detection-Using-ML
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment:

### Windows

```bash
.venv\Scripts\activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Running the Project

1. Place the dataset inside the `data/` folder.

```
data/
└── creditcard.csv
```

2. Open the notebook:

```
notebooks/fraud_detection.ipynb
```

3. Run all notebook cells sequentially.

---

## Future Improvements

Potential enhancements include:

- Hyperparameter tuning using GridSearchCV
- Cross-validation
- Precision-Recall Curve analysis
- ROC Curve visualization
- Handling class imbalance using SMOTE
- Real-time fraud prediction
- Model deployment using Flask or FastAPI

---

## Author

**Shlok Singh**

B.Tech Computer Science Engineering

Machine Learning | Artificial Intelligence | Data Science

---

## License

This project is licensed under the MIT License.