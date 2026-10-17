*Wi-Fi HaLow / 802.11ah: the long-range sub-GHz networks around you from their beacons (receive only, no decryption).*

| | |
|---|---|
| **Group** | [IoT & sensors](Modes#iot--sensors) |
| **Default frequency** | 863.5 MHz |
| **Default sample rate** | 4 Msps |
| **In the mode list** | IoT, sub-GHz |

Step-by-step: [[Tutorial-Wi-Fi-HaLow-802-11ah]]

## What Wi-Fi HaLow (802.11ah) is

Wi-Fi HaLow is IEEE 802.11ah, Wi-Fi in the sub-GHz bands (863 to 868 MHz in the EU, 902 to 928 MHz in the US). OnAir lists the networks from their open beacons, as a Wi-Fi list does.

## Frequencies and settings

Sub-GHz S1G channels of 1, 2 and 4 MHz: 863 - 868 MHz (EU) and 902 - 928 MHz (US), one channel at a time or scanning the region's channel list, 4 Msps (1 and 2 MHz channels also from 2.4 Msps, an RTL-SDR).

| Setting | Value |
|---|---|
| Start frequency | 863.5 MHz |
| Tuning range of the mode table | 863 to 928 MHz |
| Sample rate asked | 4 Msps |
| Lowest working rate | 2 Msps |
| Channel width | 4 MHz |

OnAir takes any frequency you type; the numbers above are the mode's starting point and the range its table describes. In the app the shortcut label is **IoT, sub-GHz**.

## What OnAir shows

A table of the networks around from their S1G beacons and probe responses: SSID (full, or resolved from the compressed SSID), BSSID and vendor, S1G channel and frequency, bandwidth, MCS, the security type the network announces (WPA2-PSK, WPA3-SAE, OWE, open: information only), beacon interval and level, plus a live frame log and a frames-per-second plot. The preamble (short training field) is detected at every width, the SIG field is read and checked, and BPSK 1/2 frames (how beacons are sent) are decoded and FCS-checked; frames at faster rates are only counted. **Legality: receive only.** OnAir never transmits, probes, associates or joins a network, and it does not decrypt anything or try keys; it reads what a network broadcasts openly, as a phone's Wi-Fi list does. Receiving is legal in most places but the rules differ: check them where you live. Written from the published standard and tested only on its own synthetic signal, no live 802.11ah recording yet.

The mode's own tab has these screens: **Networks**, **Frames**. The other tabs (Overview, Receiver, Scan, History) are described on the [Main window](Main-window) page.

## Tips and caveats

- Checked with generated signals and impairments; recordings of real signals welcome.
- Which radio: Usually yes for narrowband signals: an RTL-SDR tunes roughly 24 MHz to 1.7 GHz at up to about 2.4 Msps. Wide signals such as TV channels need a faster radio, and OnAir says next to the source what the selected radio can do.
- Try it without a radio: most modes include a built-in synthetic test signal, so you can open the screen and try the controls first.
- Receiving and the law: This mode is passive. It only receives, never connects, pairs or joins networks, and never decrypts payloads. Check the rules where you live. See [Legal](Legal).

## Related pages

- [All modes](Modes), [IoT & sensors](Modes#iot--sensors)
- [Supported radios](Supported-radios), [Troubleshooting](Troubleshooting), [FAQ](FAQ)
- More in IoT & sensors: [ISM sensors](Mode-ISM-sensors), [LoRaWAN](Mode-LoRaWAN), [Meshtastic](Mode-Meshtastic), [MeshCore](Mode-MeshCore), [Bluetooth LE](Mode-Bluetooth-LE), [Zigbee / 802.15.4](Mode-Zigbee-802-15-4), [ANT+ sensors](Mode-ANTplus-sensors), [DECT cordless phones](Mode-DECT-cordless-phones), [Wi-SUN FAN](Mode-Wi-SUN-FAN), [LoRa (raw)](Mode-LoRa-raw), [Wi-Fi networks](Mode-Wi-Fi-networks)
