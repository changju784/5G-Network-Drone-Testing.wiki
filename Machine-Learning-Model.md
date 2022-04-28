# Data preprocessing
All exported data from the database are converted to dataframes for data pre-processing and training. \


# Multi-out regression model 
The project uses longitude, latitude, and altitude as training values and upload speed and download speed as target values. \
Initially, we built regression model with sample data from Kaggle which has similar structure and reached an accuracy of over 80%. \
We used the same model, Sklearn Multi-out regression model with Gradient Booster Regressor to fit one regressor per target. \
All exported data from the database are converted to dataframes for data pre-processing and training. \

