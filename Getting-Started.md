# Getting Started

## Installation

midi-zoner is an [Electron](https://www.electronjs.org/) application. The releases page only has 1.2.0 from 2020, which lacks most of what this manual describes. Until 2.0.0 is out, build the current version from source. You need [Node.js](https://nodejs.org/) (current LTS) and npm:

```bash
git clone https://github.com/privatepublic-de/midi-zoner.git
cd midi-zoner
npm install
npm start          # build and run
```

To build an app you can start without a terminal:

```bash
npm run build:mac      # macOS DMG
npm run build:win      # Windows portable exe
npm run build:linux    # Linux AppImage
npm run pack:osx:arm   # macOS .app for Apple silicon, no DMG
```

Built files are placed in `dist/`.

midi-zoner runs once per computer. Starting it again brings the open window to the front.

## First Launch

On first launch the window shows an empty scene with one button, **+ Add zone**. Everything you do is saved automatically and restored the next time you open midi-zoner.

### Select a MIDI input

Open **Setup** (top left) and click the field next to **In**. A window lists all MIDI inputs. Tick the ones you play from (several at once is fine) and pick the channel each one plays on (**Ch 1**–**Ch 16**). A zone can also take its own port and channel in its In/Out popup.

The same window has **Manage MIDI ports**, where you can hide ports you never use so they don't clutter the selectors. Ports a zone or the clock uses can't be hidden.

### Select a clock source

The arpeggiator, the sequencer, takes and loops need a running clock. Under **Setup → Clock from**, choose **midi-zoner internal**, set the **BPM** in the top bar and press **Start** (or `Space`).

If another device sends MIDI clock, choose it under **Clock from** instead. That device then decides tempo and start/stop. See [[Clock and Sync]].

## Your First Zone

1. Click **+ Add zone**. A new zone appears as a card, in the next color.
2. Its output reads **No output** in red. Click it to open the zone's In/Out popup.
3. Under **Port**, click the output your synth is connected to. Under **Channel**, click the MIDI channel it listens on.
4. Optionally type a name into **Name the device on channel n…**. The name then shows on the zone and on its channel button. **Send clock** beside it sends MIDI clock to this output.
5. Play: notes from your input now go to that output.

![The In/Out popup](images/scr/routing.png)

Once there is a zone, the button under the zones becomes a row of three:

![+ Add Zone, Chords zone, Bass zone](images/scr/add-control.png)

- **Zone** adds another zone. Give each a different key range or channel to split your keyboard.
- **Chords zone** and **Bass zone** add a zone that plays chords or a bass line to what another zone plays. See [[Chords Zones|Chords-Zones]].

See [[Zones]] for everything a zone can do.

## Basic Zone Setup

- **Key range**: hover over the keyboard strip under the zone's header. The nearer end of the range follows the mouse. Click to set it. Hold `Shift` to snap to octaves. Double-click resets to the full keyboard.
- **Oct** (in the row under the keyboard): shifts what you play by −3 to +3 octaves.
- **M** mutes the zone, **S** solos it (double-click **S**: solo only this zone).
- **Seq**, **Arp** and **Loop** switch the sequencer, the arpeggiator and the zone's loop on and off.
- The folds at the bottom of the card (**Sequencer**, **Arp**, **Controllers** and **Thru, Velocity, Program**) open their panels in the card. They do this even while the feature is off.
- Press **Start** and play. When you press **Stop**, what you played is kept as a take and shows in the zone's takes row. See [[Track View and Takes|Track-View-and-Takes]].

## Devices Coming and Going

You can plug in and unplug MIDI devices while midi-zoner runs. A short message tells you which device appeared or disappeared. Zones that used it show their output in red with a ⚠ until it is back. If your computer gives a device a new port after a restart, midi-zoner finds it again by its name.
