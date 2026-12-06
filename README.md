# Sales-Prediction-using-Simple-Linear-Regression

## 1. Introduction

House Price Prediction is an important application of Machine Learning in the real estate industry. Predicting house prices helps buyers, sellers and real estate businesses make better decisions.

In this project, a **Linear Regression** algorithm is used to predict house prices based on various features such as area, number of bedrooms, bathrooms and other property details.

Python libraries are used for data loading, preprocessing, model training, prediction and evaluation.

## 2. Objectives

- To load and explore a house price dataset using Python.
- To identify suitable input features.
- To select house price as the target variable.
- To divide the dataset into training and testing sets.
- To train a Linear Regression model.
- To predict house prices using the trained model.
- To evaluate model performance using Mean Absolute Error (MAE) and R² Score.

## 3. Dataset Description

**Dataset Name:** House Prices Dataset

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets

The dataset contains information about residential properties, including their area, number of bedrooms, bathrooms, location and selling prices.

### Important Attributes
-------------------------------------------------------
| Attribute         | Description                     |
|-------------------|---------------------------------|
| Area              | Total area of the house         |
| Bedrooms          | Number of bedrooms              |
| Bathrooms         | Number of bathrooms             |
| Stories           | Number of floors                |
| Parking           | Number of parking spaces        |
| Furnishing Status | Furnishing condition            |
| Price             | Selling price (Target Variable) |

## 4. Software Requirements

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

### Install Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib
```

## 5. Algorithm Used – Linear Regression

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

It establishes a mathematical relationship between input features and a target variable.

### General Equation

Y = b₀ + b₁X₁ + b₂X₂ + ... + bnXn

**Where:**

- Y = Predicted House Price
- X = Input features
- b₀ = Intercept
- b₁, b₂ = Model coefficients

In this project, Linear Regression learns the relationship between house features and their selling prices.

## 6. Methodology

The project follows these steps:

1. **Dataset Loading:** Load the house price CSV file using Pandas.
2. **Data Exploration:** Examine the dataset, column names, data types and missing values.
3. **Data Preprocessing:** Handle missing values and convert categorical features into numerical values.
4. **Feature Selection:** Select suitable features such as area, bedrooms, bathrooms and parking.
5. **Target Selection:** Select Price as the target variable.
6. **Data Splitting:** Divide the dataset into 80% training data and 20% testing data.
7. **Model Training:** Train the Linear Regression algorithm using the training dataset.
8. **Prediction:** Predict house prices using the testing dataset.
9. **Evaluation:** Evaluate the model using MAE and R² Score.
10. **Visualization:** Compare actual and predicted house prices using a scatter plot.

## 7. Implementation

The project is implemented using Python in Jupyter Notebook.

## 8. Model Evaluation

The model performance is evaluated using the following metrics:

### Mean Absolute Error (MAE)

Mean Absolute Error measures the average absolute difference between actual and predicted house prices.

- A lower MAE indicates better prediction accuracy.
- It helps understand the average prediction error.

### R² Score

R² Score measures how well the model explains the variation in house prices.

- A score closer to 1 generally indicates a better fit.
- A score of 0 indicates that the model does not improve on predicting the mean.
- A negative score indicates poor predictive performance compared with the mean baseline.

## 9. Expected Outcome

The project is expected to produce predicted house prices for the testing dataset.

The actual house prices are compared with the predicted values to understand the performance of the Linear Regression model.

The evaluation metrics, Mean Absolute Error (MAE) and R² Score, help measure the prediction performance.

The scatter plot provides a visual comparison between actual and predicted house prices.

## 10. Conclusion

This project demonstrates how Machine Learning can be applied to house price prediction using Python.

By using historical property data, a Linear Regression model is developed to estimate house prices based on selected features.

The evaluation metrics help assess the predictive performance of the model and provide an introduction to regression-based Machine Learning applications.

## 11. Future Enhancements

- Include additional relevant features to improve prediction performance.
- Experiment with other Machine Learning algorithms.
- Perform more detailed data preprocessing and feature engineering.
- Develop an interactive house price prediction application.
- Use larger datasets to study real estate price trends.

## 12. Technologies Used
--------------------------------------------------------
| Technology        | Purpose                          |
|-------------------|----------------------------------|
| Python            | Programming Language             |
| Jupyter Notebook  | Development Environment          |
| Pandas            | Data Loading and Manipulation    |
| NumPy             | Numerical Operations             |
| Scikit-learn      | Machine Learning Model           |
| Matplotlib        | Data Visualization               |
| Linear Regression | House Price Prediction Algorithm |
