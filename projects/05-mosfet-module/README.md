# MOSFET module, 4 channels

![The MOSFET module in 3D](pictures/board.jpg)

An LED strip, a pump, a fan, a valve: four of them, switched or dimmed straight from the pins of an ESP32, a Raspberry Pi or an Arduino. No relay, no click, and fast enough to dim.

## Watch it on YouTube

| How it works | How to make it |
|---|---|
| [![Watch: MOSFET as a Switch Explained](pictures/video-how-it-works.jpg)](https://youtu.be/I_0e9024P4c) | [![Watch: How to Make a MOSFET Module](pictures/video-how-to-make-it.jpg)](https://youtu.be/0w3_Qncg6NQ) |

The pictures are 3D pictures of the design files.

The videos show revision A of this board. The files here are revision B: the fuse now sits in a holder, so a blown one is changed without a soldering iron. The board is 1 mm longer, which gives the screw heads and the capacitor more room. The circuit is the same.

| What | This board |
|---|---|
| Supply | 5 to 15 V DC, on the screws marked DC IN |
| Inputs | 3.3 V or 5 V from a controller's pin. High = on. PWM (switching on and off very fast) dims the load |
| Outputs | Four, for DC loads: 2 A each, 7 A for all four together |
| Fuse | 10 A quick, in a holder: pull the blown one out, push a new one in |
| Board | 36 x 55 mm, two layers, 1.6 mm, four M3 holes |

## Connect it

| Pin or screw | Goes to |
|---|---|
| DC IN, + and − | The supply of your loads, 5 to 15 V |
| GND, IN1 to IN4 | The controller's GND and one pin for each channel. Always connect GND too: the current of the pin goes back that way |
| OUT1 to OUT4, + | The load's plus wire |
| OUT1 to OUT4, − | The load's minus wire. The board switches this one, so it is not ground |

## The parts, and what happens without each one

| Part | Value | Its job | Without it |
|---|---|---|---|
| Q1 to Q4 | AO3400A | The switch. Its maker promises 48 milliohm with 2.5 V on the gate, so 3.3 V opens it well. An IRF520 needs 10 V | |
| R1 to R4 | 220 ohm | Hold the short current that charges the gate | The pin gives more than it should, every time it switches |
| R5 to R8 | 10 k | Keep the channel off while the controller starts | The pump may start by itself |
| D1 to D4 | SS34 | Give the current of a motor or a valve a way home when the switch opens | A spike of voltage kills the MOSFET |
| D5 to D8, R9 to R12 | Green, 2.2 k | A light at each output: it shows that the channel really conducts | |
| D9 | SMBJ15A | Catches voltage spikes on the supply | |
| C1 | 100 uF | A small store of energy beside the outputs | The supply dips when a motor starts |
| F1 | 10 A | The fuse, a Littelfuse 0154010.DR: the holder comes with the fuse in it. Spare fuses are 0451010.MRL, 6.1 x 2.5 mm | A short circuit burns the copper |

## Files

- `litmux/`: open `MOSFET Module.ltpcbproj` in [Litmux Studio](https://litmux.tech). It needs the next version, which is coming soon: until then use the KiCad files. Press Run in the simulator and click the switches.
- `kicad/`: open `MOSFET Module.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip for the board, then the BOM and CPL files if the parts are to be fitted.

J2 is an ordinary 2.54 mm pin header, five pins. Fit it yourself.

## Safety

This board is for low voltage only. Never connect the mains to it.
