# VR Synchronisation Calibration (ROS2 ↔ Unity XR)

## Table of Contents (jump to main sections)
- **[Overview](#overview)**
- **[Objective](#objective)**
- **[System Flow](#system-flow)**
- **[Key Nodes / Topics](#key-nodes--topics)**
- **[Building the Workspace](#building-the-workspace)**
- **[Source ROS Environment](#source-ros-environment)**
- **[Running the System](#running-the-system)**
- **[Troubleshooting & FAQs](#troubleshooting--faqs)**
- **[Useful Debug Commands](#useful-debug-commands)**

---
## Overview
This subsystem performs ****VR synchronisation calibration**** between the physical robot workspace and the Unity XR environment using:
-   ROS2,
-   Intel RealSense camera perception,
-   ArUco pose detection,
-   TF transforms,
-   Unity ROS-TCP communication.

The system detects ArUco markers in the real world, estimates their poses relative to the camera frame, then publishes synchronised world-space transforms into Unity.

This enables:
-   accurate XR alignment,
-   puzzle wall registration,
-   spatial calibration,
-   mixed reality interaction,
-   physical ↔ virtual synchronisation.

---

## Objective
The purpose of this integration is to:
-   Synchronise real-world object poses with Unity XR
-   Detect ArUco marker poses in ROS2
-   Transform poses into a shared world coordinate frame
-   Publish calibrated transforms to Unity
-   Enable accurate mixed-reality puzzle interaction

The pipeline creates a shared spatial understanding between:
-   the RealSense camera,
-   ROS2 TF tree,
-   Unity XR world space.

---

## System Flow
* **Intel RealSense Camera**
    * ▼ `realsense2_camera`
        * ▼ `multi_aruco_detector` (Detects marker poses)
            * ▼ **TF Tree / Static Transform** (`world` → `camera` frame)
                * ▼ `puzzle_wall_pose_publisher`
                    * ▼ `unity_pose_publisher`
                        * ▼ `/perception/unity_sync`
                            * ▼ `ROS-TCP-Endpoint`
                                * ▼ `Unity ROS-TCP-Connector`
                                    * ▼ **Unity XR Scene Alignment**
---

## Key Nodes / Topics

| Component                                | Type          | Description                                      |
| ---------------------------------------- | ------------- | ------------------------------------------------ |
| realsense2_camera                        | ROS2 Node     | Publishes RealSense RGB and depth streams        |
| multi_aruco_detector                     | ROS2 Node     | Detects ArUco markers and estimates poses        |
| static_transform_publisher               | ROS2 Node     | Publishes static world → camera transform        |
| puzzle_wall_pose_publisher               | ROS2 Node     | Publishes calibrated puzzle wall poses           |
| unity_pose_publisher                     | ROS2 Node     | Publishes Unity-compatible synchronisation poses |
| /perception/unity_sync                   | ROS2 Topic    | Pose synchronisation topic consumed by Unity     |
| /camera/color/image_raw                  | ROS2 Topic    | RGB image feed                                   |
| /camera/aligned_depth_to_color/image_raw | ROS2 Topic    | Depth image aligned to RGB                       |
| /aruco/debug_image                       | ROS2 Topic    | Debug visualisation image                        |
| ros_tcp_endpoint                         | ROS2 Node     | Bridges ROS topics to Unity                      |
| ROS-TCP-Connector                        | Unity Package | Receives ROS transforms in Unity                 |

---

## Building the Workspace
```
cd ~/41069_ws
colcon build --symlink-install --packages-select perception_mapping
source ~/.bashrc
```
## Source ROS Environment
Run in every terminal:
```
source /opt/ros/humble/setup.bash && \
source ~/41069_ws/install/setup.bash
```

## Running the System 
### Terminal 1 — RealSense Driver 
```
ros2 launch realsense2_camera rs_launch.py align_depth.enable:=true
```
### Terminal 2 — Static TF Publisher
```
ros2 run tf2_ros static_transform_publisher \
 --x 0 --y 0 --z 0.5 \
 --qx 0 --qy 0 --qz 0 --qw 1 \
 --frame-id world \
 --child-frame-id camera_color_optical_frame
```
Replace with `ros2 run perception_mapping calibration_publisher` when robot is available

### Terminal 3 — Multi ArUco Detector
```
ros2 run perception_mapping multi_aruco_detector \
 --ros-args \
 -r /camera/color/image_raw:=/camera/camera/color/image_raw \
 -r /camera/color/camera_info:=/camera/camera/color/camera_info \
 -r /camera/aligned_depth_to_color/image_raw:=/camera/camera/aligned_depth_to_color/image_raw
```

### Terminal 4 _ Puzzle Wall Pose Publisher
```
ros2 run perception_mapping puzzle_wall_pose_publisher
```

### Terminal 5 - Unity Pose Publisher
```
ros2 run perception_mapping unity_pose_publisher
```

### Terminal 6 — ROS TCP Endpoint
```
ros2 run ros_tcp_endpoint default_server_endpoint \
 --ros-args -p ROS_IP:=127.0.0.1
```

### Terminal 7 — Verify Synchronisation Topic
```
ros2 topic echo /perception/unity_sync --once
```

Monitor frequency: `ros2 topic hz /perception/unity_sync`  (Average rate: 30.0)
Debug viewer (optional): `ros2 run rqt_image_view rqt_image_view`  (Select __/aruco/debug_image__ from the dropdown menu)

---
## Troubleshooting & FAQs

| Issue                        | Likely Cause               | Solution                              |
| ---------------------------- | -------------------------- | ------------------------------------- |
| Unity objects misaligned     | Missing static TF          | Start static_transform_publisher      |
| No marker detections         | Incorrect topic remapping  | Verify camera topic names             |
| /perception/unity_sync empty | Pose publisher not running | Start unity_pose_publisher            |
| Unity cannot connect to ROS  | TCP endpoint not running   | Start default_server_endpoint         |
| Unity still disconnected     | Wrong ROS IP               | Use 127.0.0.1 for same-machine Unity  |
| Debug image blank            | Camera stream unavailable  | Restart RealSense node                |
| Pose jittering               | Marker partially occluded  | Improve visibility and lighting       |
| RealSense node fails         | USB bandwidth issue        | Reconnect device or lower resolution  |
| TF errors in console         | Missing world frame        | Verify static transform configuration |
| Unity updates delayed        | High CPU load              | Reduce camera FPS/resolution          |

  
---
## Useful Debug Commands

| Purpose              | Command                                           |
| -------------------- | ------------------------------------------------- |
| List ROS topics      | ros2 topic list                                   |
| List ROS nodes       | ros2 node list                                    |
| View TF tree         | ros2 run tf2_tools view_frames                    |
| Monitor sync topic   | ros2 topic echo /perception/unity_sync            |
| Check sync frequency | ros2 topic hz /perception/unity_sync              |
| Inspect camera QoS   | ros2 topic info /camera/color/image_raw --verbose |
| Open debug viewer    | ros2 run rqt_image_view rqt_image_view            |