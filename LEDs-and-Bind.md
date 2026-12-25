# LEDs and Bind

## The LED

One rule on every board:

| LED | Meaning |
|---|---|
| slow blink | looking for the other radio |
| steady | connected |
| fast blink | binding |

Colour LEDs are green, blue while binding, and red only for faults.

## Bind phrase and binding

Radios with the **same bind phrase** and the same band and mode connect by themselves: that is the normal way, and the
tool writes the bind phrase into the radio when flashing (see [[Getting Started]]). With a link key written with
it, the encryption works without binding too, and with several receivers the slot goes in the same way.

**Binding** is for when they do not share their settings, or for the encryption key of [[Privacy|Advanced Use]]: the
ground radio sends the link settings (bind phrase, mode, band and the rest of the Common parameters) to the receiver,
which keeps them.

1. Put the receiver into bind: hold its button for more than 4 seconds. The LED blinks fast. A receiver with an STM32
   (Matek, FrSky R9, E77, Wio-E5) can do without the button: give it power three times for less than 2 seconds each, and
   the fourth time it starts binding.
2. Start binding on the ground radio: `bind` on its [[Command Line]], **Bind** in the actions of a
   [[Tx module screen|Tx Module Screens]], or holding its button for more than 4 seconds.
3. When they are bound, both restart and connect.

With Privacy the two radios also agree on a key while they bind. Listening to them does not give it away; the bind phrase
and the other settings do go over the air in plain text.
