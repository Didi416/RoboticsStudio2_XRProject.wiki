# ArUco Marker Detection and Calibration

Hi :)

I'm Amadee, and I'll be going through the detection of the real world state through ArUco marker detection.

## 1. Subsystem Overview
This subsystem provides real-time perception for the C.I.P.H.E.R project. It detects ArUco markers and puzzle objects using an Intel RealSense D435i RGB-D camera, performs eye-in-hand calibration to align the camera frame with the UR3e robot base frame, and publishes 3D pose data for subscription by Subsystem 2 (Motion Planning).

**Key Features / Subsystem List**

The subsystem is built around three core capabilities that work sequentially: you calibrate first, then detect, then integrate. Here is a brief overview of the key features:
* **Hand-Eye Calibration** — Computes the precise physical offset between the camera and the robot's end-effector, so the system always knows exactly where the camera is pointing relative to the robot.
* **Multi-ArUco Marker Detection** — Detects multiple ArUco markers on the puzzle elements simultaneously from the camera feed, estimating each marker's real-world position and publishing it for use by other subsystems.
* **Pose Publishing & Unity Synchronisation** — Transforms detected marker poses into the robot's coordinate frame and streams them as structured data to Unity at ~30 Hz, keeping the XR overlay and physical robot in sync.


***
## 2. Dependencies

### 2.1. Hardware
* UR3e collaborative robot arm
* IntelRealSense D435i RGB-D camera (mounted on end-effector)
* USB cable for RGB-D camera
* Custom camera end-effector mount (for eye-in-hand calibration)     INCLUDE STL FILE???
* ChAruCo calibration board - 7×5 grid, 40mm squares, 30mm markers, DICT_4X4_50 dictionary
* ArUco marker sheets — IDs [0, 1, 2, 3, 10] printed and attached to puzzle elements
* UR3e teach pendant (for jogging during calibration)
* Host laptop/PC on the same network as the robot

### 2.2. Computing Specs
Minimum CPU/RAM for running ROS 2 + MoveIt + camera driver + detector simultaneously at 30 Hz
* CPU: Intel i7 / AMD Ryzen 7 or better
* RAM: 16GB minimum, 32GB recommended
* Unity: Unity 6 (6000.x LTS)

### 2.3. Software
* OS: Ubuntu 22.04 LTS
* ROS 2: Humble
* Python 3 (for detector nodes and monitor_poses.py)
* OpenCV with ArUco contrib module — pip3 install opencv-contrib-python



***
## Installation

### Hardware
[blah blah blah] - AruCo markers (+ generating them)

### Software
[blah blah blah]


***
# Key Functionalities
[Detecting Multiple ArUco Marker IDs](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Detecting-Multiple-ArUco-Marker-IDs)

[Eye-in-Hand Calibration](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Eye%E2%80%90in%E2%80%90Hand-Calibration)

[Physical to VR Environment Synchronisation](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Physical-to-VR-Environment-Synchronisation)