# Multivariate Analysis

Multivariate Analysis is performed to study the relationship between multiple features in the dataset at the same time.

In the Credit Card Approval Prediction project, multivariate analysis helps us understand how applicant features such as annual income, employment duration, family members, age, and credit history are related to each other and how they affect credit card approval prediction.

## Correlation Analysis

Correlation analysis is used to measure the strength of relationships between numerical features. It helps identify positive and negative correlations among variables.

Python code used:

```python
import matplotlib.pyplot as plt
import seaborn as sns

corr = app.corr()
plt.figure(figsize=(8,6))
sns.heatmap(corr, annot=True)
plt.show()
```

## Heatmap Analysis

A heatmap is used to visually represent correlation values between features.

* Positive correlation indicates that two variables increase together.
* Negative correlation indicates that one variable increases while the other decreases.
* Values closer to 1 or -1 indicate strong correlation.
* Values near 0 indicate weak correlation.

## Observations

* Annual income shows a positive relationship with family members.
* Employment duration affects approval probability.
* Credit history strongly impacts approval decisions.
* Some features have weak correlation and contribute less to prediction.

## Conclusion

Multivariate analysis helps in feature selection, reducing redundancy, and improving machine learning model performance. It helps identify important features for accurate credit card approval prediction.
