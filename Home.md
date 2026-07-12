# LaTeXtify

Convert scientific manuscripts from Word (`.docx`) into **journal-ready LaTeX
projects and PDFs**. Pick a journal, point at a manuscript, and get a
compilable LaTeX project with extracted citations, journal-appropriate
formatting, and a compiled PDF — **no TeX installation required** (the
[Tectonic](https://tectonic-typesetting.github.io/) engine is downloaded and
managed for you).

```bash
uv run latextify convert paper.docx --journal revtex4-2 --pdf
```

This wiki is the how-to-use guide. For architecture and contributing, see
[CONTRIBUTING.md](https://github.com/pquarterman17/LaTeXtify/blob/main/CONTRIBUTING.md)
in the repo.

## Two ways to use it

| | Best for |
|---|---|
| **[[Web GUI]]** (`latextify gui`) | Drag-and-drop a whole submission — main + supplement + figures + `.bib` — pick options, preview PDFs, export to a folder. The easiest way to start. |
| **[[CLI Reference]]** (`latextify convert`, `batch`, ...) | Scripting, batch conversion, CI, reproducible pipelines. |

## 60-second quick start

1. **Install** (from source, using [uv](https://docs.astral.sh/uv/)):
   ```bash
   git clone https://github.com/pquarterman17/LaTeXtify
   cd LaTeXtify
   uv sync --extra gui
   ```
2. **Convert**, either way:
   ```bash
   uv run latextify gui                                   # browser GUI, or...
   uv run latextify convert paper.docx -j revtex4-2 --pdf # ...one command
   ```
3. **Read `report.md`** in the output folder. It lists everything the
   converter was unsure about — citations to verify, unsupported constructs,
   compile diagnostics. LaTeXtify is *honest by design*: it aims for "compiles
   cleanly + a punch list", never a silent camera-ready claim.

## What it handles

- **Journal formatting** — 14 templates (APS, AIP, Elsevier, IEEE, Springer
  Nature, ACS, IOP, Wiley) using each publisher's real document class. See
  [[Journals]].
- **Citations** — pulls references from Zotero/Mendeley/EndNote/Word field
  codes, a `.bib` library, or hand-typed text (reconstructed via Crossref),
  and links in-text `\cite{}`s. See [[Citations and References]].
- **Figures, tables, equations** — embedded images (or your own high-res
  overrides), Word tables → booktabs, equation-editor math → LaTeX. See
  [[Figures, Tables and Equations|Figures-Tables-and-Equations]].
- **Supplementary material** — an S-numbered second document sharing the
  bibliography, optionally combined into one PDF or rendered one-column. See
  [[Supplementary Material]].

## Design principles

- **Re-run safe.** `main.tex` is written once and never overwritten — your
  manual LaTeX polish survives re-conversion (regenerated content lives in
  `generated/`).
- **Local and private.** The GUI binds to `127.0.0.1` only; your manuscripts
  never leave your machine.
- **Honest reporting.** Every run writes `report.md` with a "verify me" punch
  list instead of pretending the output is final.

Stuck? See [[Troubleshooting]].
