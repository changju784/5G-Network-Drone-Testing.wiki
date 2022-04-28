# This wiki page acts as the README for this project's machine learning model and web application.
## Data preprocessing
All exported data from the database are converted to dataframes for data pre-processing and training. \
Under ml_engines > build_dataset.py > get_data \
The module get_data is connected with database, exporting data from it and form it as dataframe. \
The module calls geopy API to convert gps location to zipcode and added as another column. Zip code column is used later for clustering.  
It stores collected_data.csv file under ml_engines > dataset. 

![image](https://user-images.githubusercontent.com/60164571/165850842-e7723151-84a3-45e2-817f-87cde8ce7eae.png)

Under ml_engines > model_regression.py > train \
The module gets csv file into dataframe and cleanses noisy data by dropping null and negative speeds. By clustering data with the same zipcodes, it separates each zip code in the range of 50 meters altitudes. Then it calculates average upload/download speeds of corresponding zip codes and altitudes and conducts normalization before training. 

![image](https://user-images.githubusercontent.com/60164571/165852176-0b06a422-a118-4720-b56c-80b905e955cb.png)




## Multi-out regression model 
The project uses longitude, latitude, and altitude as training values and upload speed and download speed as target values. \
Initially, we built regression model with sample data from Kaggle which has similar structure and reached an accuracy of over 80%. \
We used the same model, Sklearn Multi-out regression model with Gradient Booster Regressor to fit one regressor per target. \
Under ml_engines > model_regression.py > train \
![image](https://user-images.githubusercontent.com/60164571/165855604-e922272d-f4c8-4a6f-8b68-edaba000fe03.png)

After normalization, it splits the data into X and y as well as train and test set. Using Sklearn model functionalities it calculates score based on comparing predicted values with actual values.
It was able to visualize the linear regression accuracy by comparing those two. 
![Screenshot (361)](https://user-images.githubusercontent.com/60164571/165855523-20c368f8-843d-470a-9458-1bc2e98979b8.png)
3D plot to visualize the upload speed prediction model based on the zip code and the altitude is below.
![Screenshot (372)](https://user-images.githubusercontent.com/60164571/165855725-02b2a6f6-76aa-44f5-a910-6375ac2e43b1.png)

## Web Application Architecture
