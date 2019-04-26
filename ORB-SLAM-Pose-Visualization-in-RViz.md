For now, use the **far left workstation**. The far right workstation does not have ORB-SLAM installed.

### Drone Setup
**Turn on Solo # 3** (numbers are in white label on bottom of quadcopters)

**Turn on Controller # 3** (numbers are in white label on front of controller)

**Wait for Solo and Controller to pair** (Controller screen should say "Searching for GPS" when they are paired. "Waiting for Solo" means they are not paired)

**Connect to Solo Wifi from Linux workstation**
  Network Name: `SoloLink_3`
  Password: `sololink`

Insert GoPro in camera holder on drone, turn on GoPro camera, plug in drone video cable to GoPro

### Video capture card setup
Plug in video capture card between Solo controller mini HDMI out and Linux workstation HDMI in

In new terminal on linux workstation, from home directory
`./cv_camera.sh`

### Check that things are working

**Launch rqt_gui,** a tool for monitoring ROS information
New terminal:
`rosrun rqt_gui rqt_gui`

### ORB-SLAM
In new terminal, home directory
`./ORB_SLAM2`

Window should appear showing ORB-SLAM video output.

./ORB_SLAM works as an alias for several commands. In case the above doesn't work:
`rosrun ORB_SLAM2 Mono ${ORB_SLAM2_DIR}/Vocabulary/ORBvoc.txt ${ORB_SLAM2_DIR}/Examples/Monocular/GoPro5-Drone-3-720p.yaml`

Move the drone slowly until ORB-SLAM initializes:

![screenshot from 2019-01-09 12-41-12](https://user-images.githubusercontent.com/28633482/50927322-3bfb5180-140c-11e9-9a21-885ee4319255.png)

### MAVROS (ROS communication with drone)
In a new terminal, home directory:
`source catkin_ws/devel_isolated/setup.bash`
`roslaunch mavros mavros_fakemocap.launch`

### Check things again
In topic monitor in rqt_gui, check `local_position/pose`. 

![screenshot from 2019-01-09 12-48-13](https://user-images.githubusercontent.com/28633482/50927527-e96e6500-140c-11e9-8cca-c9dfdaa18588.png)

### Visualization

Note that ORB-SLAM coordinate system and drone (IMU) coordinate system are currently not consistent. ORB-SLAM initializes its own coordinate system when the algorithm first gets a lock.

run rviz:
`rosrun rviz rviz`

**Display ORB-SLAM position estimate in Rviz**
In Rviz window:
"Add" (bottom left) --> "By topic" --> `/mavros` --> `/mocap` --> `/pose` --> "Pose"

Note that this is currently position estimate only. @Jim can add orientation info at some point.

![screenshot from 2019-01-09 12-54-14](https://user-images.githubusercontent.com/28633482/50929054-2ccad280-1411-11e9-8797-7d05890ae3a2.png)


**Display Drone pose estimate in Rviz**
In Rviz window:
"Add" (bottom left) --> "By topic" --> `local_position` --> `/pose` -- "Pose"
![screenshot from 2019-01-09 12-52-51](https://user-images.githubusercontent.com/28633482/50928037-57675c00-140e-11e9-959d-1511415c624c.png)


**Configure Rviz display**
Change arrows to axes:
![screenshot from 2019-01-09 13-00-02](https://user-images.githubusercontent.com/28633482/50928093-867dcd80-140e-11e9-8281-db150c71fab1.png)


