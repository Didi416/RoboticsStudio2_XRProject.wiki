# Filtered Pose - Moving Average

## Table of Contents (jump to main sections)
- **[Purpose / Objective](#purpose--objective)**
- **[Prerequisites](#prerequisites)**
- **[Running the System](#running-the-system)**
- **[Summary of What Was Completed](#summary-of-what-was-completed)**
- **[Watch the Demo!](#watch-the-demo)**
--- 
## Purpose / Objective
 
This task implements a moving average filter on top of the raw ArUco marker pose estimates coming from the RealSense D435i camera. Raw pose data from computer vision is inherently noisy — even when a marker is completely still, the detected pose (position and orientation) will jitter slightly frame-to-frame due to factors including image noise and lighting variation.
 
### Purpose
**Integration with other subsystems:**

The filter smooths out this jitter by averaging the last N pose reading before publishing the result downstream. This is a critical pre-processing step because:
* The XR overlay (Unity) needs a stable pose to fix virtual objects — jitter causes visible flickering in AR
* The motion planner (MoveIt) needs stable target poses to plan trajectories — jitter can cause unnecessary replanning or unsafe motions

### Objectives
The objectives of this task can confirm that:
1. The full pipeline is running (RealSense → ArUco detector → filter node)
2. Raw and filtered poses are both publishing at ~30 Hz
3. The filtered pose is visibly smoother/slower to respond than the raw pose when the marker moves
4. Both poses are visible as arrows in RViz

### What do the results mean?
| Result | Meaning |
|---|---|
| Raw and filtered values identical when still | Filter has converged — correct behaviour |
| Filtered values lag behind raw when moving | Moving average is working — correct behaviour |
| Both arrows visible in RViz | Full pipeline confirmed end-to-end |
| TF tree shows `camera_optical_frame → puzzle_wall` at 30 Hz | ArUco detector is live and broadcasting |
 
---
 
## Prerequisites
 
Make sure you have four terminals open, all sourced:
```bash
source ~/41069_ws/install/setup.bash
```
 
---
## Running the System
---

## Step 1 — Launch the RealSense camera driver
 
**Terminal 1:**
```bash
ros2 launch realsense2_camera rs_launch.py enable_color:=true enable_depth:=true align_depth.enable:=true
```
 
**Expected output:**
```
[realsense2_camera_node-1] [INFO] [camera.camera]: RealSense Node Is Up!
[realsense2_camera_node-1] [INFO] [camera.camera]: Open profile: stream_type: Color, Format: RGB8, Width: 640, Height: 480, FPS: 30
[realsense2_camera_node-1] [INFO] [camera.camera]: Open profile: stream_type: Depth, Format: Z16, Width: 848, Height: 480, FPS: 30
```
 
**Verify the colour stream is publishing:**
```bash
ros2 topic hz /camera/camera/color/image_raw
```
Expected: `average rate: 30.xxx`
 
---
 
## Step 2 — Launch the ArUco detector node
 
**Terminal 2:**
```bash
ros2 run perception_mapping aruco_detector_node
```
 
**Expected output:**
```
[INFO] [aruco_detector_node]: [ArucoDetector] Initialising...
[INFO] [aruco_detector_node]: [ArucoDetector] Subscribed to /camera/camera/color/image_raw
[INFO] [aruco_detector_node]: [ArucoDetector] Ready. Waiting for frames from RealSense...
```
 
**What you should NOT see:**
```
[WARN] [aruco_detector_node]: [ArucoDetector] Failed to read camera frame.
```
If you see this, the node is still using VideoCapture — confirm the updated `aruco_detector_node.py` is in place.
 
---
 
## Step 3 — Launch the filter node
 
**Terminal 3:**
```bash
ros2 run perception_mapping pose_filter_node \
  --ros-args \
  -p window_size:=7 \
  -p input_topic:=/perception/puzzle_wall_pose \
  -p output_topic:=/perception/puzzle_poses
```
 
**Expected output:**
```
[INFO] [pose_filter_node]: PoseFilterNode ready | window=7 | /perception/puzzle_wall_pose → /perception/puzzle_poses
```
 
---
 
## Step 4 — Launch the calibration publisher
 
**Terminal 4:**
```bash
ros2 run perception_mapping calibration_publisher
```
 
**Expected output:**
```
[INFO] [calibration_publisher]: [CalibrationPublisher] Broadcasting static TF: tool0 → camera_optical_frame
[INFO] [calibration_publisher]: translation: [0.01113, 0.001958, 0.009993]
[INFO] [calibration_publisher]: rotation (xyzw): [0.035285, -0.043867, 0.378927, 0.923713]
```
 
---
 
## Step 5 — Confirm all nodes are running
 
**Terminal 1 (new tab):**
```bash
ros2 node list
```
 
**Expected output:**
```
/aruco_detector_node
/pose_filter_node
/calibration_publisher
/realsense2_camera_node
```
 
---
 
## Step 6 — Confirm all perception topics are live
 
```bash
ros2 topic list | grep perception
```
 
**Expected output:**
```
/perception/detected_markers
/perception/detection_status
/perception/image_debug
/perception/image_raw
/perception/puzzle_poses
/perception/puzzle_poses_raw
/perception/puzzle_wall_pose
```
 
---
 
## Step 7 — Hold a marker in front of the camera and check detection status
 
```bash
ros2 topic echo /perception/detection_status
```
 
**Expected output (all 4 markers visible):**
```
data: '{"detected_ids": [0, 1, 2, 3], "status": "OK", "fused": true, "filtered": true, "lost_frames": 0}'
```
 
**Expected output (partial detection — at least 2 markers visible):**
```
data: '{"detected_ids": [0, 1], "status": "PARTIAL", "fused": true, "filtered": true, "lost_frames": 0}'
```
 
**What the status field means:**
| Status | Meaning |
|---|---|
| `OK` | All 4 corner markers detected |
| `PARTIAL` | 2–3 markers detected — pose still published but less accurate |
| `LOST` | Fewer than 2 markers detected for N consecutive frames — last known pose held |
 
---
 
## Step 8 — Verify raw pose is publishing
 
```bash
ros2 topic echo /perception/puzzle_wall_pose
```
 
**Expected output:**
```
header:
  frame_id: camera_optical_frame
pose:
  position:
    x: 0.022
    y: 0.146
    z: 0.410
  orientation:
    x: 0.996
    y: -0.051
    z: -0.042
    w: 0.049
```
Values will change as you move the marker. If output is frozen and identical every line, the marker is stationary — this is correct.
 
---
 
## Step 9 — Verify filtered pose is publishing
 
```bash
ros2 topic echo /perception/puzzle_poses
```
 
**Expected output:** Same structure as above. Values will be slightly different from raw when the marker is moving — they will change more slowly and smoothly.
 
---
 
## Step 10 — Compare publishing frequencies
 
```bash
ros2 topic hz /perception/puzzle_wall_pose
```
**Expected:** `average rate: 30.xxx`
 
```bash
ros2 topic hz /perception/puzzle_poses
```
**Expected:** `average rate: 30.xxx`
 
Both should match. If the filtered topic is lower, the filter node is dropping messages.
 
---
 
## Step 11 — Confirm the filter is working (the key test)
 
Run these two simultaneously in side-by-side terminals and move the marker quickly:
 
**Terminal A — raw:**
```bash
ros2 topic echo /perception/puzzle_wall_pose --field pose.position
```
 
**Terminal B — filtered:**
```bash
ros2 topic echo /perception/puzzle_poses --field pose.position
```
 
**What you should observe:**
- When marker is **still**: both terminals show near-identical values
- When marker **moves quickly**: Terminal A (raw) jumps to new values immediately; Terminal B (filtered) changes gradually over several frames 
- When marker **stops again**: Terminal B slowly converges back to match Terminal A 
This lag and gradual convergence is the moving average working correctly.
 
---
 
## Step 12 — Verify the TF tree
 
```bash
ros2 run tf2_tools view_frames
evince frames.pdf
```
 
**Expected TF tree structure:**
```
tool0
  └─ camera_optical_frame  (static, from calibration_publisher)
       └─ puzzle_wall       (dynamic, 30 Hz, from aruco_detector_node)
 
camera_link                 (from RealSense driver)
  ├─ camera_depth_frame
  │    └─ camera_depth_optical_frame
  └─ camera_color_frame
       └─ camera_color_optical_frame
```
 
**Key things to confirm:**
- `camera_optical_frame → puzzle_wall` shows **Average rate: ~30 Hz** — live detection is working
- `tool0 → camera_optical_frame` shows **Average rate: 10000 Hz** — static calibration transform is broadcasting
---
 
## Step 13 — RViz visual confirmation
 
```bash
rviz2
```
 
Configure:
- **Fixed Frame:** `camera_optical_frame`
- **Pose display 1:** Topic `/perception/puzzle_poses_raw`, colour Red (255; 0; 0)
- **Pose display 2:** Topic `/perception/puzzle_poses`, colour Green (0; 255; 0)
- Arrow settings for both: Shaft Length 0.1, Shaft Radius 0.01, Head Length 0.05, Head Radius 0.02
**Expected behaviour:**
- Both red and green arrows appear at the same position when marker is still
- Red arrow jumps ahead of green arrow when marker is moved quickly
- Green arrow smoothly follows and catches up after movement stops
Save the RViz config for future use:
```
File → Save Config As → ~/ros2_ws/src/perception_mapping/config/perception_debug.rviz
```
 
---
 
## Summary of what was completed
 
| Task | Status | Evidence |
|---|---|---|
| ArUco detector using RealSense (not webcam) | ✅ | Subscribed to `/camera/camera/color/image_raw` |
| Raw pose publishing at 30 Hz | ✅ | `ros2 topic hz /perception/puzzle_wall_pose` |
| Moving average filter node running | ✅ | `ros2 node list` shows `/pose_filter_node` |
| Filtered pose publishing at 30 Hz | ✅ | `ros2 topic hz /perception/puzzle_poses` |
| Filter smoothing visible | ✅ | Filtered values lag raw values on marker movement |
| TF tree correct | ✅ | `camera_optical_frame → puzzle_wall` at 30 Hz |
| RViz arrows visible and diverging on movement | ✅ | Red (raw) and green (filtered) arrows in RViz |
 
---

***
## Watch the Demo!
Right click to 'Open Link in New Tab'

[![Watch the demo](https://img.youtube.com/vi/ks8dwAbhXcg/0.jpg)](https://www.youtube.com/watch?v=ks8dwAbhXcg)


**Key Features:**

**Debug Viewer** (`/perception/image_debug`)
Annotated camera feed from `aruco_detector_node`.
| Feature | Description |
|---|---|
| Marker detection boxes | Coloured squares drawn using `cv2.aruco.drawDetectedMarkers()` confirming successful corner detection |
| Coordinate axes | Small X/Y/Z axes drawn with `cv2.drawFrameAxes()` showing each marker’s estimated 3D orientation |
| Status text | `IDs: [0, 1, 2, 3] \| OK` confirms all 4 corner markers are detected and used for puzzle wall pose fusion |

**RVIz Pose Visualisation**
| Arrow | Topic | Description |
|---|---|---|
| Red arrow | `/perception/puzzle_poses_raw` | Raw unfiltered puzzle wall pose directly from the ArUco detector |
| Green arrow | `/perception/puzzle_poses` | Moving-average filtered pose from `pose_filter_node` |

Key Observations:
- The arrows are nearly overlapping because the board is relatively stationary
- During fast movement:
  - **Red** responds immediately
  - **Green** lags slightly due to filtering
- Arrow orientation represents the puzzle wall’s facing direction relative to the camera
- Slight angular offset confirms realistic non-perpendicular board alignment

**Raw Pose Output - Top Left Terminal**
_(`/perception/puzzle_wall_pose`)_
* Direct fused pose output from the ArUco detector in camera_optical_frame
* Quaternion orientation confirms the board is slightly tilted
* Values update continuously at approximately 30 Hz, verified via changing timestamps

**Filtered Pose Output - Top Right Terminal**
_(/perception/puzzle_poses)_
* Output after moving-average filtering in pose_filter_node
* Slight positional differences from raw pose are expected due to averaging across the last 7 frames
* Small deviation indicates slow board movement
* Larger lag becomes visible during rapid motion
* Matching timestamps confirm synchronized publishing at approximately 30 Hz

**TF Transform - Bottom Left Terminal**
_(camera_optical_frame → puzzle_wall)_
* TF transform broadcast by aruco_detector_node
This TF transform is consumed by:
* XR systems for virtual object anchoring
* Motion planning systems for robot trajectory generation
