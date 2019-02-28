## Installation List
### Ubuntu 16.04 LTS
[Installation](https://www.ubuntu.com/download/alternative-downloads)
### ROS (kinetic)  
[Installation](http://wiki.ros.org/kinetic/Installation/Ubuntu)  
### SITL Simulator  
[Document](http://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html)  
[Source from RMackay9](https://github.com/rmackay9/rmackay9-ardupilot)  
[Source from Ardupilot](https://github.com/ArduPilot/ardupilot)  
[Installation Instruction](http://ardupilot.org/dev/docs/setting-up-sitl-on-linux.html)
### MAVProxy  
We are using MavProxy 1.5.7  
So please run `pip install mavproxy==1.5.7` to install MavProxy  
[Document](https://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html)
### MAVROS
[Instruction](https://dev.px4.io/en/ros/mavros_installation.html)
### Gazebo 
[Instruction](https://dev.px4.io/en/setup/dev_env_linux.html#gazebo-with-ros)
### Ardupilot Gazebo
[Source from Vince Kurtz](https://github.com/vincekurtz/ardupilot_gazebo)  
[Instruction](http://ardupilot.org/dev/docs/using-gazebo-simulator-with-sitl.html)  


## Quadcopter Control Document
To simulate no gps availability to mimic our project conditions, set the SIM_GPS_DISABLE parameter to 1. (Can be done using param set SIM_GPS_DISABLE 1 in the MAVProxy shell, or probably using QGroundControl)
Disable all pre-arm checks in QGC
> param set ATC_RAT_RLL_D 0.000100
Set COMPASS_USE1, 2, 3 = 0
FS_EKF_THRESH = 1
Found these on the forums ( AHRS_EKF_TYPE 2 EKF2_ENABLE 1 EKF3_ENABLE 0 GPS_TYPE 0 EK2_GPS_TYPE 3 COMPASS_USE 0 VISO_TYPE 0)