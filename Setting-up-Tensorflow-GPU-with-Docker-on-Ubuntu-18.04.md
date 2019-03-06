# Running MaskRCNN in Docker on Ubuntu 18.04 with NVIDIA GPU
## Author: Nik Martelaro (nmartelaro@gmail.com)

This document provides instructions for setting up a docker image on and Ubuntu 18.04 machine with NVIDIA GPU to run MaskRCNN neural network computer vision recgonition.

### Install docker-ce (Docker Community Edition)
https://docs.docker.com/install/linux/docker-ce/ubuntu/

### Install nvidia-docker2
https://github.com/NVIDIA/nvidia-docker/wiki/Installation-(version-2.0)#prerequisites

#### Make sure that5 the user has permission to use docker
Run
```shell
sudo usermod -a -G docker $USER`
```
Then log out and log in to your user account.

Source: https://techoverflow.net/2017/03/01/solving-docker-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket/

### Install the tensorflow GPU Docker container


### Install opencv-python
#### Dependencies
`apt-get install libsm6 libxext6 libxrender1 libfontconfig1 libgtk2.0-dev`

`pip install opencv-python`

### Start the tensorflow image using the following
```shell
xhost local:root # nake sure that docker can connect to the host X11
sudo docker run -it \
    --net=host \ # pass through all the ports
    --volume="/tmp/.X11-unix:/tmp/.X11-unix" \ # connect X11
    --env="DISPLAY=unix$DISPLAY" \ # connect the display
    --volume="/home/nik/GitRepos/Mask_RCNN/:/media/Mask_RCNN" \ # mount the MaskRCNN code
    --volume="/mnt/DATA/IsNowAGoodTime/INAGT_clean:/media/INAGT_clean" \ # mount the data
    --runtime=nvidia nikmartelaro/mask-rcnn:latest bash # start the contained in bash
```

### Run MaskRCNN code
Once you are in the docker container, navigate to your code and run your MaskRCNN script using `python3`. Remember to put `QT_X11_NO_MITSHM=1` before the python3 command to ensure that the X11 window works correctly.

Example: `QT_X11_NO_MITSHM=1 python3 process_video_showvid.py`

### References
Running GUI apps in docker: https://blog.jessfraz.com/post/docker-containers-on-the-desktop/

Giving X11 permission to connect (run on host): https://github.com/jessfraz/dockerfiles/issues/4

Run GUI apps without X11 errors - add  QT_X11_NO_MITSHM=1 before your command: https://bbs.archlinux.org/viewtopic.php?id=187234