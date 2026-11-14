# midi-zoner Manual

My main motive to start programming "midi-zoner": I wanted to interact and perform with my MIDI gear without the hassle of starting a big and bloated DAW to distribute my master keyboard to multiple destinations. And neither did I like to fiddle around with tiny 16-character LCD screens to configure mentioned master keyboard for multiple zones and channels.

So here we are. The hopefully simple and unbloated "midi-zoner".

## What is midi-zoner?

midi-zoner splits your MIDI keyboard (or any MIDI input) across multiple **zones**. Each zone sends to its own output device, channel and key range, and can have its own arpeggiator, step sequencer and controller panel. Four global **arrangements** (A/B/C/D) let you snapshot and switch whole setups while playing.

It is made for jamming: while the clock runs, everything you play is recorded as a **take**, so you can keep the good moments afterwards instead of arming a recorder first.

![A midi-zoner session](images/scr/mz-full-dark.png)

## Contents

- **[[Getting Started]]**: installation, first launch, your first zone
- **[[Zones]]**: key range, mute/solo, routing, Thru (what passes, velocity), program change, sustain pedal, swing
- **[[Arpeggiator]]**: directions, strum, hold and transpose, euclidean patterns, ratchet
- **[[Sequencer]]**: melodic and drum modes, step settings, conditions, piano roll, parameter locks
- **[[Arrangements]]**: A/B/C/D, quantized switching, meters
- **[[Track View and Takes|Track-View-and-Takes]]**: the timeline, recorded takes, keeping, editing, loop range
- **[[CC Controllers]]**: knobs, buttons, selectors, sections and pages, device presets, MIDI learn
- **[[Clock and Sync]]**: internal and external clock, clock outputs, metronome and count-in
- **[[MPE]]**: MPE keyboards such as the Seaboard, passed through or merged to one channel
- **[[Hardware Control]]**: key switches and Mackie Control
- **[[Saving and Loading|Scene-Management]]**: scene files, auto-save, undo/redo

## The Window

The window has a **top bar** and, below it, the zones, shown either as **cards** or as **tracks** on a timeline.

### Top Bar

![Top bar](images/scr/toolbar.png)

From left to right:

| Control | What it does |
|---|---|
| **Setup** | Opens the setup drawer (see below). Next to it, the MIDI input you play from. |
| **M S H** | Clear all mutes, clear all solos, turn Hold off on all arpeggiators. |
| **A B C D** | Switch arrangements. Right-click one to copy it to another arrangement or to set its meter. See [[Arrangements]]. |
| **Start / Stop** | Start and stop the internal clock, with all arpeggiators, sequencers and takes (`Space`). With an external clock this shows **External clock** instead. |
| **Click** | Metronome on/off. Its light flashes on every beat either way. |
| **Count-in** | Count in a bar (or two) before Start. Internal clock only. |
| **Quant bar** | While lit, zone switches (M, S, Seq, Arp, Trk) wait for the next bar while the clock runs. See [[Zones#switching-in-time]]. |
| **BPM** | Tempo of the internal clock (30–240). |
| Undo / Redo | Step back and forward through your changes. See [Saving and Loading](Scene-Management). |
| Zoom − / 1:1 / + | Make everything smaller or larger. |
| **Cards / Tracks** | Show the zones as cards or as tracks on a timeline. See [Track View and Takes](Track-View-and-Takes). |
| Mini view | Shrink the window to a small strip of zone switches (see below). |
| **Panic** | Send "All notes off" to all outputs. |

### Setup Drawer

**Setup** opens a drawer with everything you set once and then leave alone:

![Setup drawer](images/scr/setup-drawer.png)

| Column | Settings |
|---|---|
| **MIDI** | **In**: the inputs you play from. **Key switches**: low notes control zones and arrangements ([[Hardware Control]]). **Clock from** / **Clock to**: clock source and outputs ([[Clock and Sync]]). |
| **Metronome** | Count-in length, click volume, audio output, and an optional MIDI click ([[Clock and Sync#metronome]]). |
| **Switching** | When A–D and zone switches land while the clock runs: at the next bar, beat or 16th note. |
| **View** | **Fold silenced zones**: zones silenced by another zone's solo fold up like muted ones (off: they stay as they are, dimmed). **Shuffle** gives the zones new colors. |
| **Scene** | Load and save scene files, delete all zones, About. |

### Cards and Tracks

- **Cards** (the default) show each zone as a card with everything it has: sequencer, arpeggiator, controllers. Cards sit in rows in zone order, two side by side when the window is wide enough.
- **Tracks** show each zone as a row on a shared timeline with a dock below for the selected zone. This is where you see what you played and keep takes. See [[Track View and Takes|Track-View-and-Takes]].

Switch with **Cards / Tracks** or `Cmd+Shift+T` (`Ctrl+Shift+T` on Windows/Linux).

### Mini View

![Mini view](images/scr/mini-view.png)

`Cmd+Shift+M` (or the button left of Panic) turns the window into a small floating strip: per zone M, S, Seq and Arp, plus A–D, Start and BPM. Handy next to another app. Drag the window edge to make it larger or smaller; the same button switches back.

## Keyboard Shortcuts

`Cmd` on macOS, `Ctrl` on Windows and Linux.

| Keys | Action |
|---|---|
| `Space` | Start / stop the internal clock |
| `1` … `9`, `0` | Mute / unmute zones 1–10 |
| `Q` … `P` (or `Shift` + `1` … `0`) | Sequencer on/off on zones 1–10 |
| `Z` `X` `C` `V` | Arrangement A / B / C / D |
| `Cmd+Z` / `Cmd+Shift+Z` | Undo / redo |
| `Cmd+Shift+T` | Switch between cards and tracks |
| `Cmd+Shift+M` | Mini view on/off |
| `Cmd+Plus` / `Cmd+Minus` / `Cmd+0` | Zoom in / out / reset |

The piano roll, the controller editor and the take editor have their own keys, listed on their pages.

## Download

Pre-built releases are on the [releases page](https://github.com/privatepublic-de/midi-zoner/releases). The last one, 1.2.0, is from 2020: it has zones, the arpeggiator and controllers, but not most of what this manual describes (track view and takes, device presets, MPE, metronome, meters and more). To use the current version, build it from source (see [[Getting Started]]).
