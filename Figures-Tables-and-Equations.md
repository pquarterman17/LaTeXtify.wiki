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

Word stores the full original pixels even when an author crops an image in the
document. LaTeXtify applies Word's crop before the image enters `figures/`, so
hidden regions do not leak into the project or PDF. It also strips EXIF/GPS,
camera/lens serials, photographer names, and embedded thumbnails by default
without changing pixels or the ICC colour profile. Use
`--keep-figure-metadata` only when that metadata is intentionally required.

Format handling is automatic:

- **TIFF** → converted to PNG (TeX can't `\includegraphics` a TIFF).
- **SVG** → converted to PDF (via `cairosvg` if the `cairo` extra is
  installed, otherwise a pure-Python `svglib` fallback). See [[Installation]].
- **Transparent (RGBA) rasters** → flattened onto white so the PDF doesn't show
  a halo around transparent pixels.
- **EPS** → converted through Ghostscript when available; otherwise skipped
  with an actionable warning.
- **EMF/WMF** → converted through a detected LibreOffice or Inkscape executable;
  when neither is available on Windows, LaTeXtify uses a built-in 600-DPI
  raster fallback and reports that vector quality was not retained.

### Inventory figures before converting

```bash
latextify figures paper.docx
```

This read-only command lists each document-order number, caption, source,
actual content kind (`vector`, `raster`, or raster image wrapped in a PDF),
dimensions, and effective print DPI. Use `--json` for scripts. A raster below
300 DPI is marked `LOW`.

The number is the one used for overrides. It comes from document order and may
not match a mistyped caption, so inventorying first prevents accidental swaps.
The GUI exposes the same report under **What are my figures?** and automatically
builds a figure-width table when a Main file is selected. Set each figure to
**Automatic**, **1 column**, or **2 columns**. A manual selection wins;
Automatic uses the wide-figure heuristic only while **Optimize figure
placement** is enabled.

The command-line equivalent is repeatable:

```bash
latextify convert paper.docx -j revtex4-2 \
  --figure-column 1=one --figure-column 2=two --pdf
```

### Supplying your own high-res / vector figures

Publishers usually want vector or high-resolution figures, not whatever was
pasted into Word. Sources are resolved from least to most specific:

1. **Folder convention** — drop a file named `figN.<ext>` into a `figures/`
   folder beside the `.docx`. `figures/fig1.pdf` replaces figure 1, and so on.
   In the [[Web GUI]], add the figure file and set its **figure number**.
2. **`figures.yaml` manifest** — an explicit map of figure number → file, for
   when the naming convention isn't enough.
3. **`--figures-dir DIR`** — use a convention-named folder anywhere on disk.
4. **`--figures-pdf FILE`** — page N of a multipage PDF replaces figure N.
5. **`--figure N=PATH`** — explicit, repeatable, and highest precedence.

```bash
latextify convert paper.docx -j revtex4-2 \
  --figures-dir ~/plots --figure 3=~/final/spectra.pdf --vector-figures
```

An override replaces the embedded image for that number. If the manuscript has
a numbered caption but no pasted image, supplying that figure repairs the gap
and prevents every later image/caption pairing from shifting. `--vector-figures`
reports every output figure that remains raster, its print DPI, and the exact
`figures/fig<N>.pdf` replacement name.

Use `--exclude-figures` for a text-only project; it removes both images and
captions and applies to the supplement as well. Use `--figures-at-end` to keep
figures but gather them after the references.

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
latextify equations paper.docx --pdf
```

This writes `equations_audit.md` (and, with `--pdf`, a numbered `audit.pdf`)
placing each equation's Word source next to its LaTeX rendering so you can scan
for conversion errors. In the [[Web GUI]], tick **Equation-audit PDF**.

## When something can't be represented

LaTeXtify's rule is *compiles cleanly + an honest punch list*, never silent
corruption. Anything it had to simplify, drop, or guess at — a merged-cell
table, an unresolved figure, a low-confidence equation — is recorded in
`report.md`. Always read it. See [[Troubleshooting]].
