# Zones

A zone routes incoming MIDI events to a specific output device and channel. Each zone can be limited to a note range, filtered, transposed, and given its own arpeggiator and step sequencer.

![Zone header and note range bar](images/scr/single-zone.png)

## Zone Header

Each zone has a header row that is always visible.

| Element | Description |
|---|---|
| <img src="images/ic_check_box_24px.svg" height="16"/> / <img src="images/ic_check_box_outline_blank_24px.svg" height="16"/> (Receive) | Enable/mute the zone. Grayed-out zones produce no sound. |
| **S** (Solo) | Solo this zone — all other zones are muted. Click again to un-solo. Double-click for exclusive solo (un-solos all others first). |
| <img src="images/ic_view_comfy_24px.svg" height="16"/> (Seq) | Show/hide the step sequencer. |
| **Arp** | Enable/disable the arpeggiator. |
| **CC** | Show/hide the CC controllers. |
| Zone label | Click to rename. |
| I/O routing | Click to open the input/output routing popup (see [[#io-routing]] below). |
| <img src="images/ic_query_builder_24px.svg" height="16"/> / <img src="images/ic_watch_later_24px.svg" height="16"/> (Clock transmit) | Toggle sending MIDI clock and transport messages to this zone's output port. Outline icon = off, filled icon = on. |
| <img src="images/ic_palette_24px.svg" height="16"/> | Click to change the zone color. |
| <img src="images/ic_drag_indicator_24px.svg" height="16"/> | Drag to reorder zones in the list. |
| <img src="images/ic_close_24px.svg" height="16"/> | Delete the zone. |

## I/O Routing

Click the routing display to open the popup. It has two rows:

**Out row** — the MIDI destination for this zone
- **Port**: select the output device.
- **Ch**: select the MIDI channel (1–16).
- **Clock**: toggle to send MIDI clock and transport to this output port.
- **Preset name**: type a name for the current port+channel combination (e.g. "Piano" for your synth on channel 3). Once named, that preset appears at the top of the port dropdown on every zone — selecting it sets both the port and channel in one click. The compact routing display then shows the preset name instead of the raw port name and channel number. Presets are shared across all zones and saved with the scene.

**In row** — per-zone input filtering (optional)
- **Port**: restrict this zone to a specific MIDI input port. Leave blank to respond to all globally selected inputs.
- **Ch**: restrict to a specific MIDI channel (1–16), or leave at "All".

> When a per-zone input port is set, that zone only responds to that specific port — it ignores the global input selection entirely.

## Zone — Note Range

The piano-roll bar defines the **zone**: the range of MIDI notes this zone responds to. This is where the name "midi-zoner" comes from — you carve your keyboard into zones, each routed to a different destination. Vertical lines mark octaves. Notes played are shown as white highlights.

- **Set low note**: move your mouse across the **upper half** of the bar; the cursor follows the low note edge. Click to set.
- **Set high note**: move your mouse across the **lower half** of the bar; the cursor follows the high note edge. Click to set.
- **Snap to octave**: hold `Shift` while clicking.
- **Reset to full range**: double-click anywhere on the bar.

### Note Naming Convention

midi-zoner uses **middle C = C4** (MIDI note 60). This matches most DAWs and Roland/Korg hardware. If your keyboard or other software labels middle C as C3 (Yamaha convention), all note names in midi-zoner will appear one octave higher than you expect — just mentally subtract 1 from the octave number.

| Note | midi-zoner | Yamaha convention |
|---|---|---|
| MIDI 0 | C-1 | C-2 |
| MIDI 60 | C4 (middle C) | C3 |
| MIDI 127 | G9 | G8 |

## Zone Settings

Below the note range bar is a settings row that is always visible.

### Oct

A row of seven segments that transpose the zone's output by –3 to +3 octaves. The center segment is 0 (no transposition).

### Filters

Click **Filters** to expand the filter controls inline. Each toggle controls whether that type of MIDI message is passed through to the zone's output — turn one off to block it. The velocity controls at the bottom let you scale or override the velocity of every note sent from this zone.

| Control | Description |
|---|---|
| **PB** | Pass through Pitch Bend |
| **Mod** | Pass through Mod Wheel (CC 1) |
| **Sustain** | Pass through Sustain Pedal (CC 64) |
| **CC** | Pass through all other Control Change messages |
| **AT › Mod** | Convert Aftertouch (channel pressure) to Mod Wheel |
| **PRGM** | Pass through Program Change |
| **Fixed Vel** | Force all notes to a fixed velocity (1–127) |
| **Vel%** | Scale incoming velocity by a percentage (0–200%). 100% = no change. |

### Program

Click **Program** to expand the program change controls inline:

- **Program number** (1–128): sends a program change to the output device immediately when changed. Clear the field to stop sending program changes.
- **Bank MSB / LSB**: optionally send a bank select before the program change. Clear the fields to disable bank select.

### Sustain On

A button that manually sends a sustain-pedal-on message (CC 64 = 127) to the output. Useful for latching sustain on a remote device without a physical pedal.

### Swing

Shifts every other clock tick later to create a swung feel. 0% = straight, 100% = maximum swing. Applies to both the arpeggiator and the step sequencer for this zone.

## Solo and Mute

- Solo state is **per-arrangement** — switching arrangements can change which zones are soloed or muted.
- The top toolbar **S** button turns off solo on all zones at once.
