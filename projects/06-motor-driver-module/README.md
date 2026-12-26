# Motor driver module, 2 motors

![The motor driver module in 3D](pictures/board.jpg)

Two DC motors, each one forward and in reverse, braked, and at any speed. It is what a small robot car needs between its controller and its wheels.

The videos of this board are coming. They will be on the [Litmux Tech channel](https://www.youtube.com/@LitmuxTech).

The pictures are 3D pictures of the design files.

| What | This board |
|---|---|
| Supply | 7 to 24 V DC |
| Motors | Two, 1 A each for as long as you like, up to 2.5 A while a motor starts. The chip holds it at 2.5 A |
| Inputs | 3.3 V or 5 V from a controller's pins, two for each motor. PWM (switching on and off very fast) sets the speed |
| Chips | Two TI DRV8870, an H bridge each |
| Protected against | Too much current, too much heat, a supply connected the wrong way round, voltage spikes |
| Fuse | 5 A quick, in a holder: pull the blown one out, push a new one in |
| Board | 46.5 x 38 mm, two layers, 1.6 mm, four M3 holes |

## Connect it

| Pin or screw | Goes to |
|---|---|
| SUPPLY, + and − | A battery or adapter, 7 to 24 V |
| MOTOR A, MOTOR B | The two wires of each motor. It turns the wrong way? Swap the two wires |
| GND, A1, A2, B1, B2 | The controller's GND and four of its pins |

| A1 | A2 | Motor A |
|---|---|---|
| High | Low | Forward |
| Low | High | Reverse |
| High | High | Brake |
| Low | Low | Rolls out freely |

B1 and B2 do the same for motor B. For less speed keep A1 high, and switch A2 on and off very fast (PWM). The longer A2 is low, the faster the motor turns.

## The parts, and what happens without each one

| Part | Value | Its job | Without it |
|---|---|---|---|
| U1, U2 | DRV8870 | Four switches for each motor, and the logic that never lets two of them short the supply | |
| R2, R3 | 0.1 ohm, 1 W | The chip measures the motor's current here, and holds it at 2.5 A | With a wire in its place there is no limit any more |
| U3, R4 | CJ431, 3.9 k | An exact 2.5 V: the chip's yardstick for the current | |
| Q1, D2 | AO4407A, 12 V Zener | Let current in only when the supply is the right way round | A battery the wrong way round destroys the chips |
| D1 | SMBJ26A | Catches voltage spikes on the supply | |
| C1 | 100 uF | Takes the energy that a braked motor sends back | The supply's voltage jumps |
| R5 to R8 | 1 k | Protect the controller's pins while the board has no power | |
| D3 to D6 | Green | One at each motor screw: it shows which one is plus | |
| D7 | Red | The supply is there | |
| F1 | 5 A | The fuse, a Littelfuse 0154005.DR: the holder comes with the fuse in it. Spare fuses are 0451005.MRL, 6.1 x 2.5 mm | A short circuit burns the copper |

## Files

- `litmux/`: open `Motor Driver Module.ltpcbproj` in [Litmux Studio](https://litmux.tech). It needs the next version, which is coming soon: until then use the KiCad files. Press Run in the simulator, click the switches and watch the motors.
- `kicad/`: open `Motor Driver Module.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip for the board, then the BOM and CPL files if the parts are to be fitted. The two chips have a metal plate underneath, so let the factory solder them.

J4 is an ordinary 2.54 mm pin header, five pins. Fit it yourself.

## Safety

This board is for low voltage only. Never connect the mains to it.
