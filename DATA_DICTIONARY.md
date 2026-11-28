# FactorySense – Data Dictionary

## 1. Dataset Overview

The FactorySense dataset contains industrial production information used to analyze manufacturing operations and predict operating costs.

- **Dataset Name:** FactorySense Industrial Dataset
- **Number of Records:** 2,000
- **Target Variable:** `Operating_Cost`
- **Problem Type:** Supervised Machine Learning – Regression

## 2. Numerical Features

| Column Name | Description |
|---|---|
| Machine_Age_Years | Age of the machine in years |
| Temperature_C | Operating temperature in Celsius |
| Humidity_Percent | Humidity level in percentage |
| Planned_Production | Planned production quantity |
| Actual_Production | Actual production quantity |
| Downtime_Hours | Total machine downtime in hours |
| Operating_Hours | Total machine operating hours |
| Energy_Consumption_kWh | Energy consumed in kilowatt-hours |
| Labor_Hours | Total labor hours |
| Raw_Material_Cost | Cost of raw materials |
| Maintenance_Cost | Machine maintenance expenses |
| Defective_Units | Number of defective units |
| Total_Units | Total number of units |
| Defect_Rate | Rate of defective production |

## 3. Categorical Features

| Column Name | Description |
|---|---|
| Machine_ID | Unique identifier of the machine |
| Machine_Type | Category or type of machine |
| Product_Type | Type of product being manufactured |
| Shift | Production shift, such as Morning or Night |

## 4. Additional Columns

| Column Name | Description |
|---|---|
| Date | Date associated with the production record |
| Production_Efficiency | Production efficiency measure |
| Operating_Cost | Total operating cost; target variable |

## 5. Target Variable

**Operating_Cost**

The project predicts the operating cost of industrial production using machine-related, production-related, resource-consumption, and quality-related features.

## 6. Data Preprocessing

The following preprocessing steps are used in the project:

- Checking missing values and duplicate records.
- Exploring numerical features using descriptive statistics.
- Identifying potential outliers.
- Selecting relevant input features.
- Applying One-Hot Encoding to categorical variables using `pd.get_dummies()`.
- Splitting the dataset into training and testing sets.

`Date` and `Production_Efficiency` are excluded from the model input features in the notebook.

## 7. Machine Learning Target

| Type | Column |
|---|---|
| Input Features (X) | Selected production and machine-related features |
| Target (y) | Operating_Cost |

## 8. Purpose of the Dataset

This dataset is used to:

- Analyze industrial production performance.
- Understand machine operating conditions.
- Study production efficiency and quality.
- Explore factors related to manufacturing expenses.
- Build regression models to predict operating costs.

---

**Project:** FactorySense – Industrial Production Efficiency and Operating Cost Prediction

**Technology:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
