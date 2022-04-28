# This serves as a README for the hardware specifics of the project


The hardware portion of this project consisted of a quadcopter drone and a 5G Android phone to enable network upload and download speed data collection at various heights above the ground. Notably, this project is focused on the software for data collection and the modeling produced from the collected data, so these hardware aspects are not considered deliverables or final products. As a result, it did not matter what drone and phone was actually used in this project and it will not matter for anyone else continuing this or a similar project in the future. The selected drone simply needs to be able to fly with a phone attached to it and the selected phone simply needs to be able to connect to 5G cellular networks and run the Android app developed in this project.

The specific drone used for this project was a DIY DJI F450 quadcopter kit because it was the most cost efficient option for the project’s needs and it was provided by the project sponsor. Therefore, this project did not involve any decision making on any particular parts of the drone such as the specific motors to be used or the battery. The phone used for this project was a Samsung Galaxy A32 5G for the same reason of being cost effective for the project requirements. A bill of materials for the quadcopter drone and the phone components is found below.

## Drone Bill of Materials

|Item|Quantity|Notes|
|--------|----|----------|
|DJI F450 drone body|1|includes 4 arms, 2 plates, and 4 landing gear legs|
|Propellers|4|GemFan 1045, 2 CW and 2 CCW propellers|
|Motors|4|HobbyPower 2212 920kV brushless DC|
|Electronic Speed Controllers (ESCs)|4|Simonk 30A ESCs|
|Flight Controller|1|Pixhawk 2.4.8|
|GPS Module|1|NEO-M8N GPS|
|RC Transmitter|1|RadioLink AT10ii|
|RC Receiver|1|RadioLink R12DS|
|LiPo Battery|1|Venom 5000mAh, 3s LiPo|
|Phone Mount|1|Mpow CA032E car phone holder|
|Pouch|1|WYNEX Utility Pouch (held the drone battery)|

## Phone Bill of Materials
|Item|Quantity|Notes|
|--------|----|----------|
|5G Android Phone|1|Samsung Galaxy A32 5G|
|5G SIM card|1|AT&T, unlimited, not throttled, provided by project sponsor|

## Images of Components
![Image](/assets/hardware_images/drone_schematic.png)
![Image](drone.png)
![Image](battery_pouch.png)
![Image](GPSmodule_mount.png)
![Image](phone_mount.png)
![Image](flight_controller.png)
![Image](RCtransmitter.png)
![Image](RCreceiver.png)
![Image](motors.png)
![Image](propellers.png)
![Image](ESC.png)
![Image](LiPo.png)
![Image](phone.png)

## Additional Drone Information and Resources

Even if the drone itself was not a project deliverable, there was a lot of additional overhead to operating the drone to enable aerial data collection. For anyone looking to undertake or expand on this sort of project, linked below are various online resources. Included is information for open source, DIY drones similar to what was used in this project along with the manufacturer’s manual for the specific drone model used in this project. Additionally, there are many Youtube videos and online forums that one can go to for help with constructing and operating a drone.

General information on DIY drones:
https://docs.px4.io/v1.9.0/en/
https://ardupilot.org/copter/docs/build-your-own-multicopter.html
https://docs.px4.io/v1.11/en/frames_multicopter/dji_f450_cuav_5plus.html 

DJI user manual for F450 drone (has additional technical specifications for the F450 drone model):
https://dl.djicdn.com/downloads/flamewheel/en/F450_User_Manual_v2.2_en.pdf 


Lastly, legally operating a drone in the US requires you to adhere to the numerous regulations set by the Federal Aviation Administration (FAA). Important parts to consider are registering your drone, taking an online certification test, and applying for airspace allocation via the B4UFLY and Aloft mobile apps if necessary in your location. Furthermore, one must be aware of any local regulations and guidelines for drone flights. Linked below is the FAA website with all of the necessary information and the website for drone registration.

FAA regulations and general information:
https://www.faa.gov/uas/getting_started/ 

Drone registration:
https://faadronezone.faa.gov/#/  