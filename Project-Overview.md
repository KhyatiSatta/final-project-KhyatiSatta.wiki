## Overview
As part of the final project requirement, we are designing a camera-based motion detection system. On the server board, the video will be captured by a USB camera and streamed to the computing board using the GStreamer package over a socket connection. The computing board will then run the motion detection algorithm on the received video stream. When any motion is detected, using the MQTT protocol, the LED interfaced with the client board will be turned on. 

### Project Goals
1. Creating a distributable image using Yocto for hardware target.
2. Capturing video frames from the camera.
3. Using Gstreamer for video transmission.
4. Implementing motion detection algorithm using OpenCV.
5. Establishing a communication channel using MQTT.
6. Developing a GPIO driver for LED. 

### Goals and motivation
1. Learn about Gstreamer.
2. Learn about MQTT.
3. Understanding Yocto builds for hardware targets.
4. Learning how to integrate higher-level applications like image processing into hardware builds.

### Block diagram
![Blank diagram (4)](https://user-images.githubusercontent.com/89844896/230750059-4ae10372-7a54-469c-acc1-13707f97e7fa.png)

## Student Video Demos
1. [Khyati's Demo Video Page](https://github.com/KhyatiSatta/final-project-KhyatiSatta/wiki/Khyati's-Final-Project-Video)
2. [Maanas' Demo Video Page](https://github.com/KhyatiSatta/final-project-KhyatiSatta/wiki/Maanas'-Final-Project-Video)
3. [Nihal's Demo Video Page](https://github.com/KhyatiSatta/final-project-KhyatiSatta/wiki/Nihal's-Final-Project-Video)

## Target Build System
We plan to use Yocto as our target build system.

## Hardware Platform
We plan to use Raspberry Pi 3b+ as our Hardware Platform for this project. We plan to utilize 3 Raspberry Pi 3b+ boards borrowed from the University for the completion of the same.
[Raspberry Pi 3b+](https://static.raspberrypi.org/files/product-briefs/Raspberry-Pi-Model-Bplus-Product-Brief.pdf)

## Open Source Projects Used
[Gsteamer](https://gitlab.freedesktop.org/gstreamer/gstreamer)

[OpenCV](https://opencv.org/)

[MQTT](https://mqtt.org/)

[GPIO](https://github.com/Embetronicx/Tutorials/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver)

## Previously Discussed Content
1. Custom Linux image build using Yocto.
2. Socket Programming
3. Linux Device Driver

## New Content
1. Building custom Linux images for Raspberry Pi.
2. Gstreamer
3. Interfacing LED using GPIO.
4. Interfacing Camera module.
5. MQTT protocol using mosquitto.

## Shared Material

[GStreamer](https://github.com/cu-ecen-aeld/final-project-ajsanthosh14/wiki/Project-Overview)

[Camera driver](https://github.com/cu-ecen-aeld/final-project-GautamaGandhi)

## Source Code Organization

Yocto Repository will be hosted at [MaanasMDK](https://github.com/cu-ecen-aeld/final-project-MaanasMDK)

Application code will be hosted in a repository at [Nihal Thirunakarasu](https://github.com/cu-ecen-aeld/final-project-nihalthirunakarasu)

Kernel modules will be hosted at [Khyati Satta](https://github.com/cu-ecen-aeld/final-project-KhyatiSatta)

GPIO Driver will be hosted at [GPIO_Driver](https://github.com/MaanasMDK/RPI_GPIO_Driver)

## Group Overview

### Team project members:
Khyati Satta (Email : khsa3466@colorado.edu) 

* Camera interfacing
* Gstreamer setup

Maanas Makam Dileep Kumar (Email : mama9908@colorado.edu)

* Yocto setup on Raspberry Pi
* GPIO Driver integration
* MQTT setup and application code

Nihal Thirunakarasu (Email : nith7308@colorado.edu)

* OpenCV setup and application code
* Socket client for image and video transfer.

## Schedule Page

The project schedule can be found [here:](https://github.com/users/KhyatiSatta/projects/5)
