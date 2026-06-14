# Zones

A zone routes incoming MIDI events to a specific output device and channel. Each zone can be limited to a note range, filtered, transposed, and given its own arpeggiator and step sequencer.

## Zone Header

Each zone has a header row that is always visible:

| Element | Description |
|---|---|
| **R** (Receive) | Enable/mute the zone. Grayed-out zones produce no sound. |
| **S** (Solo) | Solo this zone — all other zones are muted. Click again to un-solo. Double-click for exclusive solo (un-solos all others first). |
| **Seq** | Show/hide the step sequencer. |
| **Arp** | Enable/disable the arpeggiator. |
| **CC** | Show/hide the CC controllers. |
| Zone label | Click to rename. |
| I/O routing | Click to open the input/output routing popup. |
| Color | Click to change the zone color. |
| Drag handle | Drag to reorder zones in the list. |
| ✕ | Delete the zone. |

## I/O Routing

Click the routing display to open the popup. It has two rows:

**In row** — per-zone input filtering (optional)
- **Port**: restrict this zone to a specific MIDI input port. Leave blank to respond to all globally selected inputs.
- **Ch**: restrict to a specific MIDI channel (1–16), or leave at "All".

**Out row** — the MIDI destination for this zone
- **Port**: select the output device.
- **Ch**: select the MIDI channel (1–16).
- **Clock**: toggle to send MIDI clock and transport to this output port.
- **Preset name**: save the current port+channel combination as a named preset for quick recall.

> When a per-zone input port is set, that zone only responds to that specific port — it ignores the global input selection entirely.

## Note Naming Convention

midi-zoner uses **middle C = C4** (MIDI note 60). This matches most DAWs and Roland/Korg hardware. If your keyboard or other software labels middle C as C3 (Yamaha convention), all note names in midi-zoner will appear one octave higher than you expect — just mentally subtract 1 from the octave number.

| Note | midi-zoner | Yamaha convention |
|---|---|---|
| MIDI 0 | C-1 | C-2 |
| MIDI 60 | C4 (middle C) | C3 |
| MIDI 127 | G9 | G8 |

## Note Range

The rounded piano-roll bar shows the active note range. Vertical lines mark octaves. Notes played are shown as white highlights.

- **Set low note**: move your mouse across the **upper half** of the bar; the cursor follows the low note edge. Click to set.
- **Set high note**: move your mouse across the **lower half** of the bar; the cursor follows the high note edge. Click to set.
- **Snap to octave**: hold `Shift` while clicking.
- **Reset to full range**: double-click anywhere on the bar.

## Zone Settings

The settings panel appears when you hover over a zone.

### Octave and Transposition

- **Oct**: transpose the zone's output ±3 octaves relative to the played note.

### Filters

| Control | Description |
|---|---|
| **Mod** | Pass through Mod Wheel (CC 1) |
| **AT › Mod** | Convert Aftertouch (channel pressure) to Mod Wheel |
| **Sustain** | Pass through Sustain Pedal (CC 64) |
| **CC** | Pass through all other Control Change messages |
| **PB** | Pass through Pitch Bend |
| **PRGM** | Pass through Program Change |

### Velocity

- **Fixed Vel**: force all notes to a fixed velocity. Enable the toggle and set the value (1–127).
- **Vel%**: scale incoming velocity by a percentage (0–200%). 100% = no change.

### Program Change

- **PRGM** filter must be enabled to pass through program changes.
- The number input next to PRGM sends a specific program number (1–128) directly to the output device. Use the +/- buttons or type a value.
- **Bank MSB / LSB**: optionally send bank select before the program change.

### Sustain On

The **Sustain** button (separate from the Sustain filter) manually sends a sustain-pedal-on message (CC 64 = 127) to the output. Useful for latching sustain on a remote device.

### Swing

- **Swing**: shift every other clock tick later, creating a swung feel (0% = straight, 100% = maximum swing).
- Swing applies to both the arpeggiator and the step sequencer for this zone.

## Solo and Mute

- Solo state is **per-arrangement** — switching arrangements can change which zones are soloed or muted.
- `Zone.solocount` is a static counter; when it reaches 0, solo mode is fully off.
- The toolbar **S** button turns off solo on all zones at once.
