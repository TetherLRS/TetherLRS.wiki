# Command Line

The ground radio has a command line on its serial port. Reach it with `+++` (one second of silence before and after,
see [[SiK Compatibility]]), from the tool's **Terminal** page, or from any serial terminal at the port's baud rate:
115200, unless another program used another one before.
Lines end with Enter.

| Command | What it does |
|---|---|
| `help`, `h`, `?` | This list |
| `v` | Both radios' names and versions, and whether the aircraft radio is connected |
| `pl` | All parameters; `pl c`, `pl tx`, `pl rx` for one group |
| `p name` | A parameter's value |
| `p name = value` | Set it: a number, or for a list the option's name or its number, `p mode = long` or `p mode = 2`. A name counts first: `p rx_count = 3` is three receivers, `p rx_ser_baudrate = 57600` that rate |
| `p name = ?` | Its value and the values allowed, each with its number |
| `pstore` | Save the parameters |
| `setconfigid` | Choose the configuration slot |
| `bind`, `bind = <slot>` | Start binding; with several receivers the one binding now gets that reply slot |
| `setrx = <slot>` | Several receivers: the one the parameters, the setup data and the stats are of |
| `rxlist` | Several receivers: one line each with the slot, the state, the name and version, LQ and RSSI; `*` marks the selected one |
| `reload` | Read the parameters again from the radios |
| `stats` | Stream link statistics until a key is pressed; a line ends with `sch N;` (the radio scheme the pair runs) and then, each when it applies, `mode N;` (the mode in use with Mode = auto), `band N;` (with RF Band 2, the band in use), `lanes N;` (bonded: 2 lanes, 1 one frame on both), `ant A/B;` (valid frames on each antenna), `mp 0*98/-061 1:- ...;` (each receiver's LQ and RSSI, `*` the selected one, `-` not connected) |
| `log`, `log rx` | What happened to this radio, or to the aircraft radio, asked over the air: see [below](#the-log) |
| `linkkey` | Whether a link key is set; `linkkey = <64 hex digits>` sets one, `linkkey = none` clears it; then `pstore`. See [[Advanced Use]] |
| `customplan` | The plan Region = custom runs; `customplan = <centre kHz>/<span kHz>/<lbt 0 or 1>/<max dBm>` sets it (slashes: the command line ends a line at a comma); then `pstore` |
| `listfreqs` | The frequencies of the hopping sequence |
| `exit`, `ato` | Back to data on the serial port |
| `ATI5`, `ATSn=v`... | SiK AT commands, `RT...` for the aircraft radio: see [[SiK Compatibility]] |
| `systemboot` | Into the ROM bootloader, on ESP8285, ESP32-C3 and ESP32-S3 boards (the tool uses it to flash) |

Parameter names are the ones in [[Parameters]], in any case, with underscores for the blanks: `p tx_power`,
`p rx_ser_link_mode = mavlinkX`.

A receiver alone, with no ground radio, has a smaller command line on its own serial port while it has no link: `v`,
`pl`, `p`, `linkkey`, `log`, `pstore` and `exit`. The tool's **Parameters** page uses it to set a receiver directly.

## The log

Each radio keeps its last 30 events with the time since it started, and a few counters. They stay through a restart,
not without power: after a link lost in flight, read them before switching the radio off.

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
| `radio errors` | The radio chip did not answer as it should: worth a report. |

The counters tell how many frames came damaged, how many came with another link key, and how many were of other
radios nearby. Nothing in the log tells the bind phrase or the link key.
