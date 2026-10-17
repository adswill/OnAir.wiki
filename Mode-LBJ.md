*LBJ: railway train warning broadcasts (821 MHz).*

| | |
|---|---|
| **Group** | [Cellular & rail](Modes#cellular--rail) |
| **Default sample rate** | 960 ksps |
| **In the mode list** | Train warning, 821 MHz |

Step-by-step: [[Tutorial-LBJ]]

## What LBJ is

LBJ is the Chinese railway train broadcast: FM on a UHF warning channel (about 821.2375 MHz) carrying 1200 bit/s FSK frames with a train number, a kilometre marker and locomotive data.

## Frequencies and settings

| Setting | Value |
|---|---|
| Tuning range of the mode table | 821 to 821.5 MHz |
| Sample rate asked | 960 ksps |
| Lowest working rate | 256 ksps |
| Channel width | 35 kHz |

OnAir takes any frequency you type; the numbers above are the mode's starting point and the range its table describes. In the app the shortcut label is **Train warning, 821 MHz**.

## What OnAir shows

LBJ (Chinese railway train proximity warning) on about 821.2375 MHz: FM voice channel with 1200 bit/s FSK data for train number, kilometre marker, locomotive ID, direction and speed (receive only).

## Tips and caveats

- Checked with generated signals and impairments; recordings of real signals welcome.
- Which radio: Probably not: an RTL-SDR tunes up to about 1.7 GHz. A HackRF (1 MHz to 6 GHz) or another wideband radio is the usual choice for this frequency range.
- Try it without a radio: most modes include a built-in synthetic test signal, so you can open the screen and try the controls first.
- Receiving and the law: OnAir only reads the public broadcast information of cells and base stations, and does not decrypt or follow any user traffic. Check the rules where you live. See [Legal](Legal).

## Related pages

- [All modes](Modes), [Cellular & rail](Modes#cellular--rail)
- [Supported radios](Supported-radios), [Troubleshooting](Troubleshooting), [FAQ](FAQ)
- More in Cellular & rail: [Cell towers](Mode-Cell-towers), [5G NR cells](Mode-5G-NR-cells), [NB-IoT cells](Mode-NB-IoT-cells), [GSM-R](Mode-GSM-R)
