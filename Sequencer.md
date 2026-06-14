# Sequencer

Each zone has a step sequencer. Show it with the **Seq** button in the zone header. The sequencer needs a clock to run — see [[Clock and Sync]].

![Sequencer — melodic mode](images/scr/seq-melodic.png)

## Melodic vs Drum Mode

Toggle between modes with the mode button in the sequencer header — it reads **Notes** in melodic mode and **Drums** in drum mode.

|             | Melodic                 | Drum                |
| ----------- | ----------------------- | ------------------- |
| Max steps   | 256                     | 64 per lane         |
| Polyphony   | Multiple notes per step | One note per lane   |
| Lanes       | —                       | 1–12 lanes          |
| Note source | Played or recorded live | Fixed note per lane |

## Sequencer Settings

| Control               | Description                                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| **Steps**             | Number of steps in the sequence (1–256 melodic, 1–64 drum)                                            |
| **Division**          | Step resolution (whole note to 32nd-note triplet)                                                     |
| **Lanes** (drum only) | Number of drum lanes (1–12)                                                                           |
| **◀ ▶**               | Shift all steps one position left or right                                                            |
| **Transpose**         | Shift all note pitches up or down (±1 to ±12 semitones)                                               |
| **Adjust sequence**   | Batch operations: Double, 1/2 slower, 1/3 slower, Velocity 133%, Velocity 75%, Euclidean Distribution |
| **Clear all**         | Erase the entire sequence                                                                             |
| **Rec**               | Toggle live recording                                                                                 |

## Step Grid

Click a step to select it. Click a selected step to deselect. **Drag** across multiple steps to select a range — the selection can then be edited as a group (velocity, gate, condition, chance) or copied via right-click.

- **Double-click** a drum step to clear it (drum mode only).
- **Right-click** a step or the grid for copy/paste/clear options.

Empty steps are shown dimly; steps with notes are highlighted. The playhead moves across the grid while the sequencer is running.

## Per-Step Controls

When a step is selected, a detail panel appears below the grid.

### Notes

The notes panel shows which pitches are in this step. During live recording, played notes are captured here. With **Add notes** enabled, new notes are appended instead of replacing existing ones.

### Velocity, Gate, Length

- **Velocity**: note volume for this step (1–100%).
- **Length**: how many steps the note spans (ties across multiple steps).
- **Gate**: how much of the step length the note actually sounds (0–100%). Lower values give a more staccato feel.

### Chance and Condition

- **Chance**: probability this step fires (0–100%). At 100% it always plays.
- **Condition**: rule for when this step plays:

| Condition               | When it plays                          |
| ----------------------- | -------------------------------------- |
| Always                  | Every cycle                            |
| If previous played      | Only if the previous step fired        |
| If previous didn't play | Only if the previous step did not fire |
| 1st cycle only          | Only on the very first loop iteration  |
| Not 1st cycle           | Every cycle except the first           |
| Every N cycles          | Once every N repetitions               |

### Ratchet

Ratchet subdivides a step into multiple rapid triggers:

- **Count**: how many times the note triggers within the step (1–8).
- **Rate**: the subdivision between triggers (e.g. 1/2, 1/4, 1/8).
- **Vel delta**: velocity change per repeat (positive = gets louder, negative = fades).

### Other Per-Step Actions

- **◀ ▶**: move this step one position left or right (if the adjacent slot is empty).
- **Clear step**: erase this step.
- **Apply to all**: copy this step's gate/length/condition/chance to every active step in the sequence.
- **Advance**: automatically advance to the next step after entering a note — useful for quick step-input.

## Live Recording

Press **Rec** while the sequencer is running. Notes you play on the keyboard are written into the steps as the playhead moves past them. The current step is highlighted in red.

- Recording stops automatically when you switch arrangements.
- Use **Add notes** to layer notes onto existing steps rather than replacing them.

## Drum Mode

![Sequencer — drum mode](images/scr/seq-drum.png)

In drum mode each lane corresponds to one MIDI note (a drum hit).

**Per-lane controls:**

| Control       | Description                                                                 |
| ------------- | --------------------------------------------------------------------------- |
| Enable toggle | Mute/unmute this lane                                                       |
| Solo          | Solo this lane                                                              |
| Note selector | Which MIDI note this lane triggers. **MIDI learn**: click the note field to activate learn mode (field highlights), then play a note on your keyboard — the note number is captured immediately and the field flashes to confirm. Click away to cancel. |
| Euclidean     | Distribute N hits evenly across the lane length                             |
| ◀ ▶           | Shift the step pattern within this lane left or right (rotates the pattern) |

Click any step in a lane to toggle it on or off. The lane length can differ from other lanes, allowing polyrhythmic drum patterns.

### Expanding Lane Controls

Click the **▶** chevron — a vertical button spanning all lanes between the lane labels and the step grid — to expand per-lane controls: note number, lane length, pattern shift buttons, and the Euclidean fill button. Click again to collapse back to the compact step-only view.

## Copy and Paste

Right-click on a step for step-level operations:

- **Copy step / Paste step**: copy a single step's contents to another position.
- **Clear step**: erase this step.
- **Clear all**: erase the entire sequence.

Right-click on a drum lane for lane-level operations (drum mode):

- **Copy lane / Paste lane**: copy a lane's entire step pattern.
- **Clear lane**: erase all steps in this lane.
