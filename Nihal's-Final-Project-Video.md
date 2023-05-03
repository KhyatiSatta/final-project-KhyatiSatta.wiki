# Overview
This page provide's an overview of Nihal Thirunakarasu's contribution to the AESD Final Project - MotionSense.

# Video Outline
The demo video can be found [here](https://youtu.be/_bEbf-pPmsI).

The video demonstrates:
* Project Overview
* OpenCV algorithm for Morion Detection using Web Cam
* Program for client and server to send images over socket
* Integrating GUI into yocto
* Full project functional demonstration.

## Challenges
Various challenges I encountered as part of this project were:
* I faced issues with OpenCV installation. Since the socket programming code was in C ideally I wanted the OpenCV code also to be in C or C++. This took a lot of trial and error methods of various packages that needed to be installed and checked. Along the development of the code I had to install various other packages for the code to run.
* With socket programming the server was fairly straight forward to amend in order to accommodate for sending frames. The client side was challenging as I had to create a packet and send the size along with the frame. On the receiving side I would string parse and get the size of the file and then receive the respective number of bytes. This was fairly hard to debug as I had to dig deep into the file structure and the contents in order to come up with a logic to send the data and parse it on reception.
* Integrating the GUI into yocto turned out to be the most time consuming confusing. Even after including the required packages I failed to integrate the GUI. However, on referring to the core-image-sato's .bb file I learned that there were few more additional packages that needed to be installed. After I managed to get the GUI working I noticed that the WiFi feature was malfunctioning. Upon lot of research it was found that the country code needs to be mentioned in the build else the default country will be taken and will result in soft blocking of wifi and also the wifi being unable to search for access points. Upon adding the country code in the build script, I was successfully able to build an image with GUI and functional wifi.

## Lessons Learned
The lessons learnt from this project are:
* Customising Linux images for hardware targets.
* Debugging build issues for Yocto.
* Learnt about creating and editing recipes.
* Referring to online materials on different manpage equivalents to get a deeper understanding of the working.
* Understood a great deal about image processing and handling.
* Explored means to communication between two devices (in this case over socket connection).
* Researched a lot on GUI and graphics server (x11 server).
* Realised the effort that goes into building a custom image and the advantages of building one.
