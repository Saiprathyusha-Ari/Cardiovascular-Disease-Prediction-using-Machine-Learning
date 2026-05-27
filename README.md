# ❤️ Cardiovascular Disease Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting **cardiovascular disease risk** using Machine Learning techniques.  
The workflow includes **data preprocessing, feature engineering, exploratory data analysis (EDA), model training, evaluation, and comparison of multiple machine learning algorithms**.

The goal is to identify patterns in patient health data and determine whether a patient is likely to have cardiovascular disease.

---

## 📂 Dataset

Dataset: **Cardio Health Dataset**

Features include:

- Age
- Gender
- Height
- Weight
- Blood Pressure (Systolic / Diastolic)
- Cholesterol Level
- Glucose Level
- Smoking Habit
- Alcohol Consumption
- Physical Activity
- Target Variable: `cardio`

---

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Loaded dataset using **Pandas**
- Removed unnecessary columns (`id`)
- Removed outliers using **quantile filtering**
- Handled missing/null values
- Feature scaling using **StandardScaler**

### 2. Feature Engineering
Created additional health indicators:

- **BMI (Body Mass Index)**
- **MAP (Mean Arterial Pressure)**
- **Age Group Classification**

### 3. Exploratory Data Analysis (EDA)
Performed:

- Dataset statistics
- Correlation Heatmap
- Feature Importance Visualization
- ROC Curve Analysis
- Confusion Matrix Visualization

### 4. Model Training & Evaluation

Implemented and compared multiple Machine Learning models:

✔ Logistic Regression  
✔ Support Vector Machine (SVM)  
✔ Gaussian Naive Bayes  
✔ Decision Tree Classifier  
✔ Random Forest Classifier  
✔ K-Nearest Neighbors (KNN)  
✔ XGBoost Classifier  
✔ Deep Neural Network (TensorFlow/Keras)

---

## 🛠 Technologies Used

**Programming Language:**
- Python

**Libraries:**
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- TensorFlow / Keras

---

## 📊 Model Evaluation Metrics

Models were evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix
- ROC Curve
- AUC Score

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/project-name.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

---

## 📁 Project Structure

```text
├── code.ipynb
├── data_cleaned.csv
├── cardio_train.csv
├── README.md
```

---

## 🎯 Results

The project compares multiple machine learning algorithms to determine the most effective approach for cardiovascular disease prediction based on healthcare indicators.

---

## 🔮 Future Improvements

- Hyperparameter tuning
- Cross-validation optimization
- Model deployment using Flask / Streamlit
- Real-time prediction web application
- Explainable AI (SHAP / LIME)

---

