# Schematics and Assembly Instructions

Here are the full assembly instructions for the physical puzzle board, including the schematics and STLs.

Required components: 

- Arduino Uno/Mega (I used the Mega for more I/O pins, but an Uno will also have enough pins) 
- [4x3 Button Matrix](https://core-electronics.com.au/4x3-button-matrix-keypad.html?gad_source=1&gad_campaignid=17417005429&gclid=EAIaIQobChMIvYSOnPS0lAMVFopmAh29Hg7WEAQYAiABEgJazfD_BwE) 
- [8x8 LED Matrix Display Module (assembled with driver)](https://www.jaycar.com.au/duinotech-arduino-compatible-8-x-8-led-dot-matrix-display/p/XC4499?gad_source=1&gad_campaignid=23154998342&gclid=EAIaIQobChMI4oPN5vS0lAMVaZhmAh1h1RfrEAQYAiABEgKddvD_BwE)
- [4-digit 14 Segment Alphanumeric Display Module](https://www.jaycar.com.au/quad-14-segment-alphanumeric-display-module/p/XC3715)
- [2-axis Joystick](https://www.jaycar.com.au/arduino-compatible-x-and-y-axis-joystick-module/p/XC4422)
- [RGB-LED](https://www.jaycar.com.au/arduino-compatible-rgb-led-module/p/XC4428?gad_source=1&gad_campaignid=23154998342&gclid=EAIaIQobChMI4Y2xrPW0lAMVAolmAh2TjSOfEAQYASABEgJRMvD_BwE) (be mindful of the common cathode/anode differences in some models and connect them accordingly) 
- RFID reader/card (I used the [RC522](https://www.digikey.com.au/en/products/detail/sunfounder/CN0090/18668629?gclsrc=aw.ds&gad_source=1&gad_campaignid=22326148211&gclid=EAIaIQobChMIl9ijxfW0lAMVmZhmAh39NSE5EAQYAyABEgK0gfD_BwE) module) 
- Lots of Jumper Cables!! 


Assembly instructions: 
- Attach modules to [3D printed board](https://github.com/Didi416/RoboticsStudio2_XRProject/blob/main/RS2_PuzzleBoard_STL.STL) as shown in the image [below](#assemble-puzzle-board)
- Connect Dupont jumpers from header pins from each module to the Arduino Mega (reference the [pinout table](#pinouts-configuration-table) and [schematics](#schematic-diagram) diagram) 
- Flash the [main.cpp](https://github.com/Didi416/RoboticsStudio2_XRProject/blob/main/RS2_Puzzle_Board_Node/src/main.cpp) file to Arduino 
- Test it out!! 

### Schematic Diagram:
<p align="center"><img width="70%"alt="Schematics_RS2_PuzzleBoard" src="https://github.com/user-attachments/assets/4344ff30-17f4-4aa2-8540-175a6573f4f6" /><br><em>Puzzle Board Schematics</em></p>

### Pinouts Configuration Table:

| Module / Pin | Arduino Mega Pin |
|--------|------------------|
| **4x3 Button Matrix** | |
| 1 | Digital I/O Pin 2 |
| 2 | Digital I/O Pin 3 |
| 3 | Digital I/O Pin 4 |
| 4 | Digital I/O Pin 5 |
| 5 | Digital I/O Pin 6 |
| 6 | Digital I/O Pin 7 |
| 7 | Digital I/O Pin 8 |
| **8x8 LED Matrix Display Module** | |
| VCC | 5V |
| GND | GND |
| SDA | SDA (D20) |
| SCL | SCL (D21) |
| **4-digit 14 Segment Alphanumeric Module** | |
| VCC | 5V |
| GND | GND |
| SDA | SDA (D20) |
| SCL | SCL (D21) |
| VI2C | 5V |
| **2-Axis Joystick (with push button)** | |
| VCC | 5V |
| GND | GND |
| VRx | A0 |
| VRy | A1 |
| SW (switch/push button) | D12 |
| **RGB LED Module (common cathode)** | |
| R (red) | D9 |
| G (green) | D10 |
| B (blue) | D11 |
| - (GND) | GND |
| **RFID Module (RC522)** | |
| 3V3 | 3V3 (connecting to 5V WILL fry the chip!!) |
| GND | GND |
| RESET | D48 |
| MISO | MISO (D50) |
| MOSI | MOSI (D51) |
| SCK | SCK (D52) |
| SDA/SS | SDA/SS (D53) |
| IRQ (not used) | NC |

### Assemble Puzzle Board
<table>
  <tr>
    <td align="center" width="50%"><img width="100%" alt="STL_PuzzleBoard" src="https://github.com/user-attachments/assets/bba0f1ec-6b7c-47c2-ad15-ceeed024f1ad" /><br><em>STL of Puzzle Board</em></td>
    <td align="center" width="50%"><img width="100%" alt="AssembledBoard" src="https://github.com/user-attachments/assets/9676bf4c-5a27-44ad-8fe8-969a68fb386a" /><br><em>Assembled Puzzle Board</em></td>
  </tr>
</table>