# Hardware Control

You can control midi-zoner without the mouse: with the lowest keys of your keyboard (key switches), with a Mackie Control surface, or with the computer keyboard (see [[Home#keyboard-shortcuts]]).

While the clock runs and **At next bar** is lit, mutes, solos and sequencer switches from all of these wait for the next bar, as clicks do (see [[Zones#switching-in-time]]).

## Key Switches

With **Setup → MIDI → Key switches** ticked, the MIDI notes C-1 to G0 (notes 0–19) from any input control zones and arrangements and are not played. These keys sit below the range of most keyboards' default octave. Transpose your keyboard down to reach them.

| MIDI note | Number | Action |
|---|---|---|
| C-1 to G-1 | 0–7 | Mute / unmute zones 1–8 |
| G#-1 to D#0 | 8–15 | Sequencer on/off on zones 1–8 (on a chords zone: its chords on/off) |
| E0 to G0 | 16–19 | Arrangement A / B / C / D |

The **?** next to the setting shows this table in the app. Note names use middle C = C4, see [[Zones#note-names]].

## Mackie Control

midi-zoner can be controlled by a surface that speaks Mackie Control (MCP), and lights its buttons to match.

**Setup:** open **Setup → In** and, under **Mackie Control**, choose the surface's MIDI **In** and **Out** ports. **Show zone selection outline** frames the zone picked with the surface's Select button.

| Control | Action |
|---|---|
| **Play** / **Stop** | Start / stop the internal clock (Play counts in when **Count-in** is lit) |
| Jog wheel | BPM ±1 / ±2 / ±5 (internal clock) |
| **Rec** (transport) | The looper of the selected zone, like its **Rec** / **Dub** button: record a loop, close it, overdub it (see [[Looper]]) |
| **Rec** (per strip) | Sequencer on/off (on a chords zone: its chords on/off) |
| **Solo** (per strip) | Solo the zone |
| **Mute** (per strip) | Mute the zone |
| **Select** (per strip) | Pick the zone the transport **Rec** works on |
| **F1**–**F4** | Arrangement A / B / C / D |

Channel strip 1 is zone 1, and so on, up to 8. Clicking a zone on screen picks it as well, and zone 1 is picked when midi-zoner starts. The transport **Rec** works with an external clock too.

The surface's buttons light up with the zones' state, the active arrangement and the transport. The transport **Rec** light is lit while the selected zone records or overdubs its loop, and flashes while it waits for a bar's 1 to start or end.
