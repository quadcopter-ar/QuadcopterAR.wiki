## Installation

## Start ORB SLAM

Connect video capture card with the controller using mini HDMI cable
Turn on the drone and the controller

```
~/cv_camera.sh
```

Then ask Ming

## External Localization

### Initialization

Run apm.launch to connect to the drone via ROS

```
roslaunch mavros apm.launch
```

Then run mocap.launch to feed SLAM result to drone

```
roslaunch 
```

