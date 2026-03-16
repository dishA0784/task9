# House Price Prediction – Model Evaluation Report

## Project Overview
This project aims to build a **Machine Learning model that predicts house prices** based on different property features such as area, number of bedrooms, bathrooms, and location.

The goal is to understand how machine learning models can analyze housing data and estimate the price of a house based on given input features.

This project uses **Python and scikit-learn** to train, evaluate, and analyze different regression models.

---

# Objectives
The main objectives of this project are:

- Understand the fundamentals of **machine learning regression models**
- Implement **Linear Regression using scikit-learn**
- Split the dataset into **training and testing sets**
- Evaluate the model using multiple performance metrics
- Visualize predicted prices vs actual prices
- Identify the most important features affecting house prices

---

# Dataset Description

The dataset contains housing information with several features used to predict house prices.

## Features Used

| Feature | Description |
|------|------|
| Area | Total area of the house (square feet) |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Location | Area or locality of the house |
| Price | Target variable – actual house price |

---

# Data Preparation

Before training the model, the following preprocessing steps were performed:

### 1. Handling Missing Values
The dataset was checked for missing values and cleaned accordingly.

```python
df.isnull().sum()
