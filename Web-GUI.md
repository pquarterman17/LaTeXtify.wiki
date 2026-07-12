# Web GUI

The GUI is the easiest way to use LaTeXtify: drop your whole submission in,
set each file's role, pick options, and preview the compiled PDFs — all in
your browser.

## Starting it

```bash
uv sync --extra gui      # once, if you haven't installed the gui extra
uv run latextify gui
```

This starts a small local server and opens a browser tab. Options:

| Flag | Meaning |
|---|---|
| `--port N` | Port to bind (default `8501`). |
| `--no-browser` | Don't auto-open a browser tab. |
| `--workdir PATH` | Where per-conversion working files go (default: a fresh temp dir). Pass a fixed directory to keep outputs across restarts. |

> **Privacy.** The server binds to `127.0.0.1` only — it is reachable *only*
> from your own machine. Your uploaded manuscripts never touch the network.

## The workflow

### 1. Drop your files

Drag **everything at once** onto the dropzone (or click to choose):

- the **main `.docx`** manuscript,
- an optional **supplement `.docx`**,
- **figure files** (PNG/JPG/TIFF/PDF/EPS/SVG…),
- an optional **`.bib`** reference-manager export.

Each file appears in a table. LaTeXtify guesses a **role** for each (main /
supplement / figure / references / ignore) from its extension and name — fix
any it got wrong with the dropdown. Figures get a **figure number** field;
set it to the figure the file should replace.

### 2. Pick a journal and options

- **Journal** — the dropdown lists every template by its full publisher name
  (e.g. *American Physical Society — Physical Review Letters*). See [[Journals]].
- **Citation style** — numeric or author-year, where the journal supports both.
- **Crossref email** — recommended when the manuscript has hand-typed
  references (used to reconstruct them via Crossref). See
  [[Citations and References]].
- **Toggles:**
  - *Compile PDF* — run Tectonic after emitting LaTeX.
  - *Combine supplement into one PDF* — staple main + supplement.
  - *One-column (article) supplement* — render the SI as a simplified
    one-column article. See [[Supplementary Material]].
  - *Download project as .zip* — package the whole LaTeX project.
  - *Equation-audit PDF* — a side-by-side Word-vs-LaTeX equation check.

Click **Preview**. Progress shows in the status line. Preview converts and
compiles so you can check the result — it does **not** write anything to a
destination folder yet.

### 3. Review the results

- **PDF preview** — tabs for the main / supplement / combined / audit PDFs,
  rendered inline.
- **Warnings** — anything the converter flagged (same content as `report.md`).
- **report.md** — the full punch list, shown in a panel.
- **Downloads** — direct links for the `.zip`, combined PDF, and audit PDF.

### 4. (Optional) Export to a folder

Once a preview looks good, the **Export** panel copies that result straight to
a folder of your choice — separately, so nothing is written to disk until you
ask for it:

1. Click **Browse…** to open a native folder picker (or type a path).
2. Tick which artifacts to copy: the **LaTeX project folder**, **main PDF**,
   **combined PDF**, **equation-audit PDF**, and/or the project **`.zip`**.
3. Click **Export** — the status line confirms what was written where. (Export
   is only enabled after a successful preview; changing any input disables it
   until you preview again, so you never export a stale result.)

If you request an artifact you didn't produce (e.g. the combined PDF without
ticking *Combine supplement*), the export still runs and notes the missing
item as a warning rather than failing.

## Notes

- A native folder dialog runs on the machine hosting the server (your own
  machine — this is a localhost tool). On a headless host with no desktop, the
  **Browse…** button simply does nothing and you type the path instead.
- The GUI calls the same conversion pipeline as `latextify convert`, so
  anything you can do here you can also script. See the [[CLI Reference]].
