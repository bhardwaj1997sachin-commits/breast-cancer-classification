# 🩺 Breast Cancer Classification — ML Assignment

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-orange)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-yellow)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> Supervised Learning project using the Wisconsin Breast Cancer Dataset to classify tumors as Malignant or Benign — built as part of an ML assignment targeting healthcare analytics use cases.

---

## 📌 Project Overview

This project builds, evaluates, and compares five machine learning classifiers to assist radiologists in flagging malignant tumors prior to specialist review. The dataset consists of 569 biopsy samples with 30 numerical features extracted from cell nuclei images.

**Key focus:** Minimising false negatives (missed malignancies) — Recall is the primary evaluation metric.

---

## 📁 Project Structure

```
breast-cancer-classification/
│
├── breast_cancer_classification.ipynb   ← Main Jupyter Notebook (all tasks)
├── README.md                            ← This file
│
└── outputs/                             ← Auto-generated plots (after running notebook)
    ├── class_distribution.png
    ├── feature_distributions.png
    ├── boxplots.png
    ├── correlation_heatmap.png
    ├── top5_features.png
    ├── confusion_matrices.png
    ├── roc_curves.png
    ├── metrics_comparison.png
    └── feature_importance.png
```

---

## 🧪 Tasks Completed

| Task | Description | Marks |
|------|-------------|-------|
| Task 1 | Data Loading & Exploratory Analysis | 15 |
| Task 2 | Data Preprocessing & Justification | 10 |
| Task 3 | Model Training (5 models + GridSearchCV tuning) | 25 |
| Task 4 | Evaluation Metrics & Visualizations | 30 |
| Task 5 | Final Recommendation Report | 20 |
| **Total** | | **100** |

---

## 🤖 Models Trained

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest (default)
- **Random Forest (Tuned — GridSearchCV, scoring=recall)** ✅ Recommended
- Support Vector Machine (SVM)

---

## 📊 Key Visualizations

- Class imbalance bar chart & pie chart
- Feature distributions (histograms & box plots)
- Correlation heatmap (30 features)
- Top 5 predictive features (bar chart)
- Confusion matrices for all models
- ROC curves — all models on one chart
- Feature importance — Tuned Random Forest

---

## ⚙️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/bhardwaj1997sachin-commits/breast-cancer-classification.git
cd breast-cancer-classification

# 2. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

# 3. Launch the notebook
jupyter notebook breast_cancer_classification.ipynb
```

---

## 🏆 Recommended Model: Tuned Random Forest

The Tuned Random Forest (via GridSearchCV, 5-fold CV, recall-scored) delivers the best performance on the most critical metric — **Recall** — ensuring the fewest malignant cases are missed. ROC-AUC and F1-Score remain competitive, confirming the model does not sacrifice overall accuracy for recall.

> ⚠️ This model is intended as a **clinical decision support tool** — all flagged cases must undergo specialist review.

---

## 👤 Author

**Sachin Bhardwaj**  
Data Analyst Intern | Meritshot EdTech  
GitHub: [@bhardwaj1997sachin-commits](https://github.com/bhardwaj1997sachin-commits)  
Kaggle: [sachinbhardwaj97](https://www.kaggle.com/sachinbhardwaj97)
