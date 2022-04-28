# This wiki page acts as the README for this project's machine learning model and web application.
## Data preprocessing
All exported data from the database are converted to dataframes for data pre-processing and training. \


## Multi-out regression model 
The project uses longitude, latitude, and altitude as training values and upload speed and download speed as target values. \
Initially, we built regression model with sample data from Kaggle which has similar structure and reached an accuracy of over 80%. \
We used the same model, Sklearn Multi-out regression model with Gradient Booster Regressor to fit one regressor per target. \
All exported data from the database are converted to dataframes for data pre-processing and training. \


## Web Application Architecture
Our web application was built in Flask version 2.0.2, in python, javascript, html, and css. Objective of the web application is to allow a user to easily interact with data collecting mobile application and the machine learning model. First, a user can remotely operate, either start or stop a collection, the data collecting mobile application by updating a certain field data in cloud database, Firebase Firestore. Once the mobile application starts its data collection, then the latest measurement by the app gets displayed on the web application which enables a user to see the status. Our web application also provides an interface to train or predict over the machine learning model. When a server is initiated, the app automatically fetch the latest trained model and displays its accuracy. If there's any updates on the database, a user can train the model with the new dataset by clicking a button with a label of "Train with a new dataset". For a prediction, we have implemented Google Map so that a user can easily select a location for prediction, by just clicking a certain location on the map or by entering an address of a certain location, and the app translates the location into longitude and latitude. Once a user fill all required fields, including a location and an altitude, then a user can retrieve predicted upload speed and download speed based on the inputs.