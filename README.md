# Bengaluru_house_price_prediction
# 🏠 Bengaluru House Price Prediction

An **end-to-end Machine Learning project** that predicts house prices in Bengaluru based on features like area type, location, BHK, number of bathrooms, balconies, and square footage.  
The project covers **data preprocessing, visualization, feature engineering, model building, and deployment-ready user interaction**.

---

## 📘 Project Overview

The goal of this project is to predict the price of a house in Bengaluru using a Linear Regression model.  
The dataset used is taken from **Kaggle**: [Bengaluru House Price Dataset](https://www.kaggle.com/datasets/sumanbera19/bengaluru-house-price-dataset)

This project demonstrates a complete **real-world workflow**:
1. Data Cleaning & Preprocessing  
2. Exploratory Data Analysis (EDA)  
3. Feature Engineering  
4. Model Building (Linear Regression)  
5. Evaluation Metrics  
6. User Input Price Prediction System  

---

## 🧠 Concepts Used

- **Handling Missing Values**
- **Encoding Categorical Data** using `pd.get_dummies()`
- **Log Transformation** to handle skewness
- **Outlier Detection** using Boxplots
- **Feature Correlation Analysis**
- **Train-Test Split** and **Model Evaluation**
- **R² Score and RMSE** interpretation
- **User Input based Prediction**

---

## 🧹 Data Preprocessing Steps

- Removed null or irrelevant columns (`society`, rows with missing locations).
- Converted `total_sqft` ranges (e.g., `1200-1500`) to average numeric values.
- Extracted **BHK** from the `size` column.
- Filled missing values smartly using nearby property attributes.
- Log-transformed the `price` column to normalize distribution.
- Encoded categorical variables (`area_type`, `availability`, `location`) using `pd.get_dummies()`.

---

## 📊 Exploratory Data Analysis (EDA)

Visualized important relationships using **Seaborn** and **Matplotlib**:

- **Price vs Total Sqft** — to identify linear patterns  
- **Price vs Bath** — showing correlation between number of bathrooms and price  
- **Price vs Balcony** — comparing median prices for properties with different balconies  
- **Location vs Price** — finding high-value areas  
- **Correlation Heatmap** — to identify strongly related features  
- **Distribution Plot (Histogram)** — to check price skewness before and after log transformation  

---

## 🤖 Model Building

Used **Linear Regression** from `sklearn.linear_model`:
```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score

