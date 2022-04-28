# This wiki page acts as the README for this project's machine learning model and web application.
## Machine learning model
### Data preprocessing
All exported data from the database are converted to dataframes for data pre-processing and training. \
Under ml_engines > build_dataset.py > get_data \
The module get_data is connected with database, exporting data from it and form it as dataframe. \
The module calls geopy API to convert gps location to zipcode and added as another column. Zip code column is used later for clustering.  
It stores collected_data.csv file under ml_engines > dataset. 

![image](https://user-images.githubusercontent.com/60164571/165850842-e7723151-84a3-45e2-817f-87cde8ce7eae.png)

Under ml_engines > model_regression.py > train \
The module gets csv file into dataframe and cleanses noisy data by dropping null and negative speeds. By clustering data with the same zipcodes, it separates each zip code in the range of 50 meters altitudes. Then it calculates average upload/download speeds of corresponding zip codes and altitudes and conducts normalization before training. 

![image](https://user-images.githubusercontent.com/60164571/165852176-0b06a422-a118-4720-b56c-80b905e955cb.png)




### Multi-out regression model 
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
Our web application was built in Flask version 2.0.2, in python, javascript, html, and css. Objective of the web application is to allow a user to easily interact with data collecting mobile application and the machine learning model. First, a user can remotely operate, either start or stop a collection, the data collecting mobile application by updating a certain field data in cloud database, Firebase Firestore. Once the mobile application starts its data collection, then the latest measurement by the app gets displayed on the web application which enables a user to see the status. Our web application also provides an interface to train or predict over the machine learning model. When a server is initiated, the app automatically fetch the latest trained model and displays its accuracy. If there's any updates on the database, a user can train the model with the new dataset by clicking a button with a label of "Train with a new dataset". For a prediction, we have implemented Google Map so that a user can easily select a location for prediction, by just clicking a certain location on the map or by entering an address of a certain location, and the app translates the location into longitude and latitude. Once a user fill all required fields, including a location and an altitude, then a user can retrieve predicted upload speed and download speed based on the inputs.

### Flow chart
<img width="835" alt="스크린샷 2022-04-28 오후 6 42 14" src="https://user-images.githubusercontent.com/64186183/165859508-2d1ab7ea-cb0a-4c1b-88ef-91aec10e46e7.png">


### Required packages and its versions
CacheControl==0.12.10
cachetools==5.0.0
certifi==2021.10.8
charset-normalizer==2.0.11
click==8.0.3
cycler==0.11.0
firebase-admin==5.2.0
Flask==2.0.2
fonttools==4.32.0
geographiclib==1.52
geopy==2.2.0
gmplot==1.4.1
google-api-core==2.5.0
google-api-python-client==2.36.0
google-auth==2.6.0
google-auth-httplib2==0.1.0
google-cloud-core==2.2.2
google-cloud-firestore==2.3.4
google-cloud-storage==2.1.0
google-crc32c==1.3.0
google-resumable-media==2.2.0
googleapis-common-protos==1.54.0
grpcio==1.43.0
grpcio-status==1.43.0
httplib2==0.20.4
idna==3.3
itsdangerous==2.0.1
Jinja2==3.0.3
joblib==1.1.0
kiwisolver==1.4.2
MarkupSafe==2.0.1
matplotlib==3.5.1
msgpack==1.0.3
numpy==1.22.2
packaging==21.3
pandas==1.4.1
Pillow==9.1.0
proto-plus==1.20.0
protobuf==3.19.4
pyasn1==0.4.8
pyasn1-modules==0.2.8
pyparsing==3.0.7
python-dateutil==2.8.2
pytz==2021.3
requests==2.27.1
rsa==4.8
scikit-learn==1.0.2
scipy==1.8.0
six==1.16.0
sklearn==0.0
threadpoolctl==3.1.0
uritemplate==4.1.1
urllib3==1.26.8
Werkzeug==2.0.3

### Installation and Operation
Installation

***

All required files are included under the Network_test_web_app folder in our GitHub repository. Once you have access to the repository, you should initiate a virtual environment and install all required packages and libraries. Below is a sample code of initiating a virtual environment and installing using Python Pip. 


After the installation, you can run the application on the local server with a command “python3 app/app.py”. 
<img width="600" alt="스크린샷 2022-04-28 오후 6 38 48" src="https://user-images.githubusercontent.com/64186183/165859163-830bbe19-a566-4db5-94cc-68accc3cd472.png">


Operation

***

Initial page of the web application is simple. A user can remotely operate a 5G network connectivity test installed on a phone by either clicking the start button or stop button. Once the test begins, the latest measurement result is displayed on the page. The first data is the one from the last test run and following data are ones from current test run. 


<img width="512" alt="스크린샷 2022-04-28 오후 6 39 37" src="https://user-images.githubusercontent.com/64186183/165859223-d84d81df-9dd2-4fc5-8b44-56d0394c57bf.png">


Clicking the “visualize a prediction” button will navigate to the next page. On the page, a user can easily interact with the machine learning model, either can train or predict. On the initial page load, the model will be automatically built based on the latest loaded dataset from the database. A user can train the model with the current dataset on the database by clicking the “Train the model” button and also can see the history of location of data collection by clicking the “View collection history” button. On the right-hand side, a user can see predictions based on longitude, latitude, and altitude. By typing address on the form or clicking location on the map will automatically fill longitude and latitude information on the form and a user only needs to enter the value of altitude on the form. Once longitude, latitude, and altitude information are correctly entered in the form, a prediction will be displayed when the “predict” button is clicked. If not, then an error message will be displayed.


<img width="601" alt="스크린샷 2022-04-28 오후 6 39 59" src="https://user-images.githubusercontent.com/64186183/165859256-6d417705-b078-4e67-b963-e8f23f131baa.png">

