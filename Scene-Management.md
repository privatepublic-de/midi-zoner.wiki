# Saving and Loading

midi-zoner saves your setup automatically and can write it to scene files for backups, different gigs or sharing.

(`Cmd` is `Ctrl` on Windows and Linux.)

## Auto-Save

Every change is saved within half a second and restored the next time you open midi-zoner. No manual save is needed for everyday use.

## Takes Are Kept Apart

Everything you play while the clock runs is kept as a take (see [[Track View and Takes|Track-View-and-Takes]]). Takes are saved too, but apart from the scene. Each zone keeps its last 16 takes. The oldest go first, except a take that plays along. They are written a second after a change and again when you close midi-zoner, so they are there the next time you open it.

Because takes are kept apart, undoing a step never loses a take. If you delete a zone and undo that, its takes come back with it.

## Scene Files

Under **Setup → Scene**:

- **Save** writes the whole scene to a file you choose. That is all zones with their four arrangements (sequences, arps, loops, chords settings), each zone's takes, controllers, routing and device names, the active MIDI inputs, clock outputs, tempo, meters, the active arrangement, the Switching settings and the Key switches and Mackie outline settings. The file is plain JSON.
- **Load** opens a file. A scene file **replaces the current scene**, all of the above included. Anything the file doesn't have (from an older version, say) goes back to its default.

To save a single zone, choose **Save zone to file…** in the zone's **⋯** menu. The file carries the zone with its takes. Loading it with **Load** **adds** the zone to your scene instead of replacing it. That way you can carry a zone from one scene to another.

You can undo loading. `Cmd+Z` brings back the scene you had before.

### Scenes from Another Computer

A scene refers to MIDI ports by the ids this computer gave them. Another computer gives the same device a different id. When you load a scene, any port it refers to that isn't here is re-linked to a connected port with the same name. If no port has that name, or several do (two identical devices), the zone shows the port as **⚠ missing:** and its name until you choose one.

## Importing a MIDI File as a Take

Choose **Import MIDI file as take…** in a zone's **⋯** menu to bring in a Standard MIDI File, say an old song of yours. A file with several tracks or channels opens a menu of its parts (name, channel, number of notes and range). Pick one. The part becomes the zone's newest take, from the bar of its first note, with the file's time signatures. The current arrangement takes over the file's meter and, with the internal clock, its tempo. The import is one undo step.

From there the take works like one you played. You can play along with it, loop bars of it or turn it into steps. See [[Track View and Takes|Track-View-and-Takes]] and [[Looper]].

## Stored per Computer

Some settings belong to the computer rather than to a scene, and stay when you load another scene:

- hidden MIDI ports,
- the clock source,
- the Mackie Control ports,
- metronome settings,
- view settings: cards or tracks, zoom, mini view, fold silenced zones, track view zoom and dock height,
- device presets (stored as their own files, see [[CC Controllers#device-presets]]).

## Undo and Redo

midi-zoner keeps the last 20 steps.

| Button | Keys | Action |
|---|---|---|
| ↶ | `Cmd+Z` | Undo |
| ↷ | `Cmd+Shift+Z` | Redo |

Hover over the buttons to see which step they undo or redo. The editor sheets (piano roll, controller editor, Chords sheet) name it in their header.

Every change you make is a step, including loading a file, importing a MIDI file, and editing, quantizing or deleting a take. A continuous gesture (dragging a knob, typing a tempo) counts as one step. If you are typing in a field, `Cmd+Z` first finishes the typing, then undoes it.

Showing and hiding things is not a step, so `Cmd+Z` always undoes your last edit. That goes for opening or closing a panel (Sequencer, Arp, Controllers, Thru, Velocity, Program) or the In/Out popup, and for switching controller pages.

## Older Scene Files

Files from older versions of midi-zoner are converted when loaded:

- A 4-layer sequencer per zone: layer A becomes arrangement A, and so on.
- Kept takes (from before the looper) become the zone's takes. In an arrangement without a loop whose kept takes were playing, the first of them (up to 16 bars) becomes its loop. Loop ranges on the ruler are dropped.
