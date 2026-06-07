# Physical to VR Environment Synchronisation via ArUco Based Pose Estimation

## Table of Contents (jump to main sections)
- **[Purpose / Objective](#purpose--objective)**
- **[Key Nodes, Topics, and Services](#key-nodes-topics-and-services)**
- **[System Diagram](#system-diagram)**
- **[Key Dependencies and Package Installation](#key-dependencies-and-package-installation)**
- **[Running the System](#running-the-system)**
- **[Verification Commands](#verification-commands)**
- **[All Terminals — Final Summary](#all-terminals--final-summary)**
- **[Troubleshooting & FAQs](#troubleshooting--faqs)**
- **[Watch the Demo!](#watch-the-demo)**
 
---
 
## Purpose / Objective

Real-time synchronisation of puzzle wall pose in the Unity XR environment via physical ArUco marker detection through ROS2 pose estimation and coordinate transformation. This validates the **full perception-to-Unity pipeline** end-to-end in simulation (no physical robot required). It confirms that:
 
1. The calibration transform (`tool0 → camera_optical_frame`) is being broadcast correctly.
2. The ArUco detector node can detect markers and publish their poses.
3. The full TF chain (`world → base_link → tool0 → camera_optical_frame → puzzle_wall`) is intact.
4. The `puzzle_wall_pose_publisher` can compute and publish puzzle wall poses in both the camera frame and the robot `base_link` frame.
5. JSON pose data for Unity synchronisation is being published at ~30 Hz on `/perception/unity_sync`.
6. The ROS-TCP-Connector endpoint is running so Unity can receive the data.
Fake static transforms stand in for the physical robot driver, making this test runnable on a development laptop with a webcam only.

**Integration with other subsystems:**
* The **/perception/puzzle_wall_pose_base** topic publishes the puzzle wall's pose in the robot's base_link frame — this is the direct input Subsystem 2 (Motion Planning) needs to plan trajectories and direct the UR3e to interact with puzzle elements
* The **/perception/unity_sync** JSON topic feeds into Subsystem 4 (Advanced Capabilities / XR) via ros_tcp_endpoint, which uses it to anchor virtual objects and the XR overlay precisely onto the physical puzzle board in Unity
* The **detection_status** topic (OK/LOST) acts as a gate for Subsystem 3 (Interaction & Execution) — if the puzzle wall cannot be localised, the behaviour tree should not allow the robot to attempt a puzzle interaction
 
---
 
## Key Nodes, Topics, and Services
 
| Component | Type | Description |
|---|---|---|
| `ur_moveit.launch.py` | Launch | UR3e simulation in RViz (replaces physical robot for this test) |
| `calibration_publisher` | Node (`perception_mapping`) | Broadcasts the static TF: `tool0 → camera_optical_frame` |
| `aruco_detector_node` | Node (`perception_mapping`) | Detects ArUco markers from camera feed; publishes pose topics |
| `static_transform_publisher` | CLI node (`tf2_ros`) | Publishes fake static TFs to complete the TF chain |
| `puzzle_wall_pose_publisher` | Node (`perception_mapping`) | Fuses detection results into puzzle wall pose in camera and base frames |
| `ros_tcp_endpoint` | Node (`ros_tcp_endpoint`) | TCP server that Unity connects to for receiving ROS topics |
| `rqt_image_view` | Node | GUI for inspecting the annotated camera feed |
| `/perception/puzzle_wall_pose` | Topic (published) | Pose of puzzle wall in `camera_optical_frame` |
| `/perception/puzzle_wall_pose_base` | Topic (published) | Pose of puzzle wall in `base_link` frame |
| `/perception/unity_sync` | Topic (published) | JSON string with position, rotation, frame, timestamp, status, and confidence |
| `/perception/detection_status` | Topic (published) | JSON string with detected IDs, required IDs, filter status, and state |
| `/perception/image_debug` | Topic (published) | Annotated camera feed with marker overlays |
 
**Required ArUco marker IDs:** `[5, 6, 7, 8]`
 
---
 
## System Diagram
 
```
[ UR3e Simulation (MoveIt/RViz) ]
          |
[ static_transform_publisher: world → base_link ]
          |
[ static_transform_publisher: base_link → tool0 ]
          |
[ calibration_publisher: tool0 → camera_optical_frame ]
          |
[ aruco_detector_node ] ← /camera/color/image_raw (webcam or RealSense)
          |
          ├── /perception/puzzle_wall_pose         (camera frame)
          ├── /perception/detection_status
          └── /perception/image_debug
          |
[ puzzle_wall_pose_publisher ]
          |
          ├── /perception/puzzle_wall_pose_base    (base_link frame)
          └── /perception/unity_sync               (JSON for Unity)
          |
[ ros_tcp_endpoint ] ──────────────────────────────► [ Unity XR App ]
```
 
---
 
## Key Dependencies and Package Installation
 
| Package | Purpose | Install |
|---|---|---|
| `ur_moveit_config` | UR3e simulation environment | `sudo apt install ros-humble-ur-moveit-config` |
| `perception_mapping` | Custom perception nodes | Project repo — already in `~/41069_ws/src` |
| `tf2_ros` | Static TF publishers and TF inspection tools | Ships with ROS 2 Humble |
| `tf2_tools` | `view_frames` PDF generator | `sudo apt install ros-humble-tf2-tools` |
| `ros_tcp_endpoint` | ROS-Unity TCP bridge | `git clone https://github.com/Unity-Technologies/ROS-TCP-Connector` into `~/41069_ws/src` |
| `rqt_image_view` | Debug image viewer | `sudo apt install ros-humble-rqt-image-view` |
 
Build and source after setup:
 
```bash
cd ~/41069_ws
colcon build --packages-select perception_mapping --symlink-install
source ~/41069_ws/install/setup.bash
```
 
---
 
## Running the System
 
### Pre-launch: Build and Source
 
```bash
cd ~/41069_ws
colcon build --packages-select perception_mapping --symlink-install
source ~/41069_ws/install/setup.bash
```
 
**What `--packages-select` does:** Builds only the `perception_mapping` package rather than the entire workspace, saving time. `--symlink-install` means Python scripts are symlinked rather than copied, so edits take effect without a rebuild.
 
### Launch the Robot Simulation
 
```bash
source ~/41069_ws/install/setup.bash
 
ros2 launch ur_moveit_config ur_moveit.launch.py ur_type:=ur3e launch_rviz:=true
```
 
**What this does:** Starts the UR3e in simulation mode with RViz. No physical robot is needed — the robot joint states are simulated. Leave this running in the background.
 
---
 
Open the following five terminals and keep them all running:
 
---
 
### Terminal 1 — Calibration Publisher
 
```bash
source ~/41069_ws/install/setup.bash
 
ros2 run perception_mapping calibration_publisher
```
 
**What this does:** Broadcasts the static TF transform `tool0 → camera_optical_frame` using a hardcoded (or file-loaded) calibration result. This tells every other node exactly where the camera sits relative to the robot's flange.
 
**Expected output:**
 
```
[INFO] [calibration_publisher]: [CalibrationPublisher] Broadcasting static TF: tool0 → camera_optical_frame
  translation: [0.035, -0.012, 0.048]
  rotation (xyzw): [0.012, 0.701, 0.012, 0.713]
```
 
Then goes silent — leave it running.
 
---

### Terminal 2 — Launch RealSense Camera
```bash
ros2 launch realsense2_camera rs_launch.py \
  depth_module.profile:=1280x720x30 \
  rgb_camera.profile:=1280x720x30 \
  align_depth.enable:=true
```
 
### Terminal 3 — ArUco Detector
 
```bash
source ~/41069_ws/install/setup.bash
 
ros2 run perception_mapping aruco_detector_node
```
 
**What this does:** The main perception node. Subscribes to the camera feed, detects ArUco markers, publishes their poses and a detection status message, and produces the annotated debug image.
 
**Expected output:**
 
```
[INFO] [aruco_detector_node]: [ArucoDetector] Initialising...
[INFO] [aruco_detector_node]: [ArucoDetector] Ready. Streaming from camera...
```
 
Then goes silent — leave it running. The node is actively detecting on every frame even when silent.
 
---
 
### Terminal 4 — Static Transform: `world → base_link`
 
```bash
ros2 run tf2_ros static_transform_publisher \
  --x 0 --y 0 --z 0 \
  --qx 0 --qy 0 --qz 0 --qw 1 \
  --frame-id world \
  --child-frame-id base_link
```
 
**What this does:** Publishes an identity (zero-offset) static TF from `world` to `base_link`. In real operation this comes from the robot driver and URDF. In this test it is simulated so the full TF chain can be built without hardware.
 
**What the arguments mean:**
- `--x 0 --y 0 --z 0` — no translation offset between frames
- `--qx 0 --qy 0 --qz 0 --qw 1` — identity quaternion (no rotation)
- `--frame-id world` — parent frame
- `--child-frame-id base_link` — child frame
**Expected output:**
 
```
[INFO] [static_transform_publisher]: Spinning until stopped - publishing transform
translation: ('0.000000', '0.000000', '0.000000')
rotation: ('0.000000', '0.000000', '0.000000', '1.000000')
from 'world' to 'base_link'
```
 
Leave it running.
 
---
 
### Terminal 5 — Static Transform: `base_link → tool0`
 
```bash
ros2 run tf2_ros static_transform_publisher \
  --x 0 --y 0 --z 0.5 \
  --qx 0 --qy 0 --qz 0 --qw 1 \
  --frame-id base_link \
  --child-frame-id tool0
```
 
**What this does:** Simulates a UR3e with the end-effector 0.5 m above the base, upright, with no rotation. In real operation the robot driver publishes this dynamically. Here it is held static for testing.
 
**What `--z 0.5` does:** Positions the simulated `tool0` frame 0.5 m directly above `base_link`.
 
**Expected output:**
 
```
[INFO] [static_transform_publisher]: Spinning until stopped - publishing transform
translation: ('0.000000', '0.000000', '0.500000')
rotation: ('0.000000', '0.000000', '0.000000', '1.000000')
from 'base_link' to 'tool0'
```
 
Leave it running.
 
---
 
### Terminal 6 — Puzzle Wall Pose Publisher
 
```bash
source ~/41069_ws/install/setup.bash
 
ros2 run perception_mapping puzzle_wall_pose_publisher
```
 
**What this does:** Listens to the ArUco detector's output and the TF tree. When markers are detected, it computes the puzzle wall's pose in `camera_optical_frame`, then transforms it to `base_link` frame for motion planning, and formats a JSON message for Unity synchronisation.
 
**Expected output:**
 
```
[INFO] [puzzle_wall_pose_publisher]: [PuzzleWallPosePublisher] Ready.
```
 
No TF warnings. Leave it running.
 
---
 
## Verification Commands
 
Run each of the following in a new terminal to verify the system is working. These terminals can be closed after checking.
 
---
 
### Check Detection Status
 
Hold the 4-marker ArUco sheet up to the webcam while running:
 
```bash
ros2 topic echo /perception/detection_status
```
 
**Expected output (no markers visible):**
 
```
data: '{"detected_ids": [], "required_ids": [0, 1, 2, 3], "fused": false, "filtered": false, "lost_frames": 45, "status": "LOST"}'
```
 
**Expected output (all 4 markers visible):**
 
```
data: '{"detected_ids": [0, 1, 2, 3], "required_ids": [0, 1, 2, 3], "fused": true, "filtered": true, "lost_frames": 0, "status": "OK"}'
```
 
---
 
### Check Pose in Camera Frame
 
```bash
ros2 topic echo /perception/puzzle_wall_pose
```
 
**Expected output:**
 
```
header:
  frame_id: camera_optical_frame
pose:
  position:
    x: 0.021
    y: -0.043
    z: 0.387
  orientation:
    x: -0.012
    y: 0.003
    z: 0.706
    w: 0.708
```
 
Values will vary depending on physical marker placement. The key check is that `frame_id` is `camera_optical_frame` and the data is updating.
 
---
 
### Check Pose in Base Frame
 
```bash
ros2 topic echo /perception/puzzle_wall_pose_base
```
 
**Expected output:**
 
```
header:
  frame_id: base_link
pose:
  position:
    x: 0.021
    y: -0.043
    z: 0.887
```
 
The Z value should be approximately 0.5 m higher than the camera-frame value because the fake `tool0` is 0.5 m above `base_link`.
 
---
 
### Check Unity JSON Output
 
```bash
ros2 topic echo /perception/unity_sync
```
 
**Expected output:**
 
```
data: '{"position": {"x": 0.043, "y": 0.887, "z": 0.021}, "rotation": {"x": -0.003, "y": 0.706, "z": 0.012, "w": 0.708}, "frame": "base_link", "timestamp": 1777730400.123, "status": "OK", "confidence": 1.0}'
```
 
> **Note:** Unity uses a left-handed coordinate system (Y-up), so the x/y/z values in the JSON are re-ordered compared to the ROS frame. This remapping happens inside `puzzle_wall_pose_publisher`.
 
---
 
### Check Topic Publish Rates
 
```bash
ros2 topic hz /perception/puzzle_wall_pose
ros2 topic hz /perception/unity_sync
ros2 topic hz /perception/detection_status
```
 
**Expected output for each:**
 
```
average rate: 29.8
  min: 0.031s  max: 0.036s  std dev: 0.001s  window: 100
```
 
If rates are significantly below 30 Hz, check CPU load or camera frame rate.
 
---
 
### Verify Full TF Chain
 
```bash
ros2 run tf2_tools view_frames
evince ~/frames.pdf
```
 
**What this does:** Generates a PDF diagram of the entire TF tree. The `evince` command opens it.
 
**Expected tree:**
 
```
world
  └── base_link
        └── tool0
              └── camera_optical_frame
                    └── puzzle_wall
```
 
If any link in the chain is missing, stop and diagnose which terminal is not running or not outputting.
 
---
 
### Check Annotated Camera Feed
 
```bash
ros2 run rqt_image_view rqt_image_view
```
 
Select `/perception/image_debug` from the dropdown.
 
**Expected visual:** Live webcam feed with green squares drawn around each detected ArUco marker, 3D XYZ axes on each, and a status bar at the top showing `IDs: [0, 1, 2, 3] | OK`.
 
---
 
### Start the ROS-TCP-Connector Endpoint (for Unity)
 
```bash
source ~/41069_ws/install/setup.bash
 
ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=127.0.0.1
```
 
**What this does:** Opens a TCP server on `127.0.0.1` (localhost) that Unity connects to. Once running, Unity can subscribe to `/perception/unity_sync` and receive real-time pose updates. Change `127.0.0.1` to the machine's actual IP if Unity is running on a separate device.
 
---
 
## All Terminals — Final Summary
 
| Terminal | Node / Command | Status |
|---|---|---|
| T1 | `calibration_publisher` | Silent — leave open |
| T2 | `aruco_detector_node` | Silent — leave open |
| T3 | `static_transform_publisher world→base_link` | Leave open |
| T4 | `static_transform_publisher base_link→tool0` | Leave open |
| T5 | `puzzle_wall_pose_publisher` | Silent — leave open |
| T6 | `ros_tcp_endpoint` | Running — leave open for Unity |
 
**All five perception terminals must remain open before proceeding to Unity setup (Phase 4).**
 
---
 
## Troubleshooting & FAQs
 
**Q: `puzzle_wall_pose_publisher` shows TF warnings at startup.**
One or more of the static TF publishers (Terminals 3 or 4) is not running. Start them first and wait a moment before launching Terminal 5.
 
**Q: `/perception/unity_sync` shows `"status": "LOST"`.**
No markers are visible to the camera, or the `aruco_detector_node` (Terminal 2) is not running. Hold the 4-marker ArUco sheet in front of the webcam.
 
**Q: `view_frames` PDF is missing `puzzle_wall` in the tree.**
The `puzzle_wall_pose_publisher` only publishes a TF for `puzzle_wall` when markers are detected. Hold the ArUco sheet up and re-run `view_frames`.
 
**Q: `/perception/puzzle_wall_pose_base` Z value looks wrong.**
With the fake static TF, `tool0` is always 0.5 m above `base_link`, so the base-frame Z will always be ~0.5 m higher than the camera-frame Z. This is expected in simulation. With a real robot, the Z value will reflect the actual end-effector height.
 
**Q: Unity cannot connect to `ros_tcp_endpoint`.**
If Unity is on the same machine, ensure `ROS_IP:=127.0.0.1` is used. If on a separate machine, use the host machine's LAN IP and ensure the firewall allows the TCP port (default 10000).
 
**Q: The annotated feed in `rqt_image_view` shows no marker overlays even though the status topic shows `OK`.**
Select `/perception/image_debug` from the dropdown — it does not auto-select. If the topic is not listed, Terminal 2 (`aruco_detector_node`) may not be running.
 
**Q: Publish rate is below 30 Hz.**
Check that `aruco_detector_node` is not CPU-bound. Try closing other heavy applications. Also verify the webcam is running at 30 fps: `ros2 topic hz /camera/color/image_raw`.


***
## Watch the Demo!
Right click to 'Open Link in New Tab'

[![Watch the demo](https://img.youtube.com/vi/bUKrNkynjc0/0.jpg)](https://www.youtube.com/watch?v=bUKrNkynjc0)

**Key Features:**
* **rqt_image_view:** green squares drawn on all 4 markers with IDs: [0,1,2,3] | OK status bar overlaid on live webcam feed
* **Left terminal:** pose of puzzle wall expressed in camera frame
* **Right terminal:** pose of puzzle wall expressed in robot base frame