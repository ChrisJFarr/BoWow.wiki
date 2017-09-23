# Create environment that simulates the real environment

# Create two environments:
# One for moving across ground, another for tilting camera up and down
# Can these work at the same time in order to train agent in simulated environment?
# Instead of two, add dimension by simply requiring robot to tilt camera if
# dog on couch, bed, chair, etc. And have a view high, view low robot variable
# If within certain proximity, robot must tilt to view on top
# Basically, figure out how to incorporate tilt/high/low in the 2D world

# Moving Environment
# Objectives:
# Maximize time with dog in view "recording" time
# Minimize moves required to keep dog in view, minimize noise
# Maximize distance between robot and dog
# Robot must avoid obstacles
# Minimize dog stress

# World Description
# Flat world
# Dog moves around environment randomly
# Dog runs away from robot if within x pixels
# Objects: Robot, Dog, Obstacles
# World functions:
# recording_dog

# World Variables

# Robot Methods:
# Spin left
# Spin right
# Drive straight
# Drive backward
# Turn left
# Turn right
# Camera pan left
# Camera pan right

# Robot Functions:
# dog_visible: returns boolean, true if dog in direct line of robot camera
# robot_moving: boolean, true if any robot movement methods are active
# dog_proximity: returns distance to dog

# Robot Reward/Penalty Methods/Function/Variables

# Dog Methods:
# manage_stress: if robot_visible and robot_moving +1 if within 10 feet, +3 if within 5 feet, if 60 minutes since no
# activity then -1
# dog_flee: use stress_level to determine new distance from robot and sensitivity to robot proximity, stress_level + 5

# Dog Functions:
# robot_visible: returns boolean, true if robot is in direct line of sight of dog
# robot_proximity: returns distance to robot

# Dog Variables
# stress_level: range(0, 10)
# stress_activity: int, time since last stress activity