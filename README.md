# DA5401 - Assignment 8  
## Ensemble Learning for Complex Regression (Bike Sharing Dataset)

### Student Details
**Name:** *Robin*  
**Course:** DA5401  
**Assignment:** A8 - Ensemble Learning  

---

##  Objective
The objective of this assignment is to analyze how ensemble learning methods improve predictive performance in regression settings. The target variable is `cnt` (number of bike rentals).

---

##  Dataset & Preprocessing

- Dataset: `hour.csv` (Bike Sharing Dataset)
- Dropped Columns: `instant`, `dteday`, `casual`, `registered`
- Target Variable: `cnt`
- One-Hot Encoding Applied To: `season`, `weathersit`, `mnth`, `hr`, `weekday`
- Split: Chronological 80% Train / 20% Test

---

##  Models Implemented

| Model | Description |
|------|-------------|
| Baseline (Best of Decision Tree & Linear Regression) | Starting comparison reference |
| Bagging Regressor | Reduces variance via bootstrap aggregation |
| Gradient Boosting Regressor | Sequential learning to reduce bias |
| Stacking Regressor | Combines multiple learners using meta-learning |

### Stacking Details
- **Base Learners (Level-0):**  
  - K-Nearest Neighbors Regressor  
  - Bagging Regressor  
  - Gradient Boosting Regressor  
- **Meta-Learner (Level-1):**  
  - Ridge Regression

---

##  Model Performance (RMSE)

| Model | RMSE |
|------|------|
| **Baseline Single Model** | **100.44** |
| **Bagging Regressor** | 112.00 |
| **Gradient Boosting Regressor** | 80.59 |
| **Stacking Regressor** | **71.73** |

---

## Conclusion

The **Stacking Regressor** achieved the **best performance** with the lowest RMSE.  
This is because stacking effectively **combines model diversity**, allowing the meta-learner to optimally weight each model's predictions.  
Thus, stacking balances **both bias and variance**, outperforming both the baseline and other ensembles.

---

##  Requirements

```bash
pip install pandas numpy scikit-learn matplotlib
```

---

## 📁 Files

```
A8_Ensembles.ipynb   # Main notebook
hour.csv             # Dataset
README.md            # This file
```
