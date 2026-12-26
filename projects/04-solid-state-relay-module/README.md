# Solid state relay module, 4 channels

![The solid state relay module in 3D](pictures/board.jpg)

A relay switches a lamp with a moving contact. It clicks, and one day the contact wears out. This board does the same job with no moving part at all. Light carries the signal from the 5 V side to the mains side, and a triac does the switching.

## Watch it on YouTube

| How it works | How to make it |
|---|---|
| [![Watch: Solid State Relay Explained](pictures/video-how-it-works.jpg)](https://youtu.be/3EW--QcmF-w) | [![Watch: How to Make a 4 Channel Solid State Relay Module](pictures/video-how-to-make-it.jpg)](https://youtu.be/Z_pguo5LvG0) |

The pictures are 3D pictures of the design files. Do not connect the board to the mains until you have read "Safety" below.

| What | This board |
|---|---|
| Supply | 5 V, about 14 mA for each channel that is on |
| Inputs | 3.3 V or 5 V from a controller's pin. Each takes about 4 mA at 5 V, 2.6 mA at 3.3 V. High = on |
| Outputs | Four, **AC loads only**, up to 250 V AC and 1 A each with all four on. No heat sink |
| What 1 A means | About 230 W on a 230 V supply. For a bigger load use a bigger solid state relay or a contactor |
| Fuse | 5 A quick, 5 x 20 mm, ceramic. Buy its two clips with it |
| Board | 62 x 57.5 mm, two layers, 1.6 mm, four M3 holes |
| Between the two sides | At least 6 mm of bare board, from edge to edge |

## Connect it

| Pin | Goes to |
|---|---|
| GND | The controller's GND |
| 5V | The controller's 5 V, or a separate 5 V supply |
| IN1 to IN4 | One digital pin of the controller for each channel |

| Screw | What it does |
|---|---|
| L (live in) | The live wire of the supply comes in here, once, for all four channels |
| OUT1 to OUT4 | The switched live, one for each load |

The neutral wire never comes to this board. It goes from the supply straight to the loads.

## The parts of one channel, and what happens without each one

| Part | Value | Its job | Without it |
|---|---|---|---|
| Q1 | S8050 | Lets the weak pin switch the light inside the opto-triac | The pin has to carry it |
| R1 | 1 k | Limits the current into the transistor | Too much current for the pin and the transistor |
| R5 | 10 k | Keeps the channel off while the controller starts | The load may come on by itself |
| R9 | 150 ohm | Sets about 12 mA through the two lights | Both lights burn |
| D1 | Red | Shows that the channel is on | |
| U1 | MOC3083M | Carries the signal across with light, and waits until the mains passes zero | Nothing keeps the mains away from your controller |
| R13 | 360 ohm | Limits the current when the opto-triac fires the triac | The opto-triac can die |
| R17 | 330 ohm | Keeps the triac from firing on a little noise | It may switch on by itself |
| Q5 | BTA16-800BW | The switch | |
| RV1 | 470 V | Takes the surge when the voltage on the mains jumps | A surge can kill the triac |

F1 is shared by all four channels. It opens before a short circuit destroys a triac.

## Why AC only

A triac lets go when the current through it passes zero. On the mains that happens 100 times every second. The current from a battery never passes zero, so on DC a channel would switch on and never switch off.

## Files

- `litmux/`: open `Solid State Relay Module.ltpcbproj` in [Litmux Studio](https://litmux.tech). It needs the next version, which is coming soon: until then use the KiCad files. Press Run in the simulator and click the switches.
- `kicad/`: open `Solid State Relay Module.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip for the board, then the BOM and CPL files if the parts are to be fitted. Order 1 oz copper.

J1 is an ordinary 2.54 mm pin header, six pins. Fit it yourself.

## Safety

**Mains voltage can kill.** Every metal part on the MAINS side of this board is live, also when a channel is off. A triac that is off still lets a very small current through, so an output is never safe to touch.

- Learn with 12 V AC from a transformer first.
- For the mains: a closed box, the fuse in its place, and a qualified electrician.
- Pull the plug before you touch the board. Switching the channel off is not enough.
