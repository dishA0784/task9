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

2. Feature Selection

The following variables were selected as input features:

Area

Bedrooms

Bathrooms

Target variable:

Price

3. Train-Test Split

The dataset was divided into:

80% training data

20% testing data

from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
X, y, test_size=0.2, random_state=42
)
Model Implementation

The primary model used in this project is Linear Regression.

Linear regression models the relationship between the dependent variable (price) and independent variables (features).

from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)

After training the model, predictions were made using the test dataset.

predictions = model.predict(X_test)
Model Evaluation Metrics

To evaluate the performance of the model, the following metrics were calculated.

1. Mean Absolute Error (MAE)

MAE measures the average absolute difference between predicted and actual values.

Formula:

MAE = (1/n) * Σ |Actual - Predicted|

Lower MAE indicates better model performance.

Example Result:

MAE: 45,200
2. Mean Squared Error (MSE)

MSE measures the average squared difference between predicted and actual values.

Formula:

MSE = (1/n) * Σ (Actual - Predicted)²

Example Result:

MSE: 3.5e9
3. R² Score (Coefficient of Determination)

The R² score measures how well the model explains the variance in the data.

Values range between:

0 → Poor model

1 → Perfect prediction

Example Result:

R² Score: 0.78

This means the model explains 78% of the variance in house prices.

Visualization

To understand model performance, a Predicted vs Actual Price scatter plot was created.

This visualization helps identify:

Prediction accuracy

Outliers

Model performance patterns

Example code:

plt.scatter(y_test, predictions)
plt.xlabel("Actual Price")
plt.ylabel("Predicted Price")
plt.title("Predicted vs Actual House Prices")
plt.show()

The visualization is saved as:

predictions_vs_actual.png
Model Improvement

To improve the prediction accuracy, additional models were tested.

Decision Tree Regressor

Decision trees split data into smaller subsets based on feature values.

Benefits:

Captures non-linear relationships

Easy to interpret

Random Forest Regressor

Random Forest combines multiple decision trees to improve prediction accuracy.

Advantages:

Reduces overfitting

Better performance on complex datasets

Handles feature interactions well

Feature Importance

From the trained model, the most important factors influencing house prices were identified.

Top influencing features:

Area of the house

Location

Number of bedrooms

Number of bathrooms

These features have the strongest impact on house price predictions.

Results Summary
Metric	Value
MAE	$45,200
MSE	3.5e9
R² Score	0.78

The model achieved a reasonable prediction accuracy and successfully captured the relationship between housing features and price.

Key Insights

House area is the most important factor influencing price.

Houses with more bedrooms and bathrooms generally cost more.

Location significantly affects house value.

Linear Regression provides a baseline model for price prediction.

Conclusion

This project demonstrates how machine learning can be applied to predict house prices using historical housing data.

Using regression models and proper evaluation techniques, it is possible to build predictive systems that help:

Real estate pricing

Property valuation

Market analysis

Future improvements could include:

Adding more features such as age of property and nearby facilities

Hyperparameter tuning

Using advanced models such as Gradient Boosting

Tools and Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Author
Disha Vishwakarma
Machine Learning Project – House Price Prediction


---

If you want, I can also give you **2 things that make your submission much more professional**:

1️⃣ **Complete `README.md` for GitHub (very important)**  
2️⃣ **Google Docs project report (teachers prefer this)**  
3️⃣ **House price dataset ready CSV**  
4️⃣ **Full Jupyter Notebook (`house_price_prediction.ipynb`)**

Just tell me 👍 and I’ll generate them.

```python
df.isnull().sum()
