# SiK Compatibility

The ground radio behaves like a SiK radio on its serial port, so ground station programs and scripts made for SiK
radios work with it.

## `+++` and the command mode

The serial port carries data. To reach the command line on the same port, as with SiK:

1. Send nothing for one second.
2. Send `+++`.
3. Send nothing for one second. The ground radio answers `OK` and is now in command mode.

`ATO` or `exit` goes back to data. In command mode the ground radio takes its own [[Command Line]] and the SiK AT
commands below.

## AT commands

`AT` is the ground radio, `RT` the aircraft radio (through the link, only while it is up).

| Command | What it does |
|---|---|
| `AT` | `OK` |
| `ATI` | `SiK 2.2 on TetherLRS` and the radio's name |
| `ATI1` | The firmware version |
| `ATI3` | SiK's frequency code of the band (134 for 868, 145 for 915, 67 for 433) |
| `ATI5` | Every register with its value, as SiK prints them |
| `ATSn?` | Read register n |
| `ATSn=v` | Set register n |
| `AT&W` | Save at the next `ATZ` |
| `ATZ` | After `AT&W`: save on both radios and restart, back in data mode. Without: back to data |
| `ATO` | Back to data |

## Registers

The registers keep SiK's numbers. Those with a TetherLRS counterpart map onto its [[Parameters]]; the others read as
fixed values and accept only those.

| n | Name | Maps onto |
|---|---|---|
| S0 | FORMAT | fixed: 26 |
| S1 | SERIAL_SPEED | Tx Ser Baudrate (RT: Rx Ser Baudrate), in SiK's units: 57, 115, 230. On auto it reads the speed in use |
| S2 | AIR_SPEED | Mode: the closest mode the radios can do |
| S3 | NETID | Bind Phrase: NETID 25 is the bind phrase `sik025`, 0 to 499 |
| S4 | TXPOWER | Tx Power in dBm, the highest level at or below the value; RT reads the aircraft radio's power |
| S5 | ECC | fixed: 0 |
| S6 | MAVLINK | Rx Ser Link Mode |
| S7 | OPPRESEND | fixed: 0 |
| S8, S9 | MIN_FREQ, MAX_FREQ | the band in use, in kHz, read only |
| S10 | NUM_CHANNELS | the number of hopping channels, read only |
| S11 | DUTY_CYCLE | 100, or 10 at XLong with the EU region, read only |
| S12 | LBT_RSSI | 1 with the EU region, else 0, read only |
| S13, S14 | MANCHESTER, RTSCTS | fixed: 0 |
| S15 | MAX_WINDOW | the frame period in ms, read only |

Writing a register with the value it already has always succeeds, since SiK programs write back every register.

## NETID and the bind phrase

SiK pairs radios by NETID, TetherLRS by bind phrase. Setting NETID n gives the bind phrase `sik` followed by n in three
digits (NETID 25 is `sik025`). A bind phrase that is not of that form reads as a NETID worked out from it (a hash, 0 to
499), so programs see a stable number.
