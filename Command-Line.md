# Command Line

The ground radio has a command line on its serial port. Reach it with `+++` (one second of silence before and after,
see [[SiK Compatibility]]), from the tool's **Terminal** page, or from any serial terminal at the port's baud rate.
Lines end with Enter.

| Command | What it does |
|---|---|
| `help`, `h`, `?` | This list |
| `v` | Both radios' names and versions, and whether the aircraft radio is connected |
| `pl` | All parameters; `pl c`, `pl tx`, `pl rx` for one group |
| `p name` | A parameter's value |
| `p name = value` | Set it |
| `p name = ?` | Its value and the values allowed |
| `pstore` | Save the parameters |
| `setconfigid` | Choose the configuration slot |
| `bind` | Start binding |
| `reload` | Read the parameters again from the radios |
| `stats` | Stream link statistics until a key is pressed |
| `listfreqs` | The frequencies of the hopping sequence |
| `exit`, `ato` | Back to data on the serial port |
| `ATI5`, `ATSn=v`... | SiK AT commands, `RT...` for the aircraft radio: see [[SiK Compatibility]] |
| `systemboot` | Into the ROM bootloader, on ESP8285, ESP32-C3 and ESP32-S3 boards (the tool uses it to flash) |

Parameter names are the ones in [[Parameters]], in any case, with underscores for the blanks: `p tx_power`,
`p rx_ser_link_mode = mavlinkX`.

A receiver alone, with no ground radio, has a smaller command line on its own serial port while it has no link: `v`,
`pl`, `p`, `pstore` and `exit`. The tool's **Parameters** page uses it to set a receiver directly.
