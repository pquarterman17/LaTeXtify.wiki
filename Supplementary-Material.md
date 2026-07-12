# Supplementary Material

LaTeXtify can emit a second document as **Supplementary Material (SI)** that
shares the main paper's bibliography and figure pipeline, with its own
S-numbered figures, tables, equations, and sections.

## Basic supplement

```bash
uv run latextify convert paper.docx -j revtex4-2 --supplement si.docx --pdf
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
uv run latextify convert paper.docx -j revtex4-2 --supplement si.docx --pdf --combine-supplement
```

`--combine-supplement` requires both `--supplement` and `--pdf`.

## One-column simplified supplement

Many journals apply looser formatting rules to the SI, so a plain one-column
layout is common — and easier to read for long method sections and big tables.
Render the supplement as a simplified one-column `article` instead of the
journal's (often two-column) class:

```bash
uv run latextify convert paper.docx -j revtex4-2 --supplement si.docx --pdf --supplement-onecolumn
```

This uses `\documentclass[11pt]{article}` for the supplement only — the main
paper still uses the full journal class — while keeping the S-numbering and the
shared references and figures. `--supplement-onecolumn` requires `--supplement`.

## In the Web GUI

Drop the supplement `.docx` in with the main manuscript and give it the
**supplement** role, then use the toggles:

- **Combine supplement into one PDF** → the `--combine-supplement` behavior.
- **One-column (article) supplement** → the `--supplement-onecolumn` behavior.

Preview the main, supplement, and combined PDFs in separate tabs. See the
[[Web GUI]] page.
