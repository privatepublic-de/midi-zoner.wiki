# MPE

MPE keyboards such as the ROLI Seaboard send every key on a channel of its own, so each finger can bend, slide and press on its own. A zone can take such a keyboard in two ways: pass it through to an MPE synth, or merge it onto one channel for a synth without MPE.

![MPE settings in the In/Out popup](images/scr/mpe.png)

Set it per zone in the In/Out popup: click the zone's output in its top bar, then the line **› Input … · MPE …** under **Send clock** to unfold it. Choose the keyboard under **In** and the mode under **MPE**. The line opens by itself on a zone with MPE on. The zone's output then ends in "MPE" (Pass through) or "MPE→n" (To one channel, n = the channel it merges onto).

An MPE zone takes every channel of its input. The MPE master channel is the zone's **In** channel when the zone has its own input, else the channel set for the global input under **Setup → MIDI → In**.

## Pass through

For a synth that speaks MPE. Each key goes out on the channel it came in on, so the synth plays it with its own expression. Messages on the master channel go out on the zone's channel.

- **Bend: keys ± → synth ±**: the keyboard's bend range and the synth's MPE bend range, in semitones. Each key's bend is converted, so the pitch follows your finger even when the two differ (48 → 48 leaves it unchanged).
- **Send MPE setup**: sends the MPE configuration (15 member channels) and the bend ranges to the synth. midi-zoner also sends it on startup, when the port connects, when you load a scene and when you switch to Pass through. Not every synth reacts to it. Some need MPE switched on in their own settings.

## To one channel

For a synth without MPE. Everything is merged onto the zone's channel. Bend, slide and pressure follow the **last key you hold**. When another key takes over, the pressure glides there over 150 ms instead of jumping.

- **Bend: keys ± → synth ±**: the keyboard's bend range and the synth's pitch bend range, in semitones.
- **Pressure**:
  - **Channel AT**: the pressure of the last key held, as channel aftertouch. With **AT→MW** in the zone's **Thru, Velocity, Program** panel it becomes mod wheel.
  - **Poly AT**: each held key's pressure as polyphonic aftertouch on its own note, for synths that take it.
  - **from** sets a threshold for both (0–120, default 80). Pressure below it counts as none, like the dead zone of an aftertouch keyboard. Just playing a Seaboard key already reads 50–100.
- **Slide → controllers on CC 74**: slide (moving your finger up and down the key) plays the zone's controllers that are learned to CC 74, like a hardware knob. Learn it in the [[CC Controllers]] editor by sliding on a key. Without such a controller slide isn't sent (CC 74 is the filter cutoff on many synths).

## On the keyboard strip

An MPE zone's keyboard strip grows taller and shows each key you play as a dot in the zone's color: sideways where the pitch is (including bend), up and down with slide, larger and brighter with more pressure. With **To one channel** the key being followed is a filled dot, the others rings.

## MPE in Takes and Loops

On an MPE zone, takes and recorded loops keep each key's own bend, slide and pressure. They keep it from before the note starts until a moment after you let go. Overdubs keep theirs too. The values are stored as your keyboard sent them. So the zone's bend ranges and pressure threshold apply on playback, and you can change them afterwards.

A loop plays its expression back on its own notes:

- **To one channel**: loop notes join the merge like keys. Your own keys win: while you hold a key, bend, slide and pressure follow you, and they go back to the loop when you let go.
- **Pass through**: each loop note gets a member channel of its own that none of your keys is using, so neither bends the other's notes. When all are taken, a loop note plays plain on the zone's channel.

A loop plays its expression only while MPE is on, the arpeggiator is off and the loop's **MPE** switch is on. You find that switch on the loop's chip in the Tracks view. Pick the loop, and the chip shows **MPE** when the loop holds expression. The switch is per arrangement, and a new loop starts with it on. To remove the expression for good, use **Clear the loop’s MPE** in the zone's **⋯** menu (one undo step).

A take playing along plays its notes without MPE expression, and turning a take into steps leaves it out.

### How it shows

- In the lanes (Tracks view and the cards' mini lanes), a note with pressure is filled brighter where you pressed harder.
- In the notes editor in the Tracks view dock, each note shows its bend as a white line through it. A take or loop with MPE also gets an **MPE** lane above **Velocity**. It shows pressure filled from the threshold up and slide as a dashed line. With notes selected, only theirs show. You can look at these but not draw them.

See [[Looper]] and [[Track View and Takes|Track-View-and-Takes]].

## Pedal, Wheels and Aftertouch in Takes and Loops

Every zone, MPE or not, keeps the controls you play on its channel in its takes and loops, as they went out to the synth. These are the sustain pedal, the mod wheel and other CCs that pass the zone's **Thru** settings, pitch bend with **Bend** on (on an MPE zone the master channel's) and channel aftertouch. A muted zone records none of it. The **Pedal** button isn't recorded, and neither are CCs that a learned controller takes.

When the loop plays, its pedal and yours add up. The pedal is down while either holds it down. A wheel, bend or aftertouch you hold off its rest position wins over the loop's. Let go and the loop's comes back. When the loop stops, its pedal lifts after the last notes have rung out.

In the lanes the pedal shows as a thin bar along the bottom where it is down. The notes editor has a row per control played (**Pedal**, **Mod**, **Bend**, **AT**, then CCs by number). See [[Looper]] for overdubbing them.

## Arpeggiator and Sequencer

These play on the zone's channel. With the arpeggiator on, pass-through drops the per-key expression.
