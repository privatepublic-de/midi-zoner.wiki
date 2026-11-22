# Clock and Sync

The arpeggiator, the sequencer, takes and loops need a running MIDI clock. midi-zoner can make its own or follow an external one, and can send its clock to your other gear.

## Clock Source

Choose under **Setup → Clock from**.

### Internal clock

**midi-zoner internal**: set the tempo with **BPM** in the top bar (30–240) and press **Start** (or `Space`). The internal clock is timed by the computer's audio system. It is solid, but not as tight as a dedicated hardware clock.

### External clock

Choose a MIDI input that sends clock. midi-zoner follows its clock, Start, Stop and Continue. The top bar shows the clock input's name in place of Start. Click it to change the source. The BPM field shows the tempo it measures, grayed out. Count-in is hidden.

- If the external clock stops sending ticks without a Stop, sounding notes ring out, and playback continues in place when the ticks come back.
- Ticks without a Start never start playback (some devices keep ticking after Stop).

If the chosen clock device is missing (not plugged in), it stays chosen. The selector shows "⚠ name (missing, internal clock)" and the internal clock stands in. When the device comes back, it takes over at once if stopped, otherwise at the next Stop.

## Sending Clock

### Clock to

**Setup → Clock to** opens a list of outputs. Tick the ones that get MIDI clock and start/stop.

- The lock icon next to a port sends it clock only, without start/stop. That keeps tempo-synced delays and LFOs locked even while the transport is stopped.
- **Send clock**: **Always**, or **Only when playing**.

### Per zone

You can also switch clock for a zone's output right where you set the output:

- In the zone's In/Out popup, **Send clock** sits beside the device name.
- On a card, the clock button right after the output does the same, and is lit while that output gets clock.

Both switch the output port in the same list as **Setup → Clock to**, so zones that share a port share the setting.

## Transport

- **Start** (`Space`) sends MIDI Start to the clock outputs. Sequences, arps and loops play, and every zone you play records a take.
- **Stop** sends MIDI Stop. Notes that are sounding ring out for the rest of their length instead of being cut, and each zone you played into gets a new take.
- A MIDI Start from an external clock while already running restarts from bar 1.
- While the clock runs and **At next bar** is lit, a zone's switches wait for the next bar (or beat, or 16th, see **Setup → Switching**). See [[Zones#switching-in-time]].
- **Panic** sends "All notes off" on every output, in case a note hangs.

## Metronome

- **Click** in the top bar: a click on every beat while the clock runs. Its light flashes on the beat either way, green on the first beat of the bar.
- **Count-in**: before Start, the clock runs one or two bars of clicks, then starts. The Start button reads **Count 1**, **Count 2** … with the beats. Stopping during the count-in cancels it. Notes you play during the count-in are not recorded. Count-in works for the Start button, `Space`, and Play from MMC or a Mackie surface. It works with the internal clock only. With an external clock, the clock source decides where bar 1 is, so use its own count-in.

Beats and accents follow the arrangement's meter (see [[Arrangements#meters]]). In 6/8 or 7/8 the click marks the beat groups, with the accent on the bar.

**Setup → Metronome** sets the sound:

| Setting | Description |
|---|---|
| **Count-in** | 1 or 2 bars |
| **Volume** | Click volume (0: silent, for example for the MIDI click only) |
| **Audio out** | The audio device for the click; the system output by default |
| **MIDI out** | Also send the click as MIDI notes, for example to a drum machine. **Channel** and **Notes** (accent and beat) appear once a port is chosen |

Metronome settings are kept on the computer and aren't saved with the scene.
