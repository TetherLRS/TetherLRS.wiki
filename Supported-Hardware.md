# Supported Hardware

TetherLRS builds come from the ExpressLRS hardware descriptions
([ExpressLRS/targets](https://github.com/ExpressLRS/targets)) and from mLRS's own board files, so pins and power
tables are the ones the manufacturers set.

| | Builds |
|---|---|
| ExpressLRS receivers: ESP8285, ESP32, ESP32-C3, ESP32-S3 | 227 of 230 products |
| ExpressLRS Tx modules, external, ESP32 | 53 of 57 products |
| mLRS STM32 receivers and Tx boards | 53 images, and 4 for R9 boards with the ExpressLRS bootloader |

Every receiver comes in two builds: as the **receiver** (Rx) and as the **ground radio** (Tx). A Tx module is
built as a ground radio only.

## Radios

- **SX1280**: 2.4 GHz.
- **SX127x**: 868, 915 and 433 MHz.
- **LR1121** and **LR2021**: 2.4 GHz and sub-GHz on the same chip. A dual band board works on either band, and with a single band
  radio on that band.

Two-radio boards (true diversity, Gemini) use both radios. Two LR1121 or LR2021 can also run a band each, both at once.

## Receivers

Any ESP receiver ExpressLRS supports, with three exceptions: two ESP8285 PWM receivers and the HappyModel EPW6, whose
layouts lack a radio pin TetherLRS needs.

A receiver as **ground radio** takes the data and the CLI on its one serial port. Connect it to the computer through a
USB serial adapter, or use one with its own USB.

## Tx modules

ExpressLRS Tx modules on ESP32 run as ground radios on their **USB-C**: the data, and the CLI after `+++`.

- Their **fan** turns on from 250 mW.
- Their **screen and joystick** show the link and what the autopilot tells, and change settings: see [[Tx Module Screens]].
- Their WiFi backpack and radio bay pins are not used.
- USB alone may not power the higher power levels: power the module the way its maker says.
- The RadioMaster Ranger (the big one) also has a level of 2 W. Its maker says 1 W at most: the value is the one its owners use in
  ExpressLRS, and nobody has measured it with TetherLRS. Give it enough supply, and watch how hot it gets.
- On some modules (HappyModel ES24 and ES900, BETAFPV Micro, NamimnoRC OLED, QuadKopters, AXIS Thor) the WiFi backpack
  sits on the same serial lines as the USB-C, as mLRS also has it on the BETAFPV Micro 1W.

Not supported yet: the ones on an ESP32-C3 or S3 (CoreWing Sirius, the generic LR2021 modules). Modules inside a radio (TX16S, Zorro, Boxer and alike) are left out
on purpose: they talk only to their radio.

## STM32 boards

The mLRS STM32 boards: FrSky R9, Matek mR900 and mR24, XRC NOVALINK 433 and 924, Wio-E5, E77, and the DIY E22, E28 and
LR2021 boards. mLRS notes that the NOVALINK 924 does not receive well yet as a receiver. They are
flashed with an ST-Link or with the bootloader they have (the ExpressLRS bootloader on R9 boards, which takes the
`.elrs` images), not with the tool.

## Which build is mine?

The tool picks it: Identify reads the product name ExpressLRS stores in the radio, and a table made from ExpressLRS's
targets gives the TetherLRS build for it. A radio already running TetherLRS or mLRS reports its own name. You can
always change the choice on the Firmware page.
