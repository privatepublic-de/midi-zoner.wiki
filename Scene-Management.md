# Saving and Loading

midi-zoner stores your complete setup — all zones, routing, sequences, arrangements, CC controllers, and clock settings — as a JSON file on disk. You can save and load these files at any time.

## Auto-Save

Every change is automatically saved to the browser's localStorage (debounced by 500 ms). Your setup is restored the next time you open the application — no manual save needed for everyday use.

## Saving to Disk

Click the **Save** button (archive icon) in the toolbar. A system file dialog opens — choose a location and filename. The file is plain JSON and can be version-controlled, shared, or inspected in a text editor.

## Loading from Disk

Click the **Load** button (folder icon) in the toolbar and select a previously saved JSON file. The current session is replaced by the loaded file.

> Loading is undoable — press Undo (↩) immediately after loading to restore the previous session.

## Undo and Redo

midi-zoner maintains an undo history of up to 20 steps.

| Button | Keyboard | Action |
|---|---|---|
| ↩ | `Ctrl+Z` / `Cmd+Z` | Undo the last change |
| ↪ | `Ctrl+Shift+Z` / `Cmd+Shift+Z` | Redo |

The undo and redo buttons in the toolbar are disabled when the respective stack is empty.

**What is undoable**: all zone edits, CC value changes, sequencer edits, arrangement switches, and file loads.

**Gesture grouping**: continuous interactions (such as dragging a CC knob or adjusting BPM) are grouped into a single undo entry so that one undo step reverses the whole drag, not just the last tick.

## Backward Compatibility

Files saved by older versions of midi-zoner used a 4-layer sequencer format (layers A/B/C/D per zone). These files are automatically migrated on load: each legacy layer maps to the corresponding arrangement (layer A → arrangement A, etc.). No data is lost.
