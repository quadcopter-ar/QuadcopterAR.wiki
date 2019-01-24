## Installation

## Start ORB SLAM

Connect video capture card with the controller using mini HDMI cable
Turn on the drone and the controller

```
~/cv_camera.sh
```

Then ask Min

## External Localization

### Initialization

```
source ~/catkin_ws/devel_isolated/setup.bash
```


Run apm.launch to connect to the drone via ROS

```
roslaunch mavros solo_apm.launch
```

Then run mocap.launch to feed SLAM result to drone

```
roslaunch mavros mavros_fakemocap.launch
```