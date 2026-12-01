# Bike Sharing Demand Prediction Using Python & Machine Learning

## Project Overview

This project focuses on analyzing bike-sharing usage patterns and developing a Machine Learning model to predict hourly bike rental demand.

Using the Bike Sharing Dataset, I explored how weather conditions, time-related variables, seasonal patterns, and historical rental demand influence bike-sharing usage.

The project applies Exploratory Data Analysis (EDA), feature engineering, and Multiple Linear Regression to understand demand patterns and generate hourly predictions.

## Objectives

- Explore bike-sharing demand patterns and identify key influencing factors.
- Analyze the relationship between weather conditions and rental demand.
- Identify peak rental hours and seasonal trends.
- Engineer historical demand features using lag variables.
- Build and evaluate a Multiple Linear Regression model.
- Translate analytical findings into practical business insights.

## Dataset

The project uses the **Bike Sharing Dataset** from the UCI Machine Learning Repository.

- File used: `hour.csv`
- Number of observations: 17,379 hourly records.
- Target variable: `cnt` (total number of bike rentals per hour).

### Data Preparation

- Removed unnecessary columns, including `instant`, `dteday`, `casual`, and `registered`.
- Checked for missing values; no missing values were found.
- Explored the distributions of numerical and categorical variables.
- Examined potential outliers in hourly rental demand.
- Analyzed correlations between numerical features.

## Exploratory Data Analysis (EDA)

Several visualizations were used to explore the dataset and identify patterns.

### Numerical Features vs. Demand

Analyzed the relationship between:
- Temperature (`temp`)
- Feeling temperature (`atemp`)
- Humidity (`hum`)
- Windspeed (`windspeed`)

Key findings:
- Temperature showed a positive correlation with demand (approximately 0.405).
- Humidity showed a negative correlation with demand (approximately -0.323).
- Temperature and feeling temperature were highly correlated (approximately 0.988).

### Categorical Features and Demand Patterns

Explored average rental demand across:
- Seasons
- Months
- Years
- Holidays
- Weekdays
- Working days
- Weather conditions
- Hours of the day

**Key Business Insight:**

The highest average rental demand occurred at 5 PM (17:00), followed by 6 PM (18:00). This suggests that bike-sharing companies should pay particular attention to bike availability during evening peak hours.

## Feature Engineering & Preprocessing

### Feature Selection

Removed selected features to simplify the model and reduce redundancy, including `atemp` due to its strong correlation with `temp`.

### Log Transformation

Applied a natural logarithmic transformation to the target variable (`cnt`) to reduce the impact of its skewed distribution.

### Autocorrelation Analysis

Used an autocorrelation plot to examine the relationship between current demand and previous hourly demand.

The analysis showed strong autocorrelation:

- Lag 1: 0.925
- Lag 2: 0.806
- Lag 3: 0.715
- Lag 4: 0.652

These results motivated the use of historical demand as additional predictive features.

### Lag Features

Created three lag features:

- `t_1`: Demand during the previous hour.
- `t_2`: Demand two hours earlier.
- `t_3`: Demand three hours earlier.

These features allow the model to consider recent rental activity when predicting hourly demand.

### Categorical Encoding

Converted categorical variables into numerical indicators using One-Hot Encoding with `drop_first=True`.

### Train-Test Split

Split the data chronologically:
- Training set: 70%
- Testing set: 30%

A chronological split was used instead of a random split to preserve the time order of observations.

## Machine Learning Model

**Algorithm:** Multiple Linear Regression

**Library:** Scikit-learn

The model uses weather conditions, time-related features, and historical demand to predict bike rentals for each hour.

## Model Evaluation

The model was evaluated using R² Score and Root Mean Squared Error (RMSE).

| Metric | Result |
|---|---:|
| Training R² Score | 91.95% |
| Testing R² Score | 87.62% |
| RMSE | 77.54 bikes |

**Note:** R² scores were calculated on the log-transformed target variable, while RMSE was calculated after converting predictions back to the original bike rental scale.

### Actual vs. Predicted Demand

Compared actual and predicted rental demand using scatter and time-series visualizations.

The results indicate that:
- The model captured major demand patterns and several peak periods.
- Predictions were generally closer to actual values during lower-demand periods.
- Some observations showed underprediction and larger prediction errors.
- The predicted values were smoother than actual demand, meaning some short-term fluctuations were not fully captured.

## Business Insights

The analysis provides useful insights for bike-sharing operations:

- **Peak-hour planning:** Evening demand peaks at 5 PM and 6 PM, highlighting the importance of bike availability during these hours.
- **Weather impact:** Temperature and humidity are associated with changes in rental demand.
- **Historical demand:** Previous hourly rental activity provides useful information for predicting upcoming demand.
- **Resource allocation:** Demand predictions can support better bike distribution and operational planning.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Multiple Linear Regression
- Exploratory Data Analysis (EDA)
- Feature Engineering
- One-Hot Encoding

## Project Structure

```text
Bike-Sharing-Demand-Prediction/
│
├── hour.csv
├── Bike_Sharing_Demand_Prediction.ipynb
└── README.md
```

*Update the notebook filename above if your actual file has a different name.*

## Future Improvements

- Compare Linear Regression with other regression algorithms.
- Evaluate the impact of lag features by comparing models with and without them.
- Experiment with additional lag periods and rolling averages.
- Explore more advanced time-series forecasting approaches.
- Investigate ways to improve the prediction of peak demand.

## Conclusion

This project provided practical experience in data cleaning, exploratory data analysis, feature engineering, and predictive modeling.

It also demonstrated how historical demand patterns and external factors can be used to support data-driven decisions in bike-sharing operations.
