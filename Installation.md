# Installation

LaTeXtify is a Python package on [PyPI](https://pypi.org/project/latextify/).

## Requirements

- **Python 3.10+**
- **No TeX distribution needed.** LaTeXtify downloads and manages the
  [Tectonic](https://tectonic-typesetting.github.io/) engine automatically the
  first time you use `--pdf`, and pandoc ships bundled in the wheel.

## Install with pip

```bash
pip install latextify
```

That is the whole install — the `latextify` command lands on your PATH. It also
works with `uv pip install latextify` or `pipx install latextify`.

## Optional extras

LaTeXtify keeps the base install light. Add extras as needed:

```bash
pip install "latextify[gui]"      # the drag-and-drop Web GUI (latextify gui)
pip install "latextify[cairo]"    # higher-fidelity SVG->PDF via cairosvg
```

- **`gui`** — pulls in FastAPI + Uvicorn so `latextify gui` works. Without it,
  the CLI still fully works; only the browser front end is unavailable.
- **`cairo`** — the preferred SVG-to-PDF converter. It ships native cairo
  bindings that often fail to load on Windows (missing GTK runtime DLLs), so
  it is optional: LaTeXtify automatically falls back to a pure-Python
  `svglib`+`reportlab` path when cairo is unavailable. You only need this extra
  if you have SVG figures and want the highest fidelity.

## Install from source (development)

Clone and use [uv](https://docs.astral.sh/uv/) (the project's package manager):

```bash
git clone https://github.com/pquarterman17/LaTeXtify
cd LaTeXtify
uv sync                 # add --extra gui / --extra cairo for the extras
```

`uv sync` creates a virtual environment and installs the dependencies. From a
source checkout, run commands with `uv run latextify ...` (uv activates the
environment for you) — everywhere else in this wiki the examples assume a
pip install, so they use a bare `latextify ...`.

## First `--pdf` run

The first time you compile a PDF, Tectonic is fetched and cached (and it may
download LaTeX support packages on demand). This needs network access once;
subsequent compiles are offline. See [[Troubleshooting]] if the download
fails behind a proxy or on an air-gapped machine.

## Air-gapped / offline machines

For a machine with no internet, build a self-contained install kit on a
connected machine and copy it over:

```bash
latextify make-kit --target win-x64 --zip
```

This bundles the wheels, the Tectonic binary, and a pre-warmed TeX package
cache so `--pdf` compiles work fully offline. Use `--with-gui` to include the
GUI dependencies and `--no-warm-tex` for a smaller emit-only kit. The kit ships
its own `install.py` and a `README-OFFLINE.md` — including what to do if a
locked-down machine blocks the bundled pandoc/Tectonic binaries.

## Verifying the install

```bash
latextify journals          # should list the registered journal templates
latextify --help            # top-level command overview
```
