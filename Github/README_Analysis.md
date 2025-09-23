# Breast Cancer Classification -- Decision Trees

## 📌 Project Overview

This project uses **Decision Tree classification** on the **Wisconsin
Diagnostic Breast Cancer (WDBC)** dataset to predict whether tumors are
**Benign (B)** or **Malignant (M)**. The goal is to evaluate model
performance across different train/test splits and demonstrate the
interpretability of decision trees in a medical context.

------------------------------------------------------------------------

## 📊 Dataset

-   **Source**: Wisconsin Diagnostic Breast Cancer dataset\
-   **Samples**: 569 tumor cases\
-   **Features**: 30 numeric predictors (e.g., cell radius, smoothness,
    concavity)\
-   **Target**: Diagnosis → *Benign (B)* or *Malignant (M)*

------------------------------------------------------------------------

## ⚙️ Methods

-   Built **Decision Tree models** using `rpart` (R) / `sklearn.tree`
    (Python equivalent).\
-   Evaluated performance with **train/test splits**: 50/50, 75/25,
    25/75, 85/15.\
-   Measured performance via **accuracy** and **misclassification
    counts**.\
-   Visualized decision trees for interpretability.

------------------------------------------------------------------------

## 📈 Results

  Split     Train Size   Test Size   Misclassified    Accuracy
  ------- ------------ ----------- --------------- -----------
  50/50            284         285              29   **89.8%**
  75/25            426         143              13   **90.9%**
  25/75            142         427              34   **92.0%**
  85/15            483          86               4   **95.3%**

------------------------------------------------------------------------

## 🔍 Key Insights

-   Accuracy ranged from **\~90% to 95%** depending on the split.\
-   Larger **training sets** (85/15) produced the highest accuracy
    (95.3%), but small test samples reduce reliability.\
-   Balanced splits (50/50) offered more **generalizable results** at
    slightly lower accuracy.\
-   Decision Trees provided **interpretable and strong performance** for
    distinguishing tumor classes.

------------------------------------------------------------------------

## 🚀 Future Work

-   Apply **k-fold cross-validation** to improve robustness.\
-   Compare against **ensemble models** (Random Forest, Gradient Boosted
    Trees).\
-   Explore **feature importance** to identify the strongest predictors
    of malignancy.

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   **Language**: R (with potential Python equivalents)\
-   **Libraries**: `rpart`, `rpart.plot`, `tidyverse`

------------------------------------------------------------------------

## 📂 Repository Structure

    breast-cancer-decision-tree/
    │── Analysis.ipynb          # Jupyter Notebook
    │── WDBC_DecisionTree.Rmd   # R Markdown code
    │── WDBC-1.csv              # Dataset (if shareable)
    │── README.md               # Project documentation
