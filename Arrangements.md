# Arrangements

midi-zoner has four global arrangements: **A**, **B**, **C**, and **D**. Each arrangement is a snapshot of all zone settings — you can switch between them instantly during a performance.

## What an Arrangement Stores

Switching arrangements changes **per-zone**:

- Enabled / muted state
- Solo state
- Octave transposition
- All filter settings (mod, sustain, CC, pitch bend, aftertouch, program change)
- Velocity scaling and fixed velocity
- All arpeggiator settings (direction, pattern, hold, ratchet, strum taper, euclidean params, swing)
- The entire step sequence (steps, length, division, drum lanes)

**Not changed** by arrangements (global zone identity):

- Output port and channel
- Note range
- CC controllers
- Label and color

## Switching Arrangements

Click the **A / B / C / D** buttons in the toolbar, or use the keyboard shortcuts **Z / X / C / V**.

**When the clock is stopped**: the switch happens immediately.

**When the clock is running**: the switch is quantized — it takes effect on the next quantization boundary to avoid mid-sequence jumps. The target arrangement button shows a "pending" indicator until the switch happens.

The current arrangement is shown in the **arrangement indicator** in the toolbar. A pending switch shows both the current and upcoming arrangement letters.

### Quantization Setting

The **quantization** dropdown next to the arrangement buttons sets the boundary resolution (e.g. every bar, every 2 bars, every beat). Choose a finer value for faster switching or a coarser one to always land on a musical boundary.

## Key Switches

When **Key Switches** is enabled (toggle in the toolbar), incoming MIDI notes in the range C-2 to G0 (notes 0–19) are intercepted and used to control zones and arrangements — they are not forwarded to any zone.

Note names use the **middle C = C4** convention. See [[Zones#note-naming-convention]] if your hardware uses a different octave numbering.

| MIDI note | Range | Action |
|---|---|---|
| C-1 to G-1 | 0–7 | Toggle mute on zones 1–8 |
| G#-1 to D#0 | 8–15 | Toggle sequencer on zones 1–8 |
| E0 to G0 | 16–19 | Select arrangements A / B / C / D |

Press the **?** button next to the Key Switches toggle to view the full note table.

> Key switches work from any active MIDI input — the key switch note range sits below the lowest standard playing range (C-1 is below C0 on most keyboards), so it typically doesn't interfere with normal playing.

## Live Performance Tips

- Set up each arrangement for a different section of your song (verse, chorus, bridge, solo).
- Use key switches on a foot controller or the lowest keys of your master keyboard to switch arrangements hands-free.
- Enable **Hold** on arpeggiators and latch your notes before switching — the arpeggio continues through the switch.
- Mute and solo states are per-arrangement, so you can have different instruments active in each section.
