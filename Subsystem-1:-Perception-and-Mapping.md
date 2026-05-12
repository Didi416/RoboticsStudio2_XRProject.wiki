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
## 3. Installation

### 3.1. Hardware
#### 3.1.1. Work Area Preparation
* Clear a flat, stable table surface within the UR3e's reachable workspace
* Ensure consistent lighting — avoid direct overhead glare or bright windows near the workspace, as these cause marker detection failures
* Position the UR3e base so that the end-effector can reach the centre of the puzzle board without exceeding joint limits

#### 3.1.2. Camera Mount
* Mount the Intel RealSense D435i rigidly to the UR3e end-effector using the custom 3D-printed bracket
* The camera should face **downward** toward the workspace when the robot is in its nominal operating pose
* Route the USB cable along the robot arm so that it does not snag, pull, or restrict movement across the full range of calibration poses
* Connect the USB cable to the host laptop/PC

#### 3.1.3. ChArUco Calibration Board
The calibration procedure requires a specific board configuration. Print or fabricate the board to these exact specifications:

| Parameter | Value |
|---|---|
| Grid size | 7 × 5 |
| Square size | 40 mm |
| Marker size | 30 mm |
| ArUco dictionary | DICT_4X4_50 |
 
* Print at full scale — verify the printed square size with a ruler before using it. A rescaled print will produce incorrect calibration results.
* Mount the printed board flat and rigid — tape or clamp it to a firm backing (e.g. foam board or thin plywood). Any flex or curl will reduce calibration accuracy.
* Place the board in the corner of the robot's reachable workspace, flat on the table surface
* The board must remain completely stationary during the entire calibration process

#### 3.1.4. ChArUco Calibration Board
The detection pipeline tracks the following marker IDs by default:
 
| Marker ID | Puzzle Element |
|---|---|
| 0 | *(assign to puzzle element — to be documented by team)* |
| 1 | *(assign to puzzle element — to be documented by team)* |
| 2 | *(assign to puzzle element — to be documented by team)* |
| 3 | *(assign to puzzle element — to be documented by team)* |
| 10 | *(assign to puzzle element — to be documented by team)* |

* Print each marker at a size appropriate for the camera's working distance — markers that are too small at the expected Z distance will not be detected reliably
* Attach markers flat and squarely to their respective puzzle elements — warping or oblique mounting reduces detection accuracy
* Use the same ArUco dictionary as the calibration board: **DICT_4X4_50**

**Tip:** Generate and print markers using the OpenCV ArUco generator or an online tool such as [https://chev.me/arucogen/](https://chev.me/arucogen/). Select dictionary `4x4_50` and the required ID.







### 3.2. Software
[blah blah blah]


***
# Key Functionalities
[Detecting Multiple ArUco Marker IDs](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Detecting-Multiple-ArUco-Marker-IDs)

[Eye-in-Hand Calibration](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Eye%E2%80%90in%E2%80%90Hand-Calibration)

[Physical to VR Environment Synchronisation](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Physical-to-VR-Environment-Synchronisation)