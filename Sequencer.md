# Sequencer

Each zone has a step sequencer. Switch it on with **Seq** in the zone header. It needs a running clock, see [[Clock and Sync]].

Each arrangement keeps its own sequence, so A can play a different pattern than B.

![Sequencer with a selected step](images/scr/seq-melodic.png)

## Notes and Drums

**Notes | Drums** at the start of the toolbar switches the mode:

|             | Notes (melodic)          | Drums                 |
| ----------- | ------------------------ | --------------------- |
| Steps       | up to 256                | up to 64 per lane     |
| Polyphony   | several notes per step   | one hit per lane      |
| Lanes       | —                        | 1–12                  |
| Pitch       | from what you play       | one note per lane     |

## Toolbar

| Control | Description |
|---|---|
| **Steps** / **Lanes** | Number of steps (melodic) or of drum lanes (drums) |
| Division | Step length, from a whole note to a 32nd-note triplet |
| **‹ ›** | Move the whole sequence one step left or right |
| **Transpose** | Transpose by semitones or an octave: the selected steps, or all of them |
| **Adjust** | Repeat (double length), Half speed, Third speed, Velocity 133 %, Velocity 75 %, Legato, Staccato, Euclidean distribution (the last three melodic only) |
| Clear | Erase the whole sequence |
| Record (red dot) | Record what you play into the running sequence |
| Piano roll | Open the sequence in the piano roll (melodic) |

## Steps

Click a step to select it, drag over steps to select several, click outside the sequencer or press `Esc` to deselect. A selection of several steps is edited together.

Steps with notes are lit, empty ones dark. While the sequence plays, a mark follows the current step.

**Right-click** a step: copy, paste, clear it, clear its parameter locks, or clear the whole sequence.

### Entering notes

Select a step and play: the notes you play go into the step. With **Add new notes** on they are added to the step's notes instead of replacing them; with **Advance** on the selection moves to the next step after each entry, for quick step input.

### Step settings

The selected step's settings show below the grid:

| Setting | Description |
|---|---|
| Notes | The step's notes, each with its velocity. Select the step and play to replace them. |
| **Velocity** | Loudness of the step |
| **Length** | How many steps the note lasts (ties over several steps) |
| **Gate** | How much of its length the note sounds (staccato to legato) |
| **Chance** | Probability that the step plays (0–100 %) |
| **Condition** | When the step plays, see below |
| **Ratchet** | Repeat the note within the step: count (×2 … ×8), **Rate** (time between repeats, 1/8 down to one clock tick) and **Δ Vel** (each repeat louder or quieter) |
| **Locks** | Controller values for this step, see [Parameter locks](#parameter-locks) |
| **← →** | Move the step left or right (if the neighbor is empty) |
| **✕** | Clear the step |
| **Apply to all** | Copy one of this step's settings (length, gate, condition, chance) to every step with notes |

### Conditions

| Condition | Plays |
|---|---|
| **always** | every time |
| **Prev.** | if the step before it played |
| **Not prev.** | if the step before it did not play |
| **1st** | only in the first cycle |
| **Not 1st** | in every cycle except the first |
| **1 : 2** … **8 : 8** | in one cycle out of N: "2 : 4" plays in the 2nd of every 4 cycles |

While the sequence runs, steps with a condition show whether they will play this time: dimmed steps are skipped, a green corner marks steps that play. Chance is decided per run, so the track view and the mini lanes show exactly which steps will play.

## Live Recording

Press the record button while the sequence runs: what you play is written into the steps as the playhead passes them. Recording stops when you switch arrangements.

Even without recording, everything you play while the clock runs is kept as a take, and a take can become a sequence afterwards. See [[Track View and Takes|Track-View-and-Takes#takes-to-steps]].

## Piano Roll

![Piano roll](images/scr/piano-roll.png)

The piano roll button opens the melodic sequence full-window, with a velocity lane and the step settings of the selected notes below.

| Action | How |
|---|---|
| Add a note | Click on an empty spot |
| Select | Click a note; drag a box over notes (`Shift`/`Cmd` add to the selection); `Cmd+A` selects all |
| Move | Arrow keys (`Shift`: a beat, or an octave) |
| Copy, cut, paste | `Cmd+C`, `Cmd+X`, `Cmd+V` (pastes after the copied notes) |
| Duplicate | `Cmd+D` (after the selection) |
| Delete | `Backspace` or **Delete** |
| Velocity | Drag the bars in the velocity lane |

Notes moved onto an empty step take their step settings along. **Play** in the header starts and stops the clock (`Space` works too), and changes apply at once: **Done**, `Esc` or a click outside only close the panel.

## Parameter Locks

![A step with parameter locks](images/scr/param-locks.png)

A step can set controller values while it plays: a filter opening on one step only, a different decay on the last hit. The controllers are the zone's [[CC Controllers]].

**To lock a value:** select one or more steps, then move a controller in the zone's panel (with the mouse or a hardware knob that is learned to it). The value becomes a lock on those steps and is sent so you hear it. Locked knobs show a red arc (dashed when the selected steps differ). The step's **Locks** row lists its locks; click ✕ on one to remove it. Steps with locks have a dot.

- A lock holds until the next step that plays without it; then the controller goes back to its own value.
- **Slide** glides to the locked values over the step instead of jumping.
- While the sequence plays and no step is selected, knobs follow the values the locks send (a green dot).
- On Stop the controllers return to their own values.
- A step can hold locks without notes.
- Locks belong to the controller's CC or NRPN address, so they survive reordering the controllers or switching to another preset for the same device. Locks for an address the zone has no controller for stay in the step, dimmed, and are not sent.

## Drum Mode

![Drum mode](images/scr/seq-drum.png)

In drum mode each lane plays one note (one drum sound).

- Click a step to set a hit and select it; double-click a hit to clear it. `Alt`-click selects a step without adding a hit.
- **M** and **S** mute and solo a lane.
- The ▸ between lane names and steps expands the lane settings: note number, lane length, shift ‹ › and **E** (Euclidean fill). To learn a note, click the note field and play a key.
- Each lane can have its own length, so lanes can run against each other in polyrhythms.
- Right-click a lane for copy lane, paste lane and clear lane.

Hits have the same step settings as melodic steps (velocity, chance, condition, ratchet, locks).
