# LabClock

A zero-dependency lab bench timer. One HTML file, no build step, works offline once loaded.

## Features

- **Samples:** one independent timer per sample or assay, started at the moment of mixing (t = 0). Mix one at a time, or all at once. Add or remove samples freely.
- **Checkpoints:** alerts at configurable times (default 10 and 20 min), measured from each sample's own mix time.
- **Flasks:** every sample is drawn as a flask (empty when unmixed, bubbling while reacting, faded when stopped). Rename it and tap the flask to change its liquid color.
- **Labeled laps:** one-tap quick labels (Sample taken, Quench, Color change, and your own) or a custom label, each stamped with elapsed time.
- **Per-flask sampling times** and an **Up next** queue across all flasks that warns when two samples are due at nearly the same moment.
- **Readings:** each flask has a data table per sampling time. Tap Stamp the moment you take the aliquot to record the actual time, then type your readings (columns are editable, for example Absorbance and Temp). Export a tidy **Data CSV** with planned and actual times.
- **Arcade theme (default):** retro 8-bit look with original art (brick bar, pixel borders, coin counter that counts logged readings and marks, chiptune-style alerts). Switch to System, Light or Dark in Settings. Not affiliated with any game franchise.
- **Templates** for kinetics runs (dense early sampling, infinite-time sample), enzyme assays and TLC reaction monitoring.
- **Protocol:** a stepped timer with named steps and durations, auto-advance or manual advance, pause, skip.
- **Report:** run details, per-sample mix/stop wall-clock times and elapsed time, full event log. Export CSV or JSON, or print.
- **Settings:** sound, volume, vibration, alert repeat interval, sample count, name prefix, checkpoints, tenths of a second, keep-awake, theme.
- State is saved in the browser (localStorage), so a reload does not lose a running experiment.

## Use

Open `index.html`, or host it with GitHub Pages. The included GitHub Actions workflow deploys the site automatically when commits are pushed to `main`.

## Notes

- Timing uses wall-clock timestamps, so it stays accurate if the tab is throttled. Alert sounds need the page to be open; a locked screen can delay them until you return.
- Browsers require one tap before playing audio. Tapping Mix or Start satisfies that.

## License

MIT
