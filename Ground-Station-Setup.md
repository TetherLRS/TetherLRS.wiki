# Ground Station Setup

Plug the ground radio into the computer and connect the ground station program to its serial port at **115200 baud**
(the ground radio's **Tx Ser Baudrate**: 57600, 115200 or 230400). The ground radio answers like a SiK radio, so
programs that know SiK radios work with it: see [[SiK Compatibility]].

A receiver used as ground radio sits behind a USB serial adapter (CP210x, CH340, FTDI); a Tx module or a board with
its own USB shows up as its own port.

## QGroundControl

QGroundControl's AutoConnect takes SiK radios at 57600 on USB serial adapters, which is not the ground radio's rate.

1. **Application Settings → General → AutoConnect to the following devices**: turn off **SiK Radio**.
2. **Application Settings → Comm Links → Add**: type Serial, the ground radio's port, 115200 baud. Connect it.

## Mission Planner

Pick the ground radio's COM port and 115200 at the top right, and **Connect**. Its **SiK Radio** setup page reads and
sets the ground radio and the aircraft radio through the AT commands (air speed, NETID, power, MAVLink mode).

## Kite

Connect to the ground radio's serial port at 115200. Tested with INAV.

## Others

Any program that speaks MAVLink on a serial port. The ground radio can also send its own MAVLink parameters and
RADIO_STATUS to the ground station (**Tx Mav Component**, **Tx Snd RadioStat**), so the link shows up in programs
that read RADIO_STATUS.

## Two ground station programs

The ground radio can feed a second serial port (**Tx Ser Port2**, where the board has one), and routes MAVLink
between both and the link.
