تمام يا سوندس 💪
هنا النسخة النهائية الكاملة للـ README مع **Authors مختصرين** وجاهزة للنشر على GitHub:

---

# IEEE-CIS Fraud Detection ML Project

A machine learning system developed to detect fraudulent financial transactions using the IEEE-CIS dataset. The project focuses on handling extreme class imbalance and building a robust, production-ready modeling pipeline.

---

## Project Objective

The main challenge of this dataset is the severe class imbalance (≈99% legitimate transactions vs. ≈1% fraud).
The system prioritizes **Recall for the fraud class**, ensuring that fraudulent transactions are correctly identified even in highly skewed financial data.

---

## Project Workflow

### 1. Data Understanding & Preprocessing

* Conducted detailed Exploratory Data Analysis (EDA) to understand fraud distribution patterns.
* Analyzed missing values and removed highly sparse or redundant features to improve model stability.
* Applied consistent preprocessing steps to ensure compatibility between training and deployment pipelines.

---

### 2. Feature Engineering

* Engineered and refined identity and transaction-level attributes to improve predictive performance.
* Implemented selective noise reduction strategies to eliminate low-signal features.
* Ranked features statistically and identified the **Top 6** and **Top 20** most influential features.
* Designed structured input mapping logic to ensure smooth transition from raw user input to model-ready format.

---

### 3. Model Training & Optimization

* Benchmarked 8 classification algorithms, including:

  * Logistic Regression
  * Random Forest
  * XGBoost
  * LightGBM

* Implemented a **manual stacking architecture**, where base model predictions were used as inputs for a meta-learner (LightGBM).

* Applied automated hyperparameter tuning using Optuna to improve sensitivity to fraudulent cases.

---

## Model Performance

Evaluation was conducted using stratified validation to preserve class distribution.

* **Recall (Fraud Class): 0.96** – Successfully identifies most fraudulent transactions.

> ⚠️ Note: The model prioritizes recall to ensure fraudulent transactions are rarely missed.

---

## Deployment

* Developed an interactive user interface using Gradio.
* Implemented dual prediction modes:

  * **Standard Mode** (Top 6 features) for fast risk assessment.
  * **Advanced Mode** (Top 20 features) for deeper fraud analysis.
* Integrated preprocessing and feature mapping logic into a unified prediction pipeline.

---

## Technologies

* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, LightGBM, XGBoost, Optuna
* **Interface:** Gradio
* **Environment:** Jupyter Notebook

---

## Authors / Contributors

* **Amal Elsaieh Mahmoud** – Data exploration, preprocessing, and feature engineering.
* **Sonds Mohammad Ahmed** – Enhanced features, trained and selected models, stacking, tuning, and Gradio deployment.
