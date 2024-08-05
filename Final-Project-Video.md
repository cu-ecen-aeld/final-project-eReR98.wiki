# Overview
This page provides an overview of my QR security system project. I Completed this project solo, so all the work was completed by me.

As a reminder, the goals were:

* Capture images using OpenCV
* Read QR code and check for validity
* Indicate to user that their code is valid/invalid
* Include LCD screen that displays employee name when QR code is read
* Ability to add new authorized codes to system by scanning
* Operate a locking mechanism or servo with the Pi
* Store encrypted passwords or hashes of passwords to protect user data
* Log system actions and user access history


I am splitting this into two videos, one that shows a hardware demo, and one that shows how it runs on the pi through an ssh connection. I'll try to keep them under 5 minutes total.

# Video Outline

The hardware video provides a simple overview of device operation. The video shows the following, in order:

1. Device hardware, camera, and demo QR codes
2. A successful QR code scan from an authenticated user (eReR98 is authenticated, servo opens for about 15 seconds)
3. A QR code scan of an invalid password (the screen displays an "access denied message")
4. Switching device to "add user" mode, which adds any scanned QR codes to the trusted user list. 
5. Adding a new user. The display says "new user added". (it took me a moment to get the camera to scan the code)
6. Switching back to normal operating mode
7. Scanning the new user's QR code, which now opens the door since it has been added as a trusted user

Click the image below to see the hardware demo

[![Hardware Demo Video](https://img.youtube.com/vi/D1eQO6GVfrU/0.jpg)](https://youtu.be/D1eQO6GVfrU?feature=shared)



The second video is a screen capture that shows some of the logging functionality. It demonstrates:

* The logging capability to syslog
* The logging capability to a .txt file
* The hashing of user passwords
* The script CPU usage via htop

Click the image below to see the second video, this time using a screen capture of an ssh connection

[![Screen Cap Video](https://img.youtube.com/vi/qkUWvYDgJVk/0.jpg)](https://youtu.be/qkUWvYDgJVk?feature=shared)


## Challenges
* Getting the camera and OpenCV to connect on startup was difficult. The Pi would only recognize it as a generic USB device at first. I was eventually able to get them to connect by ensuring all the necessary dependencies were included in the Buildroot configuration, such as v4l, and enabling dynamic /dev assignment
* Preventing laggy scanning behavior. The camera was able to capture faster than it could decode the image. When other code ran, the issue got worse since the buffer would fill up. The code had to be changed to allow the camera to read through the buffer quickly while other code was operating. All sleep statements had to be removed. 

## Lessons Learned
* As previously mentioned in the challenges section, avoid sleep statements when working in the same thread as a camera capture service or something similar. The camera buffer will just fill up and lead to laggy and undesirable behavior. Instead, allow the code to continue running until a certain timestamp has been reached
* When dealing with external hardware, be sure to add it to the device tables or add dynamic /dev behavior, otherwise the device may not know how to use it or load its driver
* Servo position is controlled by pulse width, not duty cycle. Took me a while to figure this out, and the servo was not behaving properly in the meantime. 
* Searching for similar problems online is very useful. There wasn't a library for controlling my LCD screen, at least not with the hardware I had. I was able to find a similar project that provided all the functions I needed, and it matched my hardware. It is linked in my code and the project overview. 

