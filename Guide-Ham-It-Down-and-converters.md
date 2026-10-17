# Guide: Ham It Down and frequency converters

**What it is.** A converter shifts a band the radio cannot tune into one it can. An **up-converter** (Ham It Up, SpyVerter) moves HF up into the range of an RTL-SDR. A **down-converter** (Ham It Down) or an **LNB** moves microwave signals down. OnAir knows the oscillator (LO) of the common ones, so you keep typing the frequency at the antenna and OnAir tunes the radio to the right place.

## Presets

In **Radio settings > Converter (up-converter / LNB)** choose a preset:

| Preset | LO | How the radio sees the signal |
|---|---|---|
| None | none | the radio tunes the real frequency |
| Ham It Up / Ham It Up Plus (125 MHz up) | 125 MHz | radio = RF + 125 MHz; has a ppm field |
| **Ham It Down (1500 MHz down)** | 1500 MHz | radio = RF - 1500 MHz; has a ppm field |
| SpyVerter (120 MHz up) | 120 MHz | radio = RF + 120 MHz |
| QO-100 LNB (9750 MHz) | 9750 MHz | radio = RF - 9750 MHz |
| Bullseye TCXO LNB (9750 MHz, ppm) | 9750 MHz | with ppm correction |
| Ku universal LNB, low band (9750 MHz) | 9750 MHz | with ppm |
| Ku universal LNB, high band (10600 MHz) | 10600 MHz | with ppm |
| Custom | your LO | up, down with LO below, or down with LO above (mirrored) |

## Ham It Down step by step

Ham It Down is a 1500 MHz down-converter for about 1.5 to 3 GHz: the 2.4 GHz and 2.3 / 3.4 GHz bands. Below 1500 MHz it is not supported.

1. Connect the antenna to the converter and the converter's output to the radio. Power it as its manual says. Never switch the radio's bias-tee on unless the converter is meant to be powered that way.
2. Open **Radio settings** and pick **Ham It Down (1500 MHz down)** in the converter list.
3. Type the frequency at the antenna in the tuner, for example a frequency in the 2.4 GHz band. OnAir shows "antenna x MHz -> LO 1500 -> radio y MHz" so you can see what the radio was told to tune.
4. If the spectrum looks mirrored (a signal that should move up moves down), tick **Mirror the spectrum (swap I and Q)**.
5. If the converter's oscillator is off, enter **LO correction (ppm)**: how far it runs fast (positive) or slow. The LO used is LO x (1 + ppm / 1e6). At 1500 MHz, 1 ppm is 1.5 kHz.

Your radio must itself reach the converted range: with Ham It Down the radio sees RF minus 1500 MHz, so 2.4 GHz appears at 900 MHz, which an RTL-SDR can tune. An out-of-range message ("This frequency is not reachable through the converter") appears otherwise.

## Custom converters

1. Choose **Custom**.
2. Enter **LO (MHz)** and the direction: **Up: radio = RF + LO**, **Down, LO below: radio = RF - LO**, or **Down, LO above: radio = LO - RF (mirrored)**. "Set the LO above 0 MHz" is shown if you leave it at 0.

## Other settings in the same section

- **Show and tune the frequency at the antenna while the radio is tuned to what the converter outputs** is the point of the whole setting: the tuner, the frequency database and band plans all work in antenna frequencies.
- A **level offset** field converts dBFS to dBm for this radio when the spectrum shows dBm: feed a known signal and set the difference.

## QO-100

The Frequency database lists the QO-100 narrow-band downlink around 10489.5 MHz. With the **QO-100 LNB (9750 MHz)** preset, the radio sees about 739.5 MHz.

## Troubleshooting

- **The signal appears at the wrong place:** wrong LO or direction; check the preset and the mirror option.
- **Frequency drifts:** the converter oscillator is not stable; use a TCXO converter and the ppm field.
- **Strange images:** overload from the converter's output; lower the gain.
- **Nothing at all:** a bias-tee short can damage radios; see the warning in the bias-tee tooltip before enabling it.

## Related

[Frequency database](Guide-Frequency-database) | [Clock sources](Guide-Clock-sources) | [Supported radios](Supported-radios) | [Troubleshooting](Troubleshooting)
