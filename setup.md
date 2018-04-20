# Setup

## Supplies you will need to run the demo:
 - Google Glass
 - Android Studio
 - A separate Android device (for running QGroundControl)

### If you are connecting to the Google Glass, you should go into the QGroundControl App settings, click on the UAVX tab and check the 'Connect to paired Google Glass' option

## Steps

1. Clone the repo ``git clone https://git.ece.iastate.edu/sd/sdmay18-33.git``

2. After cloning the repo, you will have 2 different projects in separate folders, the Google Glass App and QGroundControl. Visit these pages for more info on how to contribute to the project.
 - [QGroundControl Contributing Guide](QGC_Contrib)
 - [Google Glass Contributing Guide](GG_Contrib)

3. To run QGroundControl, simply gather the apk from ``QGroundControl/apk`` and install it on your Android device. 

4. To run the Google Glass Project, you will need to import the project to Android Studio and build it for the Glass. The QuickStart guide gives you a good starting point. Our Glass Setup page goes into more detail on the setup.
 - [Quick Start Guide for Google Glass](https://developers.google.com/glass/develop/gdk/quick-start)
 - [Glass Setup](GG_Setup)

5. After both building both apps, you will need to pair the Android device and the Google Glass over Bluetooth.

6. Then, connect the drone to your phone via wifi, and turn on the Google Glass App and everything should work!