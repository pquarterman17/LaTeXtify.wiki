# CLI Reference

Run any command with `uv run latextify <command>`. Every command supports
`--help`.

```
convert     Convert one .docx into a journal-ready LaTeX project.
batch       Convert a folder of .docx files, one project per file.
journals    List registered journal templates and their citation modes.
equations   Write a Word-vs-LaTeX equation conversion audit.
gui         Start the local drag-and-drop Web GUI. (see [[Web GUI]])
make-kit    Build a self-contained offline install kit for an air-gapped machine.
```

---

## `convert`

```bash
uv run latextify convert DOCX_PATH --journal <id> [options]
```

Convert `DOCX_PATH` into a LaTeX project under `output/<journal>/`.

| Option | Description |
|---|---|
| `-j`, `--journal TEXT` | **Required.** Target journal template (e.g. `revtex4-2`). See [[Journals]]. |
| `-o`, `--output PATH` | Output root directory (default `output`). |
| `--citation-style TEXT` | Citation mode override: `numeric` or `authoryear` (journal-dependent). |
| `--crossref-mailto TEXT` | Contact email sent to Crossref when reconstructing hand-typed citations. Recommended. |
| `--pdf` | Compile the LaTeX to PDF with Tectonic after emitting. |
| `--report` / `--no-report` | Write `report.md` (default: on). |
| `--supplement PATH` | A second `.docx` emitted as S-numbered Supplementary Material sharing this project's `figures/` and `references.bib`. See [[Supplementary Material]]. |
| `--combine-supplement` | Staple main + supplement into one `combined.pdf` (requires `--supplement` and `--pdf`). |
| `--supplement-onecolumn` | Render the supplement as a simplified one-column `article` instead of the journal class (requires `--supplement`). |
| `--references PATH` | A `.bib` export of your reference manager. Typed references are matched against it first (offline, authoritative); only the rest fall back to Crossref. See [[Citations and References]]. |

**Examples**

```bash
# Convert + compile
uv run latextify convert paper.docx -j revtex4-2 --pdf

# Author-year citations (where supported)
uv run latextify convert paper.docx -j elsarticle --citation-style authoryear

# Main + supplement, stapled into one PDF
uv run latextify convert paper.docx -j revtex4-2 --supplement si.docx --pdf --combine-supplement

# Offline citation matching from a reference-manager .bib
uv run latextify convert paper.docx -j revtex4-2 --references library.bib --pdf
```

---

## `batch`

```bash
uv run latextify batch FOLDER --journal <id> [options]
```

Convert every `.docx` in `FOLDER`, one project per file, continuing past
failures and printing a summary at the end.

| Option | Description |
|---|---|
| `-j`, `--journal TEXT` | **Required.** Target journal template. |
| `-o`, `--output PATH` | Root output directory; each `.docx` gets a per-stem subdirectory (default `output`). |
| `--citation-style TEXT` | `numeric` or `authoryear`. |
| `--crossref-mailto TEXT` | Contact email for Crossref reconstruction. |
| `--pdf` | Compile each project to PDF. |
| `-r`, `--recursive` | Walk subdirectories recursively (non-recursive by default). |

```bash
uv run latextify batch drafts/ -j revtex4-2 --pdf
```

---

## `equations`

```bash
uv run latextify equations DOCX_PATH [options]
```

Extract every equation and write a numbered Word-vs-LaTeX conversion audit —
useful for equation-heavy papers where you want to eyeball each conversion.

| Option | Description |
|---|---|
| `-o`, `--output PATH` | Directory for `equations_audit.md` (and `audit.pdf` with `--pdf`). Default `equation_audit`. |
| `--pdf` | Also compile a numbered `audit.pdf` for side-by-side comparison. |

See [[Figures, Tables and Equations|Figures-Tables-and-Equations]].

---

## `journals`

```bash
uv run latextify journals
```

List every registered journal template with its available citation modes.

---

## `make-kit`

```bash
uv run latextify make-kit [options]
```

Build a self-contained offline install kit for an air-gapped machine (wheels +
Tectonic binary + pre-warmed TeX cache). See [[Installation]].

| Option | Description |
|---|---|
| `--target TEXT` | Platform: `current`, `win-x64`, `linux-x64`, or `macos-arm64` (default `current`). |
| `--python-versions TEXT` | CPython versions to cover (default 3.10–3.14; repeat the flag per version). |
| `-o`, `--output PATH` | Directory to write the kit into (default `build`). |
| `--warm-tex` / `--no-warm-tex` | Pre-warm a TeX package cache so `--pdf` works offline (on by default). |
| `--journals TEXT` | Comma-separated journals to warm (default: all). Ignored with `--no-warm-tex`. |
| `--with-gui` | Also bundle the web-GUI dependency wheels. |
| `--zip` | Also produce a `.zip` of the kit for distribution. |

---

## Output layout

Each conversion writes:

```
output/<journal>/
├── main.tex          # yours — written once, never overwritten on re-runs
├── generated/        # regenerated every run: preamble, metadata, body, bibliography
├── figures/          # resolved figure files (embedded or your overrides)
├── references.bib    # extracted bibliography with DOIs
└── report.md         # what happened, what to verify
```

On first conversion a **`paper.yaml`** sidecar is written beside your `.docx`
with the guessed title/authors/affiliations. Correct it once — it becomes the
source of truth for subsequent runs.
