# midi-zoner Manual

My main motive to start programming "midi-zoner": I wanted to interact and perform with my MIDI gear without the hassle of starting a big and bloated DAW to distribute my master keyboard to multiple destinations. And neither did I like to fiddle around with tiny 16-character LCD screens to configure mentioned master keyboard for multiple zones and channels.

So here we are. The hopefully simple and unbloated "midi-zoner".

## What is midi-zoner?

midi-zoner splits your MIDI keyboard (or any MIDI input) across multiple **zones**. Each zone sends to its own output device, channel and key range, and can have its own arpeggiator, step sequencer and controller panel. Four global **arrangements** (A/B/C/D) let you snapshot and switch whole setups while playing.

It is made for jamming. While the clock runs, everything you play is recorded as a **take**, so you never have to arm anything. Each zone has a **looper**: press **Rec** on a bar's 1 and again on a later one, and what you played in between loops. A take, or a few bars of one, can become the loop afterwards. **Chords zones** and **bass zones** play along to what another zone plays.

![A midi-zoner session](images/scr/mz-full-dark.png)

## Contents

- **[[Getting Started]]**: installation, first launch, your first zone
- **[[Zones]]**: the card, key range, mute/solo, routing, Thru (what passes, velocity), program change, sustain pedal, swing
- **[[Arpeggiator]]**: directions, strum, hold and transpose, euclidean patterns, ratchet
- **[[Sequencer]]**: melodic and drum modes, step settings, conditions, piano roll, parameter locks
- **[[Arrangements]]**: A/B/C/D, quantized switching, meters
- **[[Track View and Takes|Track-View-and-Takes]]**: the timeline, one take per run, playing a take along, importing a MIDI file, editing notes, turning a take into steps
- **[[Looper]]**: recording and overdubbing loops, pick-ups, a loop as a window on its take
- **[[Chords Zones|Chords-Zones]]**: zones that play chords or a bass line to another zone, live or as a loop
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
| **Setup** | Opens the setup drawer (see below). |
| **M S H** | Unmute all zones, unsolo all zones, turn Hold off on all arpeggiators. |
| **A B C D** | Switch arrangements. Right-click one to copy it to another arrangement or to set its meter. See [[Arrangements]]. |
| **Start / Stop** | Start and stop the internal clock (`Space`). While it runs, sequences, arps and loops play, and every zone you play records a take. With an external clock this shows the clock input's name instead (click it to choose the clock source). |
| **Click** | Metronome on/off. Its light flashes on every beat either way. |
| **Count-in** | Count in a bar (or two) before Start. Internal clock only. |
| **At next bar** | While lit, a zone's switches (M, S, Seq, Arp, Loop, Chords) wait for the next bar while the clock runs. They blink until they switch. It reads **At next beat** or **At next 16th** when you choose that under **Setup → Switching**. See [[Zones#switching-in-time]]. |
| **BPM** | Tempo of the internal clock (30–240). |
| **4/4** | The meter of the arrangement playing. Click to change it. See [[Arrangements#meters]]. |
| Undo / Redo | Step back and forward through your changes. See [Saving and Loading](Scene-Management). |
| **Zoom − 100 % +** | Make everything smaller or larger. Click the percentage for actual size. |
| **Cards / Tracks** | Show the zones as cards or as tracks on a timeline. See [Track View and Takes](Track-View-and-Takes). |
| **Mini** | Shrink the window to a small strip of zone switches (see below). |
| **Panic** | Send "All notes off" on every output. |

### Setup Drawer

**Setup** opens a drawer with everything you set once and then leave alone. It floats over the zones. To close it, click **Setup** again, press `Esc` or click outside.

![Setup drawer](images/scr/setup-drawer.png)

| Column | Settings |
|---|---|
| **MIDI** | **In**: the inputs you play from. **Key switches**: low notes control zones and arrangements ([[Hardware Control]]). **Clock from** / **Clock to**: clock source and outputs ([[Clock and Sync]]). |
| **Metronome** | Count-in length, click volume, audio output, and an optional MIDI click ([[Clock and Sync#metronome]]). |
| **Switching** | When **A–D** and **Zone switches** land while the clock runs: at the next bar, beat or 16th note. |
| **View** | **Fold silenced zones**: zones silenced by another zone's solo fold up like muted ones. When it is off, they stay as they are, dimmed. **Colours → Shuffle** gives the zones new colors. |
| **Scene** | **Load** and **Save** scene files, **Delete all** zones. |

**About** (about the app) sits at the bottom right of the drawer.

### Cards and Tracks

- **Cards** (the default) show each zone as a card with everything it has: its switches, a small lane of what it plays, its takes, and folds that open the sequencer, the arp, the controllers and its Thru settings. Cards sit in rows in zone order. From a window width of about 1150 pixels they show in two columns. In a narrower window they show in one. See [[Zones]].
- **Tracks** show each zone as a row on a shared timeline with a dock below for the selected zone. This is where you see what you played, browse takes and record loops. See [[Track View and Takes|Track-View-and-Takes]] and [[Looper]].

Switch with **Cards / Tracks** or `Cmd+Shift+T` (`Ctrl+Shift+T` on Windows/Linux).

### Mini View

![Mini view](images/scr/mini-view.png)

`Cmd+Shift+M` (or **Mini**) turns the window into a small floating window. It shows M, S, Seq and Arp for each zone (a chords zone shows the chord it plays instead), plus A–D, Start, **At next bar** and BPM. It is handy next to another app. Drag the window edge to make it larger or smaller. **Full** switches back. The mini view has its own zoom.

## Keyboard Shortcuts

`Cmd` on macOS, `Ctrl` on Windows and Linux. The single keys work while no text field is focused.

| Keys | Action |
|---|---|
| `Space` | Start / stop the internal clock |
| `1` … `9`, `0` | Mute / unmute zones 1–10 |
| `Q` … `P` (or `Shift` + `1` … `0`) | Sequencer on/off on zones 1–10 (on a chords zone: its chords) |
| `Z` `X` `C` `V` | Arrangement A / B / C / D |
| `Cmd+Z` / `Cmd+Shift+Z` | Undo / redo |
| `Cmd+Shift+T` | Switch between cards and tracks |
| `Cmd+Shift+M` | Mini view on/off |
| `Cmd+Plus` / `Cmd+Minus` / `Cmd+0` | Zoom in / out / actual size |
| `Esc` | Close the Setup drawer, a menu or an editor, or clear a step selection |

Mutes and sequencer switches from the keyboard wait for **At next bar** like clicks do. The piano roll, the controller editor, the Chords sheet and the notes editor have their own keys, listed on their pages.

## Download

The next release, 2.0.0, will be the first with what this manual describes. Until it is out, the [releases page](https://github.com/privatepublic-de/midi-zoner/releases) only has 1.2.0 from 2020. It has zones, the arpeggiator and controllers, but lacks most of the rest (track view, takes, the looper, chords zones, device presets, MPE, metronome, meters and more). To use the current version, build it from source (see [[Getting Started]]).
