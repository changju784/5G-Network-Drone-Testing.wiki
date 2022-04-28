# This wiki page acts as the README for this project's data collection mobile application

## Application Architecture
Our application was built in Android Studio, in the Kotlin programming language. Initially a goal for the project was to implement cross-platform compatibility (e.g. Android and iOS), but once the decision was made to incorporate the Ookla Mobile Speedtest SDK into the project the decision was made to limit our project in its current iteration to Android compatibility. The bulk of the application is located in the MainActivity.kt file, located at 5G-Network-Drone-Testing/att_network_test/app/src/main/java/com/example/att_network_test/MainActivity.kt on the main branch of this repository. The actual data collection is located in this file, and is called in the run() function. Once data is collected, it is automatically pushed to Ookla's database. The second segment of the application retrieve's the most recently pushed data from Ookla's database, and then pushes it to a Google Firebase firestore database. This logic is located in the TestActivity.kt file in the same directory as the MainActivity.kt folder, and the function to push data to the database is OnTestFinished at line 236 of the file.

## Application Functions
 
