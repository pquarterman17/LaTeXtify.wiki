# Supplementary Material

LaTeXtify can emit a second document as **Supplementary Material (SI)** that
shares the main paper's bibliography and figure pipeline, with its own
S-numbered figures, tables, equations, and sections.

## Basic supplement

```bash
latextify convert paper.docx -j revtex4-2 --supplement si.docx --pdf
```

This writes `supplement.tex` alongside `main.tex`. The supplement:

- **S-numbers** everything — Fig. S1, Table S1, Eq. (S1), etc.
- **shares `references.bib`** with the main document, so a citation used in both
  resolves to the same entry (no duplicated or renumbered bibliography).
- **shares the `figures/` pipeline**, so SI figures get the same extraction,
  override, and format handling as the main text. See
  [[Figures, Tables and Equations|Figures-Tables-and-Equations]].

Both `main.pdf` and `supplement.pdf` are written separately.

## Combine into one PDF

To staple the main text and the supplement into a single `combined.pdf`
(the separate PDFs are still written):

```bash
latextify convert paper.docx -j revtex4-2 --supplement si.docx --pdf --combine-supplement
```

`--combine-supplement` requires both `--supplement` and `--pdf`.

## Supplement layout controls

Many journals apply looser formatting rules to the SI, so a plain one-column
layout is common — and easier to read for long method sections and big tables.
Render the supplement as a simplified one-column `article` instead of the
journal's (often two-column) class:

```bash
latextify convert paper.docx -j revtex4-2 --supplement si.docx --pdf \
  --supplement-columns one --supplement-line-numbers --supplement-double-spacing
```

`--supplement-columns one` uses `\documentclass[11pt]{article}` for the
supplement only—the main paper still uses the journal class—while retaining
S-numbering and shared references/figures. `default` keeps the journal layout;
`two` requests two columns where supported. `--supplement-onecolumn` remains a
compatibility shortcut. All supplement layout flags require `--supplement`.

The main document has independent `--columns`, `--line-numbers`, and
`--double-spacing` controls. `--figures-at-end` applies to both documents.

## One combined Word file from the command line

If a Supplementary Material/Information heading divides the main text and SI
inside one `.docx`, emit one PDF with a page break and S-numbering:

```bash
latextify convert merged.docx -j revtex4-2 --pdf --inline-supplement \
  --columns two --inline-supplement-columns one \
  --figure-column 1=one --figure-column 2=two
```

Use `--inline-supplement-columns same` to keep the main layout after the page
break. Repeat `--figure-column N=one|two` for manual figure widths. Inline
supplements cannot be combined with `--figures-at-end` because delayed floats
could cross the S-numbering boundary.

## In the Web GUI

### One combined Word file

Upload the merged `.docx` only as **Main text**, then choose a **Combined main
+ supplement Word file** layout:

- **Single-column throughout (closest to Word)**
- **Main two columns; supplement two columns**
- **Main two columns; supplement one column**

All three produce one `main.pdf`. A heading named Supplementary Material,
Supplementary Information, Supplemental Material, or Supporting Information
starts a new page and resets figures, tables, equations, and sections to S1.
Do not add a separate Supplement file in this mode.

### Separate main and supplement files

Drop the supplement `.docx` in with the main manuscript and give it the
**supplement** role, then use the toggles:

- **Combine supplement into one PDF** → the `--combine-supplement` behavior.
- The supplement file row contains its own column, line-number, and spacing
  controls.

Preview and export the main, supplement, and combined PDFs independently. If
the supplement fails to compile, the GUI retains a successful main PDF and
shows the supplement diagnostics rather than reporting the whole run as green.
See [[Web GUI]].
