# 🐸 Subsystem 3: VR Environment and User Experience
 
> Hi! I'm Angie, and I'll be taking you through the design of the VR environment in Unity.
 
> [!NOTE]
> **Scope of this page:** Focuses on the Unity VR environment, including player interactions, puzzle logic, user interface systems and VR configuration. Components related to Arduino wiring, ROS nodes, robot motion planning and hardware assembly are managed by separate subsystems and are therefore referenced where relevant for integration.
 
---
 
## 1. Project Overview
 
This subsystem implements the **VR player interaction and game world execution layer** for a robot-assisted escape room experience built in Unity. The player uses a Meta Quest VR headset and controllers to explore puzzle rooms, collect clues and operate a robot arm control panel, with virtual actions triggering real-world functions. The Unity VR world handles all player-facing interaction, puzzle logic, randomisation and feedback.
 
**Key features:**
- XR controller interactions (point-ray interactor, trigger/grab objects and socket snapping)
- Three interactive puzzle rooms:
  - Puzzle Room 1: Button Matrix (Frog Croak Code)
  - Puzzle Room 2: Lily Pad Slider Grid
  - Puzzle Room 3: Egg Sorting

<img width="280" height="230" alt="1" src="https://github.com/user-attachments/assets/e6a2283c-ad4d-475c-8770-7fe94a4e52c9" /> <img width="280" height="230" alt="2" src="https://github.com/user-attachments/assets/ebd6bec1-6d11-43d9-b25d-047db6d19370" /> <img width="280" height="230" alt="3" src="https://github.com/user-attachments/assets/942ee787-f953-48de-ba3f-f3efbb7ec103" />
 
- Randomised puzzle states at each game start (e.g., egg positions, lily pad paths, croak counts)
- Robot arm control panel (world-space GUI for puzzle selection, reset, robot position homing and singularity warnings)
- Frog guide system (introduction dialogue, contextual hints and follow-camera UI panel)

<img width="360" height="280" alt="4" src="https://github.com/user-attachments/assets/37f30d40-a209-4d94-a34e-79da357d331c" /> <img width="360" height="280" alt="5" src="https://github.com/user-attachments/assets/ad2eebe1-92f6-4bbf-9bbb-b1831ddffa26" />
 
---
 
## Integration
 
Subsystem 3 acts as the **execution hub**, sitting between perception, planning and the VR interface. It does **not** own the hardware, ROS nodes or motion planning — it consumes and publishes only.
 
```
[Subsystem 1: Perception]                     [Subsystem 4: Arduino / ROS Bridge]
         ↓                                                      ↓
         └──────────────► Subsystem 3 (Unity VR) ◄──────────────┘
                                    ↓
                      [Subsystem 2: Motion and Planning]
```
 
| Subsystem | They Own | Subsystem 3 Role |
|---|---|---|
| [Subsystem 1 — Perception and Mapping](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-1:-Perception-and-Mapping) | ArUco marker detection, real-world puzzle state verification | Receives verified puzzle completion states to confirm real-world solve in VR |
| [Subsystem 2 — Motion and Planning](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning) | MoveIt2, joint configs, hover/face positions, `puzzle_task.py` | VR GUI publishes robot position requests via `/robot_gui/command` |
| [Subsystem 4 — VR–ROS Interface](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)) | Arduino wiring, serial protocol, ROS bridge node, all puzzle board topics | Unity subscribes to puzzle board topics to mirror real-world state into VR |
 
> [!NOTE]
> Arduino wiring, ROS node setup and robot motion planning are documented in their respective subsystem wikis above — not here.
 
### What Subsystem 3 Receives (from Subsystem 4)
 
