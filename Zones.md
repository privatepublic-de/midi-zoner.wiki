# Zones

A zone takes what you play in its key range and sends it to one output device and channel. Each zone can transpose what it sends and choose what passes, and has its own arpeggiator, step sequencer, loop, takes and controller panel.

![A zone card](images/scr/single-zone.png)

## The Card from Top to Bottom

Each zone is a card. From top to bottom:

1. The **top bar**: M, S, name, output, clock, ⋯ menu and drag handle.
2. The **keyboard strip** with the zone's key range.
3. The **play row**: **Oct**, **Pedal**, and while they are on, **Hold Arp** and **Swing**.
4. The **switches** **Seq**, **Arp** and **Loop**: what plays by itself.
5. The **mini lane**: what the zone plays, as it plays.
6. The **takes row**: what you played, one take per run.
7. The **folds** **Sequencer**, **Arp**, **Controllers** and **Thru, Velocity, Program**, which open the zone's panels below them.

Opening a panel only makes the card grow downwards. The keyboard and the switches never move. Cards side by side line up in rows, and a card stretches to the tallest card of its row.

## Top Bar

| Element | Description |
|---|---|
| **M** | Mute. Lit red while the zone is muted. Keys `1` … `9`, `0` on your computer keyboard mute zones 1–10. |
| **S** | Solo: only soloed zones hear the keyboard. Double-click to solo only this zone. |
| Name | The zone's name in a box of its color. Click to rename. |
| Output | Where the zone sends to: the device and channel, or the name you gave that device. Click it for the In/Out popup (below). Red when there is **No output** or the device is missing. With an input of its own it reads "input → output". With MPE on it ends in **MPE** or **MPE→n**. |
| Clock | Sends MIDI clock and start/stop to this zone's output device. Lit while it sends. The same switch is in the In/Out popup. |
| **⋯** | The zone menu (below). Right-clicking the top bar opens the same menu. |
| ═ | Drag to move the zone to another place. |

## Mute and Solo

**M** and **S** decide whether a zone hears what **you play**. A muted zone's sequence, its loop and a held arpeggio keep playing, so you can mute a zone to stop it from reacting to your playing while its pattern goes on. To silence a sequence, switch **Seq** off. To silence a loop, switch **Loop** off.

A muted zone records nothing into its take, and a take playing along stays quiet. Its folds are hidden while it is muted.

Mute and solo are part of the arrangement, so switching arrangements can change them. In the top bar, **M** clears all mutes and **S** clears all solos.

With **Setup → View → Fold silenced zones** on, zones silenced by another zone's solo fold up like muted zones. With it off, they stay as they are, dimmed, so nothing moves when you solo.

## Key Range

The keyboard strip under the top bar shows the zone's key range. That is where the name "midi-zoner" comes from. Notes you play light up on it.

- Hover over the strip. The nearer end of the range (low or high) follows the mouse. Click to set it.
- Hold `Shift` to snap to octaves.
- Double-click to reset to the full keyboard (C-1 to G9).

On an MPE zone the strip is taller and shows each finger as a dot. See [[MPE]].

### Note Names

midi-zoner uses **middle C = C4** (MIDI note 60), like most DAWs and Roland/Korg hardware. If your keyboard calls middle C "C3" (Yamaha convention), every note name in midi-zoner is one octave higher than you expect.

| Note | midi-zoner | Yamaha convention |
|---|---|---|
| MIDI 0 | C-1 | C-2 |
| MIDI 60 | C4 (middle C) | C3 |
| MIDI 127 | G9 | G8 |

## Play Row

The row under the keyboard holds what you press while playing.

### Oct

Transposes what you play by −3 to +3 octaves. The chosen octave's number is bright.

### Pedal

Holds the sustain pedal (CC 64) down on the output until you press it again. Use it for synths without a pedal, or for a drone under your playing. It is lit while down. If the zone's loop has the pedal down too, the pedal lifts only when both let go. Undo keeps it down. Deleting the zone, loading a scene or **Panic** lets it go. It isn't saved with the scene, and it isn't recorded.

### Hold Arp

This is the arpeggiator's **Hold**, placed here so you can reach it while playing. It shows while the arpeggiator is on. See [[Arpeggiator]].

### Swing

Shown while the sequencer or arpeggiator is on. Delays every other step. At 0 % the timing is straight, and higher values swing more. It applies to both the arpeggiator and the sequencer of this zone.

## Switches: Seq, Arp, Loop

These switch what the zone plays by itself. Each switch has a small light that glows green while it is on, and a few words about what it switches:

| Switch | Description |
|---|---|
| **Seq** | The step sequencer on/off, with its length ("Seq 16 steps"). See [[Sequencer]]. |
| **Arp** | The arpeggiator on/off, with its direction ("Arp Up"). See [[Arpeggiator]]. |
| **Loop** | The zone's loop on/off, with its length ("Loop 8 bars"). Dim while the zone has no loop. |

The **Loop** switch only switches a loop on and off. Loops are recorded in the Tracks view with **Rec** and **Dub**, or made from a take with **Loop n bars**. See [[Looper]]. A loop plays on while the zone is muted.

On a chords or bass zone the switch reads **Chords** or **Bass** with the chord sounding now, in place of **Seq** and **Arp**. See [[Chords Zones|Chords-Zones]].

