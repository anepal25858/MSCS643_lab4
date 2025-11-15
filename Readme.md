# Lab Summary

# Purpose of the Lab Work:
The purpose of this lab was to perform regression analysis on the Diabetes dataset to predict disease progression based on various health measurements. The lab aimed to demonstrate different regression techniques—including simple linear, multiple linear, polynomial, and regularized regression models—and to compare their performance and suitability for predicting real-world medical outcomes.

# Key Insights Gained:
- Using multiple features significantly improves predictive accuracy over a single-feature model.
- Polynomial regression can capture non-linear relationships but may risk overfitting with higher-degree terms.
- Ridge and Lasso regression help control overfitting and improve model generalization.
- BMI is an important but not the sole predictor of disease progression; other health metrics also contribute significantly.
- Overall, the maximum R² achieved was around 0.50, indicating that additional external factors influence disease progression.

# Challenges Faced / Decisions Made:
- Deciding which feature(s) to use for simple linear and polynomial regression.
- Managing potential overfitting with polynomial regression by limiting the degree.
- Choosing appropriate alpha values for Ridge and Lasso to balance regularization without underfitting.
- Scaling features for regularization models to ensure consistent performance across variables with different ranges.
