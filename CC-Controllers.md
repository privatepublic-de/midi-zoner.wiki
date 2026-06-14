# CC Controllers

Each zone can have any number of custom CC controllers. They send MIDI Control Change messages to the zone's output device. Show them with the **CC** button in the zone header.

The default controllers are **Volume** (CC 7) and **Wheel** (CC 1).

![CC controllers](images/scr/mz-controllers.png)

## Interacting with Knobs

- **Drag down** to increase a value, **drag up** to decrease it.
- Hold **Shift** while dragging for fine control (approximately 10× slower).
- **Right-click** a controller to open the context menu:
  - **Edit CC controllers** — open the editor for this controller.
  - **Send all CC values** — immediately send all current controller values to the output device. Useful after loading a scene or switching a patch.

## Adding and Reordering

- **+**: add a new controller (the editor opens immediately for the new one).
- In the editor, use the **◀ ▶** arrow buttons to move the controller left or right. Hold **Shift** to jump 4 positions at a time.
- Click **✕** in the editor to remove the controller (asks for confirmation).

## Controller Types

Click a controller to open its editor and choose a type. The editor shows only the fields relevant to the selected type.

### Rotary (Unipolar)
A standard knob sending values 0–127. The arc sweeps 270° from bottom-left to bottom-right.

### Rotary (Bipolar)
A center-detent knob. Center position sends value 64 (displayed as 0). Left of center: values 0–63 (displayed as −64 to −1). Right of center: values 65–127 (displayed as +1 to +63).

### Rotary 14-bit and Rotary 14-bit Bipolar
High-resolution versions using two CC messages per change: a coarse **MSB** and a fine **LSB**, giving a 16384-step range. The internal value space is 0–16383 (bipolar: centered at 8192).

Set the **MSB CC#** and **LSB CC#** separately in the editor.

### Button Bank
A row of up to 8 buttons, each sending a specific CC value when pressed. Buttons with no label or value set are hidden automatically.

Set a **label** and **value** (0–127) for each button in the editor.

### Note-to-CC
Converts incoming note events to CC messages. Two independent mappings:

- **Note# to CC#**: the MIDI note number (0–127) becomes the CC value.
- **Velocity to CC#**: the note velocity (0–127) becomes the CC value on a second CC number.

Leave either field empty to disable that mapping.

### Spacer
A visual separator — no MIDI output. Name and color fields are hidden for spacers.

## Editing a Controller

Click a controller (or use **Edit** from the right-click menu) to open the editor.

| Field | Description |
|---|---|
| **Name** | Label shown above the knob |
| **Type** | Controller type (see above) |
| **Color group** | Visual color grouping: Standard, A, B, C, D |
| **Out CC#** | CC number to send on the zone's output |
| **In CC#** | Incoming CC number that drives this knob (see below) |
| **Min / Max** | Output range mapping — unipolar rotary only (0–127 internal mapped to min–max) |
| **Steps / Snap** | Snap the knob to specific values: enter a count (e.g. `8` for 8 equally spaced steps, range 2–64) or a comma-separated list of values (e.g. `0,32,64,127`). Tick marks appear on the knob at each snap position. |
| **MSB CC# / LSB CC#** | 14-bit types only: separate CC numbers for high and low bytes |
| **Button 1–8** | Button Bank only: label and value for each button |
| **Note# to CC# / Velocity to CC#** | Note-to-CC only |

## MIDI Learn and Incoming CC Routing

The **In CC#** field does two things:

**MIDI Learn**: while the editor is open, move any hardware control — the incoming CC number is detected automatically and fills the field. The field is highlighted while listening.

**Live routing**: once an In CC# is set, incoming MIDI messages on that CC number update the on-screen knob value in real time and re-transmit the value on the zone's output. This lets a hardware knob drive the controller continuously during performance, not just during setup.

Leave In CC# empty to disable both behaviours.
