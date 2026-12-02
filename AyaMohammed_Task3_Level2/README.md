# Fraud Detection — Level 2 (Task 3)

A fraud classification workflow on a 10,000-row transaction dataset (`10` columns, `0` missing values, target `is_fraud`) addressing class imbalance (`9,849` normal / `98.49%` vs. `151` fraud / `1.51%`).

## Steps Completed
1. **EDA & Class Imbalance:** Checked class proportions (`1.51%` fraud), explored `amount` and `transaction_hour` distributions across classes, and explained why plain accuracy is misleading on imbalanced fraud data.
2. **Preprocessing, Split & SMOTE:** Dropped `transaction_id`, one-hot encoded `merchant_category`, split `80/20` (`8,000` train, `2,000` test) with `stratify=y`, scaled features with `StandardScaler`, and applied `SMOTE` on the training set (`{0: 7879, 1: 121}` → `{0: 7879, 1: 7879}`).
3. **Model Training & Evaluation (`2,000` test samples, `30` fraud):**
   - **Logistic Regression:** Precision `0.2887` | Recall `0.9333` | F1-Score `0.4409` | ROC-AUC `0.9933`
   - **Random Forest:** Precision `0.7931` | Recall `0.7667` | F1-Score `0.7797` | ROC-AUC `0.9981`
4. **Feature Importance, Trade-offs & Scalability:** Plotted ROC curves and Random Forest feature importances (`device_trust_score`, `foreign_transaction`, `velocity_last_24h`, `location_mismatch` at the top), inspected Logistic Regression coefficients, discussed Recall vs. Precision, and outlined scaling to 1 million transactions per hour.

## Tech Stack
- Python, `pandas`, `numpy`, `matplotlib`, `seaborn`
- `scikit-learn`, `imbalanced-learn` (`SMOTE`)
- Jupyter Notebook / VS Code
