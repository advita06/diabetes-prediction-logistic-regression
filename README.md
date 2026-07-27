#  Diabetes Prediction using Logistic Regression

A Machine Learning project that predicts whether a patient is likely to have diabetes using the **Pima Indians Diabetes Dataset**. This project demonstrates the complete machine learning workflow, including data preprocessing, feature scaling, model training, evaluation, and interpretation of model coefficients.

---

## Project Overview

Diabetes is one of the most common chronic diseases worldwide. Early prediction can help in timely diagnosis and treatment. In this project, a **Logistic Regression** model is built to classify patients as diabetic or non-diabetic based on various medical attributes.

The project covers the complete machine learning pipeline from raw data to model evaluation.

---

##  Objective

To build a binary classification model that predicts whether a patient has diabetes based on medical measurements such as:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

---

##  Dataset

**Dataset:** Pima Indians Diabetes Dataset

The dataset contains medical information of female patients and a target column:

- **0 → No Diabetes**
- **1 → Diabetes**

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab
- GitHub

---

##  Machine Learning Workflow

### 1. Data Loading
- Loaded the dataset using Pandas.

### 2. Data Exploration
- Checked data types
- Examined statistical summaries
- Identified missing and invalid values

### 3. Data Preprocessing
- Replaced medically invalid zero values with missing values
- Performed Median Imputation
- Prepared clean data for training

### 4. Train-Test Split
- Split the dataset into:
  - 80% Training Data
  - 20% Testing Data

### 5. Feature Scaling
- Applied **StandardScaler** to standardize numerical features.

### 6. Model Building
- Trained a **Balanced Logistic Regression** model.

### 7. Model Evaluation
The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

### 8. Model Interpretation
- Analyzed Logistic Regression coefficients to understand feature importance.

---

##  Key Insights

- **Glucose** showed the strongest positive influence on diabetes prediction.
- **BMI** was another significant contributing feature.
- Logistic Regression proved to be an effective baseline model for this binary classification problem.

---

##  Project Structure

```
Diabetes-Prediction-Logistic-Regression/
│
├── Diabetes_Prediction_Logistic_Regression.ipynb
├── README.md
```

---

##  Learning Outcomes

Through this project, I gained hands-on experience in:

- Data Cleaning
- Handling Missing Values
- Median Imputation
- Feature Scaling
- Binary Classification
- Logistic Regression
- Model Evaluation
- Machine Learning Workflow
- Model Interpretation

---

##  Author

ADVITA

This project was developed as part of my Machine Learning learning journey to understand and implement a complete binary classification workflow using Logistic Regression.