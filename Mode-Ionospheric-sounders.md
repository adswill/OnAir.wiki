*Ionospheric sounders: chirp ionosondes and the ionogram they give.*

| | |
|---|---|
| **Group** | [Weather & science](Modes#weather--science) |
| **Default sample rate** | 20 Msps |
| **In the mode list** | Chirp sweeps, 0 - 30 MHz |

Step-by-step: [[Tutorial-Ionospheric-sounders]]

## What Ionospheric sounders is

Ionosondes are HF chirp transmitters that probe the ionosphere. Their sweeps are visible all over the shortwave bands.

## Frequencies and settings

No decoder: HF chirp ionosondes and oblique sounders sweeping 0 - 30 MHz (100, 125, 150, 200, 500 kHz/s).

| Setting | Value |
|---|---|
| Tuning range of the mode table | 0.1 to 40 MHz |
| Sample rate asked | 20 Msps |
| Lowest working rate | 250 ksps |
| Channel width | 20 MHz |

OnAir takes any frequency you type; the numbers above are the mode's starting point and the range its table describes. In the app the shortcut label is **Chirp sweeps, 0 - 30 MHz**.

## What OnAir shows

Sweeps found by dechirping, their rate, period and start offset; an ionogram of group range against frequency built from every sweep through the captured span (a HackRF at 20 Msps sees 18 MHz of it), the band coverage of a narrow radio, a timeline of sweeps, PNG / CSV export.

## Tips and caveats

- This is a tool for looking at the spectrum and recordings, not a decoder of one standard.
- Which radio: An RTL-SDR can receive HF only in direct-sampling mode, which OnAir offers in its radio settings; results depend on the antenna. SDRplay and Airspy HF+ radios are better suited.
- Try it without a radio: most modes include a built-in synthetic test signal, so you can open the screen and try the controls first.
- Receiving and the law: Receiving these signals is legal in most countries. OnAir is a receiver. See [Legal](Legal).

## Related pages

- [All modes](Modes), [Weather & science](Modes#weather--science)
- [Supported radios](Supported-radios), [Troubleshooting](Troubleshooting), [FAQ](FAQ)
- More in Weather & science: [HRPT / AHRPT](Mode-HRPT-AHRPT), [NOAA Weather Radio SAME](Mode-NOAA-Weather-Radio-SAME), [Radiosonde](Mode-Radiosonde), [Time signals](Mode-Time-signals), [Radio astronomy](Mode-Radio-astronomy)
