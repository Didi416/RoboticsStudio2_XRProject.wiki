# XR/ROS Bridge, Puzzle Board Design, and Puzzle Solver
Hi! 

_I'm Dyandra, and I'm responsible for the VR to ROS communication bridge and design of the puzzle board and solving node(s).  
Let me take you through the specifics of this subsystem as well as how to launch and view this subsystem independent from the full system on your own machine._

***

## Subsystem Overview
The purpose of this subsystem is to provide the interface bridge between the VR robot (Unity) and the real robot, as well as the hardware puzzle board that the real robot will interact with. This is to be achieved primarily through using the ROS-TCP-Connection/Endpoint node that creates the bridge between Unity (VR) and ROS.

## Dependencies
* Hardware (parts list or Bill of Materials)
* Computing Specs (if relevant)
* Software (additional libraries that are not included in the installation steps, ROS version, MATLAB, etc.)
  - [Unity 6.3](https://docs.unity.com/en-us/hub/install-hub-linux#install-a-beta-version-of-the-unity-hub-on-linux), install Unity Hub and then Editor
  - [UR ROS2 Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble), includes MoveIt and UR controller packages as well
  - [UR-OnRobot Repository](https://github.com/tonydle/UR_OnRobot_ROS2) (which includes other dependencies included in it's installation)
  - [ROS-TCP-Connection](https://github.com/Unity-Technologies/ROS-TCP-Connector), should be included in the Unity project
  - [ROS-TCP-Endpoint](https://github.com/Unity-Technologies/ROS-TCP-Endpoint/tree/main-ros2) for ros2 ('main-ros2' branch)
***
- This was built on and designed for ROS2 Humble and Unity 6.3, though it should work on other Ubuntu and Unity variants (within reason).
- (add BOM for Puzzle board)

## Installation
### Hardware 
The hardware installation for this subsystem is the assembly of the physical puzzle board that the robot will be interfacing with.
#### Puzzle Board Design:
You can 3D print the relevant pieces of the puzzle board to interface with the real robot (The STLs will be included in this repo)
Assembly of the puzzle board involves:
* Sourcing the [Button Matrix](https://core-electronics.com.au/4x3-button-matrix-keypad.html?gad_source=1&gad_campaignid=17417005429&gbraid=0AAAAADlEpP5EP-Gv8I8PibcfL04IbTW3O&gclid=CjwKCAjwzevPBhBaEiwAplAxvqQJZRCaCGGjlrZ7noECmE68VXZKvlzzhEY9aqjXwx7WMv5R_jbY6RoC1gcQAvD_BwE), [Joystick](https://www.jaycar.com.au/arduino-compatible-x-and-y-axis-joystick-module/p/XC4422?srsltid=AfmBOoqhJpq5a2VnC9lyBh5nczzQnWR0AIVWasXOx2qiiqkUHHSBK_LANpY), and [LED Matrix] (https://www.jaycar.com.au/red-8x8-led-matrix/p/ZD1802?srsltid=AfmBOooeFzRw3GJDUgcD0t2eTALJz_MZ2CcOt-wEglQasK6WP0Oj4ZwUrlw)
* Printing the Aruco Marker blocks that serve as the "eggs", as well as their "nests"
* Assembling electronics, which includes the button matrix and joystick wired to an Arduino,
* and then flashing the puzzle sequencer node included in this repository:
```
(add node name here)
```
* All assembly/schematics can be found [here](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Puzzle-Board-Schematics-Assembly).
***
### Software
Install the following software elements, including this current repository, ROS-TCP-Endpoint, and the UR-OnRobot Driver and Moveit packages.
#### Clone this CIPHER repository:
```bash
git clone https://github.com/Didi416/RoboticsStudio2_XRProject.git
```
This will include all the relevant launch and config files for this subsystem (and the whole integration of course).
#### [ROS-TCP-Endpoint](https://github.com/Unity-Technologies/ROS-TCP-Endpoint/tree/main-ros2) for ros2 ('main-ros2' branch):
```bash
git clone -b main-ros2 https://github.com/Unity-Technologies/ROS-TCP-Endpoint.git
```
> [!Note]
> Upon cloning the ROS-TCP-Endpoint repository, it is necessary to replace the underscores (_) with single dashes (-) for both `script-dir` and `install-scripts` in the ``setup.cfg`` file:

```bash
[develop]
script-dir=$base/lib/ros_tcp_endpoint
[install]
install-scripts=$base/lib/ros_tcp_endpoint
```
changes to:
```bash
[develop]
script_dir=$base/lib/ros_tcp_endpoint
[install]
install_scripts=$base/lib/ros_tcp_endpoint
```
Then source and build from within your ROS workspace:
```bash
source install/setup.bash
# or add to automatically source
echo "source ~/ros_ws/install/setup.bash" >> ~/.bashrc
```
```bash
colcon build
```
#### [UR_OnRobot](https://github.com/tonydle/UR_OnRobot_ROS2) repository 
This repository is necessary for control of the OnRobot RG2 gripper is combination with the UR3e (in relation to this project).
```bash
git clone https://github.com/tonydle/UR_OnRobot_ROS2.git
```
## Running the system
* Launch command / GUI
* Expected outcome (with screenshots, pictures)
## Subsystem specifics
* Purpose
* Key topics / services / files / nodes
* Inputs and outputs
* How to run or test the subsystem independently
* Configurable settings or important parameters
* Known limitations or assumptions
* Troubleshooting & FAQs