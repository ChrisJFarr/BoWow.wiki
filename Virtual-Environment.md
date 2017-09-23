## Create virtual environment that simulates the real environment for Agent training

### Robot inputs from environment
* Camera feed -> target detection, obstacle detection, object detection, object measurement

### Robot/Agent actions
* Robot chassis: Spin left, spin right, forward, backward, left, right
* Robot camera: pan left/right, tilt up/down

### Agent reward policy
* Maximize "recording" time (dog in camera view)
* Minimize dog stress

### Robot Environment Description
* 2D environment with 3D properties such as surface height
* Dog moves around environment randomly
* Dog runs away from robot if within x pixels
* Objects in World: Robot, Dog, Obstacles

# Robot Class

## Robot Methods:
* spin_left: right motors forward, left motors backward
* spin_right: left motors forward, right motors backward
* drive_straight: all motors forward evenly
* drive_backward: all motors backward evenly
* turn_left: all motors forward, left motors slowed
* turn_right: all motors forward, right motors slowed
* pan_left: move pan servo left 1 degree
* pan_right: move pan servo right 1 degree
* tilt_up: move tilt servo up 1 degree
* tilt_down: move tilt servo down 1 degree
* record_dog: time_recorded += 1

## Robot Functions:
* dog_visible: returns boolean, true if dog in direct line of robot camera
* dog_proximity: returns distance to dog
* robot_moving: boolean, true if any robot movement methods are active except record_dog

## Robot Variables
* time_recorded: int

# Dog Class

## Dog Methods:
* manage_stress: if robot_visible and robot_moving +1 if within x feet, +3 if within x - 5 feet, if t time since no activity then -1
* dog_flee: dog moves away from robot to minimum stress_level * 5 feet, stress_level += 5

## Dog Functions:
* robot_visible: returns boolean, true if robot is in direct line of sight of dog
* robot_proximity: returns distance to robot

## Dog Variables
* stress_level: range(0, 10)
* stress_activity: int, time since last stress activity