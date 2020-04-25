# midi-zoner Manual

-- work in progress --

## Application window

![A midi-zoner session with three zones](images/session-3-zones.png)

The midi-zoner application window consists of two main areas the "configuration bar" on the top and several "zones" underneath.
Each zone is distributing MIDI events to a specific output device and channel. A zone can be configured with note ranges (e.g. C3-C5) and event filters. And each zone can have an arpeggiator playing the notes in configurable order, speed and rhythms.

## Configuration Bar

![Configuration bar](images/configuration-bar.png)

The configuration bar is always on top of the window.

- `In:` – Select the MIDI input device and input channel. Messages from this device and channel are distributed to all zones.
- `Clock:` – midi-zoner's arpeggiators need a clock signal to synchronize to. Select the MIDI device which is providing MIDI clock and start/stop messages.

  If you don't have an external device providing clock signals `Clock` can be set to "INTERNAL". Then midi-zoner will generate clock signals with the given `BPM` (Beats per minute). `Start` starts the internal clock generation and the arpeggiators. If you want to send this clock and start/stop signals to the MIDI output devices of each zone, check the `Send clock` option. The "BPM", "Start" and "Send clock" controls are disabled if an external `Clock` device is selected.

On the left- and right-hand side of the configutation bar are several tool buttons:

- `R` – sets all zones to "Receive MIDI on"
- `S` – turns off "Solo" mode of all zones
- `H` – turns off arpeggiator Hold in all zones
- ![Palette](images/icon-palette.png) – the palette button shuffles the background color of each zone
- `Panic` – sends "All notes off" MIDI messages to all to all MIDI output devices. Use this if you experience 'hanging notes'.

## Zones

A zone defines an output target for incoming MIDI events. Zones can be limited to specific note ranges and can filter unwanted MIDI events like mod-wheel or program change.

You can have as many zones as you see fit for your setup.

Add a new zone with the `+` button at the end of the zones list.

![A single zone](images/single-zone.png)

### Zone input configuration

- `select MIDI output`

  Select the target MIDI output device for the zone with this drop-down menu. The number buttons right to the drop-down menu select your targeted MIDI channel.

- `R` – "Receive". Turn this button off and the zone will not receive any MIDI data. You can for example temporarely mute a zone with turning off "Receive". You can turn on "Receive" for all zones in the configuration bar.
- `S` – "Solo". Only this zone will receive MIDI data. All other zones are muted (`R` set to off). You can "solo" multiple zones and you can turn off "Solo" for all zones in the configuration bar.

### Note range

The rounded bar in the middle of a zone represents the active MIDI note range for this zone. The numbered vertical lines represent octaves. Notes played are displayed as white rectangles inside the range bar.

To set a range, start moving with the mouse over the range bar. The mouse cursor catches the left or right edge of the range, whichever edge you were nearer to. Leave and re-enter the bar with the mouse if you want to catch the other edge.

Move your mouse as long as you hit the wanted note and click to set it.

Double click on the range bar to reset the note range to all notes.

### Settings

The zone settings block is only displayed when you touch the zone block with your mouse.

- `Arp` – Turns on the arpeggiator for this zone (see below).
- `Oct` – Transpose the output of this zones by octaves up or down
- `Mod` – Transfer MIDI "Mod wheel" events
- `AT > Mod` – Convert "After touch" events (aka. "Channel pressure") to "Mod wheel" events. Handy, if the targeted device doesn't interpret channel pressure.
- `Pedal` – Transfer "Sustain pedal" events
- `CCs` – Transfer "Control change" (CC) events
- `PB` – Transfer "Pitch bend" events
- `Fixed vel` – Convert all note velocity to 127 / full velocity
- `PRGM` – Transfer "Program change" events

  The input field right to the `PRGM` filter button can send specific program numbers to the target device. Enter a number (1-128) or press the increment/decrement buttons.

### Tool buttons

On the top right corner are three tool buttons for this zone:

- ![Palette](images/icon-palette.png) – the palette button shuffles the background color of this zone
- ![Drag zone](images/icon-drag.png) – grab this button to drag this zone to another position in the zone list
- `X` – remove this zone
