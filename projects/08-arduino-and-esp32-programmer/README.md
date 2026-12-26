# Arduino and ESP32 programmer

![The programmer in 3D](pictures/board.jpg)

The larger brother of the [ESP32 programmer](../07-esp32-programmer). One USB-C plug programs three kinds of boards: an ESP32, a board with a bootloader such as an Arduino Pro Mini, and a new, empty ATmega chip.

The videos of this board are coming. They will be on the [Litmux Tech channel](https://www.youtube.com/@LitmuxTech).

The pictures are 3D pictures of the design files.

| What | This board |
|---|---|
| Computer | USB-C, with a CH340C chip |
| ESP32 | Seven pins. It presses BOOT and RESET by itself |
| Serial | Six pins, as on an Arduino Pro Mini. It resets the board by itself |
| ISP | The six pin plug of Atmel's own programmer, for an ATmega with nothing in it yet |
| Voltage for your board | 3.3 V or 5 V, chosen with a switch. A yellow light says 5 V |
| Current | 0.5 A at most. A red light says that it is too much |
| CLK pin | 1 MHz, to save a chip that was told to wait for a crystal it does not have |
| Board | 58 x 36 mm, two layers, 1.6 mm, two M3 holes |

## Before its first use

The ATmega328P on the board needs its own program once: ArduinoISP, one of the examples in the Arduino IDE. Close the jumper SELF and send it in through the ISP plug with another programmer, an Arduino Uno for example. Then open SELF again.

## How to use it

| To program | The switch SERIAL / ISP | The switch 3.3 V / 5 V | Connect |
|---|---|---|---|
| An ESP32 | SERIAL | It does not matter, the ESP32 has its own 3.3 V | The seven pins ESP32 |
| An Arduino Pro Mini or a board with a bootloader | SERIAL | As the board says | The six pins SERIAL |
| An empty ATmega | ISP | As your circuit needs | The plug ISP |

## Files

- `litmux/`: open `Programmer Module.ltpcbproj` in [Litmux Studio](https://litmux.tech), the newest version. The schematic has three pages.
- `kicad/`: open `Programmer Module.kicad_pro` in KiCad.
- `fabrication/`: upload the gerbers zip for the board, then the BOM and CPL files if the parts are to be fitted. All of them are on the front.

The pin headers are ordinary 2.54 mm ones. Fit them yourself.
