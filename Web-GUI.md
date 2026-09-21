# Web GUI

The GUI is the easiest way to use LaTeXtify: drop a submission in, assign each
file a role, choose the journal and submission options, then preview and export
the generated artifacts in your browser.

## Starting it

```bash
pip install "latextify[gui]"
latextify gui
```

On an offline Windows computer, the no-install release starts the same GUI by
double-clicking `LaTeXtify.exe`; the editable offline repository uses
`startup.bat`. See [[Installation]].

| Flag | Meaning |
|---|---|
| `--port N` | Local port (default `8501`). |
| `--no-browser` | Do not open a browser tab automatically. |
| `--workdir PATH` | Parent directory for per-conversion working files; the default is an app-owned temporary directory. |
| `--keep-alive` | Keep the server running after the last GUI tab closes; otherwise it exits automatically. |

> **Local privacy.** The installed GUI binds to `127.0.0.1` and protects
> mutating requests with a per-process secret. Conversion stays on your
> machine. Preview files are still written to temporary local storage: they
> expire about one hour after last use and the app-owned temporary root is
> removed when the app closes. A caller-supplied `--workdir` is not recursively
> deleted. The public demo is different infrastructure; never upload
> confidential or unpublished work there.

## 1. Add and classify files

Drop all inputs together. Supported roles and formats are:

- **Main text / supplement:** `.docx`, `.odt`, `.rtf`, `.md`
- **Figures:** PNG, JPEG, TIFF, GIF, BMP, WebP, PDF, EPS, SVG, EMF, WMF
- **Figure bundle:** a multipage PDF where page N replaces figure N
- **References:** `.bib`, RIS, CSL-JSON, EndNote XML, `.nbib`

LaTeXtify guesses each role from the filename and extension. Check the role
dropdowns before previewing. Individual replacement figures also need a
positive, unique figure number; use the **What are my figures?** panel first
when the manuscript's visual ordering is unclear.

As soon as a Main file is selected, the conversion panel also inventories its
embedded figures automatically. Each figure gets an **Automatic / 1 column /
2 columns** selector. Uploaded replacement figures join the same table under
their assigned number, and a manual choice always overrides automatic sizing.

Each main/supplement row has its own layout controls:

- journal-default, one-column, or two-column main text;
- journal-default or simplified one-column supplement;
- reviewer line numbers;
- double spacing.

## 2. Choose conversion options

- **Journal and citation style:** the style follows the journal default. A
  nonstandard override requires confirmation so it is not selected by accident.
- **Crossref email:** recommended for hand-typed citations.
- **Compile PDF:** run Tectonic after emitting LaTeX.
- **Combine supplement:** staple the main and supplement PDFs while retaining
  both individual files.
- **Download project as ZIP:** package the complete project.
- **Equation-audit PDF:** build a numbered equation review document.
- **Exclude figures:** emit text, tables, equations, and citations without
  figure files or captions.
- **Double-blind anonymize:** replace the author block, remove affiliations,
  and strip acknowledgments from the main document.
- **Figures at end:** gather figures/tables after the references.
- **Strip figure metadata:** remove EXIF, GPS, camera, and authoring metadata
  from exported raster figures without changing pixels (on by default).
- **Optimize figure placement:** route wide figures without a manual selection
  to a two-column float (on by default).
- **Check references online:** validate entries against Crossref. This is on by
  default in the GUI and needs internet access.

For one Word file containing both the manuscript and SI, use **Combined main +
supplement Word file** and choose single-column throughout, two-column
throughout, or two-column main + one-column supplement. Each creates one PDF
with a page break and S-numbering at the recognized supplementary heading.
Reference checking, metadata stripping, and optimized placement remain
independent toggles. The offline launcher disables only the online check.

Input-aware controls are disabled when they cannot apply—for example, Combine
Supplement stays disabled until a supplement is present.

## 3. Preview and review

Click **Preview**. The result area can contain:

- inline main, supplement, combined, and equation-audit PDFs;
- `report.md` and concise warnings;
- download links for produced artifacts;
- a reference-review panel when Crossref flags entries.

For each flagged reference, approve Crossref's correction, keep the original,
or edit the entry. **Apply corrections & recompile** updates `references.bib`
and rebuilds the affected outputs.

The overall result is unsuccessful if any requested main or supplement compile
fails. A usable main PDF remains available when only the supplement fails, and
the report includes separate diagnostics.

## 4. Export the preview

The **Export to a folder** panel copies the already-previewed result; it does
not rerun conversion. Choose a destination and any of:

- LaTeX project folder;
- main PDF;
- supplement PDF;
- combined PDF;
- equation-audit PDF;
- project ZIP.

Changing any input or option invalidates the export token until you preview
again, preventing stale results from being copied. The native **Browse…**
dialog appears on the machine hosting the GUI; on a headless host, type the
destination path instead.

## Standalone tools on the page

The lower panels work independently of journal conversion:

- **System check:** verify the local Pandoc, Tectonic, TeX cache, PDF compile,
  writable storage, and EMF/WMF conversion path, then save a content-free text
  report for troubleshooting or IT.
- **Check & clean a file:** inspect metadata/hidden content or download a
  sanitized copy of a Word, PowerPoint, Excel, PDF, or image file. Legacy
  `.doc`/`.ppt`/`.xls` files can be inspected with the `legacy` extra but not
  safely cleaned.
- **What are my figures?:** list figure order, source, true format, dimensions,
  and effective print DPI without writing a project.
- **Export to HTML or Markdown:** create a self-contained HTML file or plain
  Markdown plus its figure directory, with reconciled citations.

See [[Privacy and Alternate Exports|Privacy-and-Alternate-Exports]] and
[[Figures, Tables and Equations|Figures-Tables-and-Equations]].
