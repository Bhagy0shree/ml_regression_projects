# House Price Prediction Using Machine Learning

This project focuses on predicting house prices using Machine Learning regression techniques.
The project uses the California Housing Prices dataset to understand the relationship between different housing-related features and median house values.
The main objective is to build a Machine Learning regression model that can predict house prices based on factors such as location, median income, housing age, number of rooms, population and ocean proximity.

## Problem Statement

Predicting house prices is an important problem in the real estate industry.
House prices depend on several factors, including location, income, housing characteristics and proximity to the ocean.
This project aims to analyze the California housing dataset and develop a regression model to predict median house values using the available features.

## Dataset Information

**Dataset Name:** California Housing Prices

**Dataset Source:** [Kaggle – California Housing Prices](https://www.kaggle.com/datasets/camnugent/california-housing-prices)

**Dataset File:** `housing.csv`

**Total Records:** 20,640

**Total Columns:** 10

**Target Variable:** `median_house_value`

### Dataset Features

| Feature                 | Description |
| `longitude`             | Geographic longitude of the housing district |
| `latitude`              | Geographic latitude of the housing district |
| `housing_median_age`    | Median age of houses in the district |
| `total_rooms`           | Total number of rooms in the district |
| `total_bedrooms`        | Total number of bedrooms in the district |
| `population`            | Total population of the district |
| `households`            | Total number of households in the district |
| `median_income`         | Median income of households in the district |
| `ocean_proximity`       | Category describing the district's proximity to the ocean |
| `median_house_value`    | Median house value (Target Variable) |

## Technologies and Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

##  Project Workflow

### 1. Dataset Loading and Understanding

- Load the California housing dataset.
- Explore the dataset structure.
- Understand the features and target variable.
- Check dataset dimensions and data types.

### 2. Exploratory Data Analysis (EDA)

EDA is performed to understand the dataset, identify patterns and analyze relationships between features.

- Dataset contains numerical features and one categorical feature (`ocean_proximity`).
- Only `total_bedrooms` contains missing values.
- Target variable (`median_house_value`) is right-skewed and capped.
- Several features show strong skewness and outliers.
- `median_income` is the strongest predictor of median house value.
- High multicollinearity exists among room and population-related features.

### 3. Data Preprocessing

- **Missing Value Imputation:** Use median imputation to handle missing values in `total_bedrooms`.
- **Categorical Encoding:** Apply One-Hot Encoding to convert `ocean_proximity` into numerical features.
- **Feature Scaling:** Apply feature scaling for regression models that require scaled input features.
- **ML Pipelines:** Use Scikit-learn Pipelines to organize preprocessing and model training while preventing data leakage.

### 4. Model Building

- Select independent and dependent variables.
- Split the dataset into training and testing sets.
- Build a baseline regression model.
- Train suitable regression models.
- Perform cross-validation for model selection.
- Apply hyperparameter tuning to improve model performance.

### 5. Model Evaluation

Evaluate model performance using the following regression metrics:

- **RMSE (Root Mean Squared Error):** Primary evaluation metric to measure prediction errors.
- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **R² Score:** Measures how much variation in the target variable is explained by the model.

The final model will be evaluated on the test dataset after model selection and hyperparameter tuning.

### 6. Prediction

Use the trained model to predict median house values for unseen data.

## Machine Learning

This project focuses on regression techniques to predict continuous numerical values.

Different regression models will be explored and compared to identify a suitable model for house price prediction.


## Through this project, I aim to understand:

- Working with real-world housing datasets.
- Exploratory Data Analysis.
- Data preprocessing techniques.
- Handling numerical and categorical features.
- Regression model implementation.
- Training and testing Machine Learning models.
- Model evaluation and performance analysis.
- Cross-validation and hyperparameter tuning.
- Preventing data leakage.
- Using Git and GitHub for version control.

##  Learning Reference

This project is developed as a hands-on learning exercise with reference to the following tutorial:

[House Price Prediction Using Machine Learning – Siddhardhan](https://www.youtube.com/watch?v=I0-xdYWLLKQ)

GitHub: [Bhagy0shree](https://github.com/Bhagy0shree)

---

⭐ This project is part of my Machine Learning and Data Science learning journey.
