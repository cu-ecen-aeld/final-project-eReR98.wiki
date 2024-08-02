# Overview  (QR Code Security System)

Are you tired of employees losing their badges? Do you long for a less secure system that makes it easy for employees to share their access codes with everyone and everything? Then I have just the thing for you. A QR Code security system!

In case the above statement wasn't clear, a QR code based security system would neither be very secure nor practical, but I think it's a great learning opportunity for students like me. The goal of this project is to create a security system on a Raspberry Pi using Buildroot and a webcam. 

![ProjectChart3](https://github.com/user-attachments/assets/97d33937-d2ca-438c-adc6-8f165ef4dd69)

The functionality is simple. A company generates a QR code for each employee. The employee can display this QR code to a camera next to the door. If the QR code represents a valid ID/password, then the Pi opens the door for the employee. At a minimum, the project must be able to read the QR code and indicate that it is valid. Additional features will be added depending on the workload required to implement them. Since I am completing this project solo and am unsure of how much effort each task will require, I decided to split up the goals into minimum/target/stretch 

## Minimum
* Capture images using OpenCV
* Read QR code and check for validity
* Indicate to user that their code is valid/invalid
## Target
* Include LCD screen that displays employee name when QR code is read
* Ability to add new authorized codes to system by scanning
* Operate a locking mechanism or servo with the Pi
* Store images when QR code is scanned + timestamp for logging purposes
## Stretch
* Store encrypted passwords or hashes of passwords to protect user data
* Include support for various QR code types
* Include support for live streaming video feed over network

I will complete as many of these as possible within 30-45 hours of work.

# Target Build System
Project will be completed using Buildroot release 2024.05.1

The default raspberry pi 4 config will be used as a starting point

# Hardware Platform

Project will be completed using a Raspberry Pi 4B which uses an ARM64 architecture (aarch64). It is a popular and well supported platform for linux projects. 

AESD support page for Raspberry Pi [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)

Other devices include:
* Logitech C270 webcam [Link](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html)
* Small LCD screen [Link](https://www.digikey.com/en/products/detail/newhaven-display-intl/NHD-0216BZ-RN-YBW/1701194?s=N4IgTCBcDaIAQDkASARAtABjARgGwCEAtNAJQTQE18B1NBFEAXQF8g)
* Various wires, LEDs, and breadboards for connecting devices
* Door locking mechanism (Will likely use a placeholder since a device like this is not readily available, likely a servo motor)

I already have access to all the above devices except a door locking mechanism which may be replaced by a servo motor. The C270 and Raspberry Pi were originally purchased for the Real-Time Embedded Systems course. 

# Open Source Projects Used

[Buildroot](https://buildroot.org/)

[OpenCV](https://opencv.org/) used for interfacing with camera and image processing

[Buildroot-OpenCV](https://github.com/erstrom/buildroot-opencv) A project containing example code for OpenCV/Buildroot. Will likely be used as a reference

[Python3](https://www.python.org/). Python is commonly used on the raspberry pi for interfacing with drivers (such as OpenCV and servo controls). 

[Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) for SSH communication (included with Buildroot).

[Raspberrypi-lcd](https://github.com/leon-anavi/raspberrypi-lcd/blob/master/raspberrypi-lcd.py). Example scripts for controlling LCD display on the pi. Was the only code the lined up with the project hardware

# Previously Discussed Content

This project will need to use concepts learned in this course such as Buildroot configuration, startup scripts, linking repositories, and cross-compilation. The system will also require drivers and additional dependencies to run the camera, which ties into the lectures on device drivers. 

Stretch goals may require the use of multi-threading and timing code. 

# New Content

From class, we discussed cryptography practices. These may be used in the stretch goals for this project in order to protect user information if the device is compromised. 

This project also requires the use of a camera and image processing, which has not been discussed extensively in class. 

# Shared Material

My [assignment 9 code](https://github.com/cu-ecen-aeld/assignment-9-eReR98) will be referenced in configuring Buildroot.

I am planning to leverage code used in my Real-Time Embedded Systems course for this project. I used V4L2 for my project, but will be using OpenCV for this one. I did not receive explicit permission to make that repository public so I won't post it here. 

# Source Code Organization
Just two repositories will be used

Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-eReR98

QR Capture code will be hosted in in a repository at https://github.com/eReR98/QR-Capture-Code

# Group Overview

N/A. This project will be completed solo

# Schedule Page
[Click here to see the schedule page](https://github.com/cu-ecen-aeld/final-project-eReR98/wiki/Schedule)