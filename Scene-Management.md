# Scene Management

A **scene** is a complete snapshot of your midi-zoner setup: all zones, their settings, CC controllers, sequences, arrangements, input/output routing, and clock configuration.

## Auto-Save

midi-zoner automatically saves your session to the browser's localStorage after every change (debounced by 500 ms). Your setup is restored automatically the next time you open the application — no manual save needed for everyday use.

## Saving a Scene File

Click the **Save** button (floppy disk icon) in the toolbar to export your current session as a JSON file. Choose a location and filename in the system dialog.

Scene files are plain JSON and can be version-controlled, shared, or edited in a text editor.

## Loading a Scene File

Click the **Load** button (folder icon) in the toolbar and select a previously saved JSON file. The current session is replaced by the loaded scene.

> Loading a scene is undoable — press Undo (↩) immediately after loading to restore the previous session.

## Undo and Redo

midi-zoner maintains an undo history of up to 20 steps.

| Button | Keyboard | Action |
|---|---|---|
| ↩ | `Ctrl+Z` / `Cmd+Z` | Undo the last change |
| ↪ | `Ctrl+Shift+Z` / `Cmd+Shift+Z` | Redo |

The undo and redo buttons in the toolbar are disabled when the respective stack is empty.

**What is undoable**: all zone edits, CC value changes, sequencer edits, arrangement switches, and scene loads.

**Gesture grouping**: continuous interactions (such as dragging a CC knob or adjusting BPM) are grouped into a single undo entry so that one undo step reverses the whole drag, not just the last tick.

## Backward Compatibility

Scene files from older versions of midi-zoner used a 4-layer sequencer format (layers A/B/C/D per zone). These files are automatically migrated on load: each legacy layer maps to the corresponding arrangement (layer A → arrangement A, etc.). No data is lost.
