# Arpeggiator

Each zone has its own arpeggiator. Switch it on with the **Arp** switch on the zone's card. The **Arp** fold at the bottom of the card shows its settings, whether it is on or not, so you can set it up first.

The arpeggiator needs a running clock. Press **Start** (or `Space`) with the internal clock, or start your external clock. See [[Clock and Sync]].

![The Arp panel](images/scr/arp.png)

While the arpeggiator is on, the notes it plays from are marked on the zone's keyboard strip, and the mini lane shows what it played. The panel's heading repeats the direction ("Arp Up / Down"), with "· off" while the arpeggiator is off.

With the arpeggiator on, the zone's sequence and loop don't sound by themselves. Their notes feed the arpeggiator as if you held them. A chords or bass zone has no arpeggiator.

## In the Heading

### Hold

Keeps the arpeggio going after you let go of the keys. With Hold on, playing a new chord (after releasing all keys) replaces the held notes. Hold is in three places:

- **Hold** in the panel's heading.
- **Hold Arp** in the card's play row, so you can reach it while playing. It shows while the arpeggiator is on.
- **H** in the top bar, which turns Hold off on all zones.

### Transpose

With Hold on, **Transpose** makes the next key you play transpose the held arpeggio instead of starting a new chord. While it is on, the amount in semitones shows next to it. Drag it up or down or scroll to change it. Double-click to reset it to 0.

> Tip: hold a chord, then mute the zone with **M**. The arpeggio keeps playing, because mute only stops your keyboard. Now you can play on other zones without changing it.

## Direction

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

The strum directions play all held notes in quick succession, like a strummed guitar. The other directions play one note per step.

## Rate

The length of one arpeggio step, from two whole notes (**2/1**) down to a 32nd-note triplet (**1/32t**). A dot marks dotted lengths, a **t** triplets.

## Octaves

Spreads the arpeggio over 1–4 octaves above the held notes.

## Repeat

Plays every note twice.

## Gate

How long each note sounds, as a share of the step: 100 % is the full step, 50 % half of it.

## Chance

The probability that a step plays (0–100 %). Lower values leave random gaps.

## Ratchet

Repeats a step quickly within its length. The slider sets the probability that a step is ratcheted (0–100 %). The menu next to it sets how many times it repeats (**2×**, **3×** or **4×**).

## Taper

With a strum direction, **Taper** takes Ratchet's place. It sets how much quieter each note of the sweep gets than the one before (0–100 %). 0 % keeps all notes equal.

## Pattern

The pattern decides which steps play. Click a cell to switch it on or off, or drag over several. Double-click resets the pattern to 8 steps, all on. A mark under the pattern follows the playing step. Small ticks under the cells show where the beats fall at the arpeggiator's rate, in the arrangement's meter.

**Hits in length** (for example **5 in 8**) spreads the hits as evenly as possible over the length. This is a [Euclidean rhythm](https://en.wikipedia.org/wiki/Euclidean_rhythm). Hits go from 1 to 32, the length from 2 to 32. Good starting points: 3 in 8, 5 in 8, 7 in 12, 5 in 16.

The **‹ ›** buttons beside the pattern shift it one step left or right.

## Swing

The zone's **Swing** (in the card's play row, under the keyboard) also swings the arpeggiator. See [[Zones#swing]].
