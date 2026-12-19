# Rainfall Time Series Forecasting

## About the Project

This project focuses on analyzing historical rainfall data and forecasting future rainfall patterns using Time Series Analysis and Machine Learning techniques.

The project uses rainfall data collected from Changi Climate Station to predict total monthly rainfall and the highest daily rainfall expected for the next 12 months.

## Objectives

- Analyze historical rainfall data.
- Identify seasonal trends and rainfall patterns.
- Perform data preprocessing and exploratory data analysis.
- Build and compare different forecasting models.
- Predict monthly rainfall for the next 12 months.
- Forecast the highest daily rainfall expected in each month.

## Dataset

The project uses the Changi Climate Station rainfall dataset, consisting of three CSV files:

- Monthly Total Rainfall
- Monthly Highest Daily Rainfall
- Monthly Number of Rainy Days

**Dataset Period:** January 1982 – June 2020

**Dataset Source:** DataMites Capstone Project Dataset

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- XGBoost
- Jupyter Notebook

## Project Workflow

1. Data Collection and Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Time Series Analysis
5. Feature Engineering
6. Model Building and Training
7. Hyperparameter Tuning
8. Model Evaluation and Comparison
9. Future Rainfall Forecasting
10. Business Insights

## Machine Learning Models

The following models are implemented and compared:

- SARIMA
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

Model performance is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Key Features

- Historical rainfall trend analysis.
- Seasonal pattern identification.
- Comparison of statistical and machine learning models.
- 12-month total rainfall forecasting using SARIMA.
- 12-month highest daily rainfall forecasting using Random Forest.
- Forecast visualization and business insights.

## Project Structure

```text
Rainfall-Time-Series-Forecasting/
│
├── PRAICP_1004_Rainfall_TS_Forecasting.ipynb
├── README.md
├── requirements.txt
└── Data/
    ├── rainfall-monthly-total.csv
    ├── rainfall-monthly-highest-daily-total.csv
    └── rainfall-monthly-number-of-rain-days.csv
```

## How to Run

1. Clone this repository.

```bash
git clone https://github.com/ReddyLeelaGude/PRAICP-1004-Rainfall-Time-Series-Forecasting.git
```

2. Navigate to the project folder.

```bash
cd PRAICP-1004-Rainfall-Time-Series-Forecasting
```

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook.

```bash
jupyter notebook
```

5. Run the notebook cells to explore the analysis and forecasting results.

**Note:** Download and extract the dataset into the required project directory before running the notebook.

## Conclusion

This project demonstrates how Time Series Analysis and Machine Learning can be applied to historical rainfall data to forecast future rainfall patterns. The predictions and insights can support seasonal planning, water resource management and flood preparedness.

## Author

**Gude Reddy Leela**

[GitHub Profile](https://github.com/ReddyLeelaGude)
