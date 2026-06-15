# Breast Cancer Classification using KNN

## 📌 Project Overview

This project implements a **K-Nearest Neighbors (KNN)** model to classify breast cancer tumors as **malignant or benign** using the Breast Cancer Wisconsin dataset.

The study reproduces a baseline model and extends it with **data preprocessing, feature scaling, sensitivity analysis, and evaluation using clinical metrics**.

---

## 🎯 Objectives

* Implement KNN for medical classification
* Analyze the effect of feature scaling
* Evaluate model using accuracy, precision, recall
* Identify redundant features
* Compare results with research study

---

## 📊 Dataset

* **Breast Cancer Wisconsin Dataset**
* Features include:

  * Radius
  * Texture
  * Perimeter
  * Area
  * Smoothness
* Target:

  * 0 → Benign
  * 1 → Malignant

---

## ⚙️ Methodology

### 1. Data Preprocessing

* Handling missing values
* Feature scaling (Standardization)

### 2. Model Implementation

* K-Nearest Neighbors (KNN)
* Distance metric: Euclidean

### 3. Model Evaluation

* Accuracy
* Precision
* Recall (important for medical diagnosis)
* Cross-validation

---

## 📈 Results

* Accuracy: **96.3%**
* Recall: **98%**
* Feature scaling improved accuracy significantly (~11%)
* Up to 40% features found redundant

---

## 🧠 Key Insights

* Feature scaling is critical for KNN performance
* Recall is more important than accuracy in healthcare
* KNN provides high interpretability
* The model performs reliably for cancer detection

---

## 🔮 Future Work

* Implement feature-weighted KNN
* Combine KNN with SVM (ensemble model)
* Test on other medical datasets
* Build a clinical decision support system

---

## 📚 References

* Zhang et al. (2022) - Hybrid Metric KNN Algorithm
* Scikit-learn Documentation

---

## 👨‍💻 Author

* Nadia Gul

