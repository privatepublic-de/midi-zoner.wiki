# Arrangements

midi-zoner has four global arrangements: **A**, **B**, **C** and **D**. Each is a snapshot of all zone settings, and you can switch between them while playing, for example verse, chorus, bridge and solo.

## What an Arrangement Stores

Per zone:

- Mute and solo
- Octave
- Thru: what passes, fixed velocity and velocity scaling
- All arpeggiator settings (direction, rate, octaves, pattern, hold, ratchet, taper) and swing
- The whole sequence (steps, length, division, drum lanes, parameter locks)
- The kept takes (each arrangement has its own song, see [[Track View and Takes|Track-View-and-Takes]]) and whether **Trk** plays them

For the whole scene:

- The arrangement's **meter** (see below)
- Its **loop range** in the track view

The same in all four arrangements:

- Output port and channel, input routing, MPE settings
- Key range
- Program and bank
- Controllers
- Name and color

## Switching Arrangements

Click **A / B / C / D** in the top bar, press `Z` / `X` / `C` / `V`, or use key switches or Mackie Control (see [[Hardware Control]]).

- **Clock stopped**: the switch happens at once.
- **Clock running**: the switch waits for the next bar of the playing arrangement (or beat, or 16th note: **Setup → Switching → A–D**). The chosen letter blinks until then.

On a switch, notes of the outgoing arrangement end, sequences and arpeggios continue in the new one, and the takes being recorded end and start anew.

## Copying

Right-click **A**–**D** in the top bar to copy that arrangement to another one, for all zones. To copy only one zone's settings, use **Copy to Arrangement …** in the zone's **⋯** menu.

A good start: set up A, copy it to B, then change B.

## Meters

Each arrangement has a meter, 4/4 unless you change it. Right-click **A**–**D** and choose one: 4/4, 3/4, 2/4, 5/4, 7/4, 5/8 (3+2 or 2+3), 6/8, 7/8 (2+2+3 or 3+2+2), 9/8, 12/8. The field below the list takes any other n/4 or n/8 with a grouping, for example `11/8 3+3+3+2`.

An arrangement in another meter than 4/4 shows it as a small superscript on its letter.

The meter sets:

- the metronome's beats and accent (in x/8 the click follows the groups, 7/8 = 2+2+3 clicks three times per bar),
- the count-in,
- bar lines and numbers in the track view, and snapping of loops and takes,
- where "next bar" is when switching arrangements and zones.

It does not change the sequencer or the arpeggiator: a 16-step pattern runs on in 7/8 and shifts against the bar, which can be exactly what you want. Changing a meter moves nothing that is already recorded.

## Live Performance Tips

- Use key switches on the lowest keys of your keyboard, or a Mackie Control surface, to switch arrangements without the mouse.
- Each arrangement has its own held arpeggio notes, so a section can bring its own chord.
- Mute and solo are per arrangement, so each section can have a different set of instruments listening to the keyboard.
