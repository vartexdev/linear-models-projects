# Linear Regression Models – Insurance Dataset

## Dataset
- Source: [Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)  
- Rows: 1338  
- Target: **charges** (medical insurance cost)  
- Features: age, sex, bmi, children, smoker, region  

---

## Models Compared
- **OLS (Linear Regression)**
- **Ridge Regression (with alpha tuning)**
- **Lasso Regression (with alpha tuning)**
- **Elastic Net (with alpha & l1_ratio tuning)**
- **PCR (Principal Component Regression)**
- **PLS (Partial Least Squares Regression)**

---

## Results

| Model       | RMSE   | R²     | Notes |
|-------------|--------|--------|-------|
| **Lasso**   | 5278   | 0.796  | Best performing |
| **OLS**     | 5391   | 0.788  | Baseline |
| **Ridge**   | 5391   | 0.788  | Same as OLS |
| **PCR**     | 5391   | 0.788  | No gain vs OLS |
| **PLS**     | 5391   | 0.788  | No gain vs OLS |
| **ElasticNet** | 10948 | 0.125 | Poor result (parameter tuning issue) |

---

## Insights
- **Lasso Regression** provided the best generalization with slightly lower RMSE and higher R².  
- **OLS, Ridge, PCR, PLS** performed almost identically → no significant improvement from regularization or dimensionality reduction.  
- **ElasticNet** performed poorly due to parameter tuning; with a better search space it may improve.  
- Overall, the dataset has a strong linear structure, and **Lasso is the most suitable model** here.  

---

## Next Steps
- Try more advanced models (Random Forest, Gradient Boosting, XGBoost).  
- Add feature engineering (e.g., polynomial BMI, interaction terms like `smoker * bmi`).  
- Explore non-linear relationships for further improvement.  
