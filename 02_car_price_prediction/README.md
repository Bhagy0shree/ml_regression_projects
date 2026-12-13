# Car Price Prediction Using Machine Learning

## Problem Statement

Predicting the correct selling price of a used car can be difficult because its price depends on several factors.

This project uses historical vehicle data to build a regression model that estimates the selling price based on the car's characteristics.

## Dataset Information

**Dataset:** Vehicle Dataset from CarDekho

**Dataset Source:** [Kaggle – Vehicle Dataset](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

The dataset contains approximately 301 records and 9 columns.

### Dataset Features

| Feature         Description :

| Car_Name        Name of the car 
| Year            Manufacturing year 
| Selling_Price   Actual selling price (Target Variable) 
| Present_Price   Current showroom price 
| Driven_kms      Kilometers driven
| Fuel_Type       Petrol, Diesel or CNG 
| Selling_type    Dealer or Individual 
| Transmission    Manual or Automatic 
| Owner           Number of previous owners 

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

1. **Import Libraries** – Import the required Python libraries.
2. **Load Dataset** – Load the vehicle dataset into a Pandas DataFrame.
3. **Data Understanding** – Explore dataset dimensions, columns, data types and statistical information.
4. **Data Cleaning** – Check for missing values and inspect the dataset.
5. **Exploratory Data Analysis (EDA)** – Analyze categorical features and understand data distributions.
6. **Categorical Encoding** – Convert categorical values into numerical representations.
7. **Feature Selection** – Separate independent variables (X) and the target variable (y).
8. **Train-Test Split** – Divide the dataset into training and testing sets.
9. **Model Training** – Train Linear Regression and Lasso Regression models.
10. **Model Evaluation** – Evaluate model performance using R² score.
11. **Visualization** – Compare actual selling prices with predicted prices.

##  Machine Learning Algorithms

### 1. Linear Regression

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

In this project, it is used to estimate used car selling prices based on the selected car features.

### 2. Lasso Regression

Lasso Regression is a regularized version of Linear Regression.

It uses L1 regularization to penalize large coefficients and can reduce less important feature coefficients to zero.

Both algorithms are trained and their performances are compared.

##  Model Evaluation

The models are evaluated using the R² score.

**R² Score:** Measures how well the model explains the variation in the target variable.

The evaluation is performed on both training and testing data to understand model performance.

Additional metrics such as MAE and RMSE can also be explored.

##  Visualization

The project includes scatter plots to compare:

- Actual selling prices
- Predicted selling prices

These visualizations help understand how closely the model predictions match the actual values.

##  How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project directory.

3. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the Jupyter Notebook or upload it to Google Colab.

5. Download the dataset from Kaggle and upload it to your working environment.

6. Execute the notebook cells sequentially.

##  Learning Outcomes

Through this project, I aim to understand:

- Practical implementation of Regression algorithms.
- Working with real-world datasets.
- Data preprocessing and categorical encoding.
- Exploratory Data Analysis.
- Training and testing Machine Learning models.
- Comparing Linear Regression and Lasso Regression.
- Evaluating regression models using R² score.
- Managing project code using Git and GitHub.

## 🎓 Learning Reference

This project is developed as a hands-on learning exercise with reference to the following tutorial:

[Car Price Prediction using Machine Learning with Python – Siddhardhan](https://www.youtube.com/watch?v=L3OtLaCbJC8)
