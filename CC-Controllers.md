# CC Controllers

Each zone has a panel of controllers (knobs, buttons, selectors) that send control changes to the zone's output device. A new zone starts with **Volume** (CC 7) and **Mod Wheel** (CC 1). A [device preset](#device-presets) gives you a ready-made panel for your device.

(`Cmd` is `Ctrl` on Windows and Linux.)

## Opening the Panel

- **Cards:** the **Controllers** fold under the keyboard opens the panel. Click its heading to hide it again.
- **Tracks:** select the zone and open the dock's **Controllers** tab (see [[Track View and Takes|Track-View-and-Takes]]).

Showing and hiding the panel is not an undo step.

![Controller panel with the KORG minilogue xd Filter/EG preset](images/scr/mz-controllers.png)

## Playing the Panel

You play the controllers in the panel. You set them up in the [controller editor](#the-controller-editor).

- **Knobs**: drag up to raise, down to lower. Hold `Shift` for fine steps. A knob with named values (such as a waveform) shows the name; hover to see the number.
- **Buttons**: click one to send its value. The chosen button is filled in the section's color.
- **Selectors** show the chosen entry and its position. Click for the list, or drag up/down or scroll to step through it.
- **Page tabs** show one page of controllers at a time. They sit in a row under the heading when the panel has pages. Controllers on hidden pages keep working: hardware knobs, **Send all** and parameter locks still reach them. Switching pages is not an undo step.
- **Edit** in the panel's heading, or a double-click on a controller, opens the editor.
- **Send all** in the heading sends every controller's value, for example after loading a scene or switching the device's patch.

Controllers are grouped into **sections**. A section is a named, colored ruler over a group of controllers. It starts a new row unless you set it to continue the row.

Two controllers on the same CC or NRPN stay in sync, for example a knob and a selector for the same parameter. Moving one updates the other.

With sequencer steps selected, moving a controller locks its value on those steps. See [[Sequencer#parameter-locks]].

## The Controller Editor

![Controller editor](images/scr/controller-edit.png)

The editor opens in a large editor sheet over the cards. Its header holds:

| Control | Description |
|---|---|
| **Controllers** and the zone's name | Which zone you are editing |
| **Play** | Start and stop the clock (or `Space`), so you can tweak while listening |
| Presets | Shows the zone's device preset as "device · name", with "•" once you change the controllers. Opens the [device preset menu](#device-presets) |
| **Send all** | Send the values of all controllers |
| Undo / redo | Name the step they undo or redo (`Cmd+Z` / `Cmd+Shift+Z`) |
| **Done** | Close the editor (`Esc` or a click outside too) |

Changes apply at once; closing only closes.

**The list** (left) shows all controllers with **Name**, **Type**, **Sends**, **Range** and **Played by**. Sections and pages are header rows. Click the chevron, double-click, or press `←`/`→` to fold them. `Alt`-click folds all rows of a kind.

| Action | How |
|---|---|
| Select | Click a row; `↑` / `↓` |
| Reorder | Drag a row, or the arrow buttons / `Alt+↑` / `Alt+↓` (`Shift`: by 4). Dragging a section takes its controllers along, a page its whole page. |
| Add | **Add** (a controller), **Section**, **Page**, each after the selected row |
| Duplicate | **Duplicate** or `Cmd+D` |
| Delete | **Delete**, or `Backspace` while the list has focus. **Delete all** deletes all controllers so you can start anew |
| Undo | `Cmd+Z` / `Cmd+Shift+Z` |

Below the list, a small preview shows how the current page's controllers are laid out in the zone.

**The settings** (right) are for the selected controller:

| Group | Fields |
|---|---|
| Test | A knob, buttons or selector that sends to the device, to try the controller out |
| **Name**, **Type**, **Colour** | Label, controller type (see below) and color. The color is Standard (the section's) or one of four colors |
| **Sends** | **CC**; **MSB CC**, **LSB CC** and **Format** for 14-bit; **NRPN MSB**, **NRPN LSB** and **Data** for NRPN; **Note number as CC** and **Velocity as CC** for Note to CC |
| **Range** | **Min** / **Max** of what is sent. For NRPN, **Bipolar** draws the knob from the center |
| **Played by** | The hardware control that moves it (see [MIDI Learn](#midi-learn)) |
| **Values** | For a knob, **Snap to steps** (**Spread evenly** over N steps, or a list of values), each with an optional name. For NRPN knobs, names for the values from **Min** up |
| **Buttons** | Label and value of each button (buttons without a label are hidden) |

Section rows have a name, a color and **Start a new row**; page rows have a name.

## Controller Types

| Type | What it sends |
|---|---|
| **Knob** | One CC, 0–127, mapped to Min–Max |
| **Knob, bipolar** | One CC with a center detent. 64 shows as 0, lower values as −64…−1, higher ones as +1…+63 |
| **Knob, 14 bit** / **Knob, 14 bit bipolar** | Two CCs (MSB + LSB) for fine resolution. **Format** sets the order and resolution: 14 bit LSB or MSB first, or 10 bit with the low bits on CC 63 (KORG logue devices) |
| **Knob, NRPN** | NRPN parameter (CC 99/98) plus Data Entry. **Data** sets how the value is split: CC 6 + CC 38 (14 bit), CC 6 + CC 63 (3 bit, Korg logue), or CC 6 only. Min/Max are in the device's units |
| **Buttons** | Up to 8 buttons, each sending its own value on one CC |
| **Selector** | A list of named values, sent as is on one CC. Takes less room than buttons for long lists |
| **Note to CC** | Turns incoming notes into CCs: the note number on one CC, the velocity on another. Leave a field empty to switch it off |
| **Gap** | Half a knob of empty space in a row |

Changing a type keeps what fits. Buttons and selectors keep their entries when you switch between them. A knob with named steps becomes a selector with those names.

## Sections and Pages

- A **section** groups the controllers after it, up to the next section. It draws a heading line in its color and colors its knobs' arcs. An unnamed section only breaks the row. Turn **Start a new row** off to let a section continue the current row behind a divider.
- A **page** starts a new page, up to the next page. With two or more pages the zone shows tabs, one page at a time. Controllers before the first page form the page "Main". Selecting a controller in the editor shows its page in the zone.

## MIDI Learn

To let a knob on your keyboard or controller move a controller:

1. Select the controller in the editor.
2. Click **Learn** under **Played by**.
3. Move the hardware control. Its CC number is set as **Input CC** and learning stops.

From then on, that hardware control moves the on-screen controller and sends its value to the zone's output. **Clear** removes the mapping. Learning only happens after you click **Learn**, so a pedal or wheel can't rebind controllers by accident. Values from the hardware snap to the controller's steps, as mouse drags do.

## Device Presets

![Device preset menu](images/scr/device-presets.png)

A device preset is a named set of controllers for one device. The Presets button in the editor's header opens the menu. It lists the presets by maker. A maker with two or more devices gets a heading, the rest go under "Other". Each device has a row with its presets as chips. A check marks the zone's preset; a star marks presets meant for the zone's output port. Your own presets have a dashed edge.

- Click a preset to **replace** the zone's controllers with it.
- `Shift`-click to **append** it as a new page.
- **Add all** (on devices with several presets) puts every preset of that device on a page of its own.
- **Update "name"** saves your changes back to the zone's preset. It shows for your own presets only, once you changed something.
- **Save as new preset…** saves the controllers as a new preset, with a device name, notes and an optional port match. The port match is the part of the MIDI port name that suggests the preset.
- **Manage presets…** lists all presets by device. For each preset you can edit its name, device, port match and notes, or use **Duplicate**, **Export to file…** and **Delete**. Factory presets can only be duplicated and exported. The list also has **Import…**, **Export all…** and **Show folder**.

Replacing a preset keeps your MIDI learn mappings on controllers with the same CC or NRPN. Renaming a preset keeps zones linked to it.

midi-zoner comes with factory presets (read-only; duplicate one to change it):

| Maker | Devices |
|---|---|
| KORG | microKORG XL, minilogue xd, monologue, NTS-1 mkII, volca bass, volca drum, volca fm, volca fm2, volca keys, volca sample2 |
| Moog | Little Phatty, Minitaur |
| Other | Waldorf Streichfett |

Your own presets are stored in midi-zoner's settings folder, one file per preset. They are kept apart from your scenes, so you can use them in every scene and share them.
