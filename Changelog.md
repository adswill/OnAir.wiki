*What changed in each release. Older releases are on the [releases page](https://github.com/adswill/OnAir/releases).*

## Upcoming in 0.2.7

Work in progress on the 0.2.7 branch; not released yet. The list may change.

### New and improved

- Wi-Fi: OFDM receiver with 2.4, 5 and 6 GHz channel plans, element parsers and a scan screen
- Wi-Fi HaLow (802.11ah): 1, 2, 4, 8 and 16 MHz PHY, MCS 0 to 10, regional channel plans, region / channel / receive-width pickers and statistics
- Network radios: SDR++ server support; a Pluto added by IP no longer crashes without libiio (#171)
- Map: aircraft info card with photo, icons by aircraft type, search, a demo mode and a mobile layout; a question about the map server is asked at every start unless you chose not to be asked again
- Audio: a perceptual volume taper and loud audio levelled to -23 dBFS with a soft limiter
- Windows: save and open files in folders with accents (UTF-8 paths from the file dialogs) (#168)
- Discord bot: /map and /stats slash commands

### Fixes

- VDL Mode 4: a crash and a CPU spin at 2 and 4 Msps (RSP1B report)

### Under the hood

- Folder layout: core/src, core/include/dect2, app and tests are sorted into topical and per-mode folders (see [Code map](Code-map))
- Rust protocol layers for ADS-B, ACARS, POCSAG / FLEX, SAME and AX.25 / APRS; the Rust workspace has 27 crates
- Shared helpers for CRC, bits, endian, strings and time replace per-mode copies; big files split into focused ones
- bench_modes: a CPU-cost benchmark of every mode, with a 0.2.7 baseline for the optimisation work

## 0.2.6

*2026-10-16*

An Android app (receive only), Hamlib rig control and rotators, new radios and around a dozen new modes (111 in all), a real-time map, DRM data services, TV teletext and subtitles, and fixes from your reports. mbelib is no longer built in, and test signals can be transmitted into a dummy load.

### New modes

- NDB: long-wave non-directional beacons with their Morse identification
- Elektro-L: HRIT / LRIT images and GGAK space-weather telemetry
- TETRAPOL network information
- LBJ: railway train warning receiver, a first version that is not decoding real signals yet (#153)
- ANT+ sensors: heart rate, bike power, speed and cadence broadcasts
- DECT cordless phones: base stations from their beacons, system information and a burst log (#94)

### New features

- Multi-channel TV: decode two or three adjacent DVB-T / T2 channels from one wide capture; twelve more modes can run as the second decoder
- General receiver: up to four channels from one capture, draggable on the spectrum, per-channel recording, one WAV per transmission, MP3 and FLAC recording, audio high-pass, low-pass and notch
- Remote-control HTTP / WebSocket API (off by default) and a gain optimiser that sweeps for the best quality without overloading the converter
- Spectrum and waterfall: colour maps (including Cividis), pause and scroll-back, averaging, max hold, peak markers, dBm, a decoder counter and a Reset spectrum command (#142)
- TV: record a service to a file, pause and live buffer; your own channel logos on the service cards
- Interface: Light and High contrast themes, your own accent colour, Clear all in the top bar, a folded Tools section, frequency changes by scroll wheel and hold-to-repeat arrows, and receiver modes that switch without pressing Stop and Start
- Languages: Portuguese (Brazil) and Hungarian added; Japanese, Polish, Dutch, Italian and Russian registered; 282 more texts translated
- Maps: offline MBTiles, a receiver-range plot on the ADS-B and AIS maps, and a satellite pass planner with an editable list of TLE sources and a Keplerpass download
- Meteor-M LRPT: contrast stretch, thermal colours, brighten and auto-save; Doppler tracking of the carrier
- Radiosondes: LMS6-1680 MHz decoding and a landing prediction on the map
- Mesh: a Telemetry tab, Save results (CSV, JSON, KML, GPX), a text report, an ANZ 915 band plan and MeshCore regional presets from meshcore.nz
- FM: a Saved Stations library, a band scan from 87.0 MHz or a custom range (#135), a full RDS scan option and a Mono switch for weak stations
- Optional WSPR spot upload to wsprnet.org; bookmarks with colours and CSV export / import
- Save bug report: one zip with diagnostics, log and crash report
- Hamlib rig control (CAT) and an antenna rotator; a sound card as an input

### Radios

- Fobos SDR: native driver (agile firmware)
- RX888 MkII: native USB 3 driver that loads the FX3 firmware into RAM
- Red Pitaya as a network radio; Share my radio (an rtl_tcp server); bigger rtl_tcp buffers and rates above 2.56 Msps
- Pluto+: a Link setting (Auto, USB, Ethernet) lifts the USB rate cap (#96); the sample buffer is sized by rate on network radios (#114)
- RTL-SDR Blog V4: HF works on macOS with the bundled Blog librtlsdr
- A help card when an SDRplay RSP is plugged in but the SDRplay API is not installed
- SoapyRemote: a 5 s network timeout so slow servers list their radios (#84); faster SpyServer startup
- Every radio and mode takes the frequency as typed; driver limits are notes only

### Decoders

- DVB-S2X: VL-SNR frames and more roll-offs; a polarisation warning on DVB-S / S2
- DTMB: LDPC on the GPU (Metal) with a CPU / GPU / Auto choice, and a faster sample path (#39, #88)
- ATSC 3.0: optional AC-4 audio through libavcodec, and a fix for the bootstrap search (#100)
- DVB-T2: HEM transport streams with MIS and a single ISI (#101)
- DMR voice through an AMBE+2 vocoder, one decoder per slot (unverified on real recordings); codec2 1.2.0 comes with OnAir for M17 and FreeDV
- QO-100: a DATV carrier decoded with DVB-S / S2 as the second mode; automatic frequency correction can be switched off
- CDR: better lock stability and DRA+ playback (#138); HFDL: channels placed from the frequency you enter; FLEX: lock on a bad frame information word

### Fixes

- NB-IoT and HaLow no longer crash at start (#143)
- Airband and packet settings persist (#148, #140); the mode list grouping is fixed
- Airspy HF+: Stop works on Windows; the CDR accepts its 912 ksps rate
- ADS-B radar fullscreen click; CHU removed from Time signals (#118, #150)
- Hamlib builds on Ubuntu 22.04

### Android app

- OnAir-0.2.6-android.apk: arm64-v8a, Android 9 or newer, receive only
- Sources: rtl_tcp, SpyServer, IQ files and a built-in test signal per mode; per-mode results, FM with RDS, and an OpenStreetMap map after you agree
- Not yet: images, TV video and sound, vocoder voice, direct USB radios

### Changed

- mbelib is no longer built in (patented AMBE / IMBE): DMR, P25, NXDN, dPMR and D-STAR voice is silent until you install it yourself, see docs/CODECS.md. Calls, IDs and data still work
- The highest tuning frequency is now 1000 GHz

### Transmit

- Test signals for a set of modes can be sent into a dummy load, see docs/TRANSMIT.md
- No frequency or power limit is applied; you are responsible for lawful use

### Known limits

- HFDL decoding of real recordings is not fixed yet (#66)
- Android: no images, TV video or vocoder voice yet, arm64 only

### Thanks

- OM5NA (Fobos SDR driver), drelectro (RFNM, Wi-SUN FAN, MeshCore ANZ), F5OEO (ATSC 3.0), andriux26 (SpyServer, Windows packaging), Sebastian Buchweitz (Docker web GUI), ffishman (Mesh, FM scan, Portuguese review), Rodrigo Gressler and Marcelo PU2SWX (Brazilian Portuguese), A2ureIm4la (FM Saved Stations), ZiYuan Yang, and everyone who reported bugs and sent recordings

[Release notes on GitHub](https://github.com/adswill/OnAir/releases/tag/v0.2.6)

## 0.2.5

*2026-10-13*

New modes, whole-span decoding, several receivers at once, a signal workbench, and fixes from your reports. Thanks to everyone who tested and sent recordings, and to F5OEO for the ISDB-T work.

### New modes

- Plain LoRa: raw LoRa point-to-point packets (not LoRaWAN), SF7 to SF12, explicit and implicit headers (#20)
- NOAA Weather Radio SAME: the EAS alert bursts on the seven US and Canadian weather channels, with the event, areas, timing and station, and the 1050 Hz alert tone
- Datawell Waverider buoys: HXV (2FSK) buoys decode to heave and displacement, sea state, water temperature and position; HVA (4MFSK) shows measurements only
- Multitone paging: a detector that shows tones, baud and raw words (the message layout is not public)
- CODAR HF ocean radar: sweeps, stations and the keyed identification
- Time stations: BPC, HLA and the coded BPM signal, able to set the computer clock
- WSJT modes: JT65, JT9, Q65, FST4 / FST4W and MSK144
- fldigi keyboard modes: Olivia, Contestia, MFSK, THOR, DominoEX and Hell
- NB-IoT cells and Wi-Fi HaLow (802.11ah) network discovery
- Signal workbench: open a WAV, MP3, raw IQ or SigMF recording, measure, try demodulators and read the recovered bits

### New features

- Whole span: the narrowband HF modes and the digital voice modes can decode every signal in the visible span
- Multi-SDR: several receivers at once, each with its own radio and mode
- Interface: a clearer top bar, a text size setting, resizable panels; spectrum range keys (#91); converter presets
- Export as ADIF, KML, GPX, CSV and JSON; full-resolution CSV of the spectrum analyser on a timer (#85); ADS-B in metric units (#85)
- DAB: save the audio stream; station logos (#45). DVB-S / DVB-S2: a faster symbol path and a CPU / GPU / Auto compute setting
- ISDB-T decodes real transmissions, with error correction on its own thread (F5OEO)
- Time and clock: a GNSS clock tab, computer-clock sync from GNSS or a time station, and an optional NTP server on this computer
- SigMF and WAV IQ files open as a source; the mouse wheel adjusts sliders; SoapyRemote lists the radios a server offers (#84)
- The signal sample library at files.on-air.dev: upload your recordings, tagged by mode

### Fixes

- Windows and Intel Macs run on any x86-64 CPU; AVX2 is used when the CPU has it (#74)
- Airspy HF+: no crash on Stop (#78)
- Meteor-M LRPT: real frames now pass Reed-Solomon (#79)
- The fullscreen pop-out stays up when another window is clicked (#71)
- AIS: noise is no longer accepted as ships (#87)

[Release notes on GitHub](https://github.com/adswill/OnAir/releases/tag/v0.2.5)

## Older releases

0.2.4 and earlier: see the [releases page](https://github.com/adswill/OnAir/releases) and the [changelog on the website](https://on-air.dev/changelog/).