| Topic | How Unity Uses It |
|---|---|
| `/puzzle_board/buttons` | Mirrors real button presses → `ButtonMatrixPanel.PressButton()` |
| `/puzzle_board/joystick` | Moves LED cursor → `LEDMatrixPanel.MoveUp/Down/Left/Right()` |
| `/puzzle_board/leds` | Mirrors Arduino LED states → `SetLEDStatesFromROS()` |
| `/puzzle_board/display` | Syncs SSD display text → `SetDisplayFromROS()` |
| `/puzzle/generation` | Syncs generated code to frog croaks + lily pad end point |
| `/puzzle_board/state` | Marks puzzles solved/failed in `PuzzleBoardManager` |
 
### What Subsystem 3 Publishes (to Subsystem 2)
 
| Topic | When | Command Values |
|---|---|---|
| `/robot_gui/command` | VR GUI button pressed | `hover`, `face_board`, `face_eggs` |
 
| VR Button | Command Sent | Subsystem 2 Executes |
|---|---|---|
| Reset Position | `hover` | Robot moves to safe hover joint config |
| Puzzle Board | `face_board` | Robot faces puzzle board (WALL_JOINTS) |
| Egg Puzzle | `face_eggs` | Robot faces egg sorting area (FLOOR_JOINTS) |
 
### Puzzle State Verification Flow
 
```
Physical puzzle solved on Arduino board
→ [Subsystem 4] Validates → publishes to /puzzle_board/state
→ [Subsystem 1] ArUco markers confirm real-world state
→ [Subsystem 3] ROSPuzzleBridge receives state
→ PuzzleBoardManager marks puzzle solved in VR
→ RGB status light updates
→ RFIDReader checks all complete on card tap
→ FrogGuideManager plays victory or incomplete sequence
```
 
---
 
## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Dependencies](#2-dependencies)
3. [Installation](#3-installation)
4. [Running the System](#4-running-the-system)
5. [Subsystem Specifics](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Puzzle-Rooms-Overview)
6. [Troubleshooting & FAQs](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Puzzle-Rooms-Overview)
---
 
## 2. Dependencies
 
### Hardware
 
> [!NOTE]
> The only hardware Subsystem 3 requires directly is the Meta Quest headset. Arduino, robot arm and puzzle board hardware are documented in [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)).
 
- **Meta Quest headset** (Quest 2 / Quest 3) connected via **PC Link** (USB-C or Air Link)
- Development machine running **Linux (Ubuntu 22.04)**
### Computing Specs (recommended)
- CPU: Intel i7 / AMD Ryzen 7 or better
- RAM: 16GB minimum, 32GB recommended
- OS: Ubuntu 22.04 LTS
- Unity: **Unity 6.3 LTS (6000.3.10f1)**
- Build Platform: **Android** (Meta Quest target)
### Software
- **Unity 6.3 LTS (6000.3.10f1)** — [download](https://unity.com/releases/unity-6)
- **XR Interaction Toolkit 3.x** — via Unity Package Manager
- **OpenXR Plugin** — via Unity Package Manager
- **Input System** — via Unity Package Manager
- **TextMeshPro** — included with Unity, imported via Package Manager
- **Meta Quest Link** [app](https://www.meta.com/en-gb/help/quest/1517439565442928/) — for PC Link connection on Linux
- **Android Build Support** module — installed via Unity Hub
- **ROS TCP Connector** — [(see Installation)](http://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)#ROS-TCP-Connectorros-tcp-endpoint-for-ros2-main-ros2-branch)
---
 
## 3. Installation
 
### Hardware Setup
1. Connect the Meta Quest headset to your Linux machine via USB-C cable
2. Put on the headset and **enable Quest Link** from the Quest home menu
3. Confirm the PC is detected and allow the connection from inside the headset
> [!WARNING]
> Always activate Quest Link **before** pressing Play in Unity.
 
> [!IMPORTANT]
> Start Subsystem 4's ROS TCP Endpoint and Arduino node, and Subsystem 2's robot task node before pressing Play — see their wikis for how.
 
### Software Setup — Unity Project
 
#### Unity Editor Installation (first time only)
 
1. Download and install **Unity Hub** from [unity.com/download](https://unity.com/download)
2. Open Unity Hub → **Installs** → **Install Editor**
3. Select **Unity 6.3 LTS (6000.3.10f1)** under Official Releases
4. Under modules make sure to tick:
   - ✅ **Android Build Support**
   - ✅ **Android SDK & NDK Tools**
   - ✅ **OpenJDK**
5. Click **Install**
> [!TIP]
> If you already have Unity Hub, open the project first — Unity Hub will prompt you to install the correct version automatically.
 
#### Next Steps
 
1. **Clone or open the Unity project:**
```bash
git clone https://github.com/Didi416/RoboticsStudio2_XRProject.git
```
 
2. **Open in Unity Hub:**
   - Open Unity Hub → Add → select the project folder
   - Make sure **Unity 6.3 LTS (6000.3.10f1)** is selected as the editor version
3. **Install required packages** via Unity Package Manager (`Window → Package Manager`):
| Package | Source |
|---|---|
| XR Interaction Toolkit (3.x) | Unity Registry |
| OpenXR Plugin | Unity Registry |
| TextMeshPro | Unity Registry |
| Input System | Unity Registry |
| ROS TCP Connector | Add by Git URL: `https://github.com/Unity-Technologies/ROS-TCP-Connector.git?path=/com.unity.robotics.ros-tcp-connector` |
 
4. **Set Build Platform to Android:**
   - `File → Build Settings → Android → Switch Platform`
   - Under Player Settings:
     - Minimum API Level: **Android 10 (API 29)**
     - Target Architecture: **ARM64**
     - Scripting Backend: **IL2CPP**
5. **Configure OpenXR:**
   - `Edit → Project Settings → XR Plug-in Management`
   - Enable **OpenXR** under the Android tab
   - Under OpenXR Feature Groups enable **Meta Quest Support**
6. **Import XR Starter Assets:**
   - `Window → Package Manager → XR Interaction Toolkit → Samples`
   - Import **Starter Assets** and **XR Device Simulator**
7. **Set ROS Connection IP:**
   - Find **ROSConnectionPrefab** in hierarchy
   - Set **ROS IP Address** → IP of the machine running Subsystem 4's ROS TCP Endpoint
   - Set **ROS Port** → `10000`
> [!TIP]
> Find the ROS machine IP by running `hostname -I` on the Subsystem 4 machine.
 
---
 
## 4. Running the System
 
### Start Order
 
> [!IMPORTANT]
> Other subsystems must be running before pressing Play in Unity.
 
| Step | What | Owned By |
|---|---|---|
| 1 | ROS TCP Endpoint | [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)) |
| 2 | Arduino puzzle board ROS node | [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)) |
| 3 | Robot task node (`puzzle_task.py`) | [Subsystem 2](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning) |
| 4 | Quest headset connected via Link | Subsystem 3 (this page) |
| 5 | Press Play in Unity | Subsystem 3 (this page) |
 
### Launch Steps — Editor Testing
 
1. Open the project in Unity 6
2. Ensure Quest Link is active and headset is connected
3. Press **Play** in the Unity Editor
4. The VR world loads and the frog intro sequence begins automatically after 1.5 seconds
5. Use the **XR Device Simulator** for testing without the headset:
   - WASD to move
   - Right-click drag to look around
   - Tab to switch between left and right controller
   - Left mouse click to trigger / select / click UI buttons
   - B to access the Frog Help Guide
> [!NOTE]
> Without ROS connected, all puzzle values are randomised internally by Unity. When Subsystem 4 connects, it overrides these with real Arduino-generated values.
 
> [!CAUTION]
> **Environment not generated?** Go to `File → Open Scene → ArticulationRobot` to load the correct scene.
 
> [!TIP]
> **Testing on laptop vs VR headset:** XR Device Simulator is for laptop/editor use only. When running in VR, untick XR Device Simulator in the Inspector and use **XR Origin (XR Rig)** found in the hierarchy instead.
 
### Launch Steps — Headset Build
 
```bash
# In Unity: File → Build Profiles → Enable Android Platform → Build And Run
# Make sure Quest is connected via USB with developer mode enabled on the headset
```
 
### Expected Outcome
- Player spawns in the main room facing the robot arm and GUI panel
- Frog guide intro plays automatically
- Player can explore puzzle rooms through doorways via controller joysticks
- Right controller ray interacts with the GUI panel
- Left controller buttons can activate the Frog Help Guide Panel
- Each puzzle room contains interactive objects and clues — see [Subsystem Specifics](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Puzzle-Rooms-Overview)
- Puzzle states are randomised on every play session
![Unity System Launch](https://github.com/Didi416/RoboticsStudio2_XRProject.wiki.git/images/SystemLaunch.gif)

<img width="500" height="350" alt="Screenshot 2026-05-13 at 1 12 12 pm" src="https://github.com/user-attachments/assets/8d31b704-f295-43a8-adf3-6a6b61d88dc5" />
 
> Game Mode Unity Launch Screen
 
---
 
## 6. Troubleshooting & FAQs
 
### Installation and Set-Up
 
**Q: OpenXR Plugin Version Mismatch**
 
This project requires **Unity 6.3 LTS (6000.3.10f1)** with **OpenXR Plugin 1.14.x or higher** and **Unity OpenXR Meta 2.1.0 or higher**.
 
> [!CAUTION]
> The older Oculus XR Plugin is deprecated — use the Unity OpenXR Plugin only.
 
```json
// Check Packages/manifest.json contains:
"com.unity.xr.openxr": "1.14.0",
"com.unity.xr.meta-openxr": "2.1.0"
```
 
**Q: VR headset not detected in Unity Editor**
- Ensure Quest Link is active in headset before pressing Play
- Check `Edit → Project Settings → XR Plug-in Management → OpenXR` is enabled on Android tab
- Restart Quest Link if connection drops

**Q: Build fails on Android**
- Confirm Android Build Support is installed via Unity Hub
- Set Minimum API Level to **29** in Player Settings
- Enable **ARM64** architecture
- Set Scripting Backend to **IL2CPP**
- Enable **Meta Quest Support** under OpenXR Feature Groups

**Q: Environment not generated / blank scene on Play**
- Go to `File → Open Scene → ArticulationRobot` to load the correct scene before pressing Play
---
 
### ROS Connection Issues
 
> [!NOTE]
> ROS node setup, Arduino wiring and topic publishing are owned by Subsystem 4. See [Subsystem 4 troubleshooting](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-Advance-Capabilities-(XR-ROS)#troubleshooting--faqs) for those issues. Items below cover Unity-side connection only.
 
**Q: Console does not show "ROSPuzzleBridge: All topics subscribed"**
- Verify ROS IP in **ROSConnectionPrefab** matches Subsystem 4's machine IP
- Confirm Subsystem 4's ROS TCP Endpoint is running before pressing Play
- Allow port 10000 through firewall: `sudo ufw allow 10000`

**Q: Button matrix code not matching real world**
- Confirm `/puzzle/generation` is publishing — check with Subsystem 4
- Verify all 4 frog signs are assigned in **ROSPuzzleBridge** Inspector

**Q: LED cursor not matching lily pad path**
- Check **LilyPadGrid** is assigned in both **LEDMatrixPanel** and **ROSPuzzleBridge** Inspector

**Q: Robot not responding to GUI buttons**
- Verify Subsystem 2's `puzzle_task.py` is running
- Check: `ros2 topic echo /robot_gui/command`
- If topic publishes but robot does not move → see [Subsystem 2](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning)
---

> **Need more help?** Check the [Subsystem Specifics page](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Puzzle-Rooms-Overview) for detailed component breakdowns.