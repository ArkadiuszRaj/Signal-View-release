# Signal View

Shows the waveforms of a file in the browser: one-bit signals, buses and analog signals on a
shared time axis, with cursors and jumps from edge to edge. One of the View family of
programs (Start View starts them).

![The Signal View window](img/okno.png)

**State:** the first usable stage. It reads **VCD** (with its `$var string`s) and **CSV** exports of oscilloscopes and
logic analysers (a CSV's columns chosen in a window); the plan's other formats (sigrok `.sr`, FST) and live capture are not written yet. The changes of a file are kept in blocks: up to 256 MB in memory, the
rest in the cache folder, so a generated 1 GB VCD of 4 signals takes some 400 MB. The plan:
docs/plan.md (in Polish).

- **Signals** of the file in their modules, shown as soon as a VCD's header is read; a click
  adds one to the view, a module's ＋ all of it, a filter (words or a regular expression)
  the group it lets through.
- **Rows**: a bit as a line (x and z told apart), a bus as cells with its value in hex,
  decimal, signed, binary, ASCII or by the names of a table, or expanded into its bits, a real
  as a curve in a scale written beside it; where changes are closer than a pixel the row is
  filled. Rows are dragged to their places, grouped and collapsed, coloured and made higher
  (the View panel), and given a glitch filter. The window never has the file: it asks the
  server for what each row shows.
- **Signals of one's own**: a channel named as you call it (`DIO 24` → `SCK`) everywhere;
  derived signals: an analog signal as a bit by a threshold with hysteresis, bits as a bus,
  a bit of a bus, usable as everything else (rows, Find, decoders, export).
- **Time**: wheel or two fingers zoom about the pointer, a drag moves, a span selected is
  zoomed to (the palette's tools: pointer, cursor, span, marker); whole numbers of the
  file's unit, exact to the last one also far from zero, shown in the unit that fits.
- **Cursors** A and B: a click lands on the edge under it; the time between them and its
  frequency; arrows walk the edges of the chosen row.
- **Measure**: between the cursors, a bit's edges, frequency, period, duty and pulses; a real
  signal's least, greatest, mean and RMS. **Find** the next time a row has a value or a pulse
  shorter or longer than a time, or an expression of several signals holds
  (`cs_n == 0 && sck ↑`), or mark them all.
  **Markers**: named places in time.
- **Decoders**: UART, I²C, SPI, CAN with CAN FD, and SWD on signals of the file, SPI flash and
  text over UART in a stack on them, as rows among
  the waveforms and a table of events (filtered: errors, NACKs, a value, a CAN identifier,
  words), at work in the server with their progress shown; an input may be a derived
  signal and have a glitch filter; checked on generated waveforms, not on a real bus.
- **Export**: a decoder's events to CSV, CAN frames to candump, the signals between the
  cursors to VCD, the view to PNG and SVG.
- **Without the window**: `signal-view capture.csv --decode uart:rx=TX,baud=115200 --export
  csv`, with exit codes, for firmware tests in CI.
- **Layout**: the rows, the markers, the decoders, the names and the derived signals in a
  `.sigview` file beside the waveform, also applied
  to another file; a file that changed on the disk is said to have and read again with the
  view kept.
- English and Polish; a mouse or a finger.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/Signal-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `signal-view-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `signal-view-<version>-win64.zip` | unzip anywhere, run `signal-view.exe` |
| Debian, Ubuntu | `signal-view_<version>_amd64.deb` | `sudo apt install ./signal-view_<version>_amd64.deb`; the menu entry, `signal-view` on the command line |
| any Linux | `signal-view-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `signal-view-<version>-macos-arm64.zip` | Signal View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

Start View installs and starts it too.

The manual as PDF:
[Signal-View-manual.pdf](https://github.com/ArkadiuszRaj/Signal-View-release/releases/latest/download/Signal-View-manual.pdf),
[Signal-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/Signal-View-release/releases/latest/download/Signal-View-podrecznik.pdf).

## Updates

Signal View looks for a newer release by itself and offers it at the bottom right (and in
**Help › About**): **Upgrade** fetches it, checks it against the SHA-256 of the release and
installs it the way it was installed, **Start the new version** opens it. **Later** and **Skip
this version** keep it as it is.

## Running it from the sources

```sh
make                              # the View-Shell submodule (src/view-shell, the family's shared code), npm ci, the build
node bin/signal-view.js sim.vcd   # opens the browser
node bin/signal-view.js --demo    # a demonstration waveform: clock, counter, SPI, I2C, UART, analog
```

Node.js 22.13 or newer. The manual, also in the program (**Help**, F1):
docs/manual.md, in Polish docs/podrecznik.md.
The manual test plan (in Polish), use cases in the order of work, with what an agent can
run and what needs a person: docs/testy-manualne.md.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences: its THIRD-PARTY-NOTICES.
