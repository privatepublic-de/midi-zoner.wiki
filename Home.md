# midi-zoner Manual

-- work in progress --

## Application window

![A midi-zoner session with three zones](images/session-3-zones.png)

The midi-zoner application window consists of two main areas the "configuration bar" on the top and several "zones" underneath.
Each zone is distributing MIDI events to a specific output device and channel. A zone can be configured with note ranges (e.g. C3-C5) and event filters. And each zone can have an arpeggiator playing the notes in configurable order, speed and rhythms.

## Configuration Bar

![Configuration bar](images/configuration-bar.png)

The configuration bar is always on top of the window.

- `In:` Select the MIDI input device and input channel. Messages from this device and channel are distributed to all zones.
- `Clock:` midi-zoner's arpeggiators need a clock signal to synchronize to. Select the MIDI device which is providing MIDI clock and start/stop messages.

  If you don't have an external device providing clock signals `Clock` can be set to "INTERNAL". Then midi-zoner will generate clock signals with the given `BPM` (Beats per minute). `Start` starts the internal clock generation and the arpeggiators. If you want to send this clock and start/stop signals to the MIDI output devices of each zone check the `Send clock` option. The "BPM", "Start" and "Send clock" controls are disabled if an external Clock device is selected.

On the left- and right-hand side of the configutation bar are several tool buttons:

- `R` sets all zones to "Receive MIDI on"
- `S` turns off "Solo" mode of all zones
- `H` tuns off arpeggiator Hold in all zones
- ![Palette](images/icon-palette.png) the palette button shuffles the background color of each zone
- `Panic` sends "All notes off" MIDI messages to all to all MIDI output devices. Use this if you experience 'hanging notes'.
