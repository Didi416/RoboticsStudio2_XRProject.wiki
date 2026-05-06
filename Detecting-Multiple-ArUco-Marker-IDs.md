# Detecting Multiple ArUco Marker IDs
 
---
 
## Purpose / Objective
 
This procedure runs the **multi-marker ArUco detection** pipeline in the `perception_mapping` package. The system detects multiple ArUco marker IDs simultaneously from a camera feed, estimates their 3D poses, and publishes pose data for downstream use by other subsystems (motion planning, XR overlay synchronisation).
 
Two camera configurations are supported:
- **Webcam** (USB) — via a bridge node that makes it look like a RealSense
- **Intel RealSense D435i** — native driver, with optional aligned depth
The depth extension upgrades pose estimation from 2D pixel-space to full 3D world coordinates using the aligned depth-to-colour stream.
 
---
 
## Key Nodes, Topics, and Services
 
| Component | Type | Description |
|---|---|---|
| `webcam_realsense_bridge` | Node (`perception_mapping`) | Captures webcam frames and republishes them on RealSense-compatible topics |
| `multi_aruco_detector` | Node (`perception_mapping`) | Detects multiple ArUco marker IDs, estimates poses, publishes TF and debug image |
| `monitor_poses.py` | Script | CLI monitor that prints live pose data for all detected markers |
| `realsense2_camera` | Launch | Native RealSense D435i driver; replaces the webcam bridge when using the camera |
| `rqt_image_view` | Node | GUI viewer for the annotated debug image |
| `/camera/color/image_raw` | Topic (subscribed) | Input colour image (remapped to double-namespace when using RealSense) |
| `/camera/color/camera_info` | Topic (subscribed) | Camera intrinsics |
| `/camera/aligned_depth_to_color/image_raw` | Topic (subscribed, depth mode only) | Aligned depth frame |
| `/aruco/debug_image` | Topic (published) | Annotated image with marker outlines, axes, and IDs drawn |
| Marker TF frames | TF (published) | One TF frame per detected marker ID (e.g., `aruco_marker_0`, `aruco_marker_1`) |
 
**Tracked marker IDs (default):** `[0, 1, 2, 3, 10]`
 
---
 
## System Diagram
 
```
┌─────────────────────────────────────────┐
│           Camera Source                 │
│                                         │
│  [Webcam] ──► webcam_realsense_bridge   │
│       OR                                │
│  [RealSense D435i] ──► rs_launch.py     │
└──────────────────┬──────────────────────┘
                   │
         /camera/color/image_raw
         /camera/color/camera_info
         /camera/aligned_depth_to_color/image_raw  (depth mode)
                   │
                   v
        [ multi_aruco_detector ]
           - Detects IDs [0,1,2,3,10]
           - Estimates 2D or 3D pose
           - Publishes TF per marker
                   │
          ┌────────┴─────────┐
          │                  │
    /aruco/debug_image    TF frames
          │             (per marker ID)
          v                  │
  [ rqt_image_view ]   [ monitor_poses.py ]
  (visual annotation)  (CLI pose readout)
```
 
---
 
## Key Dependencies and Package Installation
 
| Package | Purpose | Install |
|---|---|---|
| `perception_mapping` | Custom package containing all detector nodes | Project repo — already in `~/ros2_ws/src` |
| `realsense2_camera` | RealSense ROS 2 driver | `sudo apt install ros-humble-realsense2-camera` |
| `opencv-contrib-python` | ArUco detection (Python OpenCV) | `pip3 install opencv-contrib-python` |
| `rqt_image_view` | GUI image viewer | `sudo apt install ros-humble-rqt-image-view` |
| `tf2_ros` | TF2 broadcasting and lookup | Ships with ROS 2 Humble |
 
After any source changes to `perception_mapping`, rebuild:
 
```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select perception_mapping
source install/setup.bash
```
 
---
 
## Running the System
 
### Option A — Webcam (4 terminals)
 
#### Terminal 1 — Webcam Bridge
 
```bash
source ~/.bashrc
source ~/ros2_ws/install/setup.bash
 
ros2 run perception_mapping webcam_realsense_bridge
```
 
**What this does:** Captures frames from the system's USB webcam and republishes them on `/camera/color/image_raw` and `/camera/color/camera_info`, making the detector agnostic to the actual camera hardware.
 
**Expected output:** Silent after startup (publishing continuously in the background).
 
---
 
#### Terminal 2 — Multi-Marker Detector
 
```bash
source ~/.bashrc
source ~/ros2_ws/install/setup.bash
 
ros2 run perception_mapping multi_aruco_detector
```
 
**What this does:** Subscribes to the camera topics, runs ArUco detection on each frame, estimates the pose of each detected marker, and publishes TF frames and an annotated debug image.
 
**Expected output:** Silent after startup. Pose TFs are published whenever markers are in frame.
 
---
 
#### Terminal 3 — Pose Monitor
 
```bash
source ~/.bashrc
source ~/ros2_ws/install/setup.bash
 
python3 ~/ros2_ws/monitor_poses.py
```
 
**What this does:** A simple CLI script that reads TF pose data for each tracked marker ID and prints it to the terminal in real time. Useful for confirming detection without opening a GUI.
 
**Expected output:** Live printout of x/y/z position and quaternion orientation for each detected marker. Markers not in view will show as not detected.
 
---
 
#### Terminal 4 — Debug Image Viewer
 
```bash
source ~/.bashrc
source ~/ros2_ws/install/setup.bash
 
ros2 run rqt_image_view rqt_image_view
```
 
