# 🧩 Puzzle Rooms Overview
 
> This page covers every interactive system in the VR escape room. For installation and setup see the [main wiki page](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki).
 
> [!NOTE]
> Scope: Unity-side scripts and Inspector setup only. Arduino wiring → [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-VR%E2%80%90ROS-Interface). Robot motion planning → [Subsystem 2](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning). Perception/ArUco → [Subsystem 1](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-1:-Perception-and-Mapping).
 
---
 
## Table of Content
- [5.1 XR Interaction System](#51-xr-interaction-system)
- [5.2 Puzzle Room 1 — Button Matrix (Frog Croak Code)](#52-puzzle-room-1--button-matrix-frog-croak-code)
- [5.3 Puzzle Room 2 — Lily Pad Grid](#53-puzzle-room-2--lily-pad-grid)
- [5.4 Puzzle Room 3 — Egg Sorting](#54-puzzle-room-3--egg-sorting)
- [5.5 Puzzle Board Systems](#55-puzzle-board-systems)
- [5.6 Robot Control GUI](#56-robot-control-gui)
- [5.7 Frog Guide System](#57-frog-guide-system)
- [5.8 End Game — RFID Card Reader](#58-end-game--rfid-card-reader)
- [5.9 Robot Pick and Place](#59-robot-pick-and-place)
- [Inspector Checklist](#inspector-checklist)
---
 
## 5. Subsystem Specifics
 
### 5.1 XR Interaction System
 
**Purpose:** Handles all player controller input, ray casting, grabbing and object interaction across the VR world.
 
**Key components:**
- `XR Origin (XR Rig)` — player root with Left/Right Controller children
- `XR Ray Interactor` — on Left/Right Controller, handles pointing and selecting
- `XR Direct Interactor` — for close-range grabbing
- `XR Interaction Manager` — global manager, exists once in scene
**Interaction Layer Masks:** `Edit > Project Settings > Tags and Layers`
 
| Layer | Used For |
|---|---|
| Default | General interactables, signs, lily pads, frog guide |
| waterEgg | Water egg grab and snap socket |
| earthEgg | Earth egg grab and snap socket |
| alienEgg | Alien egg grab and snap socket |
| angelEgg | Angel egg grab and snap socket |
 
**World Space Canvas requirements — all canvases must have:**
 
| Setting | Value |
|---|---|
| Render Mode | World Space |
| Event Camera | Main Camera (XR Origin → Camera Offset) |
| Graphic Raycaster | Component present |
| Scale | 0.001, 0.001, 0.001 |
 
> [!CAUTION]
> EventSystem must have **XR UI Input Module only**. Remove Standalone Input Module or Input System UI Input Module if present — having both causes UI interaction to fail.
 
> [!TIP]
> If buttons highlight but don't click, check **UI Press Input** on the XR Ray Interactor is set to `XRI Right Interaction/Select`.
 
---
 
### 5.2 Puzzle Room 1 — Button Matrix (Frog Croak Code)
 
<p align="center">
  <img width="600" height="400" alt="Frog Croak Code" src="https://github.com/user-attachments/assets/e4e17e19-32c3-4b8d-bfa5-bd8d98005649" />
</p>

**Objective:** Player listens to frogs croaking in the room. Each frog croaks a different number of times, giving the player a code to input into the button matrix via the robot arm.
 
**How it works:**
- On game Start, each sign rolls a random croak count within its set range
- Player points the **left XR controller ray** at a sign and pulls the **left trigger** to play the croak sequence
- The same croak count plays every time during the session
- On game restart, a new random count is rolled for replayability
- The four croak counts form the code to input into the button matrix
> [!NOTE]
> Real button presses arrive from the physical Arduino keypad via [Subsystem 4's](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-VR%E2%80%90ROS-Interface) `/puzzle_board/buttons` topic. The generated code is synced via `/puzzle/generation`. Arduino validation result arrives via `/puzzle_board/display`.
 
**Key components / scripts:**
 
| Script | Attached To | Purpose |
|---|---|---|
| `FrogCroakScript.cs` | Each sign (×4) | Stores croak count, plays audio on select |
| `ButtonMatrixPanel.cs` | ButtonMatrixPanel | Code input, SSD display, verification |
| `PhysicalButton.cs` | Each button (1–9) | Detects robot contact, calls `PressButton()` |
 
**Input:**
 
| Action | Control |
|---|---|
| Trigger croak sequence | Point left ray at sign → pull left trigger |
| Editor testing | Keyboard 1–9 to press buttons, R to reset |
 
**Configurable settings:**
 
| Setting | Description |
|---|---|
| Min Croaks | Minimum croak count for this sign |
| Max Croaks | Maximum croak count for this sign |
| Time Between Croaks | Pause between each croak (seconds) |
| Test Key | Keyboard key for editor testing (G/H/J/K) |
 
**Inspector Setup — ButtonMatrixPanel:**
 
| Field | Assign |
|---|---|
| Physical Buttons [9] | Button1–Button9 objects |
| Ssd Display | TMP text above buttons |
| Result Text | TMP text for GOOD / XXXX |
| Frog Signs [4] | Sign1–Sign4 |
| Puzzle Board Manager | PuzzleBoardManager |
 
> [!TIP]
> Give each sign a different min/max range to ensure 4 distinct digits — e.g. Sign 1: 1–3, Sign 2: 4–6, Sign 3: 7–9, Sign 4: 2–5.
 
---
 
### 5.3 Puzzle Room 2 — Lily Pad Grid
 
<p align="center">
  <img width="600" height="400" alt="Lily Pad Grid" src="https://github.com/user-attachments/assets/5baa19b2-4876-41f2-a355-21cb3f2b91ae" />
</p>

**Purpose:** A 4×4 grid displays a randomly generated lily pad path. Player memorises the path then replicates it on the robot arm joystick panel.
 
**How it works:**
- On game Start, a random path is generated (no diagonals, only up/down/left/right)
- Path always starts top-left, ends at one of four possible exit points
- Player points ray at any lily pad and pulls **left trigger** to replay the highlight sequence
- Highlight sequence pulses each pad **yellow** in order from start to end
- Player uses robot joystick to move the LED cursor and trace the same path
- Cursor validates at endpoint — correct = pixel tick ✓, wrong = pixel cross ✗
> [!NOTE]
> Real joystick data arrives from the physical Arduino via [Subsystem 4's](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-VR%E2%80%90ROS-Interface) `/puzzle_board/joystick` topic. The maze end point is synced via `/puzzle/generation`. Real LED states mirror via `/puzzle_board/leds`.
 
**Key components / scripts:**
 
| Script | Attached To | Purpose |
|---|---|---|
| `LilyPadGrid.cs` | LilyPadGrid | Generates path, spawns pads, plays highlight |
| `LEDMatrixPanel.cs` | LEDMatrixPanel | 8×8 LED grid, cursor movement, path validation |
| `VirtualJoystick.cs` | Joystick 3D object | Detects contact direction → calls Move methods |
 
**LED Grid Layout:**
```
┌──────────────────────────────┐
│  ░  ░  ░  ░  ░  ░  ░  ░     │  ← Row 7 border (dark)
│  ░  ●  .  .  .  .  .  ░     │  ← Cursor starts (1,6)
│  ░  .  .  .  .  .  .  ░     │
│  ░  .  .  .  .  .  .  ░     │  Inner playable
│  ░  .  .  .  .  .  .  ░     │  rows/cols 1–6
│  ░  .  .  .  .  .  .  ░     │
│  ░  .  .  .  .  .  .  ░     │
│  ░  ░  ░  ░  ░  ░  ░  ░     │  ← Row 0 border (dark)
└──────────────────────────────┘
░ = border  ● = cursor start  . = playable
```
 
**Configurable settings:**
 
| Setting | Description |
|---|---|
| Grid Width / Height | Default 5×5 |
| Cell Size | Spacing between intersection points |
| Min/Max Path Length | Controls path complexity (default 5–12) |
| Highlight Duration | How long each pad pulses (seconds) |
| Delay Between Pads | Speed of highlight sequence |
| Wrong Reset Delay | How long cross shows before reset (default 2s) |
| Idle Reset Time | Seconds before auto-reset on no movement (default 5s) |
 
**Inspector Setup — LEDMatrixPanel:**
 
| Field | Assign |
|---|---|
| Led Prefab | LED quad prefab |
| Grid Parent | Grid layout transform |
| Status Text | TMP text for step count / result |
| Lily Pad Grid | LilyPadGrid object |
| Puzzle Board Manager | PuzzleBoardManager |
 
---
 
### 5.4 Puzzle Room 3 — Egg Sorting
 
<p align="center">
  <img width="600" height="400" alt="Egg Sorting" src="https://github.com/user-attachments/assets/de0c0471-c93d-413b-94da-6fcf549c9aff" />
</p>

**Purpose:** Egg stands are randomised in position each game. Robot arm picks up cubes and places them on the correct matching slots in the right order.
 
**How it works:**
- On game Start, stands and eggs each shuffle independently into random spawn points
- Correct cube order = stands sorted **left to right by X position**
- Robot arm picks up each cube (gripper contacts cube → snaps smoothly to gripper)
- Robot carries cube to correct slot on puzzle board
- Cube released near slot → **CubeSnapZone** snaps it in with 0.3s smooth animation
- CubePuzzleManager validates egg type against correct order

**Key components / scripts:**
 
| Script | Attached To | Purpose |
|---|---|---|
| `EggStandRandomiser.cs` | Manager | Shuffles stand positions on Start |
| `EggRandomiser.cs` | Manager | Shuffles egg spawn positions on Start |
| `EggCube.cs` | Each cube | Stores egg type string |
| `CubeSnapZone.cs` | Each slot (×4) | Detects cube, smooth snap animation |
| `CubePuzzleManager.cs` | Manager | Validates placement order |
| `RobotGrippable.cs` | Each cube | Snap-to-gripper physics |
 
**Egg types and stand naming:**
 
| Egg Type | Cube Colour | Stand Name Must Contain |
|---|---|---|
| water | Blue/Cyan | `water` |
| earth | Green/Brown | `earth` |
| alien | Purple | `alien` |
| angel | White/Gold | `angel` |
 
> [!IMPORTANT]
> Stand object names must contain the egg type word (e.g. `waterStand`). The `GetEggTypeFromStand()` function reads the name to determine correct order.
 
**Configurable settings:**
 
| Setting | Description |
|---|---|
| Snap Distance | How close cube must be to slot to snap (default 0.15m) |
| Spawn Points array | All valid positions for stands/eggs (need 6+ for 4 objects) |
| Correct / Wrong Color | Slot glow feedback colours |
 
---
 
### 5.5 Puzzle Board Systems

<p align="center">
<img width="600" height="400" alt="Screenshot 2026-05-27 at 11 18 11 pm" src="https://github.com/user-attachments/assets/f0e1c758-f49f-4512-a041-3dec31a15f19" />
</p>

#### RGB Status Light
 
A sphere object providing real-time visual feedback on all puzzle states.
 
| State | Colour | Trigger |
|---|---|---|
| Idle | ⚫ Grey | Nothing solved yet |
| Any puzzle solved | 🟢 Steady green | One or more complete |
| Any puzzle failed | 🔴 Red for 3s | Wrong code or path entered |
| All puzzles solved | 🟢 Pulsing green | All 3 complete |
| Victory | 🟡🟢 Green/yellow pulse | RFID card tapped, all solved |
 
> [!NOTE]
> Sphere material must have **Emission enabled** for colour changes to show.
 
**Inspector Setup — RGBStatusLight:**
 
| Field | Assign |
|---|---|
| Light Renderer | Sphere MeshRenderer |
| Point Light | Point Light child of sphere |
| Puzzle Board Manager | PuzzleBoardManager |
 
#### Puzzle Board Manager
 
Central coordinator tracking all three puzzle states.
 
| Method | Called By | Effect |
|---|---|---|
| `OnLEDMatrixSolved()` | LEDMatrixPanel | LED puzzle marked complete |
| `OnButtonMatrixSolved()` | ButtonMatrixPanel | Button puzzle marked complete |
| `OnCubePuzzleSolved()` | CubePuzzleManager | Cube puzzle marked complete |
| `IsAllSolved()` | RFIDReader | Returns true when all 3 done |
 
**Inspector Setup — PuzzleBoardManager:**
 
| Field | Assign |
|---|---|
| Led Matrix Panel | LEDMatrixPanel |
| Button Matrix Panel | ButtonMatrixPanel |
| RGB Status Light | RGBStatusLight sphere |
 
#### ROSPuzzleBridge
 
The single Unity script receiving all incoming ROS data from Subsystem 4 and routing it to the correct puzzle system.
 
> [!NOTE]
> This script consumes topics published by [Subsystem 4](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-4:-VR%E2%80%90ROS-Interface). It does not own or publish those topics.
 
**Inspector Setup — ROSPuzzleBridge:**
 
| Field | Assign |
|---|---|
| Button Matrix Panel | ButtonMatrixPanel |
| LED Matrix Panel | LEDMatrixPanel |
| Lily Pad Grid | LilyPadGrid |
| Frog Signs [4] | Sign1, Sign2, Sign3, Sign4 |
| Puzzle Board Manager | PuzzleBoardManager |
 
---
 
### 5.6 Robot Control GUI
 
<p align="center">
  <img width="600" height="400" alt="Robot GUI Panel" src="https://github.com/user-attachments/assets/5c23ff1b-4b52-41d4-8def-d7de723b49d8" />
</p>


**Purpose:** World space canvas panel allowing the player to send movement commands to the robot arm. Actual motion is **executed by Subsystem 2**.
 
> [!NOTE]
> Commands published on `/robot_gui/command` are received by [Subsystem 2's](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning) `puzzle_task.py`. For joint configurations and MoveIt2 setup see Subsystem 2.
 
Opened by: **Right controller XRI Select action** pointing at panel and pulling trigger.
 
**Buttons and functions:**
 
| Button | ROS Command | Subsystem 2 Executes |
|---|---|---|
| Reset Position | `hover` | Robot returns to safe hover position |
| Puzzle Board | `face_board` | Robot faces puzzle board (WALL_JOINTS) |
| Egg Puzzle | `face_eggs` | Robot faces egg sorting area (FLOOR_JOINTS) |
| Reset Puzzle | `hover` | Robot returns to hover |
| Close | — | Hides panel |
 
**Singularity warning** — called from Subsystem 2's robot script:
```csharp
// Call from robot script to display warning in VR:
GetComponent<PuzzleGUIScript>().TriggerSingularityWarning();
```
 
**Configurable settings:**
- All button references assigned in Inspector via drag and drop
- Status text updates automatically on each button press
- Singularity warning panel hidden by default
---
 
### 5.7 Frog Guide System

<p align="center">
<img width="600" height="400" alt="Help GUI Panel" src="https://github.com/user-attachments/assets/8dd77bd2-1576-449a-be94-02f36cb4a37c" />
</p>

**Purpose:**
A character-driven hint system. Plays an intro sequence on game start. Player can open it at any time for contextual hints.
 
**How it works:**
- Intro plays automatically 1.5 seconds after game start
- Player presses help button → room selection panel appears in front of player
- Player selects which puzzle room → 3 hints play in sequence
- Panel smoothly follows and faces the player camera at all times when open
- Typewriter effect types out each line character by character
- Press **Next** to advance, press **Exit (X)** to close
**Dialogue content:**
 
| Sequence | Content |
|---|---|
| Intro | Story setup — frogs trapped, use robot arm to solve puzzles |
| Main Room | How to open GUI, what each button does |
| Puzzle 1 hints | Croak listening clues, sign reading hints |
| Puzzle 2 hints | Lily pad path hints, joystick movement hints |
| Puzzle 3 hints | Egg picking hints, stand matching hints |
| Victory | Celebration — frogs are free! |
| Incomplete | Try again — puzzles not all solved |
 
**Configurable settings:**
 
| Setting | Description |
|---|---|
| Typewriter Speed | Seconds per character (default 0.05) |
| Help Button Action | Controller input to open/close guide |
| Next Line Action | Trigger to advance dialogue |
| Exit Action | Button to close guide |
| Player Camera | Main Camera transform for panel follow |
| Frog Sprites | Neutral, Happy, Worried, Pointing — swapped per context |
| FrogDialogueData | ScriptableObject asset — edit all dialogue text here |
 
> [!TIP]
> Edit all dialogue text by clicking **FrogDialogueData** in the Project window and editing in Inspector — no script changes needed.
 
---
 
### 5.8 End Game — RFID Card Reader
 
**Purpose:** Final verification step. Robot picks up the RFID card and taps it on the blue RFID reader. All three puzzles must be solved for victory.
 
**How it works:**
```
All 3 puzzles solved
→ Robot grips card → carries to blue RFID object
→ Card collider enters RFID trigger zone
→ RFIDReader checks PuzzleBoardManager.IsAllSolved()
 
All solved   → blinks green 3× → FrogGuide plays victory
Not solved   → blinks red 3×   → FrogGuide plays incomplete
```
 
**Object Setup:**
 
```
RFID (blue object)
├── RFIDReader.cs
├── Box Collider — Is Trigger: ON
└── Point Light child
 
Card
├── CardObject.cs
├── RobotGrippable.cs (GripperTip tag, gravity OFF, test key: C)
├── Rigidbody — Use Gravity: OFF
└── Box Collider — Is Trigger: ON
```
 
**Inspector Setup — RFIDReader:**
 
| Field | Assign |
|---|---|
| Puzzle Board Manager | PuzzleBoardManager |
| RGB Status Light | RGBStatusLight |
| Frog Guide Manager | FrogGuideManager |
| RFID Renderer | RFID MeshRenderer |
 
> [!TIP]
> **Keyboard testing:** Walk camera near Card → press **C** to grip → walk to RFID → press **V** to release. Test the incomplete case first (before solving puzzles) to confirm red blink and frog message work.
 
---
 
### 5.9 Robot Pick and Place
 
**Purpose:** Robot arm picks up objects using tagged gripper finger colliders and interacts with puzzle elements smoothly.
 
> [!NOTE]
> Robot joint configurations, motion planning and `puzzle_task.py` are owned by [Subsystem 2](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki/Subsystem-2:-Motion-and-Planning). This section covers Unity-side gripping physics only.
 
**How gripping works:**
```
Robot gripper approaches object
→ Only GripperTip-tagged finger collider touches object
→ RobotGrippable.TryGrip() fires (after 1s startup delay)
→ Object smoothly snaps to and follows gripper
→ Robot gripper moves away → object releases
→ Cube → falls toward CubeSnapZone → smooth 0.3s snap to slot
→ Card → floats near RFID → triggers on contact
→ Attachment → stays near board → triggers buttons/joystick
```
 
**Gripper finger setup:**
 
```
finger_left / finger_right
├── Tag: GripperTip  ← finger tips only, not the whole arm
├── Box Collider — Is Trigger: ON
└── Size: small — just the finger tip
```
 
> [!WARNING]
> Only tag the **finger tip objects** as GripperTip. Tagging the whole arm causes objects to snap when any part gets close.
 
**Physics settings by object type:**
 
| Object | Use Gravity | Collider Is Trigger | Keyboard Test Key |
|---|---|---|---|
| Cubes (all 4) | ON | OFF | G |
| Card | OFF | ON | C |
| Joystick Attachment | OFF | ON | F |
| Button Attachment | OFF | ON | H |
 
**RobotGrippable Inspector for all grippable objects:**
 
| Field | Value |
|---|---|
| Gripper Tag | GripperTip |
| Require Gripper Tag | ON |
| Snap To Gripper Center | ON |
| Snap Speed | 15 |
| Enable Keyboard Test | ON |
| Rigidbody Interpolation | Interpolate |
| Collision Detection | Continuous |
 
> [!TIP]
> If objects still move on game start despite the 1s delay, increase the delay in `RobotGrippable.cs` from `Invoke("EnableGrip", 1f)` to `2f`.
 
---
 
## Inspector Checklist
 
> [!IMPORTANT]
> Use this to verify everything is connected before testing.
 
```
Scene Root
✅ XR Origin (XR Rig)
✅ XR Interaction Manager — one only
✅ EventSystem — XR UI Input Module only
✅ ROSConnectionPrefab — ROS IP + port set
✅ UnityMainThreadDispatcher
✅ ROSPuzzleBridge — all 5 refs assigned
✅ PuzzleBoardManager — LED + Button + RGB assigned
✅ RGBStatusLight — renderer + point light assigned
 
Puzzle Room 1
✅ ButtonMatrixPanel — SSD Display + Result Text assigned
✅ FrogCroakScript ×4 — unique croak range + unique test key
✅ PhysicalButton ×9 — ButtonMatrixPanel ref on each
 
Puzzle Room 2
✅ LilyPadGrid — prefab + material assigned
✅ LEDMatrixPanel — LED prefab + LilyPadGrid + StatusText
✅ VirtualJoystick — LEDMatrixPanel ref assigned
 
Puzzle Room 3
✅ EggStandRandomiser — stands array + 6+ spawn points
✅ EggRandomiser — eggs array + 6+ spawn points
✅ CubePuzzleManager — slots + stand randomiser assigned
✅ CubeSnapZone ×4 — slot index 0–3 + manager + zone renderer
✅ EggCube ×4 — eggType set (water/earth/alien/angel)
✅ RobotGrippable — on each cube, card, gripper attachment
 
Main Room
✅ PuzzleGUIScript — all buttons + status text assigned
✅ FrogGuideManager — player camera + dialogue data assigned
✅ RFIDReader — PuzzleBoardManager + FrogGuideManager assigned
✅ Card — CardObject.cs + RobotGrippable + gravity OFF
✅ GripperTip tag — on robot finger tips only
✅ All World Space Canvases — Event Camera set to Main Camera
```
 
---
 
> **Need help?** Open an issue on the [GitHub repository](https://github.com/Didi416/RoboticsStudio2_XRProject/issues) or refer to the [main wiki page](https://github.com/Didi416/RoboticsStudio2_XRProject/wiki) for installation and startup instructions.
 