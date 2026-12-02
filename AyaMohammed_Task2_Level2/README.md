# Wine Quality Prediction — Level 2 (Task 2)

A multi-model classification workflow predicting wine quality groups (`Low`, `Medium`, `High`) from physicochemical properties using `WineQT.csv` (`1,143` rows, `13` columns, `0` missing values).

## Steps Completed
1. **Load & EDA:** Inspected dataset structure, checked `quality` score counts (`3` to `8`), plotted distributions for all chemical features, and built a correlation heatmap (`alcohol` showed the strongest positive correlation with `quality` at `0.48`, and `volatile acidity` the strongest negative correlation at `-0.41`).
2. **Class Imbalance & Feature Engineering:** Noted strong class imbalance (most samples are in `5` and `6`, while `3` and `8` have very few rows), dropped `Id`, and grouped `quality` into 3 classes (`Low`: `<= 4`, `Medium`: `5–6`, `High`: `>= 7`).
3. **Stratified Train/Test Split (80/20):** Split the dataset with `stratify=y` (`random_state=42`) and applied `StandardScaler` for scale-sensitive classifiers (`SGDClassifier` and `SVC`).
4. **Model Training, Evaluation & Comparison (`229` test samples):**
   - **Random Forest:** Accuracy `0.8603` | Weighted F1 `0.8429` | Macro F1 `0.5094`
   - **SVC:** Accuracy `0.8428` | Weighted F1 `0.8030` | Macro F1 `0.4250`
   - **SGDClassifier:** Accuracy `0.8035` | Weighted F1 `0.8079` | Macro F1 `0.5406`
5. **Feature Importance & Conclusion:** Plotted Random Forest feature importances (`alcohol`, `volatile acidity`, `sulphates`, and `citric acid` led the rankings) and selected **Random Forest** as the most suitable model for capturing non-linear relationships on this tabular dataset.

## Tech Stack
- Python, `pandas`, `numpy`, `matplotlib`, `seaborn`
- `scikit-learn` (`train_test_split`, `StandardScaler`, `RandomForestClassifier`, `SGDClassifier`, `SVC`, metrics)
- Jupyter Notebook / VS Code
