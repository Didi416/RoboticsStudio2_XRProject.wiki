# XR/ROS Bridge, Puzzle Board Design, and Puzzle Solver
Hi! 

_I'm Dyandra, and I'm responsible for the VR to ROS communication bridge and design of the puzzle board and solving node(s).  
Let me take you through the specifics of this subsystem as well as how to launch and view this subsystem independent from the full system on your own machine._

***

## Subsystem Overview
* One to two sentences describing its purpose
* Key features / subsystem list
## Dependencies
* Hardware (parts list or Bill of Materials)
* Computing Specs (if relevant)
* Software (additional libraries that are not included in the installation steps, ROS version, MATLAB, etc.)
## Installation
### Hardware 
The hardware installation process primarily involves the puzzle board assembly:
  * Puzzle Board Design:
    * You can 3D print the puzzle board to interface with the real robot (The STLs will be included in this repo)
    * Assembly of the puzzle board involves p
      * Printing the Slider Maze, 
      * Sourcing the [button matrix](https://core-electronics.com.au/4x3-button-matrix-keypad.html?gad_source=1&gad_campaignid=17417005429&gbraid=0AAAAADlEpP5EP-Gv8I8PibcfL04IbTW3O&gclid=CjwKCAjwzevPBhBaEiwAplAxvqQJZRCaCGGjlrZ7noECmE68VXZKvlzzhEY9aqjXwx7WMv5R_jbY6RoC1gcQAvD_BwE), 
      * Printing the Aruco Marker blocks that serve as the "eggs" and their "nests"

### Software
Install the following software elements, including ROS-TCP-Endpoint (step-by-step commands: git clone, rosdep, build, etc.)
  * ROS-TCP-Endpoint for ros2 ('main-ros2' branch):

```
git clone -b main-ros2 https://github.com/Unity-Technologies/ROS-TCP-Endpoint.git
```

Upon cloning the endpoint repository, it is necessary to replace the following lines in the setup.cfg file to replace the underscores (_) with single dashes (-) for both `script-dir` and `install-scripts`:
```
[develop]
script-dir=$base/lib/ros_tcp_endpoint
[install]
install-scripts=$base/lib/ros_tcp_endpoint
```
changes to:
```
[develop]
script_dir=$base/lib/ros_tcp_endpoint
[install]
install_scripts=$base/lib/ros_tcp_endpoint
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