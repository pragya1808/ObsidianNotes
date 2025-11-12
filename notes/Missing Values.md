
1. [Missing Values](https://www.kaggle.com/code/alexisbcook/missing-values)
## Line 1: `fit_transform(X_train)`

- **Fits** the imputer by learning the imputation strategy from the training data (e.g., calculating means, medians, or most frequent values)
- **Then transforms** the training data by applying the learned imputation values
- This is a two-step process combined into one method call

## Line 2: `transform(X_valid)`

- **Only transforms** the validation data using the imputation strategy already learned from the training data
- Does **not** refit or recalculate the imputation values