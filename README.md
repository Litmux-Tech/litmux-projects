# Litmux open projects

Electronics projects you can open, change, simulate and make. Each one has its videos: how it works, and how to build it from start to finish.

<table>
<tr>
<td width="50%" valign="top">
<a href="projects/01-555-led-flasher"><img src="projects/01-555-led-flasher/pictures/board-small.jpg" alt="555 LED flasher" width="100%"></a><br>
<b>1. <a href="projects/01-555-led-flasher">555 LED flasher</a></b><br>
Your first circuit and your first board: a timer, a capacitor and a light.<br>
Board: 30&nbsp;x&nbsp;27&nbsp;mm, one side of copper<br>
<a href="https://www.youtube.com/playlist?list=PLcfkHrQRnCjs">The four videos</a>
</td>
<td width="50%" valign="top">
<a href="projects/02-relay-module"><img src="projects/02-relay-module/pictures/board-small.jpg" alt="Relay module" width="100%"></a><br>
<b>2. <a href="projects/02-relay-module">Relay module</a></b><br>
How a small controller switches a big load, and why the diode matters.<br>
Board: 44&nbsp;x&nbsp;21&nbsp;mm<br>
<a href="https://youtu.be/EapFG1IZxOg">How it works</a>, <a href="https://youtu.be/OjOwGwqYZQw">how to make it</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="projects/03-buck-converter-module"><img src="projects/03-buck-converter-module/pictures/board-small.jpg" alt="Buck converter, 5 V 2 A" width="100%"></a><br>
<b>3. <a href="projects/03-buck-converter-module">Buck converter, 5&nbsp;V 2&nbsp;A</a></b><br>
How 24 volts becomes 5 volts without a hot chip.<br>
Board: 46&nbsp;x&nbsp;21&nbsp;mm<br>
<a href="https://youtu.be/Ixs4B4kGqco">How it works</a>, <a href="https://youtu.be/iU-vlFIeQxw">how to make it</a>
</td>
<td width="50%" valign="top">
<a href="projects/04-solid-state-relay-module"><img src="projects/04-solid-state-relay-module/pictures/board-small.jpg" alt="Solid state relay, 4 channels" width="100%"></a><br>
<b>4. <a href="projects/04-solid-state-relay-module">Solid state relay, 4 channels</a></b><br>
How light and a triac switch four lamps on the mains, and why the two sides stay 6&nbsp;mm apart.<br>
Board: 62&nbsp;x&nbsp;57.5&nbsp;mm<br>
<a href="https://youtu.be/3EW--QcmF-w">How it works</a>, <a href="https://youtu.be/Z_pguo5LvG0">how to make it</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="projects/05-mosfet-module"><img src="projects/05-mosfet-module/pictures/board-small.jpg" alt="MOSFET module, 4 channels" width="100%"></a><br>
<b>5. <a href="projects/05-mosfet-module">MOSFET module, 4 channels</a></b><br>
How a 3.3&nbsp;V pin switches and dims 12&nbsp;V, and how wide the copper must be.<br>
Board: 36&nbsp;x&nbsp;54&nbsp;mm<br>
<a href="https://youtu.be/I_0e9024P4c">How it works</a>, <a href="https://youtu.be/0w3_Qncg6NQ">how to make it</a>
</td>
<td width="50%" valign="top">
<a href="projects/06-motor-driver-module"><img src="projects/06-motor-driver-module/pictures/board-small.jpg" alt="Motor driver, 2 motors" width="100%"></a><br>
<b>6. <a href="projects/06-motor-driver-module">Motor driver, 2 motors</a></b><br>
How an H bridge turns a motor both ways, brakes it and sets its speed.<br>
Board: 46.5&nbsp;x&nbsp;38&nbsp;mm<br>
The videos are coming
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="projects/07-esp32-programmer"><img src="projects/07-esp32-programmer/pictures/board-small.jpg" alt="ESP32 programmer" width="100%"></a><br>
<b>7. <a href="projects/07-esp32-programmer">ESP32 programmer</a></b><br>
What BOOT and RESET do, and how a computer presses them.<br>
Board: 43.5&nbsp;x&nbsp;20&nbsp;mm<br>
The videos are coming
</td>
<td width="50%" valign="top">
<a href="projects/08-arduino-and-esp32-programmer"><img src="projects/08-arduino-and-esp32-programmer/pictures/board-small.jpg" alt="Arduino and ESP32 programmer" width="100%"></a><br>
<b>8. <a href="projects/08-arduino-and-esp32-programmer">Arduino and ESP32 programmer</a></b><br>
How a program gets into a bare chip: serial, bootloader and ISP.<br>
Board: 58&nbsp;x&nbsp;36&nbsp;mm<br>
The videos are coming
</td>
</tr>
</table>

New projects come with their videos on [YouTube, @LitmuxTech](https://www.youtube.com/@LitmuxTech). Subscribe there, so you don't miss them.

## What is in each folder

| Folder | What it is | Opens in |
|---|---|---|
| `litmux/` | The project itself: schematic, board, simulation | [Litmux Studio](https://litmux.tech), free download. Some projects need the next version, which is coming soon: their page says so |
| `kicad/` | The same schematic and board | [KiCad](https://www.kicad.org) 9 or newer |
| `fabrication/` | Gerbers, drill files, parts list and placement file | Any board house. Checked against JLCPCB's limits |

The two versions are the same design: the KiCad files are exported from the Litmux project, and the design checks of both programs find no error in them.

To take everything at once, press the green **Code** button above and choose **Download ZIP**.

## Before you order

- Order a few, test one, then order more.
- Look at the placement preview before you pay: compare the direction of every diode, chip and connector with the picture.

## Safety

Learn with low voltage: 24 volts DC or less. Mains voltage can kill. A mains load needs a fuse, a closed box and a qualified electrician.

## Use it, change it, sell it

The designs are open hardware under the [CERN Open Hardware Licence, version 2, Permissive](LICENSE). You may make them, change them and sell what you make. Keep the licence and the notice with the files. There is no warranty.

Found a mistake, or built one? Open an issue and tell us. A photo of your board is welcome.

Questions? Ask in our [WhatsApp community](https://chat.whatsapp.com/I5WV1AlZbm72ELvdvFkcuX).

Designed in Ghana by [Litmux Technologies](https://litmux.tech).
