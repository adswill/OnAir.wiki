# Guide: Record audio and Monitor audio

**What they are.** Two tools in the diagnostics strip, next to **Record IQ**.

- **Record audio** saves the sound you hear to a file, from any mode that plays sound.
- **Monitor audio** lets you hear the tuned channel in any mode, including modes that have no sound of their own, so you can recognise a signal by ear.

## Record audio

1. Start the receiver. The **Record audio** button (with a red dot) is disabled until the radio runs ("Start the radio first").
2. Choose the format in the small drop-down: **WAV** (16-bit, large), **FLAC** (lossless, about half the size) or **MP3** (small; needs the LAME library `libmp3lame`, otherwise the entry is greyed with a tooltip). FM stereo is kept as stereo.
3. Press **Record audio**. The button becomes a red **Stop** with the elapsed seconds and size.
4. Press **Stop**. A line in the log says how long the recording is and where it went; **Show recording** opens the folder.

Files go to the `recordings` folder of the data folder (see [Settings and files](Settings-and-files)), named from the mode, frequency and time. The recording is taken in the audio output before the volume slider, so the level does not depend on the volume.

Switches:

- **Only audio** records only while there is sound, like a squelch. See [Audio recording gating](Guide-Audio-recording-gating).
- **Split** (with Only audio): one file per transmission, a new file after 3 s of silence.
- **Keep going**: by default a recording stops when you change the mode or retune. With **Keep going** it continues.

If the disk is too slow, the log says "the disk was too slow: some audio is missing from the recording".

## Monitor audio

1. Tick **Monitor audio**.
2. Choose the demodulator: **Auto** (USB below 30 MHz, narrow FM above), USB, LSB, NFM or AM.
3. Set the volume slider and, if needed, the fine tuning in Hz (an SSB signal is heard 1 to 2 kHz above or below its carrier).
4. The level in dB shows next to it. The monitor stays silent while the mode plays its own sound; it then shows "(the mode plays)".

### The Audio... pop-up

- **Output 1** and an optional **Output 2** (for example a virtual audio cable feeding fldigi or WSJT-X), each with a device list ("System default" or a named device) and a volume for the second.
- **Delay (ms)**: audio queued before playback. Lower is quicker; higher survives a busy computer.
- **Stay silent while the mode plays**.
- **Network audio stream**: sends the monitor audio to a local TCP port (16-bit stereo, 48 kHz). With **WAV header** a plain WAV player can open it; otherwise use for example `ffplay -f s16le -ar 48000 -ac 2 tcp://127.0.0.1:PORT`. **Allow other computers** opens the port to the network; anyone who can reach the port can listen, so leave it off unless you need it. The pop-up shows the number of listeners.

## Troubleshooting

- **No sound from Monitor audio:** the mode may be playing its own sound (the monitor yields); untick **Stay silent while the mode plays** if you want both.
- **Crackling:** raise **Delay (ms)**, close other programs, or lower the sample rate.
- **MP3 unavailable:** the LAME library is not installed; use FLAC.
- **Recording stops by itself:** you changed the mode or frequency and **Keep going** is off.

## Legal note

Recording audio you can receive is subject to local law: private two-way radio, telephony and some services are protected in many countries. See [Legal](Legal).

## Related

[Audio recording gating](Guide-Audio-recording-gating) | [Neural noise remover](Guide-Neural-noise-remover) | [Record IQ](Tutorial-Record-IQ-then-the-Signal-workbench) | [Troubleshooting](Troubleshooting)
