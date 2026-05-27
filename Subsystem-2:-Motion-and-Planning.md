# Servoing Control and Collision Avoidance

Hi!

_This is Osmond, let me take you through the inverse kinematics, servoing control and other motion planning techniques explored in this project. In this page, I will go through the inverse kinematic planner with collision detection, as well as a servoing controller to manually control the UR3e and the onrobot RG2 gripper._

## Subsystem overview
A hybrid ROS 2 manipulation stack designed for the UR3e collaborative robot. This subsystem solves complex physical tasks by blending precise, automated insertions with safe, real-time Cartesian teleoperation—all governed by strict, mathematically enforced collision boundaries.

## Integration with the whole system
- The recovery system is to run alongside other components of C.I.P.H.E.R
- The servo logic has been adapted and implemented by Dyandra in [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS))

- The Inverse Kinematics system works alongside [Subsystem 3](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-3:-Interaction-and-Execution) and [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)). Follow the set up instructions from [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)) and follow the instructions below on how to run puzzle_task.py

##  Key Features
Real-Time Collision Avoidance: Active boundary enforcement prevents the arm from intersecting with the puzzle board or floor, instantly halting the motors and overriding human input to prevent damage.

Cartesian "Drone" Teleoperation: Drive the end-effector seamlessly through X, Y, and Z space using a standard keyboard or gamepad, powered by MoveIt Servo's rapid Inverse Kinematics engine.

Automated Straight-Line Insertions: Dedicated Cartesian path-planning scripts that guarantee perfectly straight, singularity-free approaches for delicate puzzle-piece placement.

Dynamic Controller Hot-Swapping: A flexible backend that toggles the UR3e's "brain" between static, pre-planned trajectory execution and live-streaming velocity control on the fly.

Hardware-Agnostic Simulation: Fully integrated with the Universal Robots use_fake_hardware interface, allowing the entire software stack to be tested safely without physical equipment.


## Key Topics, Services, Files, and Nodes
This project relies on a distributed ROS 2 architecture where custom Python scripts communicate with the official Universal Robots and MoveIt 2 backends.

### Core Nodes
* ur_robot_driver / ur_control: The hardware interface node. It bridges our ROS 2 commands to the UR3e (running in use_fake_hardware mode for simulation).

* moveit_servo (servo_node): The real-time Inverse Kinematics engine. It bypasses traditional trajectory planning to allow for instant, drone-like Cartesian control of the arm.

* Custom Bridge Nodes (keyboard_bridge.py): The primary user-facing nodes. They capture raw human inputs and translate them into timestamped Cartesian velocity commands.


## Dependencies and Requirements
* Please install Onrobot2 package by our amazing tonydle: [Tony's github repository](https://github.com/tonydle/UR_OnRobot_ROS2)
* The system is designed for ROS2 Humble on Ubuntu 22.04
* Also install the UR robot drivers and moveit packages featured in the installation section below.
* Optional: If you want to run just the Inverse-Kinematics code with the unity system locally, please read the unity specifications from [here](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-3:-Interaction-and-Execution)

## Installation

Below includes all the apt packages needed in one command.
Note: If you are already running the Subsystem 4 code, the packages needed here, will already be installed :)

### Update package lists
`sudo apt update`

### Install all core drivers, MoveIt tools, and teleop nodes for ROS 2 Humble
` sudo apt install -y \
  ros-humble-ur \
  ros-humble-ur-robot-driver \
  ros-humble-moveit-servo \
  ros-humble-ros2controlcli \
  ros-humble-teleop-twist-keyboard \
  ros-humble-rqt-joint-trajectory-controller`

