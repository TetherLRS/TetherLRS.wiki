# Troubleshooting

## The radios do not connect

- **Same bind phrase?** The tool's Device page shows the ground radio's; a receiver alone shows its own on its serial
  port. Flash or set the same on both, or bind them: [[LEDs and Bind]].
- **Same band?** A 2.4 GHz radio and a 900 MHz radio never meet. A dual band radio works with a single band one on
  that band: set **RF Band** to it.
- **A mode both can do?** The ground radio offers only the modes the receiver can take too, once it has heard it; if
  they never met, binding sets the receiver to the ground radio's settings.
- **Privacy** on, and the radios never bound? The same bind phrase links them only while Privacy is off. Bind them, or give
  both the same link key: see [[Encryption|Advanced Use]].
- **EU region** on one side only: the region travels with the Common parameters, so bind or set it on both.
- The LED tells what each radio is doing: slow blink searching, steady connected.

## The ground station does not see the vehicle

- Is the link up? (Device page, LED steady.)
- The flight controller's UART set to MAVLink telemetry at the receiver's baud rate (115200 by default)? See
  [[Flight Controller Setup]].
- **Rx Ser Link Mode** matching what the flight controller sends: transp. for anything, mavlink or mavlinkX for MAVLink
  only, mspX for MSP only.
- The ground station program at 57600, 115200 or 230400 baud: with **Tx Ser Baudrate** = auto the ground radio follows. The
  tool's Terminal page, or `log` on the [[Command Line]], shows the speeds it found. A program that only listens
  needs 115200; with a speed set by hand, the program needs that one. See [[Ground Station Setup]].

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

## The link is short, or was lost

- The tool's **History** page shows how the link was in each second it was up. A signal that fades slowly is range;
  one that falls at once and comes back is something in the way or an antenna turned away; a good signal with a poor link
  quality is another transmitter on the band.
- The ground radio leaves channels that are disturbed by itself, for others of the band, and its log says so. `listfreqs` on
  the command line shows how many of the frames get through on each channel.
- **Channel scan** on the Test page shows what else is on the air where the ground radio stands, and which WiFi channel to
  leave out.

## Servos twitch, or sensors act up, while the receiver transmits

RF from the receiver's antenna can get into servo leads and sensors, more at higher power and with the antenna
close to the wiring. Lower **Rx Power**, move the antenna, or try **Tx Downlink** off to confirm: see
[[Dynamic Power and Downlink]].

## A Tx module restarts or drops out at high power

USB alone may not power its higher levels: power it the way its maker says, or lower **Tx Power**.

## The data stops for a moment now and then

With **Mode** = Auto a change of speed takes a few cycles, some 0.1 to 0.3 s. The Device page shows the speed in use, and `log`
on the [[Command Line]] when it changed. If it changes all the time though the signal is good, something else transmits on the
band: see *Beside other links* in [[Advanced Use]]. If your data cannot pause, choose a fixed speed: see [[Parameters]].

## Pieces of the data are missing

The link sends lost frames again until they arrive, so look at the serial ports: `log` tells when a port's queue was full.
The fast speeds carry more than a port at 115200 passes on (Turbo+, and two bonded radios at Turbo or Fast+). The radios even out bursts of some kB
between them; what is more than the slower port takes for longer is lost. Set both ports to a faster speed, or send less. Telemetry is
compressed on the air, so from Fast on it can fill a port at 115200 too.

## The link is poor beside another radio

An ExpressLRS module, a WiFi access point or a video transmitter near one of the antennas covers a weak signal from far away.
Move the antennas apart, or put one of the two links on another band: see *Beside other links* in [[Advanced Use]].

## Sending a report

Connect the ground radio in the tool and press **Save log for a GitHub issue** on the Terminal page: one text file with both
radios' names, versions, settings and logs, the link's last minute, and what the tool did. Read it before you send
it: the bind phrase, the link key and the serial numbers are left out, and the tool sends nothing by itself. Attach it
to a [bug report](https://github.com/TetherLRS/TetherLRS/issues/new?template=bug-report.yml).

- Make it **before switching the radios off**: their logs do not outlive the power.
- With the link down, the receiver's part is missing: connect it to the computer on its own serial port and make
  a second file.
- Without the tool: `v`, `pl`, `log`, `log rx` on the [[Command Line]]. Take the bind phrase out of what `pl` prints.

## Something else

Ask in [Discussions](https://github.com/TetherLRS/TetherLRS/discussions/categories/q-a), or send a report as above, with
the radios' product names, what you did and what happened.
