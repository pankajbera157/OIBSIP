# Data Cleaning (Level 1 - Task 3)

**Intern Name:** Pankaj Bera  
**Track:** Data Analytics (Oasis Infobyte SIP)  

## 📌 Objective
Transform a messy dataset (Titanic dataset) into a clean, analysis-ready dataset by handling missing values, duplicates, formatting inconsistencies, outliers, and data types.

## 🛠️ Tech Stack
- **Language:** Python 3
- **Libraries:** Pandas, NumPy
- **Environment:** Google Colab

## 📊 Summary (Before vs. After)
| Metric | Before Cleaning | After Cleaning |
| :--- | :---: | :---: |
| Total Rows | 891 | 891 |
| Total Columns | 12 | 11 |
| Total Missing Values | 866 | 0 |
| Duplicate Rows | 0 | 0 |
| PassengerId dtype | int64 | object |
| Pclass dtype | int64 | category |

## ✅ Cleaning Steps Performed
1. Imputed missing `Age` values with the median and `Embarked` with the mode; dropped `Cabin` due to excessive missing values.
2. Verified and removed duplicate rows.
3. Standardized text formatting for `Sex` and `Embarked`.
4. Detected and capped 116 `Fare` outliers using the IQR method.
5. Corrected data types and exported the cleaned dataset as `titanic_cleaned.csv`.
6.
