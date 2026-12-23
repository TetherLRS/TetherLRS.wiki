# Parameters

Set them on the tool's **Parameters** page, with the ground radio's [[Command Line]] (`p name = value`), with the
screen of a Tx module, or partly with SiK AT commands. Only the values the hardware allows are offered.

The **Common** ones belong to the link and must match on both radios: the ground radio sends them to the aircraft
radio, and changing them restarts both. The **Rx** ones are kept in the aircraft radio and set through the ground
radio while the link is up.

TetherLRS carries no RC channels: mLRS's RC settings (channel order, failsafe, RC outputs, RSSI and LQ channels) are
not there. The tool shows the 2.0 settings for several receivers, the radio scheme, custom plans, the link key and
tests under **Advanced**: what they do is in [[Advanced Use]].

## Common (the link)

| Name | Values | Default | What it does |
|---|---|---|---|
| Bind Phrase | 6 characters: a to z, 0 to 9, `# . _ -` | set when flashing | Radios with the same phrase connect. It also sets the hopping sequence. |
| Mode | Turbo, Fast, Medium, Long, Long 7x, Long+, XLong, Auto | Fast | The speed: faster carries more data, slower reaches further. Only the speeds both radios can do are offered: see [Speeds](#speeds). **Auto** lets the ground radio pick it from the link, starting at Long: see [[Advanced Use]]. |
| RF Band | 2.4, 915 US, 868, 433, 430 ham, 866 IN, 915+2.4, 868+2.4 | the board's | The frequency band. 915 US is the American 902 to 928 MHz, 866 IN the Indian band, 430 ham the American amateur one (430 to 450 MHz, licence needed). The combined ones are for dual band radios. |
| RF Ortho | off, 1/3, 2/3, 3/3 | off | Splits the band in three so up to three links nearby do not collide. |
| Privacy | off, lvl 1, lvl 2, lvl 3 | off | Encrypts the data: lvl 1 encryption only, lvl 2 adds authentication, lvl 3 a stronger one. The key is made when the radios bind, from material exchanged in plain text: bind where nobody listens. See [[LEDs and Bind]]. |
| Region | free, EU, custom | free | **free** applies no limits; **EU** applies the European rules: see [[EU Region]]; **custom** runs the plan set under Advanced: see [[Advanced Use]]. |
| Dyn Power | off, on | on | Each radio lowers its power while the other hears it well; the power setting is the ceiling. See [[Dynamic Power and Downlink]]. |
| Link Split | balanced, downlink, uplink | balanced | How the data of a cycle is shared: 82 bytes each way, 64 down and 100 up, or 100 down and 64 up. Same air time, same rates. |
| Radio Scheme | auto, single, dual redund, dual bonded, dual band | auto | With two radios on both ends: **dual bonded** runs two lanes for twice the data, one frame on both radios while a channel is poor; **dual redund** always sends every frame on two channels; **auto** is bonded when the pair can, with one receiver; **single** keeps the second radio for receiving. **dual band** is the dual band pair, chosen with the band. See [[Advanced Use]]. |
| Rx Count | 1, 2, 3, 4 | 1 | How many aircraft radios this ground radio serves, each in its own reply slot of the cycle. See [[Advanced Use]]. |
| RF Band 2 | off, 2.4, 915 US, 868, 433, 430 ham, 866 IN | off | With Mode = Auto on LR1121 and LR2021 radios: a second band, above RF Band, the link may move to when it is faster for its robustness there. See [[Advanced Use]]. |

### Speeds

The rates are for one radio on each end and one receiver, each way.

| Name | Data each way | Signal needed | On the air | 1.0 called it |
|---|---|---|---|---|
| Turbo | 9.1 kB/s | -104 dBm | FLRC, 2.4 GHz only | FLRC |
| Fast | 4.1 kB/s | -105 dBm | LoRa at 2.4 GHz, FSK below 1 GHz | 50 Hz, FSK |
| Medium | 2.5 kB/s | -108 dBm | LoRa | 31 Hz |
| Long | 1.6 kB/s | -112 dBm | LoRa | 19 Hz |
| Long 7x | 1.6 kB/s | -112 dBm | LoRa as the SX127x chips do it: both radios must offer it | 19 Hz 7x |
| Long+ | 1.4 kB/s | -114 dBm | LoRa, 250 kHz wide, below 1 GHz: for a custom plan | new |
| XLong | 0.7 kB/s | -117 dBm | LoRa, 125 kHz wide, below 1 GHz | new |

Below 1 GHz with Region = EU, **Long** runs at 1.5 kB/s and **XLong** at 0.15 kB/s with up to 500 mW, as the rules
there allow: see [[EU Region]].

## Ground radio (Tx)

| Name | Values | Default | What it does |
|---|---|---|---|
| Tx Power | the board's levels | the board's | The ceiling of the ground radio's power. |
| Tx Diversity | enabled, antenna1, antenna2, r:en t:ant1, r:en t:ant2 | enabled | Which antennas a two-antenna board uses to receive and transmit. |
| Tx Ser Port | serial, wbridge, serial2, com, usb | serial | Which port carries the data, where the board has more than one. **usb** is the chip's own USB on ESP32-C3 and S3 boards whose USB pins are free; the command line then stays on the serial pins. |
| Tx Ser Baudrate | 57600, 115200, 230400 | 115200 | The rate of that port, to the ground station. |
| Tx Ser Port2 | none, serial, wbridge, serial2 | none | A second port for a second ground station program. |
| Tx Ser Baudrate2 | 57600, 115200, 230400 | 115200 | Its rate. |
| Tx Snd RadioStat | off, 1 Hz | 1 Hz | Sends RADIO_STATUS (link quality, RSSI) to the ground station. |
| Tx Mav Component | off, enabled | enabled | The ground radio shows up as a MAVLink component with its own parameters. |
| Tx Buzzer | off, LP, rxLQ | off | On boards with a buzzer: beeps on lost packets or with the receiver's LQ. |
| Tx Downlink | on, off | on | **off** tells the aircraft radio to stay silent: data goes one way only, from the ground. See [[Dynamic Power and Downlink]]. |
| Tx Wifi ... | | | Only on boards with a WiFi bridge. |

## Aircraft radio (Rx)

| Name | Values | Default | What it does |
|---|---|---|---|
| Rx Power | the receiver's levels | the receiver's | The ceiling of the aircraft radio's power. |
| Rx Diversity | as Tx Diversity | enabled | The same for the aircraft radio. |
| Rx Ser Port | serial, can, canfd, usb | serial | CAN only on boards with DroneCAN; **usb** on ESP32-C3 and S3 boards whose USB pins are free. |
| Rx Ser Baudrate | 57600, 115200, 230400 | 115200 | The rate to the flight controller. |
| Rx Ser Link Mode | transp., mavlink, mavlinkX, mspX | transp. | What crosses the link. **transp.** any data, untouched; **mavlinkX** is MAVLink compressed on the air; **mavlink** as is; **mspX** for INAV's MSP. The last three drop whatever is not of their protocol. |
| Rx Mav System ID | 51 to 55 | 51 | The system ID of the radios' own MAVLink messages. |
| Rx Snd RadioStat | off, ardu_1, meth_b | ardu_1 | Sends RADIO_STATUS to the flight controller so it slows its streams when the link is full: **ardu_1** for ArduPilot and INAV, **meth_b** for PX4. |
| Rx Mav Coalesce | off, on | off | When the link falls behind, the newest copy of state messages (attitude, position, status) goes first and older copies are dropped. The ground station may count the dropped ones as lost. |
| Rx Downlink | as Tx, off | as Tx | **off** keeps this receiver silent: a second receiver beside the one that answers. It cannot be read or changed over the air then. See [[Advanced Use]]. |
| Rx Ser Out2 | off, tx on rx pin, serial 1 | off | A second TX pin with the serial port's data: the port's own RX pin (ESP32 family, transparent mode only) or the board's second serial pad. |
| Rx Ser Baudrate2 | 57600, 115200, 230400 | 115200 | Its rate. |
| Rx Test | off, loopback | off | **loopback** sends what came down back up instead of out of the serial port; the tool's loopback test sets and clears it. |
| Rx Slot | 0, 1, 2, 3 | 0 | With several receivers: the slot of the cycle this one answers in, 0 up to Rx Count minus one. Also written when flashing, and given by `bind = <slot>`. |
