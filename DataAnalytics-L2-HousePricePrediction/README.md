# Predicting House Prices with Linear Regression (Level 2 - Task 1)

**Intern Name:** Pankaj Bera  
**Track:** Data Analytics (Oasis Infobyte SIP)  

## 📌 Project Objective
Build and evaluate a Linear Regression model to predict median house prices (`medv`) using the Boston Housing dataset (506 records, 14 features) and interpret the key drivers affecting property values.

## 🛠️ Tech Stack
- **Language:** Python 3
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
- **Environment:** Google Colab

## 📊 Workflow Performed
1. **Exploratory Data Analysis (EDA):** Checked dataset shape `(506, 14)`, verified 0 missing values, and computed descriptive statistics.
2. **Feature Correlation:** Generated a correlation heatmap highlighting strong positive correlation between average rooms per dwelling (`rm`) and house price (`medv` = 0.70).
3. **Model Training:** Split data (80% train / 20% test) and trained an Ordinary Least Squares `LinearRegression` model.
4. **Evaluation & Diagnostics:** Calculated MSE, RMSE, and R² score; visualized **Actual vs. Predicted Prices** and **Residual Plot**; extracted feature coefficients.

## 📁 Repository Files
- `House_Price_Prediction.ipynb` – Complete Google Colab notebook
- `housing_correlation_heatmap.png` – Feature correlation matrix
- `house_price_evaluation.png` – Actual vs. Predicted & Residual diagnostic plots
-
