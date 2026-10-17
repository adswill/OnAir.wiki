*DSC: digital selective calling between ships and coast stations.*

| | |
|---|---|
| **Group** | [Maritime](Modes#maritime) |
| **Default frequency** | 2.1875 MHz |
| **Default sample rate** | 2 Msps |
| **In the mode list** | Ship calls, 2187.5 kHz |

Step-by-step: [[Tutorial-DSC]]

## What DSC is

Digital Selective Calling is the maritime distress and calling system on VHF and HF: a short digital burst that alerts and addresses ships and coast stations.

## Frequencies and settings

NAVTEX, DSC, weather fax.

| Setting | Value |
|---|---|
| Start frequency | 2.1875 MHz |
| Tuning range of the mode table | 0.1 to 174 MHz |
| Sample rate asked | 2 Msps |
| Lowest working rate | 250 ksps |
| Channel width | 10 kHz |

OnAir takes any frequency you type; the numbers above are the mode's starting point and the range its table describes. In the app the shortcut label is **Ship calls, 2187.5 kHz**.

## What OnAir shows

Safety messages, distress and calling, fax pictures.

The mode's own tab has these screens: **DSC**, **Tuning**. The other tabs (Overview, Receiver, Scan, History) are described on the [Main window](Main-window) page.

## Tips and caveats

- Checked with generated signals and impairments; recordings of real signals welcome.
- Which radio: An RTL-SDR can receive HF only in direct-sampling mode, which OnAir offers in its radio settings; results depend on the antenna. SDRplay and Airspy HF+ radios are better suited.
- Try it without a radio: most modes include a built-in synthetic test signal, so you can open the screen and try the controls first.
- Receiving and the law: Receiving ship and coast-station broadcasts is legal in many countries, with limits on using or passing on private traffic. OnAir is a receiver. Check the rules where you live. See [Legal](Legal).

## Related pages

- [All modes](Modes), [Maritime](Modes#maritime)
- [Supported radios](Supported-radios), [Troubleshooting](Troubleshooting), [FAQ](FAQ)
- More in Maritime: [AIS](Mode-AIS), [VDES](Mode-VDES), [NAVTEX](Mode-NAVTEX), [Weather fax](Mode-Weather-fax)
