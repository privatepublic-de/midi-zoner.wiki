# Arpeggiator

Each zone has its own arpeggiator. Enable it with the **Arp** button in the zone header.

The arpeggiator needs a clock signal to run. Set **Clock** to INTERNAL and press **Start** (or `Space`), or connect an external MIDI clock device (and start it). See [[Clock and Sync]].

> When the arpeggiator is enabled, played notes appear as black rectangles in the note range bar. The highlighted ones are the notes currently sounding.

![Arpeggiator section](images/scr/arp.png)

## Direction

The **Direction** dropdown controls the order in which held notes are played:

| Direction | Behavior |
|---|---|
| **Up** | Ascending pitch order |
| **Down** | Descending pitch order |
| **Up / Down** | Ascend then descend, alternating |
| **Random** | Random order each step |
| **Order** | Play notes in the order they were pressed |
| **Strum ↓** | Fast descending sweep across all held notes |
| **Strum ↑** | Fast ascending sweep across all held notes |
| **Strum ↕** | Alternating strum direction on each trigger |

### Strum Modes

Strum modes simulate a guitar-like strum: all held notes are triggered in rapid succession rather than simultaneously. The **Taper** slider (0–100%) gradually reduces velocity across the strum — 0% means all notes at equal velocity, 100% means a strong taper toward silence.

## Division

Note value for each arpeggio step, from whole note down to 32nd-note triplet.

## Octaves

Span the arpeggio across 1–4 octaves above the held notes.

## Repeat

Re-trigger the same note on every step even if it hasn't been released (double-strike effect).

## Hold

Latch the arpeggiated notes even after you release the keys.

- While Hold is active, playing a new chord (release all keys first, then press new ones) replaces the latched notes.
- The small **t** button inside Hold enables **transpose mode**: pressing a single key while Hold is on transposes the entire latched chord by the interval between that key and the original root. The current transposition interval is shown next to the t button. The held notes are not replaced.

> Tip: enable Hold, enter a chord, then turn off **R** (Receive) for that zone. The arpeggio continues playing while you perform on other zones without accidentally changing the latched notes.

## Len

Gate length — how long each note is held as a percentage of the step length. 100% = full step length, 33% = one third.

## Chance

Probability that any given step actually plays (0–100%). At 100% every step fires; lower values create rhythmic gaps.

## Taper

Only visible in Strum modes. Gradually reduces velocity across the strum sweep (0–100%).

## Ratchet

Subdivides a step into multiple rapid triggers.

- **Ratchet Prob**: probability that a step gets ratcheted (0–100%).
- **Ratchet Count**: how many times the note repeats within the step (2×, 3×, or 4×).

## Pattern

The pattern bar shows which steps in the arpeggio cycle are active. Click any dot to toggle it. The playhead moves across active steps while the arpeggio runs. The default pattern is 8 steps, all on.

### Euclidean Pattern Generator

Click the edit button to the right of the pattern bar to open the generator overlay. The overlay closes automatically after a short timeout when you move the mouse away.

Enter **hits** and **length** (e.g. 7 in 12) to distribute hits as evenly as possible — this is the [Euclidean rhythm](https://en.wikipedia.org/wiki/Euclidean_rhythm) algorithm. Good starting points: 3 in 8, 5 in 8, 7 in 12, 5 in 16.

- Hits range: 1–32. Length range: 2–32.
- Equal numbers (e.g. 16 in 16) produce a plain on-beat pattern with all steps active.
- Press **OK** to apply.

The overlay also contains **◀ ▶** buttons to shift the current pattern one step left or right — useful for rotating a generated or hand-edited pattern to a different phase.
