# Journals

LaTeXtify ships **14 journal templates**. The value you pass to `-j`/`--journal`
is the short **id** in the first column; the [[Web GUI]] shows the full
publisher name.

| id | Journal | Citation modes | Class source |
|---|---|---|---|
| `revtex4-2` | APS — Physical Review B (generic REVTeX) | numeric | Tectonic bundle |
| `aps-prl` | APS — Physical Review Letters | numeric | Tectonic bundle |
| `aps-prx` | APS — Physical Review X | numeric | Tectonic bundle |
| `aps-prapplied` | APS — Physical Review Applied | numeric | Tectonic bundle |
| `aps-rmp` | APS — Reviews of Modern Physics | numeric | Tectonic bundle |
| `aip-apl` | AIP — Applied Physics Letters | numeric | Tectonic bundle |
| `aip-jap` | AIP — Journal of Applied Physics | numeric | Tectonic bundle |
| `aip-advances` | AIP — AIP Advances | numeric | Tectonic bundle |
| `elsarticle` | Elsevier | numeric, author-year | vendored (v3.5, LPPL) |
| `ieeetran` | IEEE | numeric | Tectonic bundle |
| `sn-jnl` | Springer Nature | numeric, author-year | vendored (LPPL) |
| `achemso` | ACS | numeric | Tectonic bundle |
| `iopart` | IOP Publishing | numeric | vendored (LPPL) |
| `wiley` | Wiley (New Journal Design) | numeric, author-year | user-supplied¹ |

Run `uv run latextify journals` for the live list and each template's citation
modes.

## APS and AIP variants

The `aps-*` and `aip-*` entries are **REVTeX variants**: the same `revtex4-2`
document class with the publisher's society options and bibliography style
(`apsrev4-2` for APS, `aipnum4-2` for AIP). They need no extra class files and
compile straight out of the Tectonic bundle. Pick the specific one that
matches your target journal, or use plain `revtex4-2` for a generic
Physical Review B layout.

## Citation modes

Some journals support both **numeric** (`[1]`) and **author-year**
(`(Smith, 2020)`) citation styles. Override with `--citation-style`:

```bash
uv run latextify convert paper.docx -j elsarticle --citation-style authoryear
```

Passing a mode a journal doesn't support is a clear error (e.g. `ieeetran` is
numeric-only). See [[Citations and References]].

## Class file sourcing

- **Tectonic bundle** — the class is already in Tectonic's package set;
  nothing extra to do.
- **vendored (LPPL)** — the publisher's class is redistributable under the
  LaTeX Project Public License and ships inside LaTeXtify
  (`latextify/templates/journals/<id>/vendor/`); it is staged automatically.
- **user-supplied¹** — Wiley's `WileyNJD-v2.cls` is proprietary and cannot be
  redistributed. The template works once you drop `WileyNJD-v2.cls` into the
  output directory; the error message tells you exactly what is missing. See
  [[Troubleshooting]].

## Adding a journal

Adding a journal is **data, not code** — a folder with a `manifest.yaml` and
two Jinja templates (`preamble.tex.j2`, `metadata.tex.j2`). A variant of an
existing class can `extends:` another journal's manifest and reuse its
templates in ~3 lines. See
[CONTRIBUTING.md](https://github.com/pquarterman17/LaTeXtify/blob/main/CONTRIBUTING.md).
