# The TetherLRS Tool

One app, two forms:

- **Desktop app** for Windows, macOS and Linux, from [Releases](https://github.com/TetherLRS/TetherLRS/releases).
- **Web app** in Chrome or Edge (they have Web Serial): [tetherlrs.github.io/TetherLRS](https://tetherlrs.github.io/TetherLRS/).

Both do the same. The tool talks to the ground radio through its command line, which it opens with SiK's `+++`; it
finds TetherLRS radios on USB serial adapters by itself.

The desktop app says at start when a newer version is out, with the link to download it; it installs nothing by itself. Use an app at
least as new as the radios: with a radio of a later major version (3.0 with a 2.0 app) it shows the settings but does not change them.

## Device

The list of ports, with what the tool knows of each: a TetherLRS ground radio, a receiver, a flight controller.
Pick the ground radio and **Connect**: the cards show the ground radio, the receiver when the link is up, and the
link (mode, band, region, and the radio scheme the pair runs). **Demo Tx** answers like a TetherLRS
ground radio, with no hardware, to try the tool.

## Parameters

The settings of both radios, in four groups: **Radio link** (changing these restarts both radios), **Ground radio
(Tx)**, **Receiver (Rx)** (read from the receiver while it is connected) and **Advanced** (folded until you open it: radio
scheme, the number of receivers and a receiver's slot, the receiver's downlink, second serial output and test, the
link key and the custom plan: see [[Advanced Use]]). Only what the hardware allows is offered; a **?** beside a
setting explains it. Every setting is described in [[Parameters]].

With several receivers the **Device** page has a card for each: how its link is, and whether it is connected. Click a card
and the parameters, the graphs and the tests are of that one; the Parameters, Link, Test and Firmware pages have the same choice at
the top. Boards of one kind tell the same name, so each receiver goes by its slot's number, and the pencil gives it a name of
your own, which stays on this computer. **Bind a receiver here** binds one to that slot. The **Link** card says which speed an
automatic link is running and whether bonded radios run two lanes.

On the Parameters page **Apply to all receivers** gives every connected receiver the settings of the one shown, except what
is its own (antennas, MAVLink system ID, reply slot), and says what each of them took. **Save** then keeps them, on all.

A receiver alone, with no ground radio near, can also be set directly on its own serial port.

## Link

Link quality, valid frames, signal, SNR, transmit power and data, both ways, live and as a graph. With the EU region on,
it also counts the frames the ground radio held back for a busy channel or for the on-time limits: see [[EU Region]].

## Test

**Channel scan**: the ground radio stops the link and listens on each channel of its band. On top it says how many channels are
free, which one is the busiest and where the widest free part is. The graph shows how loud each one is, usually and at most: grey
is free (only noise), amber has something now and then, red is busy at least half of the time; the marks below are the channels
the link uses. The table has each channel's numbers, and how many of the link's frames arrive on it. At 2.4 GHz the WiFi
channels stand below the graph, with a word on the bind phrase's last character that leaves the busiest one out. Not while you need the link: it comes back when you stop it, or by itself after a minute.

**Loopback test**: the receiver sends back up what came down, the tool feeds a counted stream for 10 to 60 seconds, as
fast as the link takes it or at the rate you choose, and says how much of it came back, how fast, what is lost or out of place, and how long the round trip takes. Nothing
reaches the flight controller meanwhile. Telemetry, which the link compresses, gets about 3 times as much through. See [[Advanced Use]].

## History

The ground radio writes down by itself how the link is whenever it is up, in sessions: one begins when a receiver connects and
ends a minute after the link is lost. The page lists them, the newest first, each with its worst moment, and draws the one you
pick: signal, link quality, the longest time without a frame, data and transmit power, one under the other.
Move the pointer over a graph to read all of them at that second. Times without a link are shaded. **Save as CSV** makes a
file for a spreadsheet. What the columns are and how much a radio keeps: [[Command Line]].

## Terminal

The ground radio's command line, as text: see [[Command Line]].

**Save log for a GitHub issue** makes one text file of what a bug report needs: both radios' versions, settings and logs, the
link's last minute and what the tool did, without the bind phrase, the link key and serial numbers. You read it and attach
it; the tool sends nothing. See [[Troubleshooting]].

## Firmware

Identify, back up, flash, update and go back. Step by step in [[Getting Started]] and [[Flashing and Going Back]].
Next to the bind phrase, an optional **link key** (64 hex digits, **New** makes one) goes into the image with it: see
[[Advanced Use]].

- **Ground radio and receiver**: with both connected, the first of the list updates the pair in one go, or the ground radio and
  all its receivers. **Over the link** updates a receiver alone. See [[Flashing and Going Back]].
- A radio wired to a flight controller is reached through the flight controller's USB: the tool opens the INAV or
  Betaflight serial passthrough on the UART you choose. It sends only what opens the passthrough and never saves
  anything on the flight controller.
- **Firmware from** says where the firmware list comes from: by default this repository's site, which carries the
  latest release's builds. **Change** takes another address (a local build, a fork's site); **Default** goes back.
  Older releases' files stay on the [Releases](https://github.com/TetherLRS/TetherLRS/releases) page.
