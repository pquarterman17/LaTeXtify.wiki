# LaTeXtify

Convert scientific manuscripts (`.docx`, `.odt`, `.rtf`, or Markdown) into
**journal-ready LaTeX projects and PDFs**. Pick a journal, point at a manuscript, and get a
compilable LaTeX project with extracted citations, journal-appropriate
formatting, and a compiled PDF — **no TeX installation required** (the
[Tectonic](https://tectonic-typesetting.github.io/) engine is downloaded and
managed for you).

```bash
pip install latextify
latextify convert paper.docx --journal revtex4-2 --pdf
```

This wiki is the how-to-use guide. For architecture and contributing, see
[CONTRIBUTING.md](https://github.com/pquarterman17/LaTeXtify/blob/main/CONTRIBUTING.md)
in the repo.

## Two ways to use it

| | Best for |
|---|---|
| **[[Web GUI]]** (`latextify gui`) | Drag-and-drop a whole submission — main + supplement + figures + reference library — choose submission options, review references, preview PDFs, and export. The easiest way to start. |
| **[[CLI Reference]]** (`latextify convert`, `batch`, ...) | Scripting, batch conversion, CI, reproducible pipelines. |

## 60-second quick start

1. **Install** from [PyPI](https://pypi.org/project/latextify/) (the `gui`
   extra adds the browser front end):
   ```bash
   pip install "latextify[gui]"
   ```
2. **Convert**, either way:
   ```bash
   latextify gui                                   # browser GUI, or...
   latextify convert paper.docx -j revtex4-2 --pdf # ...one command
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
  codes, BibTeX/RIS/CSL-JSON/EndNote XML/`.nbib`, or hand-typed text
  (reconstructed via Crossref),
  and links in-text `\cite{}`s. See [[Citations and References]].
- **Figures, tables, equations** — embedded images (or your own high-res
  overrides), Word tables → booktabs, equation-editor math → LaTeX. See
  [[Figures, Tables and Equations|Figures-Tables-and-Equations]].
- **Supplementary material** — an S-numbered second document sharing the
  bibliography, optionally combined into one PDF and independently configured
  for columns, line numbers, and spacing. See
  [[Supplementary Material]].
- **Submission and privacy tools** — reviewer layouts, anonymized output,
  metadata inspection/cleaning, lossless figure-metadata stripping, and
  self-contained HTML or Markdown exports. See
  [[Privacy and Alternate Exports|Privacy-and-Alternate-Exports]].

## Design principles

- **Re-run safe.** `main.tex` is written once and never overwritten — your
  manual LaTeX polish survives re-conversion (regenerated content lives in
  `generated/`).
- **Local and private.** The installed GUI binds to `127.0.0.1`; conversion
  stays on your machine. Preview sessions use temporary local storage and are
  automatically expired and cleaned. Optional Crossref checks send citation
  queries, not manuscript files.
- **Honest reporting.** Every run writes `report.md` with a "verify me" punch
  list instead of pretending the output is final.

Stuck? See [[Troubleshooting]].
