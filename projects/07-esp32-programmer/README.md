# ESP32 programmer

![The ESP32 programmer in 3D](pictures/board.jpg)

One USB-C plug and seven pins. It puts a program into a bare ESP32 module or into a board of your own, and it presses BOOT and RESET by itself.

The videos of this board are coming. They will be on the [Litmux Tech channel](https://www.youtube.com/@LitmuxTech).

The pictures are 3D pictures of the design files.

| What | This board |
|---|---|
| Computer | USB-C, with a CH340C chip. If the computer finds no port, install WCH's CH340 driver |
| Gives out | 3.3 V, and 5 V (about 4.5 V behind its protection) |
| Fuse | 0.5 A, it closes again by itself |
| Board | 43.5 x 20 mm, two layers, 1.6 mm. The part with the plug sticks out, so it reaches through the wall of a case |

## Connect it

| Pin | Goes to, on the ESP32 |
|---|---|
| GND | GND |
| 5V | The 5 V input of a board that makes its own 3.3 V. Leave it open for a bare module |
| 3V3 | 3V3 of a bare module. Leave it open when the board has its own supply |
| EN | EN |
| TX | TX of the ESP32 |
| RX | RX of the ESP32 |
| IO0 | IO0 (on the ESP32-C3 it is IO9) |

Give the ESP32 one supply, never two.

## The parts, and what happens without each one

| Part | Value | Its job | Without it |
|---|---|---|---|
| U3 | CH340C | Turns USB into the two wires that an ESP32 understands | |
| Q1, Q2 | S8050 | Press BOOT and RESET for you, as on Espressif's own boards | You hold BOOT with a finger for every upload |
| C4 | 1 uF | Makes RESET come back a little later than BOOT | It misses the moment now and then, above all on Windows |
| R1, R2 | 5.1 k | Tell a USB-C cable that this board wants power | Nothing at all with a USB-C to USB-C cable |
| U1 | USBLC6-2SC6 | Takes the sparks from your fingers at the plug | |
| F1, D1 | 0.5 A, B5819W | Hold back a short circuit, and let no current back into the computer | A mistake on your own board reaches the computer |
| U2, C1 to C3 | AP2112K, 3.3 V | The supply of the ESP32 | |
| R3, R4 | 330 ohm, 1 k | A wire in the wrong hole costs nothing | |
| SW1, SW2 | BOOT, RESET | For your finger, when you want to do it yourself | |
| D2, D3, D4 | Green, yellow | Power, and the two wires at work | |

## Files

- `litmux/`: open `ESP32 Programmer.ltpcbproj` in [Litmux Studio](https://litmux.tech), the newest version.
- `kicad/`: open `ESP32 Programmer.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip for the board, then the BOM and CPL files if the parts are to be fitted. All of them are on the front.

J2 is an ordinary 2.54 mm pin header, seven pins. Fit it yourself.
