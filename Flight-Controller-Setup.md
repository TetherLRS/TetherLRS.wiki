# Flight Controller Setup

Wire the receiver's serial port to a free UART of the flight controller, as you would an ExpressLRS receiver,
power it from the flight controller, and set that UART to MAVLink telemetry. The receiver's serial runs at
115200 baud by default (**Rx Ser Baudrate**: 57600 to 921600); the flight controller must use the same rate.
115200 is enough for most: the link carries more only at the fastest speeds, see [[Parameters]].

The receiver's **Rx Ser Link Mode** decides what it expects on that UART. `transp.` (the default) carries any data
as it is, MAVLink included. For MAVLink choose `mavlinkX`: it tells the autopilot to slow down when the link is
full, as `mavlink` does, and sends shorter messages where the link does not compress (up to several receivers, some STM32
boards). `mspX` is for MSP. In those three modes anything that is not of the chosen protocol is dropped. See
[[Parameters]].

## INAV

- **Ports** tab: the UART's telemetry output set to **MAVLink**, 115200. In the CLI's `serial` line that is function
  256, with 115200 as the telemetry baud rate. (Function 4096 is IRC Tramp, not MAVLink.)
- The OSD can show the link's RSSI and LQ: set the MAVLink radio type to **MLRS** (`mavlink_radio_type` in INAV 9,
  `mavlink_port<n>_radio_type` for the port in INAV 10).
- INAV advertises itself as a generic autopilot unless `mavlink_autopilot_type` is ARDUPILOT, with which ground
  stations treat it as ArduPilot.

Tested: INAV with the BAYCKRC UR500 as receiver and Kite as ground station.

## ArduPilot

- `SERIALx_PROTOCOL = 2` (MAVLink 2), `SERIALx_BAUD = 115` for the UART.
- ArduPilot slows its streams when the radio says its buffer is filling (RADIO_STATUS): in the MAVLink modes the
  receiver sends it by default.

## PX4

- `MAV_x_CONFIG` on the UART's port, `SER_TELx_BAUD = 115200`.
- PX4 reads the radio's buffer from RADIO_STATUS in its own way. In the MAVLink modes the receiver knows PX4 from its
  heartbeat and does it that way (**Rx Snd RadioStat** = `auto`); `meth_b` is the same, chosen by hand.

## MAVLink system ID

The radios' own MAVLink messages (RADIO_STATUS, the ground radio's parameters) use system ID 51 by default, as SiK
radios do (**Rx Mav System ID**, 51 to 55). Change it only if another device on the same link uses 51.

## Other flight controllers and data

With **Rx Ser Link Mode** = `transp.`, the default, TetherLRS carries any serial data both ways: RTK corrections, a companion
computer's link, a custom protocol.
