# Zones

A zone takes what you play in its key range and sends it to one output device and channel. Each zone can transpose what it sends and choose what passes, and has its own arpeggiator, step sequencer, takes and controller panel.

![A zone card](images/scr/single-zone.png)

## Zone Header

| Element | Description |
|---|---|
| **M** | Mute. Lit red while the zone is muted. |
| **S** | Solo: only soloed zones hear the keyboard. Double-click to solo only this zone. |
| Name | The zone's name in its color. Click to rename. |
| **Seq** | Step sequencer on/off. See [[Sequencer]]. |
| **Arp** | Arpeggiator on/off. See [[Arpeggiator]]. |
| **Trk** | Play the kept takes of this arrangement. See [Track View and Takes](Track-View-and-Takes). |
| **CC** | Show the controller panel. See [[CC Controllers]]. |
| Output | Where the zone sends to: device and channel, or the name you gave that pair. Click for the routing popup (below). Red when there is no output or the device is missing. |
| Clock icon | Send MIDI clock and start/stop to this zone's output device. |
| LED | Lights while the zone sends MIDI. |
| **⋯** | Zone menu: change color, save the zone to a file, copy it to another arrangement, delete. Right-clicking the header opens the same menu. |
| ⠿ | Drag to reorder zones. |

Lit chips are on; **Seq**, **Arp** and **Trk** dim when the zone is muted.

### What mute and solo affect

**M** and **S** decide whether a zone hears your **keyboard**. A muted zone's sequencer, kept takes and held arpeggio keep playing, so you can mute a zone to stop it from reacting to your playing while its pattern goes on. To silence a sequence, switch **Seq** off.

Mute and solo are part of the arrangement, so switching arrangements can change them. In the top bar, **M** clears all mutes and **S** clears all solos.

With **Setup → View → Fold silenced zones** on, zones silenced by another zone's solo fold up like muted zones; with it off they stay as they are, dimmed.

## Mini Lane

Below the header, a zone with something to play shows a strip of what it plays: behind the playhead what it sent, ahead what comes next from its sequence and kept takes. Dashed notes won't sound, for example while **Seq** is off or when a step's condition will skip it. A zone switch that is waiting for the next bar shows as a line where it will land.

## I/O Routing

Click the output field in the header to open the routing popup. It reads from top to bottom, in the order the signal takes:

![Routing popup](images/scr/routing.png)

- **In**: **Global** takes the inputs chosen under **Setup → In**. Choose a port to give this zone an input of its own, and a channel next to it. A zone with its own input ignores the global input selection.
- **MPE**: for MPE keyboards, see [[MPE]].
- **Out**: the output device and channel.
- The field under **Out** names this device + channel pair (for example "Piano" for your synth on channel 3). Named pairs are listed at the top of every zone's output selector, so one click sets both, and the header shows the name instead of port and channel. Names are saved with the scene.

## Key Range

The keyboard strip at the bottom of the card shows the zone's key range; this is where the name "midi-zoner" comes from. Notes you play light up on it.

- Hover over the strip: the nearer end of the range (low or high) follows the mouse. Click to set it.
- Hold `Shift` to snap to octaves.
- Double-click to reset to the full keyboard (C-1 to G9).

### Note Names

midi-zoner uses **middle C = C4** (MIDI note 60), like most DAWs and Roland/Korg hardware. If your keyboard calls middle C "C3" (Yamaha convention), every note name in midi-zoner is one octave higher than you expect.

| Note | midi-zoner | Yamaha convention |
|---|---|---|
| MIDI 0 | C-1 | C-2 |
| MIDI 60 | C4 (middle C) | C3 |
| MIDI 127 | G9 | G8 |

## Settings Row

Below the keyboard strip:

### Oct

Transposes what the zone sends by −3 to +3 octaves. The chosen octave's number is bright.

### Thru

![Thru](images/scr/zone-settings.png)

What passes from your keyboard to the output, and what happens to velocity. A dot on **Thru** shows that something is set differently from a new zone.

**Pass** (lit = passed):

| Control | Description |
|---|---|
| **Bend** | Pitch bend |
| **Wheel** | Mod wheel (CC 1) |
| **Sustain** | Sustain pedal (CC 64) |
| **CC** | All other control changes |
| **Program** | Program changes |
| **AT→MW** | Turns channel aftertouch into mod wheel |

A new zone passes everything except CC and program changes.

**Velocity**:

| Control | Description |
|---|---|
| **Fixed** | Every note-on gets this velocity (1–127) |
| **Scale** | Scales note-on velocity (0–200 %; 100 % = unchanged) |

Fixed and Scale change note-ons only; release velocity passes as it came.

### Program

The zone's program number (1–128), with optional **Bank MSB** and **LSB** sent before it. The **Program** chip shows the number when one is set.

The program is sent when you press `Enter`, leave the field, or step with the arrow keys or the +/− buttons, so you can step through a synth's sounds. Typing alone sends nothing, so typing 112 doesn't play programs 1 and 11 on the way. **Send** sends program and bank again, for example after you changed the sound on the synth itself. A cleared field sends nothing. The program also goes out when a scene loads and when the output device connects.

### Pedal

Holds the sustain pedal down on the output (CC 64) until you press it again, for synths without a pedal or a drone under your playing. It is lit while down. Undo keeps it down; deleting the zone, loading a scene or **Panic** lets go. It isn't saved with the scene.

### Swing

Shown while the sequencer or arpeggiator is on. Delays every other step: 0 % is straight, higher values swing more. Applies to both the arpeggiator and the sequencer of this zone.

## Switching in Time

While the clock runs, **M**, **S**, **Seq**, **Arp** and **Trk** can wait for the next bar instead of switching at once, so a part drops in on the one:

- **Quant bar** in the top bar turns this on. **Setup → Switching → Zone switches** sets the boundary: next bar, beat or 16th note.
- A waiting chip blinks until it switches. Click it again to cancel.
- `Shift`-click does the opposite of the Quant chip: switch at once while it's lit, wait while it's off.
- Key switches and Mackie Control buttons wait as well.

With the clock stopped, everything switches at once.

## Arrangements

Most zone settings are stored per arrangement: mute, solo, octave, Thru (what passes, velocity), arpeggiator, sequence, swing, takes. The zone's output, input, key range, program, controllers, name and color are the same in all four. See [[Arrangements]].
