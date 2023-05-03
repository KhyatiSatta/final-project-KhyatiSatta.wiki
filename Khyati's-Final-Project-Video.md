# Overview
This page provide's an overview of Khyati Satta's contribution to the AESD Final Project - MotionSense.

# Video Outline
The demo video can be found [here](https://youtu.be/_bEbf-pPmsI).

The video demonstrates:
* Project Overview
* USB Camera driver
* GStreamer pipeline setup
* Full project functional demonstration.

## Challenges
Various challenges I encountered as part of this project were:
* Starting with the camera driver, I had some difficulty finding the right parameters for the v4l2 APIs and modifying Prof. Sam Siewart's code from RTES to suit the need of our application.
*  After being able to successfully run the camera driver, I was in charge of constructing the GStreamer pipeline which was a steep learning curve.
* The GStreamer wiki page that is currently present did not work for me as the x264enc package wasn't present in the Yocto image. After a few days of debugging and Dan's help, we figured that syntax for adding the package was deprecated and on replacing the package was successfully installed.
* Post that, when I tried to follow the instructions on the wiki page for setting up the pipeline, the pipeline wasn't working without giving any error. After extensive research, I found another way of encoding which is faster, aka JPEG encoding, which did the job.

## Lessons Learned
The lessons learned from this project are:
* Customising Linux images for hardware targets.
* Learnt about creating and editing recipes.
* Learnt about the V4L2 library 
* Learnt about the GStreamer pipeline
* Eventually, the camera driver that I developed was not used in the project since GStreamer does it for us. I learned to research the utility better (in this case GStreamer) to save efforts in developing the same thing twice.

