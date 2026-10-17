# Flashing and Going Back

## ESP radios (ExpressLRS hardware)

Everything happens on the tool's **Firmware** page, in the radio's ROM bootloader, which every ESP chip has.

- **Identify** reads what the radio runs. A TetherLRS radio keeps running. ExpressLRS restarts to say what it is; an
  ESP32 with ExpressLRS can be read only from its bootloader: hold its boot button while powering it, then Identify.
- **Connect** takes it into the bootloader. A TetherLRS ground radio goes there by command, no button needed.
- **Back up to a file**: the whole flash, ExpressLRS binding and settings included. Do it before the first TetherLRS.
- **Flash** writes TetherLRS, with the role and the bind phrase you chose. The bind phrase is written into this flash
  only; the app forgets it when it closes.

### Updates

A radio already on TetherLRS gets only the application: its settings and bind phrase stay. Leave the bind phrase
field empty ("keep its own").

### Back to what it had, or to ExpressLRS or mLRS

- **Write a file** with your backup: the radio is back exactly as it was. A backup or a whole image goes from the start
  of the flash; on an ESP32 an application alone goes at 0x10000 (an ESP8285 always takes a whole image).
- Or close the tool and flash ExpressLRS with the ExpressLRS Configurator (flashing method UART) or mLRS with its own
  instructions: after Connect the radio waits in its bootloader. Bind it again afterwards.

If TetherLRS does not start (power cut during a flash), hold the boot button while powering the radio on: the ROM
bootloader always answers, and the tool or esptool can write again.

## STM32 boards

They go to TetherLRS and back the way they came: an ST-Link, or the bootloader they have. R9 boards with the
ExpressLRS bootloader take the `-elrs-bl` `.elrs` images; the others the `.hex` images. To go back, flash the mLRS or
ExpressLRS image the same way.

## Where the files come from

Each release on the [Releases](https://github.com/TetherLRS/TetherLRS/releases) page has, for every ESP build,
`<build>.bin` (the application, for updates) and `<build>-full.bin` (bootloader, partitions and application, for a
first flash at 0x0), the STM32 `.hex` and `.elrs` images, and `manifest.json`, which the tool reads.
