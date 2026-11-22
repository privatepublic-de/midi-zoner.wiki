# Arrangements

midi-zoner has four global arrangements: **A**, **B**, **C** and **D**. Each is a snapshot of all zone settings. You can switch between them while playing, for example for verse, chorus, bridge and solo.

## What an Arrangement Stores

Per zone:

- Mute and solo
- Octave
- Thru: what passes, fixed velocity and velocity scaling
- All arpeggiator settings (direction, rate, octaves, pattern, hold, ratchet, taper) and swing
- The whole sequence (steps, length, division, drum lanes, parameter locks)
- The zone's loop, whether **Loop** is on, and whether the loop plays its MPE (see [[Looper]])
- For a chords or bass zone: whether it is on, all its chords settings and its chord loop (see [[Chords Zones|Chords-Zones]])

For the whole scene:

- The arrangement's **meter** (see below)

The same in all four arrangements:

- Output port and channel, input routing, MPE settings
- Key range
- Program and bank
- Controllers
- Name and color
- Takes and **Play along** (see [[Track View and Takes|Track-View-and-Takes]])
- Whether a zone plays chords or bass, and which zone it follows

## Switching Arrangements

Click **A / B / C / D** in the top bar, press `Z` / `X` / `C` / `V`, or use key switches or Mackie Control (see [[Hardware Control]]).

- **Clock stopped**: the switch happens at once.
- **Clock running**: the switch waits for the next bar of the playing arrangement, in its meter. You can make it wait for the next beat or 16th note instead (**Setup → Switching → A–D**). The chosen letter blinks until then.

On a switch:

- Notes of the outgoing arrangement end. Sequences and arpeggios start over from their first step in the new one, so first-cycle conditions apply again.
- A sequence being live-recorded stops recording, and a message says so.
- Each zone's loop starts over at bar 1 of the new arrangement.
- A loop being recorded or overdubbed closes at its nearest 1, as if you had pressed **Rec** or **Dub** again (see [[Looper]]).
- The take being recorded goes on, because a run is one take. The switch only marks where the new section began, in its own meter.
- Chords and bass zones start listening anew.

Zone switches that are waiting for the next bar (with **At next bar** lit in the top bar) land after the arrangement switch on the same bar, so they apply in the new arrangement.

## Copying

To copy an arrangement to another one for all zones, right-click **A**–**D** in the top bar and choose **Copy all zones → B** (or C, D). To copy only one zone's settings, use **Copy to arrangement …** in the zone's **⋯** menu.

A good start: set up A, copy it to B, then change B.

## Meters

Each arrangement has a meter, 4/4 unless you change it. The meter chip after the tempo in the top bar shows and sets the meter of the arrangement playing. You can also right-click **A**–**D** and choose a meter there. The choices are 4/4, 3/4, 2/4, 5/4, 7/4, 5/8 (3+2 or 2+3), 6/8, 7/8 (2+2+3 or 3+2+2), 9/8 and 12/8. The field below the list takes any other n/4 or n/8 with a grouping, for example `11/8 3+3+3+2`.

An arrangement in another meter than 4/4 shows it as a small superscript on its letter.

The meter sets:

- the metronome's beats and accent (in x/8 the click follows the groups, so 7/8 as 2+2+3 clicks three times per bar),
- the count-in,
- bar lines, bar numbers and the ruler in the Tracks view,
- where the looper's nearest 1 is, and the bars of loops and takes,
- where "next bar" is when switching arrangements and zones,
- the beat marks in the sequencer, the drum lanes, the arp pattern and the piano roll. The steps that start a beat get a line and their number, counting step 1 as the bar's 1. With 16th steps, that is every 6th step in 6/8, and after 4, 4 and 6 steps in 7/8 (2+2+3).

The meter does not change how the sequencer or the arpeggiator play. A 16-step pattern runs on in 7/8 and shifts against the bar, which can be exactly what you want. Changing a meter moves nothing that is already recorded.

## Live Performance Tips

- Use key switches on the lowest keys of your keyboard, or a Mackie Control surface, to switch arrangements without the mouse.
- Each arrangement has its own held arpeggio notes, so a section can bring its own chord.
- Each arrangement has its own loop per zone: record a loop in A, switch to B and record another, then switch back and forth.
- Mute and solo are per arrangement, so each section can have a different set of instruments listening to the keyboard. A zone's loop and sequence play on while it is muted. Switch **Loop** or **Seq** off to silence them.
