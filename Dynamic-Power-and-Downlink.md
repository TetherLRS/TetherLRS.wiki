# Dynamic Power and Downlink

## Dynamic power

With **Dyn Power** on (the default), each radio sets its own power from what the other one reports about its frames:
their signal over the receiver sensitivity of the mode, and the link quality. **Tx Power** and **Rx Power** are then
the ceiling, which the region may lower further.

- **Up fast**: a weak or lost link puts the power back to the ceiling at once; a weakish one climbs a step every 250 ms.
- **Down slow**: a strong link comes down a step after 2 s of staying strong, and only if the margin left is still
  comfortable.
- If a step down has to be undone within 10 s, the next step down waits twice as long (up to 32 s), so the power does
  not go up and down every few seconds.

The **Link** page and the [[Tx Module Screens]] show the power each radio uses right now.

## Downlink off

With **Tx Downlink** = off, the receiver stays silent: it receives, but does not transmit. Data then goes one way
only, from the ground: RTK corrections, commands, missions sent blind.

- The ground radio no longer hears the receiver: no telemetry, no link statistics from it, and the
  ground radio cannot read or change the receiver's own settings until the downlink is back on.
- What both radios have in common (the speed, the band, Tx Downlink itself) still reaches the receiver when you save it: the
  ground radio says it several times, as nobody answers. A receiver that was off or out of reach just then needs a bind.
- With [[Privacy|Advanced Use]] on, the ground radio counts its sessions, because a silent receiver cannot ask whether one
  is new. After a factory reset of the ground radio, bind again.
- Use it where nothing on board may transmit, or to find out whether the receiver disturbs something on board.

A single receiver can also be silent on its own: **Rx Downlink** = off, set on that receiver. The ground radio keeps
talking to the other receiver bound to it, so two receivers hear one ground radio: see [[Advanced Use]].

## A transmitter can disturb what is beside it

On the bench, a 500 mW receiver antenna next to the servo leads made the ailerons jitter; at 250 mW, or with the
ground radio at 1 W, they were still. Check every installation on the ground, at the highest power it will use in the
air: lower the ceiling (**Rx Power**), move the antenna away from servo and sensor wiring, or both.
