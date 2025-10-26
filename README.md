# 📊 Regression Analysis

This project explores various **regression techniques** and their optimization methods using **scikit-learn**.  
It demonstrates how to build, evaluate, and regularize linear models, as well as extend them to handle non-linear and classification problems.

---

## 📂 Project Overview

The goal of this notebook is to understand the **core concepts of regression**, including:
- Linear Regression  
- Gradient Descent Optimization  
- Polynomial Regression  
- Regularization (Ridge, Lasso, Elastic Net)  
- Logistic & Softmax Regression (for classification)

Each section includes model fitting, prediction, visualization, and interpretation of results.

---

## 🧰 Tools & Libraries

- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib / Seaborn**
- **Scikit-learn**

---

## ⚙️ Workflow

### 1. Linear Regression
- Implemented manually using the **Normal Equation**:
  \[
  \theta = (X^T X)^{-1} X^T y
  \]
- Verified results with `LinearRegression()` from scikit-learn.
- Compared with **Batch Gradient Descent** and **Stochastic Gradient Descent (SGD)** optimizers.

### 2. Polynomial Regression
- Created polynomial features using `PolynomialFeatures(degree=2)` to fit non-linear data.
- Demonstrated:
  - **Underfitting:** when degree is too low  
  - **Overfitting:** when degree is too high  

### 3. Regularization
- Applied different techniques to handle overfitting:
  - **Ridge Regression (L2)**  
  - **Lasso Regression (L1)**  
  - **Elastic Net (L1 + L2)**
- Compared model performance across regularization strengths.

### 4. Model Evaluation
- Split data into **training**, **validation**, and **test** sets.
- Used pipelines for scaling and polynomial transformation.
- Measured validation errors over epochs to find optimal model complexity.

### 5. Logistic & Softmax Regression
- Used **Logistic Regression** for binary classification.
- Extended to **Softmax Regression** for multi-class tasks using “one-vs-all” internally.
- Visualized **decision boundaries** and **probability contours**.

---

## 📊 Results & Insights

- Linear Regression and Normal Equation gave **identical results**, confirming theoretical consistency.  
- SGD achieved similar accuracy but with **faster computation** on large datasets.  
- Polynomial features effectively captured non-linear trends.  
- Regularization (especially Ridge) reduced overfitting while maintaining good generalization.  
- Logistic and Softmax regression correctly handled classification tasks with high accuracy.  

---


## 🧩 Key Takeaways

- **Gradient Descent** provides flexibility for large datasets where Normal Equation is computationally expensive.  
- **Polynomial Regression** adds non-linearity but requires **regularization** to avoid overfitting.  
- **Ridge and Lasso** are essential tools for balancing model complexity.  
- **Softmax Regression** extends logistic regression for multi-class problems with built-in regularization.  

---

## 🏁 Conclusion

This project provides a solid foundation in **regression analysis** — from linear models to advanced regularized and classification techniques.  
It highlights the trade-offs between **bias and variance**, the power of **gradient optimization**, and the importance of **model evaluation** for real-world applications.
