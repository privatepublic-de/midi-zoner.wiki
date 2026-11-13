# Saving and Loading

midi-zoner saves your setup automatically and can write it to scene files for backups, different gigs or sharing.

## Auto-Save

Every change is saved within half a second and restored the next time you open midi-zoner. No manual save is needed for everyday use.

## Scene Files

Under **Setup → Scene**:

- **Save** writes the whole scene to a file you choose: all zones with their four arrangements (sequences, arpeggios, kept takes), controllers, routing and output names, the active MIDI inputs, clock outputs, tempo, meters, loop ranges, the active arrangement, the Switching settings and the Key switches and Mackie outline settings. The file is plain JSON.
- **Load** opens a scene file and **replaces the current scene** with it, all of the above included. Anything the file doesn't have (from an older version, say) goes back to its default.

To save a single zone, choose **Save zone to file…** in the zone's **⋯** menu. Loading that file with **Load** **adds** the zone to your scene instead of replacing it, which makes it easy to carry a zone from one scene to another.

Loading can be undone: `Cmd+Z` brings back the scene you had before.

### Scenes from Another Computer

A scene refers to MIDI ports by the ids this computer gave them, and another computer gives the same device a different id. When you load a scene, ports it refers to that aren't here are re-linked to a connected port with the same name. If no port has that name, or several do (two identical devices), the zone shows the port as **⚠ missing** until you choose one.

## Stored per Computer

Some settings belong to the computer rather than to a scene, and stay when you load another scene:

- hidden MIDI ports,
- the clock source,
- metronome settings,
- view settings: cards or tracks, zoom, mini view, fold silenced zones, track view zoom and dock height,
- device presets (stored as their own files, see [[CC Controllers#device-presets]]).

Unkept takes last only for the session; kept takes are saved with the scene.

## Undo and Redo

midi-zoner keeps the last 20 steps.

| Button | Keys | Action |
|---|---|---|
| ↶ | `Cmd+Z` (`Ctrl+Z`) | Undo |
| ↷ | `Cmd+Shift+Z` (`Ctrl+Shift+Z`) | Redo |

Hover the buttons to see which step they undo or redo; the piano roll and the controller editor show it in their header.

Everything you change is undoable, including loading a file. A continuous gesture (dragging a knob, typing a tempo) counts as one step. Typing in a field and then pressing `Cmd+Z` first finishes the typing, then undoes it.

## Older Scene Files

Files from older versions of midi-zoner, with a 4-layer sequencer per zone, are converted when loaded: layer A becomes arrangement A, and so on.
