### Evaluating the performance of your stock price prediction model is crucial for understanding its accuracy and effectiveness. In this project, we use the following metrics to assess the model's performance:

1. Mean Squared Error (MSE)
* Definition: Mean Squared Error measures the average of the squares of the errors—that is, the average squared difference between the predicted values and the actual values.
* Interpretation: A lower MSE value indicates a better fit of the model to the data, meaning that the predictions are closer to the actual values. However, MSE is sensitive to outliers, as larger errors have a disproportionately high impact due to squaring the error terms.

2. Root Mean Squared Error (RMSE)
* Definition: Root Mean Squared Error is the square root of the Mean Squared Error. It provides a measure of the average magnitude of the errors in a set of predictions, without considering their direction.
* Interpretation: RMSE is in the same units as the target variable (e.g., stock prices), making it easier to interpret than MSE. A lower RMSE indicates better predictive accuracy. RMSE is also sensitive to outliers but provides a more interpretable metric for model performance.

