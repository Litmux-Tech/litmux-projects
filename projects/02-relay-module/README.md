# Relay module, 5 V

![The relay module in 3D](pictures/board.jpg)

A small controller such as an Arduino can only whisper: its pin gives about 20 milliamps. A pump or a lamp needs a shout. This board stands in between. The controller moves a switch, and the switch is a relay, so the two sides never touch.

## Watch it on YouTube

| How it works | How to make it |
|---|---|
| [![Watch: Relay Module Explained](pictures/video-how-it-works.jpg)](https://youtu.be/EapFG1IZxOg) | [![Watch: How to Make a Relay Module](pictures/video-how-to-make-it.jpg)](https://youtu.be/OjOwGwqYZQw) |

The pictures are 3D pictures of the design files.

| What | This board |
|---|---|
| Supply | 5 V, about 75 mA while the relay is on |
| Input | 3.3 V or 5 V from a controller's pin. It takes about 4 mA at 5 V, 2.5 mA at 3.3 V. High = on |
| Contacts | One changeover: COM, NO, NC. Up to 7 A |
| Board | 44 x 21 mm, two layers, 1.6 mm, two M3 holes |
| Between the two sides | 7.0 mm along the board, 3.7 mm through the air |

## Connect it

| Pin | Goes to |
|---|---|
| IN | A digital pin of the controller |
| 5V | The controller's 5 V, or a separate 5 V supply |
| GND | The controller's GND |

| Screw | What it does |
|---|---|
| COM (common) | The wire that is switched |
| NO (normally open) | Joined to COM only while the relay is on |
| NC (normally closed) | Joined to COM only while the relay is off |

## The parts, and what happens without each one

| Part | Value | Its job | Without it |
|---|---|---|---|
| K1 | SRD-05VDC-SL-C | The switch, moved by a coil | |
| Q1 | S8050 | Lets the weak pin control the coil's 70 mA | The pin is overloaded |
| R1 | 1 k | Limits the current into the transistor | Too much current for the pin and the transistor |
| R2 | 10 k | Keeps the relay off while the controller starts | The relay may click by itself |
| D1 | 1N4148W | Gives the coil's kick a way home | About 270 V at the transistor, which is made for 25 V |
| D2, R3 | Red, 1 k | A light: the relay is on | |
| C1 | 10 uF | A small store of energy beside the coil | The supply dips when the relay pulls in |
| J1, J2 | | Three pins, three screws | |

## Files

- `litmux/`: open `Relay Module.ltpcbproj` in [Litmux Studio](https://litmux.tech), the newest version. Press Run in the simulator and try it: take D1 out and see what the transistor says.
- `kicad/`: open `Relay Module.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip for the board, then the BOM and CPL files if the parts are to be fitted. Order 1 oz copper, black or any colour.

J1 is an ordinary 2.54 mm pin header, three pins. Fit it yourself.

## Safety

Learn with 12 volts or less. Mains voltage can kill. A mains load needs a fuse, a closed box and a qualified electrician.
