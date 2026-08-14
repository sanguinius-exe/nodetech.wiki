# Web Terminal

nodetech also runs entirely in the browser, via [Pyodide](https://pyodide.org/) (CPython compiled to WebAssembly). It's the actual game code executing — `main.py`, `node.py`, `country.py`, `division.py`, `database.py` — not a separate reimplementation, so it supports exactly the same commands as the local CLI. See [[Architecture]] for how it's wired up under the hood.

## Running it

No install, and nothing beyond a static file server:

```bash
python3 -m http.server 8000
```

Run that from the repository root, then open `http://localhost:8000/web/index.html`. It has to be served over HTTP — opening `web/index.html` directly as a `file://` path won't work, since the page fetches the `.py` source files from the server when it loads.

## What's different from the local CLI

- **Load save**: pick a `.json` save file from your computer to load it into the running world — a file-picker button instead of `open <name>`.
- **Download current save**: saves the current world and downloads the resulting file to your computer.
- **`map`** renders inline in a panel next to the terminal, instead of opening a separate browser tab. See [[World Grid]] for what the map itself shows.
- **No tab-completion**: the terminal input is a plain text box with up/down-arrow command history, but no `readline`-style tab-completion for commands or arguments — see [[Getting Started]] for what that looks like in the local CLI.

## What to know before you rely on it

- **Nothing persists automatically.** Game state only lives in the browser tab's memory for that session — reloading the page starts over with a fresh, empty world. Use "Download current save" before closing the tab if you want to keep your progress; reload it later with "Load save".
- **First load takes a few seconds** while Pyodide's runtime downloads and initializes — this only happens once per page load, not per command.
- Everything else — commands, save file format, growth simulation, the map's appearance — works identically to the local CLI. See [[Commands]], [[Save System]], and [[World Grid]].
