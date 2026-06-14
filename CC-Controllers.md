# CC Controllers

Each zone can have any number of custom CC controllers. They send MIDI Control Change messages to the zone's output device. Show them with the **CC** button in the zone header.

The default controllers are **Volume** (CC 7) and **Wheel** (CC 1).

## Sending Values

- Click the **send** button (arrow icon, top-right of the CC section) to immediately send all current controller values to the output device. Useful after loading a scene or switching a patch.

## Adding and Reordering

- **+**: add a new controller (opens the editor for the new one).
- Drag controllers left or right with the arrow buttons in the editor.
- Click the **✕** button in the editor to remove a controller.

## Controller Types

Click a controller to open its editor and choose a type:

### Rotary (Unipolar)
A standard knob sending CC values 0–127. The arc starts at the bottom-left and sweeps clockwise to the bottom-right.

### Rotary (Bipolar)
A center-detent knob. The center position sends value 64 (displayed as 0). Rotating left sends 0–63 (displayed as -64 to -1), right sends 65–127 (displayed as +1 to +63).

### Rotary 14-bit and Rotary 14-bit Bipolar
High-resolution versions of the above. Sends two CC messages per change: a coarse **MSB** and a fine **LSB**. Useful for smooth pitch, filter cutoff, or any parameter that sounds stepped at 7-bit resolution.

- Set the **MSB CC#** and **LSB CC#** separately in the editor.

### Button Bank
A row of 8 buttons, each sending a specific CC value when pressed. Good for preset selection, mode switching, or any parameter with discrete states.

- Set a **label** and **value** (0–127) for each button independently.

### Note-to-CC
Converts incoming note events to CC messages instead of forwarding them as notes. Two independent mappings:

- **Note# → CC#**: the MIDI note number (0–127) is sent as a CC value on the configured CC number.
- **Velocity → CC#**: the note velocity (0–127) is sent as a CC value on a second CC number.

Leave either mapping at "—" to disable that conversion.

### Spacer
A visual separator — no MIDI output. Use it to group related controllers.

## Editing a Controller

Click any controller to open the editor popup.

| Field | Description |
|---|---|
| **Name** | Label shown above the knob |
| **Type** | Controller type (see above) |
| **Color group** | Visual color grouping (Standard, A, B, C, D) |
| **Out CC#** | CC number to send |
| **In CC# (MIDI Learn)** | Click, then move a hardware control to detect its CC number automatically |
| **Min / Max** | Map the knob's 0–127 range to a narrower output range |
| **Steps / Snap** | Restrict to discrete steps. Enter a count (e.g. `8` for 8 equal steps) or a comma-separated list of exact values (e.g. `0,32,64,96,127`) |

## Interacting with Knobs

- **Drag** up/down on a knob to change its value.
- Hold **Shift** while dragging for fine control (slower movement).
- **Right-click** the CC section header to send all current values immediately.
