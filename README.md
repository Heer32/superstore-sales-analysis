# Superstore Sales Analysis

Completed as part of my Data Science internship at CS Vision (June to August 2026).

A 7-week data science project on a Superstore sales dataset (5,901 orders, Jan 2019 to Dec 2020). I cleaned the data, explored it, built interactive charts, and then applied regression, clustering, classification and forecasting.

## Project at a glance
- **Data:** 5,901 orders, about 1.57M in total sales and about 175K in total profit
- **Tools:** Python, pandas, NumPy, Matplotlib, Plotly, scikit-learn, statsmodels, Jupyter Notebook
- **Best model:** a tuned Decision Tree that classifies high vs low profit orders at about 71% accuracy

## What I did, week by week
1. **Data preprocessing:** handled missing values, duplicates and outliers, fixed the date columns, and added year, month and quarter features
2. **EDA:** explored sales and profit patterns
3. **Business insights:** summarised the main findings
4. **Dashboard and reporting:** built interactive Plotly charts for key metrics
5. **ML preparation:** prepared features for modelling
6. **Predictive modeling:** Linear Regression, Random Forest and K-Means customer segmentation
7. **Advanced ML:** compared Logistic Regression (about 63%), Decision Tree (about 71%) and SVM (about 66%), tuned with GridSearchCV, and built a 6-month ARIMA sales forecast

## What I learned
- A date-parsing mistake (day-first dates read month-first) left 36,298 missing values after my first cleaning. Fixing it with an explicit date format took the count to 0, and taught me to always verify cleaning results.
- My regression models scored low, which showed that the available features don't predict sales or profit well. The classification approach worked better.

## Next steps
- Connect Weeks 2 to 7 to the cleaned dataset
- Engineer better features for the regression models

## How to run
Put the notebooks and SuperStore_Sales_Dataset.csv in the same folder, install the packages listed above, and run the notebooks in order.

## Files
- Week_1 to Week_7 notebooks
- SuperStore_Sales_Dataset.csv: original data
- clean_superstore.csv: cleaned data from Week 1