### Optional.
>[!TIP]
>You can install a software called [Terminator](https://innovativeinnovation.github.io/ubuntu-setup/terminals/terminator.html) that allows you to easily open and split the terminal into sections to make it easier to visualise the nodes in one place


---

## Inputs and Outputs
The system operates by converting raw human intent or static coordinates into complex, collision-aware motor actuations.

### System Inputs
**Live Teleoperation Commands:** * Keyboard: Raw keystrokes (W/A/S/D/R/F) captured directly via the tty/termios Python libraries.

**Spatial Data (TF2):** Real-time spatial coordinates queried from the tf_buffer, specifically reading where the end-effector is currently hovering before initiating a straight-line Cartesian push.

**Environment Geometry:** Hardcoded dimensional boundaries (e.g., the 0.45m puzzle board and the floor collision boxes) are injected into the MoveIt Planning Scene at startup.

### System Outputs
**Cartesian Velocities (TwistStamped):** The translated output from the bridge scripts. These are localised to the 'base_link' frame and capped at safe operating speeds (e.g., 0.05 m/s) to prevent violent hardware snapping.

**Joint Position Streams:** The final mathematical output generated by the MoveIt Servo IK solver. These rapid-fire joint angles are streamed directly to the active forward_position_controller to move the 6 motors of the UR3e physically.

**Safety Interrupts:** If a velocity input commands the robot to intersect with the defined puzzle board or floor geometry, MoveIt outputs an internal 0.0 path fraction or a Status 3 code, instantly overriding the human input and halting the motors.

>[!NOTE]
>## Notes for running the nodes
>
>- All modules can run simultaneously
>
>- Terminals will need these source commands to work: 
>
> 
>a) `source /opt/ros/humble/setup.bash` 
>
>b) `source ~/ros2_ws/install/setup.bash`

---

## Running the Path planning using Inverse Kinematics.

1) In the first terminal, inside the ros2 workspace: Launch the moveit protocol for the robot.

       `ros2 launch ur_onrobot_control start_robot.launch.py   ur_type:=ur3e onrobot_type:=rg2   use_fake_hardware:=true launch_rviz:=false`

2) In another terminal, launch the rviz simulation.

       `ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py   ur_type:=ur3e onrobot_type:=rg2`

3) Within the src file inside the ros2_ws, lanuch the puzzle_task file which allows for the robot to go to predetermined puzzle locations. The wall and 
   floor of the puzzle board as well as the UR3e's trolley should also be visualised here.

       `python3 puzzle_task.py`

>[!NOTE]
>5. If running with the Unity system: Replace the 'server.py' file inside your ROS_TCP installation folder with the one inside the inverse kinematics folder.
> 
>6. Then, open a forth terminal and run:
>
>       `ros2 run ros_tcp_endpoint default_server_endpoint   --ros-args -p ROS_IP:=<your ROS-TCP-IP>`
>
> _For our purposes, the IP is 127.0.0.1_
>
>


### Expected outcome.

#### Running it on its own:

You should now be able to see a window with a simulation environment of the UR3e robot, the Green objects represent the puzzle wall and table set up that we plan to use.

Within the last terminal window, you should be able to pick 1 of a few points to navigate to.
<p align="center">
<img width="720" height="500" alt="puzzle task ss" src="https://github.com/user-attachments/assets/0f56e2c7-1224-44d3-814c-242ddf8b262f" />
</p>

---

#### If running alongside the Unity subsystem:

If used alongside [Subsystem 3](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-3:-Interaction-and-Execution) and [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)) expect to be able to click on the puzzleboard GUI to get the UR3e to go to the desired point!

>[!TIP]
> Please read the instructions from [Subsystem 3](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-3:-Interaction-and-Execution) and [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)) to learn how to move about in the virtual world first!

<p align="center">
<img width="720" height="500" alt="ezgif-77479c15d33fac6b" src="https://github.com/user-attachments/assets/55a54e60-bc67-469d-bc8a-991ed63e650f" />
</p>

---


## Running servoing: user control of the UR3e and Onrobot RG2 gripper!

You may need to use this command for first use:

       `sudo apt install ros-humble-controller-manager-msgs`

i) If running simultaneously with the Inverse Kinematics code, skip the next step.

ii) If not running simultaneously, run the same first 2 terminals as the Inverse Kinematics set up.

iii) Launch the keyboard bridge in a new terminal!

       `python3 keyboard_bridge.py`

iv) In another terminal, have this ready in case the robot gets locked out in a singularity:

       `python3 recovery.py`

>[!TIP]
Wait for the servo node to activate before trying inputs, or it will keep telling you to wait!

### Expected Outcome.
Within the third terminal, you should be able to control the robot using the keyboard, the SPACE key will allow you to switch between moving the robot in Rviz and or using the Inverse Kinenmatics code and the keyboard. 

<p align="center">
<img width="1280" height="720" alt="servo" src="https://github.com/user-attachments/assets/ce5c3598-3186-41a6-b354-c30908264da3" />
</p>

---

## Known Limitations:
- There is the possibility with the servoing code that you get close to a singularity, it will lock out on you, hence the need for the recovery script.
- For some reason when  using ctrl+C to end either the  keyboard bridge or collision nodes will freeze the terminal and you will need to open a new one. (using q to quit each of thoseprograms however does not impact this)
