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

## Several receivers on one ground radio

A ground radio serves up to four aircraft radios at once: a GPS base's RTK corrections to a fleet, one ground
station talking to several aircraft. Every receiver answers in its own **slot** of the cycle: the ground radio's
frame goes to all of them, then each one replies in turn, 1 ms plus its slot after the frame. The cycle grows by one
slot (the reply's air time and 2 ms) for every receiver beyond the first: 50 ms instead of 20 with four receivers at
50 Hz, 131 ms instead of 53 at 19 Hz. Each receiver has its own ARQ: what it misses is sent again to it, and the
ground radio moves to new data once every connected receiver has acked the last.

1. On the ground radio set **Receivers** (under Advanced) to how many there are, and save.
2. Give every receiver its slot, 0 up to Receivers minus one: by binding it with the slot chosen (**Bind to slot** on
   the Device page, `bind = <slot>` on the command line), with **Reply slot** in its own settings session, or on the
   **Firmware** page when flashing it (the slot and the number of receivers go into the image with the bind phrase
   and the link key). Any bind gives the receiver the number of receivers; a plain bind keeps its slot, or gives it
   0 when its slot is past the count. Two receivers in one slot collide; one beyond the count stays silent.
3. The **Device** page lists them with their link quality and signal. The parameters shown and set are those of the
   **selected** receiver: **Select** changes which (`setrx = <slot>`), and the ground radio reads that one's setup.

The data from the ground goes to all of them; what each one sends comes out of the ground radio's serial port as it
arrives, so give each aircraft its own MAVLink system ID. The link statistics the ground station gets are those of
the selected receiver. A change of the link's settings (the Radio link and Advanced ones of the Common group) and
**Save** go to every connected receiver at once, so none is left behind; each receiver keeps its own receiver
settings. Binding one more receiver keeps the encryption material of the first bind, so with Privacy on the
receivers bound before keep working. With a link key, radios flashed with the same phrase and key pair up without
binding: flash the fleet with the number of receivers and each one's slot, done. Several receivers and bonded radios or Mode = auto do not combine:
the scheme falls back to dual redundant, the mode must be chosen.

**Rx Downlink** = off still works for a receiver that only listens, beside the ones that answer; a silent receiver
cannot be read or changed over the air.

## A second serial output

**Rx Ser Out2** gives a receiver a second TX pin carrying the same data as its serial port, for a second device
beside the flight controller (a GPS taking corrections, a logger):

- **tx on rx pin**: the serial port's own RX pin becomes a second TX. The receiver then reads nothing from that
  port: transparent mode only, data one way. ESP32, ESP32-C3 and ESP32-S3 receivers.
- **serial 1**: the board's second serial pad, where it has one: the pad that carried SBus or CRSF for ExpressLRS
  (the ExpressLRS hardware description names it `serial1_tx`), or the mLRS boards' OUT pad. Not on the FrSky R9M and
  R9MM, whose pad sits behind a fixed inverter.

**Rx Ser Baudrate2** is its rate.

## Two radios: bonded or redundant

Boards with two radios on one band (true diversity receivers such as the RadioMaster RP4TD and XR4, the Gemini Tx
modules) receive with both radios in 1.0. In 2.0, when **both** ends have two radios, the pair transmits with both
too, in one of two ways:

- **Dual bonded** (the default with **Radio Scheme** = auto): radio 1 is lane A and radio 2 lane B, on two hopping
  sequences half a cycle apart, each lane with its own data and its own ARQ: **twice the data** of one radio.
  The data goes in order: lane A's bytes first, lane B's next, and the receiving side puts them out in that order
  even when one lane needs a resend. Should one lane get poor (its antenna under 70 % of valid frames for 2 s), the
  ground radio puts one frame on both radios instead, like dual redundant, and goes back to two lanes once both
  antennas are above 95 % for 10 s. The Device page says which: **two lanes** or **one frame on both radios**.
- **Dual redundant**: every frame goes out on both channels at once, always; a frame lost on one channel is
  received on the other. The rates of one radio, the robustness of two.

**Radio Scheme**: **auto** runs bonded when both ends have two radios on one band and there is one receiver, single
otherwise; **dual bonded** and **dual redund** ask for one of the two; **single** keeps the second radio for
receiving only; **dual band** is the dual band pair of mLRS, chosen with the band. A dual band board has one radio
per band, so it does not take part. The two ends learn each other's radios when they bind: bind again after changing
a radio. Both radios transmit at the set power: count that where the rules cap the total. In the EU on 868 MHz one
radio sends whatever the scheme, and both receive: the modes there use up the on-time limits with one radio (FSK
1.8 % per channel of the 2.7 % PSA allows, LR 9.4 % of 10 %), so a second would only have frames held back.

## Automatic mode

**Mode** = auto lets the ground radio pick the air rate from the link. The modes both radios can run form a ladder,
fastest first, where each next step is slower and more robust: a mode that gives up rate without buying robustness
is left out (19 Hz 7x beside 19 Hz, 18 Hz beside 19 Hz, LR beside 8 Hz outside the EU). The link starts at 19 Hz, or
at the mode closest to it in robustness where there is no 19 Hz (18 Hz on 868 MHz in the EU). It steps up while the
weaker end hears the other 10 dB above what the faster step needs and both link qualities are at 97 % for 10 s, and
steps down when a link quality is under 85 % or the signal under 5 dB over the current mode's sensitivity for 3 s;
at least 20 s between changes. The power that **Dyn Power** is holding back is counted as margin, since it comes
back at once.

A change restarts the link in the new mode on both ends, about a second without data; nothing is written to the
radios' memory, and nothing else restarts: the command line, SiK and statistics sessions on the serial ports go on,
and settings changed but not yet saved are kept on both radios. The ground radio sends the change, the aircraft
radio answers naming it, and each restarts once the other has its message. Without a link both ends take turns, 5 s each (20 frames at the slow modes, 12 s at LR): at
the starting point, so a change that went wrong heals by itself, and, when the link went in a mode that reaches
further than the start, back in that mode, so a link lost at range comes back where it reached. The **Device** page shows the mode in use beside *auto*; the command line's `stats` ends with
`mode N`. With several receivers the mode must be chosen.

## A second band

On radios that run both 2.4 GHz and a band below 1 GHz (LR1121 and LR2021 boards), **RF Band 2** lets Mode = auto
move the link to a second band and back. The ladder then holds the steps of both bands, each with its link budget:
the power the region allows on that band, the mode's sensitivity, and the extra path loss of the higher band, about
9 dB for 2.4 GHz over 868 or 915 MHz. A step on the other band joins the ladder only where it is faster for its
robustness: FLRC at 2.4 GHz on an LR2021, or 2.4 GHz at 19 Hz between FSK and 18 Hz in the EU, where 868 MHz has few
modes. On an LR1121 in the free region, FSK at 868 MHz beats 2.4 GHz LoRa at every rate, so the link stays below
1 GHz there.

RF Band 2 is a band above RF Band: the link starts on RF Band, which reaches further, and both radios go back there
without a link, so a receiver that cannot run RF Band 2 still meets the Tx there. RF Band 2 needs Mode = auto, one receiver, the free or EU region and RF Ortho off, and both radios
able to run the band; a receiver that cannot keeps the link on RF Band. The Device page shows the band in use
beside the mode; `stats` ends with `band N`.

A dual band pair (RF Band = 915+2.4 or 868+2.4) is something else: every frame goes out on both bands at once, and
the receiver takes whichever arrives.

## A frequency plan of your own

**Region** = custom runs a plan you set, for places with their own rules, a competition that assigns a slice of a
band, or a quiet corner found with a spectrum scan: a centre frequency, a span, listen before talk or not, and a
power cap. The channels are the air mode's bandwidth across the span: 500 kHz in the 31 and 19 Hz modes, 250 kHz
in **17 Hz**, 125 kHz in **8 Hz** (the two narrow modes 2.0 adds for this, LoRa SF5 at BW250 and BW125, sub-GHz
only), 800 kHz at 2.4 GHz.

An example: an event gives you 910.0 to 910.5 MHz. On the 915 MHz band, set Mode = 17 Hz and the plan 910250 kHz
centre, 500 kHz span, listen before talk, 20 dBm: two channels of 250 kHz, each listened on before every frame. With
Mode = 8 Hz the same span holds four of 125 kHz.

The plan is set once on the ground radio (the Advanced section, or `customplan = 910250/500/1/20`), saved with the
parameters, and travels to the aircraft radio with the bind and with every change. It must lie inside the band the
pair runs. The listening threshold follows the mode's bandwidth as EN 300 220-2 gives it; the on-time limits of the
EU region do not apply: the local rules are yours to follow. So a custom plan is not the way into 869.4 to
869.65 MHz at 500 mW in Europe, where a radio may be on the air at most 10 % of the time: the 8 Hz mode is, at each end,
for 44 % of it. The LR mode of the [[EU Region]] keeps that limit.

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
