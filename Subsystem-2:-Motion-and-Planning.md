# Servoing Control and Collision Avoidance

Hi!

_This is Osmond, let me take you through the inverse kinematics, servoing control and other motion planning techniques explored in this project. In this page i will go through the inverse kinematic planner with collision detection, as well as a servoing controller to manually control the UR3e and the onrobot RG2 gripper._

Notes:

- All modules are able to run simultaneously

- Terminals will need these source commands to work: 

a) `source /opt/ros/humble/setup.bash` 

b) `source ~/ros2_ws/install/setup.bash`

## Dependencies
Onrobot2 description by tonydle: [github link](https://github.com/tonydle/OnRobot_ROS2_Description)

## Installation



## Running the Path planning using Inverse Kinematics.
1) In the first terminal, inside the ros2 workspace: Launch the moveit protocol for the robot.

       `ros2 launch ur_onrobot_control start_robot.launch.py   ur_type:=ur3e onrobot_type:=rg2   use_fake_hardware:=true launch_rviz:=false`

2) In another terminal, launch the rviz simulation.

       `ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py   ur_type:=ur3e onrobot_type:=rg2`

3) Within the src file inside the ros2_ws, lanuch the collision_tf file which allows for the robot to go to predetermined puzzle locations. The wall and 
   floor of the puzzle board as well as the UR3e's trolley should also be visualised here.

       `python3 collision_tf.py`

## Running servoing: user control of the UR3e and Onrobot RG2 gripper!

You may need to use this command for first use:

`sudo apt install ros-humble-controller-manager-msgs`

i) If running simultaneously with the Inverse Kinematics code, skip the next step.

ii) If not running simultaneously, run the same first 2 terminals as the Inverse Kinematics set up.

iii) Launch the keyboard bridge in a new terminal!

       `python3 keyboard_bridge.py`

iv) In another terminal, have this ready for if the robot gets locked out in a singularity:

       `python3 recovery.py`

Notes: 
wait for servo to activate before trying inputs.

