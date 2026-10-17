# Supported Hardware

TetherLRS builds come from the ExpressLRS hardware descriptions
([ExpressLRS/targets](https://github.com/ExpressLRS/targets)) and from mLRS's own board files, so pins and power
tables are the ones the manufacturers set.

| | Builds | Tested on the bench |
|---|---|---|
| ExpressLRS receivers: ESP8285, ESP32, ESP32-C3, ESP32-S3 | 213 of 216 products | 4 boards, below |
| ExpressLRS Tx modules, external, ESP32 | 53 of 55 products | none yet |
| mLRS STM32 receivers and Tx boards | 49 images, and 4 for R9 boards with the ExpressLRS bootloader | none yet |

Every receiver comes in two builds: as the **aircraft radio** (Rx) and as the **ground radio** (Tx). A Tx module is
built as a ground radio only.

## Tested

- DAKEFPV 900 MHz MAX 1W receiver, as ground radio (ESP32-C3, LR1121)
- BAYCKRC UR500 dual band receiver, as aircraft radio, with INAV (ESP32-C3, LR1121)
- Flywoo EL24E 2.4 GHz receiver, as ground radio (ESP8285, SX1280)
- DAKEFPV Nano 2.4 GHz receiver, as aircraft radio (ESP32-C3, LR1121)

Everything else is built but not yet tried on the real board. **Testers are welcome**: send a
[hardware report](https://github.com/TetherLRS/TetherLRS/issues/new?template=hardware-report.yml) saying which
product, which build, what worked and what did not.

## Radios

- **SX1280**: 2.4 GHz.
- **SX127x**: 868, 915 and 433 MHz.
- **LR1121**: 2.4 GHz and sub-GHz on the same chip. A dual band board works on either band, and with a single band
  radio on that band.

Two-radio boards (true diversity, Gemini) use both radios.

## Receivers

Any ESP receiver ExpressLRS supports, with three exceptions: two ESP8285 PWM receivers and the HappyModel EPW6, whose
layouts lack a radio pin TetherLRS needs.

A receiver as **ground radio** takes the data and the CLI on its one serial port. Connect it to the computer through a
USB serial adapter, or use one with its own USB.

## Tx modules

ExpressLRS Tx modules on ESP32 run as ground radios on their **USB-C**: the data, and the CLI after `+++`.

- Their **fan** turns on from 250 mW.
- Their **screen and joystick** show the link and the aircraft, and change settings: see [[Tx Module Screens]].
- Their WiFi backpack and radio bay pins are not used.
- USB alone may not power the higher power levels: power the module the way its maker says.
- On some modules (HappyModel ES24 and ES900, BETAFPV Micro, NamimnoRC OLED, QuadKopters, AXIS Thor) the WiFi backpack
  sits on the same serial lines as the USB-C, as mLRS also has it on the BETAFPV Micro 1W. Whether it disturbs the data
  is not tested yet.

Not supported yet: the CoreWing Sirius (ESP32-S3). Modules inside a radio (TX16S, Zorro, Boxer and alike) are left out
on purpose: they talk only to their radio.

## STM32 boards

The mLRS STM32 boards: FrSky R9, Matek mR900 and mR24, Wio-E5, E77, and the DIY E22, E28 and LR2021 boards. They are
flashed with an ST-Link or with the bootloader they have (the ExpressLRS bootloader on R9 boards, which takes the
`.elrs` images), not with the tool.

## Which build is mine?

The tool picks it: Identify reads the product name ExpressLRS stores in the radio, and a table made from ExpressLRS's
targets gives the TetherLRS build for it. A radio already running TetherLRS or mLRS reports its own name. You can
always change the choice on the Firmware page.
