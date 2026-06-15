# Customer Churn Prediction Model

## Project Overview

This repository contains the machine learning pipeline developed to predict customer churn for a direct-to-consumer (D2C) personal care brand.

The objective is to identify customers who are likely to churn within the prediction window and provide actionable insights to support retention strategies.

---

## Problem Statement

Customer churn directly impacts revenue and customer lifetime value. The goal of this project is to build a predictive model that identifies customers at risk of churn before they leave the platform.

---

## Dataset

The model uses the following datasets:

* customers.csv
* orders.csv
* support_tickets.csv
* campaigns.csv
* web_events.csv
* churn_labels.csv

Only information available on or before the snapshot date was used for feature generation.

---

## Feature Engineering

The following features were created:

### Customer Features

* Age
* Gender
* Membership Tier
* City

### Transaction Features

* Total Orders
* Total Spending
* Average Order Value

### Support Features

* Support Ticket Count

### RFM Features

* Recency
* Frequency
* Monetary

---

## Train-Test Split

The dataset was divided into training and testing subsets using an 80:20 split.

Random State: 42

---

## Models Evaluated

### Baseline Model

Logistic Regression

### Final Model

Random Forest Classifier

---

## Evaluation Metrics

The following metrics were used:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

Detailed metrics are available in:

metrics.json

---

## Feature Importance

Feature importance analysis was performed using the Random Forest model to identify the most influential predictors of churn.

Key drivers include:

* Recency
* Frequency
* Monetary
* Total Spending
* Support Ticket Count

---

## Repository Structure

```text
customer-churn-model/
│
├── data/
├── notebooks/
│   └── churn_prediction.ipynb
│
├── models/
│   └── churn_model.pkl
│
├── outputs/
│
├── metrics.json
├── error_analysis.md
├── model_card.md
├── requirements.txt
└── README.md
```

## How to Run

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Notebook

Open:

```text
notebooks/churn_prediction.ipynb
```

and execute all cells.

### Outputs Generated

* churn_model.pkl
* metrics.json
* confusion_matrix.png
* feature_importance.png
* final_churn_dataset.csv

---

## Business Impact

This model enables the business to:

* Identify customers at risk of churn
* Prioritize retention efforts
* Improve customer lifetime value
* Reduce unnecessary marketing spend
* Support CRM decision-making

---

## Limitations

* Performance depends on data quality.
* Customer behavior may change over time.
* External market factors are not included.

---

## Future Improvements

* Incorporate web activity features.
* Experiment with Gradient Boosting and XGBoost.
* Implement automated retraining.
* Add model monitoring and drift detection.

---

## Conclusion

The churn prediction model demonstrates the ability to identify high-risk customers using customer demographics, transaction behavior, support interactions, and RFM features. The solution serves as a foundation for proactive customer retention initiatives.
