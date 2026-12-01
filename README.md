# California Housing Price Prediction

## Project Overview

This project explores the relationship between median household income and median house values in California using simple linear regression and statistical analysis.

Using Python and scikit-learn, the project builds a predictive model, visualizes the relationship between variables, and calculates Pearson's correlation coefficient to evaluate the strength and direction of the linear relationship.

## Objectives

- Load and prepare the California Housing dataset.
- Identify independent and dependent variables.
- Train a simple linear regression model.
- Generate housing price predictions.
- Visualize actual house values alongside the regression line.
- Extract and interpret the model's slope and intercept.
- Calculate Pearson's correlation coefficient.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Joblib

## Dataset

The project utilizes the California Housing dataset, which contains 20,640 observations derived from the 1990 California census.

| Variable | Description |
|---|---|
| MedInc | Median household income, measured in units of $10,000 |
| MedianHouseValue | Median house value, measured in units of $100,000 |

The dataset is loaded locally from `cal_housing.tgz`, allowing the notebook to execute without requiring an internet connection to download the dataset.

## Methodology

1. **Data Preparation:** Load the dataset and select the predictor and target variables.
2. **Model Training:** Fit a simple linear regression model using scikit-learn.
3. **Prediction:** Generate predicted median house values.
4. **Visualization:** Create a scatterplot displaying actual house values and the fitted regression line.
5. **Model Interpretation:** Extract the slope and intercept.
6. **Statistical Analysis:** Calculate Pearson's correlation coefficient.

## Results

| Metric | Result |
|---|---:|
| Total observations | 20,640 |
| Total predictions | 20,640 |
| Intercept | 0.450856 |
| Slope | 0.417938 |
| Pearson's correlation coefficient | 0.69 |

### Regression Equation

`y = 0.417938x + 0.450856`

The model predicts an increase of approximately $41,794 in median house value for every $10,000 increase in median household income.

### Key Findings

- Median household income and median house value exhibit a positive linear relationship.
- A Pearson correlation coefficient of 0.69 indicates a moderately strong positive linear association.
- Median income is a useful predictor of housing values, although additional variables