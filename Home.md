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
- **[[Scene Management]]** — save/load JSON files, undo/redo

## Application Window

The midi-zoner window has two main areas: the **toolbar** at the top, and the **zone list** below it.

![A midi-zoner session](images/scr/mz-full-dark.png)

To change the display size use the same shortcuts as in a web browser: `Ctrl+Plus` / `Ctrl+Minus` / `Ctrl+0` (use `Cmd` on Mac). The same options are in the application menu bar (press `Alt` on Windows to reveal it).

## Toolbar

The toolbar is always visible at the top.

**Left side**

| Control | Action |
|---|---|
| Load / Save | Load or save a scene file |
| R | Enable all zones (receive MIDI on) |
| S | Turn off solo on all zones |
| H | Turn off arpeggiator Hold on all zones |
| ↩ / ↪ | Undo / Redo |

**Right side**

| Control | Action |
|---|---|
| Arrangement indicator (A/B/C/D) | Shows the active arrangement |
| A B C D buttons | Switch arrangement |
| Zoom controls | Zoom in, out, or reset |
| Palette | Shuffle zone colors |
| About | Version and feature info |
| Panic | Send All Notes Off to all outputs |

**Clock section** — see [[Clock and Sync]].

**Key Switches toggle** — when enabled, low MIDI notes (C-2 to G0) control zones and arrangements. See [[Arrangements#key-switches]].

## Download

Pre-built releases for macOS, Windows, and Linux are available at the [releases page](https://github.com/privatepublic-de/midi-zoner/releases).
