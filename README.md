# Sales-Prediction-using-Simple-Linear-Regression

## 1. Project Overview

Sales prediction is a Machine Learning technique used to estimate future sales by analyzing past sales data. It helps businesses understand sales performance, identify patterns and make informed decisions.

This project implements **Simple Linear Regression** to predict sales using a retail Superstore dataset. The model analyzes the relationship between selected numerical input data and sales values to generate predictions.

Python libraries are used to perform data analysis, model development, prediction and performance evaluation.

## 2. Project Objectives

- To understand and analyze historical retail sales data.
- To perform data preprocessing using Pandas.
- To identify the independent and dependent variables.
- To split the dataset into training and testing sets.
- To develop a Simple Linear Regression model.
- To estimate sales values using the trained model.
- To measure prediction performance using evaluation metrics.
- To visualize the relationship between actual and predicted sales.

## 3. Dataset Information

**Dataset:** Superstore Dataset Final

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The Superstore dataset contains information about retail orders, customers, products, sales, discounts and profits.

### Dataset Attributes

| Attribute | Description |
|-----------|-------------|
| Row ID | Unique identification number |
| Order Date | Date of purchase |
| Region | Geographical sales region |
| Category | Type of product |
| Quantity | Number of items purchased |
| Discount | Discount applied to products |
| Profit | Profit generated from sales |
| Sales | Total sales amount |

## 4. Technologies and Libraries

The following tools and libraries are used in this project:

- **Python:** Main programming language.
- **Jupyter Notebook:** Environment for developing and executing code.
- **Pandas:** Used for reading and processing dataset information.
- **NumPy:** Used for numerical calculations.
- **Scikit-learn:** Used for building and evaluating the regression model.
- **Matplotlib:** Used for graphical representation of results.

### Library Installation

```bash
pip install pandas numpy scikit-learn matplotlib
```

## 5. Machine Learning Algorithm

### Simple Linear Regression

Simple Linear Regression is a supervised learning algorithm that establishes a linear relationship between one independent variable and one dependent variable.

It is used to predict continuous numerical values.

### Mathematical Representation

Y = b₀ + b₁X

Where:

- Y = Predicted output (Sales)
- X = Independent variable
- b₀ = Intercept
- b₁ = Regression coefficient

The model identifies the relationship between the input variable and sales to estimate future sales values.

## 6. Project Workflow

The project is carried out through the following stages:

1. **Import Libraries:** Import the required Python libraries.
2. **Load Dataset:** Read the Superstore CSV file using Pandas.
3. **Explore Data:** Understand the dataset structure and its attributes.
4. **Data Preparation:** Check and handle missing values and select relevant features.
5. **Feature Selection:** Choose the independent variable for prediction.
6. **Target Selection:** Consider Sales as the dependent variable.
7. **Data Splitting:** Separate the data into training and testing portions.
8. **Model Building:** Create and train the Simple Linear Regression model.
9. **Sales Prediction:** Generate predictions using test data.
10. **Performance Analysis:** Evaluate the model using MAE and R² Score.
11. **Visualization:** Display actual and predicted values using Matplotlib.

## 7. Model Development

The complete implementation is available in the Jupyter Notebook file named `SLR.ipynb`.

The notebook contains the Python code for:

- Dataset importing and exploration.
- Data preprocessing.
- Training and testing data preparation.
- Simple Linear Regression model creation.
- Model fitting and prediction.
- Performance evaluation.
- Result visualization.

## 8. Performance Evaluation

The trained model is evaluated using the following metrics:

### Mean Absolute Error (MAE)

MAE calculates the average absolute difference between actual sales values and predicted sales values.

A smaller MAE value indicates that the predictions are closer to the actual values.

### R² Score

R² Score measures how effectively the regression model explains the variation in sales data.

- A value closer to 1 indicates a better model fit.
- A value of 0 indicates no improvement over predicting the mean.
- A negative value indicates performance worse than the mean baseline.

## 9. Results and Visualization

The model generates predicted sales values based on the testing data.

The results are analyzed by comparing actual sales with predicted sales.

A scatter plot is created using Matplotlib to represent the relationship between actual and predicted sales values.

The evaluation metrics provide an understanding of the model's prediction performance.

## 10. Conclusion

This project presents the implementation of Simple Linear Regression for retail sales prediction.

By analyzing the Superstore dataset, the model learns the relationship between an independent variable and sales values.

The project demonstrates the basic Machine Learning workflow, including data preparation, model training, prediction, evaluation and visualization.

It provides practical knowledge of applying regression techniques to real-world sales data.

## 11. Future Scope

- Use additional input features for better predictions.
- Apply Multiple Linear Regression for more complex relationships.
- Explore advanced regression algorithms.
- Improve prediction performance through feature engineering.
- Develop a user-friendly sales prediction application.
- Analyze larger retail datasets for better insights.
  
| SLR.ipynb | Jupyter Notebook containing the implementation |
| Sample - Superstore.csv | Dataset used for sales prediction |
