# XR/ROS Bridge, Puzzle Board Design, and Puzzle Solver
Hi! 

_I'm Dyandra, and I'm responsible for the VR to ROS communication bridge and design of the puzzle board and solving node(s).  
Let me take you through the specifics of this subsystem as well as how to launch and view this subsystem independent from the full system on your own machine._

***

## Subsystem Overview
The purpose of this subsystem is to provide the interface bridge between the VR robot (Unity) and the real robot, as well as the hardware puzzle board that the real robot will interact with. This is to be achieved primarily through using the ROS-TCP-Connector/Endpoint node that creates the bridge between Unity (VR) and ROS. 

## Integration
This subsystem sits at the integration of [Subsystem 2 (Motion and Planning)](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning) and [Subsystem 3 (Integration and Execution)](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-3:-Interaction-and-Execution) combining Servoing control for teleoperation from within the Unity/VR world. There is also an element of [Subsystem 1 (Perception and Mapping)](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-1:-Perception-and-Mapping) to enable real calibration of putting the puzzle board in the VR world and detecting puzzle states. 

## Table of Contents (jump to main sections)
- **[Dependencies](#dependencies)**
- **[Installation](#installation)**
- **[Running the system](#running-the-system)**
- **[Troubleshooting & FAQs](#troubleshooting--faqs)**

## Dependencies
### Hardware 
#### Puzzle Board:
- Arduino Uno/Mega (I used the Mega for more I/O pins, but an Uno will also have enough pins) 
- [4x3 Button Matrix](https://core-electronics.com.au/4x3-button-matrix-keypad.html?gad_source=1&gad_campaignid=17417005429&gclid=EAIaIQobChMIvYSOnPS0lAMVFopmAh29Hg7WEAQYAiABEgJazfD_BwE) 
- [8x8 LED Matrix Display Module (assembled with driver)](https://www.jaycar.com.au/duinotech-arduino-compatible-8-x-8-led-dot-matrix-display/p/XC4499?gad_source=1&gad_campaignid=23154998342&gclid=EAIaIQobChMI4oPN5vS0lAMVaZhmAh1h1RfrEAQYAiABEgKddvD_BwE)
- [4-digit 14 Segment Alphanumeric Display Module](https://www.jaycar.com.au/quad-14-segment-alphanumeric-display-module/p/XC3715)
- [2-axis Joystick](https://www.jaycar.com.au/arduino-compatible-x-and-y-axis-joystick-module/p/XC4422)
- [RGB-LED](https://www.jaycar.com.au/arduino-compatible-rgb-led-module/p/XC4428?gad_source=1&gad_campaignid=23154998342&gclid=EAIaIQobChMI4Y2xrPW0lAMVAolmAh2TjSOfEAQYASABEgJRMvD_BwE) (be mindful of the common cathode/anode differences in some models and connect them accordingly) 
- RFID reader/card (I used the [RC522](https://www.digikey.com.au/en/products/detail/sunfounder/CN0090/18668629?gclsrc=aw.ds&gad_source=1&gad_campaignid=22326148211&gclid=EAIaIQobChMIl9ijxfW0lAMVmZhmAh39NSE5EAQYAyABEgK0gfD_BwE) module) 
- Lots of Jumper Cables!! 
- Access to 3D printer, either through a Maker Hub or personally sourced, to print assembly/interface pieces 

#### Other Hardware:
- Access to a [UR3e](https://www.universal-robots.com/products/ur3e/) robotic arm (or use Polyscope/UR-OnRobot simulated hardware for control)
- VR headset and controllers (tested only on Meta Quest 2)

### Software (Links to below sections for installation)
This was built on and designed for ROS2 Humble and Unity 6.3, so, those versions will be your best chance at smoothly running this system. 
- [Unity 6.3](#unity-63), install Unity Hub and then Editor
- [ROS2 Humble](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html), if you do not already have it
- [UR ROS2 Driver](#ur-ros2-drivermoveit-packages), includes MoveIt and UR controller packages as well (latest version)
- [UR-OnRobot Repository](#ur_onrobot-repository) (which includes other dependencies included in its installation) 
- [ROS-TCP-Connector](#ROS-TCP-Connectorros-tcp-endpoint-for-ros2-main-ros2-branch), should be included in the Unity project packages manifest 
- [ROS-TCP-Endpoint for ros2](#ROS-TCP-Connectorros-tcp-endpoint-for-ros2-main-ros2-branch) ('main-ros2' branch) 
- [PlatformIO](#platformio-for-vscode-arduino-programming) for VSCode Arduino programming 
- Optional: [Polyscope URSim](#polyscope-ursim-docker) for simulated UR robot 

## Installation
### Hardware 
The hardware installation for this subsystem is the assembly of the physical puzzle board that the robot will be interfacing with.

You will also need to setup the UR3e robotic arm with [External URCaps](https://github.com/UniversalRobots/Universal_Robots_ExternalControl_URCap) and VR headset enabled for [Developer Mode](https://developers.meta.com/horizon/documentation/native/android/mobile-device-setup/#enable-developer-mode).
#### Puzzle Board Design:
You can 3D print the relevant pieces of the puzzle board to interface with the real robot (The STLs will be included in this repo).

Assembly of the puzzle board involves:
- Sourcing the [above](#hardware) hardware components (including the button matrix, led matrix, RGB LED, 14-segment display, joystick and RFID reader) 
- Printing the Aruco Marker blocks that serve as the "eggs", as well as their "nests" 
- Assembling electronics, wiring components to an Arduino, 
- and then flashing the puzzle sequencer node included in this repository: [main.cpp](https://github.com/Didi416/RoboticsStudio2_XRProject/blob/main/RS2_Puzzle_Board_Node/src/main.cpp)
- All assembly/schematics can be found [here](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Puzzle-Board-Schematics-Assembly).
***
### Software
Install the following software elements, including this current repository, ROS-TCP-Endpoint, and the UR-OnRobot Driver and MoveIt packages, as well as Unity, PlatformIO, and Polyscope URSim. 

#### Cloning this CIPHER repository: 
```bash
git clone https://github.com/Didi416/RoboticsStudio2_XRProject.git 
 ```
This will include all the relevant launch and config files for this subsystem. 

#### Unity 6.3 

Follow these instructions on the Unity website to install Unity Hub and then the Editor through the Hub. 

https://docs.unity.com/en-us/hub/install-hub-linux  

#### UR ROS2 Driver/MoveIt Packages 

These packages are necessary to include the control interface between ROS and the UR robot (UR3e in this case). You can follow the steps in [this repository](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble), but I will also outline them here:  

Install the driver repo through `sudo apt`: 

```bash 
sudo apt-get install ros-humble-ur 
``` 

If you need to setup the real robot, follow the instructions [here](https://docs.ros.org/en/ros2_packages/humble/api/ur_robot_driver/doc/installation/robot_setup.html#extract-calibration-information). Otherwise, if it is already setup for external control, you can skip to the calibration section to align the end effector positions: 

```bash 
ros2 launch ur_calibration calibration_correction.launch.py robot_ip:=<robot_ip> target_filename:="${HOME}/my_robot_calibration.yaml" 
``` 
Configurable parameters:

- `robot_ip` needs to be the IP address of the robot you want to calibrate, usually found under Settings --> Network on the robot’s teach pendant. 

- `target_filename` specifies the absolute path where you want to save the calibration result. 

To start the driver, simply run: 
```bash 
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=<ur_type> robot_ip:=<robot_ip> launch_rviz:=true 
``` 

And make sure to specify the `ur_type` (i.e. ur3e) and `robot_ip` (you can also change if you want RViz to open). 

#### UR_OnRobot repository 

[This repository](https://github.com/tonydle/UR_OnRobot_ROS2) is necessary for control of the OnRobot RG2 gripper is combination with the UR3e (specifically in relation to this project). The repository README includes comprehensive installation instructions including relevant dependencies, as well as viewing/controlling the UR-OnRobot URDF. 

<details>
<summary>Expand here to view installation steps</summary>

Navigate to your ROS2 workspace and clone the repository into the src directory:  
```bash 
git clone https://github.com/tonydle/UR_OnRobot_ROS2.git src/ur_onrobot 
``` 

Install git dependencies using vcs:  
```bash 
vcs import src --input src/ur_onrobot/required.repos --recursive 
``` 

Install libnet (for Modbus TCP/Serial):  
```bash 
sudo apt install libnet1-dev 
``` 

Let rosdep install ROS 2 dependencies:  
```bash 
rosdep install -y --from-paths src --ignore-src 
``` 

Build using colcon with symlink install:  
```bash
colcon build --symlink-install 
``` 

Source the workspace:  
```bash 
source install/setup.bash 
``` 
</details>

> [!IMPORTANT] 
> You MUST change the Servoing controller that is used by default (`forward_position_controller`) to the `forward_velocity_controller` in the `ur_onrobot/ur_onrobot_moveit_config/config/ ur_onrobot_servo.yaml` config file: 
> ```bash 
> command_out_topic: /forward_velocity_controller/commands 
> ```




#### ROS-TCP-Connector/ROS-TCP-Endpoint for ros2 ('main-ros2' branch): 

ROS-TCP-Connector is the Unity side of this bridge and will be included in the Unity project in this repository, so no need to install it yourself. These instructions are for installing the corresponding [ROS-TCP-Endpoint](https://github.com/Unity-Technologies/ROS-TCP-Endpoint) for the ROS side of the bridge: 
```bash
git clone -b main-ros2 https://github.com/Unity-Technologies/ROS-TCP-Endpoint.git 
```

> [!IMPORTANT]
> Upon cloning the ROS-TCP-Endpoint repository, it is necessary to replace the underscores (_) with single dashes (-) for both script-dir and install-scripts in the setup.cfg file: 
> ```python
> [develop] 
> script-dir=$base/lib/ros_tcp_endpoint 
> [install] 
> install-scripts=$base/lib/ros_tcp_endpoint 
> ```

changes to: 
```python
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
colcon build 
```

#### PlatformIO for VSCode Arduino programming 

<!-- Text Section: Commanded to be narrow and float left -->
  Use the Extensions tab in VSCode to install the PlatformIO IDE to interface with Arduino through VSCode:
<p align="center"><img src="media/PlatformIO.png" style="width: 50%; max-width: 100%;" /><br>
  <em>PlatformIO Extension in VSCode</em></p>


#### Polyscope URSim (Docker) 

This is a simulation of the software that runs on the real robot UR Teach Pendant, and will be pulled from a docker container. 

[Install Docker](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository): 
```bash 
# Add Docker's official GPG key: 
sudo apt update sudo apt install ca-certificates curl sudo install -m 0755 -d /etc/apt/keyrings sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc sudo chmod a+r /etc/apt/keyrings/docker.asc 

# Add the repository to Apt sources: 
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF Types: deb URIs: https://download.docker.com/linux/ubuntu Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") Components: stable Architectures: $(dpkg --print-architecture) Signed-By: /etc/apt/keyrings/docker.asc EOF 
sudo apt update 
``` 

Install latest version of Docker packages: 
```bash 
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin 
``` 

> [!Note] 
> After installation, verify that Docker is running: 
> 
> ```bash
> sudo systemctl status docker 
> ```
> If Docker is not running, start it manually: 
> 
> ```bash 
> sudo systemctl start docker 
> ``` 

Verify that the installation is successful by running the `hello-world` image: 

```bash 
sudo docker run hello-world 
``` 

Follow [these post-installation instructions](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user ) to run docker as a non-root user (without `sudo`). Then pull the URSim Docker image: 

```bash 
docker pull universalrobots/ursim_e-series 
``` 

Then to launch, run the helper script in terminal (specifies UR3e): 
```bash  
ros2 run ur_client_library start_ursim.sh -m ur3e 
``` 

And then go to http://192.168.56.101:6080/vnc.html to view the simulated UR robot.

## Running the system

For the full XR launch stack from VR headset/Unity, to the UR3e (Simulated/Real), run the following commands which will launch the UR ROS Driver, MoveIt Servo, and the ROS-TCP-Endpoint as well as activate the correct controllers and start the servoing node.

- **[With Gripper](#launch-commands-for-xr-teleoperation-default-with-gripper)**
- **[Without Gripper](#launch-commands-for-xr-teleoperation-no-gripper-uses-real-robot-and-polyscope)**

### Launch commands for XR Teleoperation (Default, with gripper)

This mode uses the `ur_onrobot` packages with the gripper attached in configuration. 

Run the `start_robot.launch.py` file to start the connection to the robot 

```bash
ros2 launch ur_onrobot_control start_robot.launch.py ur_type:=ur3e onrobot_type:=rg2 robot_ip:=<robot_ip>
``` 

> [!Note] 
> `robot_ip` must be set to the IP address of your robot (found in Settings-->Network) on the robot Teach Pendant, or, if using a simulated version, replace `robot_ip` with `use_fake_hardware:=true`.

Only **after running the driver** can you hit the play button on the teach pendant and start the “Control by <HOST_IP_ADDRESS>” option (otherwise connection will not be established). You don't need to enable Play if using the fake hardware.

> [!NOTE] 
> 'HOST_IP_ADDRESS' will be the IP Address you get from the wired ethernet connection to the real robot (check your computer network settings), otherwise.

You can then launch the full stack launch file, starting MoveIt, Servo and ROS-TCP-Endpoint, and switching the correct controllers for teleoperation: 

```bash 
# default `ros_tcp_host` 
ros2 launch rs2_xr_puzzle ur_onrobot_group.launch.py
``` 

Configurable launch arguments: 
- `ros_tcp_host`, (default: 127.0.0.1): Default Unity host IP that ROS-TCP-Endpoint listens on.', must be changed to the host computer IP when running on a VR headset

<a id="link-to-hostname"></a> 

> [!Note] 
> For using a VR headset, change ros_tcp_host by first opening the Unity project, and changing the "Unity --> Robotics --> ROS Settings" ROS Host IP Address to your ROS machine IP, which can be found using: 
> 
>```bash 
> hostname –I		# (typically the first IP address listed). 
> ``` 
> <p align="center"><img src="media/UnityROS_IP_Setting.png" width="80%"><br>
>  <em>Changing ROS IP Address Settings in Unity Editor</em></p>

Then you need to make sure that you update the launch parameters: 

```bash 
# updating robot_ip and ros_tcp_host e.g.
ros2 launch rs2_xr_puzzle ur_onrobot_group.launch.py ros_tcp_host:=<your_ros_host_machine_ip>
``` 

> [!IMPORTANT] 
> Regarding launching either Unity Editor or VR environment, there are two things to check depending on which system you’re running,  
> - Input Mode in the XR Twist Publisher Script attached to the XR Origin (XR Rig) GameObject and the  
> - OS IP Address under Robotics-->ROS Settings 
>
> | Configuration | Unity Editor | VR Headset |
> |---------------|--------------|-----------|
> | Input Mode | Simulated Controller | XR Headset |
> | ROS IP Address | 127.0.0.1 (default) | Host IP address (see [above](#link-to-hostname)) |
> | Action | Click the Play button at the top of the Editor to start the Game | Build and Run the Unity project (Android build) to the connected headset device |
> <p align="center"><img src="media/Unity_Build_Run.png" width="80%"><br>
> <em>Build and Run updates VR World to VR Headset after changing Input Mode and ROS Host IP</em></p>

As soon as the Game is started, in either Unity or VR headset, the ROS-TCP-Connection will be established, joint states will be read from and commands sent over to ROS. 

<p align="center"><img src="media/FullStack_RS2_Sim_version.gif" width="80%%"><br>
  <em>Full Stack Launch with Polyscope and Unity Editor</em></p>

### Launch commands for XR Teleoperation (No Gripper, uses real robot and Polyscope)

This mode is for use with the real robot and polyscope, but without gripper control.

> [!NOTE] 
> If using the Polyscope URSim, launch the helper script: 
> 
> ```bash 
> ros2 run ur_client_library start_ursim.sh -m ur3e 
> ``` 


Then (for both URSim and real robot), make sure the robot is powered on and started:
<p align="center"><img src="media/URSim_StartRobot.png" width="80%"><br><em>Starting URsim</em></p>

Then Exit and enable External Control in the Program tab:
<p align="center"><img src="media/URSim_ExtControl.png" width="80%"><br><em>Enable External Control</em></p>

Run the `ur_driver_modified.launch.py` file to start the connection to the robot 

```bash
ros2 launch rs2_ros2_unity_bridge ur_driver_modified.launch.py ur_type:=ur3e robot_ip:=<robot_ip> launch_rviz:=true 
``` 

> [!Note] 
> `robot_ip` must be set to the IP address of your robot (found in Settings-->Network) on the robot Teach Pendant. 

Only **after running the driver** can you hit the play button on the teach pendant/URSim and start the “Control by <HOST_IP_ADDRESS>” option (otherwise connection will not be established).

> [!NOTE] 
> 'HOST_IP_ADDRESS' will be the IP Address you get from the wired ethernet connection to the real robot (check your computer network settings), otherwise, with URSim, it will be just 192.168.56.1.

You can then launch the full stack launch file, starting MoveIt, Servo and ROS-TCP-Endpoint, and switching the correct controllers for teleoperation: 

```bash 
# default `robot_ip` and `ros_tcp_host` 
ros2 launch rs2_ros2_unity_bridge xr_full_stack.launch.py 
``` 

Configurable launch arguments: 
- `robot_ip` (default: 192.168.56.101): Default URSim, can be change to real robot IP 
- `ros_tcp_host`, (default: 127.0.0.1): Default Unity host IP that ROS-TCP-Endpoint listens on.', must be changed to the host computer IP when running on a VR headset 

<a id="link-to-hostname"></a> 

> [!Note] 
> For using a VR headset, change ros_tcp_host by first opening the Unity project, and changing the "Unity --> Robotics --> ROS Settings" ROS Host IP Address to your ROS machine IP, which can be found using: 
> 
>```bash 
> hostname –I		# (typically the first IP address listed). 
> ``` 
> <p align="center"><img src="media/UnityROS_IP_Setting.png" width="80%"><br>
>  <em>Changing ROS IP Address Settings in Unity Editor</em></p>

Then you need to make sure that you update the launch parameters: 

```bash 
# updating robot_ip and ros_tcp_host 
ros2 launch rs2_ros2_unity_bridge xr_full_stack.launch.py robot_ip:=<your_robot_ip> ros_tcp_host:=<your_ros_host_machine_ip> 
``` 

> [!IMPORTANT] 
> Regarding launching either Unity Editor or VR environment, there are two things to check depending on which system you’re running,  
> - Input Mode in the XR Twist Publisher Script attached to the XR Origin (XR Rig) GameObject and the  
> - OS IP Address under Robotics-->ROS Settings 
>
> | Configuration | Unity Editor | VR Headset |
> |---------------|--------------|-----------|
> | Input Mode | Simulated Controller | XR Headset |
> | ROS IP Address | 127.0.0.1 (default) | Host IP address (see [above](#link-to-hostname)) |
> | Action | Click the Play button at the top of the Editor to start the Game | Build and Run the Unity project (Android build) to the connected headset device |
> <p align="center"><img src="media/Unity_Build_Run.png" width="80%"><br>
> <em>Build and Run updates VR World to VR Headset after changing Input Mode and ROS Host IP</em></p>

As soon as the Game is started, in either Unity or VR headset, the ROS-TCP-Connection will be established, joint states will be read from and commands sent over to ROS. 

<p align="center"><img src="media/FullStack_RS2_Sim_version.gif" width="80%%"><br>
  <em>Full Stack Launch with Polyscope and Unity Editor</em></p>


## Troubleshooting & FAQs

- **Robot not moving in VR/Unity Editor? Ensure that:**
  - You started the `ur_driver_modified`/`ur_onrobot_control` launch file prior to starting External Control
  - You have started the External Control via the Teach Pendant
  - No errors have popped up throughout the `xr_full_stack`/`ur_onrobot_group` launch (restart the launch file if there are errors)
  - The ROS-TCP-Endpoint node can crash if VR world is reloaded occasionally, so simply restart the `xr_full_stack`/`ur_onrobot_group` launch.
  - If using the Unity Editor GUI, ensure that you have hit the Play button at the top
  - Recheck that you [updated the correct ROS IP Address in Unity](#link-to-hostname) before loading the program to the VR headset
  - Check that the Input Mode is the correct one for the platform you're using.
- This was designed on ROS2 Humble and Unity 6.3, hence if you are not using these systems, there may be compatibility errors (more info to come)
- If rendering issues, try deleting the Library folder in the project, Unity will regenerate it upon compiling.
- If you can't get a connection between the VR headset and ROS Machine, check that both devices are on the same subnet (i.e. both need to be on 172.19..., not one of 172.19... and the other on 172.20..., which often occurs when one is connected to a different WiFi)