# 555 LED flasher

![The 555 LED flasher in 3D](pictures/board.jpg)

A light that switches itself on and off, three times every two seconds. Eight parts, one side of copper, and holes big enough to drill at home. It is the first circuit and the first board of the video series [Your First PCB](https://www.youtube.com/playlist?list=PLcfkHrQRnCjs).

## Watch it being made, from start to finish

| 1. Design and simulate | 2. The schematic and its check |
|---|---|
| [![Watch: 1. Design and simulate](pictures/video-1.jpg)](https://youtu.be/EyH5abLEGnM) | [![Watch: 2. The schematic and its check](pictures/video-2.jpg)](https://youtu.be/cCqDxiS9Gsc) |
| **3. The board layout** | **4. Order it or mill it** |
| [![Watch: 3. The board layout](pictures/video-3.jpg)](https://youtu.be/aQBhjN6LdCY) | [![Watch: 4. Order it or mill it](pictures/video-4.jpg)](https://youtu.be/fHDVG-TKfUA) |

The picture is a 3D picture of the design files.

| What | This board |
|---|---|
| Supply | 9 V, on the screw terminal |
| Speed | On for 0.33 s, off for 0.33 s |
| Board | 30 x 27 mm, one side of copper, 1.6 mm |
| Made for | A small CNC machine, etching at home, or a board house |

## How it works

Capacitor C1 is a small tank. R1 and R2 fill it. When it is two thirds full, the 555 chip opens a tap and it empties. When it is one third full, the tap closes and it fills again. Each time, the chip switches the light.

Want it slower? Use a bigger C1 or a bigger R2.

## The parts

| Part | Value | Its job |
|---|---|---|
| U1 | 555 timer, DIP-8 | Watches the capacitor and switches the light |
| R1 | 1 k | Fills the capacitor, and protects the chip while it empties it |
| R2 | 47 k | Sets the speed, together with C1 |
| C1 | 10 uF, 16 V or more | The tank. Its + leg goes to the pad marked + |
| C2 | 10 nF | Keeps the chip's reference quiet |
| R3 | 470 ohm | Limits the current through the light |
| D1 | Red LED, 5 mm | The light. The flat side is the minus side |
| B1 | Screw terminal, 5.08 mm | 9 V in |

## Files

- `litmux/`: open `555 LED Flasher.ltpcbproj` in [Litmux Studio](https://litmux.tech). It needs the next version, which is coming soon: until then use the KiCad files. Press Run in the simulator, then change R2 and watch the speed change. PCB Milling makes the G-code for a CNC machine from the same board.
- `kicad/`: open `555 LED Flasher.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip to a board house. The parts are ordinary ones with legs, so buy them where you like and solder them yourself.
