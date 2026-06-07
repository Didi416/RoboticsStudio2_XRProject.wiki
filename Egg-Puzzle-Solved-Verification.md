# Egg Verification using ArUco Pose Detection

## Table of Contents (jump to main sections)
- **[Overview](#overview)**
- **[Objective](#objective)**
- **[System Diagram](#system-diagram)**
- **[Key Nodes / Topics](#key-nodes--topics)**
- **[Egg Verification Logic](#egg-verification-logic)**
- **[Dependencies](#dependencies)**
- **[Building the Workspace](#building-the-workspace)**
- **[Running the System — Webcam Mode](#running-the-system---webcam-mode)**
- **[Running the System — RealSense Mode](#running-the-system---realsense-mode)**
- **[Troubleshooting & FAQs](#troubleshooting--faqs)**
- **[Useful Debug Commands](#useful-debug-commands)**
- **[Expected Working System](#expected-working-system)**
---
 
## Overview

This subsystem performs egg verification for Puzzle 3 (Egg Sorting) using ArUco marker pose detection in ROS2 and Unity. Each egg contains a unique ArUco marker ID representing a specific egg colour/order. The perception system detects the markers using either:
* a standard webcam, or
* an Intel RealSense camera
then verifies whether the eggs are arranged in the correct sequence.

The ****verification result**** is published to ROS topics for:
* Unity/XR integration
* game state updates
* puzzle completion logic
* debugging and monitoring

---
## Objective
The ****purpose**** of this system is to:
* Detect multiple ArUco-tagged eggs in real time
* Determine egg ordering using marker poses
* Verify whether the puzzle solution is correct
* Publish puzzle state information to Unity
* Provide a perception-driven XR puzzle interaction system

The system ****supports both****:
* standalone ROS debugging, and
* ROS ↔ Unity integration via ROS-TCP-Connector

---
## System Diagram
* **Camera Input** (Webcam / RealSense)
    * ▼ `multi_aruco_detector` (Detects ArUco IDs + poses)
        * ▼ `egg_sorter_verifier_simple` (Checks egg ordering)
            * ├── `/puzzle3/status`
            * ├── `/puzzle3/puzzle_solved`
            * └── `/puzzle3/egg_state`
                * ▼ `ROS-TCP-Endpoint`
                    * ▼ `Unity ROS-TCP-Connector`
                        * ▼ `Unity XR Puzzle Logic`
      
---

## Key Nodes / Topics

| Component                  | Type          | Description                                  |
| -------------------------- | ------------- | -------------------------------------------- |
| webcam_realsense_bridge    | ROS2 Node     | Publishes webcam frames as ROS image topics  |
| realsense2_camera          | ROS2 Node     | Publishes RealSense RGB + depth streams      |
| multi_aruco_detector       | ROS2 Node     | Detects ArUco markers and estimates poses    |
| egg_sorter_verifier_simple | ROS2 Node     | Verifies egg order against expected sequence |
| /camera/color/image_raw    | ROS2 Topic    | RGB image feed                               |
| /aruco/debug_image         | ROS2 Topic    | Debug image showing detected markers         |
| /puzzle3/status            | ROS2 Topic    | Human-readable verification output           |
| /puzzle3/puzzle_solved     | ROS2 Topic    | Boolean solved state                         |
| /puzzle3/egg_state         | ROS2 Topic    | Full egg ordering JSON data                  |
| ros_tcp_endpoint           | ROS2 Node     | Bridges ROS topics to Unity                  |
| ROS-TCP-Connector          | Unity Package | Receives ROS data inside Unity               |

---

## Egg Verification Logic

Each egg has:
-   a unique ArUco marker ID,
-   an expected colour/order,
-   a tracked X-position.

The verifier:
1.  Detects all visible markers
2.  Sorts eggs left-to-right (X-ordering)
3.  Compares against expected order
4.  Publishes:
    -   correct/incorrect state,
    -   detailed slot status,
    -   puzzle completion boolean

--- 
## Dependencies
### Python Dependencies
```
pip install opencv-python
pip install numpy
```

### Unity Dependencies
Required Unity packages:
-   ROS-TCP-Connector
-   XR Interaction Toolkit
-   OpenXR Plugin

---

## Building the Workspace
```
cd ~/41069_ws
colcon build --symlink-install --packages-select perception_mapping
source ~/.bashrc
```

## Running the System - Webcam Mode
### Terminal 1 — Webcam Feed
```
ros2 run perception_mapping webcam_realsense_bridge
```
### Terminal 2 — ArUco Detector
```
ros2 run perception_mapping multi_aruco_detector
```
### Terminal 3 - Egg Verifier
```
ros2 run perception_mapping egg_sorter_verifier_simple
```
### Terminal 4 - View Puzzle Status
```
ros2 topic echo /puzzle3/status
```
### Terminal 5 - Debug Viewer
```
ros2 run rqt_image_view rqt_image_view
```
Select __/aruco/debug_image__ from the dropdown menu

---
## Running the System - RealSense Mode
### Terminal 1 — RealSense Driver 
```
ros2 launch realsense2_camera rs_launch.py align_depth.enable:=true
```
### Terminal 2 — ArUco Detector with Topic Remapping
```
ros2 run perception_mapping multi_aruco_detector --ros-args \
-r /camera/color/image_raw:=/camera/camera/color/image_raw \
-r /camera/color/camera_info:=/camera/camera/color/camera_info \
-r /camera/aligned_depth_to_color/image_raw:=/camera/camera/aligned_depth_to_color/image_raw
```
### Terminal 3 - Egg Verifier
```
ros2 run perception_mapping egg_sorter_verifier_simple
```
### Terminal 4 - View Puzzle Status
```
ros2 topic echo /puzzle3/status
```
### Terminal 5 - Debug Viewer
```
ros2 run rqt_image_view rqt_image_view
```
Select __/aruco/debug_image__ from the dropdown menu

### Unity ROS Integration - Start ROS-TCP-Endpoint
```
ros2 run ros_tcp_endpoint default_server_endpoint \
--ros-args -p ROS_IP:=0.0.0.0
```
This bridges ROS topics into Unity.

--- 
## Troubleshooting & FAQs

| Issue                                     | Likely Cause                    | Solution                          |
| ----------------------------------------- | ------------------------------- | --------------------------------- |
| No markers detected                       | Poor lighting or blurry image   | Improve lighting and camera focus |
| Marker IDs flicker                        | Marker partially occluded       | Ensure markers are fully visible  |
| Puzzle state incorrect                    | Eggs positioned ambiguously     | Increase spacing between eggs     |
| Unity not updating                        | ROS-TCP-Endpoint not running    | Start default_server_endpoint     |
| Debug image empty                         | Wrong camera topic remapping    | Verify remapped topic names       |
| RealSense feed missing                    | Camera permissions or USB issue | Reconnect device and relaunch     |
| /puzzle3/puzzle_solved never becomes true | Incorrect expected sequence     | Verify verifier configuration     |
| Detector crashes on startup               | Missing OpenCV dependency       | Reinstall opencv-python           |

---
## Useful Debug Commands


| Purpose                 | Command                                           |
| ----------------------- | ------------------------------------------------- |
| List ROS topics         | ros2 topic list                                   |
| List ROS nodes          | ros2 node list                                    |
| Inspect topic QoS       | ros2 topic info /camera/color/image_raw --verbose |
| View marker debug image | ros2 run rqt_image_view rqt_image_view            |
| Monitor puzzle status   | ros2 topic echo /puzzle3/status                   |
| Monitor solved state    | ros2 topic echo /puzzle3/puzzle_solved            |
| Monitor full egg state  | ros2 topic echo /puzzle3/egg_state                |

---
## Expected Working System

When fully operational:
-   ArUco markers are detected in real time
-   Egg ordering updates live
-   Puzzle verification publishes continuously
-   Unity receives puzzle state updates
-   Puzzle completion triggers correctly in XR



***
## Watch the Demo!
Right click to 'Open Link in New Tab'

[![Watch the demo](https://img.youtube.com/vi/mZvZW9ANuLE/0.jpg)](https://www.youtube.com/watch?v=mZvZW9ANuLE)
