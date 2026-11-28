# Predicting Height from Weight with Simple Linear Regression

How well can one measurement predict another? I used weight as the only input to a linear regression model and evaluated its height predictions on five held-out observations. On this split, the predictions differed from the recorded heights by **9.82 height units on average**.

[Explore the Jupyter notebook](Simple%20Linear%20Regression%281%29.ipynb)

## Approach

I plotted the 23 weight–height pairs to inspect their relationship, then split the data into 18 training observations and 5 test observations using `random_state=42`. I fitted scikit-learn’s `StandardScaler` on the training weights and reused it for both test data and new predictions.

The fitted equation is `predicted height = 157.50 + 17.03 × standardized weight`. A weight one training-set standard deviation above the mean therefore gives a predicted height 17.03 units above 157.50. For example, the notebook scales an input of **80 kg** and predicts a height of **163.01**.

## Test results

| Metric | Value |
| --- | ---: |
| Mean absolute error (MAE) | 9.82 |
| Root mean squared error (RMSE) | 10.48 |
| Mean squared error (MSE) | 109.78 |
| R² | 0.777 |
| Adjusted R² | 0.703 |

The model underestimated height for four of the five test observations. Its largest miss was a prediction of 161.08 for a recorded height of 177. The notebook plots the residuals so readers can inspect those errors alongside the fitted line. With only five test cases, a different split could change the scores substantially.

## Run the notebook

1. Place `height-weight.csv` beside the notebook. The code expects numeric columns named `Weight` and `Height`.
2. Install the dependencies and launch Jupyter from that folder.

   ```bash
   python -m pip install notebook pandas numpy matplotlib scikit-learn "seaborn<0.14"
   python -m notebook
   ```

3. Open `Simple Linear Regression(1).ipynb`. In the cell that prints the split sizes, use `X_train.shape, X_test.shape` (the attached version spells the first variable `X_trian`). Run the cells from top to bottom.
