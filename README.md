# Turtle Controller ROS2 Package 🐢

## Description : 
This is a simple ROS2 package to control the turtle in turtlesim.  
The program publishes linear and angular velocity messages to the /turtle1/cmd_vel topic to move the turtle.

## Requirements : 
- ROS2 (Humble or Foxy)
- Python 3
- geometry_msgs

## Usage :
1. Launch turtlesim :
```bash
ros2 run turtlesim turtlesim_node
```

2. In a new terminal, run the turtle controller :
```bash 
cd ~/ros2_ws
source install/setup.bash
ros2 run turtle_controller turtle_control
```

3. You will see the turtle moving in the turtlesim window.

## Notes : 
• After modifying turtle_control.py, rebuild the workspace : 
```bash 
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

• The turtle will automatically stop after 20 iterations.


## Author : 
Made by: Sura Abdullah Alkhuzaim
