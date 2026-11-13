# Clock and Sync

The arpeggiator, the sequencer and takes need a running MIDI clock. midi-zoner can make its own or follow an external one, and can send its clock to your other gear.

## Clock Source

Choose under **Setup → Clock from**.

### Internal clock

**midi-zoner internal**: set the tempo with **BPM** in the top bar (30–240) and press **Start** (or `Space`). The internal clock is timed by the computer's audio system: solid, but not as tight as a dedicated hardware clock.

### External clock

Choose a MIDI input that sends clock. midi-zoner follows its clock, Start, Stop and Continue; the top bar shows **External clock** in place of Start and BPM (click it to change the source).

- If the external clock stops sending ticks without a Stop, sounding notes ring out, and playback continues in place when the ticks come back.
- Ticks without a Start never start playback (some devices keep ticking after Stop).

If the chosen clock device is missing (not plugged in), it stays chosen: the selector shows "⚠ name (missing, internal clock)" and the internal clock stands in. When the device comes back it takes over: at once when stopped, otherwise at the next Stop.

## Sending Clock

### Clock to

**Setup → Clock to** opens a list of outputs: tick the ones that get MIDI clock and start/stop.

- The lock icon next to a port sends it clock only, without start/stop. That keeps tempo-synced delays and LFOs locked even while the transport is stopped.
- **Send clock**: **Always**, or **Only when playing**.

### Per zone

The clock icon in a zone's header sends clock and start/stop to that zone's output device as well.

## Transport

- **Start** (`Space`) sends MIDI Start to the clock outputs and starts all arpeggiators, sequencers and takes.
- **Stop** sends MIDI Stop. Notes that are sounding ring out for the rest of their length instead of being cut, and the takes recorded in this run appear.
- A MIDI Start from an external clock while already running restarts from bar 1.
- **Panic** sends "All notes off" to all outputs, in case a note hangs.

## Metronome

- **Click** in the top bar: a click on every beat while the clock runs. Its light flashes on the beat either way, green on the first beat of the bar.
- **Count-in**: before Start, the clock runs one or two bars of clicks, then starts. The Start button counts down meanwhile. Internal clock only: with an external clock, the clock source decides where bar 1 is, so use its own count-in.

Beats and accents follow the arrangement's meter (see [[Arrangements#meters]]) and the loop.

**Setup → Metronome** sets the sound:

| Setting | Description |
|---|---|
| **Count-in** | 1 or 2 bars |
| **Volume** | Click volume (0: silent, for example for the MIDI click only) |
| **Audio out** | The audio device for the click; the system output by default |
| **MIDI out** | Also send the click as MIDI notes, for example to a drum machine. **Channel** and **Notes** (accent and beat) appear once a port is chosen |

Metronome settings belong to the computer, not to the scene.
