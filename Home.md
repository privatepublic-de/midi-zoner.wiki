# midi-zoner Manual

My main motive to start programming "midi-zoner": I wanted to interact and perform with my MIDI gear without the hassle of starting a big and bloated DAW to distribute my master keyboard to multiple destinations. And neither did I like to fiddle around with tiny 16-character LCD screens to configure mentioned master keyboard for multiple zones and channels.

So here we are. The hopefully simple and unbloated "midi-zoner".

## What is midi-zoner?

midi-zoner splits your MIDI keyboard (or any MIDI input) across multiple **zones**. Each zone sends to its own output device, channel, and note range. Every zone can have its own arpeggiator, step sequencer, and CC controllers. Four global **arrangements** (A/B/C/D) let you snapshot and switch entire setups during a live performance.

## Contents

- **[[Getting Started]]** — installation, first launch, adding your first zone
- **[[Zones]]** — note range, enable/solo, filters, velocity, program change, per-zone input routing
- **[[Arpeggiator]]** — directions, strum modes, hold, euclidean patterns, ratchet
- **[[Sequencer]]** — melodic and drum modes, step editing, conditions, ratchet, live recording
- **[[Arrangements]]** — A/B/C/D snapshots, live switching, quantization, key switches
- **[[CC Controllers]]** — rotary knobs, 14-bit, button banks, note-to-CC
- **[[Clock and Sync]]** — internal clock, external clock, clock output routing
- **[[Saving and Loading|Scene-Management]]** — save/load files to disk, undo/redo

## Application Window

![A midi-zoner session](images/scr/mz-full-dark.png)

The midi-zoner window has three sections:

- **Top toolbar** — always visible. Contains MIDI input and clock settings on the left/center, and zoom, undo/redo, panic, and utility buttons on the right.
- **Zone list** — the main working area. Each zone is a row with its own note range, routing, arpeggiator, sequencer, and CC controllers.
- **Bottom toolbar** — always visible below the zone list. Contains the add/delete zone buttons, arrangement selection (A/B/C/D), quantization setting, and the key switches toggle.

To change the display size use the same shortcuts as in a web browser: `Ctrl+Plus` / `Ctrl+Minus` / `Ctrl+0` (use `Cmd` on Mac). The same options are in the application menu bar (press `Alt` on Windows to reveal it).

## Top Toolbar

The top toolbar is always visible. It has three groups.

**Left group**

| Control | Action |
|---|---|
| <img src="images/ic_folder_open_24px.svg" height="16"/> Load / <img src="images/ic_archive_24px.svg" height="16"/> Save | Load or save a scene file |
| <img src="images/ic_check_24px.svg" height="16"/> | Enable all zones (receive MIDI on) |
| **S** | Turn off solo on all zones |
| **H** | Turn off arpeggiator Hold on all zones |

**Center — MIDI and clock**

| Control | Action |
|---|---|
| Arrangement indicator | Shows the active arrangement (A/B/C/D) |
| **In:** | Click to open the MIDI input port selector. Multiple ports can be active at once. |
| **Clock:** | Select the clock source — a connected MIDI device or **INTERNAL** |
| <img src="images/ic_query_builder_24px.svg" height="16"/> <img src="images/ic_keyboard_double_arrow_right_24px.svg" height="16"/> Clock output | Click to select which output ports receive MIDI clock |
| **Start** | Start / stop the internal clock and all arpeggiators and sequencers (`Space` shortcut). Only shown when **INTERNAL** is selected. |
| **BPM:** | Set the internal clock tempo (30–240). Only shown when **INTERNAL** is selected. |

**Right group**

| Control | Action |
|---|---|
| <img src="images/ic_zoom_out_24px.svg" height="16"/> / 1:1 / <img src="images/ic_zoom_in_24px.svg" height="16"/> | Zoom out / reset / zoom in |
| <img src="images/ic_palette_24px.svg" height="16"/> | Shuffle zone background colors |
| <img src="images/ic_info_outline_24px.svg" height="16"/> | Version and feature info |
| <img src="images/ic_undo_24px.svg" height="16"/> / <img src="images/ic_redo_24px.svg" height="16"/> | Undo / Redo |
| **Panic** | Send All Notes Off to all outputs |

## Bottom Toolbar

The bottom toolbar sits below the zone list.

| Control | Action |
|---|---|
| <img src="images/ic_add_24px.svg" height="16"/> **Add zone** | Create a new zone (also available as a small dim button at the end of the zone list) |
| **Delete all** | Remove all zones |
| **Arr: A B C D** | Switch the active arrangement |
| **Quant:** | Quantization boundary for arrangement switching (4/4, 3/4, 1/4, 1/16) |
| **Key switches** | Enable MIDI note key switches for zone mute and arrangement selection |
| **?** | Open the key switch reference table |

**Key Switches** — when enabled, MIDI notes C-1 to G0 (notes 0–19) control zones and arrangements instead of being routed to zones. See [[Arrangements#key-switches]].

## Download

Pre-built releases for macOS, Windows, and Linux are available at the [releases page](https://github.com/privatepublic-de/midi-zoner/releases).
