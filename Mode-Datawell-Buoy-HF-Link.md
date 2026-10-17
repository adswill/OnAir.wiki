*Datawell Buoy HF Link: wave heights, periods and spectra from wave buoys on HF (receive only).*

| | |
|---|---|
| **Group** | [HF utility](Modes#hf-utility) |
| **Default frequency** | 30.475 MHz |
| **Default sample rate** | 250 ksps |
| **In the mode list** | Wave buoys, HF |

Step-by-step: [[Tutorial-Datawell-Buoy-HF-Link]]

## What Datawell Buoy HF Link is

Datawell Waverider wave buoys send their measurements to a shore receiver on HF (25.5 to 35.5 MHz, up to 45 MHz on request) as FSK.

## Frequencies and settings

Wave-buoy telemetry channels, 25.5 - 35.5 MHz (45 MHz on request), the listed channels as presets, 250 ksps.

| Setting | Value |
|---|---|
| Start frequency | 30.475 MHz |
| Tuning range of the mode table | 25.5 to 45 MHz |
| Sample rate asked | 250 ksps |
| Lowest working rate | 24 ksps |
| Channel width | 250 kHz |

OnAir takes any frequency you type; the numbers above are the mode's starting point and the range its table describes. In the app the shortcut label is **Wave buoys, HF**.

## What OnAir shows

The 2FSK (HXV) format of the DWR-MkIII, DWR-G and WR-SG buoys, 81.92 bit/s, decoded from Datawell's published reference manual: displacements, wave height and period, water temperature, GPS position, directional spectrum, with the BCH parity repairing up to 2 bit errors per vector (the parity code was found from a real recording, not published). The 4FSK (HVA) format of the DWR4 is not public: tones and bit-stream measurements only. Checked on the sigidwiki sample recordings and on synthetic signals built from the documented layout. Receive only.

The mode's own tab has these screens: **Link**, **Waves**, **Sea state**, **Frames**, **Notes**. The other tabs (Overview, Receiver, Scan, History) are described on the [Main window](Main-window) page.

## Tips and caveats

- The HXV (2FSK) format is checked on real recordings from the sigidwiki sample files; the HVA (4FSK) format shows measurements only.
- Which radio: Usually yes for narrowband signals: an RTL-SDR tunes roughly 24 MHz to 1.7 GHz at up to about 2.4 Msps. Wide signals such as TV channels need a faster radio, and OnAir says next to the source what the selected radio can do.
- Try it without a radio: most modes include a built-in synthetic test signal, so you can open the screen and try the controls first.
- Receiving and the law: Some HF utility traffic belongs to governments or the military. Receiving is legal in many countries, but rules differ. Check them where you live. See [Legal](Legal).

## Related pages

- [All modes](Modes), [HF utility](Modes#hf-utility)
- [Supported radios](Supported-radios), [Troubleshooting](Troubleshooting), [FAQ](FAQ)
- More in HF utility: [CODAR / HF ocean radar](Mode-CODAR-HF-ocean-radar), [HF ALE](Mode-HF-ALE), [HF beacons](Mode-HF-beacons)
