# Sequencer

Each zone has a step sequencer. The **Seq** switch in the zone header turns it on and off and shows its length ("Seq 16 steps", with the lanes for drums). It needs a running clock. See [[Clock and Sync]].

Each arrangement keeps its own sequence, so A can play a different pattern than B.

(`Cmd` is `Ctrl` on Windows and Linux.)

## Opening the Sequencer

- **Cards:** the **Sequencer** fold under the keyboard opens the panel right below, whether the sequencer is on or off. Its heading repeats the length and adds "· off" while Seq is off. Click the heading to hide the panel again. Showing and hiding is not an undo step.
- **Tracks:** select the zone and open the dock's **Sequencer** tab (see [[Track View and Takes|Track-View-and-Takes]]). If the sequencer is off, the dock says so and shows a **Turn on** button.

![Sequencer with step 4 selected](images/scr/seq-melodic.png)

A chords zone or bass zone has no sequencer. Its chords take Seq's place. See [[Chords Zones|Chords-Zones]].

## Notes and Drums

**Notes | Drums** at the start of the toolbar switches the mode:

|             | Notes (melodic)          | Drums                 |
| ----------- | ------------------------ | --------------------- |
| Steps       | up to 256                | up to 64 per lane     |
| Polyphony   | several notes per step   | one hit per lane      |
| Lanes       | —                        | 1–12                  |
| Pitch       | from what you play       | one note per lane     |

## Tools

In cards, **Rec** and **Piano roll** sit in the panel's heading. In the Tracks dock they are icons in the toolbar.

