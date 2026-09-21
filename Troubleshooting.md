# Troubleshooting

## Read `report.md` first

Most "did it do the right thing?" questions are answered by `report.md` in the
output folder. LaTeXtify is *honest by design*: instead of claiming a
camera-ready result, it writes a punch list of everything it was unsure about —
low-confidence citations, simplified tables, dropped constructs, compile
diagnostics. Start there.

---

## Compilation / Tectonic

**The first `--pdf` run downloads things / needs network.**
The pinned Tectonic release is fetched, SHA-256 verified, and cached on first
use, and it may pull LaTeX support
packages on demand. This needs internet **once**; later compiles are offline.
Behind a proxy or on an air-gapped machine, build an offline kit on a connected
machine instead:
```bash
latextify make-kit --target win-x64 --zip
```
See [[Installation]].

**`WileyNJD-v2.cls` not found (Wiley template).**
Wiley's class file is proprietary and cannot be redistributed. Obtain
`WileyNJD-v2.cls` from Wiley's author kit and place it in the output directory;
the error message names exactly what is missing. All other templates need no
manual class files. See [[Journals]].

**A compile fails but the LaTeX project is still written.**
That's intended — emission and compilation are separate steps. Open the
generated `main.tex`/`generated/` and the Tectonic log; the project is yours to
fix and re-compile. `main.tex` is never overwritten on re-runs, so your edits
survive.

---

## Figures

**An SVG figure didn't convert (or looks wrong).**
The high-fidelity converter (`cairosvg`) ships native cairo bindings that often
fail to load on Windows. LaTeXtify automatically falls back to a pure-Python
`svglib`+`reportlab` path, which is lower fidelity for complex SVGs. For the
best result install the cairo extra: `pip install "latextify[cairo]"`. See
[[Installation]].

**My high-res figure didn't get used.**
Overrides *replace* an embedded image by figure number. Make sure the file is
named `figN.<ext>` in a `figures/` folder beside the docx (or mapped in
`figures.yaml`), and verify the document-order number with `latextify figures`.
You can also pass `--figures-dir`, an explicit `--figure N=PATH`, or a
multi-page `--figures-pdf`. A numbered orphan caption can accept a supplied
missing figure; without either an embedded image or a recognized caption there
is no insertion point. See
[[Figures, Tables and Equations|Figures-Tables-and-Equations]].

**An EMF/WMF figure was rasterized.**
On Windows, LaTeXtify has a built-in 600-DPI fallback, so an embedded metafile
can still be included when LibreOffice and Inkscape are unavailable. Install
either converter (or supply PDF/SVG) when vector quality is required. On other
platforms, EMF/WMF still requires LibreOffice or Inkscape.

---

## Citations

**Some references look wrong / have "verify me" flags.**
Hand-typed references are reconstructed via Crossref with a confidence score;
`report.md` flags the uncertain ones. Fix them in `references.bib` (it's yours
to edit). To avoid online reconstruction entirely, export your reference
manager's library and pass it with `--references library.bib` — entries are
matched against it offline first. See [[Citations and References]].

**"removed the reference manager's formatted bibliography" warning.**
Informational, not an error. If your docx contained a reference manager's
*visible* formatted reference list, LaTeXtify removed it from the body and
rebuilt the bibliography from `references.bib` instead, so you don't get a
duplicated, non-editable list.

**"promoted N typed section heading(s)" warning.**
Also informational. Your manuscript typed its section headings as plain
bold/numbered text rather than using Word's Heading styles; LaTeXtify
recognized and promoted them to real `\section`s.

---

## Metadata

**Wrong title / authors / affiliations.**
On the first conversion LaTeXtify writes a `paper.yaml` sidecar beside your
docx with its *guess* at the front matter. Correct it once — it is the source
of truth on subsequent runs, overriding the heuristics.

---

## Web GUI

**The offline app will not start or PDF creation fails.**
Run `Verify-LaTeXtify.bat` in the extracted release folder first, then open the
GUI and run **System check**. The verifier catches missing/quarantined files;
the system report distinguishes Pandoc, Tectonic/cache, writable-folder, PDF,
and EMF/WMF failures without including manuscript content. Attach that report
when asking IT or filing an issue.

**`latextify gui` says a dependency is missing.**
The GUI is an optional extra. Install it with `pip install "latextify[gui]"`, then
`latextify gui`. See [[Web GUI]].

**The "Browse…" folder button does nothing.**
The native folder dialog runs on the machine hosting the server. On a headless
host (no desktop environment) there's no dialog to show — type the destination
path into the field instead.

**The GUI exited when I closed its browser tab.**
That is the default lifecycle: when the last GUI tab closes, the local server
shuts down and removes its app-owned temporary preview directory. Start it with
`latextify gui --keep-alive` if you want it to stay running until Ctrl+C.

**A preview disappeared or an export token expired.**
Preview sessions expire about one hour after last use and are bounded to avoid
retaining manuscripts indefinitely. Preview again to create fresh artifacts.

---

## Privacy and alternate exports

**`clean` warns that something cannot be removed safely.**
Do not treat the file as clean merely because a copy was written. Some content
requires format-aware manual work: text under a PDF redaction rectangle,
legacy Office fast-save fragments, or spreadsheet hidden state used by
formulas. Follow the warning and verify with `latextify inspect` afterward.

**A legacy `.doc`, `.ppt`, or `.xls` cannot be cleaned.**
Install the `legacy` extra to inspect it, then save it as `.docx`, `.pptx`, or
`.xlsx` in Office/LibreOffice and clean the modern copy. See
[[Privacy and Alternate Exports|Privacy-and-Alternate-Exports]].

**Markdown export created another folder.**
Expected: Markdown cannot embed binary figures portably, so it writes a sibling
asset directory. HTML export is the single-file option; its figures are
embedded as data URIs.

---

## Still stuck?

Open an issue at
[github.com/pquarterman17/LaTeXtify/issues](https://github.com/pquarterman17/LaTeXtify/issues)
and include your `report.md` and the Tectonic log if a compile failed. For
suspected security issues, follow
[SECURITY.md](https://github.com/pquarterman17/LaTeXtify/blob/main/SECURITY.md)
instead of filing a public issue.
