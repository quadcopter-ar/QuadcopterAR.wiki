## Installation

```sh
sudo apt-get install 
```

## Run Basic Simulation

Run sim_vehicle.py

```sh
sim_vehicle.py -v ArduCopter -f gazebo-iris  -m --mav10 -I0 --add-param-file="$(rospack find ardupilot_gazebo)/sitl_parameters/gps.parm"
```

Or simply 

```sh
sim_vehicle.py -v ArduCopter -f gazebo-iris  -m --mav10 -I0
```

Then run gazebo

```sh
roslaunch ardupilot_gazebo iris_world.launch 
```

Wait till the terminal of sim_vehicle.py show (if GPS is not yet disabled)
```
APM: EKF2 IMU0 is using GPS
APM: EKF2 IMU1 is using GPS
```

## Local Joystick Control

Run joy node
```
rosrun joy joy_node
```

Then run mavteleop
```
rosrun ardupilot_gazebo mavteleop
```

Wait till mapping info is popping up.

Press START to takeoff, and BACK to land. (Please keep pressing for at least 1 sec)

## Unity Communication

Run unity_comm.py

```
rosrun ardupilot_gazebo unity_comm.py
```

Wait till it says pose is subscribed.

(In case of restarting the script, please close terminal and wait for at least 3 min before restarting)

### Integrated Oculus Rift Joystick Control

If using unity, DO NOT use local controller and mavteleop.

#### About Waypoint (for collision detection development)

Waypoint Pose can be obtained by calling `GetWayPointPosition()` and `GetWayPointOrientation()` two functions.

Or you can use variable `wp_pos` and `wp_ori` to get the values when `UseROS` is checked in config.



## Stream Rate

Stream rate has been increased in `unity_comm.py` to 15 Hz.

To further reduce blinking effects in game, you can increase stream rate for a while by using the following command

```sh
rosrun mavros mavsys rate --all 30
```
