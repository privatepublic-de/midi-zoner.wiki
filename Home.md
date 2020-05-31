# midi-zoner Manual

My main motive to start programming "midi-zoner": I wanted to interact and perform with my MIDI gear without the hassle of starting a big and bloated DAW to distribute my master keyboard to multiple destinations. And neither did I like to fiddle around with tiny 16-character LCD screens to configure mentioned master keyboard for multiple zones and channels.

So here we are. The hopefully simple and unbloated "midi-zoner".

## Application window

![A midi-zoner session with three zones](images/session-3-zones.png)

The midi-zoner application window consists of two main areas: the "configuration bar" at the top and several "zones" underneath.
Each zone is distributing MIDI events to a specific output device and channel. A zone can be configured with note ranges (e.g. C3-C5) and event filters. And each zone can have an arpeggiator playing the notes in configurable order, speed and rhythm.

To change the display size you can use the same keyboard shortcuts as in web-browsers. `Ctrl-Plus` to zoom in, `Ctrl-Minus` to zoom out and `Ctrl-0` for default size (respectively `cmd` instead of `ctrl` on Mac devices). These settings are also available in the application menu bar. On Windows devices you can open the menu bar by pressing the `Alt`-key. There you'll also find the "Help" menu to open this documentation and "Version/About" information.

## Configuration Bar

![Configuration bar](images/configuration-bar.png)

The configuration bar is always at the top of the window.

- `In:` – Select the MIDI input device and input channel. Messages from this device and channel are distributed to all zones.
- `Clock:` – midi-zoner's arpeggiators need a clock signal to synchronize to. Select the MIDI device which is providing MIDI clock and start/stop messages.

  If you don't have an external device providing clock signals `Clock` can be set to "INTERNAL". Then midi-zoner will generate clock signals with the given `BPM` (beats per minute). `Start` starts the internal clock generation and the arpeggiators. You can also start the internal clock generator by pressing the spacebar on your keyboard.

  If you want to send this clock and start/stop signals to the MIDI output devices of each zone, check the `Send clock` option. Beware: The "INTERNAL" clock setting is not the most stable clock source for your MIDI devices.

  The internal "BPM", "Start" and "Send clock" controls are disabled if an external `Clock` device is selected.

Every time a change of available MIDI devices is detected (e.g. you plugged in or unplugged an USB-MIDI device) the device selection drop-down menus flash for a view seconds to indicate the change.

On the left- and right-hand side of the configuration bar are several tool buttons:

- `R` – sets all zones to "Receive MIDI on"
- `S` – turns off "Solo" mode of all zones
- `H` – turns off arpeggiator Hold in all zones
- <img src="images/ic_palette_24px.svg" height="18"/> – the palette button shuffles the background color of every existing zone
- `Panic` – sends "All notes off" MIDI messages to all to all MIDI output devices. Use this if you experience "hanging notes" on connected devices.

## Zones

A zone defines an output target for incoming MIDI events. Zones can be limited to specific note ranges and can filter unwanted MIDI events like mod wheel or program change.

You can have as many zones as you see fit for your setup.

Add a new zone with the <img src="images/ic_add_24px.svg" height="18"/> button at the end of the zones list. A newly created zone will have a randomly generated background color.

![A single zone](images/single-zone.png)

### Zone input configuration

- `select MIDI output`

  Select the target MIDI output device for the zone with this drop-down menu. The number buttons at the right of the drop-down menu select your targeted MIDI channel.

- `R` – "Receive". Turn this button off and the zone will not receive any MIDI data. You can for example temporarely mute a zone with turning off "Receive". You can turn on "Receive" for all zones in the configuration bar. If a zone's receive is turned off (and arpeggiator "Hold" is not on) it will be displayed grayed out to indicate, that it wont make any sounds.
- `S` – "Solo". Only this zone will receive MIDI data. All other zones are muted (`R` set to off). You can "solo" multiple zones and you can turn off "Solo" for all zones in the configuration bar.

### Note range

The rounded bar in the middle of a zone shows the active MIDI note range for this zone. The numbered vertical lines represent octaves. Notes played are displayed as white rectangles inside the range bar.

To set a range, start moving with the mouse over the range bar. On the upper half of the range bar the mouse cursor catches the left edge of the range and on the lower half it catches the right edge.

