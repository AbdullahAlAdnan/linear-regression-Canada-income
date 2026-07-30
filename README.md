Linear Regression: Canada Per Capita Income

A simple linear regression model that predicts Canada's per capita income based on year, built and evaluated using scikit-learn.

Dataset

The dataset contains Canada's per capita income (in US$) from 1970 to 2016, 47 records with two columns: year and per capita income (US$). No missing values were found in the data.

Method
Explored the data to confirm no missing values and check the overall trend
Split the data into training (80%) and test (20%) sets using train_test_split with random_state=42 for reproducibility
Trained a Linear Regression model (scikit-learn's LinearRegression) on the training set
Predicted on the held-out test set
Evaluated accuracy using R², Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE)
Visualized the fitted regression line against the actual data points
Results
Metric	Value
Slope	≈ $815.14 / year
Intercept	≈ -1,605,560
R² (test set)	0.875
MAE	≈ $3,240.91
RMSE	≈ $3,892.02

The model explains about 87.5% of the variation in per capita income based on year alone. Prediction errors are typically around $3,241, with a few larger misses (notably in the mid-1990s and around 2013) reflecting real economic fluctuations that a single straight line can't fully capture.

Files
linear_regression_canada_income.ipynb - full notebook with code, outputs, and plot
canada_per_cap.csv - source dataset
Tools used

Python, pandas, scikit-learn, matplotlib
