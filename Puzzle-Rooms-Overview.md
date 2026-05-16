# Table of Content
5. [Subsystem Specifics](#5-subsystem-specifics)
   - [5.1 XR Interaction System](#51-xr-interaction-system)
   - [5.2 Puzzle Room 1 — Button Matrix (Frog Croak Code)](#52-puzzle-room-1--button-matrix-frog-croak-code)
   - [5.3 Puzzle Room 2 — Lily Pad Grid](#53-puzzle-room-2--lily-pad-grid)
   - [5.4 Puzzle Room 3 — Egg Sorting](#54-puzzle-room-3--egg-sorting)
   - [5.5 Robot Control GUI](#55-robot-control-gui)
   - [5.6 Frog Guide System](#56-frog-guide-system)
6. [Troubleshooting & FAQs](#6-troubleshooting--faqs)

---

## 5. Subsystem Specifics
### 5.1 XR Interaction System

**Purpose:** Handles all player controller input, ray casting, grabbing and object interaction across the VR world.

**Key components:**
- `XR Origin (XR Rig)` — player root with Left/Right Controller children
- `XR Ray Interactor` — on Left/Right Controller, handles pointing and selecting
- `XR Direct Interactor` — for close-range grabbing
- `XR Interaction Manager` — global manager, exists once in scene

**Interaction Layer Masks:**
`Edit > Project Settings > Tags and Layers`
| Layer | Used For |
|---|---|
| Default | General interactables, signs, lily pads, frog guide |
| waterEgg | Water egg grab and snap socket |
| earthEgg | Earth egg grab and snap socket |
| alienEgg | Alien egg grab and snap socket |
| angelEgg | Angel egg grab and snap socket |

**Configurable settings:**
- Interaction layers — set per object on `XR Grab Interactable` and `XR Socket Interactor`

---

### 5.2 Puzzle Room 1 — Button Matrix (Frog Croak Code)
<p align="center">
  <img width="600" height="400" alt="Frog Croak Code" src="https://github.com/user-attachments/assets/e4e17e19-32c3-4b8d-bfa5-bd8d98005649" />
</p>

**Objective** Player listens to frogs croaking in the room. Each frog croaks a different number of times, giving the player a code to input into the button matrix via the robot arm.

**Key components / scripts:**
- `FrogCroakScript.cs` — attached to each clue object in Puzzle Room 1
- Four game objects/clues, each with a unique min/max croak range set in Inspector
- Keyboard keys G for editor testing (one key per clue object)

**How it works:**
- On game Start, each clue object rolls a random croak count within its set range
- Player points the **left XR controller ray** at a clue object and pulls the 
  **left trigger** to play the croak sequence
- The same croak count plays every time that object is triggered during the session
- On game restart, a new random count is rolled per object for replayability
- The four croak counts form the code to input into the button matrix

**Input:**
| Action | Control |
|---|---|
| Trigger croak sequence | Point left controller ray at object → pull left trigger |
| Editor testing | Keyboard keys G / H / J / K (one per clue object) |

**Configurable settings:**
| Setting | Description |
|---|---|
| Min Croaks | Minimum croak count for this clue object |
| Max Croaks | Maximum croak count for this clue object |
| Time Between Croaks | Pause between each croak (seconds) |
| Test Key | Keyboard key for editor testing |


---

### 5.3 Puzzle Room 2 — Lily Pad Grid
<p align="center">
  <img width="600" height="400" alt="Lily Pad" Grid src="https://github.com/user-attachments/assets/5baa19b2-4876-41f2-a355-21cb3f2b91ae" />
</p>

**Purpose:** A 4×4 grid displays a randomly generated lily pad path at intersection points. Player memorises the path then replicates it on the robot arm slider puzzle.

**Key components / scripts:**
- `LilyPadGrid.cs` — generates grid lines procedurally, spawns lily pads at intersection points, generates random path from fixed start (top-left) to one of four possible exit points, plays highlight sequence
- `LilyPadTrigger.cs` — auto-added to each lily pad at runtime; triggers highlight sequence when player points and selects any pad
- `RobotPuzzleController.cs` — reads the generated path and validates player robot arm input against it

**How it works:**
- On game Start, a random path is generated (no diagonals, only up/down/left/right)
- Path always starts top-left, ends at one of: 2nd column bottom, 5th column bottom, 2nd row right, 5th row right
- Player points ray at any lily pad and pulls **left XR controller ray** to replay the highlight sequence
- Highlight sequence pulses each pad **red** in order from start to end

**Configurable settings:**
| Setting | Description |
|---|---|
| Grid Width / Height | Default 5×5 |
| Cell Size | Spacing between intersection points |
| Min/Max Path Length | Controls path complexity (default 5–12) |
| Highlight Duration | How long each pad pulses (seconds) |
| Delay Between Pads | Speed of highlight sequence |
| Lily Pad Height Offset | Lifts pads above grid lines |
| Line Color / Width | Grid line appearance |
| Default / Highlight / Completed Colors | Lily pad colour states |

---

### 5.4 Puzzle Room 3 — Egg Sorting
<p align="center">
  <img width="600" height="400" alt="Egg Sorting" src="https://github.com/user-attachments/assets/de0c0471-c93d-413b-94da-6fcf549c9aff" />
</p>

**Purpose:** Eggs and stands are randomised in position each game. Player picks up eggs using the ray interactor and places them on the correct matching stand.

**Key components / scripts:**
- `EggPlacementScript.cs` — handles grab audio, release detection, socket matching, colour glow feedback
- `EggStandRandomiser.cs` — shuffles stand positions on Start, guarantees no two stands share a position
- `EggRandomiser.cs` — shuffles egg spawn positions on Start
- `XR Grab Interactable` — on each egg (Interaction Layer: WaterEgg)
- `XR Socket Interactor` — on each stand snap point (Interaction Layer: WaterEgg)

**How it works:**
- On game Start, stands and eggs each shuffle independently into random spawn points
- Player grabs an egg with the ray interactor and releases it near a stand
- If placed on correct stand: correct sound plays and object glows green
- If placed on wrong stand: wrong sound plays and object glows red
- If dropped: dropped sound plays

**Configurable settings:**
| Setting | Description |
|---|---|
| Correct Socket | The socket this egg must snap to |
| Wrong / Correct Color | Glow feedback colours |
| Effect Duration | How long glow lasts (seconds) |
| Spawn Points array | All valid positions for stands/eggs |
| Grab / Drop / Correct / Wrong Audio | Sound clips per event |

---

### 5.5 Robot Control GUI
<p align="center">
  <img width="600" height="400" alt="Robot GUI Panel" src="https://github.com/user-attachments/assets/5c23ff1b-4b52-41d4-8def-d7de723b49d8" />
</p>

**Purpose:** World space canvas panel allowing the player to control the robot arm — select puzzle, reset position, reset puzzle state and display singularity warnings.

**Key components / scripts:**
- `PuzzleGUIScript.cs` — main GUI controller; handles panel toggle, button callbacks, singularity warning, status text display
- `ButtonPuzzleGUI` — world space Canvas positioned in main room
- Opened by: **Right controller XRI Select action** pointing at panel and pulling trigger

**Buttons and functions:**
| Button | Function | Notes |
|---|---|---|
| Puzzle 1 — Button Matrix | `OnPuzzle1Pressed()` | Hooks to robot movement (Subsystem 4) |
| Puzzle 2 — Slider | `OnPuzzle2Pressed()` | Hooks to robot movement (Subsystem 4) |
| Puzzle 3 — Egg Sorting | `OnPuzzle3Pressed()` | Hooks to robot movement (Subsystem 4) |
| Reset Position | `OnResetRobotPressed()` | Returns arm to home position |
| Reset Puzzle | `OnResetPuzzlePressed()` | Resets current puzzle state |
| Close | `CloseGUI()` | Hides panel |

**Teammate integration scripts (Subsystem 4)**:
```csharp
// In OnResetRobotPressed():
// robotMovementScript.ResetPosition();

// In OnPuzzle1Pressed():
// robotMovementScript.MoveToPuzzle1();

// Called FROM robot script to trigger warning:
// GetComponent<PuzzleGUIScript>().TriggerSingularityWarning();
```

**Configurable settings:**
- All button references assigned in Inspector via drag and drop
- Status text updates automatically on each button press
- Singularity warning panel hidden by default, shown via `TriggerSingularityWarning()`

---

### 5.6 Frog Guide System
<img width="400" height="250" alt="Screenshot 2026-05-13 at 1 12 12 pm" src="https://github.com/user-attachments/assets/4fb8ba45-e01c-4064-af07-902afe93adb2" />   <img width="400" height="250" alt="Help GUI Panel" src="https://github.com/user-attachments/assets/8dd77bd2-1576-449a-be94-02f36cb4a37c" />

**Purpose:** A character-driven hint system. Plays an intro sequence on game start explaining the story and controls. Player can press the XRI left control button/s at any time to get contextual hints for each puzzle room or robot operations.

**Key components / scripts:**
- `FrogGuideManager.cs` — manages dialogue flow, panel visibility, typewriter effect, frog sprite swapping, panel follow-camera behaviour
- `FrogDialogue.cs` — ScriptableObject containing all dialogue lines for intro, main room, and each puzzle room
- `FrogTTS.cs` — plays frog sound prefix before each dialogue line; uses device text-to-speech for spoken text on build

**How it works:**
- Intro plays automatically 1.5 seconds after game start
- Player presses help button → room selection panel appears in front of player
- Player selects which puzzle room they need help with → 3 hints play in sequence
- Panel smoothly follows and faces the player camera at all times when open
- Typewriter effect types out each line character by character
- Press Next to advance, press Exit (X) to close

**Dialogue content:**
| Sequence | Content |
|---|---|
| Intro | Story setup — frogs trapped, use robot arm to solve puzzles |
| Main Room | How to open GUI, what each button does |
| Puzzle 1 hints | Croak listening clues, sign reading hints |
| Puzzle 2 hints | Lily pad path hints, slider movement hints |
| Puzzle 3 hints | Egg picking hints, stand matching hints |

**Configurable settings:**
| Setting | Description |
|---|---|
| Typewriter Speed | Seconds per character (default 0.03) |
| Help Button Action | Controller input to open/close guide |
| Next Line Action | Trigger to advance dialogue |
| Exit Action | Button to close guide |
| Player Camera | Main Camera transform for panel follow |
| Frog Sprites | Neutral, Happy, Worried, Pointing — swapped per context |
| FrogDialogueData | ScriptableObject asset — edit all dialogue text here |

---

## 6. Troubleshooting & FAQs
### Installation and Set-Up
**Q: OpenXR Plugin Version Mismatch**

This project requires **Unity 6 (6000.x)** with **OpenXR Plugin 1.14.x or higher** and **Unity OpenXR Meta 2.1.0 or higher**.

> ⚠️ The older Oculus XR Plugin is deprecated — use the Unity OpenXR Plugin only.

**Check/fix your version:**
1. `Window → Package Manager → In Project` → search **OpenXR Plugin**
2. Click **Update** if a newer version is available
3. Open `Packages/manifest.json` and confirm:
```json
"com.unity.xr.openxr": "1.14.0",
"com.unity.xr.meta-openxr": "2.1.0"
```
4. If versions differ, update the values, save, and let Unity reimport

**Q: VR headset not detected in Unity Editor**
- Ensure Quest Link is active in headset before pressing Play
- Check `Edit → Project Settings → XR Plug-in Management → OpenXR` is enabled on Android tab
- Restart Quest Link if connection drops

**Q: Build fails on Android**
- Confirm Android Build Support is installed via Unity Hub
- Set Minimum API Level to 29 in Player Settings
- Enable ARM64 architecture
- Set Scripting Backend to IL2CPP
- Enable Meta Quest Support under OpenXR Feature Groups

### Game

**Q: Egg cannot be grabbed**
- Check XR Grab Interactable Interaction Layer Mask matches Ray Interactor layer (both WaterEgg)
- Confirm Box Collider wraps the full egg mesh — use Edit Collider to check green bounds
- Confirm Rigidbody Is Kinematic is **OFF**
- Confirm XR Ray Interactor Select Input action is mapped to the trigger button

**Q: Lily pad highlight sequence not triggering**
- Confirm `LilyPadTrigger.cs` file exists in Assets (does not need to be manually added to hierarchy — it is added at runtime)
- Check ray turns white/valid when pointing at a lily pad
- Verify XR Ray Interactor Interaction Layer includes Default

**Q: GUI panel not appearing when trigger pulled**
- Check `openGUIAction` is assigned in PuzzleGUIScript Inspector
- Confirm Right Controller XR Ray Interactor Select Input is mapped to trigger
- Ensure ButtonPuzzleGUI Canvas Render Mode is **World Space**

**Q: Frog guide panel not following player**
- Confirm Player Camera slot in FrogGuideManager has Main Camera assigned
- Main Camera should be inside `XR Origin → Camera Offset → Main Camera`

**Q: Frog croaks play same number for all signs**
- Confirm each Sign has unique Min/Max Croaks values set in Inspector
- Confirm the updated `FrogCroakScript.cs` with `minCroaks`/`maxCroaks` public fields is applied

**Q: Puzzle states not randomising on restart**
- Confirm `EggStandRandomiser.cs` and `EggRandomiser.cs` are attached to their respective manager objects
- Spawn Points arrays must have more entries than objects (e.g. 6+ spawn points for 4 stands)
- Lily pad path randomises automatically on Start — no extra setup needed

