# Unity Live Camera Feed Integration (ROS2 → Unity)

## Table of Contents (jump to main sections)
- **[Overview](#overview)**
- **[Objective](#objective)**
- **[System Flow](#system-flow)**
- **[Important Scripts and Files](#important-scripts-and-files)**
- **[Key Nodes / Topics / Services](#key-nodes--topics--services)**
- **[QoS Problem](#qos-problem)**
- **[Running the System](#running-the-system)**
- **[Troubleshooting & FAQs](#troubleshooting--faqs)**
- **[Useful Debug Commands](#useful-debug-commands)**
- **[Watch the Demo!](#watch-the-demo)**

---
## Overview 
This system integrates a live camera feed into the Unity XR project using two interchangeable input modes:

**1. Webcam Mode**
   * Uses Unity’s built-in WebCamTexture
   * Direct access to the laptop webcam
   * No ROS2 required

**2. RealSense Mode**
   * Streams frames from a ROS2 camera topic

A single runtime toggle allows switching between both modes using the F1 key.

---

## Objective
The purpose of this integration is to:
* Provide a real-time camera feed inside Unity XR
* Enable mixed reality perception debugging
* Allow testing both:
    * local Unity webcam input
    * ROS2-based RealSense streams
* Support future:
     * ArUco tracking
     * object detection
     * perception overlays
     * XR teleoperation interfaces

--- 

## System Flow
* **Intel RealSense D435 Camera**
    * ▼ `realsense2_camera` (ROS2 Node)
        * *Publishes:* `/camera/color/image_raw`
        * ▼ `camera_relay.py` (QoS Translation Relay)
            * *Republishes:* `/camera/color/image_raw_unity`
            * ▼ `ROS-TCP-Endpoint` (TCP Server on Port 10000)
                * ▼ `Unity ROS-TCP-Connector`
                    * ▼ `CameraFeedManager.cs` (Runtime Camera Source Switching)
                        * ▼ **XR Headset / Unity Display**

---
## Important Scripts and Files 

| Script | Purpose |
| --- | --- |
| CameraSourceConfig.cs | Enum configuration for selecting camera source |
| CameraFeedManager.cs | Main runtime camera manager and source switcher |
| CameraSourceUI.cs | Displays current active source in headset/UI |
| realsense_bridge.launch.py | Launch configuration for ROS camera bridge |
| camera_relay.py | QoS-compatible relay between RealSense and Unity |

---
## Key Nodes / Topics / Services 

| Component | Type | Description |
| --- | --- | --- |
| realsense2_camera | ROS2 Node | Publishes RealSense RGB frames |
| /camera/color/image_raw | ROS2 Topic | Original RealSense RGB image topic |
| camera_relay.py | ROS2 Node | Republishes images with Unity-compatible QoS |
| /camera/color/image_raw_unity | ROS2 Topic | Relay topic subscribed to by Unity |
| ros_tcp_endpoint | ROS2 Node | TCP server for Unity communication |
| CameraFeedManager.cs | Unity Script | Handles webcam/ROS stream switching |
| CameraSourceUI.cs | Unity Script | Displays active source status |
| ROSConnection | Unity Component | Connects Unity to ROS TCP endpoint |
| WebCamTexture | Unity API | Accesses laptop webcam directly |

---
 
## QoS Problem 
### Problem
The RealSense camera publishes using:
```
Durability: TRANSIENT\_LOCAL  
Reliability: RELIABLE
```
However, Unity’s ROS-TCP-Connector subscribes using default:

```
Durability: VOLATILE
```

This causes a ****QoS incompatibility****, meaning:

-   Unity receives no frames
-   `ros2 topic hz` may also show nothing
-   The TCP bridge appears connected but image data never arrives

### Solution
A relay node (`camera_relay.py`) republishes the camera stream using compatible QoS settings.

**Required Fix**

Use:
```
ReliabilityPolicy.RELIABLE
```
instead of:
```
ReliabilityPolicy.BEST_EFFORT
```
on the relay publisher.
This ensures Unity can subscribe successfully.

---
## Running the System

### 1. Launch the RealSense Camera
```
ros2 launch realsense2\_camera rs\_launch.py \\  
  color\_width:=1280 \\  
  color\_height:=720 \\  
  color\_fps:=30.0
```
#### Expected Output
```
\[INFO\] RealSense Node Started  
\[INFO\] Publishing /camera/color/image\_raw
```

## 2\. Start the QoS Relay

```
python3 ~/41069_ws/src/RoboticsStudio2_XRProject/perception_subsystem/camera_relay.py
```
Relaying /camera/color/image\_raw  
Publishing to /camera/color/image\_raw\_unity  

## 3\. Verify Topic Frequency
```
ros2 topic hz /camera/color/image_raw_unity
```
### Expected Output
```
average rate: 29.97
    min: 0.033s  max: 0.034s  std dev: 0.00008s  window: 100
```

## 4\. Start ROS TCP Endpoint
```
ros2 run ros\_tcp\_endpoint default\_server\_endpoint \\  
  --ros-args -p ROS\_IP:=0.0.0.0 -p ROS\_PORT:=10000
```

## 5\. Run Unity Scene
Inside Unity:
1.  Press Play
2.  Ensure ROS connection succeeds
3.  Press `F1` to toggle:
4.  -   Webcam Mode
    -   RealSense Mode
### Expected Output
When switching to **Webcam**:
```
[CameraFeedManager] ── Activating: Webcam Direct ──
[CameraFeedManager] Webcam started: FaceTime HD Camera
[CameraFeedManager] Requested FPS: 30 fps | Resolution: 640x480
[CameraFeedManager] ── Webcam Actual Stats ──
[CameraFeedManager] Actual FPS:        30
[CameraFeedManager] Actual Resolution: 640x480
[CameraFeedManager] Device name:       FaceTime HD Camera
[CameraFeedManager] ───────────────────────
```
When switching to **RealSense** (ROS Running):
```
[CameraFeedManager] ── Activating: Intel RealSense D435i (ROS2) ──
[CameraFeedManager] Subscribing to topic: /camera/color/image_raw
[CameraFeedManager] Waiting for frames... (will print FPS every 2s)
[CameraFeedManager] ── RealSense Stream Stats ──
[CameraFeedManager] Source:         Intel RealSense D435i
[CameraFeedManager] Stream FPS:     28.4 fps
[CameraFeedManager] Frame interval: 35.2 ms
[CameraFeedManager] Topic:          /camera/color/image_raw
[CameraFeedManager] ──────────────────────────
```
---

## Troubleshooting & FAQs

| Issue                                            | Likely Cause                                   | Solution / Verification                                                                           |
| ------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Unity shows a black screen                       | QoS mismatch between publisher and subscriber  | Ensure the relay publishes using: ReliabilityPolicy.RELIABLE                                      |
| ros2 topic hz shows no output                    | QoS mismatch with the original RealSense topic | Use the relay topic instead: ros2 topic hz /camera/color/image_raw_unity                          |
| Unity cannot connect to ROS                      | TCP endpoint not running or network issue      | Start the TCP endpoint: ros2 run ros_tcp_endpoint default_server_endpoint                         |
|                                                  | Incorrect network configuration                | Verify:• Correct IP address• Port 10000 is used• Firewall is not blocking the connection          |
| Frames lag or freeze                             | USB bandwidth limitation                       | Reduce camera resolution or FPS                                                                   |
|                                                  | Resolution too high                            | Recommended settings: 1280x720 @ 30 FPS                                                           |
|                                                  | CPU overload                                   | Close unnecessary applications and reduce processing load                                         |
| Webcam mode works but RealSense mode does not    | ROS topic subscription issue                   | Run: ros2 topic list and ensure /camera/color/image_raw_unity exists                              |
| No image appears in Unity despite ROS running    | Unity subscribed to wrong topic                | Ensure Unity subscribes to /camera/color/image_raw_unity rather than the original RealSense topic |
| Topic exists but no frames are received          | Relay node not running                         | Restart camera_relay.py and confirm it republishes frames                                         |
| TCP server starts but Unity still cannot connect | Incorrect ROS IP or Unity connection settings  | Ensure Unity ROSConnection settings match the ROS machine IP and port 10000                       |

---
## Useful Debug Commands

| Purpose                        | Command                                              |
| ------------------------------ | ---------------------------------------------------- |
| List all ROS topics            | ros2 topic list                                      |
| Inspect topic QoS settings     | ros2 topic info /camera/color/image_raw --verbose    |
| Check image message headers    | ros2 topic echo /camera/color/image_raw_unity/header |
| Check active ROS nodes         | ros2 node list                                       |
| Monitor relay topic frequency  | ros2 topic hz /camera/color/image_raw_unity          |
| Verify TCP endpoint is running | ros2 run ros_tcp_endpoint default_server_endpoint    |

---
## Watch the Demo!
Right click to 'Open Link in New Tab'

**Video:**

[![Watch the demo](https://img.youtube.com/vi/azAxFPaeolQ/0.jpg)](https://www.youtube.com/watch?v=azAxFPaeolQ)

**Image:**

<img width="1000" height="750" alt="Screenshot from 2026-05-26 10-46-20" src="https://github.com/user-attachments/assets/6a83575a-2164-488b-b4f7-69d6728634d8" />


