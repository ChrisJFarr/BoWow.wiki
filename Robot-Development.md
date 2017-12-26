## Robot Development Steps

1. [[Camera Control|https://github.com/ChrisJFarr/BoWow/tree/master/python_app/mouse_control]]
* Developed mouse control of camera pan/tilt without video feed on windows
2. [[Robot Drive|https://github.com/ChrisJFarr/BoWow/tree/master/python_app/robot_drive/first_drive_program]]
* Developed keyboard control of robot on windows, then on linux (Raspberry Pi)
* Robot can move forward, backward, spin left, spin right, turn left while driving, and turn left while driving
* Only one speed, currently near max speed
3. (In progress) Drive Functions
* Standardizing movement of robot to a finite set of functions
* Rotate: int input for degrees to turn
* Drive: boolean forward input for direction and int distance for inches to drive