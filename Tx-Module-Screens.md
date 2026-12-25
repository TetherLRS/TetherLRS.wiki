# Tx Module Screens

An ExpressLRS Tx module with a screen shows the link and what the autopilot tells on it, and its joystick changes settings.
The screens ExpressLRS supports all work: 128x64 OLEDs on I2C or SPI, and the 80x160 colour TFT (which shows the same
picture in its middle).

Modules with a screen: BETAFPV Micro 2.4 GHz and 900 MHz (V1 and V2), EMAX OLED 2.4 GHz and 900 MHz, HGLRC OLED
900 MHz, Jumper AION Nano, Gemini XrossBand, NamimnoRC Flash OLED and Voyager OLED, AXIS Thor, DAKEFPV MAX 1W and 2W,
the DIY TTGO boards, and mLRS's own RadioMaster Ranger, Bandit and BETAFPV Micro 1W builds.

**Not tried on a real module yet.** If you have one, please report what the screen shows.

## Moving around

- **Up and down**: the pages of the main screen, or the settings of a list. A bar at the edge shows where you are.
- **Left and right**: from the main screen to the Common, Tx and Rx settings and the actions.
- **Centre**: edit the setting under the cursor; left and right change it, centre again confirms. On the bind phrase,
  centre moves to the next character, six times.
- **Actions → Store** saves the settings, so they are still there after a power cycle.

With several receivers the centre key on the **Link** page goes to the next one: the page, the Rx settings and the
autopilot's page are then that receiver's.

A screen without a joystick (the DIY TTGO V2) shows the main pages in turn, four seconds each.

## The main pages

| Page | What it shows |
|---|---|
| **Link** | For both radios: LQ, RSSI, power, and the margin, how many dB the signal may still lose. The mode. |
| **Autopilot** | Read from its MAVLink: which autopilot and vehicle, ARMED or safe, battery voltage, current and charge left, GPS fix and satellites, height and ground speed, and how fresh the telemetry is (MAVLink LQ, or how long since the last heartbeat). Needs **Rx Ser Link Mode** = mavlink or mavlinkX, or mspX for the values INAV sends over MSP. |
| **Session** | Time on the current link, links lost since power up, data sent and received, time since power up. |
| **Radio** | Mode and receiver sensitivity, the power of both radios, diversity. |
| **Data** | Which antenna each radio uses to send and receive, and the bytes per second both ways. |
| **About** | Both radios' names and firmware versions. |

## Settings and actions

**Common**, **Tx** and **Rx** list the [[Parameters]]; the Rx list is there while the link is up. **Actions**:
**Store** saves the settings, **Bind** starts binding (see [[LEDs and Bind]]).