| Control | Description |
|---|---|
| **Steps** / **Lanes** | Number of steps (melodic) or of drum lanes (drums) |
| Step length | From 2/1 (two whole notes) to a 32nd-note triplet, dotted values included |
| **‹ ›** | Move the whole sequence one step left or right |
| **Transpose** | Transpose the selected steps, or all of them, by semitones or an octave (melodic) |
| **Adjust** | Repeat (double length), Half speed, Third speed, Velocity 133 %, Velocity 75 %, Legato, Staccato, Euclidean distribution (the last three melodic only) |
| Clear (list icon with ✕) | Clear the whole sequence |
| **Rec** | Record what you play into the running sequence (melodic), see [Live Recording](#live-recording) |
| **Piano roll** | Open the sequence in the [piano roll](#piano-roll) (melodic) |

Right-click the panel for **Copy sequence**, **Paste sequence** and **Clear complete sequence**. Copy and paste carry a sequence to another zone or arrangement.

## Steps

Click a step to select it. `Shift`-click adds a step, and a drag adds the steps with notes it passes. When several steps are selected, you edit them together. Clicking a selected step clears the selection. The selection lasts while you work in this zone's sequencer, and in its controllers for [parameter locks](#parameter-locks). A click anywhere else or `Esc` clears it.

Steps with notes are lit, empty ones dark. While the sequence plays, a mark follows the current step. A die marks a step that plays by chance. A dot marks a step with parameter locks.

**Beat marks** follow the arrangement's meter. The steps that start a beat carry a line and their number. With 16ths, that is every 4th step in 4/4 and every 6th in 6/8. In 7/8 (2+2+3) the marks come after 4, 4 and 6 steps. The step length counts too, so with 8ths in 4/4 every 2nd step is marked. See [[Arrangements]] for setting a meter.

**Right-click** a step: **Copy step** (or the selected steps), **Paste steps**, **Clear step**, **Clear parameter locks**, **Clear complete sequence**.

### Entering notes

Select a step and play. The notes you play go into the step. With **Add new notes** on, they are added to the step's notes instead of replacing them. With **Advance** on, the selection moves to the next step after each entry, for quick step input.

### Step settings

The selected step's settings show below the grid:

| Setting | Description |
|---|---|
| Notes | The step number and its notes. Select the step and play to replace them. |
| **Velocity** | Velocity of the step's notes |
| **Length** | How many steps the notes last (ties over several steps) |
| **Gate** | How long the step's notes sound (staccato to legato) |
| **Chance** | Chance the step plays (0–100 %) |
| **Condition** | When the step plays, see below |
| **Ratchet** | Repeat the note within the step. Set the count (×2 … ×8), the **Rate** (time between repeats, 1/8 down to one clock tick) and **Δ Vel** (each repeat louder or quieter) |
| **Locks** | Controller values for this step, and **Slide**, see [Parameter Locks](#parameter-locks) |
| **← →** | Move the step left or right (if there's room) |
| **✕** | Clear the step |
| **Apply to all** | Copy one of this step's settings (step length, gate length, condition, chance) to every step with notes |

### Conditions

| Condition | Plays |
|---|---|
| **always** | every time |
| **Prev.** | if the step before it played |
| **Not prev.** | if the step before it did not play |
| **1st** | only in the first cycle |
| **Not 1st** | in every cycle except the first |
| **1 : 2** … **8 : 8** | in one cycle out of N: "2 : 4" plays in the 2nd of every 4 cycles |

While the sequence runs, steps with a condition show whether they play this time. Dimmed steps are skipped, and a green corner marks steps that play. Chance is decided ahead for each run, so the mini lanes and the track view show exactly which steps will play. Skipped steps are dashed.

## Swing

The zone's **Swing** delays every other step, for a shuffle. It sits in the play row under the zone's keyboard and shows while Seq or Arp is on. 0 % is straight, and higher values swing more. Swing applies to the arpeggiator too and is stored per arrangement. See [Zones](Zones#swing).

## Live Recording

Press **Rec** while the sequence runs. What you play is written into the steps as the playhead passes them. Press it again to stop. Recording also ends when you stop the clock, switch arrangements, switch Seq off, mute the zone or select a step.

Even without recording, everything you play while the clock runs is kept as a take, and a take can become a sequence afterwards (**To steps**). See [[Track View and Takes|Track-View-and-Takes]].

## Piano Roll

![Piano roll](images/scr/piano-roll.png)

**Piano roll** opens the melodic sequence in a large editor sheet over the cards. Its header shows **Piano roll**, the zone's name, **Play**, **Select all**, **Delete**, undo and redo (naming the step they undo) and **Done**. Below the notes are a velocity lane and the step settings of the selected notes.

| Action | How |
|---|---|
| Add a note | Click on an empty spot |
| Select | Click a note; drag a box over notes (`Shift`/`Cmd` add to the selection); `Cmd+A` or **Select all** |
| Move | Drag a note, or the arrow keys (`Shift`: 4 steps left/right, an octave up/down) |
| Length | Drag a note's right edge |
| Copy, cut, paste | `Cmd+C`, `Cmd+X`, `Cmd+V` (pastes after the copied notes, then after each paste) |
| Duplicate | `Cmd+D` (after the selection) |
| Delete | `Backspace`, **Delete**, or double-click a note |
| Velocity | Drag the bars in the velocity lane |
| Undo / redo | `Cmd+Z` / `Cmd+Shift+Z` |

Notes moved onto an empty step take their step settings along. A step that already has notes keeps its own settings. The step numbers and beat lines follow the meter, as in the panel.

Changes apply at once. **Play** (or `Space`) starts and stops the clock, so you can edit while listening. **Done**, `Esc` (after clearing a selection) or a click outside only close the sheet.

## Parameter Locks

![A step with parameter locks: the controllers show the locked values](images/scr/param-locks.png)

A step can set controller values while it plays, for example a filter opening on one step only, or a different decay on the last hit. The controllers are the zone's [[CC Controllers]].

**To lock a value:** select one or more steps, then move a controller. In cards, open both the **Sequencer** and **Controllers** panels, then drag a knob or click a button or selector entry. You can also turn a hardware knob learned to the controller. The value becomes a lock on those steps, and it is sent so you hear it. Locked knobs show a red arc, dashed when the selected steps differ. The step's **Locks** row lists its locks with their values; click ✕ on one to remove it. Steps with locks have a dot.

- A lock holds until the next step that plays without it. Then the controller goes back to its own value.
- **Slide** (in the Locks row) makes locked values glide there over the step instead of jumping.
- While the sequence plays and no step is selected, knobs follow the values the locks send, marked with a green dot.
- On Stop the controllers return to their own values. On Start they begin from their own values.
- A step can hold locks without notes.
- Locks belong to the controller's CC or NRPN address, so they survive reordering the controllers or switching to another preset for the same device. Locks for an address the zone has no controller for stay in the step, dimmed, and are not sent.
- Right-click a step and choose **Clear parameter locks** to remove all of its locks.

## Drum Mode

![Drum mode](images/scr/seq-drum.png)

In drum mode each lane plays one note (one drum sound).

- Click a step to set a hit and select it. Double-click a hit, or `Shift`-click it, to clear it. `Alt`-click selects a step without adding a hit.
- **M** and **S** mute and solo a lane. Type a short name for a lane in its name field.
- The chevron between the lane names and the steps shows the lanes' settings: **Note** (0–127, or click the field and play a key on your keyboard), **Len** (steps in this lane), shift **‹ ›** and **E** (Euclidean). The **E** slider sets the number of hits and spreads them evenly over the lane. Moving it refills the lane and replaces its hits.
- Each lane can have its own length, so lanes can run against each other in polyrhythms.
- Right-click a lane for **Copy lane pattern**, **Paste lane pattern** and **Clear lane**.

Hits have the same step settings as melodic steps (velocity, chance, condition, ratchet, locks).
