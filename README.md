# ECU Log Viewer (.msl)

A fully offline, single-file web app for visualizing automotive engine ECU logs in the
MegaSquirt / TunerStudio **`.msl`** format. No server, no build step, no internet
connection, and no dependencies — just open `index.html` in a browser.

## Features

- **Drag & drop (or browse) a `.msl` log** — parses the TunerStudio/MegaSquirt format
  (quoted metadata header, column + units rows, tab-delimited samples).
- **Selectable parameters** — every logged channel is listed with its unit and a color
  swatch; toggle any combination on the chart. Includes a filter box and All/Clear buttons.
- **Time-series line chart** — selected channels are plotted over the log's time axis.
  Because channels span very different scales (e.g. RPM ~1500 vs AFR ~15 vs TPS ~2%),
  each series is auto-normalized to fill the chart height so shapes and correlations are
  visible together.
- **Values at any time** — move the mouse for a live crosshair that reports the exact time
  and **every parameter's real value** at that instant (with units). Click to pin a time.
- **Zoom & pan** — scroll to zoom the time axis, drag to pan, and reset to the full range.

## Usage

1. Open `index.html` in any modern browser (double-click, or `open index.html`).
2. Click **Open .msl file** or drag a `.msl` log onto the window.
3. Pick parameters on the left; hover/click the chart to read values on the right.

## Log format

The app expects MegaSquirt/TunerStudio MSL export: two quoted metadata lines, a
tab-delimited header row of channel names, a matching row of units, then tab-delimited
data rows with the first column being time in seconds.

## License

MIT
