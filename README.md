# 🧠 Feature Selection Techniques in Machine Learning

## Overview
This project demonstrates the application of **feature selection techniques** in machine learning and evaluates their impact on model performance. A baseline classification model is compared with models built using selected features to understand the trade-off between **dimensionality reduction** and **predictive accuracy**.  

## 📊 Dataset
The **Breast Cancer Wisconsin dataset** from the `scikit-learn` library is used.

- **Samples:** 569  
- **Features:** 30 numerical features  
- **Target variable:**
  - 0 → Benign (non-cancerous)  
  - 1 → Malignant (cancerous)  

This dataset is ideal for feature selection due to **feature redundancy** and **strong class separation**.

## 🛠 Workflow
1. Load and prepare the dataset  
2. Perform **Exploratory Data Analysis (EDA)**  
3. Train a **baseline Logistic Regression model** using all features  
4. Apply feature selection techniques:
   - **ANOVA (SelectKBest)**  
   - **Mutual Information**  
   - **Recursive Feature Elimination (RFE)**  
5. Train and evaluate models using selected features  
6. Compare model performance using **accuracy** and **visualizations**

## ✨ Feature Selection Techniques
- **ANOVA (f_classif):** Selects features based on statistical significance with respect to the target.  
- **Mutual Information:** Captures both linear and non-linear dependencies between features and the target.  
- **RFE (Recursive Feature Elimination):** Iteratively removes less important features based on model coefficients.

## 📈 Results
- Feature selection reduces the number of features from **30 → 10**  
- Baseline model achieves the highest accuracy with all features  
- Feature-selected models maintain **comparable performance** while improving **interpretability** and **simplicity**  
- Performance comparison is presented using a **results table** and an **accuracy bar chart**

## 🔑 Key Observations
- Feature selection does **not always improve accuracy**; it balances performance and model complexity  
- ANOVA may reduce accuracy slightly since it evaluates features independently  
- RFE provides a balanced trade-off by selecting features based on model performance

## 💻 Technologies Used
- Python  
- scikit-learn  
- pandas  
- numpy  
- matplotlib  
- seaborn (for EDA)

## 📝 Conclusion
This project highlights the importance of **feature selection** in building efficient and interpretable machine learning models. By comparing multiple feature selection techniques against a baseline model, it demonstrates how **dimensionality reduction** can be achieved **without significantly compromising performance**.