# Error Analysis

## Objective

The purpose of this analysis is to understand where the churn prediction model makes mistakes and identify opportunities for improvement.

---

## Model Summary

Model Used: Random Forest Classifier

Target Variable:

* 0 = Active Customer
* 1 = Churned Customer

Evaluation Metrics:

* Accuracy: Refer to metrics.json
* Precision: Refer to metrics.json
* Recall: Refer to metrics.json
* F1 Score: Refer to metrics.json

---

## False Positive Analysis

False positives occur when the model predicts that a customer will churn, but the customer actually remains active.

### Example 1

Customer ID: [Replace with Actual Customer ID]

Observations:

* High recency
* Moderate spending
* Active campaign engagement

Interpretation:
The model may have interpreted recent inactivity as churn risk despite continued engagement.

---

### Example 2

Customer ID: [Replace with Actual Customer ID]

Observations:

* Low order frequency
* Strong historical spending

Interpretation:
The customer remains valuable despite infrequent purchases.

---

### Example 3

Customer ID: [Replace with Actual Customer ID]

Interpretation:
Potential overestimation of churn risk due to limited behavioral signals.

---

### Example 4

Customer ID: [Replace with Actual Customer ID]

Interpretation:
Customer behavior resembles churned customers but remained active.

---

### Example 5

Customer ID: [Replace with Actual Customer ID]

Interpretation:
High campaign engagement may have prevented churn despite risk indicators.

---

## False Negative Analysis

False negatives occur when the model predicts that a customer will remain active, but the customer actually churns.

### Example 6

Customer ID: [Replace with Actual Customer ID]

Observations:

* Strong purchase history
* Sudden disengagement

Interpretation:
The model failed to detect an abrupt behavioral change.

---

### Example 7

Customer ID: [Replace with Actual Customer ID]

Interpretation:
Support-related dissatisfaction may not be fully captured by current features.

---

### Example 8

Customer ID: [Replace with Actual Customer ID]

Interpretation:
Customer exhibited subtle churn indicators not detected by the model.

---

### Example 9

Customer ID: [Replace with Actual Customer ID]

Interpretation:
Recent purchases may have masked underlying churn risk.

---

### Example 10

Customer ID: [Replace with Actual Customer ID]

Interpretation:
Behavioral signals were insufficient to distinguish future churn.

---

## Key Findings

1. Recency is a strong predictor but may create false positives.
2. Customer spending helps distinguish valuable customers.
3. Support interactions contribute meaningful churn signals.
4. Campaign engagement should be incorporated more strongly.
5. Additional behavioral features may improve performance.

---

## Recommendations

1. Add web activity features.
2. Add campaign engagement scores.
3. Explore Gradient Boosting or XGBoost models.
4. Tune classification thresholds based on business priorities.
5. Monitor prediction errors after deployment.

---

## Conclusion

The model demonstrates useful predictive performance but should be considered a decision-support tool rather than a fully automated decision system. Continuous monitoring and retraining are recommended.
