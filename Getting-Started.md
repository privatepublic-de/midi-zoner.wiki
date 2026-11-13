# Getting Started

## Installation

midi-zoner is an [Electron](https://www.electronjs.org/) application. The releases page only has an old version (1.2.0 from 2020), so build the current one from source. You need [Node.js](https://nodejs.org/) (current LTS) and npm:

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

midi-zoner runs once per computer: starting it again just brings the open window to the front.

## First Launch

On first launch the window shows an empty zone list with **+ Add zone**. Everything you do is saved automatically and restored the next time you open midi-zoner.

### Select a MIDI input

Open **Setup** (top left) and click the field next to **In**. A window lists all MIDI inputs: tick the ones you play from (several at once is fine) and pick a channel for each, or leave it at all channels. The input you chose is shown next to **Setup** in the top bar.

The same window has **Manage MIDI ports**, where you can hide ports you never use so they don't clutter the selectors. Ports a zone or the clock uses can't be hidden.

### Select a clock source

The arpeggiator, sequencer and takes need a running clock. Under **Setup → Clock from**, choose **midi-zoner internal**, set the **BPM** in the top bar and press **Start** (or `Space`).

If another device sends MIDI clock, choose it under **Clock from** instead; it then decides tempo and start/stop. See [[Clock and Sync]].

## Your First Zone

1. Click **+ Add zone**.
2. A new zone appears, in the next color.
3. Click the output field in the zone's header (it reads **No output** in red at first) to open the routing popup.
4. Choose the **output device** and **MIDI channel** under **Out**.
5. Play: notes from your input now go to that output.

Add more zones the same way and give each a different key range or channel to split your keyboard. See [[Zones]] for everything a zone can do.

## Basic Zone Setup

- **Key range**: hover over the keyboard strip at the bottom of the card. The nearer end of the range follows the mouse; click to set it. `Shift` snaps to octaves, double-click resets to the full keyboard.
- **Oct**: shifts what the zone sends by −3 to +3 octaves.
- **M** mutes the zone, **S** solos it (double-click **S**: solo only this zone).
- **Seq**, **Arp** and **CC** switch on the sequencer, the arpeggiator and the controller panel.

## Devices Coming and Going

You can plug in and unplug MIDI devices while midi-zoner runs. A short message tells you which device appeared or disappeared, and zones that used it show their output in red with a ⚠ until it is back. If your computer gives a device a new port after a restart, midi-zoner finds it again by its name.
