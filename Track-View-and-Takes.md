# Track View and Takes

midi-zoner is made for noodling: nothing needs to be armed. While the clock runs, every zone records what you play into it. When you stop, that becomes a **take**, and you decide afterwards what to keep. The **track view** is where you see it.

Switch to it with **Tracks** in the top bar or `Cmd+Shift+T`.

![Track view while playing](images/scr/track-view-running.png)

## The Timeline

Each zone is a row: its header on the left (M, S, name, Seq, Arp, Trk, CC, output) and a lane on the right, under a shared bar ruler. The playhead stands still at about a third of the width and the music scrolls past it:

- **Behind the playhead**: what the zone actually sent in this run, including what you played live.
- **Ahead of the playhead**: what comes, step by step, as the sequencer will play it. Dashed notes won't sound (a condition or chance skips them, or a drum lane is muted). Drum lanes get a row each.
- With the arpeggiator on, the notes it plays from show as a faint band.

Stopped, the playhead waits at bar 1.

The ruler counts bars of the current arrangement, from its bar 1: **each arrangement has its own song**. Switching arrangements while running starts the new arrangement at its bar 1.

| Control | Action |
|---|---|
| Sideways scroll (trackpad, or `Shift` + wheel) | Look back through the song |
| **Follow** | Back to following the playhead |
| **− / +** | Zoom the timeline |
| Drag on the ruler | Set a loop range (see [Loop](#loop)) |
| **Loop** | Loop on/off |
| Drag ⠿ | Reorder tracks |

## Selecting a Track and the Dock

Click a track to select it (an amber frame). The **dock** at the bottom shows the selected zone's tabs:

| Tab | Contents |
|---|---|
| **Sequencer** | The zone's sequencer, grid and step settings side by side |
| **Arp** | The arpeggiator |
| **Controllers** | The controller panel |
| **Track** | Octave, Thru, Program, Pedal, key range, and the list of takes |
| **Notes** | The note editor for a take (see [Editing notes](#editing-notes)) |

A dimmed tab means the feature is off for that zone; opening it offers **Turn on**. **Seq** and **Arp** in a track header switch the feature and open its tab, **CC** opens the Controllers tab. Drag the top edge of the dock to make it taller (double-click resets), and fold it with the chevron on the right.

Double-click a lane to open the piano roll (melodic sequence) or the Sequencer tab.

## Takes

![Takes after Stop](images/scr/track-view.png)

While the clock runs, a zone records the notes you play into it (after its octave shift). A muted zone records nothing. A take ends with its section, at Stop or when you switch arrangements, and runs from the bar of its first note to the bar where it ended. Notes played during a count-in are not recorded.

A track that recorded something gets a second, upper lane: the **last-run lane**. While running it shows the take being recorded ("Recording"), after Stop the latest take in a dashed frame ("Take 2/2").

The selected track's strip shows a chip for that take:

| Chip button | Action |
|---|---|
| **‹ ›** | Flip through the takes of this session (newest first) |
| **Keep** | Keep the whole take: it moves into the song lane below |
| **Edit** | Open it in the Notes tab |
| **Quantize** | Quantize it, see [Quantize](#quantize) |
| **To steps** | Turn it into a sequence, see [Takes to steps](#takes-to-steps) |

**Keep only a part**: after Stop, drag over the last-run lane to pick a stretch (snaps to beats; `Shift`: bars, `Alt`: free), then **Keep** it as a take of its own.

Unkept takes last for the session (up to 64); kept takes are saved with the scene.

### Playing kept takes

Kept takes sit in the song lane and play at their place in the song every time you run the arrangement, while the zone's **Trk** is lit. Keeping a take switches **Trk** on; with **Trk** off they are drawn faded and stay silent. Like sequences, kept takes play even when the zone is muted: mute only stops the keyboard.

Kept takes may overlap, like overdubs on a looper: they all play. While takes overlap, the song lane splits into a band per layer.

### Editing kept takes

After Stop (one undo step each):

- **Click** a take to select it; `Esc` deselects.
- **Drag** it to move it in time, or onto another track's lane to move it to that zone.
- **Drag an edge** to trim it. Trimming hides notes without deleting them, so the take can grow back.
- `Cmd`-click cuts it in two at that point.
- `Backspace` deletes it.

Snapping as above: beats, `Shift` bars, `Alt` free.

### The take list

The **Track** tab lists the takes of the arrangement: kept ones by position, then the unkept ones, newest first, each with a preview and **Keep**, **Edit**, **Quantize**, **To steps** (and **Delete** for kept takes). Click a row to show that take in the lane.

## Editing Notes

![The take editor](images/scr/take-editor.png)

The **Notes** tab is a piano roll for a take: the selected kept take, or the take shown in the last-run lane. Open it with **Edit** or a double-click on a take. Editing an unkept take keeps it.

| Action | How |
|---|---|
| Add a note | Click on an empty spot |
| Select | Click a note; drag a box (`Shift`/`Cmd` add); `Cmd+A` |
| Move | Drag a note (time and pitch), or arrow keys (`Shift`: a beat / an octave) |
| Length | Drag a note's right edge (applies to all selected notes) |
| Velocity | Drag the bars in the velocity lane |
| Copy, cut, paste, duplicate | `Cmd+C`, `Cmd+X`, `Cmd+V`, `Cmd+D` |
| Delete | `Backspace` or **Delete** |
| Trim the take | Drag its edges in the ruler |

**Grid** (1/4 … 1/32 with triplets, or Off) sets the step for adding notes and lengths; moved notes keep their distance to the grid (`Alt`: free). **Quantize take** quantizes the selection, or the whole take, with the strength next to it. **Loop take** sets the loop range to the take. You can edit while the music plays.

## Quantize

**Quantize** opens a panel in the dock. midi-zoner finds the grid your playing fits best (1/4 to 1/32, with triplets) and whether you played with swing, and moves each note's start toward its step:

- **Strength** (10–100 %): how far notes move toward the grid. Less than 100 % keeps some feel.
- **Keep n %**: when swing was detected, lit sends notes to the swung steps, off to the straight ones.
- **Into**: **The take** quantizes the notes; **Steps** turns the take into a sequence instead (see below).
- A kept take changes in place; an unkept take or a stretch is kept as a new, quantized take.

The lane previews where each note will land before you apply.

## Takes to Steps

**To steps** turns a take (or a picked stretch) into the zone's sequence for this arrangement, so a phrase you improvised becomes a loop:

- The panel shows the detected grid (you can pick another one), **Notes** or **Drums** (drums: one lane per pitch, up to 12), and the swing it found, which you can apply to the zone's **Swing**.
- It tells you if the result doesn't fit (more than 256 steps, or 64 in drum mode).
- The lane previews the steps, with a line from each played note to its step.
- **Convert** replaces the zone's sequence for this arrangement, switches **Seq** on and **Trk** off, and keeps the take.

## Loop

Each arrangement can loop a range of bars:

- **Drag on the ruler** to draw a loop (snaps to bars, `Alt` to beats). Drag its edges to resize it, its middle to move it.
- **Loop** switches it on and off. Without a range, it loops the 4 bars from the playhead.
- Start and an arrangement's entry run from bar 1 into the loop; once the song reaches the loop's end it jumps back to its start.
- Each pass becomes a take of its own, so you can flip through the passes with ‹ › and keep the best one.
- Sequences keep running across the jump.

The lanes are shaded outside the loop.

## Mini Lanes in Cards

The cards show a small version of the lane under each header (3½ bars, always following): behind the playhead what was sent, ahead the sequence and kept takes. See [[Zones#mini-lane]].
