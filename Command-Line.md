# Command Line

The ground radio has a command line on its serial port. Reach it with `+++` (one second of silence before and after,
see [[SiK Compatibility]]), from the tool's **Terminal** page, or from any serial terminal at the port's baud rate:
115200, unless another program used another one before.
Lines end with Enter; backspace takes back the last character, and several commands pasted at once run one after the other.

| Command | What it does |
|---|---|
| `help`, `h`, `?` | This list |
| `v` | Both radios' names and versions, and whether the receiver is connected |
| `pl` | All parameters; `pl c`, `pl tx`, `pl rx` for one group |
| `p name` | A parameter's value |
| `p name = value` | Set it: a number, or for a list the option's name or its number, `p mode = long` or `p mode = 2`. A name counts first: `p rx_count = 3` is three receivers, `p rx_ser_baudrate = 57600` that rate |
| `p name = ?` | Its value and the values allowed, each with its number |
| `pstore` | Save the parameters. Until then what was set is lost with the power. The receivers get them first, which takes a second or two, longer when one is hard to reach; what would come between is answered with `err: storing, try again` |
| `setconfigid = <0 to 9>` | Another set of parameters, each stored on its own; the radio starts over with it |
| `bind`, `bind = <slot>` | Start binding; with several receivers the one binding now gets that reply slot |
| `setrx = <slot>` | Several receivers: the one the parameters, the setup data and the stats are of |
| `rxlist` | Several receivers: one line each with the slot, the state, the name and version, LQ and RSSI; `*` marks the selected one |
| `reload` | Back to the stored parameters |
| `stats` | Stream link statistics until a key is pressed; a line ends with `sch N;` (the radio scheme the pair runs) and then, each when it applies, `mode N;` (the mode in use with Mode = auto), `band N;` (with RF Band 2, the band in use), `lanes N;` (bonded: 2 lanes, 1 one frame on both), `ant A/B;` (valid frames on each antenna), `mp 0*98/-061 1:- ...;` (each receiver's LQ and RSSI, `*` the selected one, `-` not connected) |
| `log`, `log rx` | What happened to this radio, or to the receiver, asked over the air: see [below](#the-log) |
| `history` | The last times the link was up, a line each: length, the worst link quality, signal and time without a frame, how often the link was lost |
| `history <number>` | How the link was in that session, second by second as CSV; any key stops it. See [below](#the-history) |
| `scan` | How loud it is on each channel of the band, a line three times a second, until a key is pressed or a minute is over: `scan <first channel in kHz>+<step>:` and a number for each channel, dBm without the minus. **The link stops meanwhile** |
| `update rx` | For the tool: sends the receiver a new firmware over the link |
| `linkkey` | Whether a link key is set; `linkkey = <64 hex digits>` sets one, `linkkey = none` clears it; then `pstore`. See [[Advanced Use]] |
| `customplan` | The plan Region = custom runs; `customplan = <centre kHz>/<span kHz>/<lbt 0 or 1>/<max dBm>` sets it (slashes: the command line ends a line at a comma); then `pstore` |
| `listfreqs` | The channels of the hopping sequence, how many of the frames get through on each, and which took the place of a disturbed one |
| `timing` | For who works on the firmware: how long the steps of a cycle took at most, since it was last asked |
| `exit`, `ato` | Back to data on the serial port |
| `ATI5`, `ATSn=v`... | SiK AT commands, `RT...` for the receiver: see [[SiK Compatibility]] |
| `systemboot` | Into the ROM bootloader, on STM32, ESP8285, ESP32-C3 and ESP32-S3 boards (the tool uses it to flash) |
| `espname`, `esp get pswd`, `esp set pswd = <text>`, `esp get netssid`, `esp set netssid = <text>` | Boards with a WiFi module: its name, its password, the network it joins; nothing behind the `=` clears it |
| `hc04 getpin`, `hc04 setpin = <1000 to 9999>` | Boards with an HC04 Bluetooth module: its PIN |
| `esppt`, `espboot`, `hc04 pt` | To talk to the module, or to flash it. They end with a new power up |

Parameter names are the ones in [[Parameters]], in any case, with blanks or underscores: `p tx_power`, `p Tx Power`,
`p rx_ser_link_mode = mavlinkX`. Where two options share a name, such as *Fast* below 1 GHz and at 2.4 GHz, it is the one of
the band in use.

A receiver alone, with no ground radio, has a smaller command line on its own serial port while it has no link: `v`,
`pl`, `p`, `linkkey`, `log`, `pstore` and `exit`. The tool's **Parameters** page uses it to set a receiver directly.

## The history

A ground radio with an ESP32, ESP32-C3, ESP32-S3 or ESP8285 writes down by itself how the link was, with nothing to set. It
comes in sessions: one begins when a receiver has been connected for ten seconds and ends a minute after the link is lost,
whatever was done meanwhile. It has a number and no date, because the radio has no clock. It stays without power, and the
oldest sessions make room for new ones: an ESP32 keeps at least the last 12 hours with a link, an ESP8285 the last 4. Updating the ESP8285 itself erases a part of them: save them first.

`history <number>` prints a line a second, an ESP8285 every other second:

| Column | What it is |
|---|---|
| `s` | Seconds since the session began |
| `rssi_ground`, `rssi_receiver` | The signal each radio hears, dBm; empty without a link |
| `lq_ground`, `lq_receiver` | The link quality of what each radio hears, % |
| `snr_ground` | Signal to noise at the ground radio, dB |
| `power_dbm` | What the ground radio transmits with |
| `mode`, `band` | The speed and the band in use |
| `bytes_up`, `bytes_down` | Data to and from the receiver, bytes a second |
| `fresh` | How many of the frames sent carried something new, %; the others were sent again |
| `gap_ms` | The longest time without a frame from the receiver |
| `receivers` | How many receivers are connected; with several, the worst of them is in the line |

A line with `#` tells what happened in between, in the words of [the log](#the-log). With **Tx Downlink** off there is no
record: the ground radio does not hear the receiver. Nothing in it tells the bind phrase, a key, the data or a place.

## The log

Each radio keeps its last 30 events with the time since it started, and a few counters. They stay through a restart,
not without power: after a lost link, read them before switching the radio off.

| It says | It means |
|---|---|
| `power on` | The radio was switched on. |
| `restart after a hang or a crash` | The firmware stopped and the watchdog started it again: worth a report. |
| `restart, the supply voltage was too low` | The supply dipped, often when the radio sends at high power. |
| `first start, as after an update` | Another firmware ran before. |
| `settings stored, started over with them` | New settings were saved. |
| `link up`, `speed changed to` | With the speed and the band. |
| `link lost, last heard at -97 dBm` | How strong the last frame was. Near the speed's limit (see [[Parameters]]) it was range or an antenna turned away; well above it, the other radio stopped or something covered it. |
| `more serial data than the link carries` | The program or the flight controller sends more than the link takes; what came meanwhile is lost. |
| `serial port at 57600 baud` | **Tx Ser Baudrate** = auto found the program's speed. |
| `channel scan, the link stopped for it` | Somebody scanned the channels. |
| `update over the link` | A firmware that came over the link is in use, or had no link and the one before has its turn. |
| `the serial port goes on without DMA` | An STM32 board on which the faster way to its serial port does not work. The port works as before; please report it with the name of the board. |
| `the radio chip hung or restarted and was set up again` | The link went on after a quarter of a second. Often: look at the radio's supply, else worth a report. |
| `radio errors` | The radio chip did not answer as it should: worth a report. |

The counters tell how many frames came damaged, how many came with another link key, and how many were of other
radios nearby. Nothing in the log tells the bind phrase or the link key.
