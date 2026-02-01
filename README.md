# 🩺 Task 5: Train-Test Split & Evaluation

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit_Learn-orange?logo=scikit-learn)

## 📖 Overview
**Task 5** introduces the core concept of Supervised Learning: training a model and validating its performance. Using the **UCI Heart Disease Dataset**, we built a binary classifier to predict heart disease risk.

## ⚙️ Workflow
1.  **Data Loading:** Parsed the raw Cleveland dataset and handled missing values (`?`).
2.  **Binary Conversion:** Mapped target values 1-4 to `1` (Disease) for binary classification.
3.  **Train-Test Split:** Split data 80/20 using `train_test_split` with a fixed random seed.
4.  **Modeling:** Trained a **Logistic Regression** model.
5.  **Evaluation:** Analyzed performance using `Accuracy`, `Precision`, `Recall`, and `Confusion Matrix`.

## 📊 Key Results
* **Algorithm:** Logistic Regression
* **Test Set Size:** 20% of data
* **Metrics:**
    * *Accuracy:* ~80-85% (Varies by run/seed)
    * *Confusion Matrix:* Visualized False Positives vs False Negatives.
<img width="501" height="393" alt="image" src="https://github.com/user-attachments/assets/e394b022-d241-4af6-9fed-06b4bb01c270" />

## 💡 Why Split the Data?
We split data into **Training** (the textbook) and **Testing** (the exam) sets.
* If we test on the same data we trained on, the model might just "memorize" the answers (overfitting).
* Testing on unseen data gives us a realistic estimate of how the model performs in the real world.

## 📂 Deliverables
* [📓 Jupyter Notebook](./Task_5.ipynb)