**What this does:** Opens a GUI window. Select `/aruco/debug_image` from the dropdown to see the live annotated camera feed with coloured squares drawn around each detected marker, 3D axes, and marker IDs labelled.
 
---
 
### Option B — Intel RealSense D435i (4 terminals, no depth)
 
Only Terminal 1 changes. Terminals 3 and 4 are identical to Option A.
 
#### Terminal 1 — RealSense Driver (replaces webcam bridge)
 
```bash
source ~/.bashrc
source ~/ros2_ws/install/setup.bash
 
ros2 launch realsense2_camera rs_launch.py
```
 
**What this does:** Starts the native RealSense driver. The camera publishes on the double-namespace (`/camera/camera/...`), so the detector must be remapped.
 
#### Terminal 2 — Detector with Topic Remapping
 
```bash
source ~/.bashrc
source ~/ros2_ws/install/setup.bash
 
ros2 run perception_mapping multi_aruco_detector --ros-args \
  -r /camera/color/image_raw:=/camera/camera/color/image_raw \
  -r /camera/color/camera_info:=/camera/camera/color/camera_info
```
 
**What `--ros-args -r` does:** Remaps the topic names the node subscribes to. The detector expects `/camera/color/image_raw` but the RealSense driver publishes on `/camera/camera/color/image_raw` (double namespace). This flag redirects the subscription without changing any code.
 
---
 
### Option C — Intel RealSense with Aligned Depth (4 terminals)
 
Depth adds 3D world-frame pose estimation (Z distance in metres) instead of just 2D pixel-space estimation.
 
Rebuild first if you've added depth support since the last build:
 
```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select perception_mapping
source install/setup.bash
```
 
#### Terminal 1 — RealSense with Aligned Depth
 
```bash
source ~/.bashrc && source ~/ros2_ws/install/setup.bash
 
ros2 launch realsense2_camera rs_launch.py align_depth.enable:=true
```
 
**What `align_depth.enable:=true` does:** Enables the depth stream and aligns it to the colour frame, so each colour pixel has a corresponding depth value. This is required for 3D pose estimation.
 
#### Terminal 2 — Detector with All Three Topics Remapped
 
```bash
source ~/.bashrc && source ~/ros2_ws/install/setup.bash
 
ros2 run perception_mapping multi_aruco_detector --ros-args \
  -r /camera/color/image_raw:=/camera/camera/color/image_raw \
  -r /camera/color/camera_info:=/camera/camera/color/camera_info \
  -r /camera/aligned_depth_to_color/image_raw:=/camera/camera/aligned_depth_to_color/image_raw
```
 
**What this does:** Same as Option B, with the additional depth topic remapped so the detector can read Z values per detected marker.
 
**Expected startup output:**
 
```
[INFO] [multi_aruco_detector]: Multi-ArUco detector ready (with depth). Tracking IDs: [0, 1, 2, 3, 10]
[INFO] [multi_aruco_detector]: Camera intrinsics received. fx=... fy=... cx=... cy=...
```
 
#### Terminals 3 and 4
 
Same as Option A — `monitor_poses.py` and `rqt_image_view`.
 
---
 
## Commands Summary and Expected Outputs
 
| Terminal | Command | Expected Output / Action |
|---|---|---|
| T1 (webcam) | `ros2 run perception_mapping webcam_realsense_bridge` | Silent — publishing in background |
| T1 (RealSense) | `ros2 launch realsense2_camera rs_launch.py` | Camera driver starts, topics available |
| T1 (depth) | `rs_launch.py align_depth.enable:=true` | Depth stream enabled and aligned |
| T2 (webcam) | `ros2 run perception_mapping multi_aruco_detector` | Silent — detecting on each frame |
| T2 (RealSense) | `multi_aruco_detector --ros-args -r ...` | Detector ready; remapped topics |
| T2 (depth) | `multi_aruco_detector --ros-args -r ... -r depth ...` | `Multi-ArUco detector ready (with depth)` |
| T3 | `python3 ~/ros2_ws/monitor_poses.py` | Live pose printout per marker |
| T4 | `ros2 run rqt_image_view rqt_image_view` | GUI window; select `/aruco/debug_image` |
 
---
 
## Troubleshooting & FAQs
 
**Q: Terminal 2 shows no output and no markers are detected.**
Verify the camera is publishing first: `ros2 topic list | grep camera`. If the topics are on the double-namespace (`/camera/camera/...`) and you're not running with `--ros-args -r`, the detector is subscribed to the wrong topics. Use the remapping flags in Option B/C.
 
**Q: `rqt_image_view` shows a black screen or "no image".**
Select `/aruco/debug_image` from the dropdown — it doesn't auto-select. Also confirm Terminal 2 is running.
 
**Q: `monitor_poses.py` prints nothing even though markers are in view.**
The script reads TF frames. If the detector started but no TF frames are being published, check that camera intrinsics were received (look for the `fx=...` line in Terminal 2's output). If camera_info was never received, the detector cannot compute pose.
 
**Q: Depth option shows no 3D pose, only 2D.**
Confirm `align_depth.enable:=true` was passed and that the third remapping (`aligned_depth_to_color`) was included. The depth topic must be present before the detector starts.
 
**Q: Some marker IDs are detected but not others.**
Marker IDs outside the tracked set `[0, 1, 2, 3, 10]` are ignored. Print the actual detected IDs via `ros2 topic echo /aruco/debug_image` won't help here — check the pose monitor or add a `ros2 run tf2_tools view_frames` to see which TF frames are being published.
 
**Q: After rebuilding, the old node behaviour persists.**
Run `source install/setup.bash` after every `colcon build`. Without re-sourcing, the shell still points to the old compiled artefacts.
