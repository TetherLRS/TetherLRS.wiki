# The TetherLRS Tool

One app, two forms:

- **Desktop app** for Windows, macOS and Linux, from [Releases](https://github.com/TetherLRS/TetherLRS/releases).
- **Web app** in Chrome or Edge (they have Web Serial): [tetherlrs.github.io/TetherLRS](https://tetherlrs.github.io/TetherLRS/).

Both do the same. The tool talks to the ground radio through its command line, which it opens with SiK's `+++`; it
finds TetherLRS radios on USB serial adapters by itself.

## Device

The list of ports, with what the tool knows of each: a TetherLRS ground radio, a receiver, a flight controller.
Pick the ground radio and **Connect**: the cards show the ground radio, the aircraft radio when the link is up, and the
link (mode, band, region). **Demo Tx** answers like a TetherLRS ground radio, with no hardware, to try the tool.

## Parameters

The settings of both radios, in three groups: **Radio link** (changing these restarts both radios), **Ground radio
(Tx)** and **Aircraft radio (Rx)** (read from the receiver while it is connected). Only what the hardware allows is
offered. Every setting is described in [[Parameters]].

A receiver alone, with no ground radio near, can also be set directly on its own serial port.

## Link

Link quality, valid frames, signal, SNR, transmit power and data, both ways, live and as a graph. With the EU region on,
it also counts the frames the ground radio held back for a busy channel or for the on-time limits: see [[EU Region]].

## Terminal

The ground radio's command line, as text: see [[Command Line]].

## Firmware

Identify, back up, flash, update and go back. Step by step in [[Getting Started]] and [[Flashing and Going Back]].

- A radio wired to a flight controller is reached through the flight controller's USB: the tool opens the INAV or
  Betaflight serial passthrough on the UART you choose. It sends only what opens the passthrough and never saves
  anything on the flight controller.
- **Firmware from** says where the firmware list comes from: by default this repository's site, which carries the
  latest release's builds. **Change** takes another address (a local build, a fork's site); **Default** goes back.
  Older releases' files stay on the [Releases](https://github.com/TetherLRS/TetherLRS/releases) page.
