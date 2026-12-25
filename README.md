# CodeAlpha Data Science Internship

This repository contains the completed Data Science internship tasks for **CodeAlpha**, covering exploratory data analysis (EDA), data visualization, and machine learning modeling in Python.

## Repository Structure

```text
.
├── 1.csv
├── 3.csv
├── 4.csv
├── CodeAlpha Iris Flower Classification/
│   ├── Clean Data/
│   │   └── Iris.csv
│   ├── Task 1 (Iris Flower classification).ipynb
│   └── requirments.txt
├── CodeAlpha Car Price Prediction with Machine Learning/
│   ├── Clean Data/
│   │   └── car data.csv
│   ├── Pictures/
│   ├── Task 3 car price prediction with Machine learning.ipynb
│   └── requirments.txt
└── CodeAlpha Sales Prediction using python/
    ├── Clean Data/
    │   └── Advertising.csv
    ├── Pictures/
    ├── Task 4 Sales prediction, using python.ipynb
    └── requirments.txt
```

---

## Tasks Overview

### Task 1: Iris Flower Classification
- **Folder:** `CodeAlpha Iris Flower Classification`
- **Dataset:** `Iris.csv`
- **Summary:** Classifies Iris flower species (*setosa*, *versicolor*, *virginica*) using flower measurements.
- **Models Used:** Logistic Regression, K-Nearest Neighbors (KNN), and Gaussian Naive Bayes (`scikit-learn`).
- **Libraries:** `pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`.

### Task 2: Unemployment Analysis with Python
- **Folder:** `CodeAlpha Unemployment Analysis with python`
- **Dataset:** `unemployment_in_india.csv`
- **Summary:** Performs data cleaning, missing-value handling, and exploratory data analysis on unemployment rates in India, including regional distributions, urban vs. rural comparisons, labor participation vs. unemployment rate, and trends over time.
- **Visualizations:** Saved in `Pictures/` (histograms, boxplots, correlation heatmap, time-series trends, state/region breakdowns).
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`.

### Task 3: Car Price Prediction with Machine Learning
- **Folder:** `CodeAlpha Car Price Prediction with Machine Learning`
- **Dataset:** `car data.csv`
- **Summary:** Predicts car selling prices using a preprocessing pipeline (`SimpleImputer`, `OneHotEncoder`, `ColumnTransformer`) and `LinearRegression`, evaluated with RMSE and $R^2$ score.
- **Visualizations:** Saved in `Pictures/` (actual vs. predicted prices, car age vs. selling price, correlation heatmap, fuel type & transmission breakdowns).
- **Libraries:** `pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`.

### Task 4: Sales Prediction using Python
- **Folder:** `CodeAlpha Sales Prediction using python`
- **Dataset:** `Advertising.csv`
- **Summary:** Forecasts sales based on TV, radio, and newspaper advertising spend. Compares `LinearRegression`, `RandomForestRegressor`, and `GradientBoostingRegressor` using $R^2$ and RMSE, along with feature importance and budget analysis.
- **Visualizations:** Saved in `Pictures/` (`eda_sales.png`, `budget_analysis.png`, `actual_vs_predicted.png`, `feature_importance.png`).
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`.

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/kaustubhtripathi-1012/CodeAlpha_Data_Science.git
   cd CodeAlpha_Data_Science
   ```

2. Install dependencies for any task (for example, Task 1):
   ```bash
   pip install -r "CodeAlpha Iris Flower Classification/requirments.txt"
   ```

3. Open the `.ipynb` notebooks in Jupyter Notebook, JupyterLab, or VS Code to view and run the code.
