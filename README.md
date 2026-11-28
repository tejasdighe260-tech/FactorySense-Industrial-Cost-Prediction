# FactorySense – Industrial Production Efficiency and Operating Cost Prediction

## Project Overview

FactorySense is a Machine Learning project designed to analyze industrial production data and predict factory operating costs using regression algorithms.

The project focuses on understanding production efficiency, machine performance, downtime, energy consumption, maintenance expenses, and other factors that influence manufacturing costs.

By applying data analysis and Machine Learning techniques, this project aims to support better cost estimation and data-driven decision-making in industrial environments.

## Objectives

- Analyze industrial production and machine performance data.
- Perform Exploratory Data Analysis (EDA) to identify important patterns and relationships.
- Study the impact of production-related factors on operating costs.
- Apply different regression algorithms to predict operating costs.
- Compare model performance using evaluation metrics.
- Optimize model performance using hyperparameter tuning.
- Predict operating costs for new factory input data.

## Dataset Information

The dataset contains 2,000 records and 20 original columns related to industrial production.

Important features include:

- Machine Age
- Temperature
- Humidity
- Planned Production
- Actual Production
- Downtime Hours
- Operating Hours
- Energy Consumption
- Labor Hours
- Raw Material Cost
- Maintenance Cost
- Defective Units
- Total Units
- Defect Rate

**Target Variable:** `Operating_Cost`

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

1. Data Collection and Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Statistical Analysis
5. Data Visualization
6. Outlier Detection
7. Feature Selection
8. Categorical Feature Encoding using One-Hot Encoding
9. Train-Test Split
10. Model Training
11. Model Evaluation
12. Hyperparameter Tuning
13. Final Model Selection
14. Residual Analysis
15. New-Value Prediction

## Machine Learning Algorithms

The following regression algorithms were implemented:

1. Linear Regression
2. Lasso Regression
3. Ridge Regression
4. ElasticNet Regression

## Model Evaluation Metrics

The models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Model Performance

After comparing the tuned regression models on the test dataset, Lasso Regression was selected as the final model.

| Evaluation Metric | Lasso Regression |
|---|---:|
| R² Score | 85.84% |
| MAE | 2108.96 |
| RMSE | 2693.21 |

These results indicate that the selected model explains approximately 85.84% of the variation in operating costs on the test dataset.

## Hyperparameter Optimization

To improve model performance, two hyperparameter optimization techniques were used:

- GridSearchCV
- RandomizedSearchCV

Five-fold cross-validation was used to identify suitable model parameters.

RandomizedSearchCV identified Lasso Regression as the leading candidate based on cross-validation RMSE, and its performance was subsequently evaluated on the test dataset.

## Key Insights

- Machine downtime is associated with reduced production efficiency.
- Raw material expenses contribute significantly to operating costs.
- Production efficiency varies across industrial observations.
- Temperature shows a relationship with defective units.
- Some numerical variables contain potential outliers that require investigation.

## Project Structure

```text
FactorySense-Industrial-Cost-Prediction/
│
├── FactorySense.ipynb
├── README.md
├── requirements.txt
│
├── dataset/
│   └── factory_data.csv
│
└── models/
    └── final_lasso_model.pkl
```

*The dataset and saved model folders should be included if you choose to share those files.*

## How to Run This Project

1. Clone this repository:

```bash
git clone https://github.com/your-username/FactorySense-Industrial-Cost-Prediction.git
```

2. Navigate to the project directory:

```bash
cd FactorySense-Industrial-Cost-Prediction
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `FactorySense.ipynb` and run the cells.

## Future Improvements

- Implement additional regression algorithms.
- Perform feature importance analysis.
- Develop an interactive dashboard.
- Deploy the trained model using Flask or Streamlit.
- Integrate real-time industrial production data.
- Improve prediction performance with additional data.

## Conclusion

FactorySense demonstrates the practical application of Data Analysis, Statistical Analysis, and Machine Learning in the manufacturing industry.

By analyzing production-related factors and applying regression algorithms, the project provides a foundation for predicting industrial operating costs.

Lasso Regression achieved the best performance among the tuned models evaluated in this project, with an R² score of 85.84% on the test dataset.

This project helped develop practical skills in data preprocessing, visualization, regression modeling, model evaluation, and hyperparameter optimization.

## Author

**Your Name**

Machine Learning | Data Science | Python

---

If you find this project useful, feel free to ⭐ the repository!
