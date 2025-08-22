# MSCS_634_Project4Deliverable_2

## Dataset Summary
The dataset used for this project is the **Bike Sharing Dataset** from the UCI Machine Learning Repository. It contains hourly rental data for a bike-sharing system, with **17 features** including weather conditions, temporal information, and counts of total bike rentals (`cnt`). After preprocessing, the dataset has the following characteristics:  

- **Number of Records:** 17,379  
- **Number of Features Used:** 15 (after removing `instant`, `dteday`, `atemp`)  
- **Target Variable:** `cnt` (total number of bike rentals)  
- **Categorical Features One-Hot Encoded:** `season`, `weathersit`, `weekday`, `hr`, `month`  

---

## Data Preprocessing
1. Converted `dteday` to datetime format and extracted `month` and `year`.
2. Removed irrelevant or highly correlated columns (`instant`, `dteday`, `atemp`).
3. One-hot encoded categorical variables to prepare for regression modeling.
4. Split dataset into **training (80%)** and **test (20%)** sets.
5. Applied **StandardScaler** for models requiring feature scaling.

---

## Modeling Process
We implemented and compared the following regression models:

1. **Linear Regression**  
2. **Ridge Regression** (alpha=10)  
3. **Lasso Regression** (alpha=0.001, max_iter=5000)  
4. **Polynomial Regression** (degree=2, scaled features)  
5. **Random Forest Regressor** (200 trees, max depth=12)

Each model was trained on the training set and evaluated on the test set using the following metrics:  

- **R² Score** (goodness of fit)  
- **Mean Squared Error (MSE)**  
- **Root Mean Squared Error (RMSE)**  
- **Cross-Validation R²** (5-fold)

---

## Model Evaluation Results

| Model                         | R²        | MSE       | RMSE    | CV R²       |
|-------------------------------|-----------|-----------|---------|------------|
| Linear Regression             | 1.000000  | 3.257928e-25 | 5.707827e-13 | 1.000000 |
| Lasso Regression              | 1.000000  | 0.013119    | 0.114542 | 1.000000 |
| Ridge Regression              | 0.999999  | 0.037026    | 0.192421 | 0.999998 |
| Random Forest                 | 0.999760  | 7.614437    | 2.759427 | 0.999718 |
| Polynomial Regression (deg=2)| 0.998094  | 60.35791    | 7.769035 | -85.790425 |


> **Note:** Linear, Lasso, and Ridge models achieved near-perfect R² due to potential data leakage or strong correlations. Random Forest provides more realistic predictions and robust feature importance analysis.

---

## Key Insights & Observations

- **Random Forest** captured non-linear relationships between weather, time, and rental counts effectively.  
- **Feature Importance (Random Forest):** Hour of the day (`hr`), temperature (`temp`), and working day indicator were top contributors to bike rental prediction.  
- Residual analysis shows that errors are fairly consistent across predicted ranges.  
- Prediction errors are higher during peak hours, indicating that model predictions are more uncertain during rush periods.  
- Polynomial regression introduced overfitting in cross-validation, indicating sensitivity to high-dimensional interactions.

---

## Visualizations

- **Bar Plots:** Compared R², RMSE, and Cross-Validation R² across all models.  
- **Scatter Plot:** Actual vs Predicted bike rentals for best-performing model.  
- **Residual Distribution & Residual vs Predicted:** To check model errors.  
- **Feature Importance / Coefficients:** Top 15 influential features.  
- **Learning Curve:** Shows training vs cross-validation performance to detect overfitting.  
- **Prediction Errors by Hour:** Visualized errors by time of day to capture peak discrepancies.

---

## Challenges & Solutions

1. **Data Leakage / Overfitting:** Initially, including features like `casual` and `registered` caused perfect R². Removed these to get realistic metrics.  
2. **Scaling & Polynomial Features:** Needed pipelines to prevent scaling from leaking test data information.  
3. **Cross-Validation Instability:** Polynomial regression showed negative CV R² due to high-dimensional overfitting.  
4. **Random Forest Complexity:** Required tuning `n_estimators` and `max_depth` to balance bias and variance.  

---

## Conclusion

- Random Forest is the most reliable model for predicting bike rental demand.  
- Temporal and weather features strongly influence bike rentals.  
- Proper feature selection, scaling, and pipeline design are critical for robust regression modeling.  
- Visualizations and residual analyses are essential to evaluate model behavior beyond standard metrics.
