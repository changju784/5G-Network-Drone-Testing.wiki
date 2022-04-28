# This serves as a README for the hardware specifics of the project

## Overview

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
[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/drone_schematic.png|alt=Drone Schematic]]<br/>
_This is a schematic of the quadcopter drone from the manufacturer. This is shown for an idea of how large the drone is. This was not produced in the development of this project because the drone parts were already finished in the kit. This is simply a resource found online._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/drone.png|alt=Drone]]<br/>
_This is an image of the complete drone with the 5G phone attached on top._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/battery_pouch.png|alt=Battery Pouch]]<br/>
_This is a closeup image of the battery pouch. Typically, one would attach the battery on top of the drone. Since this project had to accommodate the cellphone somewhere on the drone, it was decided to move the battery to the bottom because it was more appropriate to have the cellphone on the top._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/GPSmodule_mount.png|alt=GPS Mount]]<br/>
_This is an image of the external compass/GPS module attachment to the top plate of the drone. The GPS module is the disc attached to the rod seen in the image of the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/phone_mount.png|alt=Phone Mount]]<br/>
_This is an image of the car cellphone mount that was adapted to this project to secure the phone onto the top of the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/flight_controller.png|alt=Flight Controller]]<br/>
_This is the Pixhawk 2.4.8 flight controller for the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/RCtransmitter.png|alt=RC Transmitter]]<br/>
_This is the Radiolink AT10ii RC transmitter used to control the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/RCreceiver.png|alt=RC Receiver]]<br/>
_This is the Radiolink R12DS RC receiver used to control the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/motors.png|alt=Motors]]<br/>
_This is an image of the HobbyPower motors used for the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/propellers.png|alt=Propellers]]<br/>
_This is an image of the GemFan 1045 propellers used for the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/ESC.png|alt=ESCs]]<br/>
_This is an image of the Simonk 30A electronic speed controllers of the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/LiPo.png|alt=LiPo]]<br/>
_This is the LiPo battery used for the drone._<br/>

<br/>[[https://github.com/changju784/5G-Network-Drone-Testing/blob/main/hardware_images/phone.png|alt=Phone]]<br/>
_This is an image of the Samsung Galaxy A32 5G phone._<br/>


## Additional Drone Information and Resources

Even if the drone itself was not a project deliverable, there was a lot of additional overhead to operating the drone to enable aerial data collection. For anyone looking to undertake or expand on this sort of project, linked below are various online resources. Included is information for open source, DIY drones similar to what was used in this project along with the manufacturer’s manual for the specific drone model used in this project. Additionally, there are many Youtube videos and online forums that one can go to for help with constructing and operating a drone.

General information on DIY drones:<br/>
https://docs.px4.io/v1.9.0/en/ <br/>
https://ardupilot.org/copter/docs/build-your-own-multicopter.html <br/>
https://docs.px4.io/v1.11/en/frames_multicopter/dji_f450_cuav_5plus.html <br/>

DJI user manual for F450 drone (has additional technical specifications for the F450 drone model):<br/>
https://dl.djicdn.com/downloads/flamewheel/en/F450_User_Manual_v2.2_en.pdf <br/>


Lastly, legally operating a drone in the US requires you to adhere to the numerous regulations set by the Federal Aviation Administration (FAA). Important parts to consider are registering your drone, taking an online certification test, and applying for airspace allocation via the B4UFLY and Aloft mobile apps if necessary in your location. Furthermore, one must be aware of any local regulations and guidelines for drone flights. Linked below is the FAA website with all of the necessary information and the website for drone registration.

FAA regulations and general information:<br/>
https://www.faa.gov/uas/getting_started/ 

Drone registration:<br/>
https://faadronezone.faa.gov/#/  