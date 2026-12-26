# Parameters

Set them on the tool's **Parameters** page, with the ground radio's [[Command Line]] (`p name = value`), with the
screen of a Tx module, or partly with SiK AT commands. Only the values the hardware allows are offered.

The **Common** ones belong to the link and must match on both radios: the ground radio sends them to the receiver
, and changing them restarts both. The **Rx** ones are kept in the receiver and set through the ground
radio while the link is up.

TetherLRS carries no RC channels: mLRS's RC settings (channel order, failsafe, RC outputs, RSSI and LQ channels) are
not there. The tool shows the 2.0 settings for several receivers, the radio scheme, custom plans, the link key and
tests under **Advanced**: what they do is in [[Advanced Use]].

## What sets itself, and when to set it by hand

Out of the box you choose the bind phrase, the band on boards that have more than one, and the flight controller's baud
rate if it is not 115200. What the radios can work out from the link or from each other is on **auto**, or needs no setting at all. Every
choice is still there: set it when your case is one of these.

| Setting | What auto does | Set it by hand when |
|---|---|---|
| **Mode** (Speed) | Starts at Long, goes faster while the signal has margin to spare and slower before it runs out. Each change is a few tenths of a second without data at most. | The data must never pause for a second (corrections for an RTK receiver, a protocol that gives up quickly): choose the speed your range allows. You want the longest reach from the first moment: Long, or XLong below 1 GHz. You compare antennas or ranges: a fixed speed makes the numbers comparable. With several receivers it has to be chosen. |
| **Radio Scheme** | With two radios on one band at both ends and one receiver: two lanes, twice the data, and one frame on both radios while a channel is poor. Otherwise one radio sends and all receive. | A lost frame costs more than the lower rate, always: **dual redund**. Only one antenna may transmit, for the power it takes or because the other sits beside a sensor: **single**. |
| **Rx Snd RadioStat** | In the MAVLink modes, tells the autopilot how full the link is, so it slows its telemetry. PX4 wants it in its own way: the receiver knows it from the autopilot's heartbeat, every other autopilot gets ArduPilot's. | The autopilot's heartbeat does not come through this port, or it is taken for another one: **ardu_1** or **meth_b** (PX4). The telemetry rates must stay as set in the autopilot: **off**, and what does not fit is lost. |
| **Rx Mav Coalesce** | In the MAVLink modes, does nothing while the link keeps up. When it falls behind, an attitude or position still waiting gives way to the newer one, so what the ground station shows is fresh. Parameters, missions and messages are never dropped. | Every message has to arrive, however late, as when the ground station's log is what you are after: **off**. The ground station counts the ones that gave way as lost. |
| **Rx Mav Round** | Does nothing while the link keeps up. When it is full, the last digits of attitude, speeds and vibration in MAVLink messages, which are noise, are rounded away, and about a third more telemetry gets through. | Every digit has to arrive as it was sent, as for a recording you want to analyse: **off**. |
| **Tx Ser Baudrate** | Finds the speed of the program on the ground radio's port, 57600, 115200 or 230400, from what it sends. It starts at 115200 and changes only when bytes arrive broken, so it costs nothing while the speed is right. | The program sends nothing before it hears the autopilot, and is not at 115200. Or something else on that wire sends at other speeds now and then, and must be ignored. |
| **Dyn Power** | On: each radio lowers its power while the other hears it well, and goes back up at once. | The power must not change, as in a range test: **off**. |

How the two directions share the link has no setting: see [[Advanced Use]].

What no radio can know stays yours to set: where you are (**Region**, off from the factory), who else flies nearby
(**RF Ortho**), whether the data is private (**Privacy**), what the wires carry (**Rx Ser Link Mode** and the baud
rates) and how much power your supply gives.

## Common (the link)

| Name | Values | Default | What it does |
|---|---|---|---|
| Bind Phrase | 6 characters: a to z, 0 to 9, `# . _ -` | set when flashing | Radios with the same phrase connect. It also sets the hopping sequence. |
| Mode | Turbo+, Turbo, Fast+, Fast, Medium, Long, Long 7x, Long+, XLong, Auto | Auto | The speed: faster carries more data, slower reaches further. **Auto** lets the ground radio pick it from the link, starting at Long: see [[Advanced Use]]. Only the speeds both radios can do are offered: see [Speeds](#speeds). SX127x radios have one speed, Long 7x; binding such a receiver sets a ground radio with more speeds to it. |
| RF Band | 2.4, 915 US, 868, 433, 430 ham, 866 IN, 915+2.4, 868+2.4 | the board's | The frequency band. 915 US is the American 902 to 928 MHz, 866 IN the Indian band, 430 ham the American amateur one (430 to 450 MHz, licence needed). The combined ones run both bands at once, on boards whose two radios can: see [[Advanced Use]]. |
| RF Ortho | off, 1/3, 2/3, 3/3 | off | Splits the band in three so up to three links nearby do not collide. |
| Privacy | off, signed, light, strong, max | off | **signed**: anyone can read the data, but nobody can forge, change or repeat it; for bands where encryption is not allowed. **light**, **strong** and **max** encrypt it too. Each frame proves who sent it with 8, 4, 8 and 16 bytes, which the data has less. With any level the channels are drawn with the key. Bind the radios once or give them a link key: see [[Encryption|Advanced Use]]. |
| Region | free, EU, custom | free | **free** applies no limits; **EU** applies the European rules: see [[EU Region]]; **custom** runs the plan set under Advanced: see [[Advanced Use]]. |
| Dyn Power | off, on | on | Each radio lowers its power while the other hears it well; the power setting is the ceiling. See [[Dynamic Power and Downlink]]. |
| Radio Scheme | auto, single, dual redund, dual bonded, dual band | auto | With two radios on both ends: **dual bonded** runs two lanes for twice the data, one frame on both radios while a channel is poor; **dual redund** always sends every frame on two channels; **auto** is bonded when the pair can, with one receiver, and redundant with several; **single** keeps the second radio for receiving. **dual band** goes with a combined RF Band. See [[Advanced Use]]. |
| Rx Count | 1, 2, 3, 4 | 1 | How many receivers this ground radio serves, each in its own reply slot of the cycle. More than one takes Mode off Auto. See [[Advanced Use]]. |
| Relay | off, auto | off | With two or more receivers that hear each other: one that loses the ground radio is reached through another one. Not in the EU region on 868 MHz. New, tried on few radios. See [[Advanced Use]]. |
| RF Band 2 | off, 2.4, 915 US, 868, 433, 430 ham, 866 IN | off | With Mode = Auto on LR1121 and LR2021 radios: a second band, above RF Band, the link may move to when it is faster for its robustness there. See [[Advanced Use]]. |

### Speeds

In doubt leave **Mode** on Auto: it starts at Long and goes faster as long as the signal allows. Choose a speed by hand when
your data cannot bear the short pause of a change, or with several receivers, which need a fixed one:

- Take the slowest speed that carries all your data. The slower, the further it reaches: in free sight, 6 dB less signal
  needed is about twice the distance.
- Telemetry comes late though the link is good: go one speed faster, or lower the autopilot's stream rates.
- The link drops far away: go one speed slower.
- What a speed carries with your radios, the loopback test on the tool's **Test** page measures: see [[Advanced Use]].
  Telemetry gets about 3 times as much through, as the link compresses it.

| Name | When to choose it | Signal needed | On the air | 1.0 called it |
|---|---|---|---|---|
| Turbo+ | The most data, close by: log downloads, large files | -100 dBm | FLRC, 2.4 GHz only, SX1280 and LR2021 | new |
| Turbo | A lot of data at 2.4 GHz, a little further than Turbo+ | -104 dBm | FLRC, 2.4 GHz only, SX1280 and LR2021 | FLRC |
| Fast+ | A lot of data below 1 GHz | -105 dBm, -97 at 2.4 GHz | FSK, LR1121 and LR2021, below 1 GHz also SX126x | new |
| Fast | An autopilot's full telemetry with a good signal | -105 dBm | LoRa at 2.4 GHz, FSK below 1 GHz | 50 Hz, FSK |
| Medium | Full telemetry, where Fast does not reach | -108 dBm | LoRa | 31 Hz |
| Long | Distance, with telemetry at the usual rates | -112 dBm | LoRa | 19 Hz |
| Long 7x | As Long, when one of the radios has an SX127x | -112 dBm | LoRa as the SX127x chips do it: both radios must offer it | 19 Hz 7x |
| Long+ | A little further than Long, on a narrow slice of a band | -114 dBm | LoRa, 250 kHz wide, below 1 GHz: for a custom plan | new |
| XLong | The longest reach: position, battery, commands, at low stream rates | -117 dBm | LoRa, 125 kHz wide, below 1 GHz | new |

A serial port at 115200 baud is slower than Turbo+, and than two bonded radios at Turbo or Fast+: there set the ports of
both radios (**Tx Ser Baudrate**, **Rx Ser Baudrate**) to 230400. Telemetry is compressed on the air to about a third: there 460800 and
921600 let more of it through still. The adapter and the program must know such a speed too.

Below 1 GHz with Region = EU, **XLong** may use up to 500 mW, but carries only about a tenth of what Long does, as the rules
there limit its time on the air: see [[EU Region]].

## Ground radio (Tx)

| Name | Values | Default | What it does |
|---|---|---|---|
| Tx Power | the board's levels | the board's | The ceiling of the ground radio's power. |
| Tx Diversity | enabled, antenna1, antenna2, r:en t:ant1, r:en t:ant2 | enabled | Which antennas a two-antenna board uses to receive and transmit. |
| Tx Ser Port | serial, wbridge, serial2, com, usb | serial | Which port carries the data, where the board has more than one. **usb** is the chip's own USB on ESP32-C3 and S3 boards whose USB pins are free; the command line then stays on the serial pins. |
| Tx Ser Baudrate | 57600, 115200, 230400, 460800, 921600, auto | auto | The rate of that port, to the ground station. **auto** finds the program's own up to 230400, on **serial**; on the other ports it is 115200. |
| Tx Ser Port2 | none, serial, wbridge, serial2 | none | A second port for a second ground station program. |
| Tx Ser Baudrate2 | 57600, 115200, 230400, 460800, 921600 | 115200 | Its rate; with a wireless module 230400 at most. |
| Tx Snd RadioStat | off, 1 Hz | 1 Hz | Sends RADIO_STATUS (link quality, RSSI) to the ground station. |
| Tx Mav Component | off, enabled | enabled | The ground radio shows up as a MAVLink component with its own parameters. |
| Tx Buzzer | off, LP, rxLQ | off | On boards with a buzzer: beeps on lost packets or with the receiver's LQ. |
| Tx Downlink | on, off | on | **off** tells the receiver to stay silent: data goes one way only, from the ground. See [[Dynamic Power and Downlink]]. |
| Tx Wifi ... | | | Only on boards with a WiFi module. They are told to it at power up, beside the link. |

## Receiver (Rx)

| Name | Values | Default | What it does |
|---|---|---|---|
| Rx Power | the receiver's levels | the receiver's | The ceiling of the receiver's power. |
| Rx Diversity | as Tx Diversity | enabled | The same for the receiver. |
| Rx Ser Port | serial, can, canfd, usb | serial | CAN only on boards with DroneCAN; **usb** on ESP32-C3 and S3 boards whose USB pins are free. |
| Rx Ser Baudrate | 57600, 115200, 230400, 460800, 921600 | 115200 | The rate to the flight controller. |
| Rx Ser Link Mode | transp., mavlink, mavlinkX, mspX | transp. | What crosses the link. **transp.** any data, untouched (but for **Rx Mav Round** while the link is full); **mavlink** and **mavlinkX** MAVLink, with flow control for the autopilot; **mspX** INAV's MSP. The last three drop whatever is not of their protocol. The link compresses in every mode; where it cannot (what goes up to several receivers, some STM32 boards) mavlinkX is shorter than mavlink: see [[Advanced Use]]. |
| Rx Mav System ID | 51 to 55 | 51 | The system ID of the radios' own MAVLink messages. |
| Rx Snd RadioStat | off, ardu_1, meth_b, auto | auto | Sends RADIO_STATUS to the flight controller so it slows its streams when the link is full: **ardu_1** for ArduPilot and INAV, **meth_b** for PX4, **auto** the one of the autopilot it hears. |
| Rx Mav Coalesce | off, auto | auto | When the link falls behind, the newest copy of state messages (attitude, position, status) goes and older copies still waiting are dropped. The ground station may count the dropped ones as lost. |
| Rx Mav Round | off, auto | auto | **auto**: while the link is full, attitude, speeds and vibration in MAVLink messages are rounded to 0.01 %, and about a third more telemetry gets through, in every Rx Ser Link Mode. Never a position, an altitude, a parameter, a mission or a command. **off** when every digit has to arrive as it was sent, as for a recording you want to analyse. See [[Advanced Use]]. |
| Rx Downlink | as Tx, off | as Tx | **off** keeps this receiver silent: a second receiver beside the one that answers. It cannot be read or changed over the air then. See [[Advanced Use]]. |
| Rx Ser Out2 | off, tx on rx pin, serial 1 | off | A second TX pin with the serial port's data: the port's own RX pin (ESP32 family, transparent mode only) or the board's second serial pad. |
| Rx Ser Baudrate2 | 57600, 115200, 230400, 460800, 921600 | 115200 | Its rate. |
| Rx Test | off, loopback | off | **loopback** sends what came down back up instead of out of the serial port; the tool's loopback test sets and clears it. |
| Rx Slot | 0, 1, 2, 3 | 0 | With several receivers: the slot of the cycle this one answers in, 0 up to Rx Count minus one. Also written when flashing, and given by `bind = <slot>`. |