Move your mouse as long as you hit the wanted note and click to set it.

Double click on the range bar to reset the note range to all notes.

### Settings

The zone settings block is only displayed when you touch the zone with your mouse.

![Zone settings](images/zone-settings.png)

- `Arp` – Enable the arpeggiator for this zone (see: [Arpeggiator](#arpeggiator) ).
- `Oct` – Transpose the output of the zone by octaves up or down
- `Mod` – Transfer MIDI "Mod wheel" events
- `AT > Mod` – Convert "After touch" events (aka. "Channel pressure") to "Mod wheel" events. Handy, if the targeted device doesn't interpret channel pressure.
- `Pedal` – Transfer "Sustain pedal" events
- `CCs` – Transfer "Control change" (CC) events
- `PB` – Transfer "Pitch bend" events
- `Fixed vel` – Convert all note velocity to 127 / full velocity
- `PRGM` – Transfer "Program change" events

  The input field right to the `PRGM` filter button can send specific program numbers to the target device. Enter a number (1-128) or press the increment/decrement buttons.

### Tool buttons

On the top right corner are three tool buttons:

- <img src="images/ic_palette_24px.svg" height="18"/> – the palette button lets you select the background color of this zone
- <img src="images/ic_import_export_24px.svg" height="18"/> – grab this button to drag the zone to another position in the zone list
- <img src="images/ic_cancel_24px.svg" height="18"/> – remove the zone

## Arpeggiator

With the `Arp`-button you can enable the arpeggiator for a zone. If enabled, the arpeggiator options are opened below the arp button.

![Arpeggiator enabled](images/arpeggiator.png)

Caution: If the arpeggiator is enabled, played notes are displayed as black rectangles. Only currently played notes of the arpeggio are highlighted. To hear the arpeggio notes, the external clock device must send MIDI start and clock events. If you are using the internal clock generator, the `Start` button must be pressed. See: [Configuration bar](#configuration-bar)

- `Hold` – With "Hold" enabled, the arpeggiated notes are latched, even if you let go of the keys.

  Every time you start pressing a new chord (after leaving all keys), the arpeggiator notes are set to the new notes.

  You can use "Hold" to set an arpeggiator as accompaniment for playing on other zones. Enable "Hold" and enter your accompaniment notes on the keyboard. Then turn off "Receive MIDI" (`R` button). Now you can play on all other enabled zones without affecting the latched arpeggio on this zone.

- `[UP] Direction` – Select the arpeggio direction.

  Possible values are: UP, DOWN, UP / DOWN, RANDOM, ORDER. "ORDER" means "play in the same order the keys were pressed".

- `[1/4 Note] Note value` – Select the note value for the arpeggio.
- `Octs` – Span the arpeggio over multiple octaves.
- `Repeat` – Repeat every single note (double strike).
- `Len` – The hold length of the note in percent.

  E.g. 100% means a 1/4 note is held down for the whole 1/4-note length, 33% is only a third of the length.

- `Prob` – Probabilty of each arpeggio note to be played in percent (100% = every note is always played).

### Arpeggiator Pattern

![Arp pattern](images/arp-pattern.png)

Edit the arpeggiator play pattern with the dots in the pattern bar. The default pattern is 8 steps with every step turned on. Click on a single step to toggle it.

When the arpeggiator is running, a marker jumps over the currently played steps.

#### Euclidian pattern generation

To produce interesting rhythmic patterns and even polyrhythms with multiple zones and arpeggiators, you can use the euclidian pattern generator. Click the gear button <img src="images/ic_settings_24px.svg" height="18"/> to the right of the pattern to open the pattern generator.

![Pattern generator](images/arp-euclidian.png)

You can generate an [euclidian pattern](https://en.wikipedia.org/wiki/Euclidean_rhythm) by entering how many steps should occur in a total number of steps. Best results come from odd numbers in larger even numbers. Try something like 7 in 12. The first number has always to be smaller than the second (it's a greatest common divisor calculation). Pressing "OK" generates a new pattern out of the given numbers.

You can shift your pattern (generated or entered manually) one step to the left or right with the < arrow > buttons.

You can also use the pattern generator, to have longer or shorter pattern lengths than the default 8. Open the generator and enter something like "24 in 24" or "3 in 3" to get longer or shorter patterns.
