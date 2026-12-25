# Flashing and Going Back

## ESP radios (ExpressLRS hardware)

Everything happens on the tool's **Firmware** page, in the radio's ROM bootloader, which every ESP chip has.

- **Identify** reads what the radio runs. A TetherLRS radio keeps running. ExpressLRS restarts to say what it is; an
  ESP32 with ExpressLRS can be read only from its bootloader: hold its boot button while powering it, then Identify.
- **Connect** takes it into the bootloader. A TetherLRS radio goes there by command, no button needed; a
  radio from 2.0 on also while its ground radio is on, before 2.0 only with the ground radio off.
- **Back up to a file**: the whole flash, ExpressLRS binding and settings included. Do it before the first TetherLRS.
- **Flash** writes TetherLRS, with the role and the bind phrase you chose. The bind phrase is written into this flash
  only; the app forgets it when it closes.

### Updates

A radio already on TetherLRS gets only the application: within the same first number (2.0 to 2.1) its settings and bind
phrase stay. Leave the bind phrase field empty ("keep its own"). **From 1.0 to 2.0** the settings do not carry over:
note them first, and type the bind phrase again.

A **1.0** receiver set to Rx Ser Link Mode = `transp.` does not take the restart command the tool sends. For its first
update set it to `mavlinkX` first, or hold its boot button while it gets its power. From 1.0.1 on it works in every mode.

The firmware that runs stays whole until the new one does:

- **ESP32, C3, S3**: the new one goes next to it. If the update is cut off, the old one starts as before; if the new
  one does not start, the radio goes back to the old one by itself, in about ten seconds, and the tool says so.
- **ESP8285**: the new one is stored next to it, checked, and copied over by the radio itself at the restart. Keep the
  power on for those 15 seconds: it is the only moment that is not covered.

The tool waits for the radio to come back and tells which version it runs. After an update that was cut off, press
Identify and then Restart, or power the radio off and on.

### Both radios in one go

With both radios on 2.0 and the receiver connected, the ground radio on USB is enough for the whole pair:

1. **Not while you need the link**: it stops, and all the radios restart. Leave them powered until the end.
2. Connect the ground radio on the Device page and wait until the receiver, or every one of several, is connected.
3. On the Firmware page **Ground radio and receiver** is the first of the list: press **Update both**.

The receivers get the new firmware first, over the link, and go on with the one they have. When all of them have it they
restart with it, and the ground radio gets its own by cable. At the end the tool says whether all of them run it and are
connected. The settings and the bind phrase stay.

A pair never stays apart, wherever this is interrupted: a receiver that does not hear the ground radio after an update tries
the new firmware and the one before in turn, a minute each, and stays with the one that hears it. **Stop** works until the
receivers restart.

### The receiver over the link

The receiver alone can be updated through the ground radio too, without a cable to it:

1. **Not while you need the link**: it stands still for a few seconds at the beginning and at the end.
2. Connect the ground radio on the Device page and wait until the receiver is connected.
3. On the Firmware page pick the receiver, listed as **Over the link**, and press **Update**.

It takes about a minute in Fast and longer in the slower modes; the settings stay. If the link drops or you press Stop, press
Update again and it goes on where it was. The receiver starts the new firmware only when it is whole and for this board. Until it
hears the ground radio it takes turns with the old one, a minute each.

This works for receivers with an ESP32, ESP32-C3 or ESP32-S3; an ESP8285 has no room for a second firmware beside its own that
it could go back to, and needs its serial port. The firmware must have the same first number: from 2.x to 3.0 it has to
go over the serial port, as the ground radio could not hear it any more.

### Back to what it had, or to ExpressLRS or mLRS

- **Write a file** with your backup: the radio is back exactly as it was. A backup or a whole image goes from the start
  of the flash; an ESP32 also takes an application alone (an ESP8285 always a whole image).
- Or close the tool and flash ExpressLRS with the ExpressLRS Configurator (flashing method UART) or mLRS with its own
  instructions: after Connect the radio waits in its bootloader. Bind it again afterwards.

If a radio does not start (power cut during its first flash), hold the boot button while powering the radio on: the ROM
bootloader always answers, and the tool or esptool can write again.

## STM32 boards

They go to TetherLRS and back the way they came: an ST-Link, or the bootloader they have. R9 boards with the
ExpressLRS bootloader take the `-elrs-bl` `.elrs` images; the others the `.hex` images. To go back, flash the mLRS or
ExpressLRS image the same way.

## Where the files come from

Each release on the [Releases](https://github.com/TetherLRS/TetherLRS/releases) page has, for every ESP build,
`<build>.bin` (the application, for updates) and `<build>-full.bin` (bootloader, partitions and application, for a
first flash at 0x0), the STM32 `.hex` and `.elrs` images, and `manifest.json`, which the tool reads.
