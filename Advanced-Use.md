# Advanced Use

What 2.0 adds beyond a plain pair of modems. All of it is set on the tool's **Parameters** page under **Advanced**,
or with the ground radio's [[Command Line]]. What sets itself and when to set it by hand: [[Parameters]].

## How the two directions share the link

Every cycle of the link is one frame from the ground and the receiver's answer. A frame is as long as the data in it,
and what one end does not use the other gets, cycle by cycle, with nothing to set. With data both ways each end gets half;
with data one way only, that end gets up to all of it. So a mission upload or a log download runs at up to twice the speed
that data both ways would have, and telemetry with an occasional command gets nearly all of the link. Frames longer than half
a cycle go only while the link is good: eight frames in a row have to arrive first, and one lost brings the short ones back.

What does not arrive is sent again. In transparent mode it goes on until it arrives or the link drops, so no byte is
missing and none changes place, at the price of a delay while the link is poor; with several receivers a packet is
given up after nine tries, not to hold up the others. Compressed data goes on until it arrives in every mode. Where the link
does not compress, MAVLink and MSP messages get old: after two to four tries, fewer when the link is poor, the newer
ones go first.

Each direction keeps its half, always, with **Long 7x**, with several receivers, with bonded or dual band radios, and
below 1 GHz with Region = EU, whose rules count each radio's time on the air.

## Compression

Telemetry says nearly the same thing again and again. Both radios learn what the messages look like, MAVLink's and MSP's
above all, and send only what is new in them. In logs of a real autopilot 31 to 36 % is left of what comes down and
6 to 10 % of what goes up, so about 3 times as much telemetry fits, at every speed. It loses nothing: the bytes that
come out are the ones that went in.

**Rx Mav Round**, on auto from the factory, goes further where that is not enough. While the link is full, the receiver
rounds the decimals of attitude, speeds, accelerations and vibration in MAVLink messages to 0.01 % of their value: 0.02
degrees at the worst, 4 mm/s at 30 m/s. The last digits of such numbers are noise that nothing can compress, so 23 to 27 % is left then and about 4 times
as much fits. Positions, altitudes, pressures, parameters, missions, commands and signed messages are never touched, and
with room to spare nothing is. Set it off when every digit has to arrive as the autopilot sent it, as for a recording you
want to analyse. The autopilot's own log has every digit in any case.

There is nothing else to set. It works in every **Rx Ser Link Mode**, also transp., with a receiver whose downlink is on, when
both radios have the memory for it: every ESP32, ESP8266 and ESP8285, and the STM32 boards with an STM32WL (E77,
Wio-E5, Matek mR900-22), L4, F3, G431, G473 or G491. The others, R9M and the Matek receivers with a CAN port (mR24-30c,
mR900-30c) among them, do not compress; with them `mavlinkX` makes MAVLink's messages shorter.

With several receivers the telemetry of each is compressed, about twice as much fits. What the ground sends is not: all of them
get the same packets, and one that misses a packet could not read the next ones. There `mavlinkX` still makes the messages
shorter. To read the compressed telemetry of several receivers the ground radio needs an ESP32, STM32WL, G473 or G491. With the
others (ESP8285, STM32G431 as in the Matek mR24-30 and mR900-30, R9M) several receivers'
telemetry goes as it is.

Data without any pattern stays as long as it is: a file that is a zip already, encrypted data, video.

## Several receivers on one ground radio

