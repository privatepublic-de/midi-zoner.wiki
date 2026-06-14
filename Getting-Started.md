# Getting Started

## Installation

midi-zoner is an [Electron](https://www.electronjs.org/) application. You can either download a pre-built release or build it yourself.

**Download a release** (recommended): grab the installer for your platform from the [releases page](https://github.com/privatepublic-de/midi-zoner/releases). Builds are available for macOS, Windows, and Linux (AppImage).

**Build from source**:

```bash
git clone https://github.com/privatepublic-de/midi-zoner.git
cd midi-zoner
npm install
npm start          # run in development mode
```

To build a distributable:

```bash
npm run build:mac      # macOS DMG
npm run build:win      # Windows portable exe
npm run build:linux    # Linux AppImage
```

## First Launch

On first launch you will see an empty zone list. midi-zoner automatically saves your session to browser localStorage, so everything is restored the next time you open it.

### Connect your MIDI devices

Make sure your MIDI input and output devices are connected before launching. If you plug in a device after launch, the port selector dropdowns will flash briefly to indicate the change — just re-select the device.

### Select a MIDI input

Click the **In:** selector in the toolbar and choose your master keyboard or controller. You can select multiple input devices simultaneously by clicking the selector again. Optionally restrict to a specific MIDI channel (default: all channels).

### Select a clock source

The arpeggiator and sequencer need a clock signal. Set **Clock** to **INTERNAL** to use midi-zoner's built-in clock, then set a BPM and press **Start** (or press `Space`).

If you have an external device sending MIDI clock, select it from the **Clock** dropdown instead.

## Adding Your First Zone

1. Click **+ Add zone** in the bottom toolbar, or use the small, dim add button that appears at the end of the zone list.
2. A new zone appears with a random color.
3. Click the I/O routing display in the zone header to open the routing popup.
4. Select your **output device** and **MIDI channel**.
5. The zone is now ready — notes from your input will be routed to that output.

## Basic Zone Setup

- **Note range**: drag across the piano-roll bar to set which notes this zone responds to. Upper half adjusts the low note, lower half adjusts the high note. `Shift`+click snaps to octave boundaries.
- **Octave transpose**: use the **Oct** control to shift the output up or down by up to 3 octaves.
- **Enable/mute**: the **R** button on the zone header enables or mutes the zone.
- **Solo**: click **S** to solo a zone (all others mute). Double-click **S** for exclusive solo.

From here, explore [[Zones]] for all zone settings, or [[Arpeggiator]] and [[Sequencer]] to add rhythm and melody.
