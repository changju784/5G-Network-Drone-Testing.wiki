# This wiki page acts as the README for this project's data collection mobile application

## Application Architecture
Our application was built in Android Studio, in the Kotlin programming language. Initially a goal for the project was to implement cross-platform compatibility (e.g. Android and iOS), but once the decision was made to incorporate the Ookla Mobile Speedtest SDK into the project the decision was made to limit our project in its current iteration to Android compatibility. The bulk of the application is located in the MainActivity.kt file, located at 5G-Network-Drone-Testing/att_network_test/app/src/main/java/com/example/att_network_test/MainActivity.kt on the main branch of this repository. The actual data collection is located in this file, and is called in the run() function. Once data is collected, it is automatically pushed to Ookla's database. The second segment of the application retrieve's the most recently pushed data from Ookla's database, and then pushes it to a Google Firebase firestore database. This logic is located in the TestActivity.kt file in the same directory as the MainActivity.kt folder, and the function to push data to the database is OnTestFinished at line 236 of the file.

## Application Methods
This application uses the Ookla Mobile Speedtest SDK to measure network upload speed and download speed. The client specified that the machine learning model was to output network throughput rather than signal strength, which is why upload and download speed were chosen. The application uses the Android native GPS plugin to get longitude, latitude, and altitude. In order to get a semi-accurate altitude with respect to the ground, the application sets a ground height on startup, which is then subtracted from each subsequent altitude reading. The application caches longitude, latitude, and altitude readings locally when signal connection is lost during a speedtest query, and then uploads these readings along with 0 values for upload and download speed to the firebase databse to mark gaps in network coverage. The application uses the google firebase API plugin to connect to a firebase firestore database.

## Application Installation and Use
To install the application, follow these steps:
1. Clone this repository
2. Open the App folder in the att_network_test directory in Android Studio.
3. In the MainActivity.kt file, replace the pound (#) symbols located on lines 60 and 61 with your Ookla Mobile Speedtest SDK keys.
4. Connect your phone via USB, and run the application in Android Studio, choosing to run it on the device
5. To use the application, click the run test button, which will initiate the loop.
6. If the user wishes to use their own firebase firestore database, follow the instructions from Google Firebase to install firebase on an Android application, replacing your firebase API credentials everywhere needed in the application.

## Future Work
Future work on this application should focus on the following topics: 
- Only taking readings on 5G networks
- Measuring and documenting the distance of the device from the 5G cell tower from which it is receiving signal (not necessarily the closest).
- Replacing firebase firestore, a non-relational database, with an easier to use relational database
- Incorporating barometric pressure into altitude readings to increase accuracy




 
