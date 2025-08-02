
# 🧠 Stroke Prediction using PCA and Machine Learning

## 📌 Overview

This project applies Principal Component Analysis (PCA) and machine learning techniques to predict the likelihood of a stroke based on patient health data. It involves data preprocessing, dimensionality reduction, and supervised learning.

---

## 🎯 Objective

To predict stroke occurrences using key patient health indicators and optimize model performance using PCA for feature reduction.

---

## 📊 Dataset

- Dataset includes features such as:
  - Age, hypertension, heart disease, marital status, work type, residence, glucose level, BMI, and smoking status.
- Target: Stroke (0 = No, 1 = Yes)

---

## 🔍 Workflow

### 1. Data Preprocessing
- Handled missing values, encoded categorical variables
- Standardized features before applying PCA

### 2. Dimensionality Reduction
- Applied PCA to reduce multicollinearity and improve model efficiency

### 3. Model Training
- Trained machine learning models (e.g., Logistic Regression, Random Forest, etc.) using `scikit-learn`

### 4. Evaluation
- Accuracy, confusion matrix, ROC curve

---

## ✅ Results

- Effective feature reduction using PCA without significant loss of accuracy
- Model evaluated using relevant classification metrics

---

## 🛠️ Technologies Used

- Python (Jupyter Notebook)
- Libraries:
  - numpy, pandas
  - matplotlib
  - scikit-learn

---

## 📁 Repository Structure

```
stroke-prediction-pca/
│
├── Stroke_Prediction_PCA.ipynb   # Main notebook
├── README.md                     # Project documentation
└── requirements.txt              # Python dependencies
```

---

## 🚀 How to Run

1. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```

2. Open the notebook in Jupyter:
   ```bash
   jupyter notebook Stroke_Prediction_PCA.ipynb
   ```

---

## 📬 Contact

- 📧 your-email@example.com
- 💼 LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- 🧑‍💻 GitHub: [Your GitHub](https://github.com/yourusername)

---

## ⚠️ Disclaimer

This project is intended for educational purposes only and should not be used for actual medical diagnosis.

---
