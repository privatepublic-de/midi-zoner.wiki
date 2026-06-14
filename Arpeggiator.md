# Arpeggiator

Each zone has its own arpeggiator. Enable it with the **Arp** button in the zone header.

The arpeggiator needs a clock signal to run. Set **Clock** to INTERNAL and press **Start** (or `Space`), or connect an external MIDI clock device. See [[Clock and Sync]].

> When the arpeggiator is enabled, played notes appear as black rectangles in the note range bar. The highlighted ones are the notes currently sounding.

## Direction

The **Direction** dropdown controls the order in which held notes are played:

| Direction | Behavior |
|---|---|
| **Up** | Ascending pitch order |
| **Down** | Descending pitch order |
| **Up/Down** | Ascend then descend, alternating |
| **Random** | Random order each step |
| **Order** | Play notes in the order they were pressed |
| **Strum Down** | Fast descending sweep across all held notes |
| **Strum Up** | Fast ascending sweep across all held notes |
| **Strum Alt** | Alternating strum direction on each trigger |

### Strum Modes

Strum modes simulate a guitar-like strum: all held notes are triggered in rapid succession rather than simultaneously. The **Taper** slider (0–100%) gradually reduces velocity across the strum — 0% means all notes at equal velocity, 100% means a strong taper toward silence.

## Timing and Length

- **Division**: note value for each arpeggio step (whole note to 32nd-note triplet).
- **Octs**: span the arpeggio across 1–4 octaves above the held notes.
- **Len** (Gate Length): how long each note is held as a percentage of the step length. 100% = full step, 33% = one-third.
- **Prob** (Probability): chance that any given step actually plays (0–100%). At 100% every step fires; lower values create rhythmic gaps.

## Repeat and Ratchet

- **Repeat**: re-trigger the same note every step even if it hasn't been released (double-strike effect).
- **Ratchet Prob**: probability that a step gets subdivided into multiple rapid triggers.
- **Ratchet Count**: how many times the note repeats within the step (2×, 3×, or 4×).

## Hold

**Hold** latches the arpeggiator notes even after you release the keys.

- While Hold is active, playing a new chord (releasing all keys first, then pressing new ones) replaces the latched notes.
- **Transpose mode**: enable the small **t** button inside the Hold control. Pressing a single key while Hold is on transposes the latched chord by the interval between that key and the root note — the held notes are not replaced.

> Tip: enable Hold, enter a chord, then turn off **R** (Receive) for that zone. The arpeggio continues playing while you perform on other zones without accidentally changing the latched notes.

## Pattern

The pattern bar below the direction controls shows which steps in the arpeggio pattern are active. Click any dot to toggle it on or off. The playhead marker moves across active steps as the arpeggio runs.

The default pattern is 8 steps, all on.

### Euclidean Pattern Generator

Click the gear icon to the right of the pattern bar to open the generator.

Enter **hits** and **length** (e.g. 7 in 12) to distribute hits as evenly as possible across the pattern length — this is the [Euclidean rhythm](https://en.wikipedia.org/wiki/Euclidean_rhythm) algorithm. Good starting points: 3 in 8, 5 in 8, 7 in 12, 5 in 16.

- The first number must be smaller than the second.
- Use equal numbers (e.g. 16 in 16) to get a plain pattern of that length.
- Press **OK** to apply.

Use the **◀ ▶** buttons to shift the generated or hand-edited pattern one step left or right.
