# 🏡 House Price Prediction Using Linear Regression

## 📌 Project Overview

This project focuses on predicting house prices using **Machine Learning with Linear Regression**. The main objective is to understand the relationship between house area and property prices and build a predictive model using Python.

The project uses a housing dataset containing information such as house area, number of bedrooms, bathrooms, property age, distance from the city, locality, and house price.

The complete workflow covers data loading, data inspection, data cleaning, exploratory data analysis, data visualization, model building, prediction, and performance evaluation.

## 🎯 Project Objectives

- Understand and explore the housing dataset.
- Identify and handle missing values and duplicate records.
- Perform data cleaning and preprocessing.
- Visualize the dataset to understand patterns and relationships.
- Build a Linear Regression model to predict house prices.
- Evaluate model performance using standard regression metrics.
- Compare actual and predicted house prices.
- Predict the price of a house with an area of 1020 square feet.

## 📊 Dataset Description

The dataset contains the following features:

| Feature | Description |
|---|---|
| house_id | Unique house identification number |
| area_sqft | House area in square feet |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| age_years | Age of the property |
| distance_to_city_km | Distance from the city in kilometres |
| locality | Location or locality of the property |
| price_lakh | House price in lakhs |

## 🧹 Data Cleaning and Preprocessing

The dataset is cleaned before applying the machine learning model. The following steps are performed:

- Checking missing values.
- Identifying duplicate records.
- Removing duplicate rows.
- Cleaning and standardizing locality names.
- Handling missing numerical values using the median.
- Handling missing locality values using the mode.

## 📈 Exploratory Data Analysis and Visualization

Three different visualizations are created to understand the dataset:

1. **Histogram:** Shows the distribution of house prices.
2. **Scatter Plot:** Illustrates the relationship between house area and house price.
3. **Correlation Heatmap:** Displays correlations among numerical features.

## 🤖 Model Development

A Linear Regression algorithm from Scikit-learn is used to develop the prediction model.

- **Input Feature (X):** area_sqft
- **Target Variable (y):** price_lakh
- **Train-Test Split:** 80% training data and 20% testing data.
- **Model:** Linear Regression

The model is trained using the training dataset and then used to predict house prices for the testing dataset.

## 📏 Model Evaluation

The performance of the model is evaluated using three standard regression metrics:

- **Mean Squared Error (MSE)**
- **R-squared (R²)**
- **Mean Absolute Error (MAE)**

An actual vs. predicted comparison table is also generated to examine the model's predictions.

## 📉 Regression Line Visualization

A regression line is plotted along with the original dataset to visually understand how the Linear Regression model fits the relationship between house area and price.

## 🔮 New House Price Prediction

The trained model is also used to predict the price of a new house with an area of **1020 square feet**.

## 🛠️ Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Linear Regression

## 📂 Project File

- `Swagata_Maity_AI_Project.ipynb` – Jupyter Notebook containing the complete implementation of the project.

## 🏁 Conclusion

This project demonstrates how Linear Regression can be applied to a real-world housing dataset to predict property prices based on house area. It provides practical experience in data preprocessing, exploratory data analysis, visualization, machine learning model development, and model evaluation.

**The project helped develop a practical understanding of the complete machine learning workflow using Python.**
