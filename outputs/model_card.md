# Model Card

## Model Name

Customer Churn Prediction Model

---

## Intended Use

The model predicts whether a customer is likely to churn within the target prediction window.

Primary users:

* Marketing teams
* Customer success teams
* CRM systems

---

## Data Sources

* Customer demographics
* Order history
* Support interactions
* Campaign engagement
* RFM features

---

## Target Variable

Churned

Values:

* 0 = Active Customer
* 1 = Churned Customer

---

## Model Types Evaluated

### Baseline Model

Logistic Regression

### Final Model

Random Forest Classifier

---

## Features

Examples:

* Age
* Membership Tier
* Total Orders
* Total Spending
* Average Order Value
* Support Ticket Count
* Recency
* Frequency
* Monetary

---

## Performance Evaluation

Metrics used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

Actual performance values are reported in metrics.json.

---

## Limitations

* Performance depends on data quality.
* Customer behavior may change over time.
* External factors are not included.

---

## Ethical Considerations

* Predictions should support human decision-making.
* Customers should not be denied service based solely on model outputs.
* Retention campaigns should avoid unfair targeting.

---

## Monitoring Requirements

Monitor:

* Data drift
* Prediction drift
* Model performance
* Business outcomes

Retrain periodically when performance declines.
