# Getting Started

You need two radios: a **ground radio** (Tx), plugged into the computer, and an **aircraft radio** (Rx), on a flight
controller UART. Almost any ExpressLRS receiver can be either; an ExpressLRS Tx module can be the ground radio. Both
must use the same frequency band: two 2.4 GHz radios, two 900 MHz radios, or a dual band radio with either.

## 1. Get the tool

- Desktop app for Windows, macOS and Linux: from [Releases](https://github.com/TetherLRS/TetherLRS/releases).
- Web app, in Chrome or Edge: [tetherlrs.github.io/TetherLRS](https://tetherlrs.github.io/TetherLRS/).

See [[The TetherLRS Tool]] for what each page does.

## 2. Flash both radios

Connect a radio to the computer: a receiver through a USB serial adapter, a Tx module or a board with its own USB
directly, or a receiver already wired to a flight controller through the flight controller's USB (the tool opens the
INAV or Betaflight serial passthrough; nothing is saved on the flight controller).

On the **Firmware** page:

1. Pick the radio and press **Identify**. The tool reads what runs on it: ExpressLRS, mLRS or TetherLRS.
2. **Connect** takes it into its bootloader.
3. **Back up to a file**. Keep it: it puts the radio back exactly as it was. See [[Flashing and Going Back]].
4. Choose **Ground radio (Tx)** or **Aircraft radio (Rx)**.
5. Type a **bind phrase**: six characters, a to z, 0 to 9 and `# . _ -`, or press **Random**. Use the same phrase on
   both radios: radios with the same phrase find each other, others ignore them. A **link key** next to it is
   optional: with encryption on, it keeps the key from resting on the phrase alone; the same one on both radios. See
   [[Advanced Use]].
6. Check the board the tool picked from what Identify found, and **Flash**.

Do the other radio the same way, with the other role and the same bind phrase.

## 3. The aircraft radio

Wire the receiver's serial port to a free UART of the flight controller, as you would an ExpressLRS receiver, and set
that UART to MAVLink telemetry at 115200 baud. The link carries it as it is; for an autopilot, set **Rx Ser Link Mode**
to `mavlinkX` on the tool's Parameters page. Details for INAV, ArduPilot and PX4: [[Flight Controller Setup]].

## 4. The ground radio

Plug it into the computer and connect the ground station program to its serial port; the radio finds the program's speed.
Details for
QGroundControl, Mission Planner and Kite: [[Ground Station Setup]].

## 5. Check the link

On the tool's **Device** page, connect to the ground radio: it shows both radios and the link. The **Link** page shows
link quality, signal and data both ways as they change. The speed starts at Long and goes up by itself while the signal
is good, so give it a minute before measuring. The radios' LEDs show the link too: see [[LEDs and Bind]].

If they do not connect: [[Troubleshooting]].
