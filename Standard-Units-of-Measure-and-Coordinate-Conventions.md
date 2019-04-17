# Units
## Base Units
|Quantity|Unit in Unity|Unit in ROS|
|---|---|---|
|length|meter|meter|
|mass|kilogram|kilogram|
|time|second|second|

## Base Units
|Quantity|Unit in Unity|Unit in ROS|
|---|---|---|
|angle|degree|radian|

# Coordinate Frame Conventions
## Axis Orientation
### Geographic location
|Axe|Unity|ROS|
|---|---|---|
|x|east|east|
|y|up|north|
|z|north|up|
### In relation to a body
|Axe|Unity|ROS|
|---|---|---|
|x||forward|
|y||left|
|z||up|
## Rotation Representation
### Quaternion
### Rotation Matrix
|Rotation|Axe in Unity|Axe in Gazebo ROS|Axe in Solo|
|---|---|---|---|
|roll|Z|X||
|pitch|X|Y||
|yaw|-Y|Z||

PS: ROS has clockwise rotation and Unity has anticlockwise rotation. (conversion already done in table)