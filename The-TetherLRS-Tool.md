# The TetherLRS Tool

One app, two forms:

- **Desktop app** for Windows, macOS and Linux, from [Releases](https://github.com/TetherLRS/TetherLRS/releases).
- **Web app** in Chrome or Edge (they have Web Serial): [tetherlrs.github.io/TetherLRS](https://tetherlrs.github.io/TetherLRS/).

Both do the same. The tool talks to the ground radio through its command line, which it opens with SiK's `+++`; it
finds TetherLRS radios on USB serial adapters by itself.

## Device

The list of ports, with what the tool knows of each: a TetherLRS ground radio, a receiver, a flight controller.
Pick the ground radio and **Connect**: the cards show the ground radio, the aircraft radio when the link is up, and the
link (mode, band, region, and the radio scheme the pair runs). **Demo Tx** answers like a TetherLRS
ground radio, with no hardware, to try the tool.

## Parameters

The settings of both radios, in four groups: **Radio link** (changing these restarts both radios), **Ground radio
(Tx)**, **Aircraft radio (Rx)** (read from the receiver while it is connected) and **Advanced** (radio
scheme, the number of receivers and a receiver's slot, the receiver's downlink, second serial output and test, the
link key and the custom plan: see [[Advanced Use]]). Only what the hardware allows is offered; a **?** beside a
setting explains it. Every setting is described in [[Parameters]].

With several receivers the **Device** page lists them (slot, name, link quality, signal), **Select** chooses the one
the parameters are of, and **Bind to slot** binds a receiver to a slot. The **Link** card says which mode an
automatic link is running and whether bonded radios run two lanes.

A receiver alone, with no ground radio near, can also be set directly on its own serial port.

## Link

Link quality, valid frames, signal, SNR, transmit power and data, both ways, live and as a graph. With the EU region on,
it also counts the frames the ground radio held back for a busy channel or for the on-time limits: see [[EU Region]].

**Channel scan**: the ground radio stops the link, listens on each channel of its band and shows how loud it is there,
usually and at most. At 2.4 GHz the WiFi channels stand below the graph, with a word on the bind phrase's last character that
leaves the busiest one out. Use it on the ground: the link comes back when you stop it, or by itself after a minute.

**Loopback test**: the receiver sends back up what came down, the tool feeds a counted stream for 10 to 60 seconds at
the rate you choose and reports bytes each way, lost, out of place, and the round trip of the first byte. Nothing
reaches the flight controller meanwhile. See [[Advanced Use]].

## Flights

The ground radio writes down each flight by itself. The page lists them, the newest first, each with its worst moment, and
draws the one you pick: signal, link quality, the longest time without a frame, data and transmit power, one under the other.
Move the pointer over a graph to read all of them at that second. Times without a link are shaded. **Save as CSV** makes a
file for a spreadsheet. What the columns are and how much a radio keeps: [[Command Line]].

## Terminal

The ground radio's command line, as text: see [[Command Line]].

## Report a problem

Makes one text file of what a bug report needs: both radios' versions, settings and logs, the link's last minute and
what the tool did, without the bind phrase, the link key and serial numbers. You read it, save it and attach it; the
tool sends nothing. See [[Troubleshooting]].

## Firmware

Identify, back up, flash, update and go back. Step by step in [[Getting Started]] and [[Flashing and Going Back]].
Next to the bind phrase, an optional **link key** (64 hex digits, **New** makes one) goes into the image with it: see
[[Advanced Use]].

- **Over the link**: with the ground radio connected on the Device page, the aircraft radio is in the list too and can be
  updated through it. See [[Flashing and Going Back]].
- A radio wired to a flight controller is reached through the flight controller's USB: the tool opens the INAV or
  Betaflight serial passthrough on the UART you choose. It sends only what opens the passthrough and never saves
  anything on the flight controller.
- **Firmware from** says where the firmware list comes from: by default this repository's site, which carries the
  latest release's builds. **Change** takes another address (a local build, a fork's site); **Default** goes back.
  Older releases' files stay on the [Releases](https://github.com/TetherLRS/TetherLRS/releases) page.
