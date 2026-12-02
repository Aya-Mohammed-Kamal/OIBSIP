# Predicting House Prices with Linear Regression — Level 2 (Task 1)

A simple end-to-end regression workflow predicting house prices (`Price`) using a 2,000-row house dataset (`10` columns: `Id`, `Area`, `Bedrooms`, `Bathrooms`, `Floors`, `YearBuilt`, `Location`, `Condition`, `Garage`, `Price`).

## Steps Completed
1. **EDA:** Checked dataset shape `(2000, 10)`, confirmed there were no missing values, reviewed summary statistics, and plotted the distribution of `Price`.
2. **Feature Selection & Encoding:** Dropped `Id` and applied One-Hot Encoding (`pd.get_dummies(..., drop_first=True)`) to categorical columns (`Location`, `Condition`, `Garage`).
3. **Correlation Analysis:** Plotted a correlation heatmap of numeric features (`Floors` showed the highest correlation with `Price` at `0.06`, while other numeric correlations were near zero).
4. **Train/Test Split (80/20):** Split the features and target (`Price`) into 80% training and 20% testing (`random_state=42`).
5. **Linear Regression & Evaluation:** Trained a `LinearRegression` model and evaluated it on the test set:
   - **MSE:** `78,321,466,146.03`
   - **RMSE:** `279,859.73`
   - **R² Score:** `-0.0067`
6. **Visualisations:** Plotted Actual vs. Predicted prices and Residuals vs. Predicted prices.
7. **Coefficients & Bonus Comparison:** Inspected feature coefficients (`Condition_Fair` and `Floors` had the largest positive coefficients, while `Condition_Good` and `Location_Urban` had strong negative coefficients) and compared `LinearRegression` against `Ridge` (`alpha=1.0`, `RMSE: 279,859.37`, `R²: -0.0067`) and `Lasso` (`alpha=100.0`, `RMSE: 279,842.50`, `R²: -0.0066`).

## Key Takeaway
Linear models (`Linear Regression`, `Ridge`, and `Lasso`) show weak fit on this dataset (`R²` around `-0.0067` to `-0.0066`), reflecting very weak linear relationships between the features and `Price` in the data. More informative features or non-linear models would be needed for stronger price predictions.

## Tech Stack
- Python, `pandas`, `numpy`, `matplotlib`, `seaborn`
- `scikit-learn` (`train_test_split`, `LinearRegression`, `Ridge`, `Lasso`, `mean_squared_error`, `r2_score`)
- Jupyter Notebook / VS Code
