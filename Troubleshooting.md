# Troubleshooting

## The radios do not connect

- **Same bind phrase?** The tool's Device page shows the ground radio's; a receiver alone shows its own on its serial
  port. Flash or set the same on both, or bind them: [[LEDs and Bind]].
- **Same band?** A 2.4 GHz radio and a 900 MHz radio never meet. A dual band radio works with a single band one on
  that band: set **RF Band** to it.
- **A mode both can do?** The ground radio offers only the modes the receiver can take too, once it has heard it; if
  they never met, binding sets the receiver to the ground radio's settings.
- **EU region** on one side only: the region travels with the Common parameters, so bind or set it on both.
- The LED tells what each radio is doing: slow blink searching, steady connected.

## The ground station does not see the aircraft

- Is the link up? (Device page, LED steady.)
- The flight controller's UART set to MAVLink telemetry at the aircraft radio's baud rate (115200 by default)? See
  [[Flight Controller Setup]].
- **Rx Ser Link Mode** matching what the flight controller sends: transp. for anything, mavlink or mavlinkX for MAVLink
  only, mspX for MSP only.
- The ground station program at the ground radio's baud rate (115200 by default).
- **QGroundControl** grabs the port at 57600 as a SiK radio: turn off AutoConnect for SiK radios and add a serial link
  at 115200. See [[Ground Station Setup]].

## The tool does not find the radio

- A receiver on its own serial port with firmware before 2.0: switch its ground radio off. While linked in transp. or
  mspX mode it takes what the tool sends as data for the link, not as commands. From 2.0 the tool finds it either way.
- A receiver as ground radio needs a USB serial adapter with its driver (CP210x, CH340, FTDI).
- Another program holds the port (a ground station, a terminal): close it, or disconnect there first.
- A radio on a flight controller is reached through the flight controller's port: pick it and the UART on the
  Firmware page.
- **Identify** on an ESP32 with ExpressLRS: ExpressLRS on ESP32 can be read only from the bootloader: hold the boot
  button while powering it, then Identify.

## No firmware list on the Firmware page

The list comes from the address under **Firmware from**. **Default** puts back this repository's site. Without
internet, point it at a local copy of a release's files.

## Servos twitch, or sensors act up, while the aircraft radio transmits

RF from the aircraft radio's antenna can get into servo leads and sensors, more at higher power and with the antenna
close to the wiring. Lower **Rx Power**, move the antenna, or try **Tx Downlink** off to confirm: see
[[Dynamic Power and Downlink]].

## A Tx module restarts or drops out at high power

USB alone may not power its higher levels: power it the way its maker says, or lower **Tx Power**.

## Something else

Ask in [Discussions](https://github.com/TetherLRS/TetherLRS/discussions/categories/q-a), or send a
[bug report](https://github.com/TetherLRS/TetherLRS/issues/new?template=bug-report.yml) with the radios (product
names), the TetherLRS version (`v` on the [[Command Line]]), what you did and what happened.
