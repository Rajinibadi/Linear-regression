# Task 3: Linear Regression - House Price Prediction

## 🎯 Objective
To build a simple and multiple linear regression model to predict house prices using various features such as area, bedrooms, bathrooms, and number of stories. The model is evaluated using standard metrics and visualized for interpretability.

## 🛠️ Tools & Libraries Used
- Python 3.x  
- Pandas for data handling  
- Scikit-learn for regression modeling and evaluation  
- Matplotlib for visualization  
- NumPy for numerical operations  

## 📂 Dataset Description
The dataset ('housing.csv,) contains information about houses with the following features:
- 'area': Area of the house (in square feet)  
- 'bedrooms': Number of bedrooms  
- 'bathrooms': Number of bathrooms  
- 'stories': Number of floors/stories  
- 'price': Target variable - House price (in ₹)  

## 🔄 Steps Performed

### 1. Data Loading & Cleaning
- Loaded the dataset using pandas  
- Checked for null values  
- Removed rows with missing data using `dropna()`  

### 2. Feature Selection
- Selected '['area', 'bedrooms', 'bathrooms', 'stories']'as features (X)  
- Selected '['price']' as the target (y)  

### 3. Data Splitting
- Used 'train_test_split()' to split data into 80% training and 20% testing  

### 4. Model Building
- Used 'LinearRegression()' from 'sklearn.linear_model'  
- Trained model on training data using '.fit()'  

### 5. Model Prediction
- Predicted house prices on test data using '.predict()'  

### 6. Evaluation Metrics
.. Calculated and printed:  
  - MAE (Mean Absolute Error)  
  - MSE (Mean Squared Error)  
  - R² Score (Coefficient of Determination)  

### 7. Visualization
- Plotted:  
  - Actual vs Predicted values  
  - Scatter plot of Actual vs Predicted Prices  
  - Area vs Price comparison for visual correlation  

### 8. Model Interpretation
- Printed:  
  - Feature-wise Coefficients (Slope)  
  - Intercept (Base price)  

## 📊 Evaluation Metrics (Sample Output)
> These values may vary depending on your dataset split.

- **MAE**: 24500.20  
- **MSE**: 1256000.40  
- **R² Score**: 0.85  

---
