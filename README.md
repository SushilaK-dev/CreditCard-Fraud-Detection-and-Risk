
├── Problem Statement
├── Dataset Overview
├── Exploratory Data Analysis
├── Data Preprocessing
├── Machine Learning Models
│     ├── Decision Tree
│     └── Random Forest
├── Model Evaluation
├── Results & Insights
├── Technologies Used
└── Conclusion

The rapid growth of credit card transactions has led to an increase in fraudulent activities, resulting in significant financial losses for businesses and customers.
This project aims to analyze transaction patterns and develop a machine learning model to identify potentially fraudulent transactions,
enabling more effective fraud detection and risk mitigation.

Results & Evaluation
Analyzed a highly imbalanced credit card transaction dataset containing both genuine and fraudulent transactions.
Fraudulent transactions represented only a small percentage of the overall dataset, making fraud detection a challenging classification problem.
Model Performance
Model	Accuracy
Random Forest	99.73%
Decision Tree	99.53%

The Random Forest model achieved slightly higher accuracy than the Decision Tree model and demonstrated better overall classification performance.
## Evaluation Metrics
Metric	Value
Accuracy	99.53%
Precision	13.33%
Recall	11.76%
F1-Score	12.50%

## Confusion Matrix Analysis
Actual / Predicted	Genuine	Fraud
Genuine	1590	13
Fraud	15	2

The model correctly classified the majority of genuine transactions but identified only a small proportion of fraudulent transactions. This highlights the challenge of detecting rare fraud events in highly imbalanced datasets.

## Key Insights
High model accuracy was primarily driven by the large number of genuine transactions.
Precision, Recall, and F1-Score provided a more realistic assessment of fraud detection performance.
The results demonstrate that accuracy alone is not a sufficient metric for evaluating fraud detection models.

## Conclusion
This project applied Decision Tree and Random Forest classifiers to detect fraudulent credit card transactions.
While both models achieved high accuracy, the low Recall and F1-Score indicate opportunities to improve fraud detection performance. 
Future enhancements may include class balancing techniques (e.g., SMOTE), hyperparameter tuning, and advanced ensemble methods to improve the identification of fraudulent transactions.
