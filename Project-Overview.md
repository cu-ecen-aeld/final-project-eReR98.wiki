# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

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

[buildroot-opencv](https://github.com/erstrom/buildroot-opencv). I found this project when researching OpenCV and Buildroot. It will likely be used as a reference for integrating OpenCV into Buildroot

[Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) for SSH communication (included with Buildroot).

# Previously Discussed Content

My [assignment 9 code](https://github.com/cu-ecen-aeld/assignment-9-eReR98) will be referenced in configuring Buildroot. Other than that I do not plan on using previous assignments to complete this project.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

From class, we discussed cryptography practices. These may be used in the stretch goals for this project in order to protect user information if the device is compromised. 

This project also requires the use of a camera and image processing, which has not been discussed extensively in class. 

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview

N/A. This project will be completed solo

# Schedule Page
TBD: Include link to shared schedule wiki page below.