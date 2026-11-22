# Track View and Takes

midi-zoner is made for noodling. You don't need to arm anything. From Start to Stop, every zone records what you play into it. When you stop, that becomes a **take**. You decide afterwards what to do with it: make it the zone's loop, play along with it, quantize it or turn it into steps. The **track view** shows all of this on a timeline.

Switch to it with **Tracks** in the top bar or `Cmd+Shift+T` (`Cmd` is `Ctrl` on Windows and Linux).

![Track view while playing](images/scr/track-view-running.png)

## The Timeline

Each zone is a row: its header on the left and its lanes on the right, under a shared bar ruler. The header has two lines: **M**, **S**, the name, ⋯ and the drag handle, then **Seq** and **Arp**, **Loop** and **Rec** (see [[Looper]]), the output and an activity light. A zone with takes also shows a **Take** chip there (see [Play along](#play-along)). A chords or bass zone shows its chord switch in place of Seq and Arp (see [[Chords Zones|Chords-Zones]]).

The playhead stands still at about a third of the width, and the music scrolls past it:

- **Behind the playhead**: what the zone actually sent in this section, including what you played live.
- **Ahead of the playhead**: what is coming, as playback will decide it. The loop shows cycle by cycle, the sequence step by step. Dashed notes won't sound: a condition or chance skips them, a drum lane is muted, or the loop is off. Drum lanes get a row each.
- With the arp on, the notes it plays from show as a faint band. So do a sequence or loop that only feed the arp.
- Notes played with pressure (MPE) are brighter where you pressed harder. A held sustain pedal shows as a thin bar along the bottom of the lane.
- On chords and bass zones the chord names are written along the bottom of the lane.

Stopped, the playhead waits at bar 1. During a count-in the song comes in from the right and the ruler says **Count-in**.

The ruler counts the bars of the current arrangement, from its bar 1 and in its meter. **Each arrangement has its own song.** Switching arrangements while running starts the new arrangement at its bar 1.

| Control | Action |
|---|---|
| Sideways scroll (trackpad, or `Shift` + wheel) over the lanes or ruler | Look back through the song, up to the end of the longest take shown |
| **Follow** | Back to following the playhead (lit while following) |
| **− / +** | Zoom the timeline |
| Drag the handle in a header | Move the zone to another place in the list (the others shift) |
| Double-click the take lane | Open the shown take in the notes editor |
| Double-click the song lane | Open the piano roll (melodic sequence), the loop (Seq off) or the Sequencer tab |

The lanes are for looking and picking. You edit notes in the dock below.

## Selecting a Track and the Dock

![Track view, stopped, with the loop picked](images/scr/track-view.png)

Click a track to select it. It gets an amber edge. The selected track grows a thin strip over its notes. The strip holds one chip at a time, for what you picked: a take, the loop, or bars you picked (see below).

The **dock** at the bottom shows the selected zone's tabs:

| Tab | Contents |
|---|---|
| **Zone** | The zone's settings: octave, thru, program, pedal, key range |
| **Sequencer** | The step sequencer, grid and step editor side by side |
| **Arp** | The arpeggiator |
| **Controllers** | The zone's knobs and buttons for the synth |
| **Loop** / **Take n** / **Notes** | The notes editor for what is picked in the lanes. The tab is named after it: **Loop**, **Take 3**, or **Notes** when nothing is picked (see [Editing notes](#editing-notes)) |

On a chords or bass zone a **Chords** tab takes the place of Sequencer and Arp (see [[Chords Zones|Chords-Zones]]).

A dimmed tab means the feature is off for that zone. Open it and it offers **Turn on**. **Seq** and **Arp** in a track header switch the feature and open its tab. Clicking a tab only selects it. Drag the top edge of the dock to make it taller. A double-click on the edge resets it. To fold the dock, use the chevron on the right or double-click the empty part of its bar.

## Takes

Every run (Start → Stop) records what you play into each zone, after its octave shift. A muted zone records nothing, and notes played during a count-in aren't recorded. At Stop the run becomes the zone's newest take. Switching arrangements during a run doesn't end the take. It carries on and remembers where each arrangement began and its meter. So its bars stay the bars you played. A very long run is split into several takes.

Each zone keeps its **last 16 takes**. Takes are not part of the scene, which keeps undo, arrangement switches and saving quick. midi-zoner stores them separately on this computer and finds them again when you start it. When you save a scene or a zone to a file, its takes go into the file with it (see [[Saving and Loading|Scene-Management]]).

### The take lane

A track with takes gets a second lane above, named **Takes**. While running it shows what is being recorded: once you play, a red **Take n** says it is being kept as that take. After Stop it shows the take you are looking at in a dashed frame, from bar 1. The song lane below is named after what plays by itself, for example "Loop · Take 2 along · Seq" or "Loop off".

Click the shown take to **pick** it (an amber frame). The strip shows its chip:

| Chip button | Action |
|---|---|
| **‹ ›** | An earlier or later take |
| **Take n/m · 6 bars ▾** | Choose from all takes, newest first with their length and time. "new" marks the take of the latest run |
| **Loop 6 bars** | The whole take becomes the zone's loop in this arrangement, replacing the loop there (see below) |
| **Play along** | Play this take along from bar 1 of every run (lit **Plays along**, see [Play along](#play-along)) |
| **Quantize** | Quantize this take, see [Quantize](#quantize) |
| **To steps** | Turn this take into steps, see [Takes to steps](#takes-to-steps) |
| **Delete** | Delete this take (`Cmd+Z` brings it back) |

![Browsing to Take 2 and looping it](images/scr/anim-take-to-loop.gif)

### Loop n bars

**Loop n bars** names how long the loop will be. Hover it and the take lane outlines the bars it loops in amber and hatches the bars it sets aside. It loops from the bar of the take's first note to the bar line after its last. A first bar holding only a pick-up into the next 1 isn't counted as a bar of the loop. The loop then starts at that 1 and the pick-up goes at its end, as when you record with Rec. It works while running too. The loop then comes in at the next bar line. Takes longer than 64 bars can't be looped whole. Pick the bars you want instead.

The loop stays linked to its take, so you can move and resize it on the take later. See [The loop as a window on its take](Looper#the-loop-as-a-window-on-its-take).

### Picking bars

Drag over the take lane to pick some of its bars. They snap to the take's own bars (`Alt`: beats). The rest of the take dims and the picked bars get grips. Drag an edge to adjust them. A tag shows the length. The chip then offers:

| Button | Action |
|---|---|
| **Loop n bars** | These bars become the zone's loop in this arrangement, with the pick-up before them |
| **Quantize** | Quantize these bars of the take |
| **To steps** | Turn these bars into steps |

`Esc` lets go of the picked bars.

### Takes on the cards

In the cards, a zone with takes shows a takes row under its mini lane: **‹ Take n/m ›** (with "new" on the take of the latest run), a small preview, **Play along** and **Delete**. While running, the row stays put, and **Delete** is greyed out until you stop. You make loops from takes in the Tracks view.

## Play Along

**Play along** plays the shown take as if you were playing it again: from bar 1 of every run, over and over. Use it for a long take or an imported MIDI file you want to jam over:

- It sounds through the zone like your own playing (unless the zone is muted or soloed out).
- Chords and bass zones following this zone hear it and play to it, reading it a bar ahead (see [[Chords Zones|Chords-Zones]]).
- **Rec** can loop bars of it, just as if you played them (see [[Looper]]).
- It isn't recorded into a new take.
- While the zone's loop plays, the take is quiet, because the loop has taken over. Switch **Loop** off to bring the take back.
- It keeps going across arrangement switches, and newer takes never push it out of the 16.

Switch it in the take chip, the cards' takes row, or with the **Take n** chip in the Tracks header. Switched on while running, it starts at the next bar line.

## Import MIDI File as Take

A zone's ⋯ menu has **Import MIDI file as take…**. Pick a Standard MIDI File (format 0 or 1). If it holds several parts (tracks and channels), a menu lists them with their names, note counts and ranges. Pick one. It becomes the zone's newest take, shaped like a recorded one:

- It runs from the bar of its first note to the bar line after its last, with the file's time signatures as its bars.
- The current arrangement takes the file's meter, and with the internal clock its tempo.
- Bends, aftertouch, the mod wheel, sustain and other played controllers come along. Setup messages (bank, volume, pan) are left out.

It is one undo step. From there it's a take like any other: play along with it, loop bars of it, or edit its notes.

## Editing Notes

![The notes editor on a take](images/scr/take-editor.png)

The notes tab in the dock is a piano roll for what you picked: the zone's **loop** or a **take**. Pick it in the lanes (or double-click the take lane), then open the tab. It opens with every note in view. A loop's pick-up notes are tagged "pick-up".

| Action | How |
|---|---|
| Add a note | Click on an empty spot |
| Select | Click a note; drag a box (`Shift`/`Cmd` add); `Cmd+A` |
| Move | Drag a note (time and pitch), or arrow keys |
| Length | Drag a note's right edge |
| Velocity | Drag the bars in the velocity lane |
| Copy, cut, paste, duplicate | `Cmd+C`, `Cmd+X`, `Cmd+V`, `Cmd+D` |
| Delete | `Backspace` or **Delete** |
| Zoom | **Zoom − / +** (or `Cmd` + wheel), **Show all** |

The length of a take or loop stays as it is. Pasted notes past its end are left out. `Space` still plays and stops, and `Cmd+Z` undoes. Each gesture is one undo step. You can edit while the music plays. On the loop you also see the playhead.

The toolbar:

- **Grid** (1/4 … 1/32 with triplets, or Off): new notes and lengths snap to it. Moves go by whole grid steps (`Alt`: free).
- **Quantize take** / **Quantize loop** / **Quantize selection** with a strength (100, 75, 50, 25 %): moves note starts toward the grid. It moves the selected notes, or all notes when none are selected.
- **Loop these bars** (takes only): the bars around the selected notes become the zone's loop, with the pick-up before them.

Under the notes, a take or loop played on an MPE zone has an **MPE** lane: pressure filled in, slide as a dashed line, and the bend as a white line through each note. A lane with a row per control played (**Pedal**, **Mod**, **Bend**, **AT**, CCs) shows the pedal and wheels. Both are for looking only. Moving notes doesn't move them. See [MPE, pedal and wheels in loops](Looper#mpe-pedal-and-wheels-in-loops).

## Quantize

**Quantize** (on the take chip or on picked bars) opens a panel in the dock. midi-zoner finds the grid your playing fits best (1/4 to 1/32, with triplets). It also finds out whether you played with swing. Then it moves each note's start toward its step:

- **Into**: **The take** moves the take's notes onto the grid. **Steps** turns them into a sequence instead (see below).
- **Grid**: the detected one is marked "(detected)". You can pick another.
- **Strength** (10–100 %): how far notes move toward the grid. Less than 100 % keeps some feel. Lengths stay.
- **Swing**, **Keep n%**: shown when swing was detected. Lit, it keeps the off-beats late. Off, it moves them to the straight grid.

The panel tells you how far the notes will move, in milliseconds. The lane previews where each one lands. **Quantize** applies it to the take (one undo step). **Cancel** (`Esc`) leaves it as it was.

## Takes to Steps

**To steps** turns a take (or picked bars) into the zone's sequence for this arrangement. A phrase you improvised becomes steps you can edit:

- The panel shows the detected grid. You can pick another one.
- The **Mode** is **Notes** or **Drums**. Drums gives one lane per pitch, up to 12.
- When it found swing, **Set n%** sets the zone's **Swing** to it.
- It tells you what you'll get (steps, chords, notes merged). It also tells you if the result doesn't fit (more than 256 steps, or 64 in drum mode).
- The lane previews the steps.
- **Convert** replaces the zone's sequence for this arrangement and switches **Seq** on. The take stays.

## Mini Lanes in Cards

The cards show a small version of the lane under each header. It shows 3½ bars and always follows the playhead. Behind the playhead you see what was sent, ahead of it the sequence and the loop. See [Mini lane](Zones#mini-lane).

See also: [[Looper]], [[Zones]], [[MPE]], [[Chords Zones|Chords-Zones]], [[Hardware Control]].
