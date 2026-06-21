# House Price Predictor

Linear regression model to predict house sale prices using the Ames Housing dataset.

## Dataset
Kaggle's House Prices - Advanced Regression Techniques (1460 houses, 81 features)

## Approach
- Performed EDA to identify features most correlated with SalePrice
- Selected 8 key features: OverallQual, GrLivArea, GarageCars, GarageArea, TotalBsmtSF, 1stFlrSF, FullBath, YearBuilt
- Split data 80/20 for training and testing
- Trained a Linear Regression model using scikit-learn

## Results
- RMSE: $39,558
- R-squared: 0.796 (model explains ~80% of price variation)

## Tools used
Python, pandas, scikit-learn, matplotlib

## What I'd improve next
- Add more features (Neighborhood, condition ratings)
- Try Random Forest or XGBoost for comparison
- Handle outliers more carefully