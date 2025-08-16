
# 📊 Linear Regression Examples with scikit-learn

This repository demonstrates **Linear Regression** applied to two datasets:

* 🎓 **GPA Prediction** using student demographic and activity data.
* 🏡 **Boston Housing Price Prediction** using housing attributes.

Both models are built using **Python & scikit-learn** and evaluated with **MSE, RMSE, and cross-validation**.

---

## 📌 Features

* Handle categorical features with **One-Hot Encoding (dummy variables)**.
* Train and evaluate a **Linear Regression model**.
* Compute evaluation metrics: **MSE** and **RMSE**.
* Perform **Cross-Validation** for reliable performance measurement.
* Compare predictions on **GPA dataset** and **Boston dataset**.

---

## 🛠️ Technologies Used

* Python 3
* NumPy
* Pandas
* Scikit-learn

---

## 📂 Project Structure

```
ml-linear-regression-examples/
│── data/
│   ├── GPA_data.CSV             # GPA dataset  
│   ├── Boston.CSV               # Boston Housing dataset  
| 
│── MLO-Linear_Regression_Models.ipynb   # Boston housing prediction with CV  with GPA prediction script 
│── README.md                    # Project documentation  
│── requirements.txt             # Dependencies  
```

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/vipunsanjana/predictive-modeling-gpa-housing.git
   cd predictive-modeling-gpa-housing
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the scripts:

   ```bash
   python GPA_LinearRegression.py
   python Boston_LinearRegression.py
   ```

---

## 📈 Example Outputs

### GPA Prediction

* Intercept & coefficients of model
* Training R² score
* Predictions on test data
* RMSE

### Boston Housing Prediction (with CV)

* Fold-wise RMSE values
* Average RMSE across folds

---

## ✅ Future Improvements

* Add **Ridge** and **Lasso Regression** for comparison.
* Apply **feature scaling** for better performance.
* Add **visualizations** for residuals and prediction accuracy.

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | ML & DevOps*

---
