# CLI Reference

Run `latextify --help` or `latextify <command> --help` for the authoritative
installed-version help.

| Command | Purpose |
|---|---|
| `convert` | Convert one manuscript into a journal LaTeX project/PDF. |
| `batch` | Convert a folder of `.docx` files. |
| `journals` | List templates and citation modes. |
| `figures` | Inventory figures, formats, dimensions, and print DPI. |
| `equations` | Build a Word-vs-LaTeX equation audit. |
| `inspect` | Report metadata and hidden content without changing a file. |
| `clean` | Write a metadata-stripped copy. |
| `formats` | List formats understood by `inspect` and `clean`. |
| `export` | Export a manuscript to HTML or Markdown. |
| `make-kit` | Build an offline installation kit. |
| `gui` | Start the local browser GUI. |

## `convert`

```bash
latextify convert MANUSCRIPT -j JOURNAL [options]
```

Manuscripts may be `.docx`, `.odt`, `.rtf`, or `.md`; DOCX has the richest
Word-specific extraction. Output defaults to `output/<journal>/`.

### Core and citation options

| Option | Description |
|---|---|
| `-j`, `--journal ID` | **Required.** Target template. See [[Journals]]. |
| `-o`, `--output PATH` | Output root (default `output`). |
| `--pdf` | Compile with Tectonic. |
| `--report` / `--no-report` | Write `report.md` (on by default). |
| `--citation-style numeric\|authoryear` | Override a supported journal citation mode. |
| `--crossref-mailto EMAIL` | Contact address for hand-typed-reference reconstruction. |
| `--references PATH` | BibTeX, RIS, CSL-JSON, EndNote XML, or `.nbib` library consulted before Crossref. |
| `--check-references` | Validate references online against Crossref and record findings. |
| `--review` | Interactively approve/keep/edit flagged corrections; implies `--check-references`. |

### Submission-layout options

| Option | Description |
|---|---|
| `--columns default\|one\|two` | Main-document column mode. |
| `--line-numbers` | Add reviewer line numbers to the main document. |
| `--double-spacing` | Double-space the main body. |
| `--anonymize` | Placeholder author, no affiliations, acknowledgments removed from the main body. |
| `--figures-at-end` | Gather figures/tables after references; applies to main and supplement. |
| `--exclude-figures` | Text-only project: omit figures and captions while retaining tables/equations/citations. |

### Supplement options

| Option | Description |
|---|---|
| `--supplement PATH` | Emit a shared-bibliography, S-numbered second document. |
| `--combine-supplement` | Write `combined.pdf`; requires supplement and `--pdf`. |
| `--supplement-onecolumn` | Compatibility shortcut for the simplified one-column supplement. |
| `--supplement-columns default\|one\|two` | Supplement column mode (`one` uses the simplified article path). |
| `--supplement-line-numbers` | Add supplement line numbers. |
| `--supplement-double-spacing` | Double-space the supplement. |

### Figure options

| Option | Description |
|---|---|
| `--figures-dir DIR` | Replacement directory containing `fig<N>.<ext>`. |
| `--figure N=PATH` | Explicit replacement; repeatable and highest precedence. |
| `--figures-pdf FILE` | Multipage bundle where page N replaces figure N. |
| `--vector-figures` | Report raster/screenshot figures and effective print DPI. |
| `--keep-figure-metadata` | Keep image EXIF/GPS/camera metadata; conversion strips it by default. |

```bash
latextify convert paper.docx -j revtex4-2 --pdf --line-numbers --double-spacing
latextify convert paper.docx -j revtex4-2 --references library.ris --check-references
latextify convert paper.docx -j revtex4-2 --figure 3=plots/spectra.pdf --vector-figures
```

## `figures`

```bash
latextify figures MANUSCRIPT [--json] [--figures-dir DIR]
                    [--figure N=PATH] [--figures-pdf FILE]
```

Writes nothing. It lists document-order number, caption, source, true format,
dimensions, and effective print DPI. The replacement options let the inventory
show exactly what `convert` would use. See
[[Figures, Tables and Equations|Figures-Tables-and-Equations]].

## `inspect`, `clean`, and `formats`

```bash
latextify inspect FILE [--verbose] [--fail-on high|medium|low|never]
latextify clean SOURCE DEST [--keep-notes] [--drop-color-profile]
latextify formats
```

`inspect` is read-only and exits 1 when a finding meets the chosen severity
threshold (high by default), making it usable as a CI gate. `clean` supports
modern Word/PowerPoint/Excel files, PDFs, and common images; the exact action is
format-specific. `--keep-notes` is PowerPoint-only. Image ICC colour profiles
are retained unless `--drop-color-profile` is given. See
[[Privacy and Alternate Exports|Privacy-and-Alternate-Exports]].

## `export`

```bash
latextify export MANUSCRIPT --format html|markdown [--output FILE]
                 [--references LIBRARY] [--crossref-mailto EMAIL]
```

HTML is a self-contained offline file with embedded figures and MathML.
Markdown keeps LaTeX math and writes figures beside the output. Both reuse the
normal citation reconciliation and append a reference list.

## `batch`

```bash
latextify batch FOLDER -j JOURNAL [-o OUTPUT] [--pdf] [--recursive]
```

Converts `.docx` files into independent per-stem project directories,
continues past failures, and exits nonzero if any item fails. It also supports
`--citation-style` and `--crossref-mailto`.

## `equations`

```bash
latextify equations DOCX [-o equation_audit] [--pdf]
```

Writes `equations_audit.md` and optionally a numbered `audit.pdf`.

## `journals`

`latextify journals` lists the live template registry and citation modes.

## `make-kit`

```bash
latextify make-kit [--target current|win-x64|linux-x64|macos-arm64]
                    [--python-versions VERSION ...] [--with-gui] [--zip]
```

Builds wheels, a verified Tectonic binary, and optionally a pre-warmed TeX
cache. Use `--no-warm-tex` for a smaller emit-only kit and `--journals` to limit
cache warming. See [[Installation]].

## `gui`

```bash
latextify gui [--port 8501] [--no-browser] [--workdir PATH] [--keep-alive]
```

See [[Web GUI]].

## Output layout

```text
output/<journal>/
├── main.tex          # user-owned; written once
├── supplement.tex    # when requested; also written once
├── generated/        # regenerated inputs
├── figures/          # current resolved figures
├── references.bib
└── report.md
```

For DOCX, the first conversion also creates `paper.yaml` beside the manuscript;
correct its metadata once and it becomes the source of truth.
