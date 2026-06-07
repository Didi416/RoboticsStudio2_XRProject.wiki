# Calibration — Hand-Eye Calibration (Eye-in-Hand, UR3e + Intel RealSense D435i)
 
## Table of Contents (jump to main sections)
- **[Purpose / Objective](#purpose--objective)**
- **[Key Nodes, Topics, and Services](#key-nodes-topics-and-services)**
- **[System Diagram](#system-diagram)**
- **[Key Dependencies and Package Installation](#key-dependencies-and-package-installation)**
- **[Running the System](#running-the-system)**
- **[Commands Summary and Expected Outputs](#commands-summary-and-expected-outputs)**
- **[Troubleshooting & FAQs](#troubleshooting--faqs)**
- **[Calibration Output — Debug Viewer, GUI, Results](#calibration-output---debug-viewer-gui-results)**

---
 
## Purpose / Objective
 
This procedure performs **eye-in-hand hand-eye calibration** between the Intel RealSense D435i camera (mounted on the UR3e end-effector) and the robot base frame. The goal is to compute the static transform between `tool0` and `camera_color_optical_frame`, so that the perception subsystem knows exactly where the camera is relative to the robot at all times.
 
The calibration uses a **ChArUco board** as a reference target and the `easy_handeye2` framework to collect pose samples across multiple robot configurations, then solve for the camera-to-flange transform.
 
---
 
## Key Nodes, Topics, and Services
 
| Component | Type | Description |
|---|---|---|
| `ur_robot_driver` | Launch | Connects ROS 2 to the physical UR3e over RTDE |
| `ur_moveit.launch.py` | Launch | Starts MoveIt + RViz for motion planning visualisation |
| `realsense2_camera` | Launch | Publishes colour (and optional depth) frames from the D435i |
| `charuco_debug_viewer` | Node (`perception_mapping`) | Displays live camera feed with ChArUco detection overlay and TF publishing status |
| `calibrate.launch.py` | Launch (`perception_mapping`) | Starts the `easy_handeye2` calibration GUI (rqt) |
| `publish_calibration.launch.py` | Launch (`perception_mapping`) | Publishes the saved calibration result as a static TF |
| `tf2_echo` | CLI tool | Verifies TF transforms between any two frames |
| `/camera/camera/color/image_raw` | Topic | Raw colour image from the D435i (double-namespace) |
| `/camera/camera/color/camera_info` | Topic | Camera intrinsics |
| `camera_color_optical_frame` | TF frame | Camera optical frame (origin of perception) |
| `tracking_marker_frame` | TF frame | Detected ChArUco board pose in camera frame |
| `tool0` | TF frame | UR3e end-effector flange |
| `base_link` | TF frame | Robot base frame |
 
---
 
## System Diagram
 
```
[ Teach Pendant (Remote Control) ]
         |
         v
[ UR3e Robot Driver (RTDE) ] ─────────────────────────────┐
         |                                                  |
         v                                                  |
[ MoveIt / RViz ]          [ D435i Camera (on EEF) ]       |
         |                          |                       |
         |                  /camera/camera/color/image_raw  |
         |                          |                       |
         v                          v                       |
[ charuco_debug_viewer ] ←── image + camera_info            |
         |                                                  |
         | TF: tracking_marker_frame                        |
         v                                                  |
[ easy_handeye2 calibration GUI ] ─── collects samples ─── ┘
         |
         v
[ ~/.ros/easy_handeye/ur3e_eih_calib.calib ]
         |
         v
[ publish_calibration.launch.py ] ──► TF: tool0 → camera_color_optical_frame
```
 
---
 
## Key Dependencies and Package Installation
 
| Package | Purpose | Install / Source |
|---|---|---|
| `ur_robot_driver` | UR3e ROS 2 driver (RTDE) | `sudo apt install ros-humble-ur-robot-driver` |
| `ur_moveit_config` | MoveIt config for UR robots | `sudo apt install ros-humble-ur-moveit-config` |
| `realsense2_camera` | RealSense ROS 2 wrapper | `sudo apt install ros-humble-realsense2-camera` |
| `easy_handeye2` | Hand-eye calibration framework (GUI + solver) | `git clone https://github.com/marcoesposito1988/easy_handeye2` into `~/ros2_ws/src` |
| `perception_mapping` | Custom package — ChArUco viewer, calibration launch files | Project repo — already in `~/ros2_ws/src` |
| `tf2_ros` | TF2 utilities (`tf2_echo`, `static_transform_publisher`) | Ships with ROS 2 Humble |
 
After cloning any new packages:
 
```bash
cd ~/41069_ws
colcon build --symlink-install
source install/setup.bash
```
---
## Physical Setup Checklist 
Ensure you have thoroughly followed the Hardware instructions (Sections 3.1.1 - 3.1.3) on the Subsystem 1 Perception and Mapping homepage. Key important points to note: 
* D435i mounted rigidly on the UR3e end-effector, USB cable routed so it doesn't snag during movement 
* ChArUco board (7×5, 40mm squares, 30mm markers, DICT_4X4_50) taped/clamped flat and rigid on the table in the middle of the robot's reachable workspace 
* Robot powered on, brakes released, teach pendant in Remote Control mode with the External Control URCap program running (play button pressed) 
* Your laptop on the same network as the robot
 
---
 
## Running the System
 
Open **seven terminals** in order. Each must remain open until the step after it no longer needs it.
 
---
 
### Terminal 1 — UR3e Robot Driver
 
```bash
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur3e \
  robot_ip:=<YOUR_ROBOT_IP> \
  launch_rviz:=false
```
 
**What this does:** Establishes a real-time RTDE connection between ROS 2 and the UR3e controller. All joint state and command traffic flows through here.
 
---
 
### Terminal 2 — MoveIt
 
```bash
source /opt/ros/humble/setup.bash && source ~/41069_ws/install/setup.bash
 
ros2 launch ur_moveit_config ur_moveit.launch.py \
  ur_type:=ur3e \
  launch_rviz:=true
```
 
**What this does:** Launches the MoveIt motion planning stack and opens RViz. The 3D robot model in RViz should mirror the real robot's current pose. Leave this running throughout the calibration.
 
**Expected output:** RViz window opens. The UR3e model matches the real robot's pose.
 
---
 
### Terminal 3 — D435i Camera
 
```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
 
ros2 launch realsense2_camera rs_launch.py \
  enable_color:=true \
  enable_depth:=false \
  color_width:=1280 \
  color_height:=720 \
  color_fps:=30
```
 
**What this does:** Starts the RealSense driver and publishes the colour stream at 1280×720 @ 30 fps. Depth is disabled here because calibration only needs the colour channel.
 
**Verify the camera is publishing:**
 
```bash
ros2 topic hz /camera/camera/color/image_raw
```
 
Expected: `average rate: 30.0`. If the topic is silent, the camera may not be detected — check USB connection.
 
> **Note on the double namespace:** This camera publishes on `/camera/camera/...` (double namespace). This is normal for this RealSense configuration.
 
---
 
### Terminal 4 — ChArUco Debug Viewer
 
```bash
source /opt/ros/humble/setup.bash && source ~/41069_ws/install/setup.bash
 
ros2 run perception_mapping charuco_debug_viewer \
  --ros-args \
  -p image_topic:=/camera/camera/color/image_raw \
  -p info_topic:=/camera/camera/color/camera_info
```
 
**What this does:** Opens a live camera window with a HUD overlay showing marker detection status and TF publishing state. This is your visual confirmation that the camera can see the ChArUco board before you collect any calibration samples.
 
**Initial HUD (no board visible):**
 
```
ArUco markers:    0
ChArUco corners:  0
TF publishing:    NO  (red)
Status:           No markers detected
```
 
**Jog the robot** (switch pendant to Local mode) so the end-effector camera is pointing down at the ChArUco board on the table.
 
**Target HUD (board detected):**
 
```
ArUco markers:    6+   (green outlines on markers)
ChArUco corners:  10+  (green dots on corners)
Board pose:       x:+0.012  y:-0.034  z:+0.312 m
TF publishing:    YES  (green)
Status:           Board detected — TF publishing
```
 
> **Do not proceed to Terminal 5 until TF publishing shows YES.**
>
> If you only see grey outlines (rejected markers) but no green: the board is too far, there is too much glare, or the viewing angle is too oblique. Move closer and adjust.
 
---
 
### Terminal 5 — Verify TF Before Starting Calibration
 
```bash
ros2 run tf2_ros tf2_echo camera_color_optical_frame tracking_marker_frame
```
 
**What this does:** Checks that the camera-to-board transform is being published. If values print rapidly, the marker detection pipeline is wired up correctly.
 
Also verify the robot TF:
 
```bash
ros2 run tf2_ros tf2_echo base_link tool0
```
 
Both commands must print transform values. Press `Ctrl+C` to stop each. If either fails, stop and diagnose before continuing.
 
---
 
### Terminal 6 — Calibration Launch
 
First, confirm the calibration type is set to `eye_in_hand`:
 
```bash
cat ~/41069_ws/src/perception_mapping/launch/calibrate.launch.py | grep calibration_type
```
 
Must return `'eye_in_hand'`. If it shows `'eye_on_base'`, edit the file to correct it before proceeding.
 
Then launch:
 
```bash
source /opt/ros/humble/setup.bash && source ~/41069_ws/install/setup.bash
 
ros2 launch perception_mapping calibrate.launch.py freehand:=true
```
 
**What this does:** Opens the `easy_handeye2` rqt GUI. You will collect 15–20 pose samples by manually jogging the robot to different orientations, then solve for the calibration transform.
 
#### Sample Collection Loop (repeat 15–20 times)
 
| Step | Action |
|---|---|
| 1 | Switch pendant to **Local** mode |
| 2 | Jog end-effector to a new pose — vary tilt, twist, height while keeping the board visible in the debug viewer |
| 3 | Switch pendant back to **Remote Control** mode |
| 4 | Check debug viewer: `TF publishing: YES` and `ChArUco corners: 8+` |
| 5 | Wait 2 seconds for the robot to fully settle |
| 6 | Click **Take sample** in the GUI (button becomes active automatically when movement stops) |
| 7 | Verify the sample appears in the list, then go back to Step 1 |
 
**Good poses for eye-in-hand:** Tilt forward/back, left/right, twist clockwise/counter-clockwise. Vary height and lateral position. Each pose must look clearly different from the previous one.
 
After 15–20 samples, click **Save**. The calibration file is written to:
 
```
~/.ros2/easy_handeye/ur3e_eih_calib.calib
```
 
---
 
### Terminal 7 — Publish the Calibration Result
 
```bash
source /opt/ros/humble/setup.bash && source ~/41069_ws/install/setup.bash
 
ros2 launch perception_mapping publish_calibration.launch.py
```
 
**What this does:** Reads the saved `.calib` file and broadcasts the `tool0 → camera_color_optical_frame` static TF continuously so all other nodes can use it.
 
**Verify:**
 
```bash
ros2 run tf2_ros tf2_echo tool0 camera_color_optical_frame
```
 
The transform values should match what the GUI showed. If they match, calibration is complete and correct.
 
---
 
## Commands Summary and Expected Outputs
 
| Terminal | Command | Expected Output |
|---|---|---|
| T1 | `ros2 launch ur_robot_driver ur_control.launch.py ...` | `Robot connected to reverse interface. Ready to receive control commands.` |
| T2 | `ros2 launch ur_moveit_config ur_moveit.launch.py ...` | RViz opens; robot model matches real pose |
| T3 | `ros2 launch realsense2_camera rs_launch.py ...` | `average rate: 30.0` on `ros2 topic hz` |
| T4 | `ros2 run perception_mapping charuco_debug_viewer ...` | Live window; `TF publishing: YES` when board is visible |
| T5 | `ros2 run tf2_ros tf2_echo camera_color_optical_frame tracking_marker_frame` | Rapidly printing transform values |
| T6 | `ros2 launch perception_mapping calibrate.launch.py freehand:=true` | rqt GUI opens; samples collected |
| T7 | `ros2 launch perception_mapping publish_calibration.launch.py` | `tool0 → camera_color_optical_frame` TF verified |
 
---
 
## Troubleshooting & FAQs
 
**Q: The camera topic is silent / no `average rate` output.**
Check the USB cable connection. Try `ros2 topic list | grep camera` to confirm any topics are being published. Restart the camera launch.
 
**Q: The debug viewer shows only grey outlines, no green markers.**
The board is either too far away, under direct glare, or the viewing angle is too oblique (>45° from perpendicular). Move the robot closer and tilt the camera more toward the board.
 
**Q: `tf2_echo` for `base_link → tool0` fails with "could not find a connection".**
Terminal 1 (robot driver) may not have fully started yet, or the robot is not in Remote Control mode. Check the pendant and wait for Terminal 1's ready message.
 
**Q: The `Take sample` button stays greyed out.**
The robot has not settled. Wait a full 2 seconds after switching to Remote Control. The button auto-enables when TF movement drops below 3 mm / 3°.
 
**Q: The calibration type shows `eye_on_base` instead of `eye_in_hand`.**
The camera is on the end-effector (not fixed to the world), so `eye_in_hand` is required. Edit `calibrate.launch.py` and change the `calibration_type` parameter before relaunching.
 
**Q: The saved calibration values don't match `tf2_echo` after publishing.**
The wrong `.calib` file may be loaded. Check the path in `publish_calibration.launch.py` matches `~/.ros/easy_handeye/ur3e_eih_calib.calib`.
 
**Q: How many samples is enough?**
15–20 samples collected across a wide variety of orientations. Fewer samples or samples that are too similar in pose produce poor accuracy. Spread the poses out.
 
---
 
## Calibration Output - Debug Viewer, GUI, Results
<img src="https://github.com/user-attachments/assets/2e16b904-9dfe-44df-968c-318e432294bb" width="900"/>
