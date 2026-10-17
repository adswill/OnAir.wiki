*ILS: left / right of the runway centreline and above / below the glide path.*

| | |
|---|---|
| **Group** | [Aviation](Modes#aviation) |
| **Default frequency** | 110.3 MHz |
| **Default sample rate** | 2 Msps |
| **In the mode list** | Localizer and glide slope |

Step-by-step: [[Tutorial-ILS]]

## What ILS is

The Instrument Landing System guides aircraft down to the runway with a localizer, a glide slope and marker beacons.

## Frequencies and settings

Approach guidance, 75 / 108 - 112 / 329 - 335 MHz.

| Setting | Value |
|---|---|
| Start frequency | 110.3 MHz |
| Tuning range of the mode table | 74 to 336 MHz |
| Sample rate asked | 2 Msps |
| Lowest working rate | 100 ksps |
| Channel width | 50 kHz |

OnAir takes any frequency you type; the numbers above are the mode's starting point and the range its table describes. In the app the shortcut label is **Localizer and glide slope**.

## What OnAir shows

Localizer and glide slope needles (DDM), marker beacons, identification.

The mode's own tab has these screens: **Approach**, **Stations**. The other tabs (Overview, Receiver, Scan, History) are described on the [Main window](Main-window) page.

## Tips and caveats

- Checked with generated signals and impairments; recordings of real signals welcome.
- Which radio: Usually yes for narrowband signals: an RTL-SDR tunes roughly 24 MHz to 1.7 GHz at up to about 2.4 Msps. Wide signals such as TV channels need a faster radio, and OnAir says next to the source what the selected radio can do.
- Try it without a radio: most modes include a built-in synthetic test signal, so you can open the screen and try the controls first.
- Receiving and the law: Receiving aircraft broadcasts is legal in many countries, but some restrict listening to or using what you hear. OnAir is a receiver. Check the rules where you live. See [Legal](Legal).

## Related pages

- [All modes](Modes), [Aviation](Modes#aviation)
- [Supported radios](Supported-radios), [Troubleshooting](Troubleshooting), [FAQ](FAQ)
- More in Aviation: [ADS-B](Mode-ADS-B), [Mode S uplink](Mode-Mode-S-uplink), [ACARS](Mode-ACARS), [VDL2](Mode-VDL2), [VDL4](Mode-VDL4), [HFDL](Mode-HFDL), [Airband](Mode-Airband), [VOR](Mode-VOR), [NDB](Mode-NDB), [Drone Remote ID](Mode-Drone-Remote-ID), [UAT](Mode-UAT), [FLARM](Mode-FLARM), [DJI drones](Mode-DJI-drones)
