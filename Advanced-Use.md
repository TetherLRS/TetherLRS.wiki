# Advanced Use

What 2.0 adds beyond a plain pair of modems. All of it is set on the tool's **Parameters** page under **Advanced**,
or with the ground radio's [[Command Line]]; the defaults keep the behaviour of 1.0.

## Link split

Every cycle of the link is one frame down (ground to aircraft) and one frame up. In 1.0 both carried the same
amount of data. **Link Split** moves bytes from one direction to the other, with the same air time and the same
rates:

| Link Split | Down, bytes per frame | Up, bytes per frame | At 50 Hz |
|---|---|---|---|
| balanced (default) | 82 | 82 | 4100 B/s each way |
| downlink | 64 | 100 | 3200 down, 5000 up: telemetry, video stats |
| uplink | 100 | 64 | 5000 down, 3200 up: RTK corrections, commands |

"Up" is what the aircraft sends. The setting is common to the pair; the ground radio sends it to the aircraft radio
and both restart. The tool's **Device** page shows which split the pair runs.

## Two receivers on one ground radio

A ground radio reaches every receiver bound to it, on the same frequencies at the same time. Two aircraft radios can
therefore listen to one ground radio, for example a GPS base's RTK corrections to two aircraft, or a second data
link in one aircraft:

1. Bind each receiver to the ground radio as usual, one at a time.
2. On the receiver that must not answer, set **Rx Downlink** = off (under Advanced, while it is the only one
   connected). It then receives everything and transmits nothing; the other receiver answers as before, so the
   ground radio keeps its link statistics and can still set that one.
3. A silent receiver cannot be read or changed over the air any more: change it on its own serial port, with the
   tool's receiver session, or set Rx Downlink back to as Tx there.

The silent receiver outputs the downlink data on its serial port like any other. With the **uplink** split, more of
the air time goes to the data that reaches both of them.

## A second serial output

**Rx Ser Out2** gives a receiver a second TX pin carrying the same data as its serial port, for a second device
beside the flight controller (a GPS taking corrections, a logger):

- **tx on rx pin**: the serial port's own RX pin becomes a second TX. The receiver then reads nothing from that
  port: transparent mode only, data one way. ESP32, ESP32-C3 and ESP32-S3 receivers.
- **serial 1**: the board's second serial pad, where it has one: the pad that carried SBus or CRSF for ExpressLRS
  (the ExpressLRS hardware description names it `serial1_tx`), or the mLRS boards' OUT pad. Not on the FrSky R9M and
  R9MM, whose pad sits behind a fixed inverter.

**Rx Ser Baudrate2** is its rate.

## Dual redundant

Boards with two radios on one band (true diversity receivers such as the RadioMaster RP4TD and XR4, the Gemini Tx
modules) receive with both radios in 1.0. In 2.0, when **both** ends have two radios, the pair can also transmit
with both: every frame goes out on two channels at once, on two hopping sequences half a cycle apart, and a frame
lost on one channel is still received on the other. The rates do not change; the robustness does.

**Radio Scheme**: **auto** (the default) runs dual redundant when both ends can, single otherwise; **single** keeps
the second radio for receiving only; **dual band** is the dual band pair of mLRS, chosen with the band. A dual band
board has one radio per band, so it does not take part in dual redundant. The two ends learn each other's radios
when they bind: bind again after changing a radio. Both radios transmit at the set power: count that where the
rules cap the total.

The Device page shows the scheme the pair runs. Dual bonded (two links for twice the data) is not in 2.0.

## A frequency plan of your own

**Region** = custom runs a plan you set, for places with their own rules, a competition that assigns a slice of a
band, or a quiet corner found with a spectrum scan: a centre frequency, a span, listen before talk or not, and a
power cap. The channels are the air mode's bandwidth across the span: 500 kHz in the 31 and 19 Hz modes, 250 kHz
in **17 Hz**, 125 kHz in **8 Hz** (the two narrow modes 2.0 adds for this, LoRa SF5 at BW250 and BW125, sub-GHz
only), 800 kHz at 2.4 GHz.

An example: in the UK, 869.4 to 869.65 MHz may be used at 500 mW e.r.p. with listen before talk. On the 868 MHz
band, set Mode = 8 Hz and the plan 869525 kHz centre, 250 kHz span, listen before talk, 27 dBm: two channels of
125 kHz, each listened on before every frame. With Mode = 17 Hz the same span holds one 250 kHz channel.

The plan is set once on the ground radio (the Advanced section, or `customplan = 869525/250/1/27`), saved with the
parameters, and travels to the aircraft radio with the bind and with every change. It must lie inside the band the
pair runs. The listening threshold follows the mode's bandwidth as EN 300 220-2 gives it; the on-time limits of the
EU region do not apply: the local rules are yours to follow.

## The link key

With **Privacy** on, the key the radios encrypt with is made from the bind phrase and what the radios exchange when
they bind, in plain text. A **link key** adds 32 bytes that never go over the air: both radios must hold the same
one, or they do not connect.

- The tool makes one (**New** under Advanced, or on the **Firmware** page next to the bind phrase) and sets it on
  the connected radio; **Save** keeps it. The other radio takes the same key when it is flashed with it, or in its
  own settings session on its serial port.
- The ground radio's command line: `linkkey` shows whether one is set, `linkkey = <64 hex digits>` sets it,
  `linkkey = none` clears it; then `pstore`.
- A key is never shown again: keep it where you keep the bind phrase.

## The loopback test

**Rx Test** = loopback makes the receiver send everything it receives back up the link instead of out of its
serial port. The tool's **Link** page uses it: **Loopback test** sets it, feeds a counted stream through the ground
radio's data port for 10 to 60 seconds at the rate you choose, and reports what came back, what was lost, what came
out of place, and the round trip of the first byte; then it sets the receiver back. With a flight controller wired
to the receiver, nothing reaches it meanwhile.

Use it to measure a link, a split or a plan before a flight. Feeding more than the uplink carries shows as lost
bytes: the receiver's buffer holds 512 bytes.

## USB as the data port

ESP32-C3 and ESP32-S3 boards whose layouts leave the chip's USB pins unused (GPIO 18 and 19 on the C3, 19 and 20
on the S3: the generic C3 builds, the BAYCK and DAKEFPV C3 receivers, the FlySky PR02, and the ExpressLRS C3 and S3
layouts the generator finds free) offer **Tx Ser Port** or **Rx Ser Port** = usb: the data on the chip's own USB,
which appears as a USB serial device. A C3 receiver as ground radio then needs no USB serial adapter; its command
line stays on the serial pins, and so does the bootloader for flashing. Whether the pins reach a connector is the
board's business: it is untested on most of them, so a [hardware
report](https://github.com/TetherLRS/TetherLRS/issues/new?template=hardware-report.yml) helps.
