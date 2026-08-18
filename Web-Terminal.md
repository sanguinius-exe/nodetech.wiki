# Web Terminal

nodetech also runs entirely in the browser, via [Pyodide](https://pyodide.org/) (CPython compiled to WebAssembly). It's the actual game code executing — `main.py`, `node.py`, `country.py`, `division.py`, `database.py` — not a separate reimplementation, so it supports exactly the same commands as the local CLI. See [[Architecture]] for how it's wired up under the hood.

## Running it

Nothing to install — it's hosted directly from this repository's `main` branch via GitHub Pages: **[sanguinius-exe.github.io/nodetech](https://sanguinius-exe.github.io/nodetech/)**.

To run it yourself instead (e.g. for local development), it just needs a static file server:

```bash
python3 -m http.server 8000
```

Run that from the repository root, then open `http://localhost:8000/web/index.html`. It has to be served over HTTP — opening `web/index.html` directly as a `file://` path won't work, since the page fetches the `.py` source files from the server when it loads.

## What's different from the local CLI

- **Load save**: pick a `.json` save file from your computer to load it into the running world — a file-picker button instead of `open <name>`.
- **Download current save**: saves the current world and downloads the resulting file to your computer.
- **`map`** renders inline next to the terminal instead of opening a separate browser tab, with a few things the standalone CLI map doesn't have:
  - **Pan and zoom** — drag to pan, scroll wheel (or the on-screen +/−/Reset buttons) to zoom, centered on the cursor. Basic touch support too (one-finger pan, two-finger pinch). Useful regardless of world size, but it's what makes a map with thousands of tiles actually usable up close.
  - **Railroad overlay** — the "Railroads" button fades the map and draws every rail-connected pair as lines on top. It's built once right after the map renders and just shown/hidden by a CSS class after that, so toggling it back and forth doesn't redo any work.
  - A **live info panel** next to the map: world stats, every country's live GDP/population/growth/color, and a tile's full details when you click it (stays pinned until you click elsewhere or close it, rather than disappearing the moment you move the mouse).
- **Tab-completion**: ported, just not via `readline` — the same command/argument completion tables the CLI uses drive an inline, dimmed ghost-text suggestion as you type (Tab or → at the end of the line accepts it), plus a live "which argument comes next" hint below the input.
- **`help`** opens a searchable command-reference overlay instead of just printing a pointer to the README.

## What to know before you rely on it

- **Nothing persists automatically.** Game state only lives in the browser tab's memory for that session — reloading the page starts over with a fresh, empty world. Use "Download current save" before closing the tab if you want to keep your progress; reload it later with "Load save".
- **First load takes a few seconds** while Pyodide's runtime downloads and initializes — this only happens once per page load, not per command.
- Everything else — commands, save file format, growth simulation, combat, supply, the map's appearance — works identically to the local CLI. See [[Commands]], [[Save System]], [[World Grid]], [[Combat and Diplomacy]], and [[Supply and Logistics]].

If you want other people playing the same world at the same time rather than each running their own local session, see [[Discord Bot]] instead — that's the multi-player-capable frontend.
