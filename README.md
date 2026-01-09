# Predicting Online Shopper Purchasing Intent

This project builds a **machine‑learning model to predict whether an online shopping session will result in a purchase**, and translates predictions into **actionable marketing interventions**.

## Objective

* Predict session‑level purchase intent (conversion vs. no conversion)
* Identify key behavioral drivers of conversion
* Design a **real‑time decision framework** to improve marketing ROI

## Data & Features

* Clickstream and session data (page views, bounce/exit rates, time on site)
* User attributes (new vs. returning, weekend, month)
* Engineered features and encoded categorical variables

## Methods

* **Exploratory Data Analysis (EDA)** to uncover behavioral patterns linked to conversion
* **Logistic Regression** as an interpretable baseline model
* **Random Forest** to capture nonlinear relationships
* **PCA + K‑means clustering** to identify session archetypes and improve predictive power
* Evaluated models using **Accuracy, Precision, Recall, and F1‑score** (accounting for class imbalance)

## Key Results

* Baseline logistic regression achieved high accuracy but low precision due to class imbalance
* Best model (**Random Forest + PCA + Clustering**) achieved:

  * **97.4% Accuracy**
  * **85.3% Precision**
  * **97.6% Recall**
  * **F1 = 0.91**
* Behavioral signals such as **PageValues (+)** and **Bounce/Exit Rates (−)** strongly influence conversion

## Business Impact

* Enables **real‑time targeting** of high‑intent sessions with promotions or nudges
* Reduces unnecessary marketing spend on low‑intent users
* Demonstrates how ML can directly support **conversion optimization and revenue growth**

## Skills Demonstrated

* Classification modeling & evaluation
* Feature engineering & dimensionality reduction
* Unsupervised learning (clustering)
* Translating ML outputs into business decisions
