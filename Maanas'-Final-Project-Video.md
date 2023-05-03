# Overview
This page provide's an overview of Maanas Makam Dileep Kumar's contribution to the AESD Final Project - MotionSense.

# Video Outline
The demo video can be found [here](https://youtu.be/_bEbf-pPmsI).

The video demonstrates:
* Project Overview
* Customizing yocto build for RaspberryPi.
* Understanding GPIO device driver using syscalls.
* Understanding MQTT and implementation using Mosquitto.
* Full project functional demonstration.

## Challenges
Various challenges I encountered as part of this project were:
* Bringing up of WiFi on RaspberryPi 3b+. When I added the required modules as git submodules, they automatically would update to mickledore instead of kirkstone. Yocto build was failing due to no compatibility between layers. This was resolved by committing the code which prevented them from updating during build.
* Yocto cross-compile for OpenCV application code was failing. It was unable to find the necessary library files to build the executable. This was resolved by using package-configs (pkg-configs) to load all dependencies.
* Yocto was unable to build a particular package (x264enc) for Gstreamer. This issue was usage of old syntax to append specific package request for a module. After updating the syntax, the issue was resolved.
* MQTT failed to communicate with non localhost devices. There was an issue with the mosquitto broker configuration. This issue was resolved using the allow_anonymous variable in the conf file.

## Lessons Learned
The lessons learnt from this project are:
* Customizing Linux images for hardware targets.
* Debugging build issues for Yocto.
* Learnt about recipes and .bbappend files to modify existing recipes.
* Communication between devices using MQTT to pass messages between them.
* Integration of a device driver into a recipe for Yocto build. 
