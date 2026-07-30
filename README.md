# Linear Regression: Canada Per Capita Income

A simple linear regression model that predicts Canada's per capita income based on year, built and evaluated using scikit-learn.

## Dataset

The dataset contains Canada's per capita income (in US dollars) from 1970 to 2016, 47 records in total, with two columns: year and per capita income. There are no missing values in the data.

## Method

1. Explored the data first to check for missing values and get a sense of the overall trend
2. Split the data into training (80%) and test (20%) sets using train_test_split, with random_state=42 so results are reproducible
3. Trained a Linear Regression model (scikit-learn's LinearRegression) on the training set only
4. Used the trained model to predict on the held out test set
5. Evaluated accuracy using R², Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE)
6. Plotted the fitted regression line against the actual data points to see where it fits well and where it doesn't

## Results

| Metric | Value |
|---|---|
| Slope | about $815 per year |
| Intercept | about -1,605,560 |
| R² (test set) | 0.875 |
| MAE | about $3,240.91 |
| RMSE | about $3,892.02 |

The model explains roughly 87.5% of the variation in per capita income using year alone. On average, predictions are off by about $3,241, with a few bigger misses around the mid 1990s and 2013, most likely reflecting real economic shifts that a single straight line can't fully capture.

## Files

- linear_regression_canada_income.ipynb: full notebook with code, outputs, and plot
- canada_per_cap.csv: the source dataset

## Tools used

Python, pandas, scikit-learn, matplotlib
