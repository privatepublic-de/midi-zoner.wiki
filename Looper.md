# Looper

Every zone has a looper. Play a phrase and press **Rec** on a 1. Press it again on a later 1, and the phrase plays round as the zone's loop. Now you can play something else over it. Each zone has one loop per arrangement. So A can loop a verse figure and B a chorus figure on the same zone.

You make loops in the **Tracks** view (`Cmd+Shift+T`, `Cmd` is `Ctrl` on Windows and Linux). **Rec** sits in each zone's header there. The cards only switch a loop on and off. See [[Track View and Takes|Track-View-and-Takes]].

![Recording a 2-bar loop with Rec](images/scr/anim-loop-record.gif)

## Recording a Loop

1. Start the clock and play.
2. Press **Rec** on a 1. Recording starts there.
3. Press **Rec** again on a later 1. The loop closes there and plays at once, switched on.

A press counts for the **nearest 1**, so you don't have to be exact:

- Pressed in the first half of a bar, it counts for the 1 just passed. What you played since then is already in, because midi-zoner was listening all along.
- Pressed in the second half, it waits for the coming 1.
- A press a little late is fine. It still counts for the 1 just passed.
- If you press past the middle of the bar to end a loop, **Rec** blinks while it waits for the coming 1. If that makes the loop a bar too long, press again while it blinks. The loop then ends at the 1 just passed instead, as long as that still leaves a bar.
- A press while it waits for its first 1 cancels.
- Stopped, a press waits for bar 1 of the next run.

A loop is at least a bar and at most 64 bars (at 64 it closes by itself). Stop or an arrangement switch while recording closes the loop at its nearest 1. If nothing was played, there's no loop, and a message says so.

Rec isn't held back by **At next bar**. It always goes by the nearest 1.

![Recording a loop in the track view](images/scr/loop-recording.png)

### What the Rec chip shows

| Chip | Meaning |
|---|---|
| **Rec** | No loop yet: a press starts recording |
| **Dub** | There is a loop: a press starts an overdub |
| Red **Rec 2** | Recording. The number is the length a press would make now. It changes at mid-bar. The lane marks that 1 with "Press: 2 bars" |
| Red **Dub 4** | Overdubbing a 4-bar loop |
| Blinking off ↔ red | Waiting for its first 1 |
| Blinking red ↔ off | Waiting for its end |

The lane shows a red wash from where recording began to the playhead, with marks where it starts ("Rec" / "Dub") and ends ("Loop 4 bars" / "Dub end"). The chip's tooltip always says what the next press will do.

### Pick-ups

A phrase often starts before the 1, with a pick-up. midi-zoner keeps it. The notes leading into the first 1 go at the loop's end. These are the notes in the bar before it, after the last rest of a beat or more. So each round leads into the next as you played it. Playing straight through gives no pick-up. A pick-up is left out where the loop already plays the same note there.

## Overdub

With a loop playing, press **Dub** on a 1 to add to it. Your notes play along on later rounds as you go. Press again on a later 1 to end the overdub and merge them into the loop. Notes that double what the loop already plays are left out. An overdub can also take a pick-up from up to half a bar before its 1.

Pressing **Dub** twice quickly clears the loop, if the first press started an overdub. `Cmd+Z` brings it back.

Undo steps: **Record Loop**, **Overdub Loop** (only when notes were added), **Clear Loop**.

## The Loop Switch

**Loop** switches the zone's loop on and off without losing it. In the cards it reads **Loop 4 bars**, in the Tracks header **Loop 4**. It is dim when there is no loop.

