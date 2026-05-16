# VR Environment and User Experience
🐸 Hi!

I'm Angie, and I'll be taking you through the design of the VR environment in Unity.

## 1. Project Overview

This subsystem implements the **VR player interaction and game world execution layer** for a robot-assisted escape room experience built in Unity. The player uses a Meta Quest VR headset and controllers to explore puzzle rooms, collect clues, and operate a robot arm control panel, with virtual actions triggering real-world functions. The Unity VR world handles all player-facing interaction, puzzle logic, randomisation and feedback.

**Key features :**
- XR controller interactions (point-ray interactor, trigger/grab objects and socket snapping)
- Three interactive puzzle rooms:
  - Puzzle Room 1: Button Matrix (Frog Croak Code)
  - Puzzle Room 2: Lily Pad Slider Grid
  - Puzzle Room 3: Egg Sorting

<img width="280" height="230" alt="1" src="https://github.com/user-attachments/assets/e6a2283c-ad4d-475c-8770-7fe94a4e52c9" /> <img width="280" height="230" alt="2" src="https://github.com/user-attachments/assets/ebd6bec1-6d11-43d9-b25d-047db6d19370" /> <img width="280" height="230" alt="3" src="https://github.com/user-attachments/assets/942ee787-f953-48de-ba3f-f3efbb7ec103" />

- Randomised puzzle states at each game start (e.g., egg positions, lily pad paths, croak counts)
- Robot arm control panel (world-space GUI for puzzle
 selection, reset, robot position homing and singularity warnings)
- Frog guide system (introduction dialogue, contextual hints and follow-camera UI panel)

<img width="360" height="280" alt="4" src="https://github.com/user-attachments/assets/37f30d40-a209-4d94-a34e-79da357d331c" /> <img width="360" height="280" alt="5" src="https://github.com/user-attachments/assets/ad2eebe1-92f6-4bbf-9bbb-b1831ddffa26" />

## Integration

Subsystem 3 acts as the execution hub, sitting between perception, planning, and the VR interface.

| Subsystem | Integration Point |
|---|---|
| [Subsystem 1 (Perception and Mapping)](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-1:-Perception-and-Mapping) | Receives environmental and puzzle state data to inform execution decisions |
| [Subsystem 2 (Motion and Planning)](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning) | Dispatches planned trajectories and motion commands to the robot for physical execution |
| [Subsystem 4 (VR-ROS Interface)](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-VR‐ROS-Interface) | Receives teleoperation inputs forwarded from Unity via the ROS-TCP-Endpoint and coordinates their execution on the real robot |

Subsystem 3 coordinates the final layer of decision-making — taking inputs from perception and the VR world, and ensuring the correct actions are executed on the physical robot at the right time.

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Dependencies](#2-dependencies)
   - [Hardware](#hardware)
   - [Computing Specs](#computing-specs-recommended)
   - [Software](#software)
3. [Installation](#3-installation)
   - [Hardware Setup](#hardware-setup)
   - [Software Setup](#software-setup--unity-project)
4. [Running the System](#4-running-the-system)
   - [Launch Steps — Editor Testing](#launch-steps--editor-testing)
   - [Launch Steps — Headset Build](#launch-steps--headset-build)
   - [Expected Outcome](#expected-outcome)

---

## 2. Dependencies

### Hardware
- **Meta Quest headset** (Quest 2 / Quest 3) connected via **PC Link** (USB-C or Air Link)
- Development machine running **Linux (Ubuntu 22.04)**

### Computing Specs (recommended)
- CPU: Intel i7 / AMD Ryzen 7 or better
- RAM: 16GB minimum, 32GB recommended
- OS: Ubuntu 22.04 LTS
- Unity: **Unity 6 (6000.x LTS)**
- Build Platform: **Android** (Meta Quest target)

### Software
- **Unity 6 (6000.x)** — [download](https://unity.com/releases/unity-6)
- **XR Interaction Toolkit 3.x** — via Unity Package Manager
- **OpenXR Plugin** — via Unity Package Manager
- **Input System** — via Unity Package Manager
- **TextMeshPro** — included with Unity, imported via Package Manager
- **Meta Quest Link** [app](https://www.meta.com/en-gb/help/quest/1517439565442928/?srsltid=AfmBOopc1ing1iE52vuNI5j4Lx_2WHxpSmQZpXlVevcw3lG5jB8jAFwX) — for PC Link connection on Linux
- **Android Build Support** module — installed via Unity Hub

---

## 3. Installation

### Hardware Setup
1. Connect the Meta Quest headset to your Linux machine via USB-C cable
2. Put on the headset and **enable Quest Link** from the Quest home menu
3. Confirm the PC is detected and allow the connection from inside the headset

### Software Setup — Unity Project

1. **Clone or open the Unity project:**
```bash
git clone https://github.com/Didi416/RoboticsStudio2_XRProject.git
```

2. **Open in Unity Hub:**
   - Open Unity Hub → Add → select the project folder
   - Make sure Unity 6 (6000.x) is selected as the editor version

3. **Install required packages** via Unity Package Manager (`Window → Package Manager`):
   - XR Interaction Toolkit (3.x)
   - OpenXR Plugin
   - TextMeshPro
   - Input System

4. **Set Build Platform to Android:**
   - `File → Build Settings → Android → Switch Platform`
   - Under Player Settings:
     - Minimum API Level: Android 10 (API 29)
     - Target Architecture: ARM64
     - Scripting Backend: IL2CPP

5. **Configure OpenXR:**
   - `Edit → Project Settings → XR Plug-in Management`
   - Enable **OpenXR** under the Android tab
   - Under OpenXR Feature Groups enable **Meta Quest Support**

6. **Import XR Starter Assets:**
   - `Window → Package Manager → XR Interaction Toolkit → Samples`
   - Import **Starter Assets** and **XR Device Simulator**

---

## 4. Running the System

### Launch Steps — Editor Testing

1. Open the project in Unity 6
2. Ensure Quest Link is active and headset is connected
3. Press **Play** in the Unity Editor
4. The VR world loads and the frog intro sequence begins automatically after 1.5 seconds
5. Use the **XR Device Simulator** for testing without the headset:
   - WASD to move
   - Right-click drag to look around
   - G to grab / select
   - Tab to switch between left and right controller

### Launch Steps — Headset Build

```bash
# In Unity: File → Build Profiles → Enable Andorid Platform → Build And Run
# Make sure Quest is connected via USB with developer mode enabled on the headset
```

### Expected Outcome
- Player spawns in the main room facing the robot arm and GUI panel
- Frog guide intro plays automatically
- Player can explore puzzle rooms through doorways via controller joysticks
- Right controller ray interacts with the GUI panel
- Left controller buttons can activate the Frog Help Guide Panel 
- Each puzzle room contains interactive objects and clues and accordingly to [subsystem specifics](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Puzzle-Rooms-Overview)
- Puzzle states are randomised on every play session

![Unity System Launch](https://github.com/Didi416/RoboticsStudio2_XRProject.wiki.git/images/SystemLaunch.gif)
<img width="500" height="350" alt="Screenshot 2026-05-13 at 1 12 12 pm" src="https://github.com/user-attachments/assets/8d31b704-f295-43a8-adf3-6a6b61d88dc5" />
> Game Mode Unity Launch Screen
