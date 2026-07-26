# epoch-car-prediction-day05

# CarDekho Used Car Price Prediction

##  Business Objective

The objective of this project is to develop a machine learning regression model
that predicts the selling price of used cars based on various vehicle
characteristics such as brand, model, mileage, fuel type, transmission,
model year, and other available features.

Accurate price prediction can help buyers and sellers estimate a reasonable
market value for used vehicles.

---

##  Dataset Overview

The dataset used in this project is the CarDekho Used Car Dataset.

Dataset Source:
https://www.kaggle.com/datasets/manishkr1754/cardekho-used-car-data

The dataset contains information about used cars and their selling prices.

---

##  Problem Statement

This project is formulated as a supervised machine learning regression problem.

The goal is to predict the selling price of a used car using its available
features.

### Target Variable

- `price`

### Features

The dataset contains a combination of numerical and categorical features.

Examples include:

- Brand
- Model
- Model Year
- Mileage
- Fuel Type
- Transmission
- Engine
- Other vehicle-related features

---

##  Data Preprocessing

The following preprocessing steps were performed:

- Checked and handled missing values.
- Removed or handled duplicate records where applicable.
- Converted mileage and price values into numerical format.
- Applied feature engineering by creating car age.
- Used median imputation for missing numerical values.
- Used most-frequent imputation for missing categorical values.
- Applied StandardScaler to numerical features.
- Applied One-Hot Encoding to categorical features.
- Split the dataset into training and testing sets using an 80:20 ratio.

A preprocessing pipeline was used to ensure consistent transformations
and prevent data leakage.

---

##  Regression Models Implemented

The following regression models were developed:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

---

##  Model Performance Comparison

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Linear Regression | Add result | Add result | Add result | Add result |
| Decision Tree | Add result | Add result | Add result | Add result |
| Random Forest | Add result | Add result | Add result | Add result |

> The values above should be replaced with the actual results obtained
> from the notebook.

---

## Best Performing Model

Based on the evaluation metrics, the best-performing model was:

** Random Forest Regressor**

The model was selected based on its lower RMSE and MAE and higher R² score
compared with the other models.

The selected model provided the best overall prediction performance for
used car prices.

---

##  Key Observations

1. Used car prices vary significantly depending on vehicle characteristics
   such as brand, model, age, and mileage.

2. Car age and mileage are important factors that can influence the selling
   price of a used car.

3. Tree-based models can capture non-linear relationships between vehicle
   features and price.

4. Random Forest can generally provide more robust predictions by combining
   multiple decision trees.

---

## Future Improvements

The prediction performance could be improved by:

1. Performing hyperparameter tuning using GridSearchCV or RandomizedSearchCV.

2. Creating additional features such as mileage per year and other
   domain-specific features.

3. Testing advanced boosting algorithms such as XGBoost or Gradient Boosting.

4. Performing detailed outlier analysis and handling extreme observations.

5. Using cross-validation to obtain more reliable model performance estimates.

---

##  Project Files

- `car_price_prediction.ipynb` – Complete machine learning workflow.
- `README.md` – Project documentation.

---

##  Author

Devu L S
