# CC Controllers

Each zone has a panel of controllers (knobs, buttons, selectors) that send control changes to the zone's output device. Show it with **CC** in the zone header. A new zone starts with **Volume** (CC 7) and **Mod Wheel** (CC 1); a [device preset](#device-presets) gives you a ready-made panel for your synth.

![Controller panel with the KORG minilogue xd Filter/EG preset](images/scr/mz-controllers.png)

## Playing the Panel

The panel is for playing; setting it up happens in the [controller editor](#the-controller-editor).

- **Knobs**: drag up to raise, down to lower. Hold `Shift` for fine steps. A knob with named values (such as a waveform) shows the name; hover to see the number.
- **Buttons**: click one to send its value. The chosen button is filled in the section's color.
- **Selectors**: show the chosen entry and its position. Click for the list, or drag up/down or scroll to step through it.
- **Page tabs** (left, when the panel has pages): show one page of controllers at a time. Controllers on hidden pages keep working: hardware knobs, **Send all** and parameter locks still reach them.
- **Edit** (pencil) or a double-click on a controller opens the editor.
- **Send all** sends every controller's value, for example after loading a scene or switching the synth's patch.

Controllers are grouped into **sections**: a named, colored ruler over a group of controllers. Sections start a new row unless set to continue the row.

Two controllers on the same CC or NRPN (say, a knob and a selector for the same parameter) stay in sync: moving one updates the other.

## The Controller Editor

![Controller editor](images/scr/controller-edit.png)

The editor covers the window. Changes apply at once; **Done**, `Esc` or a click outside close it. **Play** starts and stops the clock (`Space` works too), so you can tweak while listening.

**The list** (left) shows all controllers, with sections and pages as header rows (click the chevron, or `←`/`→`, to fold them; `Alt`-click folds all of a kind).

| Action | How |
|---|---|
| Select | Click a row; `↑` / `↓` |
| Reorder | Drag a row, or `Alt+↑` / `Alt+↓` (`Shift`: by 4). Dragging a section takes its controllers along, a page its whole page. |
| Add | **Add** (a controller), **Section**, **Page**, each after the selected row |
| Duplicate | **Duplicate** or `Cmd+D` |
| Delete | **Delete** or `Backspace`; the button at the far right deletes all controllers |
| Undo | `Cmd+Z` / `Cmd+Shift+Z` |

Below the list, a small preview shows the zone's layout of the current page.

**The settings** (right) are for the selected controller:

| Group | Fields |
|---|---|
| Test | A knob, buttons or selector that sends to the device, to try the controller out |
| **Name**, **Type**, **Colour** | Label, controller type (below) and color: Standard (the section's) or A–D |
| **Sends** | CC number; MSB and LSB CC and **Format** for 14-bit; parameter number and **Data** format for NRPN; note/velocity CCs for Note to CC |
| **Range** | **Min** / **Max** of what is sent; for NRPN optionally drawn from the center |
| **Played by** | The hardware control that moves it, see [MIDI Learn](#midi-learn) |
| **Values** | Snap steps (**Spread evenly** over N steps, or a list of values), each with an optional name |
| **Buttons** | Label and value of each button |

Section rows have a name, a color and whether they start a new row; page rows have a name.

## Controller Types

| Type | What it sends |
|---|---|
| **Knob** | One CC, 0–127, mapped to Min–Max |
| **Knob, bipolar** | One CC with a center detent: 64 shows as 0, below as −64…−1, above as +1…+63 |
| **Knob, 14 bit** / **14 bit bipolar** | Two CCs (MSB + LSB) for fine resolution. **Format** sets the order and resolution: 14 bit, or 10 bit with the low bits on CC 63 for KORG logue synths |
| **Knob, NRPN** | NRPN parameter (CC 99/98) plus Data Entry. **Data** sets how the value is split: CC 6 + CC 38 (14 bit), CC 6 + CC 63 (3 bit, KORG logue), or CC 6 only. Min/Max are in the device's units |
| **Buttons** | Up to 8 buttons, each sending its own value on one CC |
| **Selector** | A list of named values, sent as is on one CC. Takes less room than buttons for long lists |
| **Note to CC** | Turns incoming notes into CCs: the note number on one CC, the velocity on another (leave a field empty to switch it off) |
| **Gap** | Half a knob of empty space in a row |

Changing a type keeps what fits: buttons ⇄ selector keep their entries, a knob with named steps becomes a selector with those names.

## Sections and Pages

- A **section** groups the controllers after it, up to the next section: it draws a heading line in its color and colors its knobs' arcs. Unnamed sections are just row breaks. Turn **new row** off to let a section continue the current row behind a divider.
- A **page** starts a new page, up to the next page. With two or more pages the zone shows tabs, one page at a time. Controllers before the first page form the page "Main".

## MIDI Learn

To let a knob on your keyboard or controller move a controller:

1. Select the controller in the editor.
2. Click **Learn** under **Played by**.
3. Move the hardware control. Its CC number is set and learning stops.

From then on that hardware control moves the on-screen controller and sends its value to the zone's output. **Clear** removes the mapping. Learning only happens after you click **Learn**, so a pedal or wheel can't rebind controllers by accident. Learned values snap to the controller's steps like mouse drags.

## Device Presets

![Device preset menu](images/scr/device-presets.png)

A device preset is a named set of controllers for one synth. The **Presets** button in the editor's header shows the zone's preset as "device · name" (with "•" when you changed the controllers since) and opens the menu:

- Click a preset to **replace** the zone's controllers with it.
- `Shift`-click to **append** it as a new page.
- **Add all** puts every preset of that device on a page of its own.
- **Update** saves your changes back to the zone's preset (your own presets only), **Save as new preset…** saves the controllers as a new one.
- **Manage presets…** lets you rename, duplicate, export and delete presets, import preset files, export all, and open the presets folder.

Replacing a preset keeps your MIDI learn mappings on controllers with the same CC or NRPN.

midi-zoner comes with factory presets (read-only; duplicate one to change it):

| Maker | Devices |
|---|---|
| KORG | microKORG XL, minilogue xd, monologue, NTS-1 mkII, volca bass, volca drum, volca fm, volca fm2, volca keys, volca sample2 |
| Moog | Little Phatty, Minitaur |
| Other | Waldorf Streichfett |

Your own presets are stored as files in midi-zoner's settings folder, one file per preset, apart from your scenes, so you can use them in every scene and share them.
