# 🔍 Anomaly Detection in Credit Card Transactions

<p align="center">
  <i>Detecting the invisible – Finding fraud in a sea of authentic transactions using AI</i>
</p>

---

## 🧠 Overview

This project demonstrates an **unsupervised anomaly detection** system designed to identify **fraudulent credit card transactions** in a **heavily imbalanced dataset**. By detecting transactions that deviate from the norm, the system flags suspicious activity for further inspection, thus helping prevent financial fraud.

---

## 📌 Problem Statement

🚨 Credit card fraud is a major issue in the finance industry. In this project, we aim to:
- Detect **fraudulent transactions** treated as anomalies.
- Use the [Kaggle Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).
- Apply **feature engineering**, **dimensionality reduction**, and **anomaly detection algorithms** to build a robust fraud detection pipeline.

---

## 📊 Dataset Overview

| Property            | Description                                     |
|---------------------|-------------------------------------------------|
| 📁 **Source**       | [Kaggle Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) |
| 🔢 **Transactions** | ~285,000 total records                          |
| 📉 **Frauds**       | ~0.17% (extremely imbalanced)                   |
| 🧪 **Features**     | PCA components V1–V28, `Time`, `Amount`, `Class` (0 = authentic, 1 = fraud) |

---

## ⚙️ Project Workflow

📌 **Step-by-step pipeline:**

1. 🧹 **Preprocessing**
   - Feature transformation and standardization
   - Handling imbalance with statistical insights

2. 📊 **EDA (Exploratory Data Analysis)**
   - Visualizing distributions & correlations
   - Fraud vs non-fraud behavior

3. 🧠 **Modeling Techniques**
   - ✅ Isolation Forest  
   - 🧪 One-Class SVM  
   - 🧬 Autoencoders *(optional)*  

4. 📏 **Evaluation**
   - Confusion Matrix
   - Precision, Recall, F1-Score, ROC-AUC
   - Runtime & memory usage tracking

---

## 📈 Results Summary

| 🧠 Model           | 🎯 Precision | 🔁 Recall | 📊 F1-Score | 🧮 ROC-AUC |
|-------------------|-------------|-----------|-------------|------------|
| Isolation Forest  | 0.93        | 0.86      | 0.89        | 0.97       |
| One-Class SVM     | 0.85        | 0.78      | 0.81        | 0.95       |

> 💡 *Best results achieved using Isolation Forest after feature selection.*

---

## 🚀 Getting Started

### 🔧 Requirements

```bash
pip install numpy pandas matplotlib seaborn scikit-learn plotly
```

### ▶️ Run the Notebook

```bash
jupyter notebook anomaly_detection.ipynb
```

✅ **Note**: Place `creditcard.csv` inside `input/` folder or update the path in the code:
```
📁 ../input/creditcardfraud/creditcard.csv
```

---

## 🧠 Key Learnings

- 📉 Reducing feature dimensionality is crucial for anomaly detection performance.
- 📊 Visualizations like t-SNE or PCA help explain hidden patterns.
- 🧠 Memory & runtime tracking adds practical value for real-world deployment.

---

## 📁 Folder Structure

```
📦 anomaly-detection-creditcard/
 ┣ 📜 anomaly_detection.ipynb
 ┣ 📂 input/
 ┃ ┗ 📜 creditcard.csv
 ┗ 📜 README.md
```

---

## 👨‍💻 Author

**Aditya Walia**  
🚀 Passionate about **Machine Learning**, **Fintech**, and **Intelligent Anomaly Detection**  
📬 [Connect with me on LinkedIn](https://www.linkedin.com/in/aditya-walia-68b93824a)

---

⭐ If you liked this project, give it a **star** and consider contributing!
