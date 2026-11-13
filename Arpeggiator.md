# Arpeggiator

Each zone has its own arpeggiator. Switch it on with **Arp** in the zone header.

The arpeggiator needs a running clock: press **Start** (or `Space`) with the internal clock, or start your external clock. See [[Clock and Sync]].

![Arpeggiator](images/scr/arp.png)

While the arpeggiator is on, the notes it plays from are marked on the zone's keyboard strip, and the mini lane shows what it played.

## Arp (direction)

The order in which the held notes are played:

| Direction | Behavior |
|---|---|
| **Up** | Ascending |
| **Down** | Descending |
| **Up / Down** | Up, then down |
| **Random** | Random order |
| **Order** | In the order you pressed the keys |
| **Strum ↓** | A fast downward sweep over all held notes |
| **Strum ↑** | A fast upward sweep over all held notes |
| **Strum ↕** | Alternating up and down sweeps |

### Strum and Taper

The strum directions play all held notes in quick succession, like a strummed guitar, instead of one note per step. With a strum direction, **Taper** (0–100 %) makes each note of the sweep quieter than the one before: 0 % keeps all notes equal.

## Rate

The length of one arpeggio step, from a whole note down to a 32nd-note triplet.

## Octaves

Spreads the arpeggio over 1–4 octaves above the held notes.

## Repeat

Plays every note twice.

## Hold

Keeps the arpeggio going after you let go of the keys. With Hold on, playing a new chord (after releasing all keys) replaces the held notes. **H** in the top bar turns Hold off on all zones.

## Transpose

With Hold on, **Transpose** turns the next key you play into a transposition of the held arpeggio instead of a new chord. The amount in semitones shows next to it: drag it up or down or scroll to change it, double-click to reset it to 0.

> Tip: hold a chord, then mute the zone with **M**. The arpeggio keeps playing (mute only stops the keyboard), and you can play on other zones without changing it.

## Gate

How long each note sounds, as a share of the step: 100 % is the full step, 50 % half of it.

## Chance

The probability that a step plays (0–100 %). Lower values leave random gaps.

## Ratchet

Repeats a step quickly within its length. The slider sets the probability that a step is ratcheted (0–100 %), the menu next to it how many times it repeats (2×, 3× or 4×).

## Pattern

The pattern decides which steps play. Click a cell to switch it on or off, or drag over several. Double-click resets the pattern to 8 steps, all on. A mark under the pattern follows the playing step.

**Hits in length** (for example **5 in 8**) spreads the hits as evenly as possible over the length: a [Euclidean rhythm](https://en.wikipedia.org/wiki/Euclidean_rhythm). Hits go from 1 to 32, the length from 2 to 32. Good starting points: 3 in 8, 5 in 8, 7 in 12, 5 in 16.

The **‹ ›** buttons beside the pattern rotate it one step left or right.

## Swing

The zone's **Swing** (in the settings row at the bottom of the card) also swings the arpeggiator. See [[Zones#swing]].
