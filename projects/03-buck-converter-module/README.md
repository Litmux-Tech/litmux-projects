# Buck converter module, 5 V 2 A

![The buck converter module in 3D](pictures/board.jpg)

Give it anything from 7 to 24 volts and it gives 5 volts, up to 2 amps, on a USB-A socket and on two pins. A simple regulator would turn the difference into heat. This one switches the power on and off 500,000 times a second and lets a coil smooth it.

## Watch it on YouTube

| How it works | How to make it |
|---|---|
| [![Watch: Buck Converter Explained](pictures/video-how-it-works.jpg)](https://youtu.be/Ixs4B4kGqco) | [![Watch: How to Make a Buck Converter](pictures/video-how-to-make-it.jpg)](https://youtu.be/iU-vlFIeQxw) |

The pictures are 3D pictures of the design files.

| What | This board |
|---|---|
| Input | 7 to 24 V, on the green screw terminal |
| Output | 5 V, up to 2 A |
| Chip | TI TPS5430 |
| Board | 46 x 21 mm, two layers, 1.6 mm, two M3 holes |
| Heat, calculated | The chip's inside at 98 C with 24 V in, 2 A out and 25 C air (its limit is 125 C) |
| Protected against | Too much current, a battery connected the wrong way round, voltage spikes at the input |

## Connect it

| Where | Goes to |
|---|---|
| IN+ and GND, the green terminal | Battery, solar panel or adapter, 7 to 24 V |
| USB-A socket | Anything that charges or runs from 5 V USB, up to 2 A |
| 5V and GND pins | The same 5 V for your own board |
| EN pin | Leave it open: on. Joined to GND: off |

The USB socket gives power only.

## The parts, and what happens without each one

| Part | Value | Its job | Without it |
|---|---|---|---|
| U1 | TPS5430 | The fast switch, and the brain that watches the 5 V | |
| L1 | 10 uH | Smooths the pulses into a steady current | 0 V out |
| D1 | SS54 | Keeps the coil's current flowing while the switch is off | The chip is destroyed |
| C4 | 10 nF | Lifts the voltage that drives the chip's switch | It cannot switch on |
| R1, R2 | 10 k, 3.24 k | Tell the chip what 5 volts is | The wrong voltage |
| C1, C2, C3 | 100 uF, 2 x 10 uF | Quiet the input | |
| C5, C6 | 330 uF, 22 uF | Quiet the output | |
| F1 | 3 A | The fuse | |
| Q1, D3, R4 | SI2319A | Stop a battery that is connected the wrong way round | |
| D4, D5 | SMBJ24A, SMBJ5.0A | Catch voltage spikes at the input and the output | |
| D2, R5 | Green, 1 k | A light: 5 V is there | |

## Files

- `litmux/`: open `Buck Converter Module.ltpcbproj` in [Litmux Studio](https://litmux.tech). It needs the next version, which is coming soon: until then use the KiCad files. The chip runs in the simulator: take the coil or the diode out and see what happens.
- `kicad/`: open `Buck Converter Module.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip for the board, then the BOM and CPL files if the parts are to be fitted.

J3 is an ordinary 2.54 mm pin header, three pins. Fit it yourself.

## The first test

Connect 12 V through a supply that can limit the current to 0.2 A. Measure the 5 V pins before you plug anything into the USB socket.