While the clock runs, the switches can wait for the next bar. See [Switching in Time](#switching-in-time).

## Mini Lane

Under the switches, a zone with something to play shows a strip of what it plays. Behind the playhead is what it sent, your playing included. Ahead is what comes next from its sequence, its loop and a take playing along. Dashed notes won't sound, for example while **Seq** is off or when a step's condition will skip it. With the arpeggiator on, the sequence and loop show as a faint band, because they only feed the arpeggiator. A switch that is waiting for the next bar shows as a line where it will land, tagged with what it will do.

While the clock runs, a red **Take n** on the left of the lane says that what you play is being kept as that take.

On a zone that chords or bass zones follow, the lane also shows the key they heard (for example **D minor**), the zones following it ("to 2 3") and **Clear**. See [[Chords Zones|Chords-Zones]].

## Takes Row

Everything you play between **Start** and **Stop** is kept as a take. See [[Track View and Takes|Track-View-and-Takes]]. A zone with takes shows them in a row:

| Control | Description |
|---|---|
| **‹ Take n/m ›** | Browse the takes. **new** marks the take from the latest run. |
| Preview | The shown take's notes at a glance. |
| **Play along** | Plays the shown take along from bar 1 of every run, as if you played it. Chords zones follow it, and **Rec** can loop bars of it. Lit **Plays along** while on. It waits while the zone's loop plays. |
| **Delete** | Deletes the shown take. `Cmd+Z` (`Ctrl+Z` on Windows/Linux) brings it back. Not available while the clock runs. |

To make a loop from a take or edit its notes, use the Tracks view. See [[Track View and Takes|Track-View-and-Takes]] and [[Looper]].

## Folds and Panels

The bottom row of the card opens the zone's panels: **Sequencer**, **Arp**, **Controllers** and **Thru, Velocity, Program**. A fold shows its panel even while the feature is off, so you can set up an arpeggio before you switch **Arp** on. Each open panel sits in its own frame, headed by its name. Click the heading to hide it again. Showing and hiding panels is not an undo step.

Each panel's main tools sit in its heading:

| Panel | Tools in the heading |
|---|---|
| **Sequencer** | **Rec**, **Piano roll**. See [[Sequencer]]. |
| **Arp** | **Transpose**, **Hold**. See [[Arpeggiator]]. |
| **Controllers** | **Edit**, **Send all**. See [[CC Controllers]]. |

A chords or bass zone has only **Controllers**.

### Thru, Velocity, Program

![Thru, Velocity, Program](images/scr/zone-settings.png)

This panel sets what passes from your keyboard to the device, how hard notes play, and the program. A dot on the fold shows that Thru is set differently from a new zone. The program number shows on the fold when one is set.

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
| **Scale** | Scales note-on velocity (0–200 %; 100 % = as played) |

Fixed and Scale change note-ons only. Release velocity passes as it came.

**Send program**: the zone's program number (1–128), with optional **Bank MSB** and **LSB** sent before it. The program is sent when you press `Enter`, leave the field, or step with the arrow keys or the +/− buttons. That way you can step through a synth's sounds. Typing alone sends nothing, so typing 112 doesn't play programs 1 and 11 on the way. **Send** sends program and bank again, for example after you changed the sound on the synth itself. An empty field (**off**) sends nothing. The program also goes out when a scene loads and when the output device connects.

## In/Out Popup

Click the output in the top bar to open the popup.

![In/Out popup](images/scr/routing.png)

- **Port**: every output device as a button. "2 devices" next to a port means you named devices on two of its channels.
- **Channel on …**: the 16 channels of that port, each showing the name of the device you gave it.
- **Name the device on channel n…**: name the device on this port and channel, for example "Piano" for your synth on channel 3. The name shows on its channel button and on the zone's output, instead of port and channel. Names are saved with the scene.
- **Send clock**: sends MIDI clock and start/stop to this output. It is the same switch as the clock in the top bar.
- **› Input Global · MPE Off**: what the zone takes in, folded into one line. Click it to unfold:
  - **In**: **Global** takes the inputs chosen under **Setup → MIDI → In**. Choose a port to give this zone an input of its own, and a channel next to it (**All ch** for all). A zone with its own input ignores the global input selection.
  - **MPE**: for MPE keyboards, see [[MPE]].

The line opens by itself on a zone with its own input or MPE on.

## Zone Menu

The **⋯** button (or a right-click on the top bar):

| Entry | Description |
|---|---|
| **Change colour** | Gives the zone another color. |
| **Save zone to file…** | Saves the zone with its takes. **Load** adds the zones of such a file to your scene. See [[Scene Management]]. |
| **Import MIDI file as take…** | Brings a part of a MIDI file in as the zone's newest take. See [Track View and Takes](Track-View-and-Takes). |
| **Clear the loop’s MPE** | Shown when the zone's loop holds MPE expression. See [[MPE]]. |
| **Play chords** / **Play bass** | Makes the zone play chords or a bass line to another zone. Not offered on a zone that others follow. On a chords or bass zone: **Stop playing chords** / **bass**, and **Clear chord loop** when it has one. See [Chords Zones](Chords-Zones). |
| **Copy to arrangement** … | One entry for each of the other three arrangements. Copies this zone's settings from the current arrangement to that one. |
| **Delete zone…** | Deletes the zone after asking. |

## Switching in Time

While the clock runs, **M**, **S**, **Seq**, **Arp**, **Loop** and the **Chords** switch can wait for the next bar instead of switching at once, so a part drops in on the 1:

- **At next bar** in the top bar turns this on. **Setup → Switching → Zone switches at next** sets the boundary: bar, beat or 16th note. The chip then reads **At next beat** or **At next 16th**.
- A waiting switch blinks until it switches. Click it again to cancel.
- `Shift`-click does the opposite of the chip: switch at once while it's lit, wait while it's off.
- Key switches and Mackie Control buttons wait as well.

With the clock stopped, everything switches at once.

## Arrangements

Most zone settings are stored per arrangement: mute, solo, octave, Thru (what passes, velocity), arpeggiator, sequence, swing, and the loop with its switch. The zone's output, input, key range, program, controllers, name, color, takes and the take playing along are the same in all four. See [[Arrangements]].
