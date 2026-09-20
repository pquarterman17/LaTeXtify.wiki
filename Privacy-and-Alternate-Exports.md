# Privacy and Alternate Exports

LaTeXtify includes standalone tools for checking what a file exposes, writing a
sanitized copy, and exporting manuscripts without a journal LaTeX project.

## Inspect before sharing

```bash
latextify inspect manuscript.docx --verbose
```

`inspect` is read-only. It supports modern Word, PowerPoint, and Excel files;
PDFs; common raster images; and—with `pip install "latextify[legacy]"`—old
`.doc`, `.ppt`, and `.xls` files. Run `latextify formats` for the live list.

For automated gates:

```bash
latextify inspect deliverable.pdf --fail-on medium
```

The command always prints findings. It exits 1 when a finding reaches the
selected `high`, `medium`, or `low` threshold; `never` always exits 0. File
errors use exit code 2.

Depending on format, findings can include document properties, authorship and
revision data, tracked changes/comments/hidden text, speaker notes, hidden
sheets, image EXIF/GPS/camera data, embedded thumbnails, PDF annotations or
suspicious redaction overlays, and legacy-format remnants.

## Write a clean copy

```bash
latextify clean manuscript.docx manuscript-clean.docx
latextify inspect manuscript-clean.docx --verbose
```

`clean` never edits the source. It supports `.docx`, `.pptx`, `.xlsx`, PDFs,
and common images. The exact cleanup is format-specific:

- Office Open XML: removes document properties and thumbnails, comments,
  revision/person identifiers, hidden content where safely supported, and
  accepts/removes supported tracked changes.
- PowerPoint: removes speaker notes by default; use `--keep-notes` to retain
  them.
- Images: removes EXIF/GPS/camera/thumbnail metadata while retaining the ICC
  colour profile by default; use `--drop-color-profile` only intentionally.
- PDFs: removes supported metadata/annotations and reports redaction situations
  that cannot be made safe by metadata rewriting alone.

Not every privacy problem can be repaired automatically. Examples include text
merely covered by a PDF rectangle, legacy Office fast-save remnants, and hidden
spreadsheet state required by formulas. These are reported as warnings. Always
inspect the cleaned output and visually verify it.

Legacy `.doc`, `.ppt`, and `.xls` can be inspected but not safely cleaned. Open
them in Office/LibreOffice, save to the modern format, and clean that copy.

## Privacy during journal conversion

- Embedded figure EXIF/GPS/camera metadata is stripped by default. Pass
  `--keep-figure-metadata` to opt out.
- Word image crops are applied to output pixels; hidden cropped-away regions do
  not enter the LaTeX project.
- `--anonymize` replaces the main author block, drops affiliations, and strips
  acknowledgments for double-blind review. The original `paper.yaml` remains
  unchanged, so this is an output mode rather than destructive editing.
- `--exclude-figures` creates a text-only project and applies to the supplement.

## HTML and Markdown export

```bash
latextify export paper.docx --format html
latextify export paper.docx --format markdown --output paper.md
```

This path reuses manuscript ingestion, figure handling, and citation
reconciliation without applying a journal template:

- **HTML** is a single self-contained offline file. Figures are data URIs and
  equations use native MathML; no CDN is required.
- **Markdown** keeps LaTeX math and writes figures into a sibling asset folder.
- Both append a reconciled numbered reference list. Field-coded citations are
  linked to their entries; reconstructed hand-typed markers remain plain text.

Use `--references` with BibTeX, RIS, CSL-JSON, EndNote XML, or `.nbib`, and
`--crossref-mailto` for any hand-typed references that still require Crossref.

The [[Web GUI]] exposes inspect/clean and HTML/Markdown export as independent
panels beneath the journal-conversion workflow.
