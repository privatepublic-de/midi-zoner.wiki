# Clock and Sync

The arpeggiator and step sequencer both require a MIDI clock signal to run. midi-zoner can generate its own clock or follow an external one.

## Selecting a Clock Source

Use the **Clock** dropdown in the toolbar to choose the source.

### Internal Clock

Select **INTERNAL** from the Clock dropdown. Set the **BPM** (30–240) and press **Start** to begin. Press `Space` as a keyboard shortcut for Start/Stop.

The internal clock is generated via the Web Audio API, which gives solid timing — but it is not as tight as a dedicated hardware clock or a DAW's MIDI engine. For critical sync situations, an external clock source is recommended.

### External Clock

Select a connected MIDI device from the Clock dropdown. midi-zoner will follow the MIDI clock (0xF8), start (0xFA), stop (0xFC), and continue (0xFB) messages from that device.

The current tempo detected from the external clock is shown in the BPM display (read-only while external clock is active).

> Note: the BPM and Start controls are disabled while an external clock device is selected.

## Clock Output Routing

midi-zoner can forward MIDI clock and transport messages to output devices — useful for keeping hardware sequencers, drum machines, or other devices in sync.

### Per-zone clock send

In a zone's I/O routing popup (click the routing display in the zone header), enable the **Clock** toggle on the Out row to send clock to that zone's output port.

### Global clock output

A dedicated clock output window (accessible from the toolbar) lets you select which output ports receive clock regardless of zone assignments. Use this for devices that aren't associated with any zone.

### Clock send mode

The **Send clock** option controls when clock messages are transmitted:

- **Always**: send clock continuously whenever the clock is running.
- **Only when playing**: send clock only after a Start message (i.e. when the sequencer/arpeggiator is actually running).

## Transport and Start/Stop

- **Start** (`Space`): begin sending clock ticks. Arpeggiators and sequencers start on the next tick.
- Pressing Start sends a MIDI Start message (0xFA) to all clock output ports.
- Stopping sends a MIDI Stop message (0xFC).
- The **Panic** button (toolbar) sends All Notes Off to all outputs — use this if notes get stuck after stopping.