- It waits for the bar like Seq does (see [Switching in time](Zones#switching-in-time)). Switched on while running, the loop starts over from its bar 1 at the coming 1.
- Switched off, sounding notes ring out.
- After Start, Stop or entering an arrangement, the loop starts at bar 1.
- **Mute and solo don't stop a loop.** They are for what you play, as with the sequencer. A muted zone's loop plays on while you play elsewhere.
- While the loop plays, a take playing along on that zone is quiet (see [Play along](Track-View-and-Takes#play-along)).

## In the Lanes

In the track view the loop's current round is a **block** named "Loop · 5 bars". Its notes have a light fill with an edge, so you can tell them from the sequence. The rounds after it are dashed frames marked "again". The cards' mini lanes mark each round with a line and a "Loop 4 bars" tag.

Click the block to pick the loop (amber, with handles on both edges). The strip shows the loop's chip:

| Button | Action |
|---|---|
| **− bar** | One bar shorter: the last bar is set aside (**+ bar** brings it back) |
| **+ bar** | One bar longer: brings back a bar set aside, else an empty one |
| **MPE** | Play the MPE recorded with the loop on/off (only for a loop with MPE) |
| **Clear** | Clear the loop (`Cmd+Z` brings it back) |

The notes tab in the dock (named **Loop**) edits the loop's notes. See [Editing notes](Track-View-and-Takes#editing-notes).

## Changing a Loop's Bars

A late press can make a loop a bar too long, or you want the bar before it too. Nothing is lost. A loop keeps what you played around it.

- **Drag an edge of the block** by whole bars. The bars it leaves are hatched, the ones it takes in are dashed, and a tag shows the new length. It applies when you let go.
- **− bar / + bar** change the end, also while running.

Moving the end carries the pick-up along with it. Moving the start finds the pick-up into the new first 1. Moving out and back in gives the same loop again. Each change is one undo step (**Loop Length**, **Loop Start**). None of this works while the looper records or overdubs. Finish that first.

## The Loop as a Window on its Take

![The loop as a window on its take](images/scr/loop-window.png)

A loop cut from a take (with **Loop n bars**, picked bars, or recorded with Rec) stays linked to that take. The take lane above shows it as a frame, "Loop · 8 bars", over the take. Once you pick the loop, the frame turns amber with grips. The loop is a window on what you played, and nothing is cut away for good.

Click the frame to pick the loop. While the loop isn't picked, a drag over the frame picks bars of the take, as anywhere else. With the loop picked:

- **Drag an edge** of the frame to move the loop's start or end over the take's bars (`Alt`: beats).
- **Drag the middle** to slide the loop along the take by bars.
- While you drag, the loop below shows what it will be. The change applies when you let go (undo **Loop Start**, **Loop Length**, **Move Loop**).
- The block's edges and **− bar / + bar** in the song lane cut from the take too.

The window shows only when stopped. While running, the take lane shows the recording.

### Own notes and corrections

- **Own notes**: notes you overdubbed or added in the notes editor belong to the loop, not the take. The window draws them white. They stay where they are in the loop when you slide it.
- **Corrections**: edit or delete one of the take's notes in the loop's notes editor, and the correction is remembered with that note of the take. It stays with it when you slide the window or move its edges.
- **Quantize loop** in the notes editor, with nothing selected, quantizes the take's notes as you played them. It does this every time the loop is cut, also for bars you bring in later. Quantize again with another strength and it starts from what you played, not from the last result. The loop's own notes are quantized in place.
- Editing the take itself (its notes, **Quantize**) moves the loop's corrections along and cuts the loop anew, in the same undo step.

## MPE, Pedal and Wheels in Loops

Loops (and takes) keep more than notes:

- **MPE**: on an MPE zone each note brings its bend, slide and pressure along. The loop plays them back while the zone's arp is off. **MPE** on the loop's chip switches this on and off. The zone's ⋯ menu has **Clear the loop’s MPE**. Your own keys win. With **To one channel**, the loop's expression hands over to the key you hold and comes back when you let go. With **Pass through**, each loop note gets a channel of its own, so neither bends the other's notes. See [[MPE]].
- **Pedal and wheels**: the sustain pedal, mod wheel, pitch bend, aftertouch and other controllers that pass the zone's Thru are recorded with the loop. A pedal is down as long as the loop's, yours or the zone's **Pedal** button holds it. A wheel or bend you move is yours. Let it rest and the loop's value comes back. In an overdub, pedal presses add to the loop's, and a wheel you move replaces the loop's moves where you moved it.
- When the loop stops or is switched off, the pedal lifts and the wheels go back to rest after the last notes ring out, unless you are holding them.

In the lanes, notes with pressure are brighter where you pressed harder and the pedal shows as a thin bar along the bottom. The notes editor shows MPE and controller lanes.

## Chords Zones

On a chords or bass zone, **Rec** keeps the chords it played as its loop instead of recording your notes. See [[Chords Zones|Chords-Zones]].

## Hardware

With a Mackie Control surface, the transport's **Rec** button works the loop of the zone picked with a strip's **Select**, like the Rec chip. Its light is lit while recording or overdubbing and flashes while it waits. See [[Hardware Control]].

See also: [[Track View and Takes|Track-View-and-Takes]], [[Zones]], [[MPE]], [[Chords Zones|Chords-Zones]], [[Hardware Control]].
