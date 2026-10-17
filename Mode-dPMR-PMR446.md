*DPMR: own and called IDs, colour codes, status and short messages, PMR446 channel scan.*

| | |
|---|---|
| **Group** | [Two-way radio](Modes#two-way-radio) |
| **Default frequency** | 446.103125 MHz |
| **Default sample rate** | 2 Msps |
| **In the mode list** | Digital voice, 6.25 kHz |

Step-by-step: [[Tutorial-dPMR-PMR446]]

## What dPMR / PMR446 is

dPMR and PMR446 are licence-free digital and analogue handheld radio services in Europe, 16 channels near 446 MHz.

## Frequencies and settings

Digital two-way radio (ETSI TS 102 490), 6.25 kHz, PMR446 channels 1 to 16.

| Setting | Value |
|---|---|
| Start frequency | 446.103125 MHz |
| Tuning range of the mode table | 30 to 1000 MHz |
| Sample rate asked | 2 Msps |
| Lowest working rate | 250 ksps |
| Channel width | 6.25 kHz |

OnAir takes any frequency you type; the numbers above are the mode's starting point and the range its table describes. In the app the shortcut label is **Digital voice, 6.25 kHz**.

## What OnAir shows

Call log with own and called IDs and colour codes, status and short messages, packet data, scan of all 16 PMR446 channels, voice through your mbelib.

The mode's own tab has these screens: **Now**, **Calls**, **Messages**. The other tabs (Overview, Receiver, Scan, History) are described on the [Main window](Main-window) page.

## Tips and caveats

- Checked with generated signals and impairments; recordings of real signals welcome.
- Voice needs **mbelib**, which is not included in OnAir (see below).
- Which radio: Usually yes for narrowband signals: an RTL-SDR tunes roughly 24 MHz to 1.7 GHz at up to about 2.4 Msps. Wide signals such as TV channels need a faster radio, and OnAir says next to the source what the selected radio can do.
- Try it without a radio: most modes include a built-in synthetic test signal, so you can open the screen and try the controls first.
- Receiving and the law: In many countries it is illegal to intercept or disclose private radio communications. OnAir is a receiver: encrypted calls show up only as encrypted and are never decrypted, and voice needs a library you install yourself. Follow the law where you live. See [Legal](Legal).

## Voice needs mbelib (not included)

**mbelib is not included in OnAir and must be installed by you.** The AMBE / IMBE vocoders are patented in some countries; check your local law first. Calls, IDs and data are shown without it; the voice stays silent until you:

1. Build mbelib from [github.com/lwvmobile/mbelib](https://github.com/lwvmobile/mbelib) as a shared library (Linux: `sudo apt install git cmake build-essential`, `git clone https://github.com/lwvmobile/mbelib`, then `mkdir build && cd build && cmake .. && make && sudo make install && sudo ldconfig`; macOS: `brew install cmake git` and the same; Windows: MSYS2 with `-DBUILD_SHARED_LIBS=ON`).
2. Copy it into the OnAir codecs folder (`libmbe.dylib`, `libmbe.so` or `libmbe.dll`). The **?** next to the sound has an **Open codecs folder** button.
3. Press **Look again** (no restart needed).

Steps for every system are on the [Voice codecs](Voice-codecs) page. OnAir never decrypts: encrypted calls show up only as encrypted.

## Related pages

- [Voice codecs](Voice-codecs)
- [All modes](Modes), [Two-way radio](Modes#two-way-radio)
- [Supported radios](Supported-radios), [Troubleshooting](Troubleshooting), [FAQ](FAQ)
- More in Two-way radio: [DMR](Mode-DMR), [NXDN](Mode-NXDN), [P25](Mode-P25), [TETRA](Mode-TETRA), [TETRAPOL](Mode-TETRAPOL)
