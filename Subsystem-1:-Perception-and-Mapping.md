# ArUco Marker Detection and Calibration

_Hi! :)_

_I'm Amadee, and I'll be taking you through the detection of the real world state through ArUco marker detection._

***

## Table of Contents (jump to main sections)
- **[Subsystem Overview](#1-subsystem-overview)**
- **[Integration Overview](#integration-overview)**
- **[Dependencies](#2-dependencies)**
  - [Hardware](#21-hardware)
  - [Computing Specs](#22-computing-specs)
  - [Software](#23-software)
- **[Installation](#3-installation)**
  - [Hardware](#31-hardware)
  - [Software](#32-software)
- **[Running the System](#4-running-the-system)**
- **[Subsystem Specifics](#5-subsystem-specifics)**
  - [Key Nodes / Topics / Files / TF Frames](#51-key-nodes--topics--files--tf-frames)
  - [Inputs and Outputs](#52-inputs-and-outputs)
  - [Configurable Settings or Important Parameters](#53-configurable-settings-or-important-parameters)
  - [Known Limitations or Assumptions](#55-known-limitations-or-assumptions)

***

## 1. Subsystem Overview
The Perception & Mapping subsystem is responsible for giving the system "eyes" - it determines where the robot is relative to the puzzle workspace, detects the physical state of puzzle elements in real time, and streams that information to the Motion Planning subsystem and the Unity XR environment. Without it, neither the robot nor the XR overlay has any grounded understanding of the physical world.

It does this in three sequential layers: first establishing the camera-to-robot spatial relationship (calibration), then detecting and tracking puzzle markers (multi-ArUco detection), then transforming and publishing those poses in a format usable by every other part of the system (pose publishing and Unity sync).

**Key Features / Subsystem List**

The subsystem is built around three core capabilities that work sequentially: calibrate first, then detect, then integrate. Here is a brief overview of the key features:
* **Hand-Eye Calibration** — Computes the precise physical offset between the camera and the robot's end-effector, so the system always knows exactly where the camera is pointing relative to the robot.
* **Multi-ArUco Marker Detection** — Detects multiple ArUco markers on the puzzle elements simultaneously from the camera feed, estimating each marker's real-world position and publishing it for use by other subsystems.
* **Pose Publishing & Unity Synchronisation** — Transforms detected marker poses into the robot's coordinate frame and streams them as structured data to Unity at ~30 Hz, keeping the XR overlay and physical robot in sync.

***
## Integration Overview 
| Subsystem | How Subsystem 1 Integrates | What Subsystem 1 Provides | What Happens Without It |
|---|---|---|---|
| **Subsystem 2 — Motion & Planning** | Provides real-world puzzle pose information used for robot trajectory planning and coordinate transformations. | Filtered puzzle wall pose, calibrated TF transforms, and spatial awareness for MoveIt planning. | The robot can only execute predefined motions and cannot dynamically interact with the physical puzzle board. |
| **Subsystem 3 — Interaction & Execution (Unity VR)** | Supplies puzzle state and environmental feedback used to drive execution logic and VR interactions. | Detection status, puzzle state updates, and real-time perception data. | Unity loses awareness of the physical puzzle state and interactions become fully scripted rather than perception-driven. |
| **Subsystem 4 — Advanced Capabilities (XR / ROS Bridge)** | Enables synchronisation between the physical puzzle board and the XR digital twin environment. | Real-time Unity pose stream, ArUco-based tracking, and calibrated spatial alignment data. | The VR environment loses alignment with the real-world puzzle board and the digital twin can no longer remain spatially anchored. |

***


## 2. Dependencies

### 2.1. Hardware
* UR3e collaborative robot arm
* IntelRealSense D435i RGB-D camera (mounted on end-effector)
* USB cable for RGB-D camera
     * USB-A to USB-C
     * Blue USB port (3.0) to ensure faster data transfer speeds
* Custom camera end-effector mount (for eye-in-hand calibration)
     * [camera mount - top half](https://studentutsedu-my.sharepoint.com/:u:/g/personal/amadee_r_thotawatta_student_uts_edu_au/IQBx9Te3tA4KTKvqIa4rejk8AVKWQJi0JvIZdeXQHxV_rGw?e=CM1xff)
     * [camera mount - bottom half](https://studentutsedu-my.sharepoint.com/:u:/g/personal/amadee_r_thotawatta_student_uts_edu_au/IQD569Kw9nuDSLbx-6OD_14lAXXpIly3FFWNQWE5ShTL7uw?e=Xzef1u)
* ChAruCo calibration board - 7×5 grid, 40mm squares, 30mm markers, DICT_4X4_50 dictionary
* ArUco markers — printed and attached to puzzle elements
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
* Python 3 (3.10.12)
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

#### 3.1.4. ArUco Markers 
The detection pipeline tracks the following marker IDs by default:
 
| Marker ID | Puzzle Element |
|---|---|
| 1 | *(assign to puzzle element — white egg)* |
| 2 | *(assign to puzzle element — green egg)* |
| 3 | *(assign to puzzle element — purple egg)* |
| 4 | *(assign to puzzle element — blue egg)* |
| 5 | *(assign to puzzle element — top left puzzle wall corner)* |
| 6 | *(assign to puzzle element — top right puzzle wall corner)* |
| 7 | *(assign to puzzle element — bottom right puzzle wall corner)* |
| 8 | *(assign to puzzle element — bottom left puzzle corner)* |

* Print each marker at a size appropriate for the camera's working distance — markers that are too small at the expected Z distance will not be detected reliably
* Attach markers flat and squarely to their respective puzzle elements — warping or oblique mounting reduces detection accuracy
* Use the same ArUco dictionary as the calibration board: **DICT_4X4_50**

**Tip:** Generate and print markers using the OpenCV ArUco generator or an online tool such as [https://chev.me/arucogen/](https://chev.me/arucogen/). Select dictionary `4x4_50` and the required ID.


### 3.2. Software
#### 3.2.1. Prerequisites
Confirm the following are already installed before proceeding:
* Ubuntu 22.04 
* ROS 2 Humble 
* Python 3 (3.10.12)
* `colcon` build tool
* Git Hub
* Intel RealSense
     * Ensure Intel RealSense SDK and ROS2 Driver/Wrapper are version 2.57.7

#### 3.2.2. Create the ROS 2 Workspace
If you do not already have a workspace:
 
```bash
mkdir -p ~/ros2_ws/src
cd ~/41069_ws
```

#### 3.2.3. Clone Required Packages 
Run the following from inside `~/41069_ws/src`:
 
```bash
cd ~/41069_ws/src
```
 
**UR Robot Driver** (if not already installed via apt):
 
```bash
git clone -b humble https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver.git
```
 
**easy_handeye2** (hand-eye calibration framework):
 
```bash
git clone https://github.com/marcoesposito1988/easy_handeye2.git
```
 
**ROS-TCP-Connector** (Unity bridge):
 
```bash
git clone https://github.com/Unity-Technologies/ROS-TCP-Connector.git
```
 
**perception_mapping** (project package — clone from the project repository):
 
```bash
git clone https://github.com/Didi416/RoboticsStudio2_XRProject.git perception_mapping
```

#### 3.2.4. Install ROS 2 Binary Packages 
```bash
sudo apt update
 
# UR robot driver and MoveIt config
sudo apt install -y ros-humble-ur-robot-driver
sudo apt install -y ros-humble-ur-moveit-config
 
# RealSense camera driver
sudo apt install -y ros-humble-realsense2-camera
 
# RQT image viewer
sudo apt install -y ros-humble-rqt-image-view
 
# TF2 tools (view_frames, tf2_echo)
sudo apt install -y ros-humble-tf2-tools
 
# evince PDF viewer (for view_frames output)
sudo apt install -y evince
```

#### 3.2.5. Build the Workspace
```bash
cd ~/41069_ws
 
colcon build --symlink-install
 
source install/setup.bash
```
 
To build only the perception package (faster during development):
 
```bash
colcon build --packages-select perception_mapping --symlink-install
 
source install/setup.bash
```
 
> **Add to `.bashrc` to avoid sourcing manually every session:**
> ```bash
> echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
> source ~/.bashrc
> ```

#### 3.2.6. Setup on the Teach Pendant 
For the perception subsystem to work with the physical UR3e, the **External Control URCap** must be installed and running on the robot controller:
 
1. Install the External Control URCap on the UR3e controller (refer to the UR robot driver documentation for the installation file)
2. On the teach pendant, create a new program with the **External Control** node
3. Set the host PC IP in the URCap settings to match your laptop's LAN IP
4. Before running any ROS launch file that connects to the robot, press **Play** on the teach pendant to start the External Control program
5. Switch the pendant to **Remote Control** mode when prompted by the calibration procedure


***
## 4. Running the System
### Key Functionalities
[Detecting Multiple ArUco Marker IDs](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Detecting-Multiple-ArUco-Marker-IDs)

[Eye-in-Hand Calibration](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Eye%E2%80%90in%E2%80%90Hand-Calibration)

[Physical to VR Environment Synchronisation](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Physical-to-VR-Environment-Synchronisation)

[Filtered Pose - Moving Average](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Filtered-Pose-%E2%80%90-Moving-Average)

[Live Camera Feed Integration](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Unity-Live-Camera-Feed-Integration)

[Egg Puzzle Solved - Verification](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Egg-Puzzle-Solved-Verification)

[VR Physical Synchronisation](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/VR-Physical-Synchronisation)

***
## 5. Subsystem Specifics 
### 5.1. Key Nodes / Topics / Files / TF Frames
#### 5.1.1. Key Nodes
| Node | Package | Role |
|---|---|---|
| `charuco_debug_viewer` | `perception_mapping` | Live visual quality gate during calibration |
| `webcam_realsense_bridge` | `perception_mapping` | Adapts USB webcam to RealSense-compatible topics for dev/testing |
| `multi_aruco_detector` / `aruco_detector_node` | `perception_mapping` | Core detection node — detects marker IDs, estimates poses, publishes TF and debug image |
| `calibration_publisher` | `perception_mapping` | Broadcasts saved hand-eye calibration result as a static TF at runtime |
| `puzzle_wall_pose_publisher` | `perception_mapping` | Fuses marker detections into a single puzzle wall pose; publishes in two frames and as JSON for Unity |
| `static_transform_publisher` | `tf2_ros` | Simulates robot TF chain during independent testing (no physical robot needed) |
| `ros_tcp_endpoint` | `ros_tcp_endpoint` | TCP server bridging ROS to Unity |

#### 5.1.2. Key Topics
| Topic | Direction | Description |
|---|---|---|
| `/camera/color/image_raw` | Subscribed | Raw colour image from camera |
| `/camera/color/camera_info` | Subscribed | Camera intrinsic parameters |
| `/camera/aligned_depth_to_color/image_raw` | Subscribed (optional) | Aligned depth stream for 3D pose estimation |
| `/aruco/debug_image` / `/perception/image_debug` | Published | Annotated camera feed with marker overlays |
| `/perception/puzzle_wall_pose` | Published | Puzzle wall pose in `camera_optical_frame` |
| `/perception/puzzle_wall_pose_base` | Published | Puzzle wall pose in `base_link` frame |
| `/perception/unity_sync` | Published | JSON pose data for Unity at ~30 Hz |
| `/perception/detection_status` | Published | JSON with detected IDs, filter state, and `OK` / `LOST` status |

#### 5.1.3. Key Files
| File | Description |
|---|---|
| `~/.ros2/easy_handeye/ur3e_eih_calib.calib` | Saved hand-eye calibration result (translation + quaternion) |
| `calibrate.launch.py` | Launches the `easy_handeye2` calibration GUI |
| `publish_calibration.launch.py` | Reads `.calib` file and broadcasts it as a static TF |
| `monitor_poses.py` | CLI script for live pose readout per marker ID |

#### 5.1.4. TF Frames

| Frame | Source | Role |
|---|---|---|
| `world` → `base_link` | Robot driver (or fake static TF in testing) | Root of the TF chain |
| `base_link` → `tool0` | Robot driver (dynamic; joint-dependent) | End-effector flange position |
| `tool0` → `camera_optical_frame` | `calibration_publisher` (static) | Camera-to-flange offset from hand-eye calibration |
| `camera_optical_frame` → `aruco_marker_N` | `aruco_detector_node` | Per-marker pose in camera frame |
| `camera_optical_frame` → `puzzle_wall` | `puzzle_wall_pose_publisher` | Fused puzzle wall pose |

### 5.2. Inputs and Outputs 
#### 5.2.1. Inputs
| Input | Source | Notes |
|---|---|---|
| Colour image stream | D435i / webcam | `1280×720 @ 30 fps` |
| Camera intrinsics | `camera_info` topic | Published by camera driver |
| Aligned depth stream | D435i (optional) | Required for 3D metric pose estimation |
| Robot joint states / TF | UR3e driver or fake static TF | Needed to transform poses into `base_link` frame |
| Saved calibration file | `ur3e_eih_calib.calib` | Must exist before `calibration_publisher` is launched |
| ArUco marker sheets | Physical puzzle elements | IDs 1-8 required for pose publishing |

#### 5.2.2. Outputs
| Output | Consumer | Notes |
|---|---|---|
| `tool0 → camera_optical_frame` TF | All subsystems | Static; published continuously from calibration file |
| Per-marker TF frames | Motion planning, XR overlay | One frame per detected ID |
| `/perception/puzzle_wall_pose` | Motion planning subsystem | Pose in camera frame |
| `/perception/puzzle_wall_pose_base` | Motion planning subsystem | Pose in robot base frame — directly usable for trajectory planning |
| `/perception/unity_sync` (JSON) | Unity XR app via `ros_tcp_endpoint` | Left-handed Y-up coordinates; includes status and confidence |
| `/perception/detection_status` (JSON) | Any subscriber; diagnostic | `OK` / `LOST` flag + detected IDs |
| `/perception/image_debug` | `rqt_image_view` / developer | Visual confirmation of detection |

### 5.3. Configurable Settings or Important Parameters
| Parameter | Where to Set | Default | Notes |
|---|---|---|---|
| Tracked marker IDs | `aruco_detector_node` / `multi_aruco_detector` source | `[1, 2, 3, 4, 5, 6, 7, 8]` | IDs 1-8 required for pose publishing |
| ArUco dictionary | `aruco_detector_node` source | `DICT_4X4_50` | Must match the printed markers exactly |
| Camera resolution | `rs_launch.py` args | `1280×720 @ 30 fps` | Higher resolution improves detection at distance but increases CPU load |
| Calibration type | `calibrate.launch.py` | `eye_in_hand` | Must be `eye_in_hand` — camera is on the end-effector, not fixed to the world |
| Calibration file path | `publish_calibration.launch.py` | `~/.ros/easy_handeye/ur3e_eih_calib.calib` | Must point to the correct saved file |
| Fake `tool0` Z height | `static_transform_publisher` (testing only) | `0.5 m` | Only used in simulation; irrelevant with physical robot |
| `ROS_IP` for Unity bridge | `ros_tcp_endpoint` launch arg | `127.0.0.1` | Change to LAN IP if Unity runs on a separate machine |
| Minimum ChArUco corners for calibration sample | `charuco_debug_viewer` / `easy_handeye2` | `8+` corners | Fewer corners → noisier sample → worse calibration accuracy |
| Minimum calibration samples | `easy_handeye2` GUI | `15–20` | Fewer samples or low pose diversity → poor accuracy |
| Depth alignment | `rs_launch.py` | Disabled by default | Enable with `align_depth.enable:=true` for full 3D metric pose |


### 5.5. Known Limitations or Assumptions
| Category | Limitation / Assumption | Impact |
|---|---|---|
| Calibration | Calibration must be redone if the camera is physically moved. | Any shift in the camera mount invalidates the saved transform and reduces pose accuracy. |
| Lighting | ArUco detection is sensitive to glare, shadows, and inconsistent lighting. | Poor lighting can cause unstable or failed marker detection. |
| Marker Visibility | All four required markers (IDs `0–3`) must be simultaneously visible. | Partial visibility results in `"status": "LOST"` and no pose output. |
| Marker Scaling | The system assumes markers are printed at the correct physical size. | Incorrect scaling causes inaccurate depth estimation and pose errors. |
| RealSense Driver | The D435i publishes topics under `/camera/camera/...`. | Manual ROS topic remapping is required for subscriber nodes. |
| Calibration Sampling | Calibration accuracy depends on diverse sample orientations. | Low pose diversity produces less accurate hand-eye calibration. |
| Unity Coordinate Mapping | ROS-to-Unity coordinate remapping is hardcoded. | Different Unity scene conventions require code modification. |
| Dynamic Recalibration | No automatic recalibration exists during runtime. | Camera mount movement during operation cannot be automatically corrected. |
