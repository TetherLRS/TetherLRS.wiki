# TetherLRS

TetherLRS is a long-range telemetry and data link for drones, planes, rovers, boats and anything else with a serial port. It runs on the radio hardware many pilots
already own (ExpressLRS receivers and Tx modules, and mLRS boards) and turns two of them into a pair of data modems,
like SiK radios: one on the ground next to the ground station program, one on the vehicle on an autopilot
UART. It is an independent project with a radio link and a protocol of its own; whose work it builds on is in the
[credits](https://github.com/TetherLRS/TetherLRS/blob/dev/README.md#credits).

TetherLRS carries no RC channels. Fly with your usual radio link; TetherLRS carries telemetry, missions,
parameters and commands.

**Status: 2.0 is a release candidate**, 1.0.3 is the latest release. These pages describe 2.0. Built for 227 ExpressLRS receivers, 53 ExpressLRS Tx modules and
the mLRS STM32 boards. Read the
[disclaimer](https://github.com/TetherLRS/TetherLRS#disclaimer-and-responsibility) before you transmit.

## Start here

1. [[Getting Started]]: from two radios to a working link, in one page.
2. [[Supported Hardware]]: which boards, which builds.
3. [[The TetherLRS Tool]]: the desktop and web app that finds, backs up, flashes and sets up the radios.

## Set up

- [[Flight Controller Setup]]: INAV, ArduPilot, PX4.
- [[Ground Station Setup]]: QGroundControl, Mission Planner, Kite and others.
- [[Parameters]]: every setting, what it does, its default.
- [[Flashing and Going Back]]: backups, updates, and putting ExpressLRS or mLRS back.

## Features

- [[Advanced Use]]: how the two directions share the link, compression, several receivers on one ground radio, two radios bonded
  or redundant, automatic
  mode and band, a frequency plan of your own, the link key, a second serial output, USB as the data port, the
  loopback test.
- [[Dynamic Power and Downlink]]: power that follows the link, and a silent receiver.
- [[EU Region]]: the 868 MHz and 2.4 GHz rules chosen at run time.
- [[Tx Module Screens]]: the screen and joystick of Tx modules.
- [[SiK Compatibility]]: `+++`, AT commands and NETID.
- [[Command Line]]: the CLI of the ground radio.
- [[LEDs and Bind]]: what the LED says, and how to bind.

## When something is wrong

- [[Troubleshooting]]
- Questions: [Discussions](https://github.com/TetherLRS/TetherLRS/discussions/categories/q-a)
- A security problem: [in private](https://github.com/TetherLRS/TetherLRS/security/policy)

## For developers

- [[Building from Source]]
- [[Release Checklist]]