A ground radio serves up to four receivers at once: a GPS base's RTK corrections to a fleet, one ground
station talking to several vehicles. Every receiver answers in its own **slot** of the cycle: the ground radio's
frame goes to all of them, then each one replies in turn, 1 ms plus its slot after the frame. The cycle grows by one
slot (the reply's air time and 2 ms) for every receiver beyond the first: 50 ms instead of 20 with four receivers at
Fast, 131 ms instead of 53 at Long. What gets lost is sent again, both ways: what a receiver sends, by
that receiver until the ground radio has it; what the ground radio sends, until every connected receiver has it. So that one
far away does not hold up the others for ever, the ground radio moves on after nine tries (two to four in the MAVLink and MSP
modes), and that receiver misses the piece.

1. On the ground radio set **Receivers** (under Advanced) to how many there are, and save.
2. Give every receiver its slot, 0 up to Receivers minus one: by binding it with the slot chosen (**Bind a receiver here** on
   its card of the Device page, `bind = <slot>` on the command line), with **Reply slot** in its own settings session, or on the
   **Firmware** page when flashing it (the slot and the number of receivers go into the image with the bind phrase
   and the link key). Any bind gives the receiver the number of receivers; a plain bind keeps its slot, or gives it
   0 when its slot is past the count. Two receivers in one slot collide; one beyond the count stays silent.
3. The **Device** page lists them with their link quality and signal. The parameters shown and set are those of the
   one picked there (`setrx = <slot>` on the command line), whose setup the ground radio then reads. To set all of them alike,
   set one and press **Apply to all receivers** on the Parameters page.

The data from the ground goes to all of them; what each one sends comes out of the ground radio's serial port as it
arrives, so give each autopilot its own MAVLink system ID. Receivers with different radio chips go together: the ground
radio offers only the speeds, bands and regions every connected one has. A receiver bound later that does not have the speed in
use does not link: pick one it has first (Fast, Medium and Long are on every 2.4 GHz chip), then bind it. The link statistics the ground station gets are those of
the selected receiver. A change of the link's settings (the Radio link and Advanced ones of the Common group) and
**Save** go to every connected receiver at once, so none is left behind; each receiver keeps its own receiver
settings. Binding one more receiver gives it the key of the first bind, so with Privacy on the
receivers bound before keep working. With a link key, radios flashed with the same phrase and key pair up without
binding: flash the fleet with the number of receivers and each one's slot, done. Several receivers and bonded radios or Mode = auto do not combine:
the scheme falls back to dual redundant, and setting more than one receiver moves Mode from Auto to Long.

### Relay: one receiver passes on another one's data

**Relay** = auto (under Advanced, off from the factory) is for receivers of which one may lose the ground radio, behind a
building or too far away, while it still hears another receiver. That one then passes its data on, both ways, without
anything to choose: the ground radio picks who does it by the signal, and changes when another way is better.

- It needs two receivers at least, which hear each other. One stop in between, not more.
- Not in the EU region on 868 MHz: the time on air allowed there leaves none for it, and the link works as with Relay off.
- While everybody hears the ground radio the link works as without it, but for 3 bytes in each frame.
- A receiver that is reached this way gets about half of the data, a cycle later, and so do the others a little less. The
  slower the speed the more this is felt: at Long with four receivers a cycle takes 131 ms.
- Who passes a frame on does not open it: with Privacy on it cannot read or change it.
- All radios of the group need the same setting. **Save** gives it to every receiver that is connected, a bind to one that
  is not. It is the same with **Receivers**: a radio with another number, or another Relay, does not link at all until it is
  bound again.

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

**Radio Scheme**: **auto** runs bonded when both ends have two radios on one band and there is one receiver, redundant
with several, of which one with a single radio gets the frames of the first channel, and single otherwise; **dual bonded** and **dual redund** ask for one of the two; **single** keeps the second radio for
receiving only; **dual band** is what a band of two runs, see [Two bands at once](#two-bands-at-once): there the scheme is not
yours to choose. The two ends learn each other's radios when they bind: bind again after changing
a radio. Both radios transmit at the set power: count that where the rules cap the total. In the EU on 868 MHz one
radio sends whatever the scheme, and both receive: the speeds there use up the on-time limits with one radio (Fast
1.8 % per channel of the 2.7 % PSA allows, XLong 9.4 % of 10 %), so a second would only have frames held back.

## Automatic speed

**Mode** = Auto, the default, lets the ground radio pick the speed from the link. The speeds both radios can run form a ladder,
fastest first, where each next step is slower and more robust: one that gives up rate without buying robustness is
left out (Long 7x beside Long). The link starts at Long.

- **Up**, one or more steps at once, when the weaker end has heard the other 10 dB above what the faster speed needs for a
  second. The power that **Dyn Power** is holding back is counted as margin, since it comes back at once.
- **Down** as soon as the signal gets within 5 dB of what the speed needs, or is about to: a signal that falls quickly is
  answered early, with as many steps as it takes.
- **A try** when many frames are lost though the signal is fine, which means that somebody else is transmitting: another
  speed, or the other band. Half a second later the ground radio compares what it brings with what the one before did,
  and goes back if that was more. A faster speed often does better there, as its shorter frames fit between those of the others.

After a try that brought nothing the next one waits longer, from 2 s to a minute, or until the others have stopped: then it
comes at once.

A change takes a few cycles. The ground radio tells the receiver from which cycle on, both change there, and the link stays
connected with everything that was under way. In our simulation the data pauses for 0.15 s at most while a signal fades,
0.3 s when 40 dB go missing at once, and no byte is lost. Nothing is written to the radios' memory, nothing restarts, and
settings changed but not yet saved are kept on both radios.

An end that hears nothing at the new speed goes back to the one before within a few cycles. With no link both ends take turns,
3 s each (11 s at the EU's XLong): at the starting point, at the speed that reaches furthest, and at the fastest one the
link had, as where others transmit that may be the only one that gets through. The **Device** page shows the speed in use
beside *Auto*; the command line's `stats` ends with `mode N`. With several receivers the speed must be chosen.

## Beside other links

ExpressLRS, WiFi, video at 2.4 GHz or another TetherLRS on the same band all take some of the air. What the link does about it by
itself:

- it hops over the whole band, and what is lost goes again until it arrives;
- channels on which much is lost are given up for others within some seconds, and taken back later;
- with **Mode** = Auto it tries the speeds and keeps the one that brings most;
- a payload that is hit three times goes on in halves, in shorter frames, and full length returns when they arrive.

What no radio can do is hear a weak signal with a strong transmitter beside its antenna. The case that matters is an
ExpressLRS module on the handset next to the ground radio, and its receiver next to ours. In our simulation, with
100 mW, 1 m between the antennas and Mode = Auto, all the data arrived up to 100 dB of path loss, which is about 1 km in free
space at 2.4 GHz, and nothing did at 110 dB. Up to 90 dB the ExpressLRS link lost 6 % of its frames at most, and 15 % at 100 dB.
From that:

- **Another band is the best answer**: 868 or 915 MHz beside an ExpressLRS at 2.4 GHz, or the other way round.
- **Distance between the antennas**: twice as much gives 6 dB, which is twice the range. The same holds on the other
  end; one antenna upright and the other one flat helps as well.
- **Less power on the stronger link**: on the ExpressLRS, dynamic power.
- WiFi and other links further away do little: with three WiFi networks and three other links around, all data still arrived.

These numbers are simulated from the chips' data sheets and not measured in the air yet.

## A second band

On radios that run both 2.4 GHz and a band below 1 GHz (LR1121 and LR2021 boards), **RF Band 2** lets Mode = Auto
move the link to a second band and back. The ladder then holds the steps of both bands, each with its link budget:
the power the region allows on that band, the speed's sensitivity, and the extra path loss of the higher band, about
9 dB for 2.4 GHz over 868 or 915 MHz. A step on the other band joins the ladder only where it is faster for its
robustness: Turbo+ and Turbo at 2.4 GHz on an LR2021, or Long at 2.4 GHz between Fast and Long at 868 MHz in the EU, where that
band has few speeds. On an LR1121 in the free region, Fast+ and Fast at 868 MHz beat 2.4 GHz at every speed, so the link stays below
1 GHz there.

The other band is also what the link tries first when much is lost on the one it is on and the signal is strong: in the
simulation a disturbed 915 MHz was left for 2.4 GHz after a second.

RF Band 2 is a band above RF Band: the link starts on RF Band, which reaches further, and both radios go back there
without a link, so a receiver that cannot run RF Band 2 still meets the Tx there. RF Band 2 needs Mode = Auto, one receiver, the free or EU region and RF Ortho off, and both radios
able to run the band; a receiver that cannot keeps the link on RF Band. The Device page shows the band in use
beside the speed; `stats` ends with `band N`.

## Two bands at once

**RF Band** = 915+2.4 or 868+2.4 runs both bands together, one radio on each: every frame goes out on both, and the one that arrives
counts. A band that is disturbed all over, or an antenna that is gone, then costs nothing: in the simulation all the data
arrived with either band jammed from end to end, and a receiver that restarted meanwhile connected as ever. It carries what one
radio does, half of dual bonded.

Both radios need two chips for it: boards with two LR1121 or two LR2021 (RadioMaster Nomad and XR4, the Gemini modules, the
true diversity receivers with these chips), or with one chip for each band. The speeds are Fast+ (not with a chip for each band), Fast,
Medium, Long and Auto. The app offers it when both radios can. A receiver that has only one of the two bands can bind to a
ground radio set to both: the two then go to that band. It is not offered in the EU region, nor with a custom plan.

Which one to take: **two bands at once** where the link must hold whatever happens to a band, **dual bonded** for data, **RF Band 2** for
a link on one band that can move to another.

This was tried in the simulation of two LR1121 at each end, not on such boards yet.

## A frequency plan of your own

**Region** = custom runs a plan you set, for places with their own rules, a competition that assigns a slice of a
band, or a quiet corner found with a spectrum scan: a centre frequency, a span, listen before talk or not, and a
power cap. The channels are as wide as the speed's signal, across the span: 500 kHz with Medium and Long, 250 kHz
with **Long+**, 125 kHz with **XLong** (the two narrow speeds 2.0 adds for this, below 1 GHz only), 800 kHz at
2.4 GHz. Only the speeds that fit into the span are offered, and Auto stays among them; a radio with no speed that narrow
runs its narrowest, and `customplan` says so.

An example: an event gives you 910.0 to 910.5 MHz. On the 915 MHz band, set Mode = Long+ and the plan 910250 kHz
centre, 500 kHz span, listen before talk, 20 dBm: two channels of 250 kHz, each listened on before every frame. With
Mode = XLong the same span holds four of 125 kHz.

The plan is set once on the ground radio (the Advanced section, or `customplan = 910250/500/1/20`), saved with the
parameters, and travels to the receiver with the bind and with every change. All of it, from edge to edge, must lie inside the band
the pair runs. The listening threshold follows the channel's width as EN 300 220-2 gives it; the on-time limits of the
EU region do not apply: the local rules are yours to follow. So a custom plan is not the way into 869.4 to
869.65 MHz at 500 mW in Europe, where a radio may be on the air at most 10 % of the time: this XLong is, at each end,
for 44 % of it. The XLong of the [[EU Region]] is another one, which keeps that limit.

## Encryption

**Privacy** is off from the factory. With any other level:

- nobody can send the receiver something in the ground radio's place, change what it says, or record frames and send
  them again;
- the channels and their order are drawn with the key, new ones for every round: nobody else can foresee where the next
  frame goes, so that disturbing the link takes disturbing the whole band;
- each frame has some bytes less for the data: 8 with *signed*, 4 with *light*, 8 with *strong*, 16 with *max*. In
  Turbo or Fast you will hardly notice, in XLong *light* is the better choice.

*Signed* leaves the data readable, for bands where encryption is not allowed, as the radio amateurs'. The others hide it.
Where someone may have reason to attack the link, take *strong* and leave the downlink on: a silent receiver cannot ask
who is there, and one just switched on may take the last session, recorded, for a new one until it hears the ground
radio. A disturbance over the whole band no radio withstands: what the receiver's end does then is up to the autopilot's
failsafe.

**What the key is made of.** The bind phrase, and the key the radios agree on when they **bind**. Who records the bind
cannot work it out; only someone who transmits during it, and stronger than your radios, could get in between. The phrase
alone is not enough, six characters can be guessed with a computer: with Privacy on, bind once or use a link key. While a
receiver is connected that does not have the ground radio's key, Privacy cannot be turned on, because the link would be
lost; the tool and the command line say so.

## The link key

A **link key** adds 32 bytes that never go over the air: both radios must hold the same one, or they do not connect. With Privacy off, or on a ground radio that cannot encrypt (ESP8266 and ESP8285, STM32
other than the G4), the key does nothing, and the tool and the command line say so.

- The tool makes one (**New** under Advanced, or on the **Firmware** page next to the bind phrase) and sets it on
  the connected radio; **Save** keeps it. The other radio takes the same key when it is flashed with it, or in its
  own settings session on its serial port.
- The ground radio's command line: `linkkey` shows whether one is set, `linkkey = <64 hex digits>` sets it,
  `linkkey = none` clears it; then `pstore`.
- A key is never shown again: keep it where you keep the bind phrase.

## The loopback test

**Rx Test** = loopback makes the receiver send everything it receives back up the link instead of out of its
serial port. The tool's **Test** page uses it: **Loopback test** sets it, feeds a counted stream through the ground
radio's data port for 10 to 60 seconds, as fast as it goes or at the rate you choose, and reports what came back, what was lost, what came
out of place, and the round trip of the first byte; then it sets the receiver back. With a flight controller wired
to the receiver, nothing reaches it meanwhile. The test data has no pattern the link could make shorter, so it shows the
link's own speed: telemetry gets about 3 times as much through. With several receivers only the one picked is tested: the others put the
test data out of their serial ports, and what they send counts as out of place, so run it with that one alone.

**as fast as it goes** finds out what the link carries: the tool keeps a little data on its way, more as long as more comes
back for it, and counts from there. Nothing is lost by it. The data crosses the link twice at once, down and up, so a stream
one way only gets up to twice as much. When the serial port is what stops it, the tool says so: Turbo and
the faster speeds fill one at 115200 baud.

Some FTDI USB serial adapters now and then get stuck for a moment, give the computer the same data again and lose what came
meanwhile. The tool recognises it and says so: it is not the link. Unplug the adapter, plug it in and run the test
again; if it comes back, use another adapter, as telemetry loses a few messages to it too.

Use it to measure a link or a plan before you rely on it. Feeding more than the uplink carries shows as lost
bytes: the receiver's buffer holds 512 bytes.

## USB as the data port

ESP32-C3 and ESP32-S3 boards whose layouts leave the chip's USB pins unused (GPIO 18 and 19 on the C3, 19 and 20
on the S3: the generic C3 builds, the BAYCK and DAKEFPV C3 receivers, the FlySky PR02, and the ExpressLRS C3 and S3
layouts the generator finds free) offer **Tx Ser Port** or **Rx Ser Port** = usb: the data on the chip's own USB,
which appears as a USB serial device. A C3 receiver as ground radio then needs no USB serial adapter; its command
line stays on the serial pins, and so does the bootloader for flashing. Whether the pins reach a connector is the
board's business: it is untested on most of them, so a [hardware
report](https://github.com/TetherLRS/TetherLRS/issues/new?template=hardware-report.yml) helps.
