# Stove Safety Monitor (simulator)

A React screen that shows how a stove monitor could decide when a burner is dangerous. **All the heat data is simulated.** I used it to try out the warning rules without heating a real stove.

## How it decides

Each burner is checked on three things: temperature, whether a pan is on it, and how long since anyone touched the controls.

| State | Rule |
|---|---|
| Danger | No pan and over 200 °C, or over 150 °C with no activity for 5 minutes |
| Boil-over risk | Pan on, between 95 and 115 °C |
| Warning | Over 120 °C with no activity for 2 minutes |
| Monitoring | Over 150 °C |
| Safe | Everything else |

The rules are checked from top to bottom, and the first match wins.

## What's on the screen

- A 10×10 heat map, like the picture from a small infrared sensor
- A panel for each of the four burners
- Five scenarios to try, such as an empty pan heating up or a stove left unattended

## Run it

`stove_safety_monitor.jsx` is a single React component. Add it to any React project and render it.

## Related

[HomeHalo](https://github.com/akisuda038/HomeHalo) is the hardware version of this idea.
