# MPE

MPE keyboards such as the ROLI Seaboard send every key on a channel of its own, so each finger can bend, slide and press on its own. A zone can take such a keyboard in two ways: pass it through to an MPE synth, or merge it onto one channel for a synth without MPE.

![MPE settings in the routing popup](images/scr/mpe.png)

Set it per zone in the routing popup (click the zone's output field), under **MPE**. The header's output field then shows "MPE" (or "MPE→n" when merged).

An MPE zone takes every channel of its input. The MPE master channel is the zone's **In** channel when the zone has its own input, else the channel set for the global input under **Setup → In**.

## Pass through

For a synth that speaks MPE. Each key goes out on the channel it came in on, so the synth plays it with its own expression; messages on the master channel go out on the zone's channel.

- **Bend: keys ± → synth ±**: the keyboard's bend range and the synth's MPE bend range, in semitones. Each key's bend is converted, so the pitch follows your finger even when the two differ (48 → 48 leaves it unchanged).
- **Send MPE setup**: sends the MPE configuration (15 member channels) and the bend ranges to the synth. midi-zoner also sends it on startup, when the port connects, when you load a scene and when you switch to Pass through. Not every synth reacts to it; some need MPE switched on in their own settings.

## To one channel

For a synth without MPE. Everything is merged onto the zone's channel; bend, slide and pressure follow the **last key you hold**. When another key takes over, the pressure glides there over 150 ms instead of jumping.

- **Bend: keys ± → synth ±**: the keyboard's bend range and the synth's pitch bend range, in semitones.
- **Pressure**:
  - **Channel AT**: the pressure of the last key held, as channel aftertouch. **from** sets a threshold (0–120, default 80): pressure below it counts as none, like the dead zone of an aftertouch keyboard, because just playing a Seaboard key already reads 50–100. With **Aftertouch > MW** in the zone's filters it becomes mod wheel.
  - **Poly AT**: each held key's pressure as polyphonic aftertouch on its own note, for synths that take it.
- **Slide** (moving your finger up and down the key) plays the zone's controllers that are learned to CC 74, like a hardware knob. Learn it in the [[CC Controllers]] editor by sliding on a key. Without such a controller slide isn't sent (CC 74 is the filter cutoff on many synths).

## On the keyboard strip

An MPE zone's keyboard strip grows taller and shows each key you play as a dot in the zone's color: sideways where the pitch is (including bend), up and down with slide, larger and brighter with more pressure. With **To one channel** the key being followed is a filled dot, the others rings.

## Arpeggiator, sequencer and takes

These play on the zone's channel. With the arpeggiator on, pass-through drops the per-key expression.
