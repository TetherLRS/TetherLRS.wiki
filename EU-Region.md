# EU Region

TetherLRS has three regions, set by the **Region** parameter on the ground radio, with the same firmware:

- **free** (the default): no limits are applied. Where you fly decides what is allowed; that is your responsibility.
- **EU**: the ground radio and the receiver check the European rules before each transmission.
- **custom**: a plan of your own, with or without listen before talk and with a power cap of your choice, and no
  on-time limits: see [[Advanced Use]]. The rules it must follow are yours to know.

## What EU applies

- **863 to 869.2 MHz**, ETSI EN 300 220-2 V3.3.1, polite spectrum access: each radio listens for at least 160 us and
  transmits only if the channel is below the clear channel threshold; it stays off a frequency for at least 100 ms
  after using it, and uses each channel at most 100 s per hour.
- **869.4 to 869.65 MHz** (band O, XLong): at most 10 % duty cycle per hour, no listening needed.
- **2.4 GHz**, ETSI EN 300 328: listen before talk above 10 mW, with ExpressLRS's thresholds.
- **Bands**: only 2.4 GHz and 868 MHz are offered.
- **Power ceiling**: 25 mW (14 dBm) at 863 to 868.6 MHz, 500 mW (27 dBm) with XLong at 869.4 to 869.65 MHz,
  100 mW e.i.r.p. at 2.4 GHz (18 dBm, counting a 2 dBi antenna). The power levels above are not offered. With a
  higher gain antenna, lower the power yourself.

The on-time limits are kept as budgets that start empty at power up, so restarting a radio does not buy more time.

## What you see

A frame held back for a busy channel or for an on-time limit is simply not sent; the link carries on with the next
one. The tool's **Link** page counts them: channel busy, and on-time limits. A few now and then are normal; many mean
a crowded channel, or a speed too high for the limits.

At 868 MHz the EU region offers three speeds, made for these limits: **Fast** for an autopilot's full telemetry, **Long** for
distance, and **XLong**, with up to 500 mW, for the longest reach with little data, about a tenth of Long's: position,
battery and commands. A radio set to Fast or Long keeps it when you change to the EU; any other speed becomes Long, also the
XLong of a custom region, which is another one.

The SiK registers reflect it: `DUTY_CYCLE` reads 10 at XLong with EU, `LBT_RSSI` reads 1 with EU.

## What it is not

The EU region applies the rules as we understand them. It is not a certification and does not make a device
compliant: a reflashed device is no longer the product its maker had certified. Read the
[disclaimer](https://github.com/TetherLRS/TetherLRS#disclaimer-and-responsibility).
