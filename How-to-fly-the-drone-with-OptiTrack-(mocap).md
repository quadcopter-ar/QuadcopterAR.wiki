## Scripts
Check if scripts exist in 'scripts' folder (`catkin_ws/src/ardupilot_gazebo/scripts`)
* unity_comm.py
* mode_takeoff.py
* mode_land.py
* demo_solo_control.py

## Launch File
Check if the file exists in 'scripts' folder (`catkin_ws/src/ardupilot_gazebo/launch`)
* vrpn_mocap.launch  

The launch file will run the following script, make sure it exists
* vrpn_mocap.py  

Make sure the following ROS packages are installed
* mavros
* vrpn_client_ros

## Usage
### Test Setup
1. Put drone on the center of the ground, tie the drone up with some weights more than 5 lbs
2. Make sure the position readings in OptiTrack software is close to (0, 0, 0)
3. Adjust the orientation of the drone (camera facing the white board (the direction of positive x))
4. Make sure the (Euler) orientation readings in OptiTrack software is close to (0, 0, 0)
5. Start up solo controller (make sure it is not charging) and the drone
6. Wait until the controller shows `Searching for GPS`

### Initialize External GPS
1. Plug in the Ethernet cable from the OptiTrack console PC
2. Use customized connection profile (Address=192.168.0.21, Netmask=24, Gateway=192.168.0.1)
3. Ping 192.168.0.20 to check the connection
4. Run `roslaunch ardupilot_gazebo vrpn_mocap.launch`
5. Check if the controller shows the drone is ready to takeoff

### Pretest
1. Run `rosrun ardupilot_gazebo demo_solo_control.py`
2. See if the drone completes the flight test safely