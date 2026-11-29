# VFD Sound Visualizer

A music visualizer that runs in the browser and looks like the glowing vacuum fluorescent display (VFD) on an old hi-fi. It listens to your microphone, another browser tab, a music file or its own built-in beat, and draws the sound as a 32-band spectrum on a segmented screen. When it goes quiet it can switch to a dot-matrix clock.

**[▶ Open the visualizer](https://martinsolent.github.io/VFD-Visualizer/)**

[![The visualizer cycling through its display modes and colours while the demo beat plays](docs/screenshots/demo.gif)](https://martinsolent.github.io/VFD-Visualizer/)

Everything is in one file, `index.html`. There's nothing to install or build.

## Running it

The quickest way is the live version on GitHub Pages: <https://martinsolent.github.io/VFD-Visualizer/>. Press **Demo beat** on the right to see it move straight away.

To run it locally, download or clone the repo and open `index.html` in a browser.

![The full device with bars mode showing](docs/screenshots/hero.jpg)

Chrome and Edge support every feature. Firefox and Safari run the visualizer, but they can't capture audio from another tab, so use the mic, a music file or the demo beat there.

## Choosing a sound source

The buttons on the right-hand side, under Input, choose what the visualizer listens to. Click a lit button again (or press Stop) to turn it off.

| Button | What it does |
| --- | --- |
| Mic | Listens through your microphone. The browser will ask for permission the first time. Good for a speaker playing in the room. |
| Tab audio | Captures sound from another browser tab, such as YouTube or Spotify Web. Pick the tab in the share dialog and make sure "Share tab audio" is ticked. |
| Music file | Opens a file picker. Choose any audio file your browser can play (MP3, WAV, OGG, M4A and so on). A player bar appears underneath so you can pause and scrub. |
| Demo beat | A short synth loop generated in the browser at 118 BPM. Handy for testing or demos when you have no music to hand. |
| Sweep | A sine tone that slides from 80 Hz to 16 kHz over 12 seconds and repeats. You can watch it move across the bands from left to right. |

The demo beat and the sweep need no permissions, so they're the quickest way to see it working.

## Display modes

The buttons on the left switch between six modes. Keys 1 to 6 do the same thing.

| | |
| --- | --- |
| ![Bars mode](docs/screenshots/mode-bars.jpg) <br> **1 Bars**. Classic rising columns with a peak marker that hangs for a moment before falling | ![Hanging mode](docs/screenshots/mode-hanging.jpg) <br> **2 Hanging**. The same bars dropping down from the top |
| ![Peaks mode](docs/screenshots/mode-peaks.jpg) <br> **3 Peaks**. Just a single dot per band, plus a faint peak marker | ![Mirror mode](docs/screenshots/mode-mirror.jpg) <br> **4 Mirror**. Bars grow out from the centre line in both directions |
| ![Wave mode](docs/screenshots/mode-wave.jpg) <br> **5 Wave**. The raw waveform, like a small oscilloscope | ![Clock mode](docs/screenshots/mode-clock.jpg) <br> **6 Clock**. A dot-matrix clock. The bottom row shows a level meter while sound is playing and a seconds bar otherwise |

## Other controls

The row of buttons under the screen:

- **Sens − / Sens +** change how strongly the display reacts. Turn it up for a quiet mic, down if everything is maxing out. There are eight steps.
- **Colour** cycles through seven colour schemes: VFD Cyan, Amber, Ice Blue, Green, Magenta, Rainbow and Heat.
- **Auto** steps through the five spectrum modes every 12 seconds and drops to the clock after about six seconds of silence. It goes back to the visuals when sound returns.
- **12h** switches the clock between 24-hour and 12-hour time (with AM/PM).
- **Date** makes the full date scroll across the clock twice a minute.
- **Full** puts the screen into full screen. Double-clicking the screen does this too, and Esc gets you out.

The **Power** button blanks the display and plays a short warm-up sweep when you switch it back on.

The strip under the buttons shows the current mode, source, sensitivity and colour, and briefly shows messages such as permission errors.

![Amber theme](docs/screenshots/theme-amber.jpg)
![Rainbow theme](docs/screenshots/theme-rainbow.jpg)
![Heat theme](docs/screenshots/theme-heat.jpg)

Your mode, colour, sensitivity and clock settings are saved in the browser, so it opens the way you left it.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| 1 to 6 | Bars, Hanging, Peaks, Mirror, Wave, Clock |
| Space | Power on/off |
| A | Auto mode |
| C | Next colour |
| + / − | Sensitivity up / down |
| H | 12/24-hour clock |
| D | Scrolling date |
| M | Microphone on/off |
| F | Full screen |

## Troubleshooting

**Nothing moves with the mic on.** Check the browser has permission (the padlock or site settings icon in the address bar) and that the right input device is selected in your system settings. Then try Sens +.

**"No audio was shared" with Tab audio.** The share dialog needs a browser tab, not a window or the whole screen, and the "Share tab audio" box has to be ticked.

**Permission was blocked.** You clicked Block at some point. Reset the microphone or screen-sharing permission for the page in the browser's site settings and try again.

## How it works

The page uses the Web Audio API. Each source is connected to an `AnalyserNode` with an FFT size of 4096. On every animation frame the frequency data is grouped into 32 bands spaced logarithmically between 40 Hz and 16 kHz, with a slight treble boost so the right-hand side isn't always empty. Each band rises quickly and falls slowly, which gives the bars their weight.

The screen is drawn on a `<canvas>`. Unlit segments are painted faintly, lit ones go on a separate layer that is blurred and added back over the top to get the glow. A CSS mesh and a glass reflection sit over the canvas to finish the VFD look. The clock uses a hand-coded 5×7 pixel font.

The demo beat is made entirely with oscillators, filters and a noise buffer, so the repo needs no audio files.

## Files

```
index.html            the whole app (HTML, CSS and JavaScript)
docs/screenshots/     images used in this README
```

## Licence

MIT licensed, © 2026 Martin Reid. See [LICENSE](LICENSE). You are welcome to reuse and adapt it as long as the copyright and licence notice stay with it.
