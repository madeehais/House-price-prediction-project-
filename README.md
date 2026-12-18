## House-price-prediction-project
## What I did
- Explored the data (missing values, outliers, correlations)
- Built a preprocessing pipeline (median imputation, scaling, one-hot encoding)
- Set a baseline with Linear Regression
- Compared 5 models using 5-fold cross-validation
- Tuned the best model (HistGradientBoosting) with GridSearchCV
- Evaluated once on a held-out test set using RMSE, MAE and R²
- Wrote a function that predicts the price for a new house
## tech
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn
## key takeaways
- Median income was the strongest predictor of price.
