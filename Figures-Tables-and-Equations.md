# Figures, Tables and Equations

How LaTeXtify handles the three things Word manuscripts most often get wrong on
the way to LaTeX.

## Figures

### Embedded images (the default)

Images embedded in the `.docx` are extracted automatically, associated with
their figure number and caption, and written into the project's `figures/`
folder. Every figure is bounded to the text width so nothing overflows the
page, and landscape/composite figures (wide aspect ratio) are routed to a
column-spanning `figure*` float.

Format handling is automatic:

- **TIFF** → converted to PNG (TeX can't `\includegraphics` a TIFF).
- **SVG** → converted to PDF (via `cairosvg` if the `cairo` extra is
  installed, otherwise a pure-Python `svglib` fallback). See [[Installation]].
- **Transparent (RGBA) rasters** → flattened onto white so the PDF doesn't show
  a halo around transparent pixels.

### Supplying your own high-res / vector figures

Publishers usually want vector or high-resolution figures, not whatever was
pasted into Word. Two ways to override:

1. **Folder convention** — drop a file named `figN.<ext>` into a `figures/`
   folder beside the `.docx`. `figures/fig1.pdf` replaces figure 1, and so on.
   In the [[Web GUI]], add the figure file and set its **figure number**.
2. **`figures.yaml` manifest** — an explicit map of figure number → file, for
   when the naming convention isn't enough.

An override *replaces* the embedded image for that figure number. (A figure
that has no embedded image in the docx has nothing to attach an override to —
the figure must exist in the manuscript first.)

## Tables

Clean Word tables become `booktabs` tables. Wide tables (roughly ≥ 4 columns)
that would overflow a single journal column are emitted as a column-spanning
`table*` and shrink-to-fit — scaled **down** only if they would overflow, never
scaled up, so all tables render at a consistent size.

Captions typed as an ordinary paragraph next to the table (rather than with
Word's Caption style) are detected and moved into the table's `\caption{}`,
with any `Table N:` label stripped so LaTeX can renumber.

Pathologically merged-cell tables that can't be represented cleanly degrade to
a compilable, clearly-marked simplification rather than silently corrupting —
and the simplification is flagged in `report.md`.

## Equations

Word equation-editor math (OMML) is converted to LaTeX. For equation-heavy
papers, verify the conversions with the audit command:

```bash
uv run latextify equations paper.docx --pdf
```

This writes `equations_audit.md` (and, with `--pdf`, a numbered `audit.pdf`)
placing each equation's Word source next to its LaTeX rendering so you can scan
for conversion errors. In the [[Web GUI]], tick **Equation-audit PDF**.

## When something can't be represented

LaTeXtify's rule is *compiles cleanly + an honest punch list*, never silent
corruption. Anything it had to simplify, drop, or guess at — a merged-cell
table, an unresolved figure, a low-confidence equation — is recorded in
`report.md`. Always read it. See [[Troubleshooting]].
