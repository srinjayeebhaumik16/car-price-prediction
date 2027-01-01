# Car Price Prediction

This project predicts the selling price of a used car based on its features like age, kilometers driven, fuel type, transmission, mileage, engine capacity, and maximum power.

## Dataset
- CarDekho Dataset
- Total Records: 8,128 cars

## Steps Performed
1. Data Cleaning - Removed text from mileage, engine, and max_power columns and filled missing values using median.
2. Feature Engineering - Created a new feature 'age' from the year column.
3. Encoding - Converted categorical columns using One-Hot Encoding.
4. Model Training - Used Random Forest Regressor with 80% training data and 20% testing data.

## Model
- Algorithm: Random Forest Regressor
- Accuracy (R2 Score): 96.6%
- Mean Absolute Error: 73,485

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib
